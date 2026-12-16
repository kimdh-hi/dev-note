# Redis Streams

## Redis Streams?

- stream은 append-only 로그처럼 동작하면서, 일반적인 append-only 로그의 한계를 보완하는 연산을 더한 자료구조로 정의
- stream
    - stream 은 redis 키 하나이고, 그 안에 엔트리가 시간순으로 쌓임
    - kafka 와 비교하면 한 개 stream 이 실제 메세지(엔트리)가 저장되는 partition과 유사
        - 단, kafka 에서는 그룹 내에서 파티션 1개를 한 개 consumer 가 소비하지만, redis stream 은 여러 consumer 가 stream 1개의 엔트리를 나눠가질 수 있음
    - 한 개 stream 에 append 되는 각 항목을 entry 로 지칭
- entry
    - stream 에 append되는 각 항목을 entry라 함
    - `XADD` 연산 통해 stream 에 entry append
    - entry 는 하나 이상의 `field-value` 쌍으로 구성 (dictionary, redis hash 와 유사한 형태)
    - 여기에 추가로 entry 마다 고유한 id가 부여
    - 자동생성(*) 일 때 entryId 는 redis 서버시각 기준 밀리초 + 시퀀스번호로 구성 (https://redis.io/docs/latest/develop/data-types/streams/#entry-ids)
    - 서로 다른 stream 끼리는 entryId 가 겹칠 수 있으나 동일 stream 내 엔트리 간에는 유일성 보장 (유일성에 더해 항상 증가하는 값임을 보장)

```
XADD stream-key-example * key1 data1 key2 data2 ...

// *: entry id 자동 생성
// key1 data1: 한 개 field-value 쌍

//결과 예시
stream-key-example
 ├─ 1700000000000-0 -> { key1: data1-1, key2: data2-1 }
 ├─ 1700000000001-0 -> { key1: data1-2, key2: data2-2 }
 └─ 1700000000005-0 -> { key1: data1-3, key2: data2-3 }

XADD stream-key-example  key1 data1 key2 data2 ...
```

## EntryId

```
<숫자A>-<숫자B>
```

- 한 stream 안에서 항상 이전 entry의 id 보다 커야 함
    - 크기는 A를 먼저 비교하고 같은 경우 B를 비교
    - 증가하지 않는 ID 는 XADD 자체를 거부
    - 이 규칙은 자동 생성 방식(*) 를 사용하지 않는 경우에도 동일하게 적용됨

```
> XADD stream-key-example 0-1 key1 data1
0-1
> XADD stream-key-example 0-2 key2 data2
0-2
> XADD stream-key-example 0-1 key3 data3
(error) ERR The ID specified in XADD is equal or smaller than the target stream top item
```

- `*` 자동 생성 방식
    - A: redis 서버 시각 ms
    - B: 같은 밀리초 내에서 시퀀스 값
- `<A>-*`
    - A: 내가 직접 지정
    - B: 같은 A안에서 시퀀스 값
- `<A>-<B>`
    - A: 내가 직접 지정
    - B: 내가 직접 지정
- `*-<B>`
    - 사용 불가

## 단순 조회 (without consumer group)

- 기본적으로 redis 는 읽은 위치를 저장하지 않으므로 last entry id 를 클라이언트가 직접 관리해야 함
- consumer group 가 사용되지 않는 경우 기본적으로 같은 stream 의 같은 entry 범위를 읽으면 여러 클라이언트들이 같은 값을 반환받을 수 있음 (xread block 으로  대기중인 클라이언트가 여럿인 경우 조건에 맞는 entry 추가되면 fanout 됨)

### XRANGE/XREVRANGE

- id 범위를 지정해 entry 조회

```
XRANGE key start end [COUNT count]
XREVRANGE key end start [COUNT count]
```

- `-`, `+`
    - 각각 가장 작은 id, 큰 id 를 의미
    - 아래처럼 밀리초만 지정하는 경우 시퀀스 번호의 시작은 `-0`, 끝은 `-18446744073709551615`(시퀀스 최대값)으로 지정됨
- 특정 엔트리 하나만 조회 필요한 경우 XRANGE 에 같은 ID 를 두 개 넣고 `-0` 붙여주는 방식도 가능
- 전체중 n개 또한 가능
- redis 6.2+ 부터 `(` 통한 페이지네이션 제공
    - `(<마지막 id> + COUNT 10`  마지막 id 이후부터 10개
- COUNT 생략 시 범위 내 엔트리 전부 반환

```
XRANGE stream-key-example 1526984818136   1526984818136 // 밀리초 안의 엔트리 전부 (-0 ~ -최댓값)

XRANGE stream-key-example 1526984818136-0 1526984818136-0 // 단건 (ID가 1526984818136-0인 엔트리 1개)

XRANGE stream-key-example - + COUNT 10 // 해당 엔트리 전체중 앞에서 10개

XREVRANGE stream-key-example + - COUNT 10 // 해당 엔트리 전체중 뒤에서 10개

XRANGE stream-key-example (<마지막 ID> + COUNT 10 // 다음 페이지 (빈 결과면 끝)

```

### XREAD

- 해당 ID 이후를 읽고 BLOCK이 있는 경우 대기
    - 해당 id 보다 큰 entry를 조회 대상으로 하여 엔트리 반환
- XRANGE/XREVRANGE 와 다른 점
    - 여러 stream 을 한 번에 읽을 수 있음
- 주의, COUNT 없는 경우 개수제한 없이 stream 내 entry 전부 조회 (XREAD STREAMS orders 0)
- COUNT, BLOCK optional
    - 단, COUNT는 명시하는 것을 권장
- `$` : 호출 시점의 마지막 entry의 id
    - 즉, block 0 과 함께 사용하는 경우 해당 stream 에 마지막 entryId 보다 큰게 들어올 때까지 대기
    - 주의, 호출순간의 마지막 id 보다 큰 것이므로 시작점을 정할 때 한 번 사용하고 이후부터는 사용에 주의 필요

```
XREAD [COUNT count] [BLOCK milliseconds] STREAMS key [key ...] id [id ...]

XREAD STREAMS orders 0 // 처음부터 전부 읽기
XREAD COUNT 2 STREAMS orders 0 // 처음부터 COUNT 만큼 읽기
XREAD BLOCK 0 STREAMS orders 0 // 해당 stream entry 가 하나도 없는 경우 들어올 때까지 대기
XREAD BLOCK 0 STREAMS orders $ // 마지막 엔트리 id 보다 큰 id 의 엔트리가 들어올 때까지 대기

```

## Consumer Group

- redis stream 의 consumer group은 하나의 stream 에 쌓인 메세지(=entry) 들을 여러 워커가 겹치지 않게 나눠서 처리하게 해주는 기능
    - 각 워커가 어떤 메세지를 받았고 처리를 끝냈는지 redis 서버가 기록
- 그룹 안에서 각 메세지는 consumer 한 명에게만 전달
- consumer 는 이름으로 식별되며 이름은 클라이언트가 정함 (이름 대소문자 구분)
- `last-delivered-id`
    - 그룹마다 마지막 전달한 id 를 저장
    - consumer 측에서 메세지 요청시 전달되지 않은 항목만 반환
- 명시적 ACK
    - consumer 측에서 처리가 끝난 메세지는 XACK 를 돌려줘야 하며, 그 뒤에 redis 가 PEL 목록으로부터 제거
    - ACK 된 메세지는 stream 에서 지워지지 않음
- PEL(Pending Entries List)
    - consumer 로 전달은 되었지만 아직 ACK되지 않은 항목 목록
    - 각 consumer 는 자신의 pending 메세지만 조회 가능

### 그룹 생성

```yaml
XGROUP CREATE key group <id | $> [MKSTREAM] [ENTRIESREAD entries-read]
- key: stream key
- group: group 이름 (그룹 이름은 stram 내에서 교유해야 함. 중복되는 경우 BUSYGROUP 에러)
- <id | $>: 시작 위치
- MKSTREAM: key에 해당하는 stram 없는 경우 생성 여부
- ENTRIESREAD entries-read: lag 계산용 옵션
```

### 읽기

```json
XREADGROUP GROUP 그룹이름 consumer이름 STREAMS 스트림키 >
- '>': 그룹 내 어떤 consumer(나 포함) 에게 전달된 적 없는 메세지를 read
  - '>' 가 없는 경우 id자리를 비우면 에러
  - '>' 가 없는 경우 다른 ID를 넣으면 새 엔트리가 아닌 나의 pending(PEL) 중 해당 id 보다 큰 것을 read

XREADGROUP GROUP group consumer [COUNT count] [MAXCOUNT maxcount]
  [MAXSIZE maxsize] [BLOCK milliseconds] [CLAIM min-idle-time]
  [NOACK] STREAMS key [key ...] id [id ...]
```

### XACK, NOACK, CLAIM

- XACK
    - `XACK key group id [id ...]`
        - consumer 이름 지정 없음 (즉, 주인이 아닌 consumer 가 ACK 해도 처리됨)
    - `XREADGROUP … >` 로 엔트리를 받으면 서버는 그것을 PEL에 consumer A가 들고 있음으로 기록하고 이 상태를 PENDING 이라 함.
    - XACK 는 consumer 측에서 수신한 엔트리에 대한 처리를 끝내고 PEL로부터 제거 위해 redis 로 응답하는 것
    - PEL은 그룹마다 한개씩 존재하며 PEL 내에서 각 컨슈머 별로 관리됨
    - XACK 는 PEL로부터 제거하는 것이지 엔트리 자체를 스트림에서 제거하는 것은 아님.
    - XACK 자체에 TTL 개념 없음
        - 필요한 경우 `XREADGROUP` 시 `CLAIM` 옵션 사용해서 XACK되지 않은 엔트리 재처리
    - at-least-once
- NOACK
    - `XREADGROUP`의 옵션
    - `XREADGROUP GROUP group-A consumer-A COUNT 10 BLOCK 2000 NOACK STREAMS orders >`
    - NOACK 로 읽은 메세지는 PEL에 추가되지 않음
    - 읽는 순간 ACK한 것과 같으므로 메세지를 잃어도 괜찮은 경우 사용
        - `last-delivered-id` 는 똑같이 앞으로 이동
    - 처리 중 컨슈머가 죽으면 해당 엔트리는 스트림에는 남아있지만 다시 전달되지 않음
        - PEL에 기록되지 않으므로 재처리 등 불가
        - 중복은 생기지 않지만 유실은 발생 가능
    - at-most-once (최대 한 번)
- XCLAIM
    - 다른 consumer 의 pending 엔트리의 주인을 바꾸는 명령
    - consumerA가 특정 엔트리를 처리중 XACK를 보내지 못한 경우 해당 엔트리를 pending 상태로 방치됨
    - `XPENDING` 통해 오래 방치된 메세지를 확인하고 `XCLAIM` 통해 다른 컨슈머가 해당 엔트리의 소유권을 가져와서 처리
        - `XREADGROUP` 의 claim 옵션 추가 전 `XPENDING` 통해 pending 목록 확인 후 `XCLAIM` 통해 가져오는 방식으로 PEL에 방치된 엔트리 처리했음
- `XREADGROUP`CLAIM
    - `XREADGROUP` 의 옵션
    - redis 8.4 추가
    - `XREADGROUP GROUP 그룹 consumer [COUNT n] [BLOCK ms] CLAIM min-idle-time STREAMS 키 >`
    - CLAIM min-idle-time(ms) 이상 ACK되지 않은 pending이 있는 경우 반환해달라는 옵션
        - 실제 PEL 상 해당 엔트리의 주인이 변경됨 `XPENDING` 로 확인 가능
    - CLAIM을 COUNT와 같이 사용하는 경우
        - 해당 스트림 내 min-idle-time ms 이상 방치된 pending 엔트리 찾아 호출한 consumer 에게 최대 COUNT 개 까지 응답
        - COUNT가 다 차지 않은 경우 추가로 새 엔트리로 응답 구성
    - min-idle-time 을 실제 처리 시간보다 짧게 지정한 경우 컨슈머 측에서 중복처리가 생길 수 있음
- XAUTOCLAIM
    - redis 6.2+
    - 방치된 pending 을 redis 서버가 찾아 요청한 컨슈머의 것으로 가져오는 명령
    - `XAUTOCLAIM 스트림키 그룹이름 컨슈머이름 최소유휴시간 시작위치 [COUNT n]`
        - `XAUTOCLAIM orders service-A a-2 60000 0-0 COUNT 10`
        - orders 스트림의 service-A그룹에서 60초 넘게 ACK되지 않은 pending 을 찾아 10개 반환

## Redis Streams 설정

- redis streams 는 redis 가 제공하는 자료구조 중 하나이므로 전용 설정이 있진 않음
    - 단, 운영 도입시 아래 사항 검토 필요

### 권장구성

```json
appendonly yes # AOF on
appendfsync everysec
save 3600 1 300 100 60 10000 # 3600초 동안 1회 이상, 300초 동안 100회 이상, 60초 동안 10000번 이상 변경시 dump.rdb 스냅샷 생성
maxmemory <서버 메모리보다 여유 있게>
maxmemory-policy noeviction
```

### `maxmemory`, `maxmemory-policy`

- stream, group, PEL 등 전부 메모리 상에 위치
- `maxmemory`
    - default: 0 (제한없음)
- `maxmemory-policy`
    - 메모리가 한도에 도달했을 때 동작에 대한 설정
    - noeviction or volatile-lru 사용 권장
        - stream key 는 ttl 이 없으므로 삭제 대상 안됨 (volatile-lru 는 ttl 없는 key에 대해 noeviction 처럼 동작)
        - 단, 서버 메모리 반드시 확인 할 것
    - allkeys-* 계열 설정 주의
        - stream key 가 통째로 지워질 수 있음

### AOF, RDB

- redis streams 를 메세지를 잃으면 안 되는 큐로 사용하고자 한다면 AOF + RDB 권장
    - AOF(everysec or always) + rdb 사용
- 엔트리 손실을 허용해도 되는 경우 RDB정도만 사용
- 실시간 대시보드 , 로깅 정도의 목적이라면 영속성 없이 사용
- AOF (Append Only File)
    - 쓰기 명령을 fsync 통해 파일에 이어 붙임 재시작시 쓰기 명령 로그들을 다시 재생해 데이터를 복원
- redis7.0+ 기준 appendonlydir/ 이하 경로 .aof, .rdb 확인 가능

```json
appendonly yes
appendfsync everysec # always / everysec / no

# always: 매 명령마다 append
# everysec: 1초마다 (default)
# no: OS에 맡김 (리눅스의 경우 일반적으로 30s)
```

- RDB (Redis Database)
    - 정해진 조건이 되면 그 시점의 데이터 전체를 dump.rdb에 저장 (스냅샷)
        - `save 60 1000` 60초 안에 1000번 이상 변경 시 dump.rdb 를 새로 교체
        - fork 해서 자식 프로세스와 부모 프로세스를 나누고 자식 프로세스가 데이터 전체를 임시 RDB에 write
        - 자식이 새 RDB 를 다쓰면 기존 dump.rdb 를 교체
    - 장점: 파일이 하나뿐이므로 백업에 용이하고 재시작이 빠름
    - 단점: 스냅샷 간격이 5분이라면 비정상 종료시 최근 5분간의 데이터 소실

## Reference

- claude
- https://redis.io/docs/latest/develop/data-types/streams/
- https://techblog.lycorp.co.jp/ko/building-a-messaging-queuing-system-with-redis-streams
- https://dev.gmarket.com/113
- https://oliveyoung.tech/2024-11-15/inventory-changed-stocks-function-with-redis-stream/