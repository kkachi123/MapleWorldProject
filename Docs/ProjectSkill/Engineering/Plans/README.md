# Plans — 이 프로젝트의 제작 계획

앞으로 할 일·승인 범위·완료 기준을 관리한다. 팀 책임·인계·권한은 [ChatRoles 운영 규칙](../../ChatRoles/README.md), 계획서 자체의 내용·양식은 [공통 Plan 작성 원칙](../../Plan_Writing_Guide.md)을 따른다.

현재(2026-12-05): 4단계 [StageRun Plan](4_StageRun.md)(10 Stage Run)은 2026-12-05 사용자 판정으로 완료했다(회차 1·2·3, 조건부 회차 4는 열지 않음, 결과는 [4단계 Feature](../Features/4_StageRun.md)). 남은 추적 StageRun-T06~T08·T11~T13·T15~T19는 그 Plan에 있다. 5단계 [GrowthSave Plan](5_GrowthSave.md)(성장·저장)은 2026-12-05 작성했고 막는 질문 Q1~Q10이 확정됐다. 회차 1은 2026-12-06 완료했다(READY 62e9bea, 사용자 V16). 2026-12-05 사용자 씬 분리 요구로 5회차(회차 2 = Title 맵·맵 선택·맵 이동, 새)가 됐고, 회차 2~5는 구현 승인 전이다(회차 2는 Title 에셋 선택·시작 지시 대기). 3단계 [BattleResult Plan](3_BattleResult.md)은 2026-11-29 사용자 판정으로 완료했고(결과는 [3단계 Feature](../Features/3_BattleResult.md)), 남은 추적 BattleResult-T01~T09는 그 Plan에 있으며 4단계 Plan이 분류했다.

| 계획 | 상태 |
| --- | --- |
| [5_GrowthSave](5_GrowthSave.md) | 5단계 계획, Q1~Q10 확정(2026-12-05), 회차 1 완료(2026-12-06 READY), 씬 분리로 5회차(회차 2 Title 맵·맵 이동은 Q22~Q25 확정, 에셋 선택·시작 지시 대기), Q11~Q21은 해당 회차 전 |
| [4_StageRun](4_StageRun.md) | 4단계 완료(2026-12-05), 추적 T06~T08·T11~T13·T15~T19 유지 |
| [3_BattleResult](3_BattleResult.md) | 3단계 완료, 추적 T01~T09 유지 |
| [CombatCore](CombatCore.md) | 2단계 후속 확인·부채 추적 |
| [CombatFoundation](CombatFoundation.md) | 전투 기반 후속 확인 |
| [CombatPause](CombatPause.md) | 전투 일시정지 후속 확인 |
| [MonsterCombat](MonsterCombat.md) | 몬스터 설정·진단 검토(6단계) |

## 위치·내용

- 단계별 파일: {단계번호}_{FeatureKey}.md. 번호는 로드맵과 맞춘다.
- 단계 없는 요소·후속 확인: {FeatureKey}.md.
- 수정·리팩토링 단기 계획: Engineering/{TaskName}Plan.md. 작은 변경은 기존 계획의 항목으로 관리할 수 있다.
- 의도·확정 요구·제안/미결정·포함/제외 범위·필수 경계·실행 단계·AI/사용자 확인 기준을 담는다.
- 현재 동작은 [Features](../Features/README.md), 상세 실행·실패·검증·인계는 [WorkRecords](../WorkRecords/README.md)로 연결한다.

## 편집·진행

- 기획: 요구·승인 상태·설계·기준. 개발: 구현 상태·다음 행동. QA: 확인 상태·남은 조건.
- 같은 파일은 순차 편집한다. 개발/QA가 요구를 변경해야 하면 기획·사용자 판단으로 돌린다.
- 미착수 / 구현 후 확인 대기 / 해당 범위 완료 / 보류를 구분하고 자동 검사와 사용자 직접 확인을 별도 표시한다.
- 후속 항목은 고유 ID·미실시 상태·실행 시점·기준을 유지한다. 계획 작성만으로 구현·테스트 승인을 간주하지 않는다.

## 완료·삭제

결과를 Features에 반영하고 필요한 미완료 추적·링크를 정리한 뒤 완료 계획만 삭제한다. 미확인·보류가 남으면 유지하거나 사용자 승인으로 후속 계획에 분리한다. 상세 작업 기록의 이관·삭제는 팀 운영 규칙을 따른다.
