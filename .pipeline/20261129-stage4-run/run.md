# 20261129-stage4-run

- 요청·승인: 사용자 "4단계 시작해 줘"(2026-11-29, 계획) → Plan 확정 303a2e1 → 사용자 "회차 1 시작"(2026-11-29) = 회차 1 구현 승인(R01~R13, Plan 4_StageRun.md 회차 1 범위).
- 모드: 구현·검증
- 상태: TESTING
- 갱신: 2026-11-29 메인
- 현재 담당: tester
- 다음 행동·대기 사유: [code] 커밋 버전으로 tester 독립 QA.
- 환경 가이드: 없음

## 원본 연결
- Plan: Docs/ProjectSkill/Engineering/Plans/4_StageRun.md (FeatureKey StageRun, 회차 1 = R01~R13, Q1~Q7 확정)
- Feature: 없음
- WorkRecord: Docs/ProjectSkill/Engineering/WorkRecords/StageRunWorkRecord.md (coder가 생성)
- 기획 결과: 4_StageRun.md 확정. 회차 1 Run 뼈대, 회차 2 방 카드·보물·안식처(+R23 HP 유지), 회차 3 상점·보스, 회차 4 조건부(인스턴스·실제 맵 전환)
- 구현 결과: StageRunWorkRecord.md 개발 절(회차 1 coder)
- 테스트 결과: 없음
- 리뷰 결과: 없음

## 실행·인계
- 대상 버전: 회차 1 기준 303a2e1(트리는 git rev-parse 303a2e1^{tree}). 미커밋: ui 폴더 CombatScreen 41+/41− (출처 미확인, Maker 재저장 또는 사용자 변경)
- 실행 주체: 메인 Opus 5.5(조율), planner = msw-planner 서브 에이전트(독립 실행)
- Maker: coder 종료 시 편집 모드(map01) 확인, coder 사용 종료
- 전달·완료: planner 요청

## 기록
- 2026-11-29 사용자 "4단계 시작해 줘". 3단계 완료 정리 6ac2913 push 뒤. run 생성, planner 호출.
- 2026-11-29 planner 4단계 Plan 초안 4_StageRun.md(FeatureKey StageRun, 회차 1~4, 막는 질문 Q1~Q7, 나중 질문 L1~L11). 사용자 질문.
- 2026-11-29 사용자 답: Q1 map01 한 맵 안 교체(실제 맵 전환 추적 시점 변경 동의), Q2 소유자 1명 고정, Q3 자동 시작·새 결과 화면, Q4 모두 머쉬맘, Q5 회차 1만 최대 HP·회차 2부터 유지(메인 추천 절충안), Q6 다음 Stage 버튼, Q7 직접 입력 "회수는 하지 말고 종료만"(2026-11-20 회수 결정 대체), 스크린샷 coder 3·tester 4.
- 2026-11-29 planner Plan 확정: EXP 회수 요구 제거(R06 회수 없음·R07 문구), R23·T02 추가, GameDesign §3·§6·§7.2·§7.4·§8, 로드맵 §2·§3·§4, F03·CombatPause-F01·FU-02·3단계 V04 시점을 "맵이 둘 이상 되는 첫 회차"로, CombatCore-V12는 회차 4. 메인 [StageRun][plan] 커밋·push.
- 2026-11-29 사용자 "회차 1 시작". 기준 303a2e1. planner 범위 확인은 303a2e1 Plan 확정(coder 절차·시작 조건 포함) 이후 변경이 없어 그 Plan으로 갈음. git status에 범위 밖 CombatScreen 미커밋 변경(41줄) 발견, coder에 분류 먼저 요청. coder 호출.
- 2026-11-29 coder 회차 1 완료: RunManager·RunCatalog·RunScreenController 새 파일, RunStageData·RunMonsterPoolData·RunRuleData, RunGroup·TransitionGroup 화면, MonsterManager(PrepareBattle·runId 전투 id·3단계 다시 전투 경로 삭제)·PlayerLevelComponent·UIPopup·CombatScreen(StageLabel)·map01(RunManager 부착). 빌드 LEA/LWA/Error 0. V01~V04·V07·V08·V10·V12·V11a PASS, V05·V06·V09·V11b·V13·V15 일부, V14 NOT_RUN. 구현 중 Run 28회 시작 결함 발견·수정(busy). 스크린샷 3/3. CombatScreen 범위 밖 미커밋 변경은 자식 배열·키 순서뿐(Maker 재저장, 값 동일)으로 분류. Plan 밖: RunRuleData FadeAckTimeoutSec=1.5(안전 제한), 재도전도 암전. Maker 편집 모드.
