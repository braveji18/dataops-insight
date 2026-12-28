# Trino 운영 지식베이스 (OpenCrab)

[`trino-운영-지식소스-조사.md`](./trino-운영-지식소스-조사.md)의 소스 목록을 기반으로 만든 Trino 운영
온톨로지 KB이다. RF 튜닝 논문 KB([`RF튜닝_고차원선형모형자동화.md`](./RF튜닝_고차원선형모형자동화.md))와
섞이지 않도록 **별도 Docker 볼륨·포트**를 쓴다.

| 구분 | RF 튜닝 KB (기존) | Trino 운영 KB |
| --- | --- | --- |
| compose 서비스 | `api` / `web` | `api-trino` / `web-trino` (profile `trino`) |
| 데이터 볼륨 | `opencrab_data` | `opencrab_trino_data` |
| REST / MCP | `http://localhost:8000`, `/mcp` | `http://localhost:8001`, `/mcp` |
| Web UI | `http://localhost:3000` | `http://localhost:3001` |
| import 스크립트 | `scripts/import_paper_notes.py` | `scripts/import_ops_kb.py` + `scripts/trino_ops_kb_seed.yaml` |

> import 스크립트는 2026-10-21에 `import_trino_ops_kb.py`에서 `import_ops_kb.py`로 이름을 바꾸고 일반화했다.
> Trino 시드에는 `settings` 블록이 없어 Trino 기본값이 그대로 적용된다. StarRocks KB는 [starrocks-ops-kb.md](./starrocks-ops-kb.md) 참고.

> 볼륨 이름 앞에는 compose 프로젝트 이름이 붙는다. 이 저장소 디렉토리(`OpenCrab-Sample`)에서 실행하면
> `opencrab-sample_opencrab_trino_data`가 된다.

## 구성 요소

- **소스 목록**: 조사 문서의 `## N. ...` 섹션 표. 표의 URL(마크다운 링크, 그냥 쓴 URL, `` `admin/*.html` `` 같은
  trino.io 문서 경로)을 모두 소스로 등록한다. 섹션 제목의 `(P1)`/`(P1~P2)`가 우선순위가 된다.
- **큐레이션 시드** (`scripts/trino_ops_kb_seed.yaml`): 사람이 검토한 온톨로지 본체.
  - `concepts` 34개(스필, FTE, 리소스 그룹, CBO, graceful shutdown, OPA/Ranger 등)와 `topics` 10개(운영 영역)
  - `levers` 52개: Trino 설정 속성. 속성명, **기본값(Trino 484 문서 기준)**, 설정 위치, 적용 노드, 공식 문서 URL을 담는다.
  - `outcomes` 15개: KPI/Risk. 지연, 실패율, OOM, 큐 대기, 비용, 메타데이터 손상 등
  - `claims` 25개: 운영 주장. `validated`는 공식 문서나 내부 실측으로 확인한 것, `candidate`는 벤더나 커뮤니티의 경험칙이다. 각 claim에는 근거 요약이 달린다.
  - `policies` 6개(OPA, Ranger, 리소스 그룹, Gateway 라우팅, 업그레이드 승인), `subjects` 4개, `resources` 15개, `communities` 12개
  - `extra_sources`: 조사 문서의 와일드카드 항목(`admin/properties-*.html` 등)을 구체적인 페이지로 풀어 쓴 목록. 릴리스 노트 480~484, Helm values.yaml, Grafana 20208 JSON 등이 들어 있다.
- **내부 운영 문서**: `--internal-dir`로 넘긴 `trino-k8s/docs/*.md`. 기본으로 StarRocks, Spring/Kotlin, Oracle UCP 문서는 제외한다(`--internal-exclude`).

## 그래프 구조

모든 엣지는 `opencrab/grammar/manifest.py`의 META_EDGES를 따른다.

```
source Document  --contains-->  digest TextUnit  --describes-->  섹션 Topic / Concept
                                                 --mentions-->   Concept   (키워드 일치, props.hits)
internal Document --contains--> 섹션 TextUnit    --mentions-->   Concept
source Document  --contains-->  근거 TextUnit    --supports-->   Claim
Lever     --affects-->  Concept          Lever --raises|lowers|stabilizes|optimizes--> Outcome
Concept   --part_of|depends_on|related_to|influences--> Concept/Topic
Concept   --contributes_to|constrains|degrades--> Outcome
Community --clusters--> Concept          (출처 발행 주체: Trino OSS, Starburst, AWS, 내부 운영팀 등)
Policy    --protects|restricts|classifies--> Resource,  Policy --permits|requires_approval--> Team
Team      --manages|can_execute--> Resource
```

- 소스 Document에는 `priority`, `section`, `publisher`(community id), `fetch_status`, `source_url`, `local_path` 속성이 있다.
- 벡터 청크의 `metadata.kb`는 `"trino_ops"`이고, `metadata.node_id`는 해당 Document·TextUnit·Lever·Claim 노드를 가리킨다.
- 노드 ID는 URL 해시, 파일명 해시, 또는 시드 id로 고정된다. 따라서 다시 실행하면 중복 없이 덮어쓴다.
  내려받은 페이지는 `/data/trino_sources`에 캐시된다.

## 구축 / 재구축

```bash
docker compose --profile trino run --rm -T \
  -v "$PWD/scripts:/app/scripts:ro" -v "$PWD/docs:/app/docs:ro" \
  -v /home/ubuntu/work/trino/trino-k8s/docs:/input/trino-k8s-docs:ro \
  api-trino python scripts/import_ops_kb.py "docs/trino-운영-지식소스-조사.md" \
  --internal-dir trino-k8s/docs=/input/trino-k8s-docs
```

| 옵션 | 설명 |
| --- | --- |
| `--seed` | 시드 YAML 경로 (기본 `scripts/trino_ops_kb_seed.yaml`) |
| `--internal-dir [LABEL=]PATH` | 내부 문서 디렉토리(여러 번 지정 가능). LABEL은 문서의 `source_path` 접두어가 된다 |
| `--internal-include`, `--internal-exclude` | 포함할/제외할 파일명 조각. 제외 기본값은 시드 `settings.internal_exclude` |
| `--no-fetch` | 페이지를 내려받지 않고 시드와 메타데이터만 등록 |
| `--dry-run` | 파싱·다운로드만 하고 쓰지 않음 |
| `--max-chunks` | 소스 페이지당 벡터 청크 상한 (기본 60) |
| `--delay` | 다운로드 간격(초, 기본 1) |

Slack, O'Reilly, DevGenius(유료), Stack Overflow, Starburst 포럼은 로그인이 필요하거나 크롤링이 금지되어
메타데이터로만 등록된다(`fetch_status = skipped (login/robots)`).

시드를 고친 뒤 삭제된 항목까지 깨끗이 반영하려면 볼륨을 지우고 다시 실행한다.

```bash
docker compose --profile trino down
docker volume rm opencrab-sample_opencrab_trino_data
```

## 서버 실행과 MCP 연결

```bash
docker compose --profile trino up -d api-trino            # REST + HTTP /mcp  (:8001)
docker compose --profile trino up -d --build web-trino    # 그래프 UI         (:3001)

# Claude Code에 Trino KB 전용 MCP 서버로 등록 (RF KB의 opencrab / opencrab-http 와 별개)
claude mcp add --transport http opencrab-trino http://localhost:8001/mcp \
  --header "Authorization: Bearer localcrab-dev-key"

# 또는 stdio
claude mcp add opencrab-trino-stdio -- \
  docker compose -f "$PWD/docker-compose.yml" --profile trino run --rm -T api-trino opencrab serve
```

## 확인

```bash
docker compose --profile trino run --rm -T api-trino python - <<'EOF'
import sqlite3
c = sqlite3.connect('/data/graph.db')
for r in c.execute("select space_id, node_type, count(*) from graph_nodes group by 1,2 order by 1"): print(r)
for r in c.execute("select relation, count(*) from graph_edges group by 1 order by 2 desc"): print(r)
EOF
```

질의 예시 (MCP `ontology_query`, 또는 `opencrab query`):

```bash
docker compose --profile trino run --rm -T api-trino opencrab query "retry-policy TASK exchange manager"
docker compose --profile trino run --rm -T api-trino opencrab query "worker graceful shutdown preStop"
```

- "spill을 켜면 어떤 outcome이 바뀌나?" → `lv-spill-enabled --lowers--> oc-oom-risk`, `--raises--> oc-query-latency`
- "coordinator 가용성을 떨어뜨리는 요인은?" → `c-coordinator-spof --degrades--> oc-coordinator-availability`, 그리고 이를 뒷받침하는 claim `cl-coordinator-no-ha`의 근거 TextUnit
- "벤더 경험칙 중 아직 검증되지 않은 것은?" → `Claim.status = candidate` (예: `cl-worker-64gb`, `cl-keda-over-hpa`)

## 데이터 백업 / 복원

SQLite·Chroma 파일이 일관되게 묶이도록 `api-trino`를 잠시 멈춘 상태에서 백업한다.

```bash
# 백업 → ./opencrab_data_trino.tgz
docker compose --profile trino stop api-trino
docker run --rm -v opencrab-sample_opencrab_trino_data:/data:ro -v "$PWD":/backup alpine \
  tar czf /backup/opencrab_data_trino.tgz -C /data .
docker compose --profile trino start api-trino

# 복원
docker compose --profile trino stop api-trino
docker run --rm -v opencrab-sample_opencrab_trino_data:/data -v "$PWD":/backup alpine \
  tar xzf /backup/opencrab_data_trino.tgz -C /data
docker compose --profile trino start api-trino
```

아카이브에는 `graph.db`(그래프), `opencrab.db`(SQL), `chroma/`(벡터), `docs/`(문서 저장소),
`trino_sources/`(내려받은 원본 페이지 캐시)가 들어 있다.

## 시드 확장 방법

1. 새 설정 속성: `levers`에 `{id, property, default, scope, node, doc, affects, raises|lowers|...}`를 추가한다.
2. 새 운영 주장: `claims`에 `statement`, `status`, `about`, 그리고 `sources: [{src, excerpt}]`를 추가한다.
   `src`에는 URL이나 내부 문서 파일명을 쓴다. 조사 문서에 없는 URL이면 메타데이터만 가진 Document가 자동으로 생긴다.
3. 새 소스 URL: 조사 문서 표에 추가하거나 시드의 `extra_sources`에 추가한다.
4. 관계 이름은 manifest의 META_EDGES에 있는 것만 쓸 수 있다. 예를 들어 claim에서 나가는 엣지는 없고, evidence → claim 방향만 허용된다.
