# Trino 운영 지식베이스 구축 작업 정리

- 작업일: 2026-10-19
- 목표: Trino 운영에 필요한 정보 소스를 조사하고, 이를 OpenCrab 온톨로지 KB로 만든다.
  이 KB는 RF 튜닝 논문 KB와 분리해서 운영한다.
- 운영 상세(구축 명령, MCP 연결, 질의, 시드 확장 방법): [trino-ops-kb.md](./trino-ops-kb.md)

---

## 1. 작업 흐름

| 단계 | 내용 | 결과물 |
| --- | --- | --- |
| 1. 소스 조사 | 기존 확보 소스(GitHub `trinodb/trino`, docs.trino.io) 외에 운영 정보가 많은 사이트를 웹 검색으로 조사하고 P1~P3 우선순위로 분류 | [trino-운영-지식소스-조사.md](./trino-운영-지식소스-조사.md) |
| 2. 설계 | OpenCrab grammar(`opencrab/grammar/manifest.py`)의 9개 공간과 META_EDGES에 맞춰 Trino 운영 지식을 매핑. 문법에 없는 관계(예: claim에서 나가는 엣지)는 허용된 방향으로 바꿈 | 시드 구조 |
| 3. 기본값 검증 | lever로 넣을 설정 속성의 기본값을 Trino 484 공식 문서(resource-management, spilling, query-management, task, FTE, resource-groups, optimizer, general, graceful-shutdown, iceberg)에서 직접 확인 | 시드의 `levers` |
| 4. 시드 작성 | 개념, 설정 속성, 지표·위험, 운영 주장과 근거, 정책, 팀, 출처 그룹을 정리 | [scripts/trino_ops_kb_seed.yaml](../scripts/trino_ops_kb_seed.yaml) |
| 5. import 스크립트 | 조사 문서를 파싱하고 페이지를 내려받아 그래프와 벡터를 등록. 기존 `import_paper_notes.py`의 헬퍼를 재사용 | [scripts/import_ops_kb.py](../scripts/import_ops_kb.py) (당시 이름 `import_trino_ops_kb.py`) |
| 6. 분리 배포 | 같은 이미지로 별도 볼륨과 포트를 쓰는 compose 서비스 추가 | [docker-compose.yml](../docker-compose.yml) `api-trino`, `web-trino` (profile `trino`) |
| 7. 구축·검증 | dry-run으로 문법을 검증한 뒤 import. 깨진 링크를 고치고 깨끗한 볼륨에서 다시 구축. 샘플 질의로 확인 | 아래 2절 |
| 8. 백업 | 볼륨 전체를 tgz로 백업하고 무결성 확인 | `opencrab_data_trino.tgz` |

## 2. 구축 결과

| 항목 | 값 |
| --- | --- |
| 노드 / 엣지 / 벡터 청크 | 737 / 1,862 / 1,604 |
| 외부 소스 | 93개. 본문 수집 88개, 메타데이터만 5개(Slack, O'Reilly, DevGenius, Stack Overflow, Starburst 포럼: 로그인 필요 또는 크롤링 금지) |
| 내부 문서 | `trino-k8s/docs`의 30개. StarRocks, Spring/Kotlin, Oracle UCP 문서는 제외 |
| 문법 검증 | 모든 엣지가 META_EDGES를 통과. 쓰기 오류 0건 |

공간별 노드 수:

| 공간 | 타입 | 개수 | 내용 |
| --- | --- | --- | --- |
| resource | Document | 125 | 외부 소스, 내부 문서, 조사 노트 |
| resource | Tool / Dataset | 12 / 3 | Coordinator, Worker, Gateway, OPA, Ranger, Keycloak, 카탈로그 등 |
| evidence | TextUnit | 429 | 소스 요약, 내부 문서 섹션, claim 근거 |
| concept | Concept / Topic | 34 / 20 | 운영 개념, 운영 영역 10개, 조사 문서 섹션 10개 |
| lever | Lever | 52 | Trino 설정 속성(기본값, 설정 위치, 적용 노드, 문서 URL) |
| outcome | KPI / Risk | 8 / 7 | 지연, 실패율, 큐 대기, 비용 / OOM, GC, 메타데이터 손상 등 |
| claim | Claim | 25 | validated 18, candidate 7 |
| policy | Policy | 6 | OPA, Ranger, 리소스 그룹 2개, Gateway 라우팅, 업그레이드 승인 |
| subject | Team | 4 | 플랫폼 운영팀, 거버넌스팀, ETL 사용자, Ad-hoc 사용자 |
| community | Community | 12 | Trino OSS, Starburst, AWS, Stackable, 내부 운영팀 등 |

샘플 질의 결과(hybrid query):
- "retry-policy TASK exchange manager 설정": claim `cl-task-retry-needs-exchange`와 그 근거, 공식 FTE 문서, Yandex 문서, 개념 `c-fte`가 나옴
- "worker graceful shutdown preStop": Helm values.yaml, 공식 graceful-shutdown 문서, 내부 문서 섹션이 나옴
- "spill 켜면 쿼리가 느려지나": 내부 `03-05-disk-spill-tuning-plan.md`의 기대 변화·롤백 규칙 섹션, 메모리 최적화 분석 문서가 나옴

## 3. 배포 구성 (RF KB와 분리)

| 구분 | RF 튜닝 KB | Trino 운영 KB |
| --- | --- | --- |
| 실행 위치 | `/home/ubuntu/work/llm/OpenCrab` (compose 프로젝트 `opencrab`) | `/home/ubuntu/work/llm/OpenCrab-Sample` (compose 프로젝트 `opencrab-sample`) |
| 볼륨 | `opencrab_opencrab_data` | `opencrab-sample_opencrab_trino_data` |
| API / MCP | `localhost:8000`, `/mcp` | `localhost:8001`, `/mcp` (실행 중) |
| Web UI | `localhost:3000` | `localhost:3001` (`web-trino`, 아직 빌드·실행하지 않음) |
| 백업 | `opencrab_data.tgz` | `opencrab_data_trino.tgz` (12.9MB, `graph.db` 무결성 확인 완료) |

## 4. 변경·생성 파일

| 파일 | 구분 | 내용 |
| --- | --- | --- |
| `docs/trino-운영-지식소스-조사.md` | 신규 | 추가 소스 조사와 온톨로지 매핑안. 구축 중 깨진 링크 3건 수정 |
| `docs/trino-ops-kb.md` | 신규 | KB 구조, 구축·재구축, MCP 연결, 질의, 백업·복원, 시드 확장 방법 |
| `docs/trino-ops-kb-작업정리.md` | 신규 | 이 문서 |
| `scripts/trino_ops_kb_seed.yaml` | 신규 | 큐레이션 시드(개념 34, 레버 52, 지표 15, 주장 25, 정책 6 등) |
| `scripts/import_ops_kb.py` | 신규 | KB import 스크립트 (당시 이름 `import_trino_ops_kb.py`, 2026-10-21 일반화) |
| `docker-compose.yml` | 수정 | `api-trino`, `web-trino` 서비스와 `opencrab_trino_data` 볼륨 추가 |
| `scripts/import_paper_notes.py` | 수정 | 벡터 저장 성공 판정 버그 수정(아래 5절) |
| `opencrab_data_trino.tgz` | 신규 | Trino KB 데이터 백업 |

## 5. 작업 중 발견한 문제와 조치

| 문제 | 조치 |
| --- | --- |
| Starburst Gateway 문서의 `docs.starburst.io/latest/...` 경로가 404 | 474-e 버전 경로(`dell.starburst.io/474-e/...`)로 교체 |
| `security/apache-ranger-access-control.html`이 `ranger-access-control.html`로 리다이렉트되는 빈 페이지 | 현재 경로로 통일하고 조사 문서의 주의사항 수정 |
| DrDroid 루트 경로(`/stack-diagnosis/`)가 404 | Trino 관련 개별 페이지 URL로 교체 |
| `import_paper_notes.py`가 저장 결과 문자열에 "error"가 들어 있으면 실패로 판정. 정상 저장된 `lv-remote-task-max-error` 청크가 오류로 표시됨 | 결과가 `error`로 시작할 때만 실패로 판정하도록 수정 |
| 링크를 고친 뒤 다시 import하면 삭제된 URL의 노드가 남음 | 이번 세션에서 만든 Trino 볼륨을 지우고 깨끗한 상태에서 다시 구축 |
| 조사 문서 7절의 우선순위 표기 `(…, P2)`를 인식하지 못함 | 섹션 제목 끝의 `P숫자)` 패턴으로 파싱하도록 수정 |
| 키워드 매칭 오탐(`OPA`가 `opaque`에, `coordinator`·`scale` 같은 일반어가 모든 문서에 일치) | 단어 경계 매칭을 적용하고, 일반 키워드를 구체적인 표현으로 교체 |

## 6. 설계상 판단

- **claim의 근거 연결**: grammar에 claim에서 나가는 엣지가 없습니다. 그래서 `출처 Document → 근거 TextUnit --supports--> Claim` 경로로 연결했고, 근거 TextUnit이 관련 개념을 `mentions`하도록 했습니다.
- **근거 문장**: 시드의 `excerpt`는 원문을 발췌한 것도 있고 요지를 요약한 것도 있습니다. 원문 확인이 필요하면 근거 TextUnit의 `source_ref` URL을 따라가면 됩니다.
- **기본값 기준 버전**: lever의 기본값은 Trino 484 문서 기준입니다. 각 Lever 노드에 `trino_version`을 기록해 두었습니다. 클러스터 버전이 다르면 릴리스 노트(480~484도 KB에 포함)와 대조해야 합니다.
- **candidate 주장**: 벤더나 커뮤니티의 경험칙(워커당 64GB, KEDA 권장, 24시간 넘게 돈 워커의 성능 저하 등)은 `candidate`로 두었습니다. 내부 drill로 검증하면 `validated`로 올릴 수 있습니다(OpenCrab promotion lifecycle).

## 7. 주의사항과 다음 단계

- **민감 정보**: 내부 문서 `04-keycloak-oauth2.md`의 인증 설정 예시가 KB와 백업 파일에 들어 있습니다. 공유할 때는 주의해야 합니다.
- **알려진 제약**(`localcrab-docker.md` 참고): HTTP `/mcp`의 쓰기 도구와 `GET /api/nodes`에 문제가 있어 웹 그래프 뷰에 노드가 보이지 않을 수 있습니다. 조회는 `ontology_query`(MCP)나 `opencrab query`로 하면 됩니다.
- **후속 작업 후보**:
  1. GitHub issues(label: bug/performance)와 Stack Exchange API에서 "증상 → 원인 → 조치"를 수집해 claim을 늘리기
  2. Grafana 20208 JSON의 메트릭 이름을 outcome 노드에 매핑해 모니터링 사전 만들기
  3. 내부 failure drill 결과(`11-*`)로 candidate claim을 검증하고 promote하기
  4. 새 Trino 릴리스가 나오면 `extra_sources`에 릴리스 노트를 추가하고 다시 import하기
