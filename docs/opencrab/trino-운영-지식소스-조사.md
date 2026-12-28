# Trino 운영 지식소스 조사 (온톨로지 KB 구축용)

- 작성일: 2026-10-19
- 목적: Trino 운영 지식 온톨로지 KB를 만들 때 수집할 사이트를 고른다. 대상은 OpenCrab MetaOntology(subject / resource / evidence / concept / claim / community / outcome / lever / policy)이다.
- 이미 확보한 소스: [trinodb/trino](https://github.com/trinodb/trino), [docs.trino.io (current)](https://trinodb.github.io/docs.trino.io/current/)
- 아래는 위 두 곳 **외에** 추가로 수집할 소스이다.

우선순위 기준:
- **P1**: 공식 소스 또는 운영 근거로서 신뢰도가 높아 반드시 수집할 것
- **P2**: 벤더나 클라우드가 실전에서 얻은 튜닝 지식
- **P3**: 커뮤니티 소스나 사례(claim·evidence 보강용)

---

## 1. 공식 Trino 프로젝트 소스 (P1)

| 소스 | URL | 운영상 가치 | 수집 방식 |
|---|---|---|---|
| Trino 공식 문서 (trino.io 미러) | https://trino.io/docs/current/ | docs.trino.io와 같은 내용이다. 버전별 경로 `/docs/<버전>/`가 있어 버전 차이를 비교할 수 있다 | HTML 크롤 |
| Release notes | https://trino.io/docs/current/release.html | 버전마다 바뀐 설정 속성, deprecated 항목, 호환성이 깨지는 변경. 업그레이드 리스크 판단의 핵심 자료 | 버전별 페이지 크롤 |
| Trino 블로그 | https://trino.io/blog/ | 기능 설계 배경(예: Tardigrade/FTE), 사용자 사례, 연간 회고 | 글 단위 크롤 |
| Trino Community Broadcast | https://trino.io/broadcast/episodes | 에피소드별 주제 노트(Gateway, Iceberg, 보안, 관측성 등)와 영상 | 에피소드 페이지 크롤 |
| Trino Summit / Trino Fest 발표자료 | https://trino.io/blog/ (행사 recap 글), `trino.io/assets/blog/trino-fest-*/*.pdf` | 대규모 운영 사례(예: Quora의 장기 실행 워커 성능 저하, Salesforce의 운영 모니터링), 관측성 발표 [observing-trino.pdf](https://trino.io/assets/blog/trino-fest-2024/observing-trino.pdf) | PDF 파싱 |
| Trino 커뮤니티 페이지 / Slack | https://trino.io/community, https://trino.io/slack | Slack은 운영 Q&A가 가장 많이 오가는 채널이다(#troubleshooting 등). 공개 크롤은 불가능하다 | 수동 큐레이션 |
| GitHub Issues / PR | https://github.com/trinodb/trino/issues | 알려진 버그, 재현 조건, 워크어라운드. 장애 패턴과 해결책을 뽑아낼 수 있다 | GitHub API (label: bug, performance) |
| Helm charts | https://github.com/trinodb/charts (Helm repo: https://trinodb.github.io/charts) | `trino`, `trino-gateway` 차트의 values.yaml(리소스, JVM, catalog, 보안 설정 키) | Git clone 후 values.yaml 파싱 |
| K8s 설치 문서 | https://trino.io/docs/current/installation/kubernetes.html | Helm 기반 표준 배포 절차 | HTML |
| Trino Gateway 문서 | https://trinodb.github.io/trino-gateway/ | 다중 클러스터 LB/라우팅. Quick start, Installation, Operation, Security, Routing rules, Routing logic, Gateway API, Backend tags | HTML 크롤 |
| Trino Gateway 소스 | https://github.com/trinodb/trino-gateway | 라우팅 규칙 엔진(MVEL/외부 서비스), 헬스체크 구현, 릴리스 노트 | Git |
| Trino: The Definitive Guide (O'Reilly, 2판) | https://trino.io/trino-the-definitive-guide.html (무료 PDF 안내), [O'Reilly](https://oreilly.com/library/view/trino-the-definitive/9781098107703) | 프로덕션 장(章): Web UI 모니터링, 쿼리 튜닝, 메모리 관리, task concurrency, 워커 스케줄링, exchange 버퍼, JVM, resource group | PDF (라이선스 확인 필요) |

### 공식 문서에서 운영 핵심 페이지만 따로 뽑은 목록 (concept·lever 추출 1순위)

| 영역 | URL |
|---|---|
| Fault-tolerant execution | https://trino.io/docs/current/admin/fault-tolerant-execution.html |
| Query resiliency(설치 관점) | https://trino.io/docs/current/installation/query-resiliency.html |
| OpenMetrics(/metrics, Trino 407 이상) | https://trino.io/docs/current/admin/openmetrics.html |
| Dynamic filtering | https://trino.io/docs/current/admin/dynamic-filtering.html |
| OPA access control | https://trino.io/docs/current/security/opa-access-control.html |
| Ranger access control | https://trino.io/docs/current/security/ranger-access-control.html (예전 경로 `apache-ranger-access-control.html`은 현재 이 페이지로 리다이렉트됨) |
| 그 밖의 admin 영역 | `admin/properties-*.html`(메모리, 스필, exchange, task, 쿼리 관리), `admin/resource-groups.html`, `admin/spill.html`, `admin/graceful-shutdown.html`, `admin/event-listeners-*.html`, `admin/jmx.html`, `security/*` |

---

## 2. 쿠버네티스·배포 운영 (P1~P2)

| 소스 | URL | 운영상 가치 |
|---|---|---|
| Stackable Operator for Trino | https://docs.stackable.tech/home/26.3/trino/ (stable), https://docs.stackable.tech/home/nightly/trino/ | `TrinoCluster`/`TrinoCatalog` CRD, 지원 Trino 버전 매트릭스(26.3: 479, 477 LTS), OPA 연동 데모, Graceful shutdown, 오토스케일 관련 운영 패턴 |
| Arenadata ADH Trino 문서 | https://docs.arenadata.io/en/ADH/current/trino/trino-k8s.html, [FTE 설정 how-to](https://docs.arenadata.io/en/ADH/current/how-to/trino/fault-tolerant-execution.html), [Ranger 정책](https://docs.arenadata.io/en/ADH/current/tutorials/security/adps/ranger-trino-policy.html) | K8s 설치, FTE 설정, Ranger 정책 실무 절차 |
| Acceldata ODP Trino 문서 | [capacity planning](https://docs.acceldata.io/odp/documentation/trino-capacity-planning), [Gateway 설치](https://docs.acceldata.io/odp/documentation/install-trino-gateway), [routing rules](https://docs.acceldata.io/odp/documentation/routing-rules), [Pulse 모니터링](https://docs.acceldata.io/pulse/documentation/trino) | 용량 산정 경험칙(워커당 64GB 이상, 20노드 초과 시 전용 coordinator, scale-out 우선), Gateway 규칙 예시 |
| Yandex Managed Trino | https://yandex.cloud/en/docs/managed-trino/concepts/retry-policy | retry-policy(QUERY/TASK) 개념을 정리한 문서 |

---

## 3. 벤더·클라우드 튜닝 지식 (P2)

| 소스 | URL | 운영상 가치 |
|---|---|---|
| Starburst docs: 성능 튜닝 | https://docs.starburst.io/latest/admin-topics/performance-tuning | 클러스터 및 머신 사이징, 메모리 할당, shared join hash(영상 강좌 기반) |
| Starburst docs: 쿼리 성능 | https://docs.starburst.io/introduction/query-performance.html | 쿼리 레벨 최적화 체크리스트 |
| Starburst docs: 아키텍처 | https://docs.starburst.io/introduction/architecture.html | Coordinator는 피크 부하 기준으로 사이징하고, 워커 풀은 scale-out |
| Starburst Gateway routing rules | https://dell.starburst.io/474-e/admin/starburst-gateway/routing-rules.html (`docs.starburst.io/latest/...` 경로는 2026-10 기준 404) | trino-gateway와 같은 규칙 엔진. `rulesRefreshPeriod`, 파싱에 실패하면 `X-Trino-Routing-Group` 헤더로 폴백 |
| Starburst 영상: cluster sizing | https://docs.starburst.io/videos/2020-09-09-cluster-sizing-and-performance-video | 노드 사이징, 메모리, task concurrency, JVM, 옵티마이저 튜닝(Dain Sundstrom 강연) |
| Starburst 블로그 | https://www.starburst.io/blog/ (예: [Iceberg 성능 best practice](https://www.starburst.io/blog/best-practices-for-optimizing-apache-iceberg-performance), [capacity management](https://starburst.io/blog/solving-capacity-management-problems-for-trino-clusters)) | Iceberg/lakehouse 운영, 용량 관리 |
| Amazon EMR: Trino best practices | https://docs.aws.amazon.com/emr/latest/ReleaseGuide/emr-trino-advanced.html | 메모리(`query.max-memory`, `query.max-memory-per-node`, `memory.heap-headroom-per-node`), spill, 파티셔닝, dynamic filtering |
| Amazon EMR: 성능 개선 핵심 영역 | https://docs.aws.amazon.com/emr/latest/ReleaseGuide/emr-trino-performance-areas.html | 통계 수집(ANALYZE / SHOW STATS)과 CBO |
| Amazon EMR: 스케일링 시 흔한 문제 | https://docs.aws.amazon.com/emr/latest/ReleaseGuide/emr-trino-common-issues.html | S3 503 SlowDown(small files), 재시도 한도, 파일 크기 최적화. **장애 증상과 원인, 조치가 한 묶음으로 정리된 소스** |
| Amazon EMR: Ranger Trino plugin | https://docs.aws.amazon.com/emr/latest/ManagementGuide/emr-ranger-trino.html | Ranger 2.0 이상, deny 정책 지원 |
| The New Stack 튜닝 팁 | https://thenewstack.io/speed-trino-queries-with-these-performance-tuning-tips/ | 일반 쿼리 튜닝 요약 |

---

## 4. 모니터링·관측성 (P1~P3)

| 소스 | URL | 운영상 가치 |
|---|---|---|
| Trino OpenMetrics 공식 문서 | https://trino.io/docs/current/admin/openmetrics.html | `/metrics` 엔드포인트, Prometheus 스크레이프 설정 |
| Grafana 대시보드: Trino Cluster JMX (ID 20208) | https://grafana.com/grafana/dashboards/20208-trino-cluster-jmx | K8s 환경용 JMX exporter 화이트리스트와 패널 정의. **메트릭 이름과 MBean 사전**으로 쓸 수 있다 |
| nil1729/trino-jmx-monitoring | https://github.com/nil1729/trino-jmx-monitoring | JMX exporter, Prometheus, Grafana 로컬 구성 예제 |
| Trino Fest 2024 "Observing Trino" | https://trino.io/assets/blog/trino-fest-2024/observing-trino.pdf | OpenMetrics와 JMX exporter 비교, 관측 지표 선정 |
| DevGenius: Prometheus+Grafana로 Trino 모니터링 | https://blog.devgenius.io/monitoring-trino-and-starburst-with-prometheus-and-grafana-a-comprehensive-guide-44eb1f5e864f | 실전 구성 가이드(유료 회원 글) |

---

## 5. 보안·거버넌스 (P1~P2)

| 소스 | URL | 비고 |
|---|---|---|
| OPA access control | https://trino.io/docs/current/security/opa-access-control.html | `access-control.name=opa`, `opa.policy.uri`, `opa.allow-permission-management-operations` |
| Ranger access control | https://trino.io/docs/current/security/ranger-access-control.html | 컬럼 마스킹, row filter, 감사 로그. Ranger 2.5.0 이상에 Trino 서비스 정의가 포함됨 |
| Privacera Trino connector | https://docs.privacera.com/connectors/trino/access/index.html | 상용 Ranger 계열 정책 관리 |
| OPA 공식 문서 | https://www.openpolicyagent.org/docs/ | Rego 정책 작성과 번들 배포 |
| Keycloak 문서 | https://www.keycloak.org/documentation | OAuth2/OIDC 연동(내부 문서 04번, trino-480-keycloak 가이드와 연결됨) |

---

## 6. 커뮤니티 Q&A·장애 사례 (P3)

| 소스 | URL | 활용 |
|---|---|---|
| Trino Slack | https://trino.io/slack | 회원 13k 이상. 운영 Q&A가 가장 많다. 공개 아카이브가 없으므로 질문과 답을 수동으로 claim 큐레이션한다 |
| Starburst 커뮤니티 포럼 | https://www.starburst.io/community/forum/ | Slack의 하이라이트 질문이 교차 게시됨(TrinoSlackHighlights) |
| Stack Overflow `trino` 태그 | https://stackoverflow.com/questions/tagged/trino | 에러 메시지별 해결책. Stack Exchange API로 수집 가능 |
| GitHub Discussions / Issues | https://github.com/trinodb/trino/issues | 버그와 성능 회귀 이력 |
| DrDroid 진단 페이지 | https://drdroid.io/stack-diagnosis/trino-encountering-unsupported-operation-error-in-trino (trino 관련 글 예시. 루트 경로는 404) | 에러 메시지를 원인과 조치로 매핑한 정리. 품질 편차가 크므로 검증용으로만 쓴다 |

---

## 7. 연관 생태계 (커넥터·스토리지, P2)

Trino 장애의 상당수는 커넥터와 외부 스토리지 쪽에서 발생한다. 커넥터별로 다음을 수집한다.

| 영역 | 소스 |
|---|---|
| Apache Iceberg | https://iceberg.apache.org/docs/latest/ (maintenance: expire_snapshots, rewrite_data_files), Trino Iceberg 커넥터 문서 `connector/iceberg.html` |
| Hive Metastore / Hive 커넥터 | Trino `connector/hive.html`, `object-storage/*.html`(S3, GCS, Azure, HDFS 파일시스템 설정) |
| Delta Lake | Trino `connector/delta-lake.html` |
| Trino 블로그: 날짜 술어와 Iceberg 파티션 프루닝 | https://trino.io/blog/2023/04/11/date-predicates |
| Fault-tolerant execution 출시 글 | https://trino.io/blog/2022/05/05/tardigrade-launch |

---

## 8. 내부 소스 (이미 보유한 운영 근거)

`/home/ubuntu/work/trino/trino-k8s/docs/` 에는 실제 운영 결과물이 있다. 이것을 **evidence/outcome 공간의 1차 근거**로 넣으면 외부 소스의 claim과 교차 검증할 수 있다.

- 튜닝 계획: `03-*-tuning-plan.md`(노드, JVM, 디스크 스필, 커넥터), `Trino 메모리/네트워크 성능 최적화 분석.md`
- 거버넌스: `05-resource-groups-quota.md`, `06-opa-monitoring.md`, `06-ranger-monitoring.md`, `04-keycloak-oauth2.md`
- 운영과 장애: `07-operations-guide.md`, `10-trino운영시문제점과해결방법.md`, `11-*failure-drill*.md`
- 버전: `trino-479-480-481-release-notes.md`
- 게이트웨이: `08-trino-gateway.md`

---

## 9. OpenCrab 온톨로지 매핑안

| MetaOntology 공간 | Trino 운영 KB에서의 노드 예시 | 주 소스 |
|---|---|---|
| **subject** | 운영자, 플랫폼팀, 사용자 그룹(LDAP/Keycloak group), 테넌트 | 내부 문서, 보안 문서 |
| **resource** | Coordinator, Worker, Catalog(Hive/Iceberg/…), Trino Gateway, Helm chart, Exchange storage(S3), Metastore | 공식 문서, charts, Stackable |
| **evidence** | 문서 페이지, 릴리스 노트 항목, GitHub issue, Grafana 패널, failure-drill 결과 | 전체(URL을 provenance로 기록) |
| **concept** | Spill, Dynamic filtering, FTE(retry-policy QUERY/TASK), Resource group, CBO/통계, Memory pool, Exchange, Graceful shutdown | 공식 admin 문서, Definitive Guide |
| **claim** | "워커당 64GB 이상 권장", "small files는 S3 503을 유발", "24시간 이상 실행된 워커는 CPU 효율이 떨어짐" | 벤더 문서, Trino Summit 사례, Slack/SO |
| **community** | Trino OSS, Starburst, AWS EMR, Stackable, Slack 채널 | 커뮤니티 페이지 |
| **outcome** | 쿼리 지연, OOM 실패율, 클러스터 비용, 가용성 | 메트릭, 내부 drill |
| **lever** | 설정 속성(`query.max-memory`, `query.max-memory-per-node`, `memory.heap-headroom-per-node`, `spill-enabled`, `retry-policy`, `task.concurrency`, JVM `-Xmx`, `opa.policy.uri`), 라우팅 규칙, 워커 수 | 공식 properties 문서, EMR, Helm values |
| **policy** | OPA Rego 정책, Ranger 정책, Resource group 선택 규칙, Gateway routing rule | 보안 문서, 내부 05/06 문서 |

권장 엣지 패턴 예시(manifest의 META_EDGES에 맞춰 검증할 것):
- `lever --affects--> outcome` (예: `spill-enabled` → OOM 실패율 감소, 지연 증가)
- `claim --supported_by--> evidence` (벤더 권장값을 내부 drill 결과로 뒷받침)
- `concept --applies_to--> resource` (FTE → Exchange storage(S3))
- `policy --governs--> resource` (OPA 정책 → Catalog/Schema)

---

## 10. 수집 우선순위 및 방법 제안

1. **P1 크롤(CrabHarness worker)**: trino.io docs의 `admin/*`, `security/*`, `connector/*`, `release/*`, Trino Gateway docs, charts의 values.yaml. 설정 속성 표를 lever 노드로 구조화해 추출한다(속성명, 기본값, 타입, 도입·폐기 버전).
2. **P1 릴리스 노트 파싱**: 버전마다 "속성 추가/삭제/이름 변경"을 evidence로 넣고 lever 노드에 버전 범위를 표시한다. 업그레이드 영향 질의에 쓴다.
3. **P2 벤더 문서**: EMR, Starburst, Stackable. 같은 lever에 대한 권장값을 claim으로 넣고 출처별로 구분한다.
4. **P2 모니터링 사전**: Grafana 20208 JSON과 OpenMetrics 메트릭 이름으로 outcome과 메트릭을 매핑한다.
5. **P3 장애 Q&A**: GitHub issues(label: bug/performance)와 Stack Overflow `trino` 태그에서 "증상 → 원인 → 조치" 삼중항을 claim으로 넣는다.
6. **내부 근거 연결**: trino-k8s/docs의 drill 결과와 튜닝 계획을 evidence/outcome으로 넣고, 외부 claim과 `supported_by`/`contradicts`로 연결한다.

주의사항:
- Definitive Guide PDF, DevGenius 글은 라이선스와 유료 여부를 확인한 뒤 수집한다.
- 벤더 문서(Starburst SEP, EMR)에는 해당 배포판에만 있는 속성이 섞여 있다. OSS Trino와 구분할 수 있도록 `community` 태그를 달아야 한다.
- Ranger 문서의 예전 경로 `apache-ranger-access-control`은 현재 `ranger-access-control`로 리다이렉트된다(Trino 484 기준). 구버전 클러스터는 `access-control.name` 값이 다를 수 있으므로 버전별로 확인해야 한다.
- Grafana 대시보드 ID는 커뮤니티 기여물이라 Trino 버전 호환성을 따로 검증해야 한다.
