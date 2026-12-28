# StarRocks 운영 지식베이스 (OpenCrab)

[`starrocks-운영-지식소스-조사.md`](./starrocks-운영-지식소스-조사.md)의 소스 목록을 기반으로 만든 StarRocks
운영 온톨로지 KB이다. RF 튜닝 KB, Trino 운영 KB([trino-ops-kb.md](./trino-ops-kb.md))와 섞이지 않도록
**별도 Docker 볼륨·포트**를 쓴다.

| 구분 | Trino 운영 KB | StarRocks 운영 KB |
| --- | --- | --- |
| compose 서비스 | `api-trino` / `web-trino` (profile `trino`) | `api-starrocks` / `web-starrocks` (profile `starrocks`) |
| 데이터 볼륨 | `opencrab-sample_opencrab_trino_data` | `opencrab-sample_opencrab_starrocks_data` |
| REST / MCP | `http://localhost:8001`, `/mcp` | `http://localhost:8002`, `/mcp` |
| Web UI | `http://localhost:3001` | `http://localhost:3002` |
| 시드 | `scripts/trino_ops_kb_seed.yaml` | `scripts/starrocks_ops_kb_seed.yaml` |
| import 스크립트 | `scripts/import_ops_kb.py` (공용) | `scripts/import_ops_kb.py` (공용) |
| 벡터 metadata.kb | `trino_ops` | `starrocks_ops` |

구축 결과 (2026-10-21): 노드 907개, 엣지 2,870개, 벡터 청크 2,943개. 외부 소스 125개 중 118개는 본문까지
수집했고, 포럼 4개는 DNS 실패, Slack·Stack Overflow·YouTube 3개는 크롤 제외로 메타데이터만 들어갔다.
내부 문서 51개, 문법 위반 0건, `graph.db` 무결성 검사 통과.

## 구성 요소

- **소스 목록**: 조사 문서의 `## N. ...` 섹션 표. 마크다운 링크, 그냥 쓴 URL, 그리고
  `` `administration/...` ``처럼 `docs.starrocks.io/docs/` 기준 상대 경로를 모두 소스로 등록한다.
  `{a,b}` 형태의 묶음 경로는 시드 `extra_sources`에서 개별 페이지로 풀어 쓴다.
- **큐레이션 시드** (`scripts/starrocks_ops_kb_seed.yaml`)
  - `settings`: KB 이름(`starrocks_ops`), 문서 기본 URL, 문서 경로 접두어, 크롤 제외 목록, 캐시 디렉토리, 내부 문서 제외 패턴
  - `concepts` 35개와 `topics` 13개: compaction·태블릿 버전·shared-data compaction score, 적재 트랜잭션, 테이블 모델·파티셔닝, BE/FE 메모리, 리소스 그룹·쿼리 큐, CBO 통계, MV, Data Cache, FE HA, 업그레이드, K8s 배포 등
  - `levers` 59개: FE/BE/CN 파라미터, 세션·글로벌 변수, 리소스 그룹 속성, 테이블 속성, Helm·배포 결정. **기본값은 공식 문서 Latest-4.1 기준**이고, 확인하지 못한 값은 `(문서 확인)`으로 표시했다.
  - `outcomes` 16개: 쿼리 지연, 적재 실패율, 데이터 신선도, 캐시 적중률 / BE OOM, FE 메모리, 버전 누적, 적재 거부, 디스크 포화 등
  - `claims` 27개(validated 21, candidate 6): `validated`는 공식 문서나 내부 실측으로 확인한 것, `candidate`는 제3자 가이드나 아직 실측하지 않은 내부 판단이다. 각 claim에 근거 요약이 붙는다.
  - `policies` 6개(RBAC/Ranger, BI 리소스 그룹, MV 리프레시 격리, 적재 배치, 업그레이드 승인, ArgoCD 배포 순서), `subjects` 4개, `resources` 13개, `communities` 11개
- **내부 문서** (51개)
  - `StarRocksTechnicalReview/docs` 10개, `StarRocksTechnicalReview/results` 3개: StarRocks vs Trino 기술 검토 절차와 예비 측정 결과
  - `dataops-insight/docs` 37개: 소스코드 비교 문서. 메모리(B-1), 리소스 격리(B-2), 캐시(B-3), HA(B-4), compaction(C-1-03), 적재(C-1-04), 통계(A-2-07), MV(A-2-06) 등. `uci-secom`, `opencrab-guide`, 테크블로그 가이드는 제외
  - `trino-k8s/docs/starrocks-argocd-deployment-guide.md` 1개: Operator v1.11.7 ArgoCD 배포 가이드

## 그래프 구조

Trino KB와 같다([trino-ops-kb.md](./trino-ops-kb.md#그래프-구조)). 모든 엣지는 manifest의 META_EDGES를 따른다.

- 소스 Document의 `kind`는 `starrocks_source`, 내부 문서는 `internal_ops_doc`이다.
- 내부 문서의 `source_path`는 `<LABEL>/<파일명>` 형식이다(예: `dataops-insight/docs/B-2-01-리소스-격리.md`).
- Concept·Lever 노드에는 `starrocks_version: "4.1"`이 기록된다.

## 구축 / 재구축

내부 문서 디렉토리를 각각 마운트하고 `--internal-dir LABEL=PATH`로 넘긴다. `trino-k8s/docs`에서는
StarRocks 문서 한 개만 필요하므로 그 파일만 담은 디렉토리를 마운트한다.

```bash
mkdir -p /tmp/sr-k8s && cp /home/ubuntu/work/trino/trino-k8s/docs/starrocks-argocd-deployment-guide.md /tmp/sr-k8s/

docker compose --profile starrocks run --rm -T \
  -v "$PWD/scripts:/app/scripts:ro" -v "$PWD/docs:/app/docs:ro" \
  -v /home/ubuntu/work/starocks/StarRocksTechnicalReview/docs:/input/sr-review-docs:ro \
  -v /home/ubuntu/work/starocks/StarRocksTechnicalReview/results:/input/sr-review-results:ro \
  -v /home/ubuntu/work/starocks/dataops-insight/docs:/input/dataops-insight-docs:ro \
  -v /tmp/sr-k8s:/input/trino-k8s-docs:ro \
  api-starrocks python scripts/import_ops_kb.py "docs/starrocks-운영-지식소스-조사.md" \
  --seed scripts/starrocks_ops_kb_seed.yaml \
  --internal-dir StarRocksTechnicalReview/docs=/input/sr-review-docs \
  --internal-dir StarRocksTechnicalReview/results=/input/sr-review-results \
  --internal-dir dataops-insight/docs=/input/dataops-insight-docs \
  --internal-dir trino-k8s/docs=/input/trino-k8s-docs
```

옵션은 Trino KB와 같다(`--no-fetch`, `--dry-run`, `--max-chunks`, `--delay`, `--internal-include`,
`--internal-exclude`). 내려받은 페이지는 `/data/starrocks_sources`에 캐시된다.

시드를 고친 뒤 삭제된 항목까지 반영하려면 볼륨을 지우고 다시 실행한다.

```bash
docker compose --profile starrocks down
docker volume rm opencrab-sample_opencrab_starrocks_data
```

## 서버 실행과 MCP 연결

```bash
docker compose --profile starrocks up -d api-starrocks            # REST + HTTP /mcp (:8002)
docker compose --profile starrocks up -d --build web-starrocks    # 그래프 UI        (:3002)

claude mcp add --transport http opencrab-starrocks http://localhost:8002/mcp \
  --header "Authorization: Bearer localcrab-dev-key"
```

## 확인

```bash
docker compose --profile starrocks run --rm -T api-starrocks python - <<'EOF'
import sqlite3
c = sqlite3.connect('/data/graph.db')
for r in c.execute("select space_id, node_type, count(*) from graph_nodes group by 1,2 order by 1"): print(r)
for r in c.execute("select json_extract(properties,'$.fetch_status'), count(*) from graph_nodes "
                   "where json_extract(properties,'$.kind')='starrocks_source' group by 1"): print(r)
EOF

docker compose --profile starrocks run --rm -T api-starrocks opencrab query "too many tablet versions compaction"
```

질의 예시:
- "적재 실패 'too many tablet versions'는 어떻게 해결하나?" → claim `cl-too-many-versions`와 적재 FAQ 근거, lever `lv-cumu-compaction-threads`·`lv-update-compaction-threads`
- "shared-data에서 적재가 거부된다" → `c-shared-data-compaction --degrades--> oc-load-rejected`, lever `lv-lake-upper-bound`(2000)·`lv-compact-threads`(CPU 25% 권장)
- "BE 메모리를 한 쿼리가 독차지한다" → `lv-query-mem-limit`(기본 0, 무제한), 리소스 그룹 `mem_limit`·`big_query_mem_limit`

## 데이터 백업 / 복원

```bash
docker compose --profile starrocks stop api-starrocks
docker run --rm -v opencrab-sample_opencrab_starrocks_data:/data:ro -v "$PWD":/backup alpine \
  tar czf /backup/opencrab_data_starrocks.tgz -C /data .
docker compose --profile starrocks start api-starrocks
```

## 수집되지 않은 소스

| 소스 | 상태 | 조치 |
| --- | --- | --- |
| `forum.starrocks.io` (포럼 홈 + 스레드 3개) | DNS 해석 실패 (`starrocks.hosted-by-discourse.com` CNAME) | 메타데이터만 등록. 해당 claim 근거(HA 설계, tablet versions 경험칙)는 시드 excerpt로 들어가 있다. DNS가 되는 환경에서 다시 실행하면 본문이 추가된다 |
| Slack, Stack Overflow, YouTube | 크롤 제외 (`settings.no_fetch`) | 메타데이터만 등록 |
