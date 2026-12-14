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
- '>': 그룹 내 어떤 다른 어떤 consumer(나 포함) 에게 전달된 적 없는 메세지를 read
  - '>' 가 없는 경우 id자리를 비우면 에러
  - '>' 가 없는 경우 다른 ID를 넣으면 새 엔트리가 아닌 나의 pending(PEL) 중 해당 id 보다 큰 것을 read

XREADGROUP GROUP group consumer [COUNT count] [MAXCOUNT maxcount]
  [MAXSIZE maxsize] [BLOCK milliseconds] [CLAIM min-idle-time]
  [NOACK] STREAMS key [key ...] id [id ...]
```

## Reference

- claude
- https://redis.io/docs/latest/develop/data-types/streams/
- https://techblog.lycorp.co.jp/ko/building-a-messaging-queuing-system-with-redis-streams
- https://dev.gmarket.com/113
- https://oliveyoung.tech/2024-11-15/inventory-changed-stocks-function-with-redis-stream/