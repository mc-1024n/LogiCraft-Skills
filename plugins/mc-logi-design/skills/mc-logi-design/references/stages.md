# 6단계 정본 표

## 1. 6단계 안내 (처음 시작할 때 사용자에게 보이는 글)

LogiCraft는 설계를 **6단계**로 진행하기를 권합니다. 단계가 끝날 때마다 리뷰 회의(G1~G5)를 열 수 있습니다. 회의를 열지 않아도 설계는 계속할 수 있습니다. 다만 앞 단계에서 정할 것이 비어 있으면 알려 드립니다.

| 단계 | 하는 일 | 만드는 것 | 예상 담당 | 단계 끝 리뷰 |
|---|---|---|---|---|
| 0 킥오프 | 프로젝트 목적과 쓰는 사람, 아키텍처 전제를 정한다 | 킥오프 사업 배경(목적, 목표, 포함·제외 범위, 쓰는 사람과 각자 하는 일), 아키텍처 전제(통신 방식, 배포 환경, 규모 등) | PL(목적·쓰는 사람은 요청자에게 확인) | 없음 |
| 1 요구 정리 | 무엇을 만들지 요청자와 합의한다 | RFP, 요구사항, 기능, 업무 시나리오, 비기능 요구 목표값 | 영업·PM, PL | G1 요구 이해 확인 (요청자) |
| 2 공통 틀 | 도메인을 나누고 공통 규칙과 화면 공통 틀을 정한다 | **PL**: 도메인, 도메인 기능 목록(제목만), 도메인 관계, 공통 ADR, 구현 지침, 공통 상수, 공통 용어, 권한 역할 목록, 외부 연동 대상, C4 컨텍스트·컨테이너<br>**디자이너**: 디자인 시스템, 공통 UI 컴포넌트, 앱 셸, 메뉴 뼈대, 그다음 화면 뼈대와 와이어프레임 | PL, 디자이너 | G2 설계 착수 브리핑 (개발자 전원) |
| 3 도메인 상세 | 도메인마다 상세 설계를 한다 | **개발자**: 도메인 기능 본문, 유스케이스, 인수 기준, API, ERD, 시퀀스·상태 다이어그램, 도메인 이벤트, C4 컴포넌트, 도메인 상수, 도메인 ADR, 화면 명세 상세(API·규칙·권한 연결), 외부 연동 상세<br>**디자이너**: 화면 디자인 초안 | 담당 개발자, 디자이너 | G3 도메인 상세 리뷰 (PL, 인접 도메인 담당자) |
| 4 통합 | 도메인 사이 계약과 공유 테이블을 맞춘다 | 통합 시험 시나리오, 배포 구성 상세 | PL | G4 통합 리뷰 (전체) |
| 5 최종 확인 | 요청자와 결과를 확인한다 | 화면 디자인 확정, 메뉴 확정, 업무 시나리오 재확인 | PL, 디자이너 | G5 요청자 최종 확인 (요청자) |

와이어프레임은 2단계에서 디자이너가 메뉴 뼈대를 만든 다음에 그립니다. 요구사항, 업무 시나리오, 권한 역할, 메뉴 뼈대, 도메인 기능 목록을 보고 그립니다. 3단계 개발자는 이 와이어프레임을 보고 화면 명세에 API와 규칙을 연결합니다.

3단계에서 공통 규칙이 필요해지면 도메인 ADR이나 도메인 상수로 먼저 쓰고 「공통 후보」로 표시하세요. 공통으로 바꿀지는 G3에서 PL이 정합니다.

## 2. 타입별 단계·담당

소속 구분: 아이템에 도메인(`domain_id`)이 있으면 도메인 소속, 없으면 공통이다.

| 타입 | 단계 | 조건 | 담당 |
|---|---|---|---|
| (킥오프 사업 배경) | 0 | `business_context`의 `problem_statement`·`key_goals`·`scope_in`·`scope_out`·`target_users` | PL(요청자에게 확인) |
| (킥오프 아키텍처 전제) | 0 | 통신 방식·배포 환경·아키텍처·규모·생애 단계 | PL |
| `rfp_item` | 1 | | 영업·PM 등록, PL이 나눔 |
| `requirement`, `feature` | 1 | | PL |
| `scenario_sketch` | 1 | 5단계에서 다시 확인 | PL |
| `nfr` | 1 | 목표값. 달성 방식은 2단계 공통 ADR | PL |
| `domain` | 2 | | PL |
| `domain_feature` | 2 | 목록: 제목만, `status: proposed` | PL |
| `domain_feature` | 3 | 본문: `status: designed` 이상 | 담당 개발자 |
| `adr` | 2 | 공통 | PL |
| `adr` | 3 | 도메인 소속 | 담당 개발자(PL 승인) |
| `implementation_guideline` | 2 | | PL·테크리드 |
| `constant` | 2 | 공통 | PL |
| `constant` | 3 | 도메인 소속 | 담당 개발자 |
| `glossary` | 2 | | PL |
| `permission_role` | 2 | 0단계 `target_users`의 역할을 옮겨 등록한다. 새로 지어내지 않는다 | PL |
| `external_system` | 2 | 연동 대상 | PL |
| `diagram_c4_context`, `diagram_c4_container` | 2 | | PL |
| `diagram_deployment` | 2 → 4 | 2단계는 뼈대, 4단계는 상세 | PL(또는 인프라 담당) |
| `design_system`, `app_shell` | 2 | | 디자이너(없으면 PL) |
| `ui_component` | 2 | 공통 부품 | 디자이너 + 프론트 개발자 |
| `navigation_tree` | 2 → 5 | 2단계는 뼈대, 5단계는 확정 | PL 구조, 디자이너 이름·아이콘 |
| `use_case`, `acceptance` | 3 | | 담당 개발자 |
| `api_endpoint`, `erd`, `domain_event` | 3 | 공유 테이블은 4단계에서 맞춤 | 담당 개발자 |
| `diagram_sequence`, `diagram_state`, `diagram_c4_component`, `class_diagram` | 3 | `class_diagram`은 선택 | 담당 개발자 |
| `screen_spec` | 2 → 3 | 2단계: 메뉴 뼈대의 화면마다 목적과 구역만 쓴 뼈대를 만들고 와이어프레임을 첨부한다(`upload_static_render`). 메뉴 뼈대보다 먼저 만들지 않는다. 3단계: API·규칙·권한을 연결한다 | 2단계 디자이너, 3단계 담당 개발자 |
| `screen_design` | 3 → 5 | 3단계는 초안, 5단계는 확정 | 디자이너 |
| `integration_spec`, `integration_point` | 3 | | 맡은 도메인 개발자 |
| `test_scenario` | 4 | | PL(또는 시험 담당) |
| `deployment_spec` | 4 | | PL(또는 인프라 담당) |

이 표에 없는 타입(운영, AI 거버넌스, 구현 자산 등)은 6단계 판정에 쓰지 않는다.

## 3. 단계별로 넘길 스킬·도구

| 단계 | 넘길 곳 |
|---|---|
| 0 | `get_logicraft_guide("kickoff")`로 질문지를 받아 인터뷰 → `update_project_kickoff`. 가이드가 「선택」으로 둔 사업 배경(`business_context`)도 이 스킬에서는 필수로 묻는다 |
| 1 | `mc-logi-brainstorming`(시나리오 발굴), `mc-logi-scene-sketch`(업무 시나리오 등록), 요구사항·기능은 `mc-logi-update` |
| 2 | 도메인·공통 ADR·상수·용어·권한 역할은 `mc-logi-update`, 용어 정리는 `mc-logi-glossary-align`, 디자인 시스템 방향은 `mc-design-shootout`, 등록은 `apply_design_preset` 또는 `register_design_system`·`register_ui_components`·`register_app_shell`·`register_navigation`, 와이어프레임은 `suggest_screen_spec`으로 화면 뼈대를 만든 뒤 `upload_static_render`로 첨부한다(Figma로 그리면 `mc-logi-figma-wireframe`) |
| 3 | `mc-logi-update`, `suggest_use_case`·`suggest_api_endpoint`·`suggest_erd`·`suggest_screen_spec` 등 제안 도구, 화면 디자인 초안은 `mc-logi-screen-design` |
| 4 | 도메인 감사는 `mc-logi-domain-review`, 통합 시험 시나리오는 `mc-logi-update` |
| 5 | 화면 디자인 확정은 `mc-logi-screen-design`, 업무 시나리오 재확인은 `mc-logi-scene-sketch` |
| 리뷰 | `get_logicraft_guide("design-review")`, `create_design_review` (서버에 있을 때만) |
