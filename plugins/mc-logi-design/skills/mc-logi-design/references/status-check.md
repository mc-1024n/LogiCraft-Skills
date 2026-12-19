# 현황 읽기

모두 조회 도구다. 사용자 확인 없이 불러도 된다.

## 1. 읽는 순서

1. **킥오프**: `get_project_kickoff(project_id)` → `has_kickoff`, 아키텍처 전제 칸, `business_context`의 `problem_statement`·`key_goals`·`target_users`
2. **종류별 개수**: `query_items(project_ids=[id], group_by="type")`
   - 결과가 50종을 넘지 않으므로 `limit`은 기본값으로 둔다. 개수는 `groups[]`에서 읽는다.
3. **공통과 도메인 소속 구분**: `query_items(project_ids=[id], types=["adr","constant"], group_by="domain")`
   - 도메인이 없는 묶음이 공통이다.
4. **도메인 목록**: `list_items(project_id, type="domain")`
5. **도메인별 개수**: 도메인마다 `query_items(project_ids=[id], domain_ids=["DOMAIN-NNN"], group_by="type")`
6. **도메인 기능 상태**: 도메인마다 `list_items(project_id, type="domain_feature", domain_id="DOMAIN-NNN")` → 각 항목의 `status`가 `proposed`인지 `designed` 이상인지 센다
7. **리뷰 기록**(서버에 있을 때만): `list_design_reviews(project_id)` → 어느 게이트를 열었는지

도메인이 많으면(10개 넘음) 5·6번은 사용자가 물은 도메인과 진행 중인 도메인만 읽는다. 읽지 않은 도메인은 표에 「읽지 않음」으로 쓴다.

## 2. 무엇을 보나 (단계별 확인 항목)

| 단계 | 확인 항목 |
|---|---|
| 0 | 아키텍처 전제 5칸(통신 방식·배포 환경·아키텍처·규모·생애 단계) · 사업 배경 3칸(`problem_statement`·`key_goals`·`target_users`) |
| 1 | `requirement`, `feature`, `scenario_sketch` 개수. `nfr`는 있으면 적는다 |
| 2 | `domain` 개수 · 도메인마다 `domain_feature`가 1개 이상인지 · 공통 `adr` · `implementation_guideline` · 공통 `constant` · `glossary` · `permission_role` · `design_system` · `app_shell` · `navigation_tree`(뼈대) · `screen_spec` 뼈대와 와이어프레임 첨부(`list_static_renders`) · `diagram_c4_context`·`diagram_c4_container` |
| 3 (도메인마다) | `domain_feature` 중 `designed` 이상 비율 · `use_case` · `acceptance` · `api_endpoint` · `erd` · 그 도메인 `screen_spec`의 API 연결 |
| 4 | `test_scenario` · `deployment_spec` 또는 `diagram_deployment` |
| 5 | `screen_design` · `navigation_tree` |

화면이 없는 프로젝트(킥오프에 사용자 화면이 없다고 되어 있음)는 `design_system`, `app_shell`, `screen_spec`, `screen_design`, `navigation_tree`를 「해당 없음」으로 둔다. 킥오프가 비어 있어 화면이 있는지 모르면 화면이 있다고 보고 판정하고, 표 아래에 「화면 여부는 킥오프에서 정합니다」라고 한 줄 적는다.

## 3. 상태 판정

| 상태 | 기준 |
|---|---|
| 완료 | 그 단계의 확인 항목이 모두 1개 이상 있다 |
| 진행 중 | 일부만 있다 |
| 비어 있음 | 하나도 없다 |
| 해당 없음 | 위 화면 예외처럼 이 프로젝트에 필요 없다 |

3단계 도메인 줄:
- 도메인 기능이 모두 `designed` 이상이고 `use_case`와 `api_endpoint`가 있으면 **완료**.
- 도메인 기능이 모두 `proposed`이고 다른 상세 아이템이 없으면 **비어 있음**.
- 그 사이는 **진행 중**.

「완료」는 「다음 단계로 갈 수 있음」의 뜻일 뿐 품질 판정이 아니다. 품질 점검은 `mc-logi-domain-review`가 한다.
