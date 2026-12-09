# 팜 전환 blue/green 배포

## 팜 전환 방식 배포시 pk 컬럼 변경 작업

### 이슈

- 복합키로 구성된 pk에 timestamp가 포함되어 있어서 동시간 저장시 Duplicated entry ... 에러 발생
- 요구사항은 중복 저장 허용이므로 pk 에서 timestamp 를 빼고 별도 uuid 기반 pk 추가 필요

### 배포 flow

1. B팜 업데이트 시 id 칼럼 추가 (pk 가 아닌 일반 컬럼)
- B팜 -> A팜 DB동기화 중단
- `add column id varchar(50) not null default ''`
1. B팜 투입, A팜 제외
- id 가 '' 인 행 uuid 로 update
- `drop primary key` (기존 timestamp 복합키 drop)
- `add primary key (id)` 및 필요 인덱스 추가
- B -> A 동기화 재개
- 업데이트 된 B팜 투입 이후부터는 id 는 uuid 값으로 insert
1. A팜 투입