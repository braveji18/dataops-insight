# 02 인증과 워크스페이스 격리

- 상태: 초안 (2026-12-29)
- 저장 위치: `docs/design/02-tenancy-auth.md`
- 관련 문서: `00-scope.md`

## 결정

1. 사용자는 Keycloak이 발급한 토큰으로만 확인한다. 공유 API 키와 `X-User-Id` 헤더는 없앤다.
2. 워크스페이스는 서버가 토큰의 사용자와 멤버십 테이블을 대조해 정한다. 요청에 담긴 값은 사용하지 않는다.
3. 격리는 PostgreSQL 행 수준 보안(RLS)으로 강제한다. 애플리케이션 코드가 필터를 빠뜨려도 다른 워크스페이스의 행은 조회되지 않아야 한다.

## 요청 처리 순서

1. 토큰의 서명, 발급자, 만료, 대상(audience)을 확인한다. 실패하면 401을 반환한다.
2. 토큰의 `sub`로 사용자를 찾고, 이메일 인증 여부를 확인한다.
3. 멤버십에서 워크스페이스와 역할을 정한다. 없으면 403을 반환한다.
4. 토큰의 scope와 역할이 작업을 허용하는지 확인한다. 부족하면 403을 반환한다.
5. DB 트랜잭션을 시작하고 `app.workspace_id`를 설정한 뒤 쿼리를 실행한다.

첫 공개에서는 사용자 한 명이 워크스페이스 하나에만 속한다. 여러 곳에 속하는 기능을 추가하면, 선택한 워크스페이스를 서버에 저장하고 요청마다 멤버십을 다시 확인한다.

## 요구사항

| 번호 | 요구사항 |
| --- | --- |
| AUTH-01 | 서명이 틀리거나 만료됐거나 대상이 다른 토큰은 401 |
| AUTH-02 | 웹용 토큰으로 MCP를 호출하거나, MCP용 토큰으로 웹 API를 호출하면 401 |
| AUTH-03 | 브라우저의 JavaScript가 토큰을 읽을 수 없다. 웹 서버가 토큰을 보관하고 브라우저에는 HttpOnly, Secure 쿠키만 준다 |
| AUTH-04 | 쿠키를 사용하는 변경 요청은 CSRF 검사를 통과해야 한다 |
| AUTH-05 | 멤버십을 삭제하면 토큰이 아직 유효해도 다음 요청부터 거절한다 |
| TEN-01 | 다른 워크스페이스의 ID로 조회, 수정, 삭제하면 404. 상대 데이터는 바뀌지 않는다 |
| TEN-02 | `workspace_id`는 토큰과 멤버십에서만 정한다. 본문, 헤더, MCP 인자 값은 무시한다 |
| TEN-03 | 워크스페이스가 설정되지 않은 DB 연결은 0행을 반환한다 |
| TEN-04 | 벡터, 키워드, 그래프 확장 결과 모두에 격리가 적용된다 |
| TEN-05 | 두 워크스페이스가 같은 노드 ID를 써도 서로 덮어쓰지 않는다 |
| TEN-06 | 워커는 작업에 기록된 워크스페이스를 설정한 뒤에만 데이터를 읽고 쓴다 |
| TEN-07 | 원본 파일은 추측하기 어려운 키로 저장하고, 권한 확인 후 짧게 유효한 주소로만 내려준다 |
| TEN-08 | 캐시 키, 요청 한도 키, 로그에 `workspace_id`를 포함한다 |

TEN-01에서 403이 아니라 404를 쓰는 이유는, 그 ID가 존재한다는 사실도 알리지 않기 위해서다.

## 권한

| 작업 | 필요한 scope | viewer | editor | owner |
| --- | --- | --- | --- | --- |
| 검색, 문서 조회 | `kb:read` | 가능 | 가능 | 가능 |
| 업로드, 노드와 관계 수정 | `kb:write` | 불가 | 가능 | 가능 |
| 문서 삭제 | `kb:write` | 불가 | 가능 | 가능 |
| 사용량 조회 | `kb:read` | 불가 | 불가 | 가능 |
| 워크스페이스와 계정 삭제 | 웹에서만 가능 | 불가 | 불가 | 가능 |

동료 초대를 넣지 않으면 모든 사용자가 owner다. 역할 열은 그래도 처음부터 만들어, 나중에 초대 기능을 추가할 때 테이블을 바꾸지 않게 한다.

기존 `rebac.py`의 문서별 권한 기능은 첫 공개에서 사용하지 않는다. 워크스페이스 격리와는 별개의 기능이므로 격리 수단으로 쓰지 않는다.

## 데이터베이스 규칙

DB 계정을 둘로 나눈다. `kb_owner`는 마이그레이션에만 쓰고, API와 워커는 `kb_app`으로 접속한다. `kb_app`은 테이블 소유자나 superuser가 아니며 `BYPASSRLS` 권한도 없다.

```sql
CREATE TABLE nodes (
  workspace_id uuid NOT NULL REFERENCES workspaces(id),
  id           text NOT NULL,
  space        text NOT NULL,
  node_type    text NOT NULL,
  properties   jsonb NOT NULL DEFAULT '{}',
  PRIMARY KEY (workspace_id, id)
);

CREATE TABLE edges (
  workspace_id uuid NOT NULL,
  from_id      text NOT NULL,
  relation     text NOT NULL,
  to_id        text NOT NULL,
  PRIMARY KEY (workspace_id, from_id, relation, to_id),
  FOREIGN KEY (workspace_id, from_id) REFERENCES nodes (workspace_id, id) ON DELETE CASCADE,
  FOREIGN KEY (workspace_id, to_id)   REFERENCES nodes (workspace_id, id) ON DELETE CASCADE
);

ALTER TABLE nodes ENABLE ROW LEVEL SECURITY;
ALTER TABLE nodes FORCE ROW LEVEL SECURITY;

CREATE POLICY nodes_workspace ON nodes
  USING      (workspace_id = NULLIF(current_setting('app.workspace_id', true), '')::uuid)
  WITH CHECK (workspace_id = NULLIF(current_setting('app.workspace_id', true), '')::uuid);
```

`edges`와 `workspace_id`가 있는 다른 모든 테이블에도 같은 정책을 만든다. 요청마다 트랜잭션 안에서 값을 설정한다.

```sql
BEGIN;
SELECT set_config('app.workspace_id', $1, true);  -- true: 이 트랜잭션에서만 유효
-- 쿼리 실행
COMMIT;
```

- 기본 키에 `workspace_id`를 넣어 TEN-05를 지킨다.
- 외래 키에도 `workspace_id`를 넣어, 다른 워크스페이스의 노드나 없는 노드로는 관계를 만들 수 없게 한다.
- `NULLIF`는 커넥션을 재사용할 때 설정값이 빈 문자열로 남아 오류가 나는 것을 막는다.
- 사용자와 멤버십 테이블은 워크스페이스를 정하기 전에 읽어야 한다. 인증 모듈만 호출하는 전용 함수로 접근을 제한한다.

위 두 테이블과 정책은 PostgreSQL 16에서 조회, 수정, 삭제, 같은 ID 저장, 없는 노드 연결을 시험해 의도대로 동작하는 것을 확인했다. 벡터 검색과 커넥션 풀은 아직 시험하지 않았다.

## 원격 MCP

- MCP 서버는 토큰을 검증만 하고 발급하지 않는다. 발급은 Keycloak이 맡는다.
- 보호 리소스 메타데이터(RFC 9728)를 제공하고, 401 응답의 `WWW-Authenticate` 헤더에 그 주소를 담는다.
- 토큰의 audience가 MCP 서버 주소인지 확인한다. 받은 토큰을 다른 서비스로 전달하지 않는다.
- 도구 인자에서 `tenant_id`, `subject_id`, `path`를 제거한다.
- 검색 도구는 `kb:read`, 변경 도구는 `kb:write`를 요구한다.

## 막아야 할 공격

| 시나리오 | 대응 | 시험 |
| --- | --- | --- |
| 헤더나 MCP 인자로 다른 워크스페이스를 지정 | 값을 무시하고 멤버십으로 결정 | TEN-02 |
| 다른 사람의 노드 ID를 추측해 덮어쓰기 | 복합 기본 키와 RLS | TEN-01, TEN-05 |
| 개발자가 쿼리에서 필터를 빠뜨림 | RLS가 차단 | TEN-03, TEN-04 |
| 재사용된 DB 연결에 이전 사용자의 값이 남음 | 트랜잭션 범위로만 설정 | TEN-03 |
| 다른 서비스에서 발급된 토큰 재사용 | audience 확인 | AUTH-01, AUTH-02 |
| 악성 스크립트가 토큰 탈취 | 브라우저에 토큰을 두지 않음 | AUTH-03 |
| 가입을 반복해 무료 한도 우회 | 이메일 인증, 가입 속도 제한 | 06-operations.md에서 정의 |

## 검증

- `tests/isolation/`에 요구사항 번호를 이름에 넣은 테스트를 둔다. 예: `test_ten_01_cross_workspace_read_returns_404`
- 시험용 PostgreSQL에는 반드시 `kb_app` 계정으로 접속한다. 소유자나 superuser로 접속하면 실제 운영과 결과가 달라질 수 있다.
- 모든 API 경로와 MCP 도구를 목록에서 자동으로 읽어 두 계정으로 교차 호출한다. 새 경로를 추가하고 격리 시험을 빠뜨리면 CI가 실패해야 한다.
- `workspace_id` 열이 있는데 RLS가 꺼진 테이블이 있으면 CI가 실패해야 한다.

## 미결정

| 번호 | 질문 | 제안 |
| --- | --- | --- |
| 1 | 동료 초대를 첫 공개에 넣을 것인가? | `00-scope.md`의 1번과 함께 결정 |
| 2 | Google, Microsoft 로그인을 지원할 것인가? | 첫 공개는 이메일만 지원 |
| 3 | MCP 클라이언트 등록 방식은? | 사용할 Keycloak 버전이 Client ID Metadata Documents를 지원하는지 먼저 시험 |
| 4 | 토큰 유효 시간은? | 짧은 접근 토큰과 갱신 토큰을 쓰되, 값은 사용성 시험 후 결정 |
