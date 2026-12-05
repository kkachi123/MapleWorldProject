# 20261205-stage5-r1

- 요청·승인: 사용자 "회차 1 시작"(2026-12-05). 5단계 GrowthSave 회차 1(R01~R10, StageRun-T15, BattleResult-T07)의 구현·검증을 승인했다. 회차 2~4와 Q11~Q21은 범위 밖이다.
- 모드: 구현·검증
- 상태: TESTING
- 갱신: 2026-12-05 메인 조율 채팅
- 현재 담당: tester
- 다음 행동·대기 사유: R01-F01 수정 [code] 커밋 완료. tester가 새 버전으로 재검증한다(R01-F01, V01·V02, 사망→복귀, 시작 화면 입력 차단, N01 클릭, T15 F01, V04 3번째 Play, QA 오기 수정).
- 환경 가이드: 없음

## 원본 연결
- Plan: [5_GrowthSave](../../Docs/ProjectSkill/Engineering/Plans/5_GrowthSave.md) — 회차 1 요구 R01~R10, 회차 1 확인 기준, 회차 1 시작 조건(충족). planner 범위 확인은 계획 run(20261205-stage5-plan)의 마지막 반영으로 끝냈다.
- Feature: [4_StageRun](../../Docs/ProjectSkill/Engineering/Features/4_StageRun.md)(Q2·보물 (나)로 바뀌는 계약, 회차 1 결과 때 갱신)
- WorkRecord: [GrowthSaveWorkRecord](../../Docs/ProjectSkill/Engineering/WorkRecords/GrowthSaveWorkRecord.md)
- 기획 결과: Plan "사용자 결정"·"회차 1 시작 조건"
- 구현 결과: WorkRecord 개발 절(coder 완료, Play 5회 모두 Stop, 스크린샷 3/3)
- 테스트 결과: WorkRecord QA 절(대상 0b980f8)
- 리뷰 결과: WorkRecord 리뷰 절 "회차 1 리뷰"(대상 0b980f8, CHANGES_REQUIRED)

## 실행·인계
- 대상 버전: [code] 0b980f8fb5096f8a41857e34ceeee34cba9941ea, 트리 053124e163fb214e0a9d22d267558001815edb25. 미커밋: skills-lock.json(제외), GrowthSaveWorkRecord.md(QA 절). map01 SHA-256 7c573c0e…f278(변동 없음)
- 실행 주체: coder = msw-coder 서브 에이전트(독립 실행)
- Maker: tester 사용 종료, 편집 모드(map01). reviewer·메인은 사용하지 않음
- 전달·완료: coder 결과 확인 → [code] 커밋 → tester 요청

## 기록
- 2026-12-05 run 생성. 기준 상태를 기록하고 coder에게 회차 1을 요청했다.
- 2026-12-05 coder가 사용량 한도로 끊겼다가 재개했다. map01 SHA는 시작값 그대로였다. 이어서 사용자가 씬 분리(Title 맵에서 강화·설정·맵 선택, 맵 선택 시 해당 맵 스테이지 시작)를 요구해 coder에게 일시정지를 지시했다.
- 2026-12-05 사용자 답: 회차를 나눈다(저장 먼저). Title + 마을별 전투 맵, 목록 화면 + 헤네시스만, 판 종료 → Title. 회차 1 오버레이 시작 화면은 임시로 둔다(메인이 "아직 안 만듦"이라고 잘못 물었던 것을 정정한 뒤 다시 물음). planner가 Plan을 5회차(회차 2 = Title 맵·맵 선택·맵 이동, R23~R32·V50~V63)로 고쳤고 로드맵도 반영했다. coder가 회차 1 마무리를 재개했다.
- 2026-12-05 회차 2 질문 답(모두 추천안): Q22 설정은 "준비 중" 잠금, Q23 이동 방식은 시험 결과로 coder가 정하고 reviewer가 근거를 확인, Q24 기존 0.4초 암전, Q25 Title 캐릭터는 서 있고 이동 막음. Plan 반영은 회차 2 준비 때 planner가 한다.
- 2026-12-05 coder 완료. 메인 확인: map01 SHA-256 시작값 그대로, 발판 13(coder MapBuilder 읽기). DefaultPlayer는 컴포넌트 2개만 추가. ui 의미 비교: RunGroup BtnRetry→BtnHome("시작 화면으로"), BlankMeso→MesoText, TransitionGroup GroupOrder 5→6(StartGroup 5 때문, 사용자 사후 확인 필요). 남은 위험: 시작 화면이 떠 있을 때 ToastGroup(3)이 StartGroup(5) 아래라 저장 실패 안내가 가려질 수 있음(V16에서 확인).
- 2026-12-05 tester 완료. 판정: V01·V02·V05·V07~V11b·V13·V15 PASS, V03·V04 PASS(일부 NOT_RUN), V06·V12·V14 PARTIAL. 결함: V06-F01(low, 위조한 큰 seq가 본인 시작을 막음), V12-N01(결과 화면 버튼 실제 클릭 미확인, 입력 전달 안 됨 관찰). 관찰: 시작 화면 위 토스트가 흐림, 시작 화면 동안 몬스터 HP "0 / 0". 메인 확인: StartGroup GroupOrder는 5(tester 보고의 4는 오기), map01 그대로.
- 2026-12-05 reviewer CHANGES_REQUIRED. R01-F01(중)은 coder가 수정한다. V06-F01(낮음)은 회차 2 R28로, V12-N01은 재검증과 V16 실제 클릭으로 넘긴다. 토스트 흐림·HP 0/0은 V16에서 판단한다(고친다면 회차 2 R30). T15 F01은 재검증에서 실행하고 F02는 planner가 시점을 정한다. 메인이 OnBeginPlay 20~24행에서 무조건 초기화하는 것을 직접 확인했다.
- 2026-12-05 coder가 R01-F01을 고쳤다(PlayerProfileComponent.EnsureInit, 한 번만 초기화). 빌드 오류 0, Play 2회 모두 Stop. 메인 확인: map01 SHA 그대로, 바뀐 제품 파일은 이것 하나다.
