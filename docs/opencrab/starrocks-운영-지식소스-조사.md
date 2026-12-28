# StarRocks 운영 지식소스 조사 (온톨로지 KB 구축용)

- 작성일: 2026-10-21
- 목적: StarRocks 운영 지식 온톨로지 KB를 만들 때 수집할 사이트를 고른다. 대상은 OpenCrab MetaOntology(subject / resource / evidence / concept / claim / community / outcome / lever / policy)이다.
- 이미 확보한 소스: [StarRocks/starrocks](https://github.com/starrocks/starrocks), [docs.starrocks.io 소개](https://docs.starrocks.io/docs/introduction/)
- 아래는 위 두 곳 **외에** 추가로 수집할 소스이다. Trino KB([trino-운영-지식소스-조사.md](./trino-운영-지식소스-조사.md))와 같은 구조로 정리했다.
- URL은 2026-10-21에 모두 접속 확인했다. 공식 문서는 `Latest-4.1` 기준이다.

우선순위 기준:
- **P1**: 공식 소스 또는 운영 근거로서 신뢰도가 높아 반드시 수집할 것
- **P2**: 벤더나 클라우드가 실전에서 얻은 튜닝 지식
- **P3**: 커뮤니티 소스나 사례(claim·evidence 보강용)

StarRocks는 Trino와 달리 **자체 저장소를 가진 MPP OLAP DB**다. 그래서 운영 지식의 축이 다르다. 적재(Stream/Routine Load)와 compaction, 테이블 설계(파티션·버킷·테이블 모델), FE 메타데이터 HA, shared-data(저장·연산 분리) 캐시가 핵심이고, 이 축을 중심으로 소스를 골랐다.

---

## 1. 공식 StarRocks 프로젝트 소스 (P1)

| 소스 | URL | 운영상 가치 | 수집 방식 |
|---|---|---|---|
| 공식 문서 전체 색인 (LLM용) | https://docs.starrocks.io/llms.txt, https://docs.starrocks.io/docs/administration/llms.txt | 문서 사이트의 기계 판독용 페이지 목록. 섹션별 `llms.txt`가 있어(administration, loading, faq 등) 크롤 대상 URL을 정확히 뽑을 수 있다 | 텍스트 파싱 → URL 목록 |
| Release notes 4.1 / 4.0 / 3.5 | https://docs.starrocks.io/releasenotes/release-4.1/, https://docs.starrocks.io/releasenotes/release-4.0/, https://docs.starrocks.io/releasenotes/release-3.5/ | 버전별 동작 변경, 파라미터 추가·제거, 업그레이드 주의사항 | 버전별 페이지 크롤 |
| Kubernetes Operator release notes | https://docs.starrocks.io/releasenotes/starrocks-kubernetes-operator/ | operator/Helm chart 변경 이력(예: `logStorageSize=0`이면 PVC 미생성, `watchNamespace`) | HTML |
| 업그레이드 / 다운그레이드 절차 | https://docs.starrocks.io/docs/deployment/manage_deployment/upgrade/, https://docs.starrocks.io/docs/deployment/manage_deployment/downgrade/ | 중간 버전 릴리스 노트 필독, 마이너 버전 순차 업그레이드 권장, shared-nothing ↔ shared-data 전환 불가 | HTML |
| 클러스터 사이징·사전 요건 | https://docs.starrocks.io/docs/deployment/preparation/plan_cluster/, https://docs.starrocks.io/docs/deployment/preparation/deployment_prerequisites/, https://docs.starrocks.io/docs/deployment/preparation/environment_configurations/ | FE/BE 노드 수와 사양, OS 커널·ulimit·swap 설정 체크 | HTML |
| Shared-data 배포와 기능 지원 범위 | https://docs.starrocks.io/docs/deployment/deploy_shared_data_manually/, https://docs.starrocks.io/docs/deployment/feature-support-shared-data/ | 저장·연산 분리 구성(S3/MinIO/HDFS/Azure/GCS), shared-data에서 지원되지 않는 기능 목록 | HTML |
| K8s 배포 (Operator / Helm) | https://docs.starrocks.io/docs/deployment/sr_operator/, https://docs.starrocks.io/docs/deployment/helm/ | `StarRocksCluster` CRD, `kube-starrocks` 차트(operator + starrocks 서브차트) | HTML |
| starrocks-kubernetes-operator 저장소 | https://github.com/StarRocks/starrocks-kubernetes-operator, [values.yaml](https://raw.githubusercontent.com/StarRocks/starrocks-kubernetes-operator/main/helm-charts/charts/kube-starrocks/values.yaml) | FE/BE/CN 리소스, 설정 오버라이드 키, 스토리지, 서비스 설정의 전체 목록. **내부 ArgoCD 가이드의 기준 버전은 v1.11.7** | Git clone 후 values.yaml 파싱 |
| GitHub Issues / Discussions | https://github.com/StarRocks/starrocks/issues, https://github.com/StarRocks/starrocks/discussions | 알려진 버그, 재현 조건, 워크어라운드. BE OOM, compaction 지연, CBO 플랜 회귀 등 | GitHub API (label: `type/bug`, `area/compaction`, `area/memory` 등) |
| StarRocks 블로그 | https://www.starrocks.io/blog | 모니터링·알림 가이드 3부작, compaction 모범 사례, Iceberg 메타데이터 가속, 사용자 사례(Trip.com, Airbnb, Pinterest) | 글 단위 크롤 |
| Slack 커뮤니티 | https://try.starrocks.com/join-starrocks-on-slack | 운영 Q&A. 공개 아카이브가 없어 수동 큐레이션 | 수동 |
| 커뮤니티 포럼 (Discourse) | https://forum.starrocks.io/ (호스팅: `starrocks.hosted-by-discourse.com`) | 제품 공지·릴리스 노트 카테고리, Infrastructure and Operations 카테고리. 장애 진단 자료 체크리스트, HA 설계 글, "too many tablet versions" 스레드 등 | Discourse JSON API (`/latest.json`, `/t/<id>.json`). **이 서버에서는 DNS 해석이 실패했으므로 수집 환경에서 접속을 먼저 확인할 것** |

### 공식 문서에서 운영 핵심 페이지만 따로 뽑은 목록 (concept·lever 추출 1순위)

모두 `https://docs.starrocks.io/docs/` 아래 경로다.

| 영역 | 경로 | 비고 |
|---|---|---|
| FE 파라미터 | `administration/configuration/FE_parameters/` (+ `FE_parameters/{log_server_meta,user_query_loading,stats_storage,shared_lake_other}/`) | FE `fe.conf` 전체 사전. `ADMIN SET FRONTEND CONFIG`로 바꿀 수 있는 동적 항목 표시 |
| BE 파라미터 | `administration/configuration/BE_parameters/` (+ `BE_parameters/{log_server_meta,query_loading,stats_storage,shared_lake_other}/`) | BE/CN `be.conf` 전체 사전. `mem_limit`, compaction 스레드, 적재 메모리 등 |
| 시스템 변수 (세션) | `sql-reference/System_variable/` | `query_mem_limit`, `pipeline_dop`, `enable_spill`, `query_timeout` 등 세션 레버 |
| 메모리 관리 | `administration/management/resource_management/Memory_management/` | BE `mem_limit`(기본 90%), 적재·쿼리·compaction 메모리 분배 |
| 리소스 그룹 | `administration/management/resource_management/resource_group/` | `cpu_weight` / `exclusive_cpu_cores`(v3.3.5+ 하드 리밋), `mem_limit`, classifier |
| 쿼리 큐 | `administration/management/resource_management/query_queues/` | 동시성·자원 임계치 도달 시 큐잉(v2.5+) |
| 쿼리 관리 / 대형 쿼리 감시 | `administration/management/resource_management/Query_management/`, `administration/management/monitor_manage_big_queries/` | `query_timeout`, 스캔 행 수·CPU 시간 상한, `KILL` |
| Spill to disk | `administration/management/resource_management/spill_to_disk/` | `enable_spill`, `spill_mode`, 스필 경로 |
| 리소스 격리 FAQ | `faq/resource_isolation_faq/` | 리소스 그룹 자주 묻는 질문 |
| Shared-data compaction | `administration/management/compaction/` | Compaction Score, `lake_compaction_score_selector_min_score`(기본 10), `lake_compaction_max_tasks`, 수동 `ALTER TABLE ... COMPACT` |
| 적재 주의사항 | `loading/loading_introduction/loading_considerations/` | `load_process_max_memory_limit_*`, 적재 타임아웃(`max_load_timeout_second` 기본 3일) |
| Stream Load / Routine Load | `loading/StreamLoad/`, `loading/kafka/RoutineLoad/` | 배치 크기·빈도, 태스크 동시성이 버전 수를 결정 |
| 적재 FAQ | `faq/data_migration/loading/Loading_faq/` | **"too many tablet versions" 원인과 compaction 파라미터 조치** |
| 배포 FAQ / SQL FAQ | `faq/Deploy_faq/`, `faq/Sql_faq/` | FE 기동 실패(시계 편차 5초 이상 등), 쿼리 오류 |
| 모니터링·알림 | `administration/management/monitoring/`, `monitoring/metrics/`, `monitoring/metrics-shared-data/`, `monitoring/metrics-materialized_view/`, `monitoring/alert/` | Prometheus 스크레이프(FE 8030, BE 8040), 메트릭 사전(`metric_details/` a-c ~ t-z), 알림 규칙 |
| 로그 / 프로세스 프로파일 | `administration/management/logs/`, `administration/management/proc_profile/` | `fe.log`, `fe.audit.log`, `be.INFO`, BE pstack/perf |
| 감사 로그 (AuditLoader) | `administration/management/audit_loader/` | `fe.audit.log`를 테이블로 적재. `queryType=slow_query` |
| 백업·복원 / 클러스터 스냅샷 / 메타데이터 복구 | `administration/management/Backup_and_restore/`, `administration/management/cluster_snapshot/`, `administration/Meta_recovery/` | `BACKUP`/`RESTORE`, shared-data 클러스터 스냅샷(`cluster_snapshot.yaml`, `--cluster_snapshot`), FE 메타 복구 시나리오 |
| 확장·축소 / 블랙리스트 / 복제본 | `administration/management/Scale_up_down/`, `administration/management/BE_blacklist/`, `administration/management/resource_management/Replica/`, `resource_management/Load_balance/` | FE/BE/CN 증설·퇴역(decommission), 장애 BE 격리, 태블릿 복제본 균형 |
| Graceful exit | `administration/management/graceful_exit/` | BE/CN 종료 시 진행 중 쿼리 처리 |
| 테이블 설계 | `table_design/StarRocks_table_design/`, `table_design/table_types/`, `table_design/data_distribution/` | Duplicate/Aggregate/Unique/Primary Key 모델, 파티션·버킷·태블릿 수 |
| 모범 사례 | `best_practices/overview/`, `best_practices/partitioning/`, `best_practices/bucketing/`, `best_practices/table_clustering/`, `best_practices/primarykey_table/`, `best_practices/audit_log_resource_group/`, `best_practices/fe_memory_troubleshooting/`, `best_practices/authentication_authorization/` | 파티션·버킷 수 산정, PK 테이블 인덱스(persistent index), **FE 메모리 트러블슈팅**, 감사 로그로 리소스 그룹 설계 |
| 쿼리 튜닝 | `best_practices/query_tuning/` (8개 하위 페이지: `query_plan_intro/`, Query Profile, 튜닝 레시피, 스키마 튜닝, 힌트, 메트릭 참조) | `EXPLAIN ANALYZE`, Query Profile로 병목 연산자·스큐·스필·조인 진단 |
| CBO / 통계 | `using_starrocks/Cost_based_optimizer/` | `ANALYZE`, 자동 통계 수집, 히스토그램 |
| Materialized View | `using_starrocks/async_mv/Materialized_view/`, `async_mv/use_cases/query_rewrite_with_materialized_views/`, `async_mv/use_cases/data_lake_query_acceleration_with_materialized_views/`, `async_mv/materialized_view_task_run_details/` | 비동기 MV 리프레시, 쿼리 재작성, 레이크 가속 |
| 캐시 | `data_source/data_cache/`, `using_starrocks/caching/query_cache/` | Data Cache(블록 캐시, shared-data `starlet_cache`), Query Cache |
| 레이크 카탈로그 | `data_source/catalog/catalog_overview/`, `data_source/catalog/iceberg/`, `data_source/catalog/hive_catalog/` | 외부 카탈로그 설정, 메타데이터 캐시, 통계 |
| 보안 | `administration/user_privs/authentication/security_integration/`, `administration/user_privs/authorization/ranger_plugin/` | LDAP/JWT/OAuth2(v3.5+) security integration, `authentication_chain`, Ranger(v3.1.9+), RBAC |

---

## 2. 쿠버네티스·배포 운영 (P1~P2)

| 소스 | URL | 운영상 가치 |
|---|---|---|
| starrocks-kubernetes-operator | https://github.com/StarRocks/starrocks-kubernetes-operator (`doc/` 디렉토리, `examples/`) | FE/BE/CN 스펙 예제, 로컬 스토리지·PVC, HPA(CN 오토스케일), 업그레이드 절차 |
| Operator release notes | https://docs.starrocks.io/releasenotes/starrocks-kubernetes-operator/ | 차트 버전별 변경 |
| BytePlus(ByteDance) EMR StarRocks | [리소스 플래닝](https://docs.byteplus.com/docs/E-MapReduce/StarRocks_cluster_resource_planning), [HA 모범 사례](https://docs.byteplus.com/docs/E-MapReduce/Serverless_StarRocks_high_availability_best_practices), [Slow SQL 분석](https://docs.byteplus.com/docs/E-MapReduce/Slow_SQL_analysis) | 프로덕션 최소 BE 3대, FE 8코어 16GB 권장, FE 앞 LB 또는 클라이언트 재시도, 3복제 |
| Alibaba Cloud EMR Serverless StarRocks | https://help.aliyun.com/en/emr/emr-serverless-starrocks/ ([적재 FAQ](https://help.aliyun.com/en/emr/emr-serverless-starrocks/import-data-faq), [Compaction Service](https://help.aliyun.com/en/emr/emr-serverless-starrocks/compaction-service), [캐시 개요](https://help.aliyun.com/en/emr/emr-serverless-starrocks/cache-overview), [감사 로그](https://www.alibabacloud.com/help/tc/emr/emr-serverless-starrocks/manage-audit-logs)) | 관리형 서비스 운영 지식. 캐시 종류별 기본 활성화 버전(shared-data Data Cache v3.1.7+, 레이크 Data Cache v3.3.0+, Index Cache v3.3.13+), compaction 전용 컴퓨트 그룹 |
| Tencent Cloud EMR StarRocks | https://www.tencentcloud.com/document/product/1026/46453 | 개발 가이드. 운영 내용은 얕음 |
| CelerData 문서 (BYOC) | https://docs.celerdata.com/BYOC/docs/ | StarRocks 상용판. 공식 문서와 거의 같고 클라우드 운영(컴퓨트 그룹, 오토 서스펜드) 항목이 추가됨. OSS와 구분해서 `community` 태그 필요 |

---

## 3. 튜닝·트러블슈팅 지식 (P1~P2)

| 소스 | URL | 운영상 가치 |
|---|---|---|
| 모니터링·알림 가이드 1부: 자원 포화 | https://www.starrocks.io/blog/starrocks-monitor-alert-guide_part-1-resource-saturation | **알림마다 PromQL 규칙, 임계치, 조치 절차가 묶여 있음**. BE 스레드(`top`), `perf` CPU 프로파일, 재시작 전 `pstack` 보존, FE 스레드 풀 3,000 경고(최대 4,096) |
| 2부: 클러스터·서비스 상태 | https://www.starrocks.io/blog/starrocks-monitor-alert-guide_part-2-cluster-service-health | FE/BE down, 태블릿 메타 로드 실패, 메타데이터 동기화 |
| 3부: 애플리케이션 가용성 | https://www.starrocks.io/blog/starrocks-monitor-alert-guide_part-3-application-availability | 연결 수·QPS 과부하, `fe.audit.log`로 빈번 쿼리 식별, `SHOW PROCESSLIST` + `KILL`, 적재 트랜잭션 실패율(`starrocks_fe_txn_failed`) |
| Shared-data compaction 모범 사례 | https://www.starrocks.io/blog/best-practices-for-starrocks-compaction-in-shared-data-architectures | compaction 자원 vs 데이터 신선도 vs 쿼리 지연의 균형, `lake_ingest_slowdown_threshold`, `lake_compaction_score_upper_bound`, `tablet_max_versions` 임계치 올리기의 위험 |
| Iceberg 메타데이터 조회 가속 | https://www.starrocks.io/blog/how-to-accelerate-iceberg-metadata-retrieval | v3.3 Avro 역직렬화 캐시로 계획 시간 1s → 100ms 사례. 레이크 쿼리 병목은 메타데이터 계획 |
| 공식 FAQ 묶음 | 1절의 `faq/*` | 증상 → 원인 → 조치 삼중항이 이미 정리된 소스 |
| OneUptime 블로그 (2026-07) | [PK upsert 성능](https://oneuptime.com/blog/post/2026-07-26-starrocks-primary-key-upsert-performance/view), [EXPLAIN ANALYZE·Query Profile](https://oneuptime.com/blog/post/2026-07-26-starrocks-explain-analyze-query-profile/view), [Iceberg 쿼리 성능](https://oneuptime.com/blog/post/2026-07-26-starrocks-iceberg-query-performance/view), [BI 동시성과 리소스 그룹](https://oneuptime.com/blog/post/2026-07-26-starrocks-high-concurrency-bi-resource-groups/view) | 제3자 운영 가이드. 구체적이지만 버전별 세부(예: 4.1의 CPU 퍼센트 설정)는 공식 문서로 재확인 필요 → `candidate` claim |
| Ksolves 레이크하우스 튜닝 가이드 | https://www.ksolves.com/blog/big-data/starrocks-for-sub-second-lakehouse-analytics | 레이크 쿼리 셋업·튜닝 개요(P3) |

---

## 4. 모니터링·관측성 (P1~P2)

| 소스 | URL | 운영상 가치 |
|---|---|---|
| 공식 모니터링 문서 | https://docs.starrocks.io/docs/administration/management/monitoring/ (+ `metrics/`, `metrics-shared-data/`, `metrics-materialized_view/`, `alert/`, `metric_details/*`) | Prometheus가 FE/BE HTTP 포트에서 스크레이프. 모니터링 서버는 클러스터와 분리, Prometheus/Grafana 자체 가용성은 Supervisor 하트비트로 감시. Broker 노드는 미지원 |
| Grafana 대시보드 "StarRocks Overview" 18607 | https://grafana.com/grafana/dashboards/18607-starrocks-overview/ ([JSON](https://grafana.com/api/dashboards/18607/revisions/latest/download)) | 공식 템플릿 계열. **메트릭 이름·패널 사전**으로 활용 |
| Grafana 대시보드 22909 | https://grafana.com/grafana/dashboards/22909 ([JSON](https://grafana.com/api/dashboards/22909/revisions/latest/download)) | FE 8030 / BE 8040 스크레이프 예시, 2분 간격 |
| 블로그 알림 가이드 3부작 | 3절 참고 | 알림 규칙(PromQL)과 조치 절차 |
| 감사 로그 | `administration/management/audit_loader/`, `best_practices/audit_log_resource_group/` | 느린 쿼리·빈번 쿼리 분석, 리소스 그룹 설계의 입력 |

---

## 5. 보안·거버넌스 (P1~P2)

| 소스 | URL | 비고 |
|---|---|---|
| 인증 (security integration) | https://docs.starrocks.io/docs/administration/user_privs/authentication/security_integration/ | LDAP, JWT, OAuth 2.0(v3.5+). `authentication_chain` FE 동적 설정. 네이티브 권한 모델과의 결합 제한 → 외부 인가는 Ranger 필요 |
| 권한 (RBAC) | https://docs.starrocks.io/docs/administration/user_privs/authorization/User_privilege/ | 역할·권한, `SHOW GRANTS` |
| Ranger 플러그인 | https://docs.starrocks.io/docs/administration/user_privs/authorization/ranger_plugin/ | v3.1.9+. Ranger 감사 로그 |
| 인증·인가 모범 사례 | https://docs.starrocks.io/docs/best_practices/authentication_authorization/ | 운영 권장 구성 |
| BytePlus 사용자·권한 관리 | https://docs.byteplus.com/docs/E-MapReduce/User_and_permission_management | 관리형 서비스 관점 |
| Keycloak 문서 | https://www.keycloak.org/documentation | OAuth2/JWT IdP. Trino KB와 공유 가능한 노드 |

---

## 6. 커뮤니티 Q&A·장애 사례 (P3)

| 소스 | URL | 활용 |
|---|---|---|
| 포럼: 장애 진단 자료 체크리스트 | https://forum.starrocks.io/t/guide-all-the-data-we-need-to-help-with-debugging-troubleshooting-a-database-issue/116 | 배포 유형, FE/BE 로그 아카이브, 테이블 정의, 설정, 쿼리 플랜 수집 절차 → 내부 runbook의 기본 틀 |
| 포럼: HA 설계 | https://forum.starrocks.io/t/designing-starrocks-for-high-availability/268 | FE 3 follower(홀수), observer는 읽기 확장, 과반 생존 시 재선출 |
| 포럼: too many tablet versions | https://forum.starrocks.io/t/during-insert-update-operations-i-get-the-following-errors-frequently-too-many-tablet-versions-1000/311 | 파티션 100GB 이하, 태블릿 1GB, Stream Load 100MB 단위 등 커뮤니티 경험칙 |
| GitHub Issues | https://github.com/StarRocks/starrocks/issues | BE OOM·메모리 추적 부정확·CBO 플랜 회귀 등. 제3자 비판 글(Substack, 2026)이 인용한 이슈를 추적해 claim의 반증 근거로도 활용 |
| Stack Overflow `starrocks` 태그 | https://stackoverflow.com/questions/tagged/starrocks | 에러 메시지별 해결책. 크롤은 403이므로 Stack Exchange API 사용 |
| 사용자 사례 | [Trip.com](https://www.starrocks.io/blog/trip.com-ditches-their-data-warehouse-with-starrocks.html), Airbnb 사례 PDF(`celerdata.com/hubfs/Airbnb_Case_Study.pdf`, 2026-10 기준 404), [Airbnb 발표 영상](https://www.youtube.com/watch?v=AzDxEZuMBwM), [CelerData 블로그](https://celerdata.com/blog) | Hive catalog + Data Cache + MV 조합, 벤더 발행 수치라는 점을 `community`로 표시 |
| 비판적 시각 | "StarRocks Is Not Enterprise Ready" (Substack, 2026; 조사 시점 404) | BE OOM, 메모리 누수 이슈 30건+, stale 통계 시 CBO 회귀 주장. 원문 대신 인용된 GitHub 이슈를 직접 수집 |

---

## 7. 연관 생태계 (P2)

| 영역 | 소스 |
|---|---|
| Apache Iceberg | https://iceberg.apache.org/docs/latest/ (Trino KB와 공유), StarRocks `data_source/catalog/iceberg/` |
| Hive Metastore | StarRocks `data_source/catalog/hive_catalog/` |
| Kafka (Routine Load) | `loading/kafka/RoutineLoad/`, Kafka 운영 문서 |
| Flink CDC → StarRocks | [BytePlus: Serverless Flink로 MySQL → StarRocks](https://docs.byteplus.com/docs/E-MapReduce/Implement_data_integration_from_MySQL_to_StarRocks_using_Serverless_Flink), `integrations/` 섹션의 flink-connector |
| 오브젝트 스토리지 (S3/MinIO) | shared-data 배포 문서, Data Cache 문서 |
| Apache Doris (형제 프로젝트) | https://doris.apache.org/docs/ | 같은 뿌리라 AuditLoader·compaction 개념이 비슷하지만 파라미터 이름·기본값이 다르다. **참고만 하고 StarRocks 문서로 반드시 재확인** |

---

## 8. 내부 소스 (이미 보유한 운영 근거)

| 위치 | 내용 | KB 활용 |
|---|---|---|
| `/home/ubuntu/work/trino/trino-k8s/docs/starrocks-argocd-deployment-guide.md` | Operator v1.11.7 / appVersion 4.1 기준 사내 Git + ArgoCD 배포 가이드. CRD 심볼릭 링크 함정, 이미지 미러링, operator/cluster Application 분리와 순서 | evidence(배포 runbook), policy(배포 승인·순서) |
| `starrocks-deploy.zip`, `starrocks-helm-kustomize.zip` (같은 디렉토리) | 실제 배포 매니페스트 | resource(values 오버라이드 → lever) |
| `/home/ubuntu/work/starocks/StarRocksTechnicalReview/` | StarRocks vs Trino 기술 검토 절차서. `docs/01~10`(평가 기준, 환경, 데이터셋, 기능·성능·운영성 테스트, 비용, 스케일링 가이드), `results/`(예비 성능 측정, 측정 조건) | outcome(KPI 정의와 실측), evidence(장애 주입·백업 복구 절차) |
| `/home/ubuntu/work/starocks/dataops-insight/` | Trino 483 / StarRocks 4.0.14 소스코드 비교 44편과 `docs/evidence/` 실측. 옵티마이저(조인 순서·분배·비용 모델·MV 재작성·통계 소유), 실행 엔진, 리소스 격리(B-2), HA·장애 복구(B-4), 보안 모델(B-5) | concept(설계 차이), claim(실측으로 검증된 주장 → `validated`) |

내부 문서는 Trino KB처럼 `## 섹션` 단위 TextUnit으로 넣고 외부 claim과 `supports`/`contradicts`로 연결한다.

---

## 9. OpenCrab 온톨로지 매핑안

| MetaOntology 공간 | StarRocks 운영 KB에서의 노드 예시 | 주 소스 |
|---|---|---|
| **subject** | 플랫폼 운영팀, 데이터 거버넌스팀, 실시간 적재 파이프라인(Flink/Kafka) 사용자, BI 사용자 | 내부 문서, 보안 문서 |
| **resource** | FE(leader/follower/observer), BE, CN, Compaction 전용 CN 그룹, Operator/Helm chart, 오브젝트 스토리지, HMS, Prometheus/Grafana, Ranger, Keycloak | 공식 문서, operator 저장소 |
| **evidence** | 문서 페이지, 릴리스 노트 항목, GitHub issue, 포럼 스레드, Grafana 패널, 내부 측정 결과 | 전체(URL을 provenance로 기록) |
| **concept** | Compaction Score, tablet version, Stream/Routine Load 배치, 테이블 모델(PK/Unique/Aggregate/Duplicate), 파티션·버킷·태블릿, FE 메타데이터 HA(BDB JE), shared-data Data Cache, Query Cache, MV 리프레시·재작성, 리소스 그룹·쿼리 큐, Spill, CBO·통계, Graceful exit | 공식 admin/best_practices 문서 |
| **claim** | "적재 빈도가 높고 compaction이 못 따라가면 tablet version이 1000을 넘어 적재가 실패한다", "FE follower는 홀수·3대", "BE `mem_limit`은 기본 90%이며 다른 서비스와 공존 시 낮춰야 한다", "stale 통계는 CBO 플랜 회귀를 일으킨다" | FAQ, 블로그, 포럼, 내부 실측 |
| **community** | StarRocks OSS, CelerData, Alibaba/BytePlus/Tencent EMR, OneUptime, 포럼/Slack, 내부 검토팀 | 커뮤니티 페이지 |
| **outcome** | 쿼리 p95 지연, 적재 실패율(`starrocks_fe_txn_failed`), compaction score 상한 초과, BE OOM, FE 메모리·스레드 풀 포화, 태블릿 복제본 불균형, 캐시 히트율, 비용 | 메트릭 문서, 내부 KPI |
| **lever** | FE/BE 파라미터(`mem_limit`, `load_process_max_memory_limit_percent`, `cumulative_compaction_num_threads_per_disk`, `update_compaction_*`, `lake_compaction_max_tasks`, `tablet_max_versions`, `max_load_timeout_second`), 세션 변수(`query_mem_limit`, `enable_spill`, `pipeline_dop`), 리소스 그룹 `cpu_weight`/`exclusive_cpu_cores`/`mem_limit`, 테이블 속성(버킷 수, `replication_num`, 파티션 단위), Stream Load 배치 크기, Helm values(FE/BE replicas, 리소스, PVC) | FE/BE 파라미터 사전, 시스템 변수, values.yaml |
| **policy** | RBAC 역할·Ranger 정책, 리소스 그룹 classifier, 쿼리 큐 임계치, 백업 스케줄, 업그레이드 승인(마이너 순차), BE decommission 절차 | 보안 문서, 내부 ArgoCD 가이드 |

권장 엣지 패턴 예시(manifest의 META_EDGES에 맞춰 검증할 것):
- `lever --lowers--> outcome` (예: `cumulative_compaction_num_threads_per_disk` ↑ → 적재 실패율 ↓, 동시에 `--raises-->` CPU/IO 사용)
- `evidence --supports--> claim` (FAQ 문장이 "too many tablet versions" claim을 뒷받침)
- `concept --degrades--> outcome` (Compaction 지연 → 쿼리 지연, 적재 거부)
- `policy --restricts--> resource` (리소스 그룹 classifier → BE CPU/메모리)
- `concept --depends_on--> concept` (shared-data compaction → Compaction Score; MV 재작성 → 통계)

---

## 10. 수집 우선순위 및 방법 제안

1. **P1 크롤(CrabHarness worker)**: `docs/administration/llms.txt`, `docs/loading/llms.txt`, `docs/faq/llms.txt`로 URL 목록을 뽑아 `administration/*`, `best_practices/*`, `loading/*`, `faq/*`, `table_design/*`, `using_starrocks/*`를 수집한다. FE/BE 파라미터 페이지의 표(이름, 기본값, 타입, 단위, 동적 여부, 도입 버전)를 lever 노드로 구조화한다.
2. **P1 릴리스 노트 파싱**: 4.1/4.0/3.5 릴리스 노트에서 "파라미터 추가/기본값 변경/동작 변경"을 evidence로 넣고 lever에 버전 범위를 표시한다. operator 릴리스 노트도 같은 방식.
3. **P1 FAQ·블로그 삼중항**: FAQ 3종과 모니터링 가이드 3부작에서 "증상 → 원인 → 조치"와 PromQL 임계치를 claim + outcome으로 넣는다.
4. **P2 벤더 문서**: BytePlus/Alibaba/CelerData의 권장값을 출처별 claim(`candidate`)으로 넣고 OSS 문서와 구분한다.
5. **P2 모니터링 사전**: Grafana 18607/22909 JSON과 `metric_details/*`로 outcome ↔ 메트릭 매핑.
6. **P3 커뮤니티**: 포럼 Discourse API, GitHub issues(label 기준), Stack Exchange API에서 증상·원인·조치를 수집한다.
7. **내부 근거 연결**: ArgoCD 가이드, 기술 검토 절차서·결과, dataops-insight 비교 문서·evidence를 넣고 외부 claim과 `supports`/`contradicts`로 연결한다.

주의사항:
- 공식 문서 URL은 버전에 따라 경로가 바뀐다. 2.5/3.0 경로(`docs/3.0/administration/...`)와 현재 경로(`docs/administration/configuration/FE_parameters/`)가 공존하므로 `Latest` 경로를 기준으로 하고 버전별 페이지는 `docs/<ver>/`로 따로 적재한다.
- `starocks.duckdns.org/blog/...`는 starrocks.io 블로그의 미러로 검색에 자주 잡힌다. provenance는 반드시 `www.starrocks.io` 원본 URL로 기록한다.
- 포럼은 `starrocks.hosted-by-discourse.com`으로 CNAME되어 있다. 이 서버에서는 DNS 해석이 실패했으므로(브라우저에서는 열릴 수 있음) 수집 환경의 DNS를 확인한 뒤 Discourse JSON API로 수집한다.
- Apache Doris 문서는 개념이 비슷해 검색에 섞여 나온다. 파라미터 이름·기본값이 다르므로 StarRocks KB에는 넣지 않거나 `community`를 Doris로 분리한다.
- CelerData·클라우드 관리형 문서에는 OSS에 없는 기능(컴퓨트 그룹, 오토 서스펜드, Compaction Service)이 있다. OSS와 구분해 태그한다.
- 벤더 발행 성능 수치(Trino 대비 3~5배 등)는 outcome이 아니라 `candidate` claim으로만 넣는다. 내부 기술 검토 결과(`StarRocksTechnicalReview/results/`)가 독립 근거다.
