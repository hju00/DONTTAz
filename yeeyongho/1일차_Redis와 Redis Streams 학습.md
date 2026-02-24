# Redis와 Redis Streams 개념 정리

## 0. 학습 목표
이 글은 Redis와 Redis Streams를 개념 중심으로 정리하는 문서입니다.

- Redis의 정체성과 트레이드오프 이해
- Redis Streams의 동작 모델 이해
- Kafka/RabbitMQ/Redis Streams의 차이 이해
- 상황별 기술 선택 기준 정리

## 1. Redis
Redis(Remote Dictionary Server)는 데이터를 메모리(RAM)에 저장해 매우 빠른 읽기/쓰기 성능을 제공하는 오픈소스 인메모리 Key-Value 데이터 구조 저장소입니다.

- NoSQL DB로 분류
- 단일 스레드 이벤트 루프 기반의 예측 가능한 성능
- 다양한 자료구조 지원: String, List, Hash, Set, Sorted Set, Stream 등
- 캐시, 세션, 랭킹, 분산 락, Pub/Sub 등 다양한 용도

### 1-1. Redis는 DBMS로 볼 수 있을까?
Redis는 저장/조회/복제/영속화 기능을 제공하므로 DBMS 성격을 갖습니다.  
다만 설계 중심이 메모리이기 때문에 다음 트레이드오프가 있습니다.

- 데이터셋 크기가 메모리 제약을 받음
- 영속성 강화를 할수록 쓰기 성능 저하 가능
- 대용량 영구 데이터의 단독 주 저장소로는 신중한 설계 필요

그래서 실무에서는 RDBMS(MySQL/PostgreSQL)와 Redis를 함께 사용하는 조합이 흔합니다.

### 1-2. 영속성(Persistence) 방식
Redis는 대표적으로 두 가지 영속화 방식을 제공합니다.

- **RDB**: 시점(snapshot) 저장 방식, 복구는 빠르지만 마지막 스냅샷 이후 데이터 유실 가능
- **AOF**: 쓰기 명령 로그를 저장, 내구성은 높일 수 있으나 설정에 따라 오버헤드 증가

목표가 성능인지 내구성인지에 따라 RDB/AOF(또는 혼합)를 선택합니다.

## 2. Redis Streams
Redis Streams는 append-only 로그형 데이터 구조입니다. 메시지를 순서대로 쌓고, 소비자가 ID를 기준으로 읽는 방식입니다.

- 메시지는 Stream key 아래 연속적으로 저장
- 각 메시지는 고유 ID(시간 기반) 보유
- 소비자는 특정 ID 이후 메시지를 순차 소비 가능

### 2-1. 핵심 개념
- **Producer**: `XADD`로 메시지를 추가
- **Consumer**: `XREAD`/`XREADGROUP`으로 메시지를 읽음
- **Consumer Group**: 여러 소비자가 작업을 분담
- **ACK**: 처리 완료 메시지를 `XACK`로 확인
- **PEL(Pending Entries List)**: 전달됐지만 ACK되지 않은 메시지 추적

### 2-2. 전달 보장 특성
Redis Streams + Consumer Group은 일반적으로 **at-least-once** 처리 모델을 가집니다.  
즉, 장애 상황에서 중복 처리 가능성이 있으므로 소비자 로직은 멱등성(idempotency)을 고려해야 합니다.

## 3. Kafka, RabbitMQ, Redis Streams 비교
| 항목 | Kafka | RabbitMQ | Redis Streams |
|---|---|---|---|
| 주 포지션 | 이벤트 스트리밍 플랫폼 / 분산 로그 | 메시지 브로커 | Redis 내 스트림/큐 구조 |
| 핵심 모델 | Topic + Partition + Offset | Exchange + Queue + Binding | Stream + ID + Consumer Group |
| 메시지 보관 | Retention 기반 장기 보관 | 큐 중심 소비 | Stream 저장 + ID 조회 |
| 재처리/리플레이 | 매우 강함 | 제한적(목적 다름) | 가능(ID/PEL 기반) |
| 라우팅 유연성 | 중간 | 매우 강함 | 낮음~중간 |
| 운영 난이도 | 상대적으로 높음 | 중간 | 낮음~중간 |
| 대표 사용처 | 대규모 이벤트 파이프라인 | 작업 큐/복잡 라우팅 | 경량 큐/실시간 이벤트 |

## 4. 선택 기준
- 대규모 스트리밍, 장기 보관, 강한 리플레이 필요: **Kafka**
- 복잡한 라우팅/브로커 기능이 핵심: **RabbitMQ**
- 기존 Redis 기반에서 빠르게 큐/스트림이 필요: **Redis Streams**

## 5. 정리
Redis는 고성능 인메모리 데이터 저장소이며, Redis Streams는 그 위에서 동작하는 로그형 메시징 구조입니다.  
핵심은 "성능, 운영 복잡도, 재처리 요구사항"을 기준으로 기술을 선택하는 것입니다.
