---
name: trino-kafka-completed-event-review
description: Trino Kafka event listener에서 QueryCompletedEvent(complete 이벤트)가 Kafka에 도착하지 않는 원인을 소스·설정·로그·JMX로 검토할 때 사용 (excluded-fields 설정 포함).
---

# Trino Kafka complete 이벤트 유실 검토 가이드

목표: "complete 이벤트가 Kafka 토픽에 없다"는 증상에 대해, 이벤트가 **어느 단계에서 빠졌는지** 근거(코드 위치, 설정값, 로그, JMX 수치)와 함께 특정한다.

기준 버전 분석: Trino 482 (태그 커밋 `f04d222`). 다른 버전이면 반드시 해당 태그 소스로 아래 체크포인트를 다시 확인한다. 기억에 의존해 결론 내리지 않는다.

## 0. 입력 수집

사용자에게서(없으면 저장소/환경에서) 다음을 확보한다. 없는 항목은 "미확인"으로 표시하고 진행한다.

- Trino 버전 (`SELECT version()` 또는 배포 이미지 태그)
- `etc/kafka-event-listener.properties` 전체 (비밀값은 마스킹)
- `event-listener.config-files` 값 (다른 리스너 동시 사용 여부)
- Kafka broker `message.max.bytes`, 대상 토픽 `max.message.bytes`
- coordinator 로그 (시작 시점 + 문제 쿼리 종료 시점)
- JMX 값: `trino.plugin.eventlistener.kafka:*` 의 `CompletedEvent*` 카운터
- 유실된 쿼리 예시 query id, 쿼리 특성 (복잡도, 실패 여부, 실행 시간)

## 1. 해당 버전 소스 확보

```bash
git clone --depth 1 --branch <VERSION> --filter=blob:none --sparse https://github.com/trinodb/trino.git trino
cd trino
git sparse-checkout set \
  plugin/trino-kafka-event-listener \
  core/trino-spi/src/main/java/io/trino/spi/eventlistener \
  core/trino-main/src/main/java/io/trino/event \
  core/trino-main/src/main/java/io/trino/eventlistener
```

## 2. 이벤트 경로별 체크포인트

이벤트 흐름: `QueryMonitor.queryCompletedEvent` → `EventListenerManager.doQueryCompleted` → `KafkaEventListener.queryCompleted` → `KafkaEventPublisher.publishCompletedEvent` → `KafkaRecordBuilder.buildCompletedRecord` → `kafkaProducer.send()` callback.

각 단계에서 아래를 코드로 확인하고, 버전 차이가 있으면 기록한다.

### A. 코어 (trino-main)
- `EventListenerManager.doQueryCompleted`: `queryCompletedEventProvider.apply(...)`가 `try` 밖에 있는지. 482에서는 밖에 있음 → 이벤트 객체 생성 중 예외 시 **모든 리스너**가 이벤트를 못 받음.
- 리스너 내부 동기 예외는 `catch (Throwable)` 후 `Failed to publish QueryCompletedEvent for query %s` WARN 로 끝남.
- `QueryMonitor.createQueryMetadata`: `payload`가 `memoize(...)` Supplier 로 지연 생성되는지 (482: 지연). `QueryMonitorConfig.maxOutputStageJsonSize` 초과 시 payload 는 `Optional.empty()`.
- `createTextQueryPlan` / `createJsonQueryPlan`: 예외 시 plan 만 비우고 이벤트는 계속 생성됨 (유실 원인 아님).

### B. 리스너 초기화 (`KafkaEventListener`, `KafkaEventPublisher` 생성자)
- `publish-completed-event=false` → 무조건 미발행.
- `completed-event.topic` 미지정 → 토픽명 `""` → 모든 send 실패 (`...SendFailureOther`).
- 시작 시 `partitionsFor(topic)` 연결 확인 실패 + `terminate-on-initialization-failure=false` → publisher `null` → **로그 없이 영구 no-op**. 시작 로그 `Failed to initialize Kafka publisher.` 확인.
- 연결 확인 토픽은 `publish-created-event`가 true 면 created 토픽임에 주의 (completed 토픽 문제는 시작 시 드러나지 않음).

### C. 레코드 생성 (`KafkaRecordBuilder`)
- `excluded-fields`는 Jackson `serializeAllExcept`를 `Object.class` mixin 으로 적용 → **필드 이름 기준, 모든 중첩 깊이**에 적용.
- 제외 필드는 getter 미호출 → `payload` 제외 시 payload 생성 자체가 생략됨. `payload` 제외는 유실 원인이 아니다 (`TestKafkaRecordBuilder`가 이 설정으로 검증).
- 제외 필드는 null 이 아니라 **키 자체가 생략**됨 (설정 설명과 다름) → consumer 스키마/파싱 실패로 "없는 것처럼" 보일 수 있음. consumer 쪽도 확인 대상.
- 직렬화 예외 → `unable to build QueryCompletedEvent` WARN, `CompletedEventBuildFailure` 증가.

### D. 전송 (`kafkaProducer.send` callback)
- 크기 제한 2단계:
  - producer: 압축 전 크기 > `max-request-size`(기본 5MB) → `RecordTooLargeException`
  - broker: zstd 압축 후 크기 > `message.max.bytes` / 토픽 `max.message.bytes`(기본 ~1MB) → 거부
  - 기본값 조합이면 1~5MB 구간 이벤트가 broker 에서 실패.
- `payload` 제외 후에도 큰 필드: `query`, `plan`, `jsonPlan`, `operatorSummaries`, `planNodeStatsAndCosts`, `failureInfo`, `ioMetadata`.
- 타임아웃: `request-timeout`(기본 10s) → `CompletedEventSendFailureTimeout`.
- 모든 send 실패는 비동기 callback 의 WARN `failed to send QueryCompletedEvent for query id: %s. Uncompressed message size: %s` 로만 남음.
- producer close 이후(shutdown) send → 동기 예외 → 코어 WARN. 강제 종료 시 버퍼 내 메시지 유실 가능.

## 3. 진단 판정표

JMX 카운터로 단계를 먼저 좁힌다.

| 관찰 | 판정 | 다음 확인 |
|---|---|---|
| `CompletedEventReceived` 가 증가하지 않음 | 리스너 미도달 | B(초기화/no-op), A(코어 예외), 설정 파일 로딩 |
| `Received` 증가, `BuildFailure` 증가 | 직렬화 실패 | C, WARN 스택트레이스 |
| `SendFailureTooLarge` 증가 | 크기 초과 | D 크기 제한, 쿼리 특성 |
| `SendFailureTimeout` 증가 | broker 지연/장애 | broker 상태, `request-timeout` |
| `SendFailureOther` 증가 | 토픽/권한/기타 | 토픽명 공백 여부, ACL, 로그 예외 타입 |
| `Received` == `SuccessfulDispatch` | Trino 측 정상 | consumer 측 (키 누락 파싱, 필터링, 오프셋) |

로그 grep 패턴:

```bash
grep -E "Failed to initialize Kafka publisher|Creating Kafka publisher|unable to build QueryCompletedEvent|failed to send QueryCompletedEvent|Failed to publish QueryCompletedEvent" server.log
```

`Creating Kafka publisher` 로그에 실제 적용된 topics / excluded fields / config overrides 가 찍히므로 설정이 의도대로 로딩됐는지 여기서 확인한다.

## 4. 크기 원인 의심 시 추가 확인

- 유실 쿼리의 `system.runtime.queries` 또는 UI 의 plan 크기, stage/operator 수를 확인.
- 로그의 `Uncompressed message size` 값과 `max-request-size`, broker 한도를 비교.
- 권고 조치 (사용자에게 선택지로 제시):
  1. broker/토픽 `max.message.bytes` ≥ `max-request-size` 로 맞춤
  2. `excluded-fields`에 `plan,jsonPlan,operatorSummaries,planNodeStatsAndCosts` 추가 (이름 기준 전역 적용 주의)
  3. `max-request-size` 상향 (broker 한도와 함께)

## 5. 결과 보고 형식

사용자에게 다음 구조로 보고한다.

1. **결론**: 유실 단계와 원인 (확정 / 가능성 높음 / 미확인 구분)
2. **근거**: 코드 위치(파일·메서드, 버전 태그), 설정값, 로그 라인, JMX 수치
3. **배제한 원인**: 예) `payload` 제외 설정 — 근거와 함께
4. **조치안**: 우선순위 순, 각 조치의 부작용 (예: 필드 제외 시 consumer 영향)
5. **추가로 필요한 정보**: 판정을 확정하는 데 부족한 입력

원칙:
- 소스를 직접 읽지 않은 버전에 대해 482 결론을 그대로 적용하지 않는다.
- 재현/빌드하지 않았다면 "코드 분석 기반"임을 명시한다.
- 출처 링크는 `https://github.com/trinodb/trino/blob/<VERSION>/<path>` 형식으로 단다.
