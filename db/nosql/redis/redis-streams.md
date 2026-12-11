# Redis Streams

## Redis Streams?
- stream은 append-only 로그처럼 동작하면서, 일반적인 append-only 로그의 한계를 보완하는 연산을 더한 자료구조로 정의
- stream
  - stream 은 redis 키 하나이고, 그 안에 엔트리가 시간순으로 쌓임
  - kafka 와 비교하면 한 개 stream 이 실제 메세지(엔트리)가 저장되는 partition과 유사
    - 단, kafka 에서는 그룹 내에서 파티션 1개를 한 개 consumer 가 소비하지만, redis stream 은 여러 consumer 가 stream 1개의 엔트리를 나눠가질 수 있음
  - 한 개 stream 에 append 되는 각 항목을 entry 로 지칭
- entry
  - stream  에 append되는 각 항목을 entry라 함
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

## Reference
- claude
- https://redis.io/docs/latest/develop/data-types/streams/
- https://techblog.lycorp.co.jp/ko/building-a-messaging-queuing-system-with-redis-streams
- https://dev.gmarket.com/113
- https://oliveyoung.tech/2024-11-15/inventory-changed-stocks-function-with-redis-stream/
