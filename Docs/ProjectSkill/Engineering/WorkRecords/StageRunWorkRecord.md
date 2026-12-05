# StageRun — 임시 작업 기록

- 연결 Plan: [4단계 Plan](../Plans/4_StageRun.md) 회차 1(R01~R13)·회차 2(R14~R19·R23~R25)·회차 3(R20~R22·R26~R37, 3-1·3-2 포함). run: `.pipeline/20261129-stage4-run/run.md`
- 상태·갱신일: 2026-12-05 4단계 완료(사용자 판정). 회차 1(2026-11-30)·회차 2(2026-12-02)·회차 3(2026-12-05) 모두 READY — 사용자 V11 수락이고, 조건부 회차 4는 열지 않았다(Q34 (가)). 필요한 결과·근거는 Feature와 Plan으로 옮겼다(아래 "완료 시 이관할 내용"). 이 기록의 삭제는 사용자 결정 대기다.
- 삭제 조건: 4단계 완료(사용자 판정) 뒤 필요 결과는 Feature로, 미완료 추적은 Plan으로 이관하고 링크 정리 후 삭제.

## 현재 재개 지점

**4단계 완료(2026-12-05 사용자 판정, [Plan 완료 판정](../Plans/4_StageRun.md#4단계-완료-판정-2026-12-05)).** 마지막 제품 버전은 `[code]` 421cf02(트리 1561587eb0c1f8c798518eda6af02e0a0356bb76), 회차 3 종료 커밋은 fc01549다. 열린 결함은 0이다. 이 기록에 이어 쓸 작업은 없다. 남은 일은 메인의 완료 문서 커밋·push와 이 기록·run의 정리(사용자 결정)다. 다음 작업은 5단계 계획이다.

(이전) 회차 3이 끝났다. 대상 버전은 `[code]` 421cf02이고, 이력은 c8d0dcd → 6fe910b(V40-F01) → 421cf02(3-2, R32~R37)이다. 회차 종료 커밋 fc01549는 push됐다.

**사용자 V11(2026-12-05, PC Maker, 421cf02):** "회차 3-2 리뷰" 절의 최종 목록 1~8에 "모두 괜찮음"이라고 답했다. RED 코인 아이콘과 HUD 위치·크기는 그대로, 승리 팝업이 몬스터 HP 막대를 더 가리는 것은 (가) 그대로 둔다. 바꿀 것은 없다. 가격·난이도에 대한 따로 의견은 없어 밸런스 평가로 세지 않는다.

결과·미확인·추적 정리는 [Plan 회차 3 결과](../Plans/4_StageRun.md#회차-3-결과-2026-12-05-종료)와 [추적](../Plans/4_StageRun.md#추적)에 있다.

## 역할 간 인계

- 인계일·다음 담당·승인 범위: 2026-12-05, planner(4단계 완료 판정 문서 정리) → 메인. 승인 근거는 사용자 Q34~Q38 답이다. 5단계는 승인되지 않았다.
- 변경 파일·버전: 제품 파일 변경 없음(421cf02 그대로, fc01549 뒤 제품 변경 없음). 이번 정리는 문서만 바꿨다. 대상은 Plan, Feature, 로드맵, GameDesign §1, 후속 계획 3개(CombatCore·CombatFoundation·CombatPause)의 시점 문구, Plans·Features·WorkRecords README, 이 WorkRecord, ChatRoles README다.
- 이미 확인한 조건·미확인: 아래 개발·QA·리뷰 기록의 차수별 절과 Plan 회차 3 결과의 NOT_RUN.
- 다음 행동: 메인 커밋·push. 이 WorkRecord와 run의 정리(삭제·고정 링크)를 사용자에게 확인한다. 5단계 계획은 사용자 시작 지시 대기다.
- Maker: 이번 정리에서 쓰지 않았다. 마지막 관찰 모드는 각 담당의 마지막 절에 있다.

## 감독·인계 기록

(메인 조율 채팅이 갱신)

## 개발 기록

### 2026-11-29 coder

**기준·사전 확인**

- 기준 303a2e1. `map/map01.map` `MapBuilder.getTileMapMode()` = 0(MapleTile). 플레이어 Body는 3단계 기록과 같다(`DefaultPlayer` Rigidbody 활성).
- **범위 밖 미커밋 `ui/CombatScreen.ui`(41+/41−) 분류: 의미 변화 없음(재저장 순서·키 순서만).** UIBuilder로 HEAD 블롭과 작업 트리를 비교했다(33개 엔티티 모두 id·경로·컴포넌트 값 동일). 다른 점은 둘뿐이다. ① `MonsterHpBar/Portrait`의 자식 `Base`·`Image`가 파일 안에서 배열 순서만 바뀜(displayOrder는 Base 0·Image 1 그대로), ② 같은 `Portrait`의 `MaskComponent` 키 순서(`Shape`↔`Padding`)만 다름. Maker 재저장으로 보이며 되돌리지 않았다. 이후 이 파일에 Stage 글자를 더해 `[code]`에 들어간다.
- 같은 맵 안 즉시 배치: 3단계의 `PlayerComponent:MoveToEntity`·`Respawn` 경로를 그대로 쓴다. 1단계 이동·복귀 계약(클라이언트 소유 물리, `PlayerMoveComponent`)과 충돌하지 않는다. 승리 팝업의 "result" 입력 차단이 걸리면 홀드 입력이 `ReturnToIdle`로 정리돼 있고, 서버가 위치만 BattlePos2로 옮긴다(이동 중이면 이동 구간이 즉시 도착으로 끝남). 새 애니메이션·이펙트·사운드는 만들지 않았다(사망 모습은 3단계 엔진 기본, 암전은 직접 만든 검은 덮개).

**변경 파일(제품)**

- 새로 만듦: `RootDesk/MyDesk/Catalog/RunCatalog.mlua`(+자동 `.codeblock`), `RootDesk/MyDesk/Managers/RunManager.mlua`(+`.codeblock`), `RootDesk/MyDesk/UI/RunScreenController.mlua`(+`.codeblock`), `RootDesk/MyDesk/DataSet/RunStageData`·`RunMonsterPoolData`·`RunRuleData`(각 `.userdataset`+`.csv`), `ui/RunGroup.ui`(Run 결과 화면), `ui/TransitionGroup.ui`(암전 덮개).
- 고침: `RootDesk/MyDesk/Managers/MonsterManager.mlua`, `RootDesk/MyDesk/Player/PlayerLevelComponent.mlua`, `RootDesk/MyDesk/UI/UIPopup.mlua`, `RootDesk/MyDesk/Player/PlayerHealthComponent.mlua`(주석 한 줄), `ui/CombatScreen.ui`(Stage 글자 추가 + 위 재저장 순서), `map/map01.map`(`MonsterManager` 엔티티에 `script.RunManager` 부착, MapBuilder `upsertComponent`. 다른 값 변경 없음).
- 스크립트는 빌더로 쓴 `.ui`·`.map` 외 `.model`·`.codeblock`을 직접 고치지 않았다(`.codeblock`은 Maker가 자동 생성).
- **Maker 재저장으로 바뀐 범위 밖 파일: 없음**(`git status` 기준 위 목록 밖 변경 없음, `run.md`는 메인 관리).

**변경 이유(요구별)**

| 요구 | 구현 |
| --- | --- |
| R01 Run 수명 | `RunManager`(map01 `MonsterManager` 엔티티의 서버 @Component). 서버가 소유자·`runId`(`userId-순번`)·단계(IDLE·STAGE·CLEAR·SHOP·FADEOUT·HOLD·FADEIN·RESULT)를 `@Sync`로 가진다. Play 시작 때 준비된 첫 사용자로 자동 시작(전환 없이 Stage 1). 종료(성공·실패)는 `EndRun`이 runId당 한 번(RESULT·IDLE이면 무시). 중단(소유자 이탈·접속 종료·방 준비 실패)은 `AbortRun`으로 결과 없이 판·상대를 지움 |
| R02 Stage 순서 | `RunCatalog`가 `RunStageData`를 검증해 읽음(고유 id·한 마을·StageNo 1부터 빈틈 없음·StageType 4종·보스 행 MonsterKey). 무효면 경고 1회 뒤 `EnsureInitialized`=false → Run 시작 거부 |
| R03 방 전환 | `BeginTransition`→FADEOUT(클라 암전 0.4초)→소유자 화면이 가려지면 `ReportCoverReady` 알림(없으면 제한 시간)→HOLD에서 방 준비(`PrepareStage`)→FADEIN(0.4초)→`ActivateStage`로 방 UI·전투 시작. 클라이언트는 전환 중 입력 차단 출처 `"transition"`. 같은 요청은 단계 검사로 한 번만. 이전 방 정리는 `ResetPlayerCombat`(반격 기회·공격 예약·가드/회피 기록·정지 소유)와 상대 교체(`DoSpawn`/`ClearOpponent`가 예약 공격·칸 표시·슬로우·그로기를 지우고 이전 몬스터 파괴) |
| R04 전투 방 연결 | `MonsterManager.PrepareBattle(monsterKey)`가 받은 키의 MonsterData 행으로 스폰(무작위 고르기 삭제). 탐험은 `RunMonsterPoolData` 가중치, 보스는 Stage 행 키. 전투 id = `runId-순번`. `Settle`에 runId 전달·기록, `GetRunRecords(runId)` 추가 |
| R05 승리 뒤 다음 Stage | 정산→die 끝 모습→기존 승리 팝업(버튼 "다음 Stage", 마지막 Stage는 "결과 보기")→`RequestAdvance`(서버가 소유자·단계·팝업 토큰 확인)→암전→다음 Stage. 마지막 Stage 승리는 `EndRun("SUCCESS")` |
| R06 실패 | `MonsterManager.EndBattle`이 정산(패배 EXP 0)한 뒤 `RunManager.OnBattleEnded("DEFEAT")`→`EndRun("FAILURE")` 한 번. 패배 결과 팝업은 만들지 않음(`UpdateResult`가 VICTORY만 `ShowResult`). 정산한 EXP·Level은 건드리지 않음(회수 함수 없음). 전투 밖 사망(승리 대기·상점)도 `RunManager.OnUpdate`가 실패로 처리 |
| R07 Run 결과 화면 | `ui/RunGroup.ui` + `RunScreenController`. 성공·실패 제목, 도달 Stage, 처치 기록(이름 ×횟수), 그 판 EXP 합과 전투별, 실패면 "그 판에서 얻은 EXP는 유지됩니다", 한 판 한정 요소 소멸 안내, 버튼 "재도전" 하나. 입력 차단 출처 `"runresult"`. 동기화된 결과 값만 읽어 다시 열어도 지급 없음 |
| R08 재도전 | `RequestRetry(runId)`(소유자·RESULT 단계·runId 확인)→같은 전환 순서로 새 `runId`·Stage 1·새 상대·BattlePos2·부활·HP 최대. Level·EXP 유지. 3단계 `RequestRestart`·`RestartBattle`·`RestartBattleStep`·결과 팝업 "다시 전투" 삭제. 진행 중 표시는 단계(phase)와 `busy` 한 곳 |
| R09 부활·복귀 | 자동 부활 억제(`RespawnDuration`) 유지. 부활은 재도전의 `PlacePlayer`에서만. `RespawnPosition`은 Run 시작·재도전·Stage 진입 때 BattlePos2로 |
| R10 Stage 표시 | `CombatScreen.ui`의 `StageLabel`("마을 · Stage n/10"). 위치 y=-76~-100(몬스터 HP 막대 하단 -72, BattleSignals 상단 -100) 가운데, 880x24, 글자 22(`#FFFFFF`+외곽선 `#2D2D2D` 0.2, 테마 짝). 마을 이름은 `RunRuleData.VillageDisplayName` |
| R11 1인 격리 | 대결 쌍을 "맵에 정확히 1명"에서 Run 소유자로 변경. 다른 사용자는 Run을 시작하지 못하고 `NoticeOthers`가 한 번 토스트("다른 플레이어가 진행 중입니다"). 클라이언트 화면은 `OwnerUserId`가 내 id일 때만 표시 |
| R12 HP | 전투 방 진입(`PlacePlayer(fullHp)`)마다 플레이어 HP 최대. 상점 Stage는 HP를 건드리지 않음. 몬스터는 방마다 표 HP |
| R13 임시 Stage | 탐험 = 카드 없이 전투, 상점 = 기존 팝업 모양에 "상점\n준비 중입니다."와 버튼 "다음" |

**T08 (가):** `ClearOpponent`가 `CurrentMonsterDataId`를 0으로 비움(상점 Stage에서 이름·초상이 비는 것을 확인).

**표시 순서(displayOrder, UIGroup GroupOrder):** CombatScreen 1(HUD), PopupGroup 2(승리 팝업·상점 안내, 덮개 검은 60% 포함), ToastGroup 3, **RunGroup 4(Run 결과 화면)**, **TransitionGroup 10(암전 덮개, 가장 위)**. (reviewer 보충 2026-11-29: 10은 파일에 저장된 값이다(UIBuilder로 읽음). tester가 Play 중 읽은 값은 5로, 엔진이 그룹 순서를 0~5로 다시 매긴 값으로 보인다. 어느 쪽이든 가장 위다. 2026-11-30 갱신: Maker가 파일 값도 5로 다시 저장했고 사용자 결정 "5 그대로 커밋에 포함"으로 `[code]` 9350bf7에 들어갔다. 지금 파일 값은 5다.) 모두 `GroupType` 2(UIType)는 기존 Popup·Toast와 같은 값. 암전은 TransitionGroup 루트의 `CanvasGroup.GroupAlpha`를 실시간(`ElapsedSeconds`)으로 바꾸고 투명해지면 루트를 `Enable=false`로 둔다.

**`RunRuleData` 위치 결정:** 새 표 `RunRuleData`(열 `id`,`Value`)로 둠. `CombatRuleData`는 열 구조가 한 행·고정 숫자 열이라 이름별 행을 더하면 기존 검증이 깨지므로 분리.

**표 값(DataSet):** `RunStageData` 10행(1~3·6~8 EXPLORE, 4·9 SHOP, 5 MIDBOSS mushmom, 10 BOSS mushmom), `RunMonsterPoolData` 1행(mushmom, Weight 1), `RunRuleData` 4행(`FadeOutSec` 0.4, `FadeInSec` 0.4, `FadeAckTimeoutSec` 1.5, `VillageDisplayName` 헤네시스). CSV는 기존과 같은 UTF-8 BOM·CRLF, `.userdataset` CoreVersion 26.11.0.0·serveronly true. 새 EntryKey UUID 3개 생성.

**Plan 밖 조정(사용자 확인 대상)**

1. `RunRuleData`에 `FadeAckTimeoutSec`=1.5 행을 더함(Plan 표의 행 목록에 없음). 암전 완료 알림이 오지 않을 때 방 교체를 기다리는 안전 제한이며 규칙 값이 아니다. 지연이 있는 접속에서 가림이 덜 끝난 채 방이 바뀌는 것을 막으려고 서버가 소유자 클라이언트의 "완전히 가려짐" 알림(`ReportCoverReady`)을 기다리는 구조로 구현했다.
2. 재도전도 같은 암전 전환을 거친다(Plan R08은 암전을 명시하지 않았으나 Q1 방 진입 순서와 일관).
3. 활성 마을은 `RunStageData`의 `VillageId`에서 파생(한 마을 강제 검증)한다. 선택 행을 새로 만들지 않았다. 마을이 늘어나는 6단계에서 다시 정한다.
4. 상점 Stage 대기 중 플레이어는 BattlePos2에 서 있고 이전 상대는 지워진다.

**발견·수정한 결함(구현 중)**

- 상대 준비(애니메이션 클립 동기 로드) 중 엔진이 `OnUpdate`를 끼워 넣어 Run이 한 프레임에 28번 시작됨(runSeq 1~28, 같은 스폰 반복). 원인은 `RunPhase`가 갱신되기 전 재진입. `RunManager.OnUpdate`에 `busy` 표시를 두고 `StartRun`·HOLD 준비 구간을 감싸 해결(2번째 Play부터 Run 시작 1회). `PrepareBattle`은 스폰 전에 전투 시작 허용(gate)을 먼저 닫는다.

**기본 검증(실제 실행, Maker 편집 모드 → Play 3회, 스크린샷 3장)**

- 빌드: `maker_refresh_workspace` 뒤 `maker_build_logs` LEA/LWA/Error 0(Info LIA만). Play 중 콘솔 `LEA-`·`LWA-`·error·warning 검색 0건.
- V01: Play 시작 때 `Run start run=…-1`(1회), Stage 1, 소유자 = 그 사용자, 입력 차단 없음, 전투 id `{userId}-1-1`(runId 접두).
- V02: 자연 승리 Stage 1→2, 프로브(`BeginTransition` 직접 호출, 서버 함수)로 Stage 4·5·9·10 경계: 4·9 SHOP(상대 없음·안내 팝업), 5 MIDBOSS·10 BOSS(mushmom, 서버 Stage와 `RunScreen stage label` 일치).
- V03: 클릭 시각→FADEOUT(서버 18.685)→클라 가림 완료 알림 19.161→HOLD(19.178, 경과 0.493s)→`stage prepared`(19.195)→FADEIN(19.211)→STAGE(19.619, 밝힘 0.4s). 전환 중 `input block source=transition`. 승리 팝업 클릭 2회+직접 요청 1회는 전환 1회(나머지 `advance rejected reason=phase`). 슬로우·그로기 중 승리 경로는 **미실시**(상대 교체로 지움 소스 확인만).
- V04: Stage 10 자연 승리→버튼 "결과 보기"→`Run end kind=SUCCESS reached=10/10 kills=머쉬맘 ×2 expTotal=240`, 결과 화면 표시(스크린샷).
- V05(부분): 승리 후 패배가 아니라 "승리 0회 패배"(첫 Play)와 "승리 1회 뒤 재도전 후 패배"(Lv2/140 유지, EXP 합 0, `kind=FAILURE`, "유지" 문구) 확인. 승리 2회 뒤 패배는 미실시.
- V06: 승리 0회 패배(Level·EXP 불변, 실패 결과 1개) 확인. 레벨업 직후·최고 레벨·동시 전투 불능은 **미실시**.
- V07: 승리 팝업·재도전 요청 중복은 한 번만 수락(`advance/retry rejected reason=phase`). 클라이언트의 `RequestAdvance` 직접 호출은 토큰이 맞아도 단계 검사로 한 번뿐. 클라이언트 시작 요청: `StartRun`은 ServerOnly라 클라이언트에서 호출할 수 없음(소스).
- V08: 성공 뒤 재도전 1회, 실패(보정 Hp=0 프로브·자연 사망) 뒤 재도전 2회 — 새 runId(-2·-3·-4), Stage 1, 새 머쉬맘(HP 100/100), x=0.00=BattlePos2, 부활(`wasDead=true hp=100/100`), Level·EXP 이어짐, "다시 전투" 경로 삭제.
- V09(부분): 자연 사망 뒤 약 12초 동안 `isDead=true`·RESULT 유지(자동 부활 억제). 정확한 10초 대기 기록은 tester 몫.
- V10: 결과 화면 중 Stop(첫 Play)과 전환 중 Stop → 다음 Play에서 Run 1회 정상 시작, 덮개·결과·팝업·입력 차단 모두 해제 상태. 전투 중 Stop은 같은 정리 경로(소스)이며 별도 실행은 미실시.
- V11b: `play -virtual_player 1`로 두 번째 사용자 생성(프로브 수준): `Run start rejected user={userId2} reason=owner active`, 소유자 전투(`-1-1` ACTIVE)·대결 쌍 유지. 실제 다중 접속은 NOT_RUN.
- V12: 피해 64/100 상태에서 다음 방(Stage 5) 진입 → HP 100/100.
- V13(부분): 승리 팝업 문구·EXP/Level 정산·die 1회 정지·플레이어 공격 피해(몬스터 HP 100→90) 정상. ×2.2·피해 일치·HUD V12~V15 핵심은 별도 실행하지 않음(소스 변경 없음).
- V15(부분): `ui_lint` 3개 파일 clean. Stage 글자 y=-76~-100은 HP 막대(-24~-72)와 BattleSignals(상단 -100) 사이 28px 틈에 들어가 겹침 없음(스크린샷 1에서 확인). 한 화면 한 테마(simplefantasy Panel_04·Btn_W190_01). 3단계 Q21(레벨업 토스트가 위쪽 HP 막대·Stage 글자와 겹침)은 이번에 다시 보지 않았다(T06 이월 유지).
- 스크린샷 3장(상한 3): `<Maker 스크린샷 폴더>/maker_play_20261129_155316_730.png`(암전이 걷힌 뒤 Stage 2 전투+Stage 표시), `<Maker 스크린샷 폴더>/maker_play_20261129_155350_767.png`(성공 결과 화면), `<Maker 스크린샷 폴더>/maker_play_20261129_155403_847.png`(실패 결과 화면).

**미실시·부분(NOT_RUN 포함)**

- V14 데이터 오류(열 누락·Stage 빈틈·모르는 StageType·시간 값 오류, 바이트 복원)는 실행하지 않았다(tester). 검증 로직은 `RunCatalog`에 구현.
- V05 승리 2회 뒤 패배, V06 레벨업 직후·최고 레벨·동시 불능, V03 슬로우·그로기 중 승리, V13 ×2.2·HUD 핵심.
- 모바일·실기기 터치, 실제 다중 접속, 실제 맵 전환은 Plan대로 NOT_RUN.

**다음 행동:** tester가 같은 버전으로 위 미실시를 확인하고 사용자 V11(Plan "회차 1 사용자 직접 확인")을 준비한다. 사용자 확인 필요: 위 "Plan 밖 조정" 1~3, 실패 문구(L13), 버튼 크기·결과 화면 모양(7단계 전 다듬기).

### 2026-11-29 coder — 수정 차수 1-2 (사용자 V11 결함 StageRun-V11-F01·F02, 기준 [code] e8fb8c8)

사용자 V11(2026-11-29): "스테이지 시작 마다 피격,패링 같은 알림이 뜸"(F01), "저스트 회피 성공 후 공격 시 상대 피격이 안됨"(F02). 나머지는 수락. Plan 밖 조정 1~5는 유지.

**F01 — Stage 시작마다 이전 판정 알림이 다시 뜸: 원인 확인·수정**

- 원인(로그로 확인): `UI/CombatInputController.OnUpdate`가 "마지막으로 본 판정 순번(`_T.feedbackSequence`)"이 플레이어의 `DefenseFeedbackSequence`와 다르면 새 판정으로 보고 1초간 문구를 띄운다. 대결 쌍이 없을 때(`ClearSignals`)마다 이 순번을 nil로 지우므로, 방 전환·재도전으로 새 대결 쌍이 설 때 첫 프레임에 nil ≠ 지난 전투의 순번이 되어 마지막 판정(HIT·PARRY 등)이 다시 표시됐다. 수정 전 로그에서 모든 `Battle begin`과 같은 초에 `HUD feedback=…`가 한 번 더 찍혀 있었다(예: 16:22:25 PARRY, 16:23:22 HIT, 16:24:47 HIT, 16:27:49 HIT와 각 Battle begin 시각 일치). 서버 값(`DefenseFeedback`)은 그대로이고 클라이언트 표시 기준만 초기화되지 않은 것이 원인이다.
- 변경: `RootDesk/MyDesk/UI/CombatInputController.mlua` 한 곳. 순번이 nil(새 대결 쌍)이면 현재 순번을 표시 없이 기준으로만 저장하고(`[VRF] CombatCore HUD feedback baseline seq=… shown=false`), 그 뒤 순번이 바뀔 때만 기존처럼 표시한다. 서버·정산·결과 화면은 건드리지 않았다.
- 검증([VRF], Play 1회): 전환 — HIT(seq 1) 직후 Stage 2 전환, 새 대결 쌍에서 `baseline seq=1 kind=HIT shown=false`만 찍히고 `HUD feedback=HIT`는 다시 찍히지 않음. 재도전 — 자연 사망 뒤 재도전, `baseline seq=4 shown=false`만 찍힘. 새 전투의 실제 판정은 정상 표시(Stage 2 중 `HUD feedback=HIT` 16:29:06·16:29:10·16:29:14). 빌드 LEA/LWA/Error 0.

**F02 — 저스트 회피 성공 직후 공격이 맞지 않음: 재현·원인 특정, 수정하지 않음(NEEDS_DECISION)**

- 재현: 프로브(서버 `GrantCounter` + 서버에서 플레이어 상태 ATTACK 진입)로 "저스트 회피 직후 몬스터가 복귀 점프 중" 상황을 만들어 재현했다. 10타 모두 `[VRF] PlayerHitRule fail rule=targetHittableSegment hit=1..10`이었고 반격 기회(×2.2)는 공격 시작 때 소비돼 사라졌다. 자연 입력(실제 저스트 회피)으로의 재현은 하지 않았다(프로브 한계, 사용자 보고와 같은 메커니즘으로 판단).
- 원인: 입력 거부나 칸·위치 문제가 아니라 **플레이어 타격 규칙 `targetHittableSegment`**. 몬스터(`OrangeMushroomAttack`)는 공격 점프의 출발(approach)·복귀(return) 구간에서 `ApproachHittable=false`·`ReturnHittable=false`라 맞지 않는다. 저스트 회피가 확정되는 순간(착지 = 판정)에 몬스터는 곧바로 복귀 점프(`Monster_Attack.OnAttackComplete` → `PerformReturnMotion`)에 들어가고, 저스트 성공은 같은 순간 슬로우(×0.5, 2.0초)를 걸어 복귀 점프가 약 1.0초(JumpDuration 0.5 ÷ 0.5)로 늘어난다. 플레이어가 회피 복귀를 마치고 곧바로 공격하면 그 공격의 타격 구간이 이 복귀 점프에 걸려 전부 막힌다. 공격 시작(`DoAttack`)이 반격 기회를 소비하므로 ×2.2도 함께 사라진다. 다른 가능한 원인(몬스터 무적 상태·공격 중 상태·공격 범위)은 이 로그에서 규칙 이름이 `targetHittableSegment` 하나로 확인돼 해당 없음. (플레이어 쪽 "회피 복귀 중 입력 무시"는 별도 규칙이며 입력이 거부되면 공격 모션 자체가 나오지 않으므로 사용자 보고 "공격 시 피격이 안 됨"과는 다름. 자연 입력에서는 두 가지가 겹쳐 체감될 수 있음.)
- 회귀 여부: **이번 4단계 회귀 아님, 이전부터 있던 동작.** `git diff 303a2e1 e8fb8c8`에 `OrangeMushroomAttack`·`MonsterAttackMotion`·`PlayerCombatComponent`·`Monster_Attack`·`MonsterAttackComponent` 변경이 없다. 구간별 피격 가능 규칙은 2단계 회차 C 커밋 5a605ba(`ReturnHittable` 도입)에서 들어왔다.
- 규칙 대조: [GameDesign §4.2](../GameDesign.md) "플레이어 공격이 맞는 조건(2026-11-05 사용자 결정)": 몬스터는 공격 점프(출발·복귀) 중에는 맞지 않는다. 한편 같은 문서의 "저스트 회피 성공 후 2.0초 안의 다음 직접 공격 1회 전체 타격에 ×2.2" 규칙과 겹치는 지점이라 규칙 간 충돌이다. 의도된 규칙에 따른 동작이어서 수정하지 않고 선택지를 반환했다.
- 사용자 체감: 저스트 회피로 "성공" 문구·반격 준비 표시가 뜬 직후 공격해도 상대에게 데미지 숫자가 나오지 않고, 기회(2.0초 ×2.2)는 그 공격으로 사라진다. 약 1초 기다렸다가(복귀 점프 종료 후) 공격해야 맞는다.
- 선택지: (A) `OrangeMushroomAttack.ReturnHittable`을 true로(복귀 점프 중에도 맞음, 모델 값 하나, 가장 직접적, 확정 규칙 2026-11-05 변경, 일반 공격도 복귀 중 맞게 됨). (B) 맞는 타격이 하나도 없는 공격은 반격 기회를 소비하지 않음(규칙 "다음 직접 공격 1회" 해석 변경, 첫 공격은 여전히 헛침). (C) 현재 규칙 유지(안내만). 추천 A.

**N01 정리:** `MonsterManager.SetRunId`(호출처 없음)를 삭제했다. `Grep`으로 RootDesk 전체에서 참조 0 확인.

**변경 파일:** `RootDesk/MyDesk/UI/CombatInputController.mlua`, `RootDesk/MyDesk/Managers/MonsterManager.mlua`(SetRunId 삭제), 이 기록. 범위 밖 Maker 재저장 변경 없음.

**검증 요약:** refresh 뒤 `maker_build_logs` LEA&·Error 0. Play 중 콘솔 `warning` 0, `LEA-`는 16:06:35의 `MakerScript` 타이머 3건(이전 Play의 프로브 스크립트 타이머로 보이며 이번 수정과 무관, 제품 코드 아님)뿐. 스크린샷 0장. Maker는 Stop 후 편집 모드.

### 2026-11-30 coder — 수정 차수 1-3 (StageRun-V11-F02 사용자 결정 "저스트 성공 때만 복귀 중 맞음", 기준 [code] b328a47)

- 구현(몬스터 공통, 머쉬맘 전용 아님): `Monster/MonsterAttackComponent.ResolveAttack`이 방어 결과가 `JUST`로 확정되면 슬로우를 건 직후 `MonsterAttackMotion:AllowReturnHit(snapshot.id)`를 부른다(서버 전용 메서드 `@ExecSpace("ServerOnly")`, 클라이언트는 호출할 수 없다). `MonsterAttackMotion`은 그 공격 순번을 `_T.justReturnAttackId`에 기억하고, `IsHittableNow`(플레이어 타격 규칙 `targetHittableSegment`가 묻는 진입점)에서 **현재 구간이 "return"이고 현재 공격 스냅샷의 순번이 기억한 순번과 같을 때만** true를 돌려준다. 그 밖에는 기존 `IsSegmentHittable(구간)` 선언을 그대로 쓴다(`OrangeMushroomAttack`의 Approach/ReturnHittable 기본값 불변).
- 허용이 꺼지는 조건(별도 해제 코드 없이 자동): 복귀가 끝나 구간이 "none"이 되면 return이 아니므로 닫힌다. 다음 공격은 순번이 달라 닫힌다. 공격 취소·전투 종료·사망·방 전환은 `ClearOpponentExecution`/`CancelPendingAttack`이 스냅샷을 지우거나 몬스터를 파괴하므로 남지 않는다. 가드·일반 회피·패링·피격 뒤에는 켜지지 않는다. 수치는 바꾸지 않았다.
- 변경 파일: `RootDesk/MyDesk/Monster/MonsterAttackMotion.mlua`, `RootDesk/MyDesk/Monster/MonsterAttackComponent.mlua`.
- 검증(Play 1회, 빌드 LEA·Error 0, Play 중 `LEA-` 0):
  - **저스트 직후 복귀 중 공격 — 프로브 입력, 판정 경로는 실제**: 서버 프로브가 플레이어를 회피 상태로 만들고 방향·시각을 맞춰 넣으면 몬스터 쪽 실제 판정(`EvaluateDefense`→`ResolveAttack`)이 `kind=JUST`를 확정했다(`counter granted factor=2.2`, `slow applied 2.0s ×0.5`). 몬스터가 복귀 구간에 들어가자 `IsHittableNow()=true`였고, 플레이어를 ATTACK으로 진입시키니 `manual cast factor=2.2`, `PlayerHitRule pass hit=1..10`(10타 전부 통과), 몬스터 HP 100→80(타격당 2 = 2.2 내림, 기존 계산 그대로). 자연 키 입력으로 저스트를 맞추는 것은 하지 않았다(한계).
  - 대조(전부 `targetHittableSegment` 막힘, 각 10타 `fail`): ① 일반 피격(HIT) 뒤 복귀 중 `hittableNow=false`, ② 접근(approach) 구간 `hittableNow=false`, ③ 가드(`kind=GUARD`) 뒤 복귀 중 `hittableNow=false`. 이 셋은 저스트 공격(순번 2) 뒤의 다음 공격들(순번 8~10)이라 허용이 다음 공격으로 이어지지 않음도 함께 확인.
  - 방 전환: 저스트 복귀 중에 Stage 전환을 걸자 새 몬스터의 `justReturnAttackId=nil`(남지 않음).
  - F01 회귀 없음: 전환 직후 `HUD feedback baseline seq=14 kind=JUST shown=false`만 찍히고 재표시 없음.
- 미실시: 자연 입력으로의 저스트 회피→공격(체감 확인은 사용자·tester), 사망·재도전 경로의 허용 잔존은 스냅샷 삭제·몬스터 파괴 경로를 코드로만 확인.
- 재저장 분류(이번 [code]에 함께 넣을 미커밋 변경): `map/map01.map`은 `script.RunManager` 컴포넌트에 `@Sync` 속성 기본값(RunId·RunPhase·StageNo 등 빈 값/0)이 직렬화된 것뿐(기본값). `ui/CombatScreen.ui`·`ui/RunGroup.ui`는 UIBuilder로 HEAD와 비교해 의미 변화 0(키·직렬화 순서뿐). **`ui/TransitionGroup.ui`는 의미 있는 값이 바뀌어 있다: 루트 `displayOrder`와 `UIGroupComponent.GroupOrder`가 10→5**(Maker 또는 사용자 변경으로 보임, 되돌리지 않음). 5도 PopupGroup 2·ToastGroup 3·RunGroup 4보다 커 덮개가 가장 위인 순서는 유지된다. `GameDesign.md`는 planner 작업이라 건드리지 않았다.

### 2026-11-30 coder — 회차 2 (R14~R19·R23~R25, 기준 79048e2)

**NPC 모델 방식(결정):** 공통 모델 하나 `RootDesk/MyDesk/Models/NPCs/RoomNpc.model`(MapObject 템플릿 기반, `TransformComponent`+`SpriteRendererComponent`, `SortingLayer`=MapLayer0, `OrderInLayer`=2, 몸체 없음)이다. 서버가 방 준비 때 `SpawnByModelId("roomnpc", 이름, 위치, map01)`로 만든 뒤 `SpriteRUID`를 `RoomNpcData.StandClipRuid`로 바꾼다(프레임 범위를 0~끝으로 맞춘 뒤 지정, 몬스터 클립 지정과 같은 순서). NPC를 더하는 일은 `RoomNpcData` 행 하나 추가로 끝난다(모델·코드 변경 없음). 3개 모델 방식은 행마다 모델을 만들어야 해서 택하지 않았다.

**요구별 구현**

| 요구 | 구현 |
| --- | --- |
| R14 카드 | `RunCatalog.DrawCards`가 `RoomCardData` 가중치로 종류를 뽑되 같은 종류가 `SameTypeMax`(2)장을 넘지 않게 `CardCount`(3)장을 채운다. `RunManager.BeginSelect`가 Stage당 한 번 뽑아 `_T.cards[stageNo]`에 기록하고 같은 Stage를 다시 열면 같은 카드를 쓴다. `Cards`(`@Sync`)는 "battle,treasure,battle" 형식 |
| R15 방 선택 팝업 | 새 단계 `SELECT`. `ui/RunGroup.ui`의 `SelectPanel`(Panel_04 + Base_Card_01 카드 3장, 위 "마을 · Stage n/m", 아래 "HP a / b  레드 메소 n"). `RequestSelectRoom(stageNo, index)`가 소유자·SELECT 단계·현재 Stage·기록한 카드 번호를 확인해 1회만 받고 암전 전환한다. 입력 차단 출처 `"roomselect"` |
| R16 보물 | `PrepareStage`(HOLD)에서 `ApplyTreasure`가 `TreasureRewardData` 범위(30~60)로 한 번 지급하고 결과 줄 "레드 메소 +n (합계 m)"을 `RoomResult`(`@Sync`)로 만든다. 단계 `ROOM`, 버튼 "다음" = `RequestAdvance(token)` |
| R17 안식처 | `ApplyRest`가 `RestData`(PERCENT 50)로 한 번 회복(최대 HP 상한), 결과 줄 "HP +n (a / b)" |
| R18 레드 메소 | `RedMeso`(`@Sync`). `BeginNewRun`·`ClearRunValues`(중단)에서 0, `EndRun`은 `ResultRedMeso`에 소멸 값을 남기고 0으로 한다. 결과 화면 "레드 메소 n — 사라짐" |
| R19 NPC·대사 | 방이 열릴 때마다 `RunCatalog.PickNpc`(가중치)로 한 명, `RoomLineData`의 방 종류 대사. 이름·대사·결과 줄을 `RoomNpcName/RoomLine1/RoomLine2/RoomResult`(`@Sync`)에 이 방의 값으로 기록. NPC는 몬스터 자리(`MonsterManager.SpawnPosition`) x, `BattlePos2` y에 서고, "다음"·전환·종료·중단·Stop에서 지운다. 대화 공통 패널 = `DialogPanel`(이름·대사 두 줄·결과 줄·버튼 하나, 상점이 같은 틀을 쓴다) |
| R23 HP 유지 | `PlacePlayer`의 fullHp는 `BeginNewRun`(Run 시작·재도전)뿐. 전투·보물·안식처·상점·보스 방 진입은 HP를 건드리지 않는다. 부활(`wasDead`)은 재도전에서만 |
| R24 흐름 | `BeginNewRun`이 빈 방(`PrepareEmptyRoom`, 상대·NPC 없음, BattlePos2, HP 최대)을 준비하고 `ActivateStage`→`BeginSelect(1)`이다(Play 시작·재도전). 승리 팝업·보물/안식처 "다음" 뒤 `GoNext`: 다음이 탐험이면 카드 선택, 상점·보스면 바로 암전 |
| R25 안정화 | ① `BeginTransition`이 SELECT·CLEAR·ROOM·SHOP·RESULT가 아니면 거부(false). ② 전환 중(재도전 제외) 소유자가 쓰러지면 방 준비를 건너뛰고 FADEIN 끝에 `EndRun("FAILURE","death in transition")` ③ 방 준비를 `pcall`+`busy`로 감싸(`RunPrepare`, `StartRun`) 오류가 나도 busy를 풀고 판을 중단(`AbortRun`, 결과 없음) |

**데이터:** 새 표 5개(`RoomCardData`·`TreasureRewardData`·`RestData`·`RoomNpcData`·`RoomLineData`, 각 `.userdataset`+`.csv`, UTF-8 BOM·CRLF, 새 EntryKey)와 `RunRuleData`에 `CardCount`=3·`SameTypeMax`=2 행. `RoomCardData`만 `serveronly=false`(클라이언트가 카드 이름·설명·아이콘을 읽음). `RunCatalog`가 모두 검증한다(카드 종류 3개·카드 수가 종류당 최대로 채워지는지·보상 Min≤Max·회복 종류·NPC RUID 32자·대사 treasure/rest). 값: 카드 이름 전투/보물/안식처, 아이콘 `Icon_Sword`/`Icon_Chest`/`Icon_Potion` RUID, 가중치 모두 1, 보물 RED_MESO 30~60, 안식처 PERCENT 50, NPC 3명(Plan RUID), 대사는 Plan 기본안.

**UI:** `ui/RunGroup.ui`에 `Panel/MesoText`(결과 레드 메소 줄, 줄 위치 재배치), `SelectPanel`, `DialogPanel`을 UIBuilder로 추가(`RunGroup` GroupOrder 4 그대로, 세 화면은 동시에 뜨지 않음). 카드 틀 Base_Card_01, 패널 Panel_04, 버튼 Btn_W190_01(simplefantasy). 카드 아이콘 색은 종류에 따라 코드에서 지정한다(전투 `#EF7C59`=공격 버튼 흰색과 다름, 보물 `#DF9649`, 안식처 `#0A4AA7`, 모두 테마 글자·강조색). NPC 대화창은 화면 위쪽(Stage 글자·HP 막대 아래, y 125~455px)이라 NPC·플레이어·HP 막대와 겹치지 않는다. `ui_lint` 오류 0, 경고 40(L023 텍스트 사각형 겹침은 동시에 뜨지 않는 세 화면 사이의 것, 의도). 컨트롤러 `RunScreenController`에 선택·대화 화면과 버튼 연결을 더했다(결과·카드 선택은 Dim 사용, NPC 대화는 장면이 보여야 해서 Dim 없음).

**변경 파일(제품):** 새로 — `DataSet/RoomCardData`·`TreasureRewardData`·`RestData`·`RoomNpcData`·`RoomLineData`(각 `.userdataset`·`.csv`), `Models/NPCs/RoomNpc.model`(+폴더 `.directory`는 Maker 생성). 고침 — `Catalog/RunCatalog.mlua`, `Managers/RunManager.mlua`, `UI/RunScreenController.mlua`, `DataSet/RunRuleData.csv`, `ui/RunGroup.ui`. `map/map01.map`·`MonsterManager.mlua` 등 회차 1 파일은 이번에 바뀌지 않았다. Maker 재저장으로 범위 밖 파일이 바뀐 것: 없음(`git status` 기준).

**검증(Maker Play 6회, 빌드 LEA·LWA·Error 0, Play 콘솔 `LEA-`·`LWA-`·warning 0건 — 의도한 오류 주입의 `Error` 1건·데이터 오류 시험의 경고 제외, 스크린샷 3장)**

- V20: 서버 400판 뽑기 — 같은 종류 3장 0회, 장수 3 아닌 경우 0, 종류 합계 전투 387·보물 397·안식처 416(약 1:1:1), 전투 0장 손 109/400(27%, 기대 25%). 자연 흐름 표본 카드 `battle,treasure,battle`·`treasure,rest,rest`·`battle,rest,rest`·`treasure,treasure,rest` 등.
- V21: 같은 Stage `BeginSelect` 3회 → 같은 카드.
- V22: 위조(`stage=5`, `index=9`, `index=0`, 가짜 토큰) 거부(`reason=stage/index/token`), 카드 연타 4회+직접 요청 → `select accepted` 1회, 나머지 `reason=phase`.
- V23: 자연 1회(+48, 합계 48)와 프로브 `ApplyTreasure` 3회(40·46·49, 합계 135 = 지급 합) · 400회 표본 min 30 max 60 avg 45.5. 결과 화면·대화창은 서버 값만 읽어 다시 열어도 지급 증가 없음(소스·로그).
- V24: HP 40→90(+50)·90→100(+10)·100→100(+0), 결과 문구 = 서버 값(`HP +50 (90 / 100)` 등).
- V25: 40으로 낮춘 HP가 안식처 전까지 유지, 안식처 뒤 90으로 전투 방(Stage 3) 진입, 78로 상점(Stage 4)·보스(Stage 5) 진입, 재도전 때만 100/100.
- V26: 실패(전환 중 사망) 결과 "레드 메소 84 — 사라짐", 성공 프로브 `redMeso=0 lost=77`, 재도전 뒤 meso 0·HP 100, 중단(오류 주입) 뒤 meso 0, Stop 뒤 재시작 meso 0.
- V27: Play 직후 Stage 1 카드 선택(스크린샷), 재도전 뒤 Stage 1 카드, 승리 뒤 다음이 탐험(Stage 2·3·6)이면 카드, 상점(Stage 4)·보스(Stage 5)는 카드 없이 바로 암전, 보물·안식처 "다음" → 카드.
- V28: 카드 선택·대화 중 `roomselect` 차단 on/off(`blocked=true/false` 로그), 선택 중 `RequestChangeState("ATTACK"/"LEFT")` 모두 거부(state IDLE), 닫힌 뒤 해제.
- V34: 방 2곳 자연(마야·보물 / 밍밍부인·안식처) + 프로브로 NPC 12번 생성 → 리나·마야·밍밍부인 모두 정상 클립 RUID(`b8c2435f`·`166c21f1`·`c35aa5c9`), 600회 선택 분포 리나 197·밍밍부인 210·마야 193, 방을 떠난 뒤·판 실패 뒤·재도전 뒤 NPC 엔티티 0, 이름·대사·결과 줄 = 서버 값(스크린샷 2장). 다른 방(전투·상점·보스·카드)에 NPC 0. 플레이어·HP 막대·대화창과 겹침 없음(스크린샷). 바닥 높이: NPC y = BattlePos2 y(1.00)로 두 NPC 모두 바닥 위에 선 것으로 보임.
- V29: ① `BeginTransition`을 STAGE(전투 중)에서 호출 → `transition rejected reason=phase`·false. ② 전환(FADEIN) 중 HP 0 → `owner down ... fail after fade`, FADEIN 끝에 `Run end kind=FAILURE reason=death in transition`(결과 1회, EXP 유지 Lv2/140), 재도전에서 부활(`dead=false`, x=0). ③ `_T.failNextPrepare`(확인용 한 번 오류 주입 훅)로 방 준비 오류 → `[RunManager] prepare error`(Error 로그), `Run abort reason=prepare failed`, `busy=false`, 곧바로 새 판(Stage 1 카드), 덮개·입력 차단 해제.
- V30: 임시 변경 3종 — `RoomLineData`의 treasure 행 삭제(`needs treasure and rest`), `RunRuleData` `CardCount,abc`(`invalid CardCount`), `RoomNpcData`의 한 행 RUID를 `zz`(`invalid row lina`). 각 경고 1회·`Run start refused reason=table`. 원 바이트 복원 뒤 SHA-256 일치(세 파일: RoomLine `08de6beb…`·RunRule `6c9aab99…`·RoomNpc `c257e5a0…`)하고 정상 시작. 나머지 오류(카드 표 `rest` 행 없음·`RestData` 종류·보상 Min>Max 등)는 검증 코드만 있고 실행하지 않았다.
- V31: 스크린샷 3장으로 카드 팝업(Stage 글자·HP 막대 뒤를 어둡게 덮음, 의도), 보물·안식처 대화 패널(Stage 글자·HP 막대·NPC·플레이어와 겹침 없음) 확인. `ui_lint` 오류 0.
- V32(일부): F01 baseline 로그 새 전투마다 `shown=false`(회귀 없음), 승리 팝업·상점·보스·재도전·Stop 경로 동작. 회차 1 V01~V12 전부 재실행·F02 재확인은 하지 않았다(tester).
- V33: **NOT_RUN**(자연 입력 전투 3회 피해 표본). V11a: 위 빌드·콘솔 결과.

**스크린샷 3장(상한 3):** `<Maker 스크린샷 폴더>/maker_play_20261130_160019_224.png`(카드 팝업), `maker_play_20261130_160029_329.png`(보물·마야 대화), `maker_play_20261130_160051_004.png`(안식처·밍밍부인 대화).

**Plan 밖 조정·확인 필요**

1. 카드 이름·설명 문구는 Plan에 값이 없어 직접 썼다(전투 "상대와 싸워 경험치를 얻습니다" / 보물 "레드 메소를 얻습니다" / 안식처 "잠시 쉬며 HP를 회복합니다"). `RoomCardData.csv`에서 바꿀 수 있다.
2. 결과 줄 문구 형식("레드 메소 +n (합계 m)"·"HP +n (a / b)")은 Plan 기본안 그대로 코드 상수다(대사만 데이터).
3. 카드 아이콘 색: 전투 `#EF7C59`, 보물 `#DF9649`, 안식처 `#0A4AA7`(Plan이 coder에 맡긴 항목, 사용자 확인 대상). 아이콘이 고른 후보(검·상자·포션)로 보였다.
4. `RoomCardData`를 `serveronly=false`로 둔 것(클라이언트가 읽기 위함).
5. 확인용 훅 `_T.failNextPrepare`(T05 오류 주입)가 제품 코드에 남아 있다(프로브가 켜지 않으면 동작 없음).
6. 승리 팝업 "다음 Stage" 뒤 카드 팝업이 뜰 때 죽은 몬스터가 배경에 남는다(암전 전까지, 의도한 단순 구현). 거슬리면 카드 열 때 상대를 지우도록 바꿀 수 있다.
7. NPC 그림 방향: 기본값(FlipX 끔)으로 두었다. 스크린샷 해상도(약 600px)로 보면 플레이어 쪽을 향하는 것으로 보이나 확신하기 어렵다. V11에서 사용자가 확인해야 한다.
8. `BeginTransition`을 전투 중(STAGE)에서 부르던 회차 1 시험 프로브는 이제 거부된다(R25 ①). tester는 SELECT·CLEAR·ROOM·SHOP·RESULT 단계에서 호출해야 한다.

**미실시:** V33 밸런스 자료, V32 회차 1 전체 재실행·F02, V30 나머지 오류 종류, 자연 키 입력으로의 카드 클릭(버튼 클릭 이벤트는 컨트롤러 함수 직접 호출로 대신, 마우스 입력 미사용), 다중 접속·모바일·실제 맵 전환은 Plan대로 NOT_RUN.

### 2026-12-02 coder — 회차 2 재수정 2-1 (V34-F01·REV-StageRun-N04·카드 설명 줄바꿈, 기준 [code] fc81142)

**범위:** reviewer CHANGES_REQUIRED(2026-12-02)의 세 가지와 사용자 "함께 고치기"(카드 설명 줄바꿈)만 고쳤다. 새 규칙·기능은 없다.

**변경 파일**

| 파일 | 내용 |
| --- | --- |
| `RootDesk/MyDesk/Managers/RunManager.mlua` | ① 발판 높이 도우미 `GetGroundY` 추가, `SpawnNpc`가 그 높이에 NPC를 놓는다. ② `_T.failNextPrepare` 초기화 한 줄과 `PrepareStage` 첫머리의 오류 주입 분기를 지웠다. |
| `RootDesk/MyDesk/UI/RunScreenController.mlua` | 도우미 `BreakLines` 추가, `UpdateSelectScreen`이 카드 설명을 `BreakLines`로 넣는다. |
| `RootDesk/MyDesk/DataSet/RoomCardData.csv` | 설명 세 줄에 줄바꿈 표시(역슬래시+n 두 글자)를 단어 사이에 넣었다. 단어·뜻은 그대로. |

**V34-F01(R19) 방법과 이유**
- `GetGroundY(map, x, fromY)`: `map.FootholdComponent:Raycast(Vector2(x, fromY+0.5), Vector2(0,-1), 3)`로 x 위에서 아래로 쏜 광선이 처음 닿는 발판을 얻고, 그 발판 양 끝점으로 x에서의 y를 보간한다(`.d.mlua`의 `FootholdComponent.Raycast`·`Foothold.StartPoint/EndPoint`로 확인). 몸 컴포넌트를 붙이지 않았고 0.58을 코드에 적지 않았다. 발판이 바뀌어도 따라간다.
- 광선 시작 높이는 기존 BattlePos2의 y(1.00)에서 0.5 위로 잡았다(발판 위에서 시작하기 위함).
- 발판을 못 찾을 때(발판 없음·세로 선): `log_warning("[RunManager] NPC ground foothold not found x=...")` 후 `SpawnNpc`가 false를 돌려준다. 그러면 PrepareStage false → RunPrepare false → 기존 R25 실패 경로(AbortRun)로 간다. 임의 높이로 띄워 놓지 않는다.
- 세 NPC가 같은 코드·같은 x(3.00)를 쓰므로 높이는 모두 발판 0.58이 된다. 클립 피벗은 NPC마다 다를 수 있어 화면으로 확인했다(아래).

**REV-StageRun-N04:** `failNextPrepare` 초기화와 분기를 지웠다. R25 `pcall`·`busy` 해제·실패 시 Run 중단 코드는 건드리지 않았다. `Grep failNextPrepare` RootDesk 0건. 이 훅으로 하던 T05 오류 주입 시험은 이제 코드 훅이 없어 같은 방식으로는 못 한다(소스 확인만 남음).

**카드 설명 줄바꿈 방법과 이유**
- 후보: 줄바꿈 문자 / 칸 너비 / 글꼴 크기. 어느 .ui도 바꾸지 않는 줄바꿈 문자를 골랐다. 너비·글꼴 크기는 세 카드의 모양을 함께 바꾸고 UIBuilder·ui_lint가 필요하다. 줄바꿈 문자는 설명을 단어 사이에서 직접 끊어 "얻/습니다" 같은 글자 중간 끊김을 막고, 데이터(`RoomCardData.csv`)에서 고칠 수 있다.
- CSV 안의 줄은 한 줄이라야 해서 실제 개행 대신 역슬래시+n 두 글자를 표시로 두고, 클라이언트가 표시할 때 실제 줄바꿈으로 바꾼다. 처음엔 `string.gsub`로 한 줄에 바꿨으나 mLua 진단이 "2개 값이 1개 변수에" LWA 경고를 내(괄호로 감싸도 남음) 쓰지 않고, `string.find` 반복의 `BreakLines`로 바꿨다. 경고 0.
- 줄바꿈 위치: 전투 "상대와 싸워/경험치를 얻습니다", 보물 "레드 메소를/얻습니다", 안식처 "잠시 쉬며/HP를 회복합니다". .ui 변경 없음(UIBuilder·ui_lint 미실행, 해당 없음).

**검증(Play 2회, 합계 스크린샷 3장)**
- 빌드 로그: refresh 후 LWA 0·Error 0. 콘솔(LEA-·LWA-·error·warning) 0건(두 번의 Play 모두).
- 카드 3종 이름·설명·아이콘: 스크린샷 1(`maker_play_20261202_141307_971.png`)에서 오렌지 검/상자/파란 포션과 위 줄바꿈이 보인다. RoomCardData 사용 서비스는 0(`UseService 0`) 상태에서 클라이언트가 읽었다. 이 카드 화면은 안식처 카드를 보이려고 프로브로 1단계 카드 캐시를 `battle,treasure,rest`로 강제해 연 것이다(자연 추첨이 아님).
- NPC 높이: 서버 로그 `npc spawned ... y=0.58`, 프로브 `groundY(x=3)=0.58000004`, 플레이어 발 0.581. 마야(보물방, 스크린샷 2 `maker_play_20261202_141315_684.png`)와 밍밍부인(안식처, 스크린샷 3 `maker_play_20261202_141434_656.png`)은 6배 확대 잘라내기에서 발이 풀 선에 닿았다(스크린샷 해상도 599px, 1px 약 0.02 유닛). 리나는 이번 Play 추첨에 나오지 않아 화면은 확인하지 못했고 같은 코드·같은 y 0.58로만 간주한다(미확인).
- 흐름: 보물 카드 선택 → 방 입장(마야) → "다음" → 2단계 카드 → 안식처(밍밍부인) → "다음" → 3단계 카드 → 안식처(마야) → "다음" → 4단계 상점. 오류 없음.
- 줄바꿈 재확인(BreakLines 교체 뒤 두 번째 Play): 세 카드 설명을 `BreakLines`에 넣어 개행이 한 번씩 생기는 것을 로그로, 실제 카드 칸의 `Text`가 실제 개행을 가진 것을 확인했다(스크린샷 없음).

**미실시:** 리나 화면 확인, 줄바꿈 교체 뒤 화면 스크린샷(수치·Text 로그로 대체), 발판을 못 찾는 경우의 실제 실행(소스 경로만 확인), 실제 키·마우스 입력(컨트롤러 함수 직접 호출), 다중 접속·모바일.

**Plan 밖 조정·확인 필요:** NPC 방향(FlipX)은 이전 회차 확인 항목 그대로 사용자 확인 대상이다. 카드 설명에 줄바꿈 표시가 들어가 CSV를 열면 역슬래시+n이 보인다(데이터를 고칠 때 알아야 한다).

**커밋에 함께 들어가는 기존 미커밋 Maker 재저장(이번 수정이 만든 것이 아니다, 되돌리지 않았다)**

| 파일 | 내용 |
| --- | --- |
| `map/map01.map` | RunManager @Sync 속성 8개의 기본값이 새로 저장됨 |
| `RootDesk/MyDesk/Models/NPCs.directory` | StudioVersion 표기만 바뀜 |
| `ui/RunGroup.ui` | 키 순서만 바뀜, 값 차이 0 |
| `RootDesk/MyDesk/DataSet/RoomCardData.userdataset` | 사용 서비스 UseService 1 → 0(사용자가 2026-12-02 "0으로 커밋에 포함"으로 결정) |

### 2026-12-02 coder — 회차 2 재수정 2-2 (V20-F01 무작위 시드 고정, 기준 [code] ee53b15)

**범위:** V20-F01(R14·R16) 한 건. 확률·가중치·수치·패턴 선택 규칙은 바꾸지 않았다. 몬스터 공격 두 곳은 회차 범위 밖이지만 사용자가 2026-12-02 "함께 고치기"로 정했다.

**원인 확인(새 Play마다 값이 같은지 먼저 확인)**
- 서버 `maker_execute_script`로 Play 두 번에서 같은 호출을 비교했다. `math.random()` 네 번의 값은 두 Play 모두 `0.8087, 0.5850, 0.4799, 0.3503`로 같았다(고정 시드). `_UtilLogic:RandomDouble()`은 `0.1745,0.2870,0.5103,0.2385` / `0.4172,0.0964,0.4131,0.4375`, `_UtilLogic:RandomIntegerRange(30, 60)`은 `59,47,35,43` / `55,32,30,47`로 Play마다 달랐다. 따라서 추정 원인(시드 없는 `math.random`)이 맞고 다른 방법을 찾을 필요가 없었다.
- `.d.mlua`(`UtilLogic`): `RandomDouble()`은 0 이상 1 미만, `RandomIntegerRange(min, max)`는 양 끝 포함. `_UtilLogic`은 Logic이라 서버에서 호출된다(서버 main에서 확인).

**변경 파일**
| 파일 | 내용 |
| --- | --- |
| `RootDesk/MyDesk/Catalog/RunCatalog.mlua` | 299·318·337·357행 `math.random()` → `_UtilLogic:RandomDouble()`(곱하는 식·가중치 순회는 그대로). 343행 `math.random(picked.Min, picked.Max)` → `_UtilLogic:RandomIntegerRange(picked.Min, picked.Max)`. |
| `RootDesk/MyDesk/Monster/MonsterAttackComponent.mlua` | 82행(패턴 선택)·106행(무작위 칸) `math.random()` → `_UtilLogic:RandomDouble()`. |

**검증(수정 후 Play 5회 + 수정 전 확인 Play 2회, 스크린샷 0장, 카드 강제·가중치 조작 없음)**
- 빌드·콘솔: refresh 뒤 빌드 LWA·LEA·Error 0. 모든 Play에서 콘솔 LEA-·LWA-·error·warning 0건. `RootDesk`의 `math.random` 0건(Grep).
- 같은 조작(Stage 1 카드를 읽고 첫 보물 카드, 없으면 첫 안식처 카드를 고른 뒤 방 입장)으로 Play마다 비교한 Stage 1 결과. 값은 클라이언트에서 동기화된 `Cards`·`RedMeso`·`RoomNpcName`을 읽어 기록했다.

| Play | Stage 1 카드 | 첫 보물 | NPC |
| --- | --- | --- | --- |
| 수정 전(이번 세션 Play 여러 번, 로그 기준 매번 같음) | 전투·보물·전투 | +48 | 마야 |
| 수정 후 1 | 안식처·보물·안식처 | +50 | 마야 |
| 수정 후 2 | 보물·전투·전투 | +54 | 리나 |
| 수정 후 3 | 보물·전투·보물 | +56 | 밍밍부인 |
| 수정 후 4 | 보물·안식처·보물 | +48 | 리나 |
| 수정 후 5 | 보물·안식처·안식처 | +51 | 마야 |

- 같은 Play 안 분포: 실제 진행에서 Stage 2·3 카드(예: 안식처·보물·전투, 안식처·안식처·보물, 보물·안식처·보물)와 보물(58·57·36 등), NPC(마야·리나·밍밍부인이 섞여 나옴)가 계속 달랐다. 서버 프로브로 `DrawCards`·`RollTreasure`·`PickNpc`를 반복한 결과: 카드 30회 뽑기에서 같은 종류 최대 2장(`SameTypeMax` 준수), 종류별 전투 26·보물 38·안식처 26장, NPC 60회에서 마야 20·리나 25·밍밍부인 15(그 밖 0), 보물 60회에서 최소 30·최대 60·범위 밖 0(양 끝 모두 나옴, 보물 30회 최소 30·최대 58).
- 몬스터 공격(전투 두 번, Play 사이 비교): 패턴 순서가 달랐다.

| Play | 예고 로그 패턴(순서대로) | 무작위 칸 |
| --- | --- | --- |
| 수정 후 6 | parry.guard, special.random, parry.right, parry.any, parry.right, parry.right | special.random 목표 칸 1 |
| 수정 후 7 | parry.right, parry.left, parry.left, parry.any, parry.left | 무작위 패턴 없음 |

  전투는 두 번 모두 오류 없이 예고가 이어졌다(수정 후 6은 6회, 수정 후 7은 5회 예고). 무작위 칸 선택(106행)이 Play 사이에 달라지는지는 `special.random`이 한 Play에서만 나와 비교하지 못했다.

**미실시:** 무작위 칸(`special.random`) Play 간 비교, 전투 끝까지(승리·패배) 진행, 스크린샷, 다중 접속·모바일. `maker_execute_script`로 반복문을 120·200회 돌린 프로브는 로그를 남기지 않아 횟수를 줄여 다시 돌렸다(결과에는 영향 없음).

**기록 메모:** Maker 로그에는 이전 Play의 로그가 쌓여 있어 `npc spawned`·`treasure` 검색은 수백 줄을 돌려준다. 이후 검증은 클라이언트 프로브로 `RoomNpcName`·`Cards`를 읽는 편이 낫다.

### 2026-12-02 coder — 회차 3 (R20~R22·R26~R31, 기준 1986cdb96a4337962ef0f0c38e0e795c9d26a439, 트리 7cf7eb1f2d83054689131349d7dcae9d4b46367a)

**범위:** 상점·한 판 한정 효과·전투 지급·보물 강화·상점 NPC·구매음·결과 빈 칸·재도전 복구. Plan 값 그대로이며 새 규칙·수치·에셋·애니메이션·이펙트·소리는 없다. 추적 T01 상점 몫·T10·T14를 닫고 T15는 확인했다.

**변경 파일**

| 파일 | 내용 |
| --- | --- |
| `DataSet/ShopItemData.csv`·`.userdataset`(새) | 상품 3행(빨간 포션 40·낡은 철검 80·나무 방패 60, 아이콘·구매음 RUID 포함). 화면이 읽도록 `serveronly=false`, `UseService 0` |
| `DataSet/TreasureRewardData.csv` | RED_MESO Weight 6, 새 행 HIT_COUNT 1·MAX_HP 10(각 1), 새 열 `RewardSound` |
| `DataSet/RunRuleData.csv` | `BattleRedMeso` 20·`MidbossRedMeso` 40·`BossRedMeso` 0 |
| `DataSet/RoomLineData.csv` | `shop` 행(Plan 기본안 대사) |
| `Catalog/RunCatalog.mlua` | 새 표 검증(`ValidateShop`, 규칙 3값, 보물 종류·강화음, `shop` 대사), `RollTreasure`가 종류·양·강화음을 돌려줌, `GetBattleRedMeso`·`GetShopItems`·`GetShopItem` |
| `Managers/RunManager.mlua` | 한 판 한정 값 한 곳(`ResetRunEffects`), 구매(`RequestBuy`)·상점 단계, 전투 지급, 보물 강화, 상점 NPC, 재도전 복구 |
| `Managers/MonsterManager.mlua` | `GetMonsterDisplayName`(다음 상대 이름), 승리 팝업에 지급액 전달 |
| `Player/PlayerCombatComponent.mlua` | 공격 시전 때 타수 보정을 지역 값에 더함(`SkillAttackCount` 표 값은 그대로) |
| `Player/PlayerHealthComponent.mlua` | 받는 피해를 `damage × 방어 결과 × 받는 피해 비율`로 한 번 내림 |
| `Player/PlayerLevelComponent.mlua` | 승리 팝업 `레드 메소 +n` 한 줄(0이면 줄 없음) |
| `UI/RunScreenController.mlua` | 상점 화면·구매·나가기, "준비 중" 안내(`UpdateShopNotice`) 삭제 |
| `UI/UIPopup.mlua` | 상점 안내 문구·주석 정리(동작 변경 없음) |
| `ui/RunGroup.ui`(UIBuilder) | `ShopPanel`(상품 3줄·왼쪽 안내 열) 추가, 결과 화면에 "메소 —"·"아이템 —" 한 줄 추가(패널 700→760, 줄 위치 재배치). `ui_lint` 오류 0, 경고는 서로 다른 화면 사이 글자 상자 겹침(L023, 같은 때 뜨지 않는 화면)뿐 |

**요구별 구현**

- **R20 상점(T01 상점 몫 닫음):** Stage 4·9가 SHOP이면 NPC 한 명·대사 두 줄·상품 3종(그림·이름·효과·가격)·내 레드 메소와 HP·다음 상대("다음 상대: 중간보스 머쉬맘", 표의 다음 Stage 종류·`MonsterData` 이름)가 보인다. `RequestBuy(token, itemId, seq)`는 서버가 소유자·SHOP 단계·토큰·구매 번호(중복)·상품·수량(한도)·보유액·HP 가득을 다시 확인하고, 통과하면 차감·효과·구매음을 한 번씩 처리한다. 거부 때는 아무것도 바뀌지 않는다. 가격·효과는 서버가 표에서만 읽는다. 화면은 못 사는 이유(구매 완료·더 살 수 없음·HP 가득·메소 부족)를 버튼 글자로 알리고 잠근다. 같은 클릭의 중복 요청은 클라이언트가 0.3초 막고, 서버는 구매 번호가 이전 이하이면 "duplicate"로 거부한다. 구매 횟수는 `ShopBought`(동기화)로 보인다. STAGE 한도는 상점마다 비우고 RUN 한도는 이어 간다.
- **R21 한 판 한정 효과:** 서버 `_T.mods`(타수 hit·받는 피해 taken·최대 HP 보정)와 구매 기록·전투 지급 기록·레드 메소를 `ResetRunEffects` 한 메서드가 비운다. 호출처: 판 시작·재도전(`BeginNewRun`), 종료(`EndRun`), 중단(`AbortRun`), 시작 실패, 초기화(`ClearRunValues`: Play 시작), 맵 수명 끝(`OnEndPlay`). 접속 종료는 소유자 이탈 → `AbortRun`을 거친다. 최대 HP는 기본 능력치 표 값으로 되돌리고 현재 HP가 넘으면 줄인다. 기본값 표·저장에는 쓰지 않고 HP 단일 적용은 그대로다.
- **R22:** `RunStageData`(5·10 머쉬맘) 그대로. 상점의 다음 상대 표시가 같은 표에서 나온다.
- **R26 전투 지급:** `OnBattleEnded` VICTORY에서 전투 id마다 한 번(일반 20·중간보스 40·최종보스 0). 패배는 지급 없음. 승리 팝업은 지급 기록(`GetBattleReward`)을 읽어 `레드 메소 +n`을 한 줄 보이고 0이면 줄을 넣지 않는다.
- **R27 보물 강화:** `PrepareStage`에서 방마다 한 번 확정(서버 `_UtilLogic`). 결과 줄 "공격 횟수 +1 (이번 판 합계 +n)"·"최대 HP +10 (HP a / b)"·기존 "레드 메소 +n (합계 m)". 최대 HP 강화는 현재 HP도 같은 만큼 늘린다.
- **R28 상점 NPC(T14 닫음):** 회차 2 방식(`RoomNpcData` 세 명 같은 확률). `SpawnNpc`가 먼저 이전 NPC를 지운다(어떤 경로로 불러도 한 명). 떠나면 지운다.
- **R29 소리:** 구매 성공 때 서버가 산 사람에게만 한 번(`PlayMonsterSound("shop", ...)`). 보물 강화음은 `ActivateStage`에서 방이 밝아져 ROOM 단계가 된 뒤 한 번. 레드 메소 보상·거부·중복에는 없다. 구매 실패음은 없다(Plan 수락).
- **R30 결과 빈 칸:** "메소 —"·"아이템 —" 한 줄을 성공·실패 결과에 같게. 기존 "레드 메소 N — 사라짐" 줄은 그대로 둔다.
- **R31 재도전 복구(T10):** 중단(`AbortRun`) 때 소유자가 쓰러져 있으면 `recoverOwner`로 기록하고, `IsEligible`이 그 소유자는 죽어 있어도 받아 새 판을 시작한다(시작 때 `PlacePlayer`가 부활). 시작 성공 때 기록을 지운다.
- **제품 코드의 확인용 오류 주입 훅 없음.** `math.random` 0건(구현 원칙 §5).

**Plan과 다르게 한 점·판단**

1. 상점 화면은 대화 공통 패널(`DialogPanel`)을 재사용하지 않고 같은 색·버튼 틀의 별도 `ShopPanel`로 만들었다. 두 열 구성이라 크기·구성이 달라 런타임에 크기를 바꾸는 것보다 단순해서다.
2. `ShopItemData`는 화면 칸 수(3)를 넘는 행을 오류로 거부한다(조용히 무시하지 않기 위해).
3. 화면 위쪽 반(HUD 아래·플레이어·NPC 위)에 둔다. 패널 폭을 1400으로 한 것은 `ui_lint` L012(PC 왼쪽·오른쪽 위 예약 구역)를 피하기 위해서다.
4. 받는 피해 로그 `[VRF] PlayerHealth damage`를 새로 더했다(확인용).

**검증(Play 7회: 기능 시험 1, 새 Play 비교 4회 포함, 스크린샷 3장)**

- 빌드 LWA·LEA·Error 0. 모든 Play에서 콘솔 LEA-·LWA-·error·warning 0건.
- **V35·V45·V47 상점 표시·NPC:** `RunCatalog ready ... shop=3 battleMeso=20/40/0`. `RunScreen shop shown ... npc=리나 next=다음 상대: 중간보스 머쉬맘 items=red_potion:40 iron_sword:80 wooden_shield:60`. NPC y=0.58(발판). `PickNpc` 300회 마야 101·리나 100·밍밍부인 99. `SpawnNpc` 세 번 연속 뒤 NPC 1명, `ClearNpc` 뒤 0명(T14).
- **V36·V37 구매·위조(프로브, 서버 로그):** 메소 79에서 검 → `reason=meso`, 80 → 구매(80→0). 검 두 번째 `limit`, HP 가득 포션 `hpfull`, 포션 2개 성공(HP 50→80→100, 메소 300→260→220), 세 번째 `limit`. 잘못된 토큰 `token`, 없는 상품 `item`, 다른 단계 토큰 `token`, 같은 구매 번호 두 번 `duplicate`(이전 번호도 `duplicate`). 성공 4번에 `[VRF] sfx kind=shop` 4줄(구매음 RUID 앞 8자), 거부 8번에는 0줄. 다른 사용자 위조는 환경이 없어 NOT_RUN.
- **V38 효과:** 검+방패 구매 뒤 전투: `CombatCore manual cast count=13 hitBonus=3`, 몬스터 공격 `PlayerHealth damage raw=12.0 kind=HIT rate=1 taken=0.75 final=9`(네 번 모두 9). 가드 3·저스트 0은 같은 식의 계산 확인(12×0.4×0.75=3.6→3)만 했고 실제 가드·저스트 입력은 NOT_RUN. 포션 +30(상한 100까지만)·최대 HP +10과 현재 HP +10(65/110, 75/120)은 보물 프로브(`ApplyTreasure` 직접 호출)로 확인. 13타는 마지막 타격이 약 0.54초(0.84초 공격 동작 안)로 계산만 했고 저스트 뒤 전부 맞는 시간 재측정은 NOT_RUN.
- **V39 소멸:** 구매·강화(타수 +4, 최대 HP +20) 뒤 `EndRun` 실패(프로브)와 정상 성공 종료(`final`), 재도전: 타수 0·받는 피해 1·최대 HP 100·레드 메소 0·구매 기록 비어 있음. 새 판(runId -2·-3)도 같다. 중단(`AbortRun`)은 같은 `ClearRunValues`→`ResetRunEffects` 경로이며 값 출력은 안 했다(소스 대조).
- **V40 전투 지급:** 중간보스 40(합계 200 = 160+40), 일반 20, 최종보스 0, 패배(플레이어 HP 0) 지급 로그 없음. 승리 팝업 글자: "승리 / 상대 머쉬맘 / 획득 EXP 120 / 레드 메소 +40 / Lv.1 (EXP 0) → Lv.2 (EXP 20) / 레벨 업!"(6줄), 최종보스 팝업은 메소 줄 없음. 결과 다시 열기는 같은 전투 id 지급 기록을 읽기만 한다(지급 로그는 전투당 1줄).
- **V41 보물 무작위:** 한 Play 안 800회: RED_MESO 608(76.0%)·HIT_COUNT 102(12.8%)·MAX_HP 90(11.3%), 레드 메소 30~60. 새 Play 4번(같은 조작: Stage 1 카드 읽기→보물 우선·없으면 안식처→방 입장→Stage 4 상점 이동): 

| Play | Stage 1 카드 | 고른 방 | 방 NPC | 보상 | 상점 NPC |
| --- | --- | --- | --- | --- | --- |
| 1 | 안식처·보물·안식처 | 보물 | 밍밍부인 | 레드 메소 +42 | 리나 |
| 2 | 전투·안식처·전투 | 안식처 | 마야 | HP +0 | 마야 |
| 3 | 전투·안식처·전투 | 안식처 | 밍밍부인 | HP +0 | 마야 |
| 4 | 안식처·전투·보물 | 보물 | 마야 | 레드 메소 +39 | 마야 |

  기능 시험 Play도 상점 NPC가 리나였다. 우연히 일부 값이 겹치지만(Play 2·3 카드, Play 2~4 상점 NPC) 전체 조합은 Play마다 다르고 NPC 분포는 1:1:1이다. 보물 강화는 자연 Play 4번에서는 안 나와(4번 중 보물 2번) 프로브 루프(보물 방을 반복 호출, 6번째에 `최대 HP +10 (110 / 110)`)로 확인했다.
- **V47 소리(보물):** 그 루프에서 강화 방 1번에만 `[VRF] sfx kind=treasure ruid=c638b287`가 나왔다(`ActivateStage`, ROOM 시작 직후 로그와 같은 시각). 레드 메소 방 5번에는 없다. 실제 소리는 사용자 V11.
- **V42 흐름·차단:** "다음 보스로" 한 번으로 Stage 5 보스 전투가 열렸다. 상점 중 입력 차단 출처는 `roomselect`(카드·대화와 같음).
- **V44 배치·테마:** `ui_lint` 오류 0, `ShopPanel` 안 겹침 0·바깥으로 나감 0, 버튼 최소 210×88·간격 16 이상. 스크린샷으로 아이콘(빨간 포션·낡은 철검·나무 방패)·글자·잠금 버튼 글자가 보임. 패널은 위쪽 반(Stage 글자 아래), 플레이어·NPC·아래 공격 버튼과 안 겹침.
- **V48 결과 빈 칸:** 실패 결과 화면에서 "메소 —  아이템 —" 한 줄, 다른 줄과 겹침 없음. 성공 결과는 같은 패널이다.
- **V46 회귀(짧게):** 카드 선택→방 입장→"다음", 보물·안식처, NPC 발판 높이 0.58, HP 이어 가기, 재도전, 소유자 사망→결과 모두 정상. 회차 1 F01·F02 전체 재실행은 NOT_RUN.

**스크린샷 3장(<Maker 스크린샷 폴더>/):** `maker_play_20261202_201537_121.png`(상점, 메소 79·HP 가득·검 잠금), `maker_play_20261202_201937_773.png`(구매 뒤 상점, 방패 "구매 완료"), `maker_play_20261202_201952_173.png`(실패 결과 화면 빈 칸). 상점 두 번째 장면은 왼쪽 열 글자 폭을 410·글자 24로 고친 뒤 찍었다(첫 장면은 고치기 전이라 첫 대사가 두 줄로 꺾여 있었다).

**NOT_RUN·미확인:** V37 다른 사용자, V38 가드·저스트 실제 입력과 마지막 타격 여유 재측정, V43 데이터 오류(`ShopItemData`·바뀐 표 오류 행, T15 V30 남은 표의 원 바이트 복원)·V32 회차 1 나머지·V33 자연 전투 표본, 자연 Play로 승리 팝업·상점·보스 전체 흐름과 보물 강화(프로브·상태 이동 사용: 상점 이동은 `BeginTransition` 프로브, 보스 전투는 몬스터 HP 1 프로브), 승리 팝업 화면 캡처(6줄 글자 높이는 글자 수 계산만), 다중 접속·모바일, 실제 소리 듣기.

**사용자 확인 항목(V11):** 소리 선택(P1·E1·T1)이 어울리는지, 상품 가격·효과, 상점 화면 모양, 승리 팝업 6줄 겹침, 최종보스 승리 레드 메소 0(Plan 수락 기본값), 보물 강화 확률.

**재저장·범위 밖 파일:** `map/map01.map`·`NPCs.directory` 등 이번에 새로 다시 저장된 파일 없음. `skills-lock.json`(범위 밖, 시작 때부터 변경 상태, SHA-256 앞 16자 2cece13effeab717)은 건드리지 않았다. 신규 `ShopItemData.csv` SHA-256 앞 16자 3942cbe8201c5dd6.

### 2026-12-04 coder — 회차 3-1 (StageRun-V40-F01·N06, 기준 [code] c8d0dcd12ccad654ad4c0e2031fc06b4196d8c27, 트리 7c4a44483413876d262002c7cb948399cd558c42)

**범위:** reviewer CHANGES_REQUIRED(회차 3 리뷰)의 결함 V40-F01(승리 팝업 구분선·버튼이 6줄 글자와 겹침)과 비차단 N06(관계없는 띄어쓰기). N08은 reviewer가 비차단으로 분류해 고치지 않았다. 문구·줄 순서·지급 값·규칙·`UIPopup`·`PlayerLevelComponent` 코드는 바꾸지 않았다.

**원인 측정(Play, 클라이언트 프로브):** `PopupMessage`(글자 36)의 `GetPreferredHeight(글자, 780)`는 1줄 54, 4줄 213, 6줄 319(줄당 약 53)였다. 글자 상자(높이 260, 중심 y 86.44)는 가운데 맞춤·넘침 허용이라 6줄 글자가 y -73~246으로 퍼져 구분선(y -45)이 마지막 줄을 가로질렀다. 위쪽 여유(구분선 위 ~298)가 글자 높이 319보다 작아 위치만 옮겨서는 풀리지 않고 패널 높이를 늘려야 했다. 글자 크기·문구는 그대로 둔다.

**변경 파일(2개)**

| 파일 | 내용 |
| --- | --- |
| `ui/PopupGroup.ui`(UIBuilder `patch`) | `PopupPanel` 높이 508→550(폭 981 그대로, 9-slice `Type 1`). `PopupMessage` 높이 260→320, 중심 y 86.44→91.5. `deco_line` y -45→-83. `PopupBtnOK` y -139→-172, `PopupBtnCancel` y -139→-172(x 그대로). 글자 크기·색·문구·앵커·`UIPopup`이 쓰는 이름·UUID는 그대로 |
| `RootDesk/MyDesk/UI/RunScreenController.mlua` | N06: `self.kindTint ={`를 c8d0dcd 이전 형태 `self.kindTint = {`로 되돌림. 이 줄은 회차 3 이전과 같은 상태로 돌아왔다(`git diff c8d0dcd~1`에 변경으로 안 나옴) |

**배치(UI 픽셀, 패널 중심 기준 y)**

| 요소 | 위 | 아래 | 비고 |
| --- | --- | --- | --- |
| 패널 | 275 | -275 | 결과 팝업은 `ResultPanelOffsetY` 230이 더해져 화면 y 505~-45 (화면 ±540 안) |
| 6줄 글자(319) | 251 | -68 | 패널 위 여유 24 |
| 구분선(2) | -82 | -84 | 글자와 간격 14 |
| 버튼(116) | -114 | -230 | 구분선과 간격 30, 패널 아래 여유 45 |
| 4줄 글자(213) | 198 | -15 | 구분선까지 67 |

**검증(Play 2회 중 기능 확인 1회 포함, 스크린샷 3장)**

- 빌드: `maker_refresh_workspace` 뒤 `maker_build_logs` Error 0·LWA 0(검색). LIA Info는 이전과 같은 종류다. Play 콘솔 `Error` 검색 0건.
- `ui_lint`: `PopupGroup.ui` 오류 0·경고 2(L008, 구분선·PopupBack의 빈 RUID, 이전부터 있던 것). `RunGroup.ui`(바뀌지 않음) 오류 0. 파일은 작업 트리 파일을 UIBuilder로 읽어 임시 경로에 써서 돌렸다(프로젝트 파일 변경 없음).
- 6줄: 실제 `PlayerLevelComponent:ShowBattleResult` 경로(`ShowBattleResult("probe6","VICTORY","머쉬맘",240,3,100,4,20,"다음 Stage",40)`)로 승리 팝업을 열고 캡처했다(`<Maker 스크린샷 폴더>/maker_play_20261204_132653_507.png`, 558×314). 줄 "승리 / 상대 머쉬맘 / 획득 EXP 240 / 레드 메소 +40 / Lv.3 (EXP 100) → Lv.4 (EXP 20) / 레벨 업!"이 모두 보이고 구분선은 "레벨 업!" 줄 아래, 버튼 "다음 Stage"는 그 아래다. 글자·구분선·버튼 겹침 없음. 패널 아래쪽이 플레이어·발판 위에서 끝나 전장을 가리지 않았다. 캡처 해상도가 낮아 4배 확대는 못 했다(이미지 처리 도구 없음). 값으로는 위 표대로 글자 아래 -68, 구분선 -82로 간격 14다.
- 4줄: 캡처는 못 했다. 같은 경로로 연 4줄 팝업("승리 / 상대 / 획득 EXP / Lv" 줄, 메소·레벨 업 없음)의 값 프로브: `h=213 textTop=198 textBottom=-15 lineTop=-82 btnTop=-114`(로그 `[VRF] probe3-6`). 글자 아래와 구분선 사이 67, 구분선과 버튼 사이 32로 겹치지 않는다. 6줄이 되는 경우가 가장 높은 경우다(메소 줄·레벨 업 줄이 각각 있거나 없는 5줄·4줄은 모두 6줄 값 안에 들어온다).
- 시험 설정은 Play 안에서만 했다. 카드 선택 화면(`RunGroup/SelectPanel`)이 팝업 위에 그려져서 프로브로 `Visible=false` 하고, 팝업 자동 닫힘(3초)을 막으려고 `_UIPopup._T.resultOpenedAt`을 미룬 뒤 `ResetResult`로 정리하고 Stop했다. 제품 파일에는 확인용 코드가 없다.

**NOT_RUN·미확인:** 4줄 화면 캡처(스크린샷 상한 3장 중 앞 2장을 카드 화면이 덮은 화면으로 써 버렸다, 값 프로브로 대신함). 확대 캡처. 실제 전투 승리로 팝업이 뜨는 자연 흐름과 "다음 Stage"·"결과 보기" 클릭(바뀐 것은 .ui 좌표뿐이고 `UIPopup` 코드는 안 바뀜). 정지 팝업(`Open`, 게임 안 경로 없음)의 모양은 확인하지 않았다(글자 2줄이 위로 올라가고 구분선·버튼이 내려갔다, 같은 .ui 공유). 고해상도·모바일 화면.

**재저장·범위 밖 파일:** 시작·끝 `git status --porcelain`의 제품 변경은 위 2개뿐이고 `map/map01.map` SHA-256은 시작·끝 모두 `bbcb76fd172255a1a037389e565912d1366c89863d0479d307e3fc8d37b88236`이다. Maker가 범위 밖 파일을 다시 저장한 흔적은 없다. `skills-lock.json`은 건드리지 않았다. Maker 최종 모드 편집(`maker_get_current_map` mode edit).

**다음 담당:** tester가 재수정 버전으로 V40-F01(6줄·4줄 화면 캡처), V44 `ui_lint`, V48, V43 함수 프로브, V38 13타 피해를 본다(reviewer 지시). 4줄 화면은 이번에 값으로만 확인했으므로 캡처가 필요하다. reviewer는 기준 버전 대비 변경이 위 2개 파일뿐인지 확인한다.

### 2026-12-04 coder — 회차 3-2 (R32~R37, 기준 [code] 6fe910b7dbe75a5c1e9a555d2671b97cb50baf72)

**범위:** 사용자가 승인한 R32(결과 화면 레드 메소 줄·소멸 안내 삭제)·R33(전투 화면 오른쪽 아래 레드 메소 표시)·R34(강화 수치 표시)·R35(구매 한도 0 = 무제한)·R36(방패 곱셈 유지, 코드 변경 없음)·R37(많은 타수 시간 상한). 새 규칙·기능은 만들지 않았다. 커밋은 하지 않았다(메인이 한다).

**변경 파일(제품 7개, blob id는 작업 트리 기준)**

| 파일 | blob | 내용 |
| --- | --- | --- |
| `RootDesk/MyDesk/DataSet/ShopItemData.csv` | f14f0c52cce21608b4c2a3df38cea2ab53d72888 | `BuyLimit` 세 행 모두 0(R35). 한도 열·`LimitScope`는 그대로 |
| `RootDesk/MyDesk/DataSet/RunRuleData.csv` | f4f049e788f594a5e6180df4012835d619fb0269 | `MaxHitSpanSec,0.81` 행 추가(R37) |
| `RootDesk/MyDesk/Catalog/RunCatalog.mlua` | cb53c149a45ffc4296e0dafe009b00e5cf4283b8 | `MaxHitSpanSec` 속성·양의 유한 값 검증 목록 추가, 한도 검증을 `< 0`이 오류로 변경(0 = 무제한), `GetMaxHitSpanSec()`(표 무효면 0)·`DescribeLimits()`, ready 로그에 `maxHitSpan=`·`limits=` |
| `RootDesk/MyDesk/Managers/RunManager.mlua` | 6b806421c66ce888c8a3621594e17e64e0884185 | `@Sync` 3개(`RunHitBonus`·`RunTakenRate`·`RunMaxHpBonus`)와 서버 전용 `SyncRunEffects()`(`_T.mods`가 원본, 바뀌는 곳 4곳 — 초기화·최대 HP 추가·보물 타수·구매 — 에서 호출). 구매 한도 검사 `BuyLimit > 0`일 때만. `ResultRedMeso` 속성·대입 삭제(다른 사용처 없음 확인) |
| `RootDesk/MyDesk/Player/PlayerCombatComponent.mlua` | b37f844b911a271686b6f917bc7692abcb4bf7a7 | `DoAttack`: 타수 > 1이면 `interval = min(HitInterval, MaxHitSpanSec ÷ (타수-1))`(R37). 애니메이션 길이·판정 규칙·`SkillAttackCount`는 안 바꿈. `[VRF]` manual cast 로그에 `interval`·`lastAt`, 공격이 잘리면 `attack cut short` 로그 |
| `RootDesk/MyDesk/UI/RunScreenController.mlua` | 0fea83f0bebcb6d52b1fdec4213d357b7c2f0601 | `resultNotice`·`resultMeso` 속성·텍스트 삭제(R32). `UpdateRunStatus`(클라이언트, OnUpdate): 한 판 중(IDLE·RESULT·결과 화면 제외)에만 오른쪽 아래 묶음을 보이고 값 바뀔 때만 갱신. 받는 피해 % = `floor((1-rate)*100+0.5)`. 0인 강화 줄은 숨기고 남은 줄을 레드 메소 줄 위로 붙임. 상점 버튼 사유 `limit > 0`일 때만 |
| `ui/CombatScreen.ui`(UIBuilder) | 8c836f6a718690d8d9c8c7ec36a0f6f4af03c4c4 | 엔티티 34→44. `RunStatus`(오른쪽 아래 여백 40·32, 240×148, 기본 비활성) 아래 `MesoRow`(패널 240×40 + `Icon` RED 코인 `4f659e2797414aa280b54187fccd1e5a` 32×32 + `Value` 글자 24 오른쪽 맞춤)·`HitRow`·`TakenRow`·`MaxHpRow`(패널 240×32 + `Text` 글자 22 오른쪽 맞춤). 글자 흰색·테두리 #2D2D2D 0.2. 바인딩은 빌더가 컨트롤러에 주입 |
| `ui/RunGroup.ui`(UIBuilder) | a4143825efbc3b6739e238b6ced7a3b6498a5c9c | 엔티티 60→58. `Panel/MesoText`·`Panel/NoticeText` 삭제. 남은 줄 y를 85 간격으로 정렬: Stage 245·처치 160·EXP 75·빈 칸 -10·KeepText -95. 패널 1000×760·제목 315·재도전 -280·R30 빈 칸("메소 —"·"아이템 —")은 그대로 |

(`.codeblock`은 바뀌지 않았다. `ShopItemData.csv`·`RunRuleData.csv`는 UTF-8 BOM·CRLF를 그대로 유지했다.)

**설계 선택:** HUD 배경은 한 줄씩 기본 패널(기본 스킨)로 두었다(별도 큰 배경 없음 — 강화 줄이 0~3개로 변해도 빈 상자가 남지 않는다). 줄 너비는 계획의 약 360 대신 240으로 했다(PlayerHpBar 대칭 자리, LevelExpHud x 601~1319·BtnForward 약 x 1060~1200과 떨어지게). 값 갱신 키는 클라이언트 `_T.statusKey` 하나다.

**검증(빌드 1회 + Play 1회, 스크린샷 2장)**

- V11a: refresh 뒤 `maker_build_logs` Error 검색 0건(LIA Info는 이전과 같은 종류). Play 콘솔 `LEA-` 2건은 모두 내 시험 스크립트(`MakerScript`)의 오타(`g`·`MesoRow` nil)이고 제품 코드가 아니다. `LWA-`·`error` 검색 0건.
- 카탈로그: `[VRF] RunCatalog ready ... maxHitSpan=0.81 limits=red_potion=0,iron_sword=0,wooden_shield=0`.
- V49: 실패 결과(도달 Stage 9/10)와 성공 결과(10/10)를 `EndRun`으로 열고(프로브) 클라이언트 값 읽기·스크린샷 1장(`<Maker 스크린샷 폴더>/maker_play_20261204_195741_910.png`). 패널 자식은 Title·StageText·KillsText·ExpText·KeepText·BtnRetry·BlankMeso·BlankItem뿐(메소·안내 없음), y 315/245/160/75/-10/-95/-280. 성공은 KeepText 빈 글자. 줄 겹침 없음.
- V50: HUD 메소 글자가 서버 `RedMeso`와 같음을 확인 — 4400(구매 뒤)·4440(중간보스 전투 보상 +40, 서버 로그 `Run battle reward ... total=4440`)·4525(보물 8회)·결과에서 0·재도전 새 판 0. SELECT·SHOP·FADEOUT·STAGE에서 보임, RESULT와 결과 열림에서 `hudEn=false`. 아이콘은 스크린샷 0(`maker_play_20261204_195555_507.png`)에서 빨간 코인으로 보였다(작은 크기라 세부 모양은 확인 못 함).
- V51: 서버 `synced=`(`_T.mods`와 같음) = 클라이언트 줄: 구매 후 "공격 횟수 +9 / 받는 피해 -25%"→방패 4개 "-68%", 보물 8회 후 "공격 횟수 +4 / 받는 피해 -76% / 최대 HP +10"(세 줄 y 44·80·116). 값 0인 줄은 `en=false`(스크린샷 0에서 받는 피해 1.0일 때 타수 줄만 보임). 방패 1~4개 서버 비율 0.75·0.5625·0.4219·0.3164에서 화면 글자 -25%(읽음)·-44%(읽음)·-58%(계산만, 0.4219 → 57.8 반올림)·-68%(읽음). 새 판·재도전 뒤 `fx=0/1.0/0`, 세 줄 모두 `en=false`. 전투 피해는 아래 V53.
- V52: 프로브 구매(클라이언트가 `RequestBuy` 호출): 검 3번·방패 4번·포션(HP 20→50→80→100)·HP 가득 때 `hpfull` 거부·같은 구매 번호 `duplicate`(요금 1회). 다음 상점(Stage 9)에서 검 4번째·방패 5번째·포션 재구매 성공(RUN 한도 범위 횟수는 이어져 `iron_sword=4`로 셈, 한도 0이라 무관). 구매 성공마다 `[VRF] sfx kind=shop` 1줄, 거부 때는 0줄. 상점 화면 글자에 "더 살 수 없음" 없음(포션 "HP 가득", 나머지 "구매"). 시험 삽입: 검 `BuyLimit`을 1로 바꾸자(서버 메모리) 다음 구매가 `reason=limit`로 거부되고 되돌렸다. 빠른 클릭의 실제 연타는 프로브(같은 번호 2회)로만 봤다.
- V53: 실전투 몬스터 공격 피해: 방패 0개 12, 1개 9, 2개 6, 3개 5, 4개 3(`PlayerHealth damage raw=12.0 ... taken=… final=…`, 비율은 서버 시험 스크립트로 바꿈). 가드(12×0.4×비율 내림 3/2/2/1)는 식 계산만, 실제 가드 입력은 NOT_RUN.
- V54: 실제 공격(서버에서 플레이어 상태를 ATTACK으로 진입, 몬스터 공격은 간격 1000으로 막음): 19타 interval 0.0450 lastAt 0.810, 10타 0.0450/0.405, 13타 0.0450/0.540, 20타 0.0426/0.810, 22타 0.0386/0.810. 5번 공격 모두 `PlayerHitRule pass`가 타수만큼 나왔다(19+10+13+20+22 = 84, fail 0, `RuleSameCast`가 ATTACK 상태를 요구하므로 전부 ATTACK 안). `attack cut short` 0건. 나쁜 표 값: `_RunCatalog:ValidateRules`에 `MaxHitSpanSec`을 "abc"(두 번)·"-1"로 바꿔 부르면 전부 nil, `[CombatRuleCatalog] RunRuleData invalid MaxHitSpanSec` 경고는 1건뿐(한 번만). nil이면 `EnsureInitialized`가 false를 돌려 run을 거부하는 코드 경로는 소스로만 확인했고 표를 실제로 고쳐 Play를 다시 시작한 시험은 NOT_RUN. F02 저스트·반격 입력 시험은 NOT_RUN(이번에 안 건드린 경로).
- V55: HUD 영역 x 1640~1880, 아래에서 y 32~180. PlayerHpBar(x 40~400)·BtnForward·LevelExpHud(x 601~1319)와 계산상 겹치지 않고, 스크린샷 0에서 HP 막대(왼쪽 아래)·버튼 3개·EXP 막대와 떨어져 보인다. PC 예약 구역(왼쪽 위 260×170, 오른쪽 위 220×130)은 아래쪽이라 무관. `ui_lint`: `CombatScreen.ui` 오류 0·경고 0, `RunGroup.ui` 오류 0·경고 97(L023 — 함께 보이지 않는 다른 패널끼리의 겹침)·정보 6(L006). 결과 패널 안쪽 겹침 0.
- V56: V40 전투 보상(`Run battle reward` 1회)·승리 팝업(`Run popup token`)·V47 소리(`sfx kind=attack/hitplayer/damaged/die/levelup/shop`) 로그 확인. V39 새 판 초기화(`fx=0/1.0/0`·meso 0·`bought=` 빈 값)는 재도전 뒤 읽음. V35 상점 화면 값(NPC 이름·대사·포션/검/방패 이름·효과·가격·"다음 상대: 중간보스 머쉬맘"·"다음 보스로")은 클라이언트에서 읽음.

**시험 방식의 한계(reviewer·tester 참고):** Stage 건너뛰기(`BeginTransition` 프로브)·결과(`EndRun` 직접 호출)·구매(`RequestBuy` 직접 호출)·전투 종료(몬스터 HP 1)·공격(상태 ATTACK 진입)은 프로브다. 자연 클릭·키 입력 경로는 이번에 쓰지 않았다. 시험용으로 바꾼 값(몬스터 `AttackInterval`·`mods`·`BuyLimit`·`RedMeso`·HP)은 Play 안 메모리뿐이고 Stop으로 사라졌다. 제품 파일에는 시험 코드가 없다.

**NOT_RUN·미확인:** 실제 가드·저스트 입력(V53 가드·F02), 바뀐 `MaxHitSpanSec` 표로 Play 재시작(V54 거부 경로 실제 실행), 자연 키·클릭 연타, 방패 -58% 표시 읽기(계산만), 다중 접속·모바일·고해상도, 사망·중단 때 HUD 값 읽기(코드가 같은 `ResetRunEffects`를 거쳐 0이 됨을 소스로 확인), 실제 아이콘 확대 확인.

**재저장·범위 밖 파일:** 시작·끝 `git status --porcelain`의 제품 변경은 위 7개뿐이고(그 밖은 메인이 다룰 문서와 `skills-lock.json`), 끝에서 `map/map01.map` SHA-256은 시작과 같은 `e651e98274a2d16de12825ccc8e5d22124627a0e2446ce1c596073e0af5308c7`(사용자 변경 2줄 그대로, 이번 작업이 안 건드림)이고 `MOD.Core.FootholdComponent` 문자열 수는 2로 불변이다(MapBuilder 대신 문자열 집계, 시작 때 값과 같은 바이트이므로 불변). Maker가 `map01.map`에 새 `@Sync` 기본값을 다시 쓰지 않았다. `RunGroup.ui` 외 범위 밖 재저장 없음. Maker 최종 모드 편집(`maker_get_current_map` mode edit).

**다음 담당:** tester가 R32~R37(V49~V56)을 자연 입력으로(상점 구매·가드·저스트·연타) 다시 본다. 특히 가드 3/2/2/1, 방패 -58% 표시, 나쁜 `MaxHitSpanSec` 표로 시작 거부, 실제 클릭 연타 1회 지불, HUD와 실제 화면의 겹침을 본다. reviewer는 변경 파일이 위 7개인지 `git diff --stat`으로 확인한다.

## QA 기록

### 2026-11-29 tester (회차 1, 대상 [code] e8fb8c8)

**대상 버전 확인:** `git rev-parse HEAD` = e8fb8c8f6ce735f48de608bb1613d618ab51e75c, 트리 736b3935138c41259dfc9363561958f86c01c7be(위임 값과 일치). 시작 `git status --porcelain` = `M .pipeline/20261129-stage4-run/run.md`뿐(메인 관리, 제품 파일 변경 없음). 제품 blob: RunManager.mlua 7990caa7a3c4, MonsterManager.mlua 3235286c1b4b, RunCatalog.mlua 8969186dbacc, RunScreenController.mlua e603d17a7484, UIPopup.mlua 10c09f6e8c76, PlayerLevelComponent.mlua c30b153953ae, map/map01.map bee8a1755e21, RunStageData.csv 71fa8e35a4d8·RunRuleData.csv bd90a50fe2bb·RunMonsterPoolData.csv 6ca285952d45. 종료 시 `git status --porcelain`도 같고(제품 파일 변경 0, Maker 재저장 0), 임시 변경한 CSV 3개는 아래 V14대로 원 바이트로 복원했다.

**환경:** PC Maker 로컬 Play 5회(편집 모드 → Play 1: 자연 입력 중심, Play 2: `play -virtual_player 1`, Play 3·4: V14, Play 5: 복원 뒤 정상 시작). `maker_get_current_map` = map01·0a0972ef…(편집 모드), `TileMapMode` 0(coder 확인 갱신 없음, 이번 시험 범위 밖). 주체: tester(Sonnet 5.5) 독립 실행. `maker_clear_logs`는 쓰지 않았다. 스크린샷 4장(상한 4).

**시험 방식 공개(PASS로 오해하지 않도록):**
- 입력은 가능한 곳은 실제 입력(`maker_keyboard_input` W/S, `maker_mouse_input`으로 승리 팝업 "다음 Stage"·상점 "다음"·"재도전" 클릭)을 썼다. 승리를 빨리 만들려고 Play 안에서 몬스터 HP를 1로, 쓰러지려고 플레이어 HP를 1로 조절했다(시험 값, Play와 함께 사라짐). 결과는 자연 입력 공격 1회 또는 몬스터 공격 1회로 났다.
- Stage 건너뛰기(Stage 2→9, 2→3)와 동시 전투 불능은 서버 프로브(`BeginTransition` 직접 호출, HP 동시 0)다. 클라이언트 요청 거부는 `maker_execute_script` client로 서버 함수를 직접 호출했다(논리 경로).
- 서버 상태 타임라인은 서버 컨텍스트에 둔 폴링 기록 `[TQ] rec`(0.05초 간격, 값이 바뀔 때만)과 클라이언트 `[TQ] cl`(덮개 투명도·입력 차단 0.02초 간격)로 얻었다. 이 기록용 타이머를 Stop 때 못 지워 콘솔에 `[LEA-3051] MemoryLeak`(MakerScript 3건)이 남았다. 제품 코드 결함이 아니라 시험 도구 흔적이다.
- `.ui`는 셸 가드(.ui 경로를 셸 명령에 쓰지 않음) 때문에 UIBuilder 사각형 계산·`ui_lint`를 실행하지 못했다. 겹침은 Play 중 클라이언트 프로브로 실제 `UITransform` 값을 읽어 계산했다(아래 V15).

**기준별 판정**

| ID | 판정 | 근거(실제 실행) |
| --- | --- | --- |
| V01 Run 시작 | PASS | Play 1·2·5 모두 `Run start` 1회, runId `{userId}-1`, Stage 1/10 EXPLORE, 소유자 = 그 사용자, 전투 id `{runId}-1`(runId 접두). Play 2는 시작 약 3초 뒤 첫 W로 몬스터 HP 100→90(입력 차단 없음). coder가 고친 "한 프레임 28회 시작" 회귀 없음: 3 Play 모두 첫 전투 id가 `-1-1`, 재도전 runId·전투 id가 `-2…-5`/`6…12`로 건너뜀 없이 이어짐 |
| V02 Stage 순서 | PASS(Stage 9는 프로브 도착) | 자연 클릭으로 1→2→3→4(SHOP)→5(MIDBOSS)→6, 프로브로 9(SHOP) 도착 뒤 자연 클릭 9→10(BOSS). 서버 `RunStageData` 순서와 일치, 5·10 상대 mushmom, 4·9 상대 없음(`mon=N`, `CurrentMonsterDataId`=0). Stage 표시 = 서버 Stage: 스크린샷·클라 로그 "헤네시스 · Stage 2/10·6/10·10/10" |
| V03 전환 순서·잔존 | PASS(입력 차단은 간접) | 클라 타임라인: 덮개 투명도 0→1 약 0.38초, 1.0 유지 약 0.17초, 1→0 약 0.34초(`[TQ] cl`). 서버: FADEOUT→(알림 후 0.46~0.50초)HOLD→방 준비→FADEIN→STAGE, 전환 1회. 플레이어 위치 x=0.00(BattlePos2) 매 방, 새 상대 HP 100, 플레이어 HP 100. 전환 중 입력: 클릭 직후 연속 W·S 탭이 플레이어 상태를 바꾸지 않았고(`pstate` 변화 0) 전환 뒤 W는 ATTACK이 됨(대조), 클라 로그 `input block source=transition` true→false. **슬로우 30초·그로기 30초를 건 몬스터를 처치한 뒤 전환(프로브 적용)**: 이전 몬스터 파괴, 새 몬스터 Slow 0·Groggy 0. 팝업 3연타 = 요청 1회 |
| V04 성공 | PASS | Stage 9→10 자연 클릭, Stage 10에서 자연 W로 처치: 팝업 버튼 "결과 보기"(클라 `TextComponent.Text` 확인), 누르면 `Run end kind=SUCCESS reason=final reached=10/10` 1회, Run 결과 화면 "Run 성공 / 도달 Stage 10/10 / 처치 기록: 머쉬맘 ×1 / 이번 판 획득 EXP 합계 120 (120)", "유지" 문구 없음, 다음 Stage 없음(스크린샷 3) |
| V05 실패·EXP 유지 | PASS | Stage 1·2·3·5 승리(EXP 120씩 정산, Lv1→4/30) 뒤 Stage 6에서 패배: `Run end kind=FAILURE reached=6/10` 1회, 결과 화면 "도달 Stage 6/10 / 처치 기록: 머쉬맘 ×4 / EXP 합계 480 (120 / 120 / 120 / 120) / 그 판에서 얻은 EXP는 유지됩니다"(스크린샷 2), Level/EXP = 패배 직전 값 Lv4/30(HUD "Lv4 EXP 30/250"로도 확인), 레벨업 토스트·연출 0 |
| V06 실패 경계 | PASS | 승리 0회 패배(coder 로그 15:51 재확인 + 이번 동시 불능 시험), **레벨업 직후 패배**(Stage 5 승리로 Lv3→4 뒤 Stage 6 패배, 불변), **최고 레벨(Lv5/0) 패배**(Stage 3, `Run end … level=Lv5/0`, 불변, 이번 판 EXP 100), **동시 전투 불능**(프로브: 플레이어·몬스터 HP 동시 0): `Battle end result=DEFEAT simultaneous=true`, `Run end kind=FAILURE expTotal=0 level=Lv5/0`, 결과 1개 |
| V07 중복 방지 | PASS(결과 화면 다시 열기는 별도 실행 안 함) | 승리 팝업 3연타·재도전 버튼 3연타 모두 서버 요청 1회. 클라 직접 호출: `RequestAdvance("bogus")`(RESULT 단계) `rejected reason=phase`, `RequestRetry("wrong-id")` `rejected reason=id`, `RequestRetry(runId)` 2회 → 1회 수락·2번째 `rejected reason=phase`. 클라이언트 `StartRun` 호출은 ServerOnly라 무효(새 Run 시작 0, runId 건너뜀 없음). 중복 요청 뒤 Level/EXP 증가 0 |
| V08 재도전 | PASS | 재도전 4회: ①실패→재도전(프로브 요청, run -1→-2) ②성공→재도전(자연 클릭, -2→-3) ③Lv5 패배→재도전(자연 클릭, -3→-4) ④동시 불능 패배→재도전(자연 클릭, -4→-5). 매번 새 runId·Stage 1·새 머쉬맘 HP 100·x=0.00·플레이어 HP 100(사망이었어도 `dead=false`)·Level/EXP 이어짐(Lv4/30, Lv4/150, Lv5/0). 3단계 "다시 전투"(`RestartBattle`·`RequestRestart`) 소스 0(주석 1줄 외) |
| V09 부활 | PASS | 패배(16:03:00) 뒤 재도전 클릭(16:03:30)까지 약 30초 동안 `dead=true` 유지, 폴링 기록 변화 0(자동 부활 0). 재도전 뒤 `dead=false`·HP 100 |
| V10 중단 | PASS(전투·전환), 결과 화면은 coder 로그만 | 전투 중 Stop → 다음 Play(Play 2)에서 Run 1회 정상 시작(`-1-1`, W 입력 정상). 전환 중(FADEOUT) Stop: `Run abort reason=owner left phase=FADEOUT result=none`, 결과 화면 0. 이후 복원 Play(Play 5)에서 정상 시작·Lv1. 결과 화면 중 Stop은 이번에 실행하지 않았고 coder의 같은 버전 로그(`abort … phase=RESULT result=none`)만 확인 |
| V11a 빌드·로그 | PASS | refresh 뒤 `maker_build_logs` `LEA-` 0·`LWA` 0·Error 0(Info LIA만). 5 Play 중 콘솔 `LWA-` 0, `attempt to` 0, `LEA-`는 시험 도구 타이머 `LEA-3051` 3건뿐(위 설명) |
| V11b 격리 | PASS(프로브 수준, 실제 다중 접속 NOT_RUN) | `play -virtual_player 1`로 두 번째 사용자: `Run start rejected user={userId2} reason=owner active`, 소유자 전투(`bid`·`duel` = 소유자) 끊김 0, 두 번째 사용자가 있는 채로 소유자 승리→"다음 Stage"→Stage 2 전환 정상, `Battle abort` 0. 실제 다중 접속·지연은 NOT_RUN |
| V12 회차 1 HP | PASS | Stage 3 승리 때 HP 28 → 상점(Stage 4)에서도 28(건드리지 않음) → Stage 5 진입 HP 100. Stage 9(HP 60) → Stage 10 진입 100 |
| V13 3단계 회귀 | 부분 PASS | 승리 팝업 문구(승리/상대/획득 EXP/Lv·EXP 전후)·EXP/Level 정산(120씩, 레벨업 Lv1→5)·패배 EXP 0·동시 불능 패배 우선·플레이어 공격 피해 합 = 몬스터 HP 감소(기본 10타 10)·HUD Lv/EXP 표시 일치(스크린샷). ×2.2는 `GrantCounter` 프로브로 시험: `manual cast factor=2.2`, 10타 합 20(타당 2) — 정수 피해라 타당 2.2→2로 내림이며 4단계 diff 밖(PlayerCombatComponent 미변경). 전투 중 정지 팝업 경로·HUD V12~V15 세부·die 1회 로그는 이번에 실행하지 않음(NOT_RUN) |
| V14 데이터 오류 | PASS | **파일 바이트 시험 2건** → 원 바이트 복원: ①`RunRuleData.csv` `FadeOutSec,0.4`→`abc`: 경고 `[CombatRuleCatalog] RunRuleData invalid FadeOutSec` 1회 + `Run start refused reason=table` 1회, Run 시작 0(7.5초 관찰). ②`RunStageData.csv` 헤더 `MonsterKey`→`MonsterKeyX`(열 누락): 경고 `RunStageData missing or required columns missing` 1회, Run 시작 0. **검증 함수 직접 호출(논리 경로)**: 모르는 StageType·Stage 빈틈·중복 id·보스 행 MonsterKey 빔·StageNo 1 아님·빈 표 모두 거부, 정상 3행 수락; 규칙 값 0·음수·nan·표시 이름 공백 거부, 정상 수락. **복원 확인**: SHA-256 `RunStageData` 3b6d2821f09295320f3f561cc784ece618cf2284c244590b034056803d89376b, `RunRuleData` e000397cea53684b195688bce3b5c93750fa2b16129d9aafeedaef78c7f04034, `RunMonsterPoolData` 600462c2f5b5a6db25e7147548a82c82d7d8d56f8c4d2579b864915566edfd2c(시험 전 값과 같음), `git status --porcelain`에서 CSV 변경 사라짐, 복원 뒤 Play에서 `Run start` 정상(Stage 1/10, `RunCatalog` ready). 바이트 시험에 쓴 sed가 CR을 지웠으나 백업 파일 복사로 CRLF·BOM 포함 원 바이트로 되돌렸다 |
| V15 배치·테마 | 부분(UIBuilder·lint는 NOT_RUN) | 런타임 `UITransform` 값(상단 기준 y, 높이): MonsterHpBar 24~72(폭 900), **StageLabel 76~100(폭 880, 가운데)**, BattleSignals 100~280(폭 900) → HP 막대 바로 아래 가운데, 겹침 0(BattleSignals 위 경계와 맞닿음). 암전 덮개 1920×1080 전체 앵커 0~1. UIGroup GroupOrder: DefaultGroup 0, CombatScreen 1, PopupGroup 2, ToastGroup 3, RunGroup 4, TransitionGroup 5(실측, WorkRecord의 "10"과 다름, 여전히 최상위). 스크린샷 4장으로 확인: Stage 글자가 HP 막대 아래, 결과 화면이 HP 막대·Stage 글자를 덮지 않음. `ui_lint`·UIBuilder 사각형 계산은 셸 가드로 미실시, 3단계 Q21(레벨업 토스트와 Stage 글자 겹침)은 이번에 다시 보지 않음(NOT_RUN) |

**관찰 기록(결함 아님):**
- 첫 Play(Play 2)에서 시작 약 3초 뒤 첫 W가 정상 반응했다(StageRun T05 "첫 W 무반응" 재현 0, 1회 관찰).
- 상점 방(Stage 4) 스크린샷에서 몬스터 HP 막대가 "0 / 0"이고 이름·초상이 비어 있다(T09 잔존 없음). 전투 방에서는 이름·초상이 다시 보인다.
- 프로브로 `BeginTransition`을 전투 ACTIVE 중에 불러 암전이 시작된 동안 이전 몬스터가 한 번 더 플레이어를 때렸다(피해 12). 자연 경로는 CLEAR·SHOP 단계에서만 전환이 시작되므로 프로브 특유다.
- 재도전은 결과 화면이 FADEOUT 동안 보이다가 가려지고 새 판이 시작된다(결과 화면 → 암전 → 전투 순서 정상).

**스크린샷(4/4, `<Maker 스크린샷 폴더>/파일명`):**
1. `maker_play_20261129_160228_532.png` — 상점(Stage 4) "상점 / 준비 중입니다. / 다음" 안내
2. `maker_play_20261129_160313_318.png` — Run 실패 결과(Stage 6/10, 처치 ×4, EXP 480, "유지" 문구, 한 판 한정 요소 안내, 재도전)
3. `maker_play_20261129_160404_508.png` — Run 성공 결과(Stage 10/10)
4. `maker_play_20261129_160430_212.png` — 전환 직후 Stage 2 전투 화면(암전 중 화면은 스크린샷 지연으로 못 찍어 덮개 투명도 로그로 대신함)

**결함:** 이번 회차에서 FAIL로 판정한 결함 없음.

**NEEDS_DECISION(사용자 판단 자료):**
1. `RunRuleData.FadeAckTimeoutSec` = 1.5(Plan 밖 행): 로컬 Play에서 알림 경로만 쓰였다. 모든 전환(8회 이상)이 `cover=ack elapsed=0.46~0.50`(암전 0.4초 + 알림 약 0.06~0.10초)이었고 제한 시간 경로(1.9초)는 한 번도 안 탔다. 지연 환경은 `set_latency` 시험을 하지 않았다(NOT_RUN). 이 행을 두는 대신 제한 시간을 코드 상수로 두거나 알림 없이 0.4초만 기다리는 선택은 가림이 덜 끝난 채 방이 바뀔 수 있어 사용자 판단 몫이다.
2. 재도전도 암전 전환(Plan R08 미명시): 결과 화면이 가려진 뒤 새 판이 시작되는 흐름이 관찰상 자연스럽다(총 약 1.2초).
3. 활성 마을을 `RunStageData`의 `VillageId`에서 파생: 한 마을 표라 동작에 문제 없음, 6단계에서 다시 정함.
4. 한 화면 한 테마: 승리·상점 팝업(밝은 흰 카드)과 Run 결과 화면(어두운 반투명 카드)의 색이 다르다. 두 화면이 동시에 보이지는 않지만 사용자 V11에서 허용 범위인지 본다(7단계 전 다듬기 후보).
5. 실패 문구 L13 "그 판에서 얻은 EXP는 유지됩니다"는 화면에 그대로 보인다.

**사용자 V11에서 볼 것:** Plan "회차 1 사용자 직접 확인" 1~6 외에 (a) 전환 중 암전의 느낌(0.4초 가림·밝힘이 답답하지 않은지), (b) 결과 화면 버튼 위치·크기, (c) 레벨업이 일어나는 승리 팝업과 위쪽 Stage 글자·몬스터 HP 막대가 겹치지 않는지(Q21, tester 미확인), (d) Stage 4(상점) 안내 뒤 HP가 그대로인 점(R12, 의도), (e) 정지 팝업(전투 중)이 이전처럼 열리고 닫히는지.

**NOT_RUN(통과로 세지 않음):** 실제 다중 접속·지연(`set_latency`)·모바일 터치, 실제 맵 전환, `ui_lint`·UIBuilder 사각형, 3단계 Q21 겹침, 결과 화면 중 Stop(tester 실행), 전투 중 정지 팝업·die 1회 로그의 재실행, 10 Stage 자연 완주(Stage 2→9는 프로브 건너뜀).

**reviewer가 알아야 할 근거의 한계:** 승리·패배를 만들려고 Play 안에서 HP를 조절했고 Stage 건너뛰기·동시 불능·클라이언트 직접 호출은 프로브다. 전환 중 입력 무시는 연속 입력의 부재(`pstate` 변화 0)와 전환 뒤 대조로만 본 간접 근거이며, 팝업이 닫히는 시각과 암전이 시작되는 시각의 선후는 화면으로 확인하지 못했다(클라 로그상 같은 프레임대). 결과 화면 중 Stop과 `ui_lint`는 이번 버전에서 tester가 실행하지 않았다.

### 2026-11-30 tester — 수정 차수 1-2·1-3 QA (대상 [code] 9350bf7)

**대상 버전 확인:** HEAD = 9350bf70d6213b12fdc47937c0242fb01eb8deef, 트리 d3f61ffe90b97976df299f320e17ac7f73bc89f2(위임 값과 일치). 시작 전·종료 뒤 `git status --porcelain` 모두 비어 있음(제품 파일 변경·Maker 재저장 0, 이번 QA 절 편집 전). refresh 뒤 `maker_build_logs` `LEA-`·`LWA`·Error 0. Play 2회(Play 1은 recorder 오류로 중간 Stop, Play 2에서 본 시험). 스크린샷 3/3.

**시험 방식 공개:**
- 저스트 회피는 **자연 키 입력**으로 맞췄다. 몬스터 공격을 서버 프로브가 즉시 시작시키고(`attackTimer` 설정, 상대 공격 간격은 1000초로 늘려 우연한 공격 겹침을 막음, 시험 값) 같은 호출 묶음 안에서 `maker_keyboard_input` D·W를 연달아 보냈다. 공격 패턴 가중치도 Play 안 캐시에서 한 패턴만 남겼다(parry.any: 유효 방향 양쪽·예고 0.5초 / parry.left·parry.guard는 V17용). 입력 도구 지연이 0.09~0.58초로 흔들려 저스트 창(공격 직전 0.20초)에 들어가는 비율은 시도 6회 중 약 3회였다.
- 상태 타임라인은 서버 폴링 기록(`[TQ] r3`, 0.03초)과 시험별 감시 타이머 요약(`[TQ] g/h/i`)으로 얻었다. 시험 도구 타이머가 Stop 때 남겨 `LEA-3051`·첫 recorder의 `LEA-2007`(`mo` nil, GetComponent 형식 오류)이 콘솔에 남았다. 제품 코드 오류가 아니라 시험 도구 흔적이다.
- 몬스터 HP 1·플레이어 HP 0 설정, Stage 건너뛰기(`BeginTransition` 프로브), `GrantCounter` 같은 직접 호출은 프로브다.

**판정**

| ID | 판정 | 근거 |
| --- | --- | --- |
| V16 저스트 뒤 복귀 중 피격 | PASS(자연 입력) | 4회 확인. ①`D` 탭 → `kind=JUST`, 복귀 구간 `IsHittableNow()=true`, 반격 기회 ON, 이어 `W`로 시작한 10타가 전부 복귀 구간 안에서 맞음(몬스터 HP 100→80, 타당 2 = ×2.2 내림, 기존 계산), 플레이어 HP 100 유지, 기회 소비 1회(공격 시작 때 ctr ON→OFF). 같은 공격의 `PlayerHitRule fail` 0. ②③ 같은 방식 2회 더(HP 100→80, `slow=2.00`). ④ 몬스터 HP 1에서 JUST 뒤 첫 타가 복귀 구간 중 처치(VICTORY). 기회 소비 뒤 일반 구간 공격은 타당 1(총 10)이라 ×2.2는 한 번만 |
| V17 평소는 그대로 막힘 | PASS | 자연 키 입력: **일반 피격(HIT)**: 접근 구간에서 시작한 공격 10타 전부 막힘(`hit=false`), 복귀 구간(저스트 아님) 중 시작한 공격도 막힘(몬스터 HP 변화 0). **가드(GUARD, S 홀드)**: `kind=GUARD`, 플레이어 피해 4(40%), 복귀 구간 `hit=false`, 복귀 중 시작한 W 공격은 HP 변화 0. **패링(PARRY, S를 판정 직전 0.14초에 시작)**: `kind=PARRY`, 플레이어 HP 100, 복귀 중 시작한 W 공격의 앞 5타는 막히고(`hit=false`) 복귀가 끝난 그로기(`M:STUN`, 1.5초) 뒤 5타가 맞음(타당 2 = ×2.2). 패링 그로기 길이 1.5초·저스트 슬로우 2.0초(복귀 약 1.0초)는 2단계와 같음. **일반 회피**: 예고 방향 `A`를 판정 한참 전에 눌렀을 때 피해 12 그대로 받고 복귀 구간 막힘(회피 성공 판정 자체는 저스트가 아니면 HIT) |
| V18 허용이 이어지지 않음 | PASS | JUST 직후(`jr=<공격 순번>`이 남은 채) 다음 공격들의 접근·복귀 구간은 `hit=false`(저스트 아닌 공격 12건, 스냅샷 순번이 달라 `IsHittableNow()` 거부). 복귀 중 승리: ①Stage 1→2 ②Stage 2→3 전환 뒤 새 몬스터 `justReturnAttackId=nil`, 이후 새 방 첫 공격 접근 `hit=false`(h4: 복귀 구간 막힘, HP 변화 0). 복귀 중 사망: JUST 허용이 열린 순간 플레이어 HP를 0으로 두자 Run 실패(`kind=FAILURE`) → 재도전 뒤 새 몬스터 `jr=nil`. 사망·재도전 뒤 첫 공격 자체의 접근/복귀 막힘은 재도전 직후 몬스터(공격 간격 1000초 미설정)가 자연 공격하는 동안 플레이어가 맞았고 허용이 열린 적 없음만 확인(정확한 구간 로그는 안 찍음) |
| V19 Stage 시작 알림(F01) | PASS | 클라이언트 `[VRF] HUD feedback baseline … shown=false`가 새 대결 쌍마다 1회: Stage 1→2(seq=31 JUST), 2→3(seq=36 JUST), 재도전(seq=40 JUST). 각 baseline 직후 `HUD feedback=`이 새 판정이 나오기 전까지 다시 찍히지 않음(전환 4초 뒤 새 공격의 `HIT`부터). 새 전투의 실제 판정은 정상 표시(JUST·HIT·GUARD·PARRY·EVADE 모두 `HUD feedback=`로 찍힘) |
| V13 회귀 | 부분 PASS | ×2.2(10타 합 20, 한 번 소비), 슬로우 2.0초(JUST), 그로기 1.5초(PARRY), 가드 40%, 처치 후 die 상태 `M:DEAD` 1회(감시 로그), 가드·패링 뒤 막힘은 2단계와 같음. 정지(popup) 중 동작은 이번 차수 파일 변경이 없어 재실행하지 않음(NOT_RUN) |

**저스트 뒤 실제로 칠 수 있는 시간(측정, GameDesign §4.2 "tester가 잰다"):**
- JUST 확정(몬스터 복귀 점프 시작)을 0으로 볼 때 플레이어 회피는 +0.07~0.11초에 IDLE로 돌아와 W를 받을 수 있다. 복귀 점프는 저스트 슬로우 때문에 약 1.01초(0.54→1.55) 열려 있다. 10타는 약 0.42초에 걸쳐 나가므로 **W가 JUST 뒤 약 0.6초 안에 시작하면 10타 모두 맞고, 약 1.0초까지는 일부만 맞고, 그 뒤는 안 맞는다**(일반 구간 타당 1). 반격 기회(×2.2)는 JUST 뒤 2.0초지만 복귀가 끝난 뒤 시작한 공격은 이미 기본 규칙으로 맞는다.
- 도구 지연으로 W가 JUST 뒤 +0.31초, +0.53초, +0.46초에 시작된 3회 모두 전부 또는 첫 타부터 맞았다(사용자 손 입력은 지연이 더 짧다고 가정하면 여유가 있다).

**회차 1 주요 경로 회귀(9350bf7):** Run 시작(run `{userId}-1`, Stage 1, 소유자 확인), 다음 Stage(1→2→3 자연 클릭), 상점(프로브로 Stage 4: 클라 팝업 "상점 / 준비 중입니다." 버튼 "다음", Stage 표시 4/10 → 클릭 뒤 Stage 5 MIDBOSS 정상), Stage 9 상점 → 클릭 → Stage 10, 승리 팝업 "결과 보기", 성공 결과(스크린샷 3: "Run 성공 / 도달 Stage 10/10 / 처치 머쉬맘 ×1 / EXP 120"), 실패 결과(스크린샷 1 계열: 처치 ×2·EXP 240·"유지" 문구) 모두 정상. 재도전 3회 이상 새 runId·Stage 1·새 상대·`jr=nil` 정상. 변화 없음 확인: 암전·입력 차단·결과 중복 요청은 회차 1 시험과 같은 로직이라 다시 실행하지 않음(소스 변경 없음).

**TransitionGroup GroupOrder 5:** 실측 DefaultGroup 0, CombatScreen 1, PopupGroup 2, ToastGroup 3, RunGroup 4, TransitionGroup 5(덮개는 항상 가장 위 순서). 화면으로 암전이 결과 화면·HUD 위를 덮는지는 스크린샷 시점 맞추기(지연 설정 시도 1회, `set_latency 900`)가 실패해 시각 확인 못 함(NOT_RUN). 그 시도가 RESULT 단계에서 프로브 전환을 걸어 비정상 상태(Stage 4·SHOP인데 RESULT)를 만들었으나 자연 경로가 아닌 프로브 오용이며 재도전 클릭으로 복구됐다.

**관찰·위험(결함 판정 아님):**
- Maker 마우스 시뮬 클릭이 결과 화면 "재도전" 버튼에 약 5회 연속 전달되지 않았다(UITouchDown이 버튼·그룹 어디에도 안 옴, `ScreenTouch overUI=true`는 옴, 버튼은 enable·visible·호버 표시 정상). 그 뒤 같은 클릭이 두 번 성공했고, 같은 Play의 다음 Stage 팝업·상점 버튼은 항상 정상이었다. 사람의 실제 마우스로는 재현되는지 모르므로 사용자 V11에서 "JUST 뒤 사망 → 결과 화면에서 재도전 버튼"이 한 번에 눌리는지 본다(Run이 플레이어 HP를 0으로 둔 시험 상황이라 `IsDead()`가 false인 상태였던 점이 다를 수 있음).
- `justReturnAttackId`는 공격이 끝난 뒤에도 값이 남지만 `IsHittableNow()`가 현재 스냅샷 순번과 비교해 거부하므로 동작에는 영향이 없다(관찰만).
- 몬스터 공격 간격이 3.0초(표 기본)일 때 자연 공격만으로도 시험 중 플레이어가 한 판에 쓰러질 수 있어, 장시간 대기하면 Run 실패가 나는 것은 정상이다.

**스크린샷(3/3, `<Maker 스크린샷 폴더>/파일명`):** ①`maker_play_20261130_133745_436.png` 실패 결과(Stage 3/10, 처치 ×2, EXP 240, 재도전 버튼 호버 표시) ②`maker_play_20261130_133947_125.png` 지연 설정 시도 중 RESULT 단계 화면(덮개 시점 확인 실패, 위 설명) ③`maker_play_20261130_134113_487.png` 성공 결과(Stage 10/10).

**사용자 V11에서 볼 것:** Plan 수정 차수 V11 1~3(알림 재표시 없음, 저스트 뒤 바로 공격이 맞고 큰 피해, 가드·일반 회피 뒤 점프 복귀 중 공격은 안 맞음) 외에 (a) 저스트 뒤 W를 얼마나 빨리 눌러야 하는지 체감(JUST 뒤 약 0.6초 안이면 10타 모두), (b) 쓰러진 직후 "재도전" 버튼이 한 번에 눌리는지.

**NOT_RUN:** 암전이 결과 화면·HUD 위를 덮는 시각 확인, 정지(popup) 중 동작, 실제 마우스·모바일 터치.

### 2026-11-30 tester — 회차 2 QA (대상 [code] fc81142)

**대상 버전 확인:** HEAD = fc811423dffea44c4836ce61cad103e6c2ba2cda, 트리 a3a559def272ed361f5674520909d67011b5cc83(위임 값과 일치). 시작 전·시험 뒤 `git status --porcelain` = `M .pipeline/20261129-stage4-run/run.md`뿐(메인 기록). 제품 파일 변경·Maker 재저장 0. refresh 뒤 `maker_build_logs` `LEA-`·`LWA`·Error 0. Play 2회(본 시험 1회, Stop 뒤 재시작 확인 1회). 스크린샷 4/4.

**시험 방식 공개:**
- 카드 선택은 **실제 `maker_mouse_input` 클릭**으로 9회 이상 확인했다(Stage 1 첫 선택, 방 안 "다음", 상점 "다음", 승리 팝업). 키 입력으로 카드를 고르는 경로는 소스에 없다(`RunScreenController`에 키 처리 없음).
- **Maker 마우스 시뮬 특성(제품 결함 아님):** UI 버튼 클릭이 자주 전달되지 않았다(`ScreenTouch overUI=true`는 오는데 버튼의 UITouchDown·ButtonClick이 안 옴). 한 호출 안에서 `[move A → 잠깐 대기 → move B(다른 좌표) → click]` 순서로 보내면 전달됐다. 같은 좌표 연속 클릭이나 한 번의 `move → click`은 자주 무시됐다. 같은 증상이 결과 화면 "재도전" 버튼에서 5회 연속 나서 이번에는 재도전 4회를 `_RunScreenController:OnClickRetry()` 직접 호출(논리 경로)로 대신했다. 회차 1 수정 차수 QA의 "재도전 버튼 불발" 관찰도 같은 시뮬 특성으로 보인다.
- 프로브(테스트 값): 카드 종류 강제(`_T.cards[stage]` 덮어쓰고 `BeginSelect` 다시 호출, Stage 2·3 두 번), HP·레드 메소 값 직접 설정, 몬스터 HP 1, 공격 패턴 가중치·공격 간격(1000초) 조정, `BeginTransition`(허용 단계 SELECT·SHOP에서만), `_T.failNextPrepare`. 서버 상태 타임라인은 폴링 기록 `[T2] rec`로 얻었다. 이 기록용 타이머가 Stop 때 남아 `LEA-3051`(MakerScript 2건)이 콘솔에 남았다. 시험 도구 흔적이다.
- `.ui`는 UIBuilder를 모듈로 부르는 읽기 전용 스크립트(스크래치패드 파일, 경로는 파일 안에 완전한 문자열)로만 읽었다. 셸 명령 문자열에는 .ui 경로가 없다.

**기준별 판정**

| ID | 판정 | 근거 |
| --- | --- | --- |
| V20 카드 규칙 | PASS | 서버 `DrawCards` 580회(100+480): 3장 아닌 경우 0, 같은 종류 3장 0, 종류 합계 전투 481·보물 480·안식처 479(1:1:1), 전투 0장 25%(121/480, 기대 25%), 조합 6종이 고르게 나옴. 자연 흐름 카드 표본 `battle,treasure,battle`·`battle,rest,battle`·`rest,battle,treasure`·`treasure,treasure,rest`·`treasure,rest,battle` 등 |
| V21 같은 카드 | PASS | Stage 1에서 `BeginSelect(1)` 3회 → 같은 카드, 토큰·단계 그대로 |
| V22 선택 1회 | PASS(다른 사용자는 NOT_RUN) | **실제 클릭 3연타 → `select accepted` 1회, `card chosen` 1회**. 클라 직접 위조: Stage 5·2, index 9·0·-1 모두 `select rejected reason=stage/index`(서버 로그). 선택 이후 단계(ROOM)의 위조 선택·가짜 토큰 "다음"도 거부. virtual player를 쓰지 않아 다른 사용자 위조는 NOT_RUN |
| V23 보물 | PASS | 자연 선택 2회(+48 합계 48 / +37 합계 85), 합계 = 지급 합. 보상 범위: `RollTreasure` 480회 min 30·max 60·평균 45.2. 결과 줄은 서버 값 하나(안식처 방에서 HP를 바꿔도 줄이 바뀌지 않음, 아래 V24). 결과 화면 열기는 읽기만 하며 지급 증가 0 |
| V24 안식처 | PASS | 자연 선택(HP는 프로브로 설정): 40→90(+50), 90→100(+10), 100→100(+0). 결과 문구 "HP +50 (90 / 100)" 등 서버 값. 스크린샷 3: 방에 들어온 뒤 HP를 40으로 낮춰도 대화창은 "HP +0 (100 / 100)"을 유지(한 번 확정) |
| V25 HP 유지 | PASS | 전투 방 진입은 HP를 건드리지 않는다. HP 40으로 상점(Stage 4)·보스(Stage 5) 진입, 전투 뒤 HP 4로 상점 진입, 승리 뒤 HP 70으로 카드 팝업(푸터 "HP 70 / 100 레드 메소 0") 진입. Run 시작·재도전만 100/100 |
| V26 레드 메소 소멸 | PASS | 실패(전투 중 패배): `redMesoLost=85 redMeso=0`, 결과 화면 "레드 메소 85 — 사라짐"(스크린샷 4). 전환 중 사망: `redMesoLost=77`. 성공(프로브로 메소 120 설정): `redMesoLost=120`, 화면 문구 "레드 메소 120 — 사라짐". 중단(오류 주입): `Run abort redMesoLost=55` 뒤 메소 0. 재도전 5회 모두 새 판 메소 0·HP 100. **Stop 뒤 재시작**도 메소 0·Stage 1 카드·HP 100 |
| V27 흐름 | PASS | Play 직후 Stage 1 SELECT(HP 100, 메소 0, 카드 3장). 재도전도 Stage 1 SELECT. 승리 팝업 "다음 Stage" 뒤 다음이 탐험이면 카드(Stage 2), 상점(Stage 4)·보스(Stage 5)이면 카드 없이 암전 바로. 보물·안식처 "다음" → 카드(Stage 2·3). 상점 앞(Stage 3→4, 보스 앞)에 카드 팝업 0 |
| V28 입력 차단 | PASS | 카드 팝업(SELECT)과 보물 대화(ROOM) 동안 W·A·D·S 탭 뒤 플레이어 상태 변화 0(폴링 기록에 ATTACK·MOVE·GUARD 없음). 닫힌 뒤 전투에서 W는 정상 동작(전투 중 공격 다수) |
| V34 NPC·대사 | PASS(마야 외형은 프로브까지) | 자연 방 4곳(보물 2·안식처 2): 리나(보물)·밍밍부인(안식처)·밍밍부인(보물)·마야(안식처)에서 NPC 1명씩 서 있음(서버 기록, 마야는 스크린샷 없음)(스크린샷 2·3은 리나·밍밍부인). `PickNpc` 480회 리나 171·마야 158·밍밍부인 151. NPC 24회 생성 프로브: 이름↔클립 RUID 일치(`리나:b8c2435f`·`마야:166c21f1`·`밍밍부인:c35aa5c9`), 빈 RUID·생성 실패 0. 방을 떠나면(`다음`) 엔티티 0, 전투·상점·보스·카드 방에서 NPC 0. 이름·대사 = `RoomNpcData`·`RoomLineData` 값 그대로(스크린샷 문구 일치). 한 방 안에서는 폴링 기록에 NPC 이름이 바뀌지 않음. 겹침: 아래 V31 |
| V29 전환 안정화 | PASS | ① 전투 중(STAGE) `BeginTransition` → false·`transition rejected reason=phase`. ② 상점 대기에서 전환을 시작하고 FADEOUT 중 HP 0 → `Run end kind=FAILURE reason=death in transition`(결과 1회, EXP 유지 Lv2/20, 메소 77 소멸). ③ `_T.failNextPrepare` 주입 뒤 카드 선택(실제 클릭) → `[RunManager] prepare error` Error 로그, `Run abort reason=prepare failed phase=HOLD result=none`, busy 해제, 1초 뒤 새 판(run -4) 자동 시작(Stage 1 카드, 덮개 꺼짐 alpha 0, 입력 차단은 카드 팝업의 `roomselect`) |
| V30 데이터 오류 | 부분 PASS | **검증 함수 직접 호출 28건**: 카드 표(`rest` 행 없음·아이콘 비어 있음·모르는 id·가중치 0·카드 수 > 종류×최대), 보물 표(Min>Max·소수·다른 마을), 회복 표(PERCENT 0·150·모르는 종류·다른 마을), NPC 표(RUID `zz`·이름 공백·중복 id·빈 표), 대사 표(`rest` 없음·Line1 공백), 규칙(`CardCount` abc·2.5·`SameTypeMax` 0)을 모두 거부하고 정상 값은 수락. **파일 바이트 시험은 NOT_RUN**: CSV를 임시로 바꾸려던 명령이 도구 권한 분류기에 막혀(제품 파일 수정 금지) 시도하지 않았다. CSV 해시는 시험 전후 같다(`RoomCardData` a717ed56…) |
| V31 배치·테마 | PASS(암전 덮개 시각 확인은 회차 1 근거) | UIBuilder(모듈, 읽기 전용) 절대 사각형(1920×1080, 중심 원점, y 위): SelectPanel x -550~550·y -360~360, 카드 3장 y -154~224(Card1 x -480~-200 / Card2 -140~140 / Card3 200~480), 푸터 y -323~-267. DialogPanel x -550~550·y 75~415(NpcName 339~391, 대사 236~331, 결과 줄 174~226, 버튼 82~172). 전투 HUD: StageLabel y 440~464, MonsterHpBar 468~516, BattleSignals 260~440(x -450~450), 십자·공격 버튼 y -430~-130, PlayerHpBar·LevelExpHud y -508~-464. → 카드 팝업·대화창은 Stage 글자·HP 막대와 겹침 0(스크린샷 1에서 두 요소가 어둡게 위에 보임). 카드 팝업은 십자·공격 버튼 영역(y -430~-130)과 겹치며 어두운 덮개 아래(의도), 대화창(75~415)은 BattleSignals 영역과만 겹치는데 방에서는 표시 없음. `ui_lint`(모듈 호출) 오류 0, 경고 40(모두 L023, 동시에 뜨지 않는 세 화면 사이). 스크린샷 1·2·3·4에서 simplefantasy 한 테마 |
| V32 회차 1 회귀 | PASS(부분) | 핵심 경로 정상: Run 시작(이제 카드부터), 다음 Stage, 상점 안내→"다음", 보스, 실패 결과·"유지" 문구·EXP 유지, 성공 결과, 재도전·Stop 뒤 새 판. **F01**: 새 대결 쌍마다 `HUD feedback baseline … shown=false` 1회(seq=3·12·12·12), 직후 이전 판정 재표시 0. **F02**: 자연 키 입력(D→W)으로 저스트 회피 성공 → 복귀 구간 `IsHittableNow()=true`, 10타 모두 맞음(몬스터 HP -20, 타당 2 = ×2.2 내림), 플레이어 HP 100 유지. 같은 입력에서 판정 창을 못 맞춘 경우(7회 중 6회)는 접근·복귀 구간 막힘(HP 변화 0)도 확인. 입력 도구 지연(0.43~0.55초)이 창(0.5초 예고) 근처라 몬스터에 슬로우(0.9배, 시험 값)를 걸어 창을 넓혀 맞췄다. 회차 1 V07 중복 요청·V09 부활·V11b 격리·V13 일부(정지 팝업)는 이번에 재실행하지 않음 |
| V33 밸런스 자료 | 자료(판정 아님), 표본 부족 | 자연 키 입력 전투 1회를 끝까지: 머쉬맘 1마리, **방어 없이 W 공격만** 연타 → 44.6초, 받은 피해 96(HP 100→4, 몬스터 공격 9번 중 8번 적중), 처치 성공. 공격 한 번이 10타라 몬스터 HP 100에 W 10번이 필요하고, 이번에는 입력 도구 지연으로 약 25번 탭해서 44초가 걸렸다(사용자 손 입력은 더 빠를 것). 또 HP 4로 시작한 보스 전투는 3.3초 만에 패배. 방어(회피·가드·저스트)를 쓰는 자연 전투 표본은 입력 도구로 만들 수 없어 NOT_RUN. 참고: 방어 없는 한 전투는 거의 HP 전부(96)를 쓰고, 안식처 한 번이 최대 HP의 50%(+50)다 |
| V11a 빌드·로그 | PASS | 빌드 `LEA-`·`LWA`·Error 0. Play 콘솔 `LWA-`·`attempt to` 0. `LEA-`는 시험 도구 타이머 `LEA-3051` 2건뿐. 의도한 오류 주입의 `[RunManager] prepare error` Error 로그가 2회 있으나 모두 시험 훅의 결과 |

**결함:** 이번 회차에서 FAIL로 판정한 결함은 없다.

**사용자 확인 대상 — 관찰한 사실만(판정은 사용자):**
- **카드 문구:** 전투 "상대와 싸워 경험치를 얻습니다", 보물 "레드 메소를 얻습니다", 안식처 "잠시 쉬며 HP를 회복합니다"(스크린샷 1에서 카드 설명이 두 줄로 줄바꿈된다). 이름은 전투·보물·안식처.
- **아이콘 틴트(런타임 값):** 전투 #EF7C59(주황 빨강 칼), 보물 #DF9649(금빛 주황 상자), 안식처 #0A4AA7(파랑 포션, 스크린샷에는 안 나왔고 프로브로 카드 3 값을 읽음). 전투·보물 둘 다 스크린샷에서 칼·상자로 보였다.
- **NPC FlipX:** 서버 프로브로 `FlipX=false`. 스크린샷 2·3(해상도 약 600px)에서 NPC가 플레이어 쪽(왼쪽)을 보는 것으로 보이나 확신하기 어렵다. NPC 위치 x=3.00·y=1.00(BattlePos2 높이), 플레이어는 발이 y 0.58에 서 있어 NPC 발이 약 0.42 위지만 스크린샷에서는 바닥 위에 선 것으로 보인다.
- **죽은 몬스터가 승리 뒤 카드 팝업 배경에 남는지:** 남는다(프로브: SELECT 단계에서 몬스터 엔티티 유효·`IsDead` true, 암전 뒤 새 방에서 사라짐).
- **제품 코드의 오류 주입 훅 `_T.failNextPrepare`:** `RunManager.PrepareStage` 맨 위에 그대로 있다(기본 false, 켜는 호출이 없으면 동작 없음). 프로브로만 켤 수 있다.

**기타 관찰:**
- `Cards`(@Sync 카드 기록)는 카드를 고른 뒤에도 Run 종료 전까지 값이 남는다(화면은 SELECT 단계에서만 읽음, 동작 영향 없음).
- `SpawnNpc`는 호출 전에 `ClearNpc`를 부르지 않으면 이전 `_T.npc` 참조를 덮어쓴다. `PrepareStage`는 항상 `ClearNpc` 뒤에 부르므로 자연 경로에서는 안전하다(24회 생성 프로브에서는 매번 직접 `ClearNpc` 호출).
- 자연 전투에서 방어 없이 싸우면 거의 HP를 다 쓴다(V33). 안식처 50%가 그 절반이다. 사용자 V11에서 난이도를 본다.

**스크린샷(4/4, `<Maker 스크린샷 폴더>/파일명`):** ①`maker_play_20261130_160948_896.png` 카드 팝업(전투·보물·전투) ②`maker_play_20261130_161115_085.png` 보물 방 리나 대화(+48) ③`maker_play_20261130_161233_120.png` 안식처 방 밍밍부인 대화("HP +0 (100 / 100)", HP는 40으로 낮춘 뒤) ④`maker_play_20261130_161424_050.png` 실패 결과("레드 메소 85 — 사라짐").

**NOT_RUN:** V30 CSV 바이트 시험(도구 권한 거부, 제품 파일 수정 금지), V22 다른 사용자 위조, V33 방어를 쓰는 자연 전투 표본, 레벨업 토스트와 카드 팝업이 함께 보이는 Q21 겹침(스크린샷 상한), 실제 다중 접속·모바일, 결과 화면 "재도전" 버튼의 실제 마우스 클릭(시뮬 불발로 직접 호출 대체).

**reviewer가 알아야 할 근거의 한계:** 카드·HP·메소·몬스터 HP는 프로브로 맞춘 구간이 많다(위 방식 공개). 카드 선택·방 안 "다음"·상점 "다음"은 실제 클릭이다. 전환 중 암전 시각 확인과 입력 차단은 회차 1 근거를 따랐고 이번에는 로그(`roomselect` 차단, 상태 변화 0)로만 봤다.

### 2026-12-02 tester — 회차 2-1 QA (대상 [code] ee53b15)

범위: 회차 2-1 재확인만(전체 QA 아님). reviewer가 지적한 V34-F01(NPC 공중 부양)과 N04(오류 주입 훅 제거), 카드 설명 줄바꿈을 값과 확대 화면으로 다시 확인했다. 앞선 회차 2 QA의 "NPC가 바닥 위에 선 것으로 보인다"는 서술은 잘못이었고(reviewer 지적대로 NPC y 1.00, 바닥 0.58), 이번에는 값으로 판정한다.

**버전 확인:** HEAD `ee53b154dc2393b91cb2bc416553be0512b68025`, 트리 `71b5c1d02f472c3da138493eba0d9ec2367d6c04`(부모 fc81142). `git status --porcelain`은 시작·종료 모두 `.pipeline/20261129-stage4-run/run.md` 하나만 변경(제품 파일 변경 0). 새로고침 뒤 빌드·콘솔 오류 0: 콘솔 `LEA-`·`LWA-`·"NPC ground foothold" 검색 0건, 빌드 로그는 Info 수준 LIA 린트 항목만 있고 Error·Warning 없음.

| 항목 | 판정 | 근거 |
| --- | --- | --- |
| V34-F01 NPC 바닥 높이 | PASS | 서버 프로브(NPC 3종 각각 직접 뽑아 측정). 아래 표 참조. NPC y가 그 x의 발판 높이와 같고 플레이어 발(0.581)과 0.001 차이. 이전 1.00에서 0.58로 내려옴 |
| 대화창·HP 바 겹침 | PASS | 대화 패널(중앙 기준 y 75~415)이 Stage 라벨(440~464)·HP 바(468~516)와 겹치지 않음. 스크린샷 2·3에서 NPC와 대화창이 함께 보임 |
| 카드 3종 이름·설명·아이콘 | PASS | 전투 "상대와 싸워 / 경험치를 얻습니다", 보물 "레드 메소를 / 얻습니다", 안식처 "잠시 쉬며 / HP를 회복합니다". 줄바꿈이 단어 사이에서만 일어나고 화면에 글자 그대로의 역슬래시 n 없음(스크린샷 1 확대). 틴트 #EF7C59·#DF9649·#0A4AA7, 안식처 아이콘은 파란 포션 |
| RoomCardData UseService 0 | PASS | 클라이언트에서 카드 이름·설명·아이콘이 모두 표시됨(`BreakLines`가 CSV의 역슬래시 n을 실제 개행으로 바꿈) |
| failNextPrepare 제거(N04) | PASS | RootDesk 전체 Grep 0건 |
| 카드 실제 마우스 클릭 → 방 → "다음" | PASS | 시뮬 마우스로 카드 클릭 → 보물 방 진입 → "다음" 클릭 → Stage 2 SELECT(`phase=SELECT st=2 cards=battle,treasure,rest`, 레드 메소 48 유지). 콘솔 오류 0 |
| 발판 없는 경로 | 부분 PASS / NOT_RUN | 아래 설명 |

**V34-F01 NPC별 측정(서버 프로브, 실행 시각 14:18~14:20):**

| NPC | npc x | npc y | 그 x의 발판 높이 | 플레이어 발 y | FlipX | SpriteRUID |
| --- | --- | --- | --- | --- | --- | --- |
| 리나 | 3.000 | 0.5800 | 0.58000004 | 0.5810 | false | b8c2435f… |
| 마야 | 3.000 | 0.5800 | 0.58000004 | 0.5810 | false | 166c21f1… |
| 밍밍부인 | 3.000 | 0.5800 | 0.58000004 | 0.5810 | false | c35aa5c9… |

- 확대 화면(8배 최근접 확대): 밍밍부인과 리나 모두 옷자락 아래가 풀밭 윗선에 닿아 바닥에 선 모습이다. 두 NPC 모두 플레이어 쪽(왼쪽·정면)을 향한 것으로 보인다. 마야는 값은 위 표대로 측정했으나 내 스크린샷에는 담지 못했다(스크린샷 4장 상한에서 밍밍부인만 계속 나옴) — 마야 화면 확인은 NOT_RUN.
- **리나·마야는 자연 추첨이 아니라 프로브로 골랐다.** Play 안에서 `_RunCatalog.npcs` 가중치를 일시적으로 바꿨다(리나만 1, 마야만 5 등). `npcTotal`이 3으로 남아 있어 가중치를 0으로 둔 항목은 마지막 행(밍밍부인)으로 떨어지는 부작용이 있었다. 끝에 모든 가중치를 1로 되돌렸고 Play 종료로 어차피 폐기된다. 제품 파일 변경 없음.

**발판 없는 경로(항목 5):**
- `GetGroundY(map, x, 1.0)` 직접 프로브: x=3.0 → 0.58000004, x=30 → nil, x=-30 → nil. 즉 발판이 없는 x에서 nil을 돌려준다.
- 코드 읽기(`RunManager.mlua`): nil이면 `SpawnNpc`가 `log_warning("[RunManager] NPC ground foothold not found ...")` 후 `false`를 돌려주고 `PrepareStage` 실패 → `AbortRun`으로 이어진다.
- NOT_RUN: 실제 방 진입에서 `SpawnNpc`가 false가 되어 Run이 중단되는 전체 흐름. 제품 파일을 바꾸지 않고는 NPC 생성 x를 발판 밖으로 옮길 수 없고, Play 중 값 조작으로 흉내 내면 그것이 원래 경로의 증거가 되지 못해 하지 않았다. 경고 로그 "NPC ground foothold" 검색은 0건(자연 경로에서 실패가 한 번도 없었다는 뜻).

**결함:** 이번 재확인에서 FAIL로 판정한 결함은 없다.

**관찰한 사실(판정은 사용자):**
- NPC 방향: `FlipX=false` 3종 모두. 확대 화면에서 플레이어 쪽을 향하는 것으로 보인다(보물 방 밍밍부인·리나).
- 안식처 카드 아이콘: 파란 포션(스크린샷 1).
- 레벨업 토스트와 카드 팝업이 함께 보이는 장면은 확인하지 못했다(NOT_RUN: 스크린샷 상한과 자연 레벨업 표본 없음).
- 대화창 상단과 NPC 머리 사이 간격이 이전(NPC y 1.00)보다 넓어졌는지는 비교 화면이 없어 판정하지 않았다.

**스크린샷(4/4, `<Maker 스크린샷 폴더>/파일명`):** ①`maker_play_20261202_141759_834.png` 카드 팝업(전투·보물·안식처) ②`maker_play_20261202_141832_726.png` 보물 방 밍밍부인 ③`maker_play_20261202_141854_104.png` 보물 방 리나(프로브로 지정) ④`maker_play_20261202_141912_500.png` 밍밍부인 재등장(마야를 노렸으나 밍밍부인으로 나온 낭비 컷).

**Maker 상태:** Play 종료(Stop), `maker_get_current_map` = map01·edit 모드 확인. 종료 뒤 `git status --porcelain`도 run.md 하나(Maker가 맵·모델을 다시 저장하지 않음).

**NOT_RUN 요약:** 마야 화면 확인, 발판 없는 경로의 실제 Run 중단 흐름, 레벨업 토스트+카드 팝업 겹침.

**추가 확인 — 새 Play마다 무작위 순서가 달라지는지(V20-F01 후보, R14·R16, 대상 [code] ee53b15):**
- 버전: HEAD ee53b154…, 트리 71b5c1d0…, 미커밋은 run.md와 이 WorkRecord뿐.
- 방법: 매번 완전히 Stop한 뒤 새 Play. 같은 순서로 (1) 시작 직후 서버에서 `RunPhase`·`StageNo`·`Cards` 읽기 (2) 정상 선택 함수 `OnClickCard(2)`(보물 카드 클릭 핸들러와 같은 함수) 호출 (3) `RoomKind`·`RoomNpcName`·`RoomResult` 읽기. 난수 호출·가중치 조작·카드 강제는 하지 않았다. 스크린샷 0장.

| Play | Stage 1 카드 | 보물 금액 | NPC |
| --- | --- | --- | --- |
| 1 (14:25) | 전투·보물·전투 | +48 | 마야 |
| 2 (14:26) | 전투·보물·전투 | +48 | 마야 |
| 3 (14:26) | 전투·보물·전투 | +48 | 마야 |

- 결과: 세 번 모두 카드 3장·보물 금액·NPC가 같다. 추가 Play는 하지 않았다(세 번 완전히 같아 더 볼 필요가 없다고 판단).
- 참고: 앞선 기록(11-30 tester 전투·보물·전투 +48)도 같은 값이라 이번 3번과 일치한다. 이번 기록에는 전투나 몬스터 공격이 끼기 전(Play 시작 직후) 값이므로, 전투 중 `MonsterAttackComponent`의 `math.random` 소비가 순서를 바꾼 요인은 아니다.
- 흐리는 요인: Maker Play가 매번 같은 시드로 Lua를 시작하는 것일 수 있다(Maker 시드 방식은 확인하지 못했다). 공개 월드·실제 서버에서의 순서는 NOT_RUN. 코드에 시드 설정이 없다는 점(RunCatalog `math.random` 299·318·337·343·357행)은 reviewer 기록과 같다.
- 판정: 매번 같음 → V20-F01 FAIL(R14·R16·R19 기대 "Play를 새로 시작할 때마다 카드·보물·NPC가 달라질 수 있음"에 못 미침).
- Maker 상태: Stop, map01·edit 확인. 콘솔 `LEA-` 0건.

### 2026-12-02 tester — 회차 2-2 QA (대상 [code] 149a1c1)

범위: V20-F01 난수 교체(RunCatalog 5곳·MonsterAttackComponent 2곳)와 그 영향만. 스크린샷 1/2장.

**버전·빌드:** HEAD `149a1c186d31ab055242747df7ec88dcc98fad05`, 트리 `973f586829414d5ea366228a7f19d17c9a2879d8`, 부모 ee53b15. 시작·종료 모두 `git status --porcelain`은 `.pipeline/20261129-stage4-run/run.md` 하나(제품 파일 변경 0). `git diff --stat ee53b15 149a1c1`의 제품 파일은 RunCatalog.mlua·MonsterAttackComponent.mlua 둘. refresh 뒤 빌드 로그 Error 0. RootDesk `math.random` Grep 0건, `_UtilLogic:RandomDouble`·`RandomIntegerRange`는 RunCatalog 299·318·337·343·357행, MonsterAttackComponent 82·106행. `.d.mlua` 확인: `RandomDouble` 0 이상 1 미만, `RandomIntegerRange` 양 끝 포함.

| 항목 | 판정 | 근거 |
| --- | --- | --- |
| 1 버전·빌드·math.random 0건 | PASS | 위와 같음 |
| 2 V20-F01 새 Play마다 달라짐 | PASS | 아래 표 |
| 3 같은 Play 안의 규칙 | PASS | 아래 |
| 4 전투 회귀(패턴 선택·무작위 칸) | PASS (Play 간 special.random 칸 비교는 일부만) | 아래 |
| 5 승리 → 결과 → 다음 Stage | PASS (실제 마우스 클릭은 불발, 직접 호출로 대체) | 아래 |

**2. 새 Play 비교(같은 조작: Play 직후 서버에서 `RunPhase`·`StageNo`·`Cards` 읽기 → 정상 선택 함수로 보물 카드 선택 → `RoomKind`·`RoomNpcName`·`RoomResult` 읽기. 난수 호출·카드 강제·가중치 조작 없음)**

| Play | Stage 1 카드 | 보물 | NPC |
| --- | --- | --- | --- |
| A (14:34) | 안식처·보물·전투 | +33 | 마야 |
| B (14:35) | 안식처·보물·안식처 | +54 | 리나 |
| C (14:35) | 보물·전투·전투 | +60 | 밍밍부인 |
| D (14:36) | 안식처·보물·보물 | +32 | 리나 |
| E (14:38) | 안식처·보물·전투 | (전투 카드를 골라 미측정) | - |
| F (14:39) | 안식처·안식처·전투 | (전투 카드를 골라 미측정) | - |
| G (14:40) | 안식처·안식처·전투 | (전투 카드를 골라 미측정) | - |

- 보물을 고른 A~D 네 번은 카드·금액·NPC 조합이 모두 다르다. 수정 전 ee53b15의 세 번(전부 전투·보물·전투 +48 마야)과 대비된다.
- E는 A와 Stage 1 카드가 같고, G는 F와 같다(보물·NPC 값은 이 두 쌍 모두 비교하지 못했다). 16가지 정도 조합 중 우연으로 겹칠 수 있는 정도이며, 같은 카드 위의 전투 패턴 순서는 F와 G에서 서로 달랐다(아래). 시드가 반복된다는 근거는 아니다.

**3. 같은 Play 안 규칙(Play C의 Stage 1 보물 방에서 프로브; 반복 호출은 로그가 늦게 나와 한 번에 30~40회로 나누고 실제 횟수를 적음)**
- `DrawCards` 30회: 모두 3장, 같은 종류 최대 2장(위반 0), 종류별 전투 29·보물 26·안식처 35장, 서로 다른 조합 16가지.
- `RollTreasure` 40회: 최소 32·최대 60, 범위 밖·비정수 0, 평균 47.5.
- `PickNpc` 40회: 밍밍부인 8·리나 16·마야 16, 그 밖 0.
- 같은 Stage 재열람: `BeginSelect(1)`을 두 번 호출해도 카드가 `treasure,battle,battle`로 같고 새 "Run cards drawn" 로그 없음(캐시 사용). 이 호출은 프로브로 상태를 연 것이다.

**4. 전투 회귀(새 Play 3번: D·E·F·G, 서버 타이머 프로브로 `_T.snapshot`을 읽어 예고 패턴 기록, 공격 입력은 키보드 W)**
- CSV 가중치: parry.left 4·parry.right 4·parry.any 5·special.random 3·parry.guard 4.
- 예고 패턴 순서(Play별 첫 번째 몬스터 기준):

| Play | 예고 패턴 순서(special.random은 목표 칸) |
| --- | --- |
| D(Stage 3) | any, guard, any, right, guard, right, left, right |
| E | right, guard / (Stage 2) guard, any, left, guard |
| F | left, special(2), left, any, right, any, special(1), right, right |
| G | right, guard, special(1), left, guard |

- Play 사이 순서가 달랐다(같은 카드의 F·G도 다름). 모든 패턴이 CSV 5종 안이다.
- 영역 칸과 응답 방향이 CSV와 맞다: right 영역 `110`, left `011`, guard `111`, any(NEAREST)는 플레이어에 가장 가까운 칸 `010`(목표 2). special.random(RANDOM)은 목표 칸 2·1·1로 모두 1~3 안의 유효한 칸이고, 영역이 그 칸 하나만 켰다(`010`·`100`).
- 총 예고 28회(D 8·E 6·F 9·G 5) 중 special.random 3회(약 11%, 기대 15%)로 관찰 수가 적어 비율을 판정할 수 없다.
- 미확인: special.random의 목표 칸 순서가 Play 사이에 다른지는 F(2,1)와 G(1)만 있어 앞 칸 수가 겹쳐 단정하지 못한다(NOT_RUN). 3 칸 균등 분포 검증도 표본 부족으로 NOT_RUN.
- Play F·G는 공격 입력 없이 대기(Z 키)로 예고를 더 모았다. 플레이어는 죽지 않았다(HP 확인은 안 함).

**5. 승패까지**
- Play D: Stage 3 전투를 W 입력으로 승리(몬스터 HP 90→0, 스크린샷에 "승리·상대 머쉬맘·획득 EXP 120·Lv.1→Lv.2 레벨 업"). 결과 팝업 "다음 Stage"의 실제 마우스 클릭은 두 번 시도해도 불발(Maker 마우스 시뮬 한계로 기록, `BattleResult advance requested` 로그 0). `_UIPopup:OnClickResult()` 직접 호출(클릭 핸들러와 같은 함수)로 Stage 4(`phase=SHOP`)에 도착했다. 플레이어 HP는 화면 하단 "4 / 100"으로 낮았다(프로브로 줄이지 않았다).
- Play E: Stage 1·2 전투를 연속 승리, 같은 호출로 다음 Stage 카드 선택(안식처·전투·전투, 안식처·보물·안식처)에 도착. 오류 없음.
- 패배는 진행하지 않았다(NOT_RUN).

**오류·로그:** 콘솔 `LWA-` 0건, `attempt to` 0건. `LEA-3051 MemoryLeak`이 한 건(14:38:22, 내가 Play D에서 만든 'MakerScript' 5행 타이머가 Stop 때 남은 것) — 시험 프로브가 만든 것이며 제품 코드와 무관하다. 제품 코드의 LEA 0건.

**기록 메모:** 위 프로브는 모두 서버·클라이언트 `maker_execute_script`로 값을 읽고 정상 선택 함수(`OnClickCard`·`OnClickNext`·`OnClickResult`)를 직접 호출했다. 스크린샷 1장: `<Maker 스크린샷 폴더>/maker_play_20261202_143737_568.png`(Play D 승리 결과 팝업).

**NOT_RUN:** special.random 목표 칸의 Play 간 비교 완결, 3칸 분포 검증, 패배 흐름, 결과 팝업 "다음 Stage"의 실제 마우스 클릭, 공개 월드·실제 서버의 난수 시드, 레벨업 토스트와 카드 팝업 겹침.

### 2026-12-04 tester — 회차 3 QA (대상 [code] c8d0dcd)

대상 HEAD `c8d0dcd12ccad654ad4c0e2031fc06b4196d8c27`, 트리 `7c4a44483413876d262002c7cb948399cd558c42`, 부모 1986cdb. Plan 회차 3의 V35~V48·V11a를 시험했다. 2026-12-02 20:24 첫 시도는 한도로 끊겨 기록하지 않았고, 2026-12-04 사용자 결정으로 map01.map·ui를 커밋 버전으로 되돌린 뒤 처음부터 다시 시험했다.

**시작 확인:** `git status --porcelain`은 run.md·skills-lock.json(범위 밖, SHA-256 앞 16자 2cece13effeab717)뿐. map01.map SHA-256 `bbcb76fd…8236`(메인 값과 같음). refresh 뒤 빌드 Error·LWA 0. 첫 Play에서 발판 수 13, `GetGroundY(map,3.0,1.0)` = 0.58000004. Stop 뒤 map01.map SHA 그대로(시험 내내 Play마다 Stop 뒤 재확인, 종료 때도 같음).

**입력 방식(중요):** 이번 Maker 세션에서 `maker_mouse_input`이 한 번도 게임에 전달되지 않았다(카드 클릭 4번 시도·결과 팝업 버튼 1번, 이동→대기→이동→클릭 방식과 천천히 움직이는 방식 모두). 키보드(W·S·방향 입력)는 정상이었다. 그래서 카드·"다음"·결과 "다음 Stage"·구매·나가기·재도전은 **버튼 클릭 핸들러와 같은 함수를 클라이언트에서 직접 호출**했다(`OnClickCard`·`OnClickNext`·`_UIPopup:OnClickResult`·`OnClickBuy`·`OnClickLeave`·`OnClickRetry`). 실제 마우스 클릭 시험(V36 "실제 마우스 클릭", 연타)은 NOT_RUN이다. 공격 W·방어 S는 실제 키 입력이다.

| 기준 | 판정 | 근거(요약) |
| --- | --- | --- |
| V11a 빌드·콘솔 | PASS | 빌드 Error·LWA 0. 콘솔 LEA-·LWA-·`attempt to` 0건. 승인 Play 8번 |
| V35 상점 표시·NPC | PASS(주의 관찰 있음) | 아래 |
| V36 구매·거부 | PASS(실제 마우스는 NOT_RUN) | 아래 |
| V37 위조 | PASS(다른 사용자 NOT_RUN) | 잘못된 토큰·없는 상품·지난 구매 번호 거부, 값 변화 0 |
| V38 효과 | PASS(저스트 뒤 여유 NOT_RUN) | 아래 |
| V39 소멸 | PASS | 아래 |
| V40 전투 지급 | PASS | 아래. 승리 팝업 구분선 겹침 관찰 있음(아래) |
| V41 보물 무작위 | PASS | 아래 |
| V42 흐름·차단 | PASS | 사고 나가기·안 사고 나가기·전환 직전 구매 거부 |
| V43 데이터 오류 | NOT_RUN | 제품 표를 임시로 바꿔야 해서(지시) |
| V44 배치·테마 | PASS(사실 기록) | 스크린샷 1장 |
| V45 재도전·NPC | PASS(T10 재현 NOT_RUN) | 재도전은 정상 동작, T10 준비 실패는 재현 못 함 |
| V46 회귀 | 부분 | 자연 플레이에서 문제 없음. F01·F02 전용 시험 NOT_RUN |
| V47 소리 | PASS | `[VRF] sfx` 로그 |
| V48 결과 빈 칸 | NOT_RUN | 스크린샷 4장을 다른 화면에 써서 결과 화면은 찍지 못함 |

**자연 플레이 흐름(Play 1, 프로브 없이 전투·상점·보스 끝까지):** Stage 1 전투 승리(+20) → Stage 2 전투(+20, 합 40) → Stage 3 보물 방 `최대 HP +10 (62 / 110)` → Stage 4 상점(마야) → 포션 구매(40→0, HP 62→92/110) → Stage 5 중간보스 승리(+40) → Stage 6 안식처 → Stage 7·8 보물(+34·+50, 합 124) → Stage 9 상점(마야) → 포션·검 구매 → Stage 10 최종보스 승리 → 결과 SUCCESS. 카드·방 이동·구매 등 버튼은 위 직접 호출, 전투는 실제 W·S 입력, 점검은 서버 값 읽기. 10 Stage 완주 시간 약 289초(`clock=289.366`).

**V35 상점 표시·NPC:** Stage 4·9 모두 SHOP, `ShopNext`는 Stage 4 "다음 상대: 중간보스 머쉬맘", Stage 9 "다음 상대: 최종보스 머쉬맘". 대사 두 줄 = RoomLineData `shop` 행. 구매 횟수 문자열 `red_potion=0,iron_sword=0,wooden_shield=0`. 떠나면 NPC 이름 빈 값(0명), 구매 횟수 0으로 초기화(STAGE 한도). 상점 화면(스크린샷 1장): 왼쪽 열 NPC 마야·대사·레드 메소 40·HP 62/110·다음 상대·"다음 보스로" 버튼, 오른쪽 3줄 상품(빨간 포션 40·낡은 철검 80·나무 방패 60, 메소가 모자라는 두 줄은 "메소 부족"으로 잠김, 포션은 "구매" 가능). 패널이 위쪽 HUD·플레이어·NPC·아래 공격 버튼과 겹치지 않았다. NPC 분포(서버 `PickNpc` 400회, 100회씩 4번): 마야 132·리나 135·밍밍부인 133(1:1:1, 그 밖 0). **새 Play 5번(A·C·D·E + 기능 시험) 상점 NPC:** A 마야(Stage 4)·마야(Stage 9), C 마야, D 리나, E 리나. Stage 1 카드·보물은 Play마다 달랐다(아래). **관찰(판정 아님):** 상점 NPC가 마야로 나온 횟수가 coder 기록(리나·마야·마야·마야)까지 합쳐 11번 중 7번이다. 서버 400회 분포는 균등하므로 우연일 수 있다. 표본이 작아 판정하지 않고 사용자 V11에서 더 보는 편이 낫다. 밍밍부인은 상점에서 한 번도 안 나왔다(방 NPC로는 나옴).

**V36·V37 구매·거부(서버 `[VRF] Shop buy` 로그):**
- 포션 구매 Stage 4: 메소 40→0, HP 62→92/110, 구매음 1줄. 같은 클릭 3번 연달아(클라이언트 직접 호출) 요청 1번만 서버에 도달, 구매 1번.
- 거부(모두 값 변화 0): 메소 0에서 검 `reason=meso`, 잘못된 토큰 `token`, 없는 상품 `item`, 같은 구매 번호 `duplicate`, 방패 메소 부족 `meso`, HP 가득 포션(Stage 9, 83→110 뒤 두 번째) `hpfull`(메소 84 유지), 검 두 번째 `limit`(메소 4 유지), 방패 두 번째 `limit`(메소 16 유지), 전환 직전(나가기 직후) 구매 `phase`(FADEOUT, 메소 70 유지).
- 포션 +30 상한: HP 83→110(113이 아니라 상한 110). 검 84→4, 방패 76→16 차감 1번씩.
- 잔액이 정확히 같은 때·1 부족한 때 경계, 포션 세 번째 한도, 다음 상점의 포션 한도 초기화는 시험하지 않았다(NOT_RUN. 포션 한도는 coder 기록이 있음).
- **관찰(결함 아님, 시험 오염):** 내가 Stage 4에서 위조 프로브로 구매 번호 50~52를 서버에 보내 서버의 "마지막 구매 번호"가 52가 됐고, 같은 판 Stage 9에서 클라이언트의 정상 구매(번호 3~6)가 `duplicate`로 4번 거부됐다. 서버는 구매 번호를 상점·Stage를 넘어 판 안에서 유지하고, 새 판(재도전·새 Play)은 둘 다 1부터 다시 시작한다(재도전 뒤 첫 구매 번호 1 확인). 정상 사용에서는 클라이언트 번호가 계속 커져 문제가 없다고 본다. 같은 Play에서는 더 큰 번호(100~)로 직접 호출해 시험을 이어 갔다.

**V38 효과(실제 입력과 로그):** 검 구매 뒤 Stage 10 공격 `CombatCore manual cast count=13 hitBonus=3`(전에는 모두 `count=10 hitBonus=0`). 방패 구매 뒤 Stage 5 중간보스 피격 `PlayerHealth damage raw=12.0 kind=HIT rate=1 taken=0.75 final=9`(3번). 방패 가드(S 입력) `kind=GUARD rate=0.4 taken=0.75 final=3`(2번). 방패 없음 가드 `final=4`, 방어 성공 `kind=PARRY final=0`도 실제 입력으로 나왔다. 최대 HP +10은 자연 보물에서 `최대 HP +10 (62 / 110)`로 현재 HP도 +10. 저스트·패링 뒤 전부 맞는 시간 여유(13타)는 정밀한 저스트 입력 타이밍을 만들 수 없어 NOT_RUN(자료 없음).

**V39 소멸:** 승리 종료(Play 1): `phase=RESULT resKind=SUCCESS`, 레드 메소 0(결과에 4 표시), 타수 0·받는 피해 1·최대 HP 100(HP 74/100)·구매 기록 비어 있음. 실패 종료(Play C: 방패 구매 후 Stage 5에서 대기하다 사망): `FAILURE`, 메소 0(결과 16), 받는 피해 1, 구매 기록 0. 재도전: 새 `runId …-2`, HP 100/100, 모든 보정 0, 구매 기록 비어 있음. 중단: `AbortRun("qa-probe")` **프로브**로 타수 3·피해 비율 0.75·최대 HP +10·메소 55를 직접 넣은 뒤 호출 → `IDLE`, HP 100/100·타수 0·피해 1·최대 HP 보정 0·메소 0(프로브로 값을 넣은 시험). 안식처 회복량: 최대 HP 110일 때 `before=28 gained=55 after=83 max=110`(바뀐 최대 HP의 50%). 최대 HP 보정 뒤 죽고 부활하는 순서는 보정이 있는 채 사망하는 장면을 만들지 못해 NOT_RUN.

**V40 전투 지급:** 일반 전투 승리 +20(2번, 합 20→40), 중간보스 +40(0→40), 최종보스 0(메소 4 유지, 지급 로그 없음), 패배 지급 없음(Play C 실패에서 메소 16 유지 후 결과로). 승리 팝업(스크린샷 1장) 줄: "승리 / 상대 머쉬맘 / 획득 EXP 120 / 레드 메소 +20 / Lv.1 (EXP 0) → Lv.2 (EXP 20) / 레벨 업!" 6줄. **관찰:** 팝업 안 구분선이 마지막 줄 "레벨 업!"의 윗부분을 가로지른다(확대 4배 화면). 글자는 읽히지만 구분선과 겹쳐 보인다. 사용자 V11 확인 대상(Plan의 "승리 팝업 6줄 글자 겹침"). 결과 다시 열기 지급 중복은 시험하지 않았다(NOT_RUN, coder 기록 참고).

**V41 보물 무작위:** 한 Play 안 800회(서버 `RollTreasure`, 100회씩 8번 중 7번 기록 + 첫 100회, 합 800): RED_MESO 587(73.4%)·HIT_COUNT 109(13.6%)·MAX_HP 104(13.0%), 레드 메소 최소 30·최대 60·범위 밖 0, 세 종류 모두 나옴(기대 75·12.5·12.5). 새 Play 비교(Stage 1 카드·자연 보물): A 보물·보물·전투, C 보물·전투·전투(첫 보물 +37), D 전투·전투·안식처, E 전투·보물·전투(재도전 뒤 한 번 더 전투·전투·보물) — Play마다 달랐다. 자연 보물 결과: 최대 HP +10 2번(Play A Stage 3, Play D Stage 2 추정), 레드 메소 +34·+50·+37·+39·+37, 타수 +1은 자연 Play에서 안 나옴(확률). 결과 줄 = 실제 적용(`최대 HP +10 (62 / 110)` = HP 52→62, 최대 100→110). 난수 호출은 서버 값 읽기·분포 프로브뿐이고 가중치·카드 강제는 하지 않았다. 같은 Stage 1 카드 조합이 연속 Play(13:00 기능 시험과 재도전 뒤)에서 한 번 겹친 적은 있으나(battle,battle,treasure) 전체 조합은 Play마다 달랐다.

**V45 재도전·NPC:** NPC는 상점·방마다 1명, 떠나면 0명(`npc=[]`). T10 준비 실패(재도전 준비 실패) 재현 방법이 없어 NOT_RUN(소스 대조는 coder 기록 참고).

**V47 소리(로그):** 구매 성공마다 `[VRF] sfx kind=shop ruid=…`가 정확히 1줄(포션 8206315f, 검 c638b287, 방패 c638b287 순). 거부·중복·전환 직전 거부·연타 중복에는 0줄. 보물 강화음: 최대 HP +10 보물 방에서 `sfx kind=treasure ruid=c638b287`가 ROOM 시작 직후 1줄, 레드 메소 보물 방에는 `sound=없음`·sfx 0줄. 실제 소리는 사용자 V11.

**V44·V48 화면:** 스크린샷은 4장 모두 사용했다(카드 선택 화면 위치 확인·전투 중(낭비)·승리 팝업·상점). 결과 화면 "메소 —·아이템 —" 줄과 Stage 9 상점 화면은 찍지 못해 NOT_RUN. 상점은 위 V35 항목의 사실만 기록.

**NOT_RUN:** 실제 마우스 클릭 전부(구매 연타·카드·결과·나가기), V38 저스트 뒤 전부 맞는 시간 여유, V37 다른 사용자, V43 데이터 오류(제품 표를 바꿔야 함), T15, 회차 1 F01·F02 전용 시험, 최대 HP 보정 뒤 사망·부활 순서, 결과 다시 열기 지급 중복, 결과 화면 빈 칸 화면 확인, 상점 Stage 9 화면, 포션 세 번째·다음 상점 한도, 잔액 경계(=/−1), 레벨업 토스트와 카드 팝업 동시, 다중 접속·모바일, 실제 소리 듣기.

**사용자 V11 확인 관찰:** 상점 배치·아이콘 선명도(스크린샷에서 빨간 포션·낡은 철검·나무 방패가 보임), 승리 팝업 구분선과 "레벨 업!" 겹침, 상점 NPC가 마야에 치우쳐 보이는 점, 가격·난이도.

**밸런스 자료(자연 플레이 1회, 보호장구 없이 W 위주, 방어 가끔):** Stage 1 승리 후 HP 76/100, Stage 3 직전 HP 52/100, 중간보스 전 HP 92/110, 중간보스 승리 때 HP 28/110(방어 거의 못 함), 최종보스 승리 HP 74/110. 레드 메소: Stage 4 도착 40, Stage 9 도착 124(보물 +34·+50이 컸음), Play C는 Stage 4 도착 76, D는 37, E는 70. 상점 비용 대비 Stage 4에서 방패(60)·검(80) 둘 다는 못 사고(40~76 보유), Stage 9에서 124면 검+포션이 가능했다. 3 Stage 전투 3회 모두 자연 입력은 W 위주여서 사람 플레이의 난이도 근거로는 약하다.

**git·Maker:** 종료 시 HEAD c8d0dcd, `git status --porcelain` run.md·skills-lock.json(앞 16자 2cece13effeab717 그대로), map01.map SHA-256 `bbcb76fd…8236` 그대로. Maker 마지막 상태 Stop·map01 edit. 스크린샷 4/4: `<Maker 스크린샷 폴더>/maker_play_20261204_130156_705.png`(카드 선택), `maker_play_20261204_130236_876.png`(전투 중), `maker_play_20261204_130248_055.png`(승리 팝업), `maker_play_20261204_130346_283.png`(상점 Stage 4).

**reviewer가 알아야 할 근거의 한계:** 모든 버튼 동작은 직접 호출이라 화면 버튼·잠금 글자와 서버 요청의 연결(클릭 영역)은 이번에 확인하지 못했다. 보물·상점 NPC·카드는 새 Play 3~5번의 표본이라 분포 판정은 서버 프로브 분포(400·800회)로 했다.

### 2026-12-04 tester — 회차 3-1 QA (대상 [code] 6fe910b)

대상 HEAD `6fe910b7dbe75a5c1e9a555d2671b97cb50baf72`, 트리 `d18f1166941c0187b3182f77af0de5129b6215ec`, 부모 c8d0dcd. 바뀐 제품 파일 `ui/PopupGroup.ui`·`RunScreenController.mlua` 2개(`git diff --stat`). 시작·끝 `git status --porcelain`은 run.md·skills-lock.json뿐, map01.map SHA-256 `bbcb76fd…8236` 그대로(Play 1회 Stop 뒤 재확인 포함). refresh 뒤 빌드 Error·LWA 0. Maker 마지막 Stop·map01 edit. 마우스는 이번에는 시도하지 않고 직접 호출로 대신했다(`OnClickCard`·`OnClickNext`·`_UIPopup:OnClickResult`·`OnClickBuy`·`OnClickLeave`·`OnClickRetry`).

| 항목 | 판정 | 근거 |
| --- | --- | --- |
| 1 V40-F01 승리 팝업 6줄·4줄 | PASS(4줄은 프로브 팝업) | 아래 |
| 2 정지 팝업(`Open`) | 캡처 NOT_RUN, 값으로는 사용자 확인 사항 | 아래 |
| 3 V44 `ui_lint` | PASS | 오류 0 |
| 4 V48 결과 빈 칸 | PASS | 실패 결과 화면 캡처 |
| 5 V43 검증 함수 프로브 | PASS(파일 바이트 NOT_RUN) | 잘못된 행 12종 nil·경고 |
| 6 V38 13타 피해 | PASS | 아래 |
| 7 회귀 | PASS | 승리 "다음 Stage"·결과 화면·재도전 정상 |

**1. V40-F01:** 자연 전투 승리로 뜬 팝업(Stage 1, 새 Play, 레벨 업 있음, 4배 확대): "승리 / 상대 머쉬맘 / 획득 EXP 120 / 레드 메소 +20 / Lv.1 (EXP 0) → Lv.2 (EXP 20) / 레벨 업!" 6줄이 모두 읽히고, 구분선은 "레벨 업!" 줄 아래에 간격을 두고 지나가며 그 아래에 "다음 Stage" 버튼이 있다. 글자·구분선·버튼 겹침 없음. 이전 c8d0dcd에서는 구분선이 "레벨 업!" 윗부분을 가로질렀다(회차 3 QA 기록). 4줄: 실제 `PlayerLevelComponent:ShowBattleResult("probe4b","VICTORY","머쉬맘",120,2,20,2,140,"다음 Stage",0)` 경로의 프로브 팝업(자동 닫힘을 막기 위해 `_UIPopup._T.resultOpenedAt`을 미룸. 제품 파일 변경 없음)을 Stage 5 전투 중에 열어 4배 확대로 봤다: "승리 / 상대 머쉬맘 / 획득 EXP 120 / Lv.2 (EXP 20) → Lv.2 (EXP 140)" 4줄이 구분선 위에 있고 겹침 없음. 4줄에서는 글자가 위 여백(첫 줄 위)이 줄 한 개쯤 남는 모양이다. 카드 선택 화면이 덮은 컷은 쓰지 않았다(전투·STAGE 단계에서 열어 `Visible=false` 불필요). **관찰:** 6줄 팝업의 위쪽이 화면 위 몬스터 HP 바 아래쪽 일부를 가린다(캡처에서 HP 바 글자가 팝업 위로 일부 겹침). 사용자 확인 대상.

**2. 정지 팝업:** `_UIPopup:Open`을 두 번 호출했으나 서버 정지 요청이 거부되어(`CombatPause popup closed session=1·2`, 마커 프로브 호출) 팝업이 열리지 않았다. 대신 `message.Text`·`popupGroup.Enable`을 직접 바꿔 보이려 했으나, 그 사이 플레이어가 전투 중 사망해 같은 화면에 결과 화면이 떠서 캡처가 정지 팝업 확인에는 쓸 수 없는 컷이 됐다(스크린샷 4장 상한 도달). 값으로 확인한 배치(클라이언트 `UITransformComponent`): `PopupPanel` 981×550, `PopupMessage` 중심 y 91.5·높이 320, `deco_line` y -83, `PopupBtnOK`/`PopupBtnCancel` y -172(x ∓216, 408×116) — 커밋된 .ui 값과 같다. 글자 2줄이면 글자 높이가 약 107이라 글자 아래(y 약 38)에서 구분선(-83)까지 약 120px 비고, 글자 위에도 약 130px 비는 모양이 될 것이다(계산, 실제 화면은 NOT_RUN). 결함이 아니라 사용자 확인 사항(정지 팝업의 모양)으로 본다. 겹침이 생기는 구조는 아니다(2줄은 더 높은 6줄 범위 안에 든다).

**3. V44 `ui_lint`:** 작업 트리(=커밋) 파일을 UIBuilder로 읽어 임시 경로(작업 폴더 밖)에 써서 `lintUiFile`을 독립 실행했다. `PopupGroup.ui` 오류 0·경고 2(L008 구분선·PopupBack 빈 RUID, 이전부터). `RunGroup.ui` 오류 0·경고 108(모두 L023, 서로 다른 화면 사이 글자 상자 겹침)·info 6. 프로젝트 파일 변경 없음.

**4. V48:** 실패 결과 화면 캡처(`<Maker 스크린샷 폴더>/maker_play_20261204_133225_773.png`): "Run 실패 / 도달 Stage 5/10 / 처치 기록: 머쉬맘 ×1 / 이번 판 획득 EXP 합계 120 (120) / 레드 메소 36 — 사라짐 / 메소 — … 아이템 — / 그 판에서 얻은 EXP는 유지됩니다 / 이번 판 한정 요소(…)는 사라졌습니다 / 재도전". "메소 —"·"아이템 —" 줄이 숫자 없이 보이고 기존 줄과 겹치지 않는다. 이 컷에는 내가 강제로 켠 정지 팝업의 흐린 글자·버튼이 결과 화면 뒤로 비친다(시험 설정 때문, 제품 결함 아님).

**5. V43 프로브(파일은 안 바꿈):** `_RunCatalog:ValidateShop(rows, "henesys")`에 행을 직접 넘겼다. 정상 1행은 통과, 가격 0·소수 가격·모르는 효과·한도 0·모르는 한도 범위·`DAMAGE_TAKEN_RATE` 값 ≥ 1·빈 아이콘·잘못된 구매음 RUID·중복 id·다른 마을·빈 목록·4행 초과 12종 모두 `nil`이고 서버 경고가 같은 문구마다 1줄씩 나왔다(`WarnOnce`, 가격 0·소수 가격·한도 0은 같은 문구 1줄, 빈 아이콘·구매음은 "invalid row" 1줄). 파일 바이트 시험(T15)은 NOT_RUN. 참고: 이 프로브의 경고 때문에 이번 Play의 콘솔 Warning 수준 로그에 `ShopItemData` 9줄이 남는다(LWA- 코드 검색은 0건).

**6. V38:** 새 Play·재도전 뒤 Stage 4 상점에서 검 구매(메소는 프로브로 100으로 올림). 자연 보물에서 이미 타수 +1을 받아(`hit=1`) 구매 뒤 `hit=4`, 공격 1번에 `CombatCore manual cast count=14 hitBonus=4`, 몬스터 HP 100 → 86(-14, 타격 1씩). 검만의 13은 앞선 회차 3 QA(`count=13 hitBonus=3`)에 있다. 이번 시험은 자연 보물 강화와 검이 더해지는 것을 보였다. 같은 Play 첫 번째 구매 때는 실제 보물 +34·+42(자연)로 메소 116에서 검 구매(116→36, `hitBonus=3`)도 있었다.

**7. 회귀:** 자연 승리 팝업 "다음 Stage"(`OnClickResult` 직접 호출) → Stage 2 SELECT 정상. 실패 결과 → "재도전"(`OnClickRetry`) → 새 run -2, HP 100/100, 타수 0·피해 1·구매 기록 비어 있음(검 구매 뒤 재도전 확인). 최종 승리 "결과 보기"는 이번에 시험하지 않았다(NOT_RUN, 바뀐 건 .ui 좌표뿐).

**사용자 확인 관찰:** (a) 승리 6줄 팝업 위쪽이 몬스터 HP 바를 일부 가림. (b) 정지 팝업 2줄 모양(위아래 여백). (c) 상점 NPC가 이번에 처음으로 밍밍부인도 나왔다(리나 2·밍밍부인 1).

**스크린샷 4/4(`<Maker 스크린샷 폴더>/`):** `maker_play_20261204_133039_341.png`(자연 승리 6줄), `maker_play_20261204_133130_411.png`(4줄 프로브, 팝업이 이미 닫혀 낭비), `maker_play_20261204_133143_505.png`(4줄 프로브), `maker_play_20261204_133225_773.png`(실패 결과 화면, V48).

**NOT_RUN:** 정지 팝업 실제 화면, 4줄 자연 팝업(프로브로 대신), 실제 마우스 클릭, 파일 바이트 시험(T15), 최종 승리 "결과 보기".

### 2026-12-04 tester — 회차 3-2 QA (대상 [code] 421cf02)

대상 HEAD `421cf025a7489faf450509947b5037587985dfca`, 트리 `1561587eb0c1f8c798518eda6af02e0a0356bb76`, 부모 6fe910b. 바뀐 제품 파일 8개(RunCatalog·RunManager·PlayerCombatComponent·RunScreenController `.mlua`, `RunRuleData.csv`·`ShopItemData.csv`, `ui/CombatScreen.ui`·`ui/RunGroup.ui`)는 coder 기록의 blob과 같다. 시작·끝 `git status --porcelain`은 run.md·skills-lock.json뿐이고, map01.map SHA-256 `e651e982…08c7`(foothold 13개) 그대로다(Play 1회 Stop 뒤 재확인). 빌드 로그 Error 0. 콘솔 `LWA-`·`attempt to` 0건, `LEA-` 2건은 모두 19:54·19:57 coder 시각의 MakerScript 호출(내 Play 시작 20:03 이전)이다. Maker 마지막 Stop·map01 edit. 기준 판정은 아래 표다. coder의 증거는 쓰지 않고 새 Play 1회에서 처음부터 다시 확인했다. 자연 입력은 실제 W·S 키와 실제 마우스를 썼고, 프로브(Play 메모리만, 제품 파일 변경 없음)는 항목마다 따로 적었다.

| 항목 | 판정 | 근거 |
| --- | --- | --- |
| V49 결과 화면 | PASS | 아래 1 |
| V50 HUD 표시·숨김·값 | PASS | 아래 2 |
| V51 HUD 값 = 서버 값 = 실제 효과 | PASS | 아래 3 |
| V52 구매 무제한·거절 경로 | PASS | 아래 4 |
| V53 방패 1~4개 피해 | PASS(1~3개는 프로브 값 설정) | 아래 5 |
| V54·F02 19타 초과·counter | PASS(주의 1건) | 아래 6 |
| V55 `ui_lint`·겹침 | PASS | 아래 7 |
| V56 회귀 V35·V38·V39·V40·V47 | PASS | 아래 8 |
| 실제 마우스 1회 | PASS | 아래 9 |
| 레드 코인 아이콘 | 사용자 확인 | 아래 10 |
| V11a 로그 | PASS | 위 문단 |

**1. V49:** 성공 결과(프로브 `EndRun("SUCCESS")`, Stage 5 CLEAR에서): 제목 "Run 성공" y 315, "도달 Stage 10/10" 245, "처치 기록: 머쉬맘 ×2" 160, "이번 판 획득 EXP 합계 240 (120 / 120)" 75, "메소 —"·"아이템 —" y -10, KeepText 빈 칸 y -95, "재도전" -280, 패널 1000×760. 붉은 메소 줄·"사라짐" 문구가 없다. 실패 결과(자연 사망, Stage 1에서 플레이어 HP 1로 낮춘 뒤 몬스터에게 맞음 → RESULT/FAILURE): 같은 줄 구성이고 메소 줄 없음, 스크린샷으로 확인(아래 스크린샷 3). 줄 간격은 245→160→75→-10→-95로 85씩 고르고 제목→Stage만 70이다(관찰, 사용자 확인).

**2. V50:** 구간별 `statusGroup.Enable`·서버 단계(클라이언트 로그): SELECT·ROOM(보물 방)·SHOP(Stage 4·9)·STAGE(Stage 2·5)·CLEAR 모두 true, RESULT(`resultEn=true`) false, FADEOUT/HOLD/FADEIN true(덮개 `cover=true` 아래). `AbortRun` 직후 IDLE을 0.1초 간격 폴링으로 잡아 `IDLE|owner=|hudEn=false|meso=0`, 약 1초 뒤 새 run SELECT에서 true·메소 0. 효과 줄은 효과 없을 때 3줄 모두 숨김(`hitRow=false takenRow=false maxRow=false`), 구매 뒤 해당 줄만 나타남, 죽음·중단·EndRun·재도전 뒤 다시 숨김과 값 0. 줄 위치 y 44/80/116, 줄 크기 240×32, 그룹 240×148.

**3. V51:** 자연 구매(상점 Stage 4)에서 검 1회 구매 뒤 서버 `fx=3`, HUD "공격 횟수 +3". 방패 1개 뒤 `taken=0.75`, HUD "받는 피해 -25%". 방패 2·3·4개: 0.5625·0.421875·0.31640625, HUD -44%·-58%·-68%(반올림 `floor((1-rate)*100+0.5)`과 같음). `AddMaxHp(10)` 프로브 뒤 maxHp 100→110, HUD "최대 HP +10". 검 4개(`fx=12`) 상태의 시전은 count 10+12=22이고 HUD "공격 횟수 +12"와 같다(아래 6).

**4. V52:** 자연 구매 순서: 메소 2000(프로브)으로 검 4개·방패 4개·포션 1개를 연속 구매해 매번 성공(`bought=iron_sword=4,wooden_shield=4,red_potion=1`, 라벨은 상품 "구매"로 유지, 포션만 "HP 가득"). 거절 경로 네 가지(hpfull·duplicate·token·item)는 서버가 거절해도 메소 1460·효과·구매 기록·HUD가 그대로. 메소 부족(10)도 같음(라벨 "메소 부족"). `BuyLimit` 시험: 서버 메모리의 `iron_sword.BuyLimit`을 1로 바꾸면 1회 구매 성공 뒤 두 번째가 `reason=limit`으로 거절되어 값 변화 없음, 0으로 되돌리면 다시 구매 성공(메소 920→840). 다음 상점(Stage 9, NPC 마야)에서도 검·방패 구매 성공(`bought`는 run 전체 누계, 메소 840→700, `fx=9/0.75`). `ValidateShop`·`ValidateRules` 직접 호출: BuyLimit 0·1·5 통과, -1·1.5·"abc"·빈 값 nil, `MaxHitSpanSec` 0.81 통과, "abc#1"·"abc#2"·-1·0·빈 값·missing·inf는 nil(경고 포함). 파일 바이트 시험은 NOT_RUN.

**5. V53:** 서버 `[VRF] PlayerHealth damage` 로그. 일반 피해 raw 12에 방패 1·2·3·4개: 9·6·5·3(floor(12×rate×taken)). 가드(GUARD rate 0.4): 3·2·2·1. 방패 4개는 자연 구매 상태 그대로, 1~3개는 `_T.mods.taken`을 프로브로 0.75·0.5625·0.421875에 맞춰 시험(구매 순서 반복 대신). I1/J1 프로브 시험이 끝에서 겹쳤으나 `taken` 값별로 교차 확인해서 결론에는 영향이 없다.

**6. V54·F02:** 자연 W 키 한 번으로 검 +12(hit=12, count=22) 시전: Stage 5 MIDBOSS에서 22타가 모두 들어가 몬스터 HP 100→78(타격 1씩 -22), 이어 count 22 시전의 `hits=22`. 프로브로 hit 값 0·3·9·10을 설정하고 실제 W로 시전: count 10→HP -4(4타만 적중), 13→-13, 19→-19, hit=10(count 20)→-20, 모두 `fired`와 HP 감소가 같다. 앞의 count 10 시전 하나는 몬스터 동작 구간에서 일부 타가 `targetHittableSegment` 규칙(이전부터 있던 규칙, R37 간격 압축과 별개)으로 빠진 것으로 보인다. 같은 조건 재시전(M0/M1)은 20/20이다. 간격은 `min(0.045, 0.81/(count-1))`이며 22타는 약 0.039초 간격으로 0.81초 안에 끝났다. counter: `GrantCounter` 프로브(논리 경로)로 반격 준비 상태에서 실제 W 시전, 22타 -44(타격 2씩, ×2.2 내림), 이후 `counterReady=false`. 실제 JUST/PARRY로 얻는 반격은 시도하지 않았다(NOT_RUN). `attack cut short`는 내 Play에서 1건: 몬스터 HP 15 프로브(P0)로 15번째 타에서 처치되어 남은 7타를 `EndBattle`이 취소한 것(`fired=15/22`), 정상 HP 시전에서는 0건이다.

**7. V55:** `ui/CombatScreen.ui`·`ui/RunGroup.ui`를 UIBuilder로 읽어 임시 경로(작업 폴더 밖)에 쓴 복사본으로 `lintUiFile`을 독립 실행했다. `CombatScreen.ui` 오류 0·경고 0·info 27. `RunGroup.ui` 오류 0·경고 97(모두 L023, 같은 때 뜨지 않는 다른 패널끼리의 글자 상자 겹침)·info 6. 프로젝트 파일 변경 없음. HUD 영역 x 1640~1880, y 32~180(그룹 위치 (-40,32), 240×148)은 PlayerHpBar(x 40~400)·BtnForward·LevelExpHud(x 601~1319)와 계산상 겹치지 않고, 스크린샷에서도 HP 막대·버튼·EXP 막대와 떨어져 보인다.

**8. V56 회귀:** V35 상점 화면(NPC 이름·대사·상품명·효과 글자·가격·"다음 보스로") 표시 정상(스크린샷 3, Stage 4 상점은 NPC 밍밍부인, Stage 9 상점은 마야로 열림). V38 count 22와 효과 값 정상(위 6). V39 새 run 때 효과 0(재도전·사망·중단·`EndRun` 뒤 `fx=0/1.0/0`, 구매 기록 비어 있음). V40 보상 일반 +20·MIDBOSS +40(`srv meso=405`, 승리 팝업 "레드 메소 +40", "획득 EXP 120", 6줄) 정상. V47 구매음·선택음은 호출 횟수만 확인했고 귀로는 못 들었다(NOT_RUN: 청각).

**9. 실제 마우스:** 이번에는 등록되었다. 카드 1장을 실제 클릭으로 골랐고(Stage 1 SELECT), 방패 구매 버튼 위치를 UI 합산 좌표로 계산해 실제로 3번 연속 클릭했더니 구매가 한 번만 일어났다(0.3초 구매 잠금, `seq` 중복 거절). 나머지 선택·구매는 직접 호출(`OnClickCard`·`OnClickBuy`·`OnClickNext`·`OnClickRetry`)로 했다.

**10. 레드 코인 아이콘:** 확대(4배, 최근접)해 보면 붉은 보석(루비) 같은 모양으로 읽히고 동전 모양이라는 인상은 약하다. 결함이 아니라 사용자 확인 사항.

**프로브 목록(Play 메모리만, 정리됨):** `RedMeso` 설정(2000·10·365·500·1000·77), `_T.mods.hit/taken` 설정, `AddMaxHp(10)`, 몬스터 HP 설정(10·15·100), 플레이어 HP 설정, `BeginTransition` Stage 점프, `EndRun("SUCCESS")`, `AbortRun`, `GrantCounter`, `_RunCatalog.shopItems[].BuyLimit` 임시 변경(복구함), `ValidateRules`·`ValidateShop` 직접 호출. Stop으로 모두 사라졌고 제품 파일은 그대로다.

**사용자 확인 관찰:** (a) HUD가 오른쪽 가장자리에 가까워 보이는 정도(x 1640~1880)와 게임 화면에서의 모양. (b) 레드 코인 아이콘이 보석처럼 보임. (c) 상점 NPC가 한 Play 안에서 같은 이름이 반복될 수 있다(Stage 4에서 밍밍부인이 두 번 나온 run). (d) 결과 패널의 제목→Stage 간격 70(나머지 85). (e) 몬스터 동작 구간에 시전하면 일부 타가 빠지는 기존 규칙(count가 큰 시전에서 사용자 체감 가능).

**스크린샷 3/3(`<Maker 스크린샷 폴더>/`):** `maker_play_20261204_200926_911.png`, `maker_play_20261204_201030_042.png`, `maker_play_20261204_201048_207.png`(상점 화면·HUD·결과 화면 확인용).

**NOT_RUN:** 자연 JUST/PARRY로 얻는 반격 ×2.2, 파일 바이트 시험(T15), 구매음·선택음의 청각 확인, 실제 키 입력으로 방패 1~3개를 구매해 쌓는 순서(값 프로브로 대신), 최종 승리 "결과 보기".

## 리뷰 기록

### 2026-11-29 reviewer (회차 1, 대상 [code] e8fb8c8)

**판정: WAITING** — AI 검토 범위에서 고칠 결함은 없다(CHANGES_REQUIRED 아님). Plan이 회차 1 수락 조건으로 정한 사용자 V11과, Plan 밖 조정 3건의 사용자 판단이 남아 있다. 이 판정은 회차 1 수락·단계 완료 승인이 아니다.

- 관련 ID: StageRun-R01~R13, 확인 V01~V15, 추적 StageRun-T01·T02, 3단계 BattleResult-T01·T02·T04·T08 (가).
- 주체: reviewer(Opus 5.5) 독립 검토. Maker는 쓰지 않았다. 제품 파일은 고치지 않았다.

**같은 버전 확인(git)**

- `git rev-parse e8fb8c8` = e8fb8c8f6ce735f48de608bb1613d618ab51e75c, `^{tree}` = 736b3935138c41259dfc9363561958f86c01c7be, 부모 303a2e1. coder·tester·run 기록과 같다.
- `git diff --stat 303a2e1 e8fb8c8`: 24개 파일. 제품 파일은 WorkRecord "변경 파일"과 같고, 그 밖에는 Plan·WorkRecords README·WorkRecord·run 문서뿐이다. `Global/`·`.model`·다른 맵·다른 `.ui`(DefaultGroup·PopupGroup·ToastGroup blob이 303a2e1과 같음) 변경은 없다.
- `git ls-tree -r e8fb8c8` blob이 tester가 적은 값과 모두 같다(RunManager 7990caa7a3c4, MonsterManager 3235286c1b4b, RunCatalog 8969186dbacc, RunScreenController e603d17a7484, UIPopup 10c09f6e8c76, PlayerLevelComponent c30b153953ae, map01 bee8a1755e21, CSV 3개). 그 밖의 blob: PlayerHealthComponent.mlua f7901679c9d4, CombatScreen 6eb0c7026201, RunGroup 45d644f9da17, TransitionGroup 846b7769ad51.
- 작업 트리: `git status --porcelain` = run.md·이 WorkRecord만(문서). `git diff e8fb8c8 -- RootDesk map ui` 비어 있음 → 제품 파일은 커밋과 같다.

**CombatScreen 재저장분 포함의 타당성**

- UIBuilder로 303a2e1 blob(b4d478ef9507)과 e8fb8c8 파일을 비교했다. 엔티티 33개는 id·이름·enable·visible·displayOrder·컴포넌트 값이 모두 같다(컴포넌트 키 순서는 맞춰 비교). 다른 점은 `StageLabel` 추가와 `MonsterHpBar/Portrait`의 `Image`·`Base` 저장 순서 맞바뀜뿐이다. coder 분류(값 동일, 순서만 다름)가 맞다.
- 포함은 타당하다. 다만 CLAUDE.md "회차 중 Maker 재저장분" 규칙을 그대로 적용한 것은 아니다. 그 규칙은 push하지 않은 `[code]` 커밋이 있을 때 생긴 범위 밖 재저장분에 쓰는 것이다. 이번에는 회차 시작 전에 생겼고, CombatScreen은 회차 범위 안 파일이다(Stage 글자를 빌더로 써서 파일 전체를 다시 저장함). 따라서 "범위 안 파일을 빌더로 편집하면서 함께 들어간 것"으로 보는 것이 맞다. 커밋 메시지의 "회차 중 재저장 규칙으로 포함"은 표현만 다르고 결과는 같다. 이력은 다시 쓰지 않는다. 회차 종료 커밋 본문에 바른 표현을 적으면 된다.

**요구별 대조(소스·UIBuilder 읽기와 QA 근거)**

| 요구 | 판단 | 근거 |
| --- | --- | --- |
| R01 Run 수명 | 충족 | `RunManager`는 서버 @Component다(map01 `MonsterManager` 엔티티, map diff는 componentNames와 `script.RunManager` 한 항목만 바뀜). `EndRun`은 RESULT·IDLE이면 무시해 한 번만 확정한다. `AbortRun`은 결과 없이 판을 지운다. 자동 시작은 V01 3 Play에서 확인됐고, 28회 시작 회귀는 없다 |
| R02 Stage 순서 데이터 | 충족 | `RunCatalog`가 표만 읽고 순서를 하드코딩하지 않는다. CSV 10행은 Plan 값과 같다. 무효 표면 경고 1회 뒤 Run을 거부한다(V14 바이트 시험 2건과 함수 호출) |
| R03 방 전환 | 충족(입력 차단은 간접 + 서버 방어) | FADEOUT→HOLD(준비)→FADEIN→STAGE 순서다. 중복은 단계·토큰 검사로 막는다. 전환 중 서버도 전투를 막는다. FADEOUT 동안 전투가 ENDED라 대결 쌍이 서지 않고, HOLD에서 `PrepareBattle`이 gate를 닫고, gate는 `ActivateStage`에서만 열린다. 그래서 클라이언트 입력이 새어도 공격 대상이 없다. 위치는 HOLD의 `PlacePlayer`가 BattlePos2로 되돌린다 |
| R04 전투 방 연결 | 충족 | `DoSpawn(key)`는 무작위 고르기 없이 키로 행을 찾는다. 전투 id는 `runId-순번`이다. `Settle`에 runId가 들어가고 `GetRunRecords`를 추가했다. 결과 보고는 `OnBattleEnded`로 한다 |
| R05 승리 뒤 다음 Stage | 충족 | `OnResultShown`이 팝업을 열 때만 토큰을 세운다. 버튼 문구는 서버가 정한다("결과 보기"/"다음 Stage"). Stage 10 승리는 `EndRun("SUCCESS")`다(V04 자연 처치) |
| R06 실패 | 충족 | 패배하면 `OnBattleEnded`→`EndRun("FAILURE")`가 한 번 불린다. 회수 함수가 없다(grep). `UpdateResult`는 VICTORY일 때만 팝업을 연다. V05·V06에서 Level·EXP가 그대로였다 |
| R07 결과 화면 | 충족 | RunGroup 바인딩 UUID 9개가 UIBuilder로 읽은 엔티티 id와 모두 같다. 결과 화면은 동기화 값만 읽는다. 입력 차단 출처는 `runresult`다 |
| R08 재도전 | 충족 | `RequestRetry`는 소유자·RESULT·runId를 확인한다. 3단계 `RequestRestart`·`RestartBattle`·`RestartBattleStep`·"다시 전투" 문자열은 제품 코드에 없다(grep. 다른 파일 `CombatHpBarController.mlua` 주석 1줄에만 "다시 전투"가 남음, 이번 diff 밖). 진행 중 표시는 phase와 `busy` 두 곳이다 |
| R09 부활·복귀 | 충족 | 부활은 `PlacePlayer`에만 있다. 전투 밖 사망은 STAGE·CLEAR·SHOP에서 `EndRun("FAILURE","death")`로 처리한다. `RespawnPosition`은 Stage에 들어갈 때마다 BattlePos2로 정한다 |
| R10 Stage 표시 | 충족 | UIBuilder 값: StageLabel 위 기준 y=-76, 높이 24, 위 가운데 앵커, 880폭. MonsterHpBar는 -24~-72, BattleSignals는 위 -100부터 시작하므로 겹치지 않는다. 마을 이름은 `RunRuleData`에서 읽는다 |
| R11 1인 격리 | 충족(프로브 수준) | 대결 쌍은 소유자만 된다(`RefreshDuelPlayer`). 소유자가 아닌 사람에게는 안내를 한 번 띄운다. 서버 RPC 3개는 모두 보낸 사람이 소유자인지 확인한다 |
| R12 HP | 충족 | 전투 방에 들어갈 때 `PlacePlayer(…, true)`, 상점은 false다(V12) |
| R13 임시 Stage | 충족 | EXPLORE는 카드 없이 전투, SHOP은 `UpdateShopNotice` 안내 후 "다음"이다 |

- Q7(실패 시 EXP 회수 없음)은 GameDesign §6(한 판 결과)·§8 미정 표, 로드맵 §2 4단계 행·§3 2026-11-20 결정 옆 주석·"4:"에 모두 반영돼 있다. 코드에도 회수 경로가 없다. 서로 맞는다.
- 서버 권한: 상태 변경은 모두 ServerOnly이고, 클라이언트 진입점은 `RequestAdvance`·`RequestRetry`·`ReportCoverReady`(Server RPC, 보낸 사람·단계·토큰/runId/serial 확인) 셋뿐이다. `ReportCoverReady`를 일찍 보내도 서버가 `FadeOutSec` 경과를 함께 보므로 가림을 건너뛸 수 없다.
- Stop·중단: 서버 Run 상태는 `OnBeginPlay`에서 처음 값으로 돌아간다. 클라이언트는 `OnEndPlay`에서 덮개·결과 화면·입력 차단 출처를 모두 푼다. 소유자 이탈·접속 종료는 `AbortRun`이 정리한다(V10 전투 중·FADEOUT 중 Stop 실행).
- `ui_lint`(reviewer 정적 실행, `lintUiFile`, e8fb8c8과 같은 작업 트리 파일): RunGroup 0건, TransitionGroup 0건, CombatScreen 17건(모두 INFO L011 피벗 안내). ERROR·WARN은 0이다. coder의 clean 보고와 맞는다. QA 원장의 V15 "ui_lint NOT_RUN"을 대신하지 않는다. reviewer 확인으로만 적는다.
- 암전 덮개: TransitionGroup/Cover는 2600×1600 검정(알파 1), `RaycastTarget` true다. 덮개가 보이는 동안 터치를 막는다.
- 문서 불일치 수정: 개발 기록의 TransitionGroup GroupOrder "10"은 파일 값이 맞다(UIBuilder). tester가 Play 중 읽은 5와의 차이를 같은 줄에 보충했다(이 리뷰에서 수정).

**프로브 근거의 한계와 자연 경로 검토**

- Stage 건너뛰기(2→9): 건너뛴 7·8은 자연 경로로 본 1~3·6과 같은 EXPLORE 경로다. 숨은 결함이 있을 여지는 낮다. 10 Stage 자연 완주는 NOT_RUN이다(Plan은 프로브 시연으로 수락하면 회차 3 V11에서 따로 보게 했다).
- 동시 전투 불능: 프로브로만 확인했다. 소스에서 `EvaluateBattle`은 playerDown을 먼저 보므로 패배가 우선한다(3단계와 같은 코드이고 이번 diff 밖).
- 클라이언트 직접 호출: 논리 경로다. 서버 측 확인 세 가지(보낸 사람·단계·토큰)를 소스로 대조했다.
- 전환 중 입력 무시: 클라이언트 근거는 간접이다. 그래도 위 R03의 서버 gate·ENDED 상태 때문에 전투 판정이 열리지 않는다. 남는 것은 동기화가 늦은 첫 프레임에 생길 수 있는 화면상 짧은 움직임뿐이다(HOLD에서 위치를 다시 정함).
- ACTIVE 중 전환 프로브에서 이전 몬스터가 한 번 더 때린 일: 자연 경로에서는 `BeginTransition`을 `RequestAdvance`(CLEAR·SHOP)와 `RequestRetry`(RESULT)만 부른다. CLEAR일 때는 이미 ENDED이고 예약 공격도 취소돼 있다. 따라서 자연 경로에서는 생기지 않는다. 다만 전환 단계(FADEOUT·HOLD·FADEIN)에는 사망 확인이 없다. 앞으로 ACTIVE에서 전환을 시작하는 경로가 생기면 그 사이 사망이 HOLD의 `PlacePlayer`에서 실패 확정 없이 부활할 수 있다(아래 남은 위험 1).

**결함:** 없음(회차 1 범위에서 coder가 고쳐야 할 것 없음).

**비차단 정리 후보(다음 coder 회차에 함께 처리해도 됨, 지금 재수정을 요구하지 않음)**

- REV-StageRun-N01: `MonsterManager.SetRunId`가 이번에 추가됐지만 부르는 곳이 없다(grep 0). 재도전은 `SetRun`을 쓴다. 구현 원칙 §2·§3에 따라 지워도 된다.
- REV-StageRun-N02: Plan 맨 위 "상태"(구현 지시 대기·"구현 승인 아님")와 회차 표의 시작 조건 "② 사용자 구현 지시 — 대기"가 2026-11-29 "회차 1 시작" 승인을 반영하지 않았다. 회차 종료 때 planner·메인이 고친다(reviewer는 Plan 원장을 고치지 않음).

**사용자 판단 항목(Plan 밖 조정)**

1. `RunRuleData.FadeAckTimeoutSec`=1.5(새 행): 가림 완료 알림이 오지 않으면 최대 1.9초 검은 화면이 이어진다. 로컬에서는 알림 경로만 탔다. 추천: 유지(지연이 있을 때 덜 가린 채 방이 바뀌는 것을 막는다). 지연 시험(`set_latency`)은 NOT_RUN이다.
2. 재도전도 암전을 거침: Q1 방 진입 순서와 일관되고, 결과 화면 → 암전 → 새 판으로 약 1.2초다. 추천: 유지.
3. 활성 마을을 `RunStageData.VillageId`에서 파생(한 마을만 허용): 추천: 6단계 마을 표 도입 때까지 유지.
4. 화면 테마 색: 승리·상점 팝업은 밝은 카드이고, Run 결과 화면은 simplefantasy 패널을 어둡게 물들인 카드다. 동시에 보이지는 않는다. 추천: V11에서 보고 거슬리면 7단계 다듬기로 넘김.
5. 실패 문구(L13) "그 판에서 얻은 EXP는 유지됩니다": 추천: 그대로 둠.

**사용자 V11에서 볼 것(PC Maker)**

- Plan "회차 1 사용자 직접 확인" 1~6(6은 프로브 시연 가능. 프로브로 수락하면 10 Stage 자연 완주는 회차 3 V11로).
- 추가: 암전 0.4초 가림·밝힘이 답답하지 않은지, 결과 화면 버튼 위치·크기와 테마 색(위 4), 레벨업이 있는 승리 팝업·토스트가 Stage 글자·몬스터 HP 막대와 겹치지 않는지(3단계 Q21, AI 미확인), Stage 4(상점) 뒤에도 HP가 그대로인 점(R12 의도).
- tester 목록의 (e) "전투 중 정지 팝업"은 V11에서 뺀다. `_UIPopup:Open`을 부르는 곳이 제품 코드에 없어 게임 안에서 열 경로가 없다(BattleResult-T03·CombatPause-F02 그대로).

**남은 위험·미실시(통과로 세지 않음)**

1. 전환 단계 중 사망 확인 없음(위 설명). 지금은 자연 경로에서 생기지 않는다. 회차 2에서 방 카드 선택 등 새 전환 시작점을 만들 때 다시 본다.
2. `busy`가 방 준비 중 실행 오류로 멈추면 true로 남는다. 그러면 `RunManager.OnUpdate`가 계속 건너뛰어 판이 멈춘다. 3단계 `restarting`과 같은 구조이고, 실제로 일어난 적은 없다.
3. 보스·후보 표의 `MonsterKey`가 MonsterData에 있는지는 표를 읽을 때 확인하지 않는다. 없으면 그 Stage에 들어갈 때 `AbortRun("prepare failed")`로 결과 없이 판이 끝나고, 약 1초 뒤 새 판이 저절로 시작된다(잘못된 데이터에서만 생김).
4. NOT_RUN: 결과 화면 중 Stop(tester 미실행, coder의 커밋 전 같은 코드 로그만 있음), 10 Stage 자연 완주, 실제 다중 접속·지연, 모바일·실기기, 실제 맵 전환, 3단계 Q21 겹침, V13 HUD 세부·die 1회 로그 재실행.

**다음 담당:** 메인 → 사용자 V11과 위 판단 1~5. V11에서 결함이 나오면 같은 승인 범위에서 coder → tester → reviewer로 다시 돈다(N01은 그때 함께 처리할 수 있다). 결함 없이 수락하면 메인이 회차 종료 커밋(`[StageRun][review]`)을 하고 N02를 정리한다.

### 2026-11-30 reviewer — 수정 차수 1-2·1-3 리뷰 (대상 [code] b328a47·9350bf7)

**판정: WAITING** (결함 0, 재수정 없음). 코드·문서·시험 근거로 F01·F02 수정은 사용자 결정·GameDesign §4.2 예외 문장과 맞는다. 다만 수정 차수 사용자 V11(Plan "사용자 V11(수정 차수)" 1~3)이 남아 있다.

**같은 버전·범위 밖 변경**

- b328a47: 부모 e8fb8c8, 트리 6f5bb3ea57d70338e547256b739ab6d1656d027c. 9350bf7: 부모 b328a47, 트리 d3f61ffe90b97976df299f320e17ac7f73bc89f2. 지금 HEAD = 9350bf7, 트리 같음. tester 대상 버전과 같다.
- 리뷰 시점 `git status --porcelain`은 `.pipeline/20261129-stage4-run/run.md`와 이 WorkRecord뿐이다(문서). `git diff --stat HEAD -- RootDesk map ui Global`은 비어 있다.
- 9350bf7 제품 blob:

  | 파일 | blob |
  | --- | --- |
  | MonsterAttackComponent | afadf8cc5e46 |
  | MonsterAttackMotion | abc54baf6496 |
  | map01 | 7918aa3cae75 |
  | CombatScreen | 3f8651361bab |
  | RunGroup | 78ff5cd49da2 |
  | TransitionGroup | 7bf687585e13 |

  b328a47 제품 blob: CombatInputController dd2287d6eda7, MonsterManager a46f9ec398ff.
- 재저장 분류(reviewer가 git blob을 UIBuilder로 읽어 깊이 정렬 비교):
  - map01: `script.RunManager`에 직렬화된 16개 값(RunId "" · RunPhase "IDLE" · StageNo 0 · … · ResultExpDetail "")이 모두 RunManager.mlua의 선언 기본값과 같다. 기본값뿐이다.
  - CombatScreen: 의미 변화 0. 키 위치만 바뀌었다.
  - RunGroup: 의미 변화 0. 엔티티 순서와 헤더가 같다.
  - TransitionGroup: 루트 `UIGroupComponent.GroupOrder`와 `displayOrder`가 10→5로 바뀌었고, 그 밖의 변화는 없다.
  - TransitionGroup 변경은 값 변경이라 CLAUDE "회차 중 Maker 재저장분" 예외(기본값·버전 표기뿐)에 해당하지 않는다. 사용자가 2026-11-30 "5 그대로 커밋에 포함"으로 직접 정했고 커밋 메시지에 그 사실과 파일이 적혀 있어 절차에 맞다.
  - 5도 다른 그룹(0~4)보다 커서 덮개가 가장 위인 순서는 그대로다. 위 개발 기록의 "TransitionGroup 10"·reviewer 보충은 갱신 표시를 달았다.
- 범위 밖 제품 변경 없음. 문서 변경(GameDesign §4.2 두 줄, Plan 수정 차수 절·상태, CombatCore.md 보충, 로드맵, Plans README)은 planner 몫으로 사용자 결정을 옮긴 것이다.

**F02 — 사용자 결정·GameDesign 대조(코드 근거)**

| 확인 | 결과 | 근거 |
| --- | --- | --- |
| 저스트 성공 그 공격의 복귀 구간만 | 맞음 | `ResolveAttack`의 `kind == "JUST"` 분기에서만 `AllowReturnHit(snapshot.id)`를 부른다. `IsHittableNow`는 `Segment == "return"`이고 현재 스냅샷 순번이 기억한 순번과 같을 때만 true를 돌려준다. 그 밖에는 기존 `IsSegmentHittable` 선언을 쓴다(`ApproachHittable`·`ReturnHittable` 기본 false 불변) |
| 서버 권한 | 맞음 | `AllowReturnHit`·`IsHittableNow`·`ResolveAttack`·`RuleTargetHittableSegment` 모두 ServerOnly다. 클라이언트가 허용을 켜는 경로는 없다 |
| 다음 공격으로 이어짐 | 없음 | `PrepareAttack`이 새 순번(`AttackSequence` 증가)으로 스냅샷을 바꾸므로 순번이 맞지 않는다 |
| 전환·사망·재도전으로 이어짐 | 없음 | 몬스터 사망은 `MonsterHealthComponent`가, 전투 종료는 `ClearOpponentExecution`이, 정지는 `CombatPauseComponent`가, 맵 이탈은 `OnMapLeave`가 `CancelPendingAttack`을 불러 스냅샷을 nil로 만든다. 새 Stage·재도전은 새 몬스터 엔티티라 `_T`가 새로 시작한다 |
| 패배 뒤 Home 복귀 점프 | 열리지 않음 | `OnBattleEnded`의 패배 처리에서 `BeginHomeReturn`이 `PerformReturnMotion`으로 구간을 다시 "return"으로 만든다. 그러나 바로 앞의 `ClearOpponentExecution`이 스냅샷을 지워 순번 비교가 실패한다. 대결 쌍도 해제돼 플레이어 공격 규칙(현재 상대)에서도 막힌다 |
| 머쉬맘 전용 하드코딩 | 없음 | 공통 기반 `MonsterAttackMotion`과 `MonsterAttackComponent`에만 있다. 몬스터 키·모델 이름 비교가 없다 |
| `justReturnAttackId`가 공격 뒤에도 남음 | 위험 아님 | 정상 종료(`FinishAttack`)는 스냅샷을 지우지 않는다. 따라서 같은 순번이 남지만 구간이 "none"이고, 다시 "return"이 되는 경로는 새 공격(새 순번)이나 패배 복귀(스냅샷 nil)뿐이다. tester V18(저스트 아닌 공격 12건 막힘)과 맞는다. 정리 코드를 더하지 않아도 된다 |
| 수치 불변 | 맞음 | 슬로우·그로기·×2.2·반격 창 값 변경 없음. tester V13 측정값도 2단계와 같다 |

**F01 — 실제 판정 표시를 놓치는 경우가 있는지**

- 기준 순번은 클라이언트가 새 대결 쌍을 처음 보는 프레임에 표시 없이 잡힌다.
- 서버는 대결 쌍이 선 뒤에만 판정을 만든다. 첫 판정은 몬스터 공격 간격(`AttackInterval` 기본 3.0초)에 예고(최소 0.5초)를 더한 뒤에 나온다. 동기화가 그보다 늦지 않는 한 새 판정이 기준으로 삼켜지지 않는다. tester V19 측정으로는 새 판정이 전환 약 4초 뒤였고, 실제 판정 5종이 모두 표시됐다.
- 남는 경우는 하나다. 전투 중 대결 쌍이 한 프레임 무효로 보였다가(동기화 순서 문제) 같은 프레임에 판정이 들어오면 그 판정 한 번이 표시되지 않는다. 지금 그런 경로는 없다.
- 전투 종료 순간의 마지막 판정(예: 쓰러뜨린 HIT)이 대결 쌍 해제로 바로 지워지는 것은 수정 전에도 같았다. 회귀가 아니고, 결과 화면·팝업이 대신 보인다.

**tester 관찰 판정**

- **"재도전" 마우스 시뮬 클릭 약 5회 실패 → 2회 성공: 제품 결함 근거 없음.**
  - tester 기록상 버튼 호버 표시가 정상이었다. 호버가 보였다는 것은 그 위치의 최상단 레이캐스트가 버튼 자신이었다는 뜻이고, 위를 덮는 UI가 있었다면 호버도 막혔을 것이다.
  - RunGroup(4) 위에 있는 그룹은 TransitionGroup(5)뿐이다. 덮개는 투명도가 0.001 이하이면 루트가 `Enable=false`가 된다. 자연 경로에서 RESULT는 STAGE(투명도 0)에서만 들어오고, FADEOUT은 HOLD→FADEIN으로만 끝난다.
  - RunGroup/Dim은 Panel 아래라 버튼을 가리지 않는다. PopupGroup(2)·ToastGroup(3)은 RunGroup 아래에 있다.
  - 제품 코드가 클릭을 버리는 곳은 `OnClickRetry`의 "RESULT 아님 또는 1초 재요청 대기" 두 조건뿐이다. 그 조건은 `ButtonClickEvent` 뒤에 적용되므로, `UITouchDown` 자체가 오지 않은 현상과는 관계가 없다.
  - 제품 코드에 터치를 삼키는 처리기도 없다. Maker 입력 시뮬레이션(누름·뗌 전달) 쪽으로 보며, 사용자 V11 (b)로 실제 마우스에서 본다.
  - 시험 상태(플레이어 HP 0이지만 `IsDead()` false)는 결과 화면 UI 입력과 관계가 없다(`runresult` 차단은 전투 입력만 막는다).
- **RESULT 중 `BeginTransition` 프로브: 프로브 오용, 제품 결함 아님.**
  - `BeginTransition`은 ServerOnly다. 호출처는 `RequestAdvance`(CLEAR·SHOP 확인 뒤)와 `RequestRetry`(RESULT·runId 확인 뒤) 두 곳뿐이다(RunManager 400·415행).
  - 메서드 자신은 단계를 다시 확인하지 않는다(호출처가 확인). 다음 전환 시작점을 늘릴 때(회차 2 방 카드 등) 메서드 안에 단계 확인을 두는 것을 권한다. 지금은 필수 아님.

**N01·N02 처리**

- N01: b328a47에서 `MonsterManager.SetRunId`를 삭제했다. RootDesk 전체 grep 결과 0. 닫음.
- N02: 9350bf7에서 Plan 상단 "상태"와 회차 표 시작 조건 ②("충족", 2026-11-29 "회차 1 시작"), 시작 조건 2를 고쳤다. 닫음.
- 새 비차단 정리 **REV-StageRun-N03**(회차 종료 때 planner·메인): Plan 상단 상태와 회차 표·수정 차수 표가 아직 "수정 차수 1-2 진행 중"·"F02 규칙 예외 구현 중"이다. 실제로는 F02가 9350bf7(1-3)로 구현됐고 tester PASS 상태다. 또 GameDesign §4.2 "값은 … tester가 잰다"에 tester 측정값(저스트 뒤 약 0.6초 안에 시작하면 10타 모두, 약 1.0초까지 일부)을 옮겨야 한다. reviewer는 원장을 고치지 않는다.

**결함·재수정 범위:** 없음.

**사용자 V11에서 볼 것(PC Maker)**

1. Stage가 바뀌거나 재도전할 때 지난 판정 알림(피격·패링 등)이 뜨지 않는다. 새 전투의 판정 알림은 그대로 뜬다.
2. 저스트 회피 성공 직후 바로 W로 공격하면 머쉬맘이 복귀 점프 중에도 맞고 큰 피해(×2.2)가 나온다. 얼마나 빨리 눌러야 하는지도 본다(측정상 약 0.6초 안이면 10타 모두).
3. 가드·일반 회피·패링 뒤, 그리고 저스트가 아닌 공격에서 머쉬맘이 점프하는 동안 공격하면 지금처럼 맞지 않는다.
4. 쓰러진 뒤 결과 화면의 "재도전" 버튼이 실제 마우스로 한 번에 눌리는지 본다(tester 시뮬 클릭 간헐 실패 확인용).

**남은 위험·미실시(통과로 세지 않음)**

1. F01: 전투 중 대결 쌍이 한 프레임 무효로 보이는 동시에 판정이 들어오면 그 알림 한 번이 빠질 수 있다. 지금 경로는 없다.
2. F02: 허용은 "구간이 return이고 순번이 같음"에 기대고 있다. 앞으로 같은 공격 순번에서 구간을 다시 "return"으로 만드는 새 경로(예: 패배 외 Home 복귀)를 더하면 그 경로 앞에서 스냅샷을 지워야 한다.
3. `BeginTransition` 자체 단계 확인 없음(위). 회차 1 이전부터 있던 동작이며 리뷰 1회차 남은 위험 1·2(전환 단계 중 사망 확인 없음, `busy` 고착)도 그대로다.
4. NOT_RUN: 암전이 결과 화면·HUD를 덮는 화면 확인, 정지 중 동작, 실제 마우스·모바일 터치, 실제 다중 접속·지연, 10 Stage 자연 완주. 저스트 판정 자연 입력은 tester가 키 입력 도구로 맞췄으며 사람 손 체감은 V11 몫이다.

**다음 담당:** 메인 → 사용자 V11(위 1~4). 결함 없이 수락하면 메인이 회차 종료 커밋(`[StageRun][review]`)을 하고 planner·메인이 N03을 정리한다. 결함이 나오면 같은 승인 범위에서 coder → tester → reviewer로 다시 돈다.

### 2026-12-02 reviewer — 회차 2 리뷰 (대상 [code] fc81142)

**판정: CHANGES_REQUIRED** (필수 결함 1건: V34-F01). R14~R18·R23~R25의 코드와 시험 근거는 Plan과 맞다. R19는 NPC가 바닥에 서지 않아 다시 고쳐야 한다. 사용자 V11은 재수정 뒤에 한다.

**V34-F01 — 보물·안식처 NPC가 바닥에서 약 0.4 떠 있다(R19)**

- **기준:** Plan 회차 2 coder 절차 4 "몸체 없이 그림만이고, 바닥 기준 위치에 둔다", 위험·주의 "세 그림의 … 바닥 높이 … 가 NPC마다 맞는지 본다".
- **화면 근거:** `maker_play_20261130_161115_085.png`(리나)·`161233_120.png`(밍밍부인)·`160029_329.png`(마야)를 5배로 확대했다. 세 장 모두 NPC 발끝이 잔디 윗선보다 약 17~18px(599px 화면, 약 0.37~0.39 유닛) 위에 있다. 같은 화면의 플레이어는 잔디에 서 있다.
- **수치 근거:** tester 측정으로 NPC y=1.00, 플레이어 발 y=0.58(차이 0.42)이라 화면과 맞는다. 1단계 Feature의 접지 y 약 0.581과도 같다.
- **원인:** `RunManager.SpawnNpc`가 바닥 높이로 `BattlePos2`의 y(1.00)를 쓴다. 그 값은 플레이어가 떨어져 착지하는 시작점이다. NPC는 몸체가 없어 떨어지지 않는다.
- **정정:** 개발·QA 기록의 "바닥 위에 선 것으로 보임"은 확대 근거와 맞지 않는다. tester의 V34 PASS는 NPC 선택·기록·생성·삭제·대사까지만 인정한다.
- **재현:** Play → Stage 1 카드에서 보물 또는 안식처 선택 → 방 화면에서 NPC 발과 잔디 높이를 비교한다.
- **기대 결과:** 리나·마야·밍밍부인 모두 발이 플레이어가 선 바닥 높이에 닿는다. 몸체는 붙이지 않는다.
- **수정 방향(구현 선택은 coder):** 실제 발판 높이를 읽는다. `FootholdComponent.Raycast(point, direction, distance)`가 네이티브 정의에 있다. 0.58을 코드에 박지 않는다. 발판을 못 찾으면 `SpawnNpc`의 기존 실패 처리를 따른다.

**REV-StageRun-N04 — 오류 주입 훅 `_T.failNextPrepare` 제거(비차단, 이번 재수정에 함께)**

- 실행 위험은 낮다. ServerOnly `_T` 값이라 클라이언트가 켤 수 없고, 제품 코드에 켜는 호출이 없다.
- 그래도 남기는 것은 맞지 않다. Plan V29는 "프로브, 가능하지 않으면 소스 대조"까지만 정했고, 구현 원칙은 요청 밖 코드를 금지한다.
- `OnBeginPlay`의 초기화 줄(95행)과 `PrepareStage`의 분기(357행 부근)를 함께 지운다. V29 ③의 실행 근거는 fc81142 시험 기록으로 남고, 제거 뒤에는 pcall·busy 해제 경로가 그대로인지 소스로 대조한다.

**대상 버전·범위**

- HEAD fc81142, 트리 a3a559de…, 부모 79048e2. tester 대상과 같다. 79048e2→fc81142 변경 19개 파일은 모두 승인 범위다. map01·Global·Environment·MonsterManager는 바뀌지 않았다.
- 주요 blob: RunManager 9bd2485ec615, RunCatalog b4ab2f2ad42b, RunScreenController cde95378a8ef, RunGroup e4d6523139a4, RoomCardData.csv de78d36f3475, RoomNpcData.csv 67188dd09335, RoomLineData.csv cb3a37498ea5, RestData.csv 392690abc52f, TreasureRewardData.csv 25460f688c71, RunRuleData.csv e0a34e91c81a.

**tester 종료 뒤 바뀐 파일 4개(2026-11-30 16:25:26~27, 저장 주체 미확인, Maker 전체 저장으로 추정)**

| 파일 | 차이 | CLAUDE "회차 중 Maker 재저장분" 예외 |
| --- | --- | --- |
| map01 | `script.RunManager`에 새 @Sync 8개: Cards "", RedMeso 0, RoomKind "", RoomNpcName "", RoomLine1 "", RoomLine2 "", RoomResult "", ResultRedMeso 0. 모두 선언 기본값과 같고 시작할 때 다시 설정된다 | 해당(기본값) |
| NPCs.directory | StudioVersion ""→"0.1.0.0". 다른 .directory도 모두 같은 값 | 해당(버전 표기) |
| RunGroup | UIBuilder 깊이 비교: 엔티티 32/32, 순서 같음, 값 차이 0, 정렬한 원문 줄 6130/6130 같음. 키 순서만 바뀜 | 해당(의미 변화 0, 회차 1과 같은 처리) |
| RoomCardData.userdataset | UseService 1→0 | **해당 안 됨(값 변경). 사용자에게 묻는다. 포함을 권한다** |

- 포함 권장 근거: 프로젝트의 DataSet 표는 모두 `serveronly=true`↔UseService 1, `serveronly=false`↔UseService 0 짝이다. RoomCardData는 클라이언트가 읽는 `serveronly=false` 표라 0이 맞는 짝이다(AttackSkillData·MonsterData·PlayerBaseStatData와 같음). 커밋된 1은 손으로 쓴 짝 불일치로 본다(추정).
- 1로 되돌려도 다음 Maker 저장 때 다시 0이 될 수 있다(추정).
- **QA 영향:** map01·NPCs.directory·RunGroup 변경은 동작에 영향이 없어 fc81142 QA가 유효하다. RoomCardData는 클라이언트 카드 표시만 다시 보면 된다.

**요구 대응(코드 직접 확인)**

| ID | 판단 | 근거 |
| --- | --- | --- |
| R14 | 맞음 | `RunCatalog.DrawCards`(3장, 같은 종류 ≤ SameTypeMax), Stage별 1회 기록. V20·V21 |
| R15 | 맞음 | `RequestSelectRoom`이 소유자·SELECT·Stage·번호를 서버에서 확인. V22 |
| R16·R17 | 맞음 | `ApplyTreasure`(30~60)·`ApplyRest`(50%, 최대 HP 상한)를 방 준비 때 1회. V23·V24 |
| R18 | 맞음 | 시작·종료·중단 때 0, 결과는 ResultRedMeso. V26 |
| R19 | **결함** | 선택·기록·대사·삭제는 맞음(V34). 바닥 높이는 V34-F01 |
| R23 | 맞음 | `fullHp`는 새 판 시작에만. V25 |
| R24 | 맞음 | `GoNext`·`BeginNewRun`→SELECT. V27 |
| R25 | 맞음 | 전환 단계 확인, 전환 중 사망은 전환 끝 실패, pcall+busy 해제. V29 |

통째로 빠진 요구는 없다. 요구 밖 변경은 N04 훅뿐이다. CSV 값은 Plan·GameDesign §3·§5·§6·§8과 같다.

**tester 미실시·부분 항목 판단(모두 이번 회차를 막지 않음, PASS로 올리지 않음)**

| 항목 | 처리 |
| --- | --- |
| V30 파일 바이트 시험 | 추적. coder가 표 3종(RoomLine·RunRule·RoomNpc)을 임시 변경해 경고 1회·거부·복원 해시를 확인했고, tester가 검증 함수 28건을 직접 호출했다. 남은 표(RoomCard·Treasure·Rest)는 같은 읽기 경로다 |
| V22 다른 사용자 위조 | 추적(다중 접속 확인 때). 소스에서 `senderUserId`≠소유자 거부 확인 |
| V33 방어 포함 자연 전투 | 사용자 V11 체감과 회차 3 밸런스. 표본 1회(방어 없음 44.6초·피해 96)로는 난이도를 판정하지 않는다 |
| "재도전" 실제 클릭 | 사용자 V11. 회차 1에서는 실제 마우스로 눌렸지만 이번에 RunGroup이 바뀌었다 |
| V32 부분 | 핵심 경로·F01·F02 확인. V07·V09·V11b·V13 일부는 NOT_RUN 추적. 관련 코드(MonsterManager 등) 변경 없음 |
| Q21 레벨업 토스트와 카드 팝업 겹침 | 사용자 V11과 BattleResult-T06 |

**재수정 뒤 tester 확인(전체 QA 재실행 아님)**

1. 새 [code] 버전 대조, 빌드 로그 0, Play 콘솔 오류 0.
2. V34-F01: NPC 3명 각각 y 값과 발판 높이를 비교하고, **확대 가능한 스크린샷**으로 발과 잔디를 확인한다. 대화창·HP 막대와 겹침도 본다.
3. Stage 1 카드 3장의 이름·설명·아이콘이 보이는지(RoomCardData UseService 0).
4. 훅 제거: RootDesk에서 `failNextPrepare` 0건, 카드 선택 → 방 진입 정상.

**추적·위험(실행 근거 없는 것은 소스 추론으로 표시)**

1. **StageRun-T10(제안):** 재도전 준비가 부활 전에 오류나 실패로 끝나면 `AbortRun`→IDLE이 되는데, `IsEligible`이 살아 있는 플레이어만 받아 새 판이 시작되지 않을 수 있다(소스 추론). 회차 1부터 같은 구조이고 빈 방이라 일어날 가능성은 낮다. V29 ③은 카드 선택 경로만 시험했다. 등록 여부는 planner가 정한다.
2. `SpawnNpc`는 앞선 `ClearNpc`에 기댄다. 회차 3 상점이 다시 쓸 때 주의한다.
3. `Cards`가 Run 종료 전까지 남는 것은 화면·동작 영향이 없다. 사용자 확인 대상이 아니다.
4. 다중 접속·모바일·실제 맵 전환은 NOT_RUN이다.

**REV-StageRun-N05 — 문서 정리(회차 종료 때 planner·메인)**

- Plan 상단 상태·회차 표 ⑤가 아직 "구현 지시 대기"다. T01(탐험 몫)·T02~T05 닫음 표시가 필요하다.
- Feature의 Run 시작 설명을 카드부터로 바꾼다. 이 WorkRecord의 머리(상태·재개 지점)도 회차 1 기준이다.
- run.md의 "작업 트리 깨끗"은 지금 맞지 않다.

**사용자 확인**

- **지금 결정:** RoomCardData의 UseService 1→0을 다음 [code]에 포함할지(권장: 포함).
- **재수정 뒤 V11:** Plan 회차 2 V11 1~6에 다음을 더한다.
  1. 카드 이름·설명 문구(설명이 단어 중간에서 줄이 바뀐다: "얻/습니다")
  2. 아이콘 색. 전투 검 아이콘이 공격 버튼 검과 헷갈리는지, 안식처 파랑 포션(스크린샷 없음)
  3. NPC 방향(FlipX 끔)과 바닥 높이
  4. 승리 뒤 카드 팝업 배경에 죽은 몬스터가 남는 것
  5. 대화창 위치(화면 위쪽)
  6. 레벨업 토스트와 카드 팝업 겹침
  7. "재도전" 실제 마우스 클릭

**reviewer가 검사하지 않은 범위:** Maker 실행, `ui_lint` 재실행(tester 기록 오류 0·경고 40 사용), RunGroup 사각형 재계산, 고해상도 화면. 스크린샷은 599×337 원본을 확대해 봤다.

**다음 담당:** 메인(UseService 결정 확인) → `msw-coder`(V34-F01, N04, 재저장 파일 정리) → 메인 `[StageRun][code]` 커밋(재저장 파일과 내용을 메시지·WorkRecord에 적음) → `msw-tester`(위 4항) → `msw-reviewer` → 사용자 V11.

### 2026-12-02 reviewer — 회차 2-1 리뷰 (대상 [code] ee53b15)

**판정: WAITING.** 2-1 수정 세 가지(V34-F01·N04·카드 줄바꿈)는 맞다. 확정 결함은 없다. 다만 화면 근거를 보다가 **새 Play마다 무작위 결과가 같은 순서로 나올 가능성**을 찾았다. R14·R16 판정에 필요한 tester 확인 1건이 남았고, 그다음이 사용자 V11이다.

**버전·범위**

- HEAD ee53b154…, 트리 71b5c1d0…, 부모 fc81142. 위임 값과 같다. 미커밋은 run.md와 이 WorkRecord(tester 2-1 절)뿐이다.
- fc81142→ee53b15 변경은 9개 파일이다. 제품 7개는 아래 표의 범위 안이고, 나머지 2개는 run.md와 이 WorkRecord다.

| 파일 | blob |
| --- | --- |
| RunManager | e906183cd5c8 |
| RunScreenController | 156498cf8993 |
| RoomCardData.csv | e561bf6e709a |
| RoomCardData.userdataset | 2da2ce50d41f |
| NPCs.directory | 45d5ccc24520 |
| map01 | e1bce0e84b91 |
| RunGroup | 320cdde868d2 |

**수정 판단**

| 항목 | 판단 | 근거 |
| --- | --- | --- |
| V34-F01 | **닫음** | `GetGroundY`가 NPC x에서 아래로 `Raycast`해 발판 양 끝점으로 높이를 구한다. 0.58 고정값·몸체 없음. 못 찾으면 `SpawnNpc` false → `RunPrepare` false → `AbortRun` |
| 화면(5배 확대) | 닿음 | 마야 `141315_684`(coder), 밍밍부인 `141434_656`·`141832_726`, 리나 `141854_104`. 세 명 모두 발·옷자락 끝이 플레이어 발과 같은 높이의 잔디에 닿는다 |
| 마야 화면 | 충분 | tester 화면은 없다. coder 화면과, tester가 ee53b15에서 잰 마야 y 0.58·발판 0.58000004를 함께 본다 |
| 리나 화면(가중치 조작) | 약해지지 않음 | 조작은 누가 뽑히는지만 바꾼다. 위치·그림은 같은 `SpawnNpc`를 지난다. 이 근거를 자연 추첨 근거로는 쓰지 않는다(자연 등장 기록은 회차 2 QA V34) |
| N04 | **닫음** | 커밋의 RootDesk 전체에서 `failNextPrepare` 0건. `StartRun`·`RunPrepare`의 pcall과 busy 해제, `AbortRun`은 그대로다. V29 ③의 실행 근거는 fc81142 시험이고 ee53b15는 소스 대조다 |
| 카드 줄바꿈 | 승인 범위 안, 적절 | 사용자 "함께 고치기 (추천)". 단어는 그대로이고 줄 위치만 정했다. 커밋 뒤 tester 화면 `141759_834`에서 세 카드 모두 단어 사이에서 끊긴다. 화면에 역슬래시 n이 없다 |
| 재저장 4개 | 지난 분류와 같음 | map01 기본값 8개, NPCs.directory 버전 표기, RunGroup(fc81142와 빌더 비교 값 차이 0, 32/32, 원문 줄 6130/6130), RoomCardData UseService 0(사용자 "0으로 커밋에 포함 (추천)"). 커밋 메시지·WorkRecord에 파일·내용·결정이 적혀 있다 |

**확인 필요 — V20·V23 새 Play 사이 무작위(R14·R16, 결함 후보)**

- **관찰:** 서로 다른 Play의 Stage 1 첫 보물이 네 번 모두 +48이다.

  | 실행 | Stage 1 카드 | 첫 보물 |
  | --- | --- | --- |
  | 11-30 coder(`160019_224`·`160029_329`) | 전투·보물·전투 | +48 |
  | 11-30 tester(`160948_896`·`161115_085`) | 전투·보물·전투 | +48 |
  | 12-02 coder(`141315_684`) | 프로브로 강제 | +48 |
  | 12-02 tester(`141832_726`) | 전투·보물·안식처(자연 여부 기록 없음) | +48 |

- 범위가 30~60(31가지)이라 네 번이 우연히 같기는 어렵다. 값이 48인 것 자체는 정상이다.
- **추정 원인(미확인):** `RunCatalog`의 뽑기는 모두 `math.random`이고(299·318·337·343·357행), 프로젝트에 시드 설정이 없다. Lua 5.3은 시드를 주지 않으면 실행마다 같은 순서를 낼 수 있다.
- **반대 근거:** 첫 보물 NPC는 coder 마야, tester 리나로 달랐다. 프로브가 난수를 더 썼는지는 기록으로 알 수 없다.
- 기존 V20·V23은 한 Play 안의 분포만 봤다. 새 Play 사이는 기준에 없었으므로 두 PASS는 분포 근거로만 인정한다.
- **tester 확인 조건:** ee53b15에서 새 Play를 3번 한다. 프로브로 난수를 쓰지 않고 매번 Stage 1 카드와 첫 보물 금액·NPC를 로그로 적는다. 보물 카드가 없으면 카드 순서만으로 비교한다. 스크린샷은 필요 없다. 공개 월드의 새 방은 NOT_RUN으로 적는다.
  - 세 번이 다르면: 이 항목을 닫고 사용자 V11로 간다.
  - 세 번이 같으면: **V20-F01**로 확정한다(R14·R16·R19). 기대 결과는 "Play를 새로 시작할 때마다 카드·보물·NPC가 달라질 수 있음"이다. 같은 승인 범위에서 coder가 고친다. 네이티브 후보는 `_UtilLogic:RandomDouble()`·`RandomIntegerRange(min, max)`다(고정 순서가 아닌지 coder가 확인).
- `MonsterAttackComponent`(82·106행)도 `math.random`을 쓴다. 이 회차 밖의 기존 코드라 같이 고칠지는 확정 뒤 사용자에게 묻는다.

**NOT_RUN 판단(회차를 막지 않음)**

- 발판 없는 경로의 실제 판 중단: map01의 NPC 자리에는 발판이 있고, `GetGroundY`가 nil을 내는 것은 프로브로 확인했다. 그 뒤 `AbortRun`은 V29 ③에서 실행한 경로다. 추적으로 둔다.
- 레벨업 토스트와 카드 팝업 겹침: 사용자 V11과 BattleResult-T06.
- V22 다른 사용자, V30 파일 바이트, V32 나머지, V33, 다중 접속·모바일: 지난 리뷰의 처리 그대로다.

**비차단 메모:** `RunManager` 303행 `local npc =_SpawnService` 띄어쓰기. 다음에 이 파일을 고칠 때 함께 정리한다.

**사용자 V11 최종 목록(PC Maker, 위 tester 확인 뒤)**

1. Play를 누르면 Stage 1 카드 3장이 뜬다. 이름·설명 문구와 아이콘 색이 괜찮은지, 전투 검이 공격 버튼 검과 헷갈리지 않는지 본다.
2. 전투 카드를 골라 이긴다. 승리 팝업 "다음 Stage"를 누르면 카드 팝업이 뜬다. 뒤에 쓰러진 몬스터가 남는 것, 레벨업했다면 토스트와 카드 팝업이 겹치는 것이 괜찮은지 본다.
3. 카드 팝업 아래의 HP가 전투에서 깎인 값 그대로인지 본다.
4. 보물 카드를 고른다. NPC가 바닥에 서서 플레이어 쪽을 보는지, 대화창이 화면 위쪽에 있는 것이 괜찮은지 본다. "다음"을 누르면 카드 팝업에 레드 메소 합계가 보인다.
5. 안식처 카드를 고른다. HP가 최대치의 절반만큼 회복되는지 본다(최대 HP를 넘지 않음).
6. 쓰러져서 결과 화면을 본다. 레드 메소가 "사라짐"으로 나오는지 본다. "재도전"을 실제 마우스로 눌러 한 번에 되는지, HP가 가득 차고 메소 0으로 Stage 1 카드부터 시작하는지 본다.
7. Stop 뒤 다시 Play를 두세 번 한다. Stage 1 카드가 매번 똑같지 않은지 본다.
8. (선택) 10 Stage를 끝까지 해 보고 회복량·보상 난이도를 알려 준다.

원하는 카드가 안 나오면 다음 탐험 Stage나 재도전에서 본다. UseService·훅 제거·설명 줄바꿈 끊김은 해결되어 목록에서 뺐다. NPC 뜸도 해결됐고 4번에서 눈으로만 한 번 본다.

**추적:** StageRun-T10 제안(쓰러진 뒤 재도전 준비 실패, 소스 추론), `SpawnNpc`가 앞선 `ClearNpc`에 기댐, 발판 없는 경로, 위 NOT_RUN 항목, T06~T08 유지.

**REV-StageRun-N05 — 회차 종료 때 planner·메인이 정리할 문서(지난 목록에 추가)**

- Plan: 상단 상태·회차 표 ⑤·시작 조건 2, 회차 2 결과(fc81142→ee53b15, V34-F01·N04), T01(탐험 몫)·T02~T05 닫음, 새 추적. V20에 새 Play 사이 비교를 넣을지 정한다.
- Feature: Run 시작은 카드부터, 보물·안식처·NPC·레드 메소·HP 유지, 카드 설명의 줄바꿈 표시(역슬래시 n) 쓰는 법.
- 로드맵·Plans README의 회차 상태, AssetList의 "사용 예정"→사용.
- 이 WorkRecord 머리와 run.md의 갱신일·"리뷰 결과" 줄이 회차 1 기준이다.

**reviewer가 검사하지 않은 범위:** Maker 실행, 난수 시드의 실제 동작, `ui_lint`(이번 화면 값 변화 0), 고해상도 화면.

**다음 담당:** 메인 → `msw-tester`(새 Play 3번 비교만) → 다르면 사용자 V11, 같으면 `msw-coder`(V20-F01) → tester → reviewer.

### 2026-12-02 reviewer — 회차 2-2 리뷰, 회차 2 전체 판정 (대상 [code] 149a1c1)

**판정: WAITING.** 열린 결함은 0건이고 재수정도 필요 없다. 회차 2 전체(R14~R19·R23~R25)에서 남은 필수 항목은 **사용자 V11**뿐이다. 사용자가 수락하면 회차 2를 READY로 끝낼 수 있다.

**버전·범위**

- HEAD 149a1c18…, 트리 973f5868…, 부모 ee53b15. 위임 값과 같다. 미커밋은 run.md와 이 WorkRecord뿐이다.
- 제품 변경은 RunCatalog(1a61a0eb13bd) 5곳, MonsterAttackComponent(2aced31cddb7) 2곳의 난수 호출 교체뿐이다. 재저장 파일은 없다.
- MonsterAttackComponent는 회차 범위 밖이지만 사용자가 2026-12-02 "함께 고치기 (추천)"으로 승인했고, 커밋 메시지에 적혀 있다.

**V20-F01 — 닫음**

| 확인 | 결과 |
| --- | --- |
| 원인 | 맞음. coder가 두 Play의 `math.random()` 네 값이 같음을 쟀고, tester가 ee53b15 새 Play 3번이 모두 같음을 확인했다 |
| `RandomDouble()` | 네이티브 정의 "0.0~1.0, 1.0 제외". 가중치 추첨(`roll - Weight < 0`), `SelectPattern`(`pick < accumulated`), `SelectRandomCell`(`floor(unit*3)+1`)이 모두 0 이상 1 미만을 전제하므로 맞다 |
| `RandomIntegerRange(min, max)` | 정의 "min·max 포함". 이전 `math.random(min, max)`와 같다. coder 60회에서 30과 60이 모두 나왔고 범위 밖·비정수는 0이다 |
| 빠진 난수 사용처 | 없음. 커밋의 RootDesk에서 `math.random` 0건, 새 함수 호출은 위 7곳뿐이다 |
| 규칙·수치 | 바뀐 것 없음. 식·가중치·순회가 그대로다 |

**Play E=A, G=F의 카드가 같은 것: 우연으로 본다(tester 결론 동의, 근거는 보충)**

- 순서를 구분한 카드 조합은 tester가 적은 16가지가 아니라 **24가지**다(16은 30회 뽑기에서 실제로 나온 수다). 두 Play가 같을 확률은 약 4.3%다.
- 7번의 Play(21쌍)에서 두 쌍 이상 같을 확률은 약 19%다(reviewer 계산). 드문 일이 아니다.
- coder 5번을 합치면 coder 1=B, coder 2=C도 카드가 같다. 그러나 이 두 쌍은 보물·NPC가 달랐다(+50 마야/+54 리나, +54 리나/+60 밍밍부인). F와 G도 첫 공격 패턴부터 다르다. 고정 순서라면 뒤 값도 같아야 하므로 시드 반복이 아니다.
- A와 E는 뒤 값을 비교한 기록이 없다. 위 근거로 충분해 다시 시험하지 않는다.

**결과 팝업 "다음 Stage" 실제 클릭 불발: 제품 결함 근거 없음, V11에서 확인**

- 클릭이 오면 `OnClickResult`가 요청하고 로그를 남긴다. 로그가 0이라 버튼 이벤트가 오지 않았거나, 앞 조건(여는 연출 0.15초·1초 재요청 대기)에 걸린 것이다. tester 기록만으로 둘을 가를 수는 없다.
- `UIPopup`은 e8fb8c8(회차 1) 이후, PopupGroup·ToastGroup은 9350bf7 이후 바뀌지 않았다. 같은 버튼을 회차 1 tester가 실제 클릭으로 여러 번 눌렀고, 사용자도 회차 1 V11에서 다음 Stage로 넘어갔다.
- 회차 2에서도 fc81142 tester가 승리 팝업·상점 "다음"의 실제 클릭을 기록했다. 그 뒤 화면 쪽 변경은 카드 설명 `BreakLines`뿐이고 RunGroup 값 차이는 0이다.
- 팝업 위를 덮을 수 있는 그룹: 승리 대기(CLEAR) 때 RunGroup은 루트가 꺼지고, 암전 덮개는 투명도 0이면 꺼진다. 레벨업 토스트는 약 2초 뒤 꺼진다.
- 남는 가능성은 레벨업 토스트가 떠 있는 약 2초 동안 버튼이 안 눌리는 경우다. 버튼 영역과의 실제 겹침은 재지 않았다. V11 2번에서 본다.
- 시뮬 불발 증상은 "재도전"에서도 같았고, 그때 사용자의 실제 마우스는 한 번에 눌렸다.

**NOT_RUN 판단(회차를 막지 않음, PASS로 올리지 않음)**

| 항목 | 처리 |
| --- | --- |
| special.random 칸의 Play 간 비교·3칸 분포 | 추적. 같은 함수의 패턴 선택이 Play마다 달랐고, 칸 계산식은 그대로다. 나온 칸은 1·2이고 3은 관찰하지 못했다 |
| 패배 흐름 | 막지 않음. fc81142에서 실행했고 관련 코드가 그 뒤 바뀌지 않았다. V11 6번에서 본다 |
| 결과 팝업 실제 클릭 | V11 2번 |
| 공개 서버 난수 | 추적(출시 전 공개 월드 확인 때) |
| 토스트와 카드 팝업 겹침 | V11 2번, BattleResult-T06 |

**회차 2 전체**

| ID | 판정 | 근거 |
| --- | --- | --- |
| R14·R15 | 충족 | V20(분포는 2-2에서 다시 측정, 새 Play 비교 포함)·V21·V22. 다른 사용자 위조는 NOT_RUN |
| R16·R17·R18 | 충족 | V23(2-2 재측정)·V24·V26 |
| R19 | 충족 | V34, V34-F01 닫음(ee53b15) |
| R23·R24·R25 | 충족 | V25·V27·V29. 오류 주입은 fc81142 실행, 훅 제거 뒤는 소스 대조 |
| 결함 | 모두 닫음 | V34-F01, V20-F01. 정리 N04 닫음 |

QA는 fc81142 전체, ee53b15·149a1c1 변경분으로 나뉜다. 사이 변경이 NPC 높이·카드 줄바꿈·훅 제거·난수 호출뿐이라 앞 버전 근거를 이어 쓸 수 있다.

**사용자 V11 최종 목록(PC Maker)** — 2-1 절의 목록을 이것으로 대신한다.

1. Play를 누르면 Stage 1 카드 3장이 뜬다. 문구와 아이콘 색이 괜찮은지, 전투 검이 공격 버튼 검과 헷갈리지 않는지 본다.
2. 전투 카드를 골라 이긴다. 승리 팝업 "다음 Stage"를 **실제 마우스로 눌러 한 번에 넘어가는지** 본다. 레벨업 알림이 떠 있을 때 바로 눌러도 되는지 본다. 이어서 뜨는 카드 팝업에서 알림이 겹치거나 쓰러진 몬스터가 뒤에 남는 것이 괜찮은지 본다.
3. 전투 중 머쉬맘의 공격 순서가 판마다 다른지, 예고·회피·가드·패링이 전과 같이 되는지 본다.
4. 카드 팝업 아래 HP가 전투에서 깎인 값 그대로인지 본다.
5. 보물 방에서 NPC가 바닥에 서서 플레이어 쪽을 보는지, 대화창 위치(화면 위쪽)가 괜찮은지 본다. "다음" 뒤 카드 팝업에 레드 메소 합계가 보이는지 본다. 안식처에서는 HP가 최대치의 절반만큼 회복되는지 본다(최대 HP까지).
6. 쓰러져서 결과 화면을 본다. 레드 메소가 "사라짐"인지, "재도전"이 실제 마우스로 한 번에 눌리는지, HP 가득·메소 0·Stage 1 카드로 시작하는지 본다.
7. Stop 뒤 Play를 두세 번 다시 한다. Stage 1 카드·보물 금액·NPC가 매번 똑같지 않은지 본다. 가끔 카드가 같은 것은 정상이다.
8. (선택) 10 Stage를 끝까지 해 보고 회복량·보상 난이도를 알려 준다. 참고: tester 자동 입력은 방어 없이 싸워 첫 전투 뒤 HP가 4까지 줄었다.

**추적:** special.random 칸 분포, 공개 서버 난수, 발판 없는 경로의 실제 판 중단, V22 다른 사용자, V30 파일 바이트, V32 나머지, V33, 다중 접속·모바일, StageRun-T10 제안, `SpawnNpc`의 `ClearNpc` 의존, T06~T08. 비차단 메모(RunManager 303행 띄어쓰기)는 그대로다.

**N05에 더할 것(지난 목록에서 달라진 것만)**

- Plan 회차 2 결과에 149a1c1과 V20-F01, 공격 난수 범위 확대(사용자 결정)를 적는다. V20에 "새 Play 사이 비교"를 넣는다.
- 2단계 Feature(CombatCore)에 공격 패턴·칸 난수가 `_UtilLogic` 난수임을 적는다.
- 난수는 `math.random` 대신 `_UtilLogic`을 쓴다는 규칙을 구현 원칙이나 EnvGuides에 둘지 사용자·메인이 정한다.

**reviewer가 검사하지 않은 범위:** Maker 실행, 공개 서버, ToastGroup·PopupGroup 버튼 사각형 겹침, 고해상도 화면.

**다음 담당:** 메인 → 사용자 V11. 수락하면 planner가 N05를 정리하고 메인이 `[StageRun][review]`로 회차 2를 끝낸다. 결함이 나오면 같은 승인 범위에서 coder → tester → reviewer로 다시 돈다.

### 2026-12-04 reviewer — 회차 3 리뷰 (대상 [code] c8d0dcd)

**판정: CHANGES_REQUIRED.** 결함은 1건이다(**StageRun-V40-F01** 승리 팝업 구분선 겹침). 그 밖의 구현은 Plan 회차 3의 범위·값과 맞다. `_UtilLogic` 난수 규칙, 서버 권한 구매 검증, 판 한정 효과 초기화에서는 결함을 찾지 못했다. 재수정 뒤 tester 재확인(아래 표의 "READY 전 필요")과 사용자 V11이 남는다.

**버전·범위**

- HEAD `c8d0dcd12ccad654ad4c0e2031fc06b4196d8c27`, 트리 `7c4a44483413876d262002c7cb948399cd558c42`, 부모 1986cdb(트리 7cf7eb1f…). 위임 값과 같다.
- `git diff c8d0dcd -- ui map RootDesk`가 비어 있다. 작업 트리의 제품 파일은 커밋과 같다.
- 미커밋은 세 파일이다. run.md, 이 WorkRecord(tester QA 절 61줄 추가뿐), skills-lock.json(범위 밖, SHA-256 2cece13e…a252fa07, 커밋 제외 유지).
- map01.map은 회차 3 커밋에서 바뀌지 않았다. 작업 트리 SHA-256은 bbcb76fd…8236이다.
- 제품 변경 14개(c8d0dcd blob 앞 12자):
  - 스크립트: RunManager ed61a44bb650, RunCatalog 60bac4aaab35, RunScreenController bc6351a0572b, MonsterManager 2caae5a5d381, PlayerCombatComponent afa263d9f0a5, PlayerHealthComponent 49e242526be1, PlayerLevelComponent 4ca81d6b84d5, UIPopup eebde1052935
  - 표: ShopItemData.csv 230b2c229341, ShopItemData.userdataset 46bbd7e03d85, TreasureRewardData.csv 6351fcacb3d6, RunRuleData.csv 6527baca3dd8, RoomLineData.csv bcce7229db27
  - 화면: RunGroup.ui 05711c99467e
- 범위 밖 변경과 Maker 재저장분은 없다. 새 스크립트가 없어 `.codeblock` 변경도 없다.
- `ShopItemData.userdataset`은 dataset.md의 수동 생성 양식과 맞다. EntryKey와 id가 같고, CoreVersion 26.11.0.0은 `Environment/config`와 같다.
- QA는 같은 버전이다. tester가 시작·종료 때 HEAD·트리·map01 SHA를 확인했고, 되돌린 뒤 처음부터 다시 했다. 2026-12-02 첫 시도 근거는 쓰지 않았다. coder 근거는 커밋 전 작업 트리(같은 내용으로 커밋)이며 독립 근거로 세지 않는다.

**map01 발판 손실(2026-12-02 20:26:26) — 제품 결함 근거 없음**

- 커밋의 map01에는 발판이 있다. tester Play에서 발판 13, `GetGroundY` 0.58000004를 쟀고, Play 8번 모두 Stop 뒤 SHA가 같았다.
- 원인(Play가 켜진 채 끊긴 뒤 Maker 전체 저장)은 추정이고 확정하지 못했다. Maker 재현 시험은 요청 범위 밖이라 하지 않는다.
- 추적 제안(planner가 번호를 붙임): 담당이 Play 중 끊기거나 Maker가 범위 밖 파일을 저장하면, 커밋 전에 map01 SHA와 발판 수를 대조한다(지금 메인이 하는 방식).

**결함 StageRun-V40-F01 — 승리 팝업 구분선이 마지막 줄을 가로지름(R26·V44)**

- **사실:** tester 캡처 `maker_play_20261204_130248_055.png`(4배 확대)에서 6줄(승리 / 상대 / 획득 EXP / 레드 메소 +20 / Lv 변화 / 레벨 업!) 중 "레벨 업!" 윗부분을 구분선이 가로지른다. 사용자도 같은 관찰을 확인했다.
- **원인:** R26이 `PlayerLevelComponent.ShowBattleResult` 문구에 한 줄을 더해, 레벨업이 있는 승리는 최대 6줄이 됐다. 팝업 .ui와 `UIPopup`의 크기는 그대로다. coder는 "글자 수 계산만" 했고 화면을 보지 않았다. 5줄 화면에서도 겹쳤는지는 비교하지 않았다.
- **결함으로 분류한 근거:**
  1. V44 기대 결과 "의도하지 않은 겹침 0"에 어긋난다.
  2. 이번 회차의 변경(줄 추가)이 만든 겹침이다.
  3. Plan 회차 3 중단 조건은 "줄·크기 조정만으로 풀리지 않을 때"만 멈추라고 한다. 크기 조정으로 풀리는 겹침은 구현 몫이다.
  4. Plan의 사용자 V11 목록(1~6)에 이 겹침은 없다. coder 개발 절의 V11 제안에만 있다. 글자는 읽히지만 기준은 "겹침 0"이다.
- **수정 범위(승인 범위 안, R26):**
  - 승리 팝업의 6줄이 구분선·버튼과 겹치지 않게 한다. 팝업 .ui는 UIBuilder로만 고치며, 메시지 영역·구분선 위치·패널 높이·글자 크기·줄 간격 중 가장 작은 변경을 고른다.
  - 문구·줄 순서·지급 값은 바꾸지 않는다.
  - 같은 팝업을 쓰는 정지 팝업(`Open`) 모양이 함께 바뀌는 것은 괜찮다(게임 안 경로 없음, BattleResult-T03). 결과 팝업 버튼 위치와 `ResultPanelOffsetY`(230)와의 관계는 확인한다.
  - 6줄과 4줄(최종보스처럼 메소 줄이 없고 레벨업도 없는 경우) 모두 맞아야 한다.
- **수정 뒤 확인:** 바뀐 팝업 .ui와 RunGroup의 `ui_lint` 오류 0, 6줄 화면 캡처.

**판단을 요청받은 항목**

1. **상점 ShopPanel(Plan의 DialogPanel 재사용과 다름) — 허용.**
   - Plan 책임 위치 표와 회차 2 메모("이 패널로 옮긴다")는 구현 방법 안내다. 요구 R20의 화면 요소(NPC·대사 두 줄·상품 3종·보유 레드 메소·다음 상대·나가기)는 모두 있다.
   - 같은 RunGroup 안이고 같은 테마·버튼 틀이다. 새 에셋·규칙이 없고, 입력 차단 출처 `roomselect`를 함께 쓴다. DialogPanel 동작은 바뀌지 않았다. 중단 조건(겹침 해결 불가)에도 해당하지 않는다.
   - 함께 늘어난 표시는 상점의 내 HP와 `BuildShopNext`의 보스가 아닌 다음 Stage 분기다. 비보스 분기는 지금 표에서는 나오지 않는다. HP는 포션 "HP 가득" 이유를 보이는 작은 보조 표시라 범위 이탈로 보지 않는다.
   - planner가 Plan 회차 3 결과에 "다르게 한 점"으로 적는다. 화면 모양은 V11 1번에서 본다.
2. **`_UtilLogic` 난수 규칙(구현 원칙 §5) — 충족.**
   - 커밋의 RootDesk에서 `math.random`은 0건이다.
   - 새 난수 사용처는 `RollTreasure` 한 곳(`RandomDouble` 가중치, `RandomIntegerRange` 양 끝 포함)이고 ServerOnly다. `PickNpc`·`DrawCards`는 그대로다.
   - 한 Play 분포(보물 800회 73.4·13.6·13.0%, NPC 400회 132·135·133)와 새 Play 비교(V35·V41, 4~5번)가 모두 있다.
3. **서버 권한 구매 검증 — 충족.**
   - `RequestBuy`는 `@ExecSpace("Server")`이고 클라이언트는 토큰·상품 id·구매 번호만 보낸다.
   - 서버 확인 순서: `senderUserId` 소유자 → SHOP 단계 → PopupToken → 번호 → 서버 표의 상품 → 한도(RUN·STAGE) → 보유액(`RedMeso < 가격`이면 거부, 같으면 구매) → 포션 HP 가득. 모두 통과할 때만 횟수·차감·효과·소리를 한 번씩 처리한다. 거부 때 값은 바뀌지 않는다(번호 기록만 갱신, N07).
   - 가격·효과·한도·소리는 서버가 검증한 표(`ValidateShop`)에서만 읽는다. 클라이언트 `ReadShopRows`는 표시용이다. 표가 무효면 서버가 판 시작을 거부하므로 표시와 처리가 갈라질 길이 없다.
   - 효과를 읽는 `GetHitCountBonus`·`GetDamageTakenRate`는 ServerOnly이고 소유자에게만 값을 준다. 호출부 `DoAttack`·`ResolveIncomingDamage`도 ServerOnly다.
   - 다른 사용자 위조는 NOT_RUN(T16)이다. 소스상 첫 검사가 sender다.
4. **판 한정 효과 초기화 — 충족.**
   - `ResetRunEffects` 한 곳이 보정(타수·받는 피해·최대 HP), 구매 기록, 지급 기록, 대기 소리, 구매 번호, RedMeso, ShopNext·ShopBought를 비우고 최대 HP를 표 값으로 되돌린다(현재 HP는 상한까지 줄임).
   - 호출처는 `BeginNewRun`, `EndRun`, `ClearRunValues`(AbortRun·StartRun 실패·OnBeginPlay), `OnEndPlay`다.
     - `BeginNewRun`: `PrepareEmptyRoom`의 `PlacePlayer`가 HP를 채우기 전에 부른다.
     - `EndRun`: 결과 레드 메소를 계산한 뒤 부른다.
     - AbortRun·StartRun 실패: `_T.owner = nil`을 `ClearRunValues` 뒤로 옮겨 최대 HP 원복이 소유자에게 닿는다.
   - 판 안에서 쓰러지면 `EndRun("FAILURE")`가 먼저 오므로 보정이 남은 채 부활하는 경로가 없다. tester NOT_RUN "최대 HP 보정 뒤 사망·부활"은 소스로 닫는다.
   - 접속 종료는 AbortRun을 거치고, 다시 접속하면 `PlayerHealthComponent.OnBeginPlay`가 표 값을 쓴다.
   - 포션(STAGE 한도)은 상점 준비와 떠날 때 비우고, 장비(RUN 한도)는 판 동안 이어 간다.
5. **R31(T10)·T14 — 소스 대조로 맞음.**
   - R31: AbortRun이 쓰러진 소유자를 `recoverOwner`로 적는다 → `IsEligible`이 그 소유자를 받는다 → StartRun → BeginNewRun → PrepareEmptyRoom → `PlacePlayer`(부활·HP 가득) → 시작에 성공하면 기록을 지운다. 실행 재현은 NOT_RUN이다(Plan V45가 소스 대조를 허용).
   - T14: `SpawnNpc`가 먼저 `ClearNpc`를 부른다. 띄어쓰기 메모도 고쳤다. 둘 다 닫는다.
6. **상점 NPC 마야 편중 — 결함 아님, 사용자 관찰로 넘김.**
   - 기록 11번: 마야 7, 리나 4, 밍밍부인 0.
   - 세 명이 같은 확률이면 특정 한 명이 7번 이상 나올 확률은 약 4%, 세 명 중 누구든 7번 이상은 약 11%다. 세 칸 카이제곱은 p≈0.035지만, 보고 나서 고른 관찰이라 근거는 이보다 약하다.
   - `PickNpc`는 방 NPC와 같은 함수다. 서버 400회·300회 분포가 균등했고 새 Play마다 값이 달랐다. 상점만 다르게 고르는 코드는 없다.
   - 원하면 tester가 새 Play 10번 정도 상점 NPC만 더 기록한다(선택).
7. **위조 프로브가 정상 구매를 막은 시험 오염 — 제품 결함 아님(N07).**
   - 서버 번호는 판 단위로 비우고, 클라이언트 번호는 접속 동안 계속 커진다.
   - 번호는 소유자만 보낼 수 있어 다른 사람이 막을 수 없고, 정상 클라이언트에서는 생기지 않는다.
   - 오염 뒤 Stage 9 구매는 더 큰 번호로 직접 호출한 근거이며, V36 근거로 그대로 인정한다.

**요구별**

| ID | 판정 | 근거 |
| --- | --- | --- |
| R20 | 충족(실제 클릭은 V11) | V35·V36·V37·V42, "준비 중" 코드 0건(T01 상점 몫 닫음) |
| R21 | 충족 | V38·V39, 위 4 |
| R22 | 충족 | 표 그대로, ShopNext "중간보스/최종보스 머쉬맘" |
| R26 | **결함 V40-F01** | 지급 20·40·0·패배 0, 전투 id당 1번은 충족. 팝업 한 줄이 구분선과 겹침 |
| R27 | 충족 | V41, 결과 줄 = 실제 적용 |
| R28 | 충족(편중은 관찰) | V35·V45, 위 6 |
| R29 | 충족(실제 소리는 V11) | V47 로그 |
| R30 | **근거 부족** | tester V48 NOT_RUN, coder 캡처뿐 |
| R31 | 충족(소스) | 위 5 |

**NOT_RUN 분류**

| 항목 | 분류 | 이유·방법 |
| --- | --- | --- |
| V48 결과 빈 칸 | **READY 전 필요(tester)** | R30의 독립 근거가 없다. 실패 결과 화면 캡처 1장 또는 글자 값 프로브와 겹침 확인 |
| V43 데이터 오류 | **READY 전 필요(tester)** | 새 `ValidateShop`, 바뀐 `ValidateTreasure`·`ValidateLines`·규칙 3값. 제품 파일을 바꾸지 않고, 서버에서 검증 함수에 잘못된 행을 넘기는 프로브(회차 2 V30 방식)로 경고와 nil을 확인한다. 파일 바이트 시험은 계속 NOT_RUN(T15) |
| V44 `ui_lint` | **READY 전 필요(재수정 coder 또는 tester)** | 이번 QA에서 독립 실행이 없다. reviewer는 .ui 경로 셸 실행이 가드에 막혀 돌리지 못했다. 바뀐 팝업 .ui와 RunGroup 둘 다 |
| V38 13타 실제 피해 | READY 전 권장(tester, 같은 Play) | 근거가 시전 로그 `count=13`뿐이다. 공격 한 번에 몬스터 HP가 13 줄어드는지 로그 하나로 본다 |
| 실제 마우스 클릭(구매·나가기·카드·결과·재도전) | 사용자 V11 | Maker 입력 시뮬 문제. 핸들러 연결은 소스 대조만 했다(`OnBeginPlay`의 `ConnectEvent` 4개, boot bound 로그 조건에 포함). 로그 값은 QA 절에 적혀 있지 않다 |
| V38 저스트 뒤 13타 여유 재측정 | 자료. V11 2번 체감, 추적 | 판정 기준이 아니다 |
| 회차 1 F01·F02 전용 회귀 | 사용자 V11 | 관련 코드(`CombatInputController`·`MonsterAttackComponent`)는 바뀌지 않았다. `DoAttack`은 타수만 바뀌었다. 자연 플레이에서 문제 없었다 |
| 잔액 경계·포션 세 번째·다음 상점 한도·결과 다시 열기 지급 | 소스와 coder 근거로 닫음 | 위 3·4, `rewarded[battleId]` 확인 |
| 최대 HP 보정 뒤 사망·부활 | 소스로 닫음 | 위 4 |
| 다른 사용자·다중 접속·모바일 | 추적 T16 | — |
| 실제 소리, Stage 9 상점 화면 | 사용자 V11 3번·1번 | — |

**정리 메모(비차단)**

- **N06:** `RunScreenController.OnBeginPlay`의 `self.kindTint ={`. 이번 회차가 관계없는 줄의 띄어쓰기를 바꿨다(구현 원칙 §3). 재수정 때 `= {`로 되돌리면 된다.
- **N07:** 위 7. 서버 구매 번호의 의도(판 단위 단조 증가)를 Feature에 한 줄 적는다.
- **N08:** `ApplyTreasure`의 MAX_HP 분기는 `AddMaxHp`가 소유자 무효로 그냥 돌아온 뒤 `self._T.owner.PlayerComponent`를 바로 읽는다. `PrepareStage`가 소유자를 먼저 확인하므로 지금 경로에서는 생기지 않는다. 고치지 않아도 된다.
- **문서 정합(회차 종료 때 planner·메인):**
  - 오래된 칸: Plan 상태 줄("coder 시작 전"), 이 WorkRecord의 머리·재개 지점·역할 간 인계(회차 2 기준), run.md의 요청·승인·원본 연결·실행 주체 칸.
  - Plan 회차 3 결과에 적을 것: ShopPanel·상점 HP 표시, `ShopItemData` 3행 초과 거부, `[VRF] PlayerHealth damage` 로그.

**다음 담당**

1. **coder:** V40-F01만 고친다(N06은 선택). Maker 편집 모드로 인계하고 map01 SHA를 확인한다.
2. **tester:** 재수정 버전으로 V40-F01(6줄·4줄 화면), V44 `ui_lint`, V48, V43 함수 프로브, V38 13타 피해를 본다. 바뀐 파일과 관계없는 회차 3 PASS는 다시 하지 않는다.
3. **reviewer:** 같은 범위로 다시 판정한다. 그 뒤 사용자 V11이다.

**사용자에게 물을 것**

- V40-F01을 이번에 고칠지(추천), 아니면 그대로 두고 V11에서 수락할지. 그대로 두면 판정은 WAITING이 되고 V44 한정으로 적는다.
- (선택) 상점 NPC를 새 Play로 더 기록할지.

**사용자 V11 추가 항목(재수정 뒤, Plan 1~6에 더함):** 상점 화면 모양(별도 패널, HP 표시), 승리 팝업 6줄, 상점·카드·결과·재도전의 실제 마우스 클릭, 상점 NPC가 고르게 나오는지, 검(13타)을 산 뒤 저스트 반격 체감.

**reviewer가 검사하지 않은 범위:** Maker 실행, `ui_lint`(셸 가드), .ui 내부 사각형 값, 실제 소리, 공개 서버.

### 2026-12-04 reviewer — 회차 3-1 리뷰 (대상 [code] 6fe910b)

**판정: WAITING.** 열린 결함은 0건이다. StageRun-V40-F01을 닫고, 앞 리뷰에서 "READY 전 필요"로 둔 V44·V48·V43(함수)·V38을 모두 근거로 채웠다. 회차 3(R20~R22·R26~R31)에서 남은 필수 항목은 **사용자 V11**뿐이다. 사용자가 수락하면 회차 3을 READY로 끝낼 수 있다. 이 판정은 4단계 완료 승인이 아니다.

**버전·범위**

- HEAD `6fe910b7dbe75a5c1e9a555d2671b97cb50baf72`, 트리 `d18f1166941c0187b3182f77af0de5129b6215ec`, 부모 c8d0dcd. 위임 값과 같다.
- c8d0dcd 대비 제품 변경은 2개뿐이다.
  - `ui/PopupGroup.ui`: blob 4bd89129fb3b, +29/−24줄. 내용은 셸로 읽지 않고 coder·tester의 값 기록으로 대조했다.
  - `RunScreenController.mlua`: blob 74f4588ca7cf. 한 줄 띄어쓰기를 되돌린 것(N06)뿐이고 로직 변경은 없다.
- 커밋의 문서 변경은 run.md와 WorkRecord(coder 절과 앞 리뷰 절)다.
- `git diff 6fe910b -- ui map RootDesk`가 비어 있다. 미커밋은 run.md, 이 WorkRecord(tester 절), skills-lock.json(제외 유지)이다. map01 SHA-256은 bbcb76fd…8236 그대로다.
- tester는 같은 버전을 시험했다. 시작·끝에 HEAD·트리·status·map01 SHA를 확인했고, Play 뒤에도 SHA를 다시 확인했다.

**V40-F01 — 닫음**

| 확인 | 결과 |
| --- | --- |
| 원인·수정 | coder가 글자 높이(6줄 319, 4줄 213)를 쟀다. 위치만 옮겨서는 위 여유(약 298)가 모자라 패널 508→550, 메시지 상자 260→320, 구분선 −45→−83, 버튼 −139→−172로 바꿨다. 문구·글자 크기·이름·UUID·`UIPopup`·`PlayerLevelComponent` 코드는 그대로다. 승인 범위(R26) 안이다 |
| 6줄 | tester가 **자연 전투 승리** 팝업을 4배 확대해 겹침 없음을 확인했다(`maker_play_20261204_133039_341.png`). 계산상 글자 아래 −68, 구분선 −82로 간격 14다 |
| 4줄 | 실제 `ShowBattleResult` 경로의 프로브 팝업을 4배 확대해 겹침 없음을 확인했다. 자연 4줄 화면은 아니지만 같은 함수·같은 .ui다. 5줄은 4줄과 6줄 사이에 든다 |
| V44 `ui_lint` | tester가 독립 실행했다. PopupGroup 오류 0(경고 L008 2, 이전부터 있던 빈 RUID), RunGroup 오류 0(L023 경고는 동시에 뜨지 않는 화면끼리의 겹침) |

**새 관찰: 6줄 승리 팝업 위쪽이 몬스터 HP 막대를 가림 — 결함 아님, 사용자 확인 사항**

- 사실(값 계산): 결과 팝업의 화면 위 끝이 위에서 56px에서 35px로 올라갔다(패널 +42, 결과 오프셋 230 그대로). 몬스터 HP 막대는 위 24~72px이므로 가리는 폭이 **16px에서 약 37px**(막대 높이 48 중)로 늘었다. 막대 안 이름 글자가 일부 가려질 수 있다.
- 결함으로 보지 않는 근거:
  1. 결과 팝업이 이 막대를 덮는 것 자체는 3단계 Q21에서 사용자가 "(가) 그대로 둔다"로 **수락한 겹침**이다(2026-11-28, [3단계 Plan](../Plans/3_BattleResult.md) Q21). 이 범주는 BattleResult-T06으로 4단계·7단계에서 다시 보기로 한 추적 항목이다. V44의 "의도하지 않은 겹침"이 아니라 이미 판단을 받은 겹침이 넓어진 것이다.
  2. 팝업은 화면 전체 덮개와 함께 뜨는 모달이다. 뜨는 동안은 전투가 끝나 몬스터 HP가 0이고, 막대가 알려 줄 정보가 없다. 입력이나 판단에 지장을 주지 않는다.
  3. 다만 가리는 폭이 수락 당시보다 두 배 넘게 커졌으므로 사용자가 다시 볼 일이다.
- 사용자가 고르게 할 선택지(V11 4번):
  - (가) 그대로 둔다(추천). 전투가 끝난 뒤의 모달이라서다.
  - (나) 결과 팝업을 21px 내린다(`UIPopup.ResultPanelOffsetY` 230→209). 위 끝이 이전과 같은 56px로 돌아가 가리는 폭이 16px이 된다. 팝업 아래 끝은 21px 내려가며, 플레이어·발판과의 간격은 아직 재지 않았다. 고르면 coder·tester가 한 번 더 돈다.

**정지 팝업(`Open`) 캡처 NOT_RUN — READY를 막지 않음**

- 게임 안에 정지 팝업을 여는 경로가 없다(BattleResult-T03, 4단계 Plan "정지 팝업 경로를 만들지 않는다"). tester의 `Open` 호출을 서버가 거부한 것도 그 결과다. 회차 1 리뷰에서도 V11 대상에서 뺐다.
- 클라이언트에서 읽은 배치 값이 커밋된 .ui와 같다. 2줄 글자는 6줄 범위 안이라 겹칠 구조가 아니다. 위아래 여백이 넓어지는 모양만 다르다.
- 이 경로를 실제로 쓰게 되는 단계에서 다시 본다. 추적 BattleResult-T03에 한 줄 더한다.

**그 밖의 NOT_RUN 판단**

| 항목 | 처리 |
| --- | --- |
| 최종 승리 "결과 보기" | 막지 않음. 바뀐 것은 .ui 좌표뿐이고, 최종보스 팝업은 메소 줄이 없어 6줄 범위 안이다. V11 6번(자연 완주)에서 본다 |
| 4줄 자연 팝업 | 막지 않음. 같은 함수·같은 .ui의 프로브로 확인했다 |
| 실제 마우스 클릭 | V11 1·5·6번 |
| V43 파일 바이트 시험 | 추적 T15 유지. 함수 프로브 12종은 PASS |
| 다른 사용자·다중 접속·모바일 | 추적 T16 |

**회차 3 전체**

| ID | 판정 | 근거 |
| --- | --- | --- |
| R20 | 충족(실제 클릭은 V11) | V35·V36·V37·V42 |
| R21 | 충족 | V38(13타는 회차 3 QA, 보물 +1과 검을 함께 받은 14타는 3-1 QA, 공격 1번에 몬스터 HP −14)·V39 |
| R22 | 충족 | 표·ShopNext |
| R26 | 충족 | V40, V40-F01 닫음(6fe910b) |
| R27·R28·R29 | 충족 | V41·V35·V45·V47. 실제 소리와 NPC 분포 체감은 V11. 이번 QA에서 밍밍부인도 상점에 나왔다 |
| R30 | 충족 | V48(tester 실패 결과 화면 캡처) |
| R31 | 충족(소스 대조) | 회차 3 리뷰 5 |
| V43 | 충족(함수 프로브) | 파일 바이트는 T15 |
| 결함 | 모두 닫음 | V40-F01. 정리 메모 N06 닫음, N07·N08은 비차단으로 남긴다 |

QA 근거는 c8d0dcd 전체(회차 3 QA)와 6fe910b 변경분(3-1 QA)으로 나뉜다. 그 사이 제품 변경은 팝업 .ui 좌표와 띄어쓰기 한 줄뿐이라 앞 버전 근거를 이어 쓸 수 있다.

**사용자 V11 최종 목록(PC Maker, 6fe910b)** — 회차 3 리뷰의 "추가 항목"을 이것으로 대신한다. 버튼은 모두 **실제 마우스로** 누른다.

1. **상점(Stage 4·9):** NPC·대사·상품 3종(아이콘·이름·효과·가격)·레드 메소·HP·다음 상대가 보이고, 하나 이상 사서 "다음 보스로"로 나간다. 상점 화면 모양(대화창과 다른 별도 패널, 화면 위쪽)과 아이콘 선명도, 못 사는 상품 버튼의 이유 글자("메소 부족" 등)가 괜찮은지 본다.
2. **효과 체감:** 포션은 바로 회복되고, 검은 공격 횟수가 늘며(13타), 방패는 받는 피해가 준다(12→9, 가드 3). 검을 산 뒤 저스트 회피 직후 반격이 전부 맞는지(회차 1 F02), 새 Stage 시작 때 지난 판정 알림이 다시 뜨지 않는지(F01) 본다.
3. **소리:** 포션 구매음(P1), 장비 구매음과 보물 강화음(E1, 같은 소리)이 어울리는지, 못 살 때 소리가 없는지 본다. 강화음이 길어(1.93초) 연속 구매 때 겹쳐 들리는 것이 괜찮은지도 본다.
4. **승리 팝업:** 레드 메소 줄(일반 +20, 중간보스 +40, 최종보스는 줄 없음)이 보이고, 6줄일 때 구분선·버튼이 글자와 겹치지 않는다. 팝업 위쪽이 화면 위 몬스터 HP 막대를 전보다 더 가리는 것을 (가) 그대로 둘지 (나) 21px 내릴지 고른다. 보물 방에서 가끔 강화(공격 횟수 +1, 최대 HP +10)가 나온다(확률이라 안 나올 수 있다).
5. **판 끝:** 실패 결과 화면에 "메소 —"·"아이템 —"가 숫자 없이 보이고, "재도전"을 누르면 산 것·강화·레드 메소가 사라진 채(HP 100, 공격 10타) 시작한다.
6. **자연 완주:** 10 Stage를 한 번 끝까지 하고 마지막 "결과 보기"를 누른다. 가격(40·80·60)과 레드 메소 획득량, 난이도를 알려 준다.
7. **(관찰) 상점 NPC:** 세 명이 고르게 나오는 느낌인지 본다(서버 분포는 균등).
8. **기본값 확인(바꾸고 싶을 때만 말하면 됨):** 최종보스 레드 메소 0, 상점 대사 두 줄, 안 사고 나가기 허용, 진열 고정, 구매 실패음 없음, 결과 빈 칸 문구.

정지 팝업은 게임 안 경로가 없어 V11에서 뺀다.

**문서 정합(회차 종료 때 planner·메인):** 회차 3 리뷰의 목록에 아래를 더한다.

- Plan 회차 3 결과에 3-1(6fe910b)을 적는다.
- BattleResult-T06(Q21)에 "결과 팝업 위 끝 56→35px"를, BattleResult-T03에 "정지 팝업 2줄 모양 미확인"을 한 줄씩 더한다.
- map01 저장 사고 추적 제안을 반영한다.

**reviewer가 검사하지 않은 범위:** Maker 실행, .ui 내부 값(기록 대조만), 실제 소리, 공개 서버.

**다음 담당:** 메인 → 사용자 V11. 수락하면 planner가 회차 3 종료 문서를 정리하고 메인이 `[StageRun][review]`로 회차 3을 끝낸다. V11에서 (나)를 고르거나 결함이 나오면 같은 승인 범위에서 coder → tester → reviewer로 다시 돈다.

### 2026-12-04 reviewer — 회차 3-2 리뷰 (대상 [code] 421cf02)

**판정: WAITING.** 열린 결함은 0건이다. R32~R37은 코드와 QA(V49~V56·V11a PASS, FAIL 0)로 충족했다. 회차 3 전체(3·3-1·3-2)에서 남은 필수 항목은 **사용자 V11** 하나다. 사용자가 수락하면 회차 3을 READY로 끝낼 수 있다. 이 판정은 4단계 완료 승인이 아니다.

**버전·범위**

- HEAD `421cf025a7489faf450509947b5037587985dfca`, 트리 `1561587eb0c1f8c798518eda6af02e0a0356bb76`, 부모 6fe910b. 위임 값과 같다.
- 제품 변경은 8개 파일이다. blob이 coder 기록과 모두 같다: RunCatalog cb53c149·RunManager 6b806421·PlayerCombatComponent b37f844b·RunScreenController 0fea83f0·RunRuleData f4f049e7·ShopItemData f14f0c52·`ui/CombatScreen` 8c836f6a·`ui/RunGroup` a4143825. 그 밖의 제품 변경은 map01 +2줄(아래)이고, 문서는 Plan·GameDesign·AssetList·WorkRecord·run.md다.
- `git diff 421cf02 -- RootDesk ui map`이 비어 있다. 미커밋은 run.md, 이 WorkRecord(tester·reviewer 절), skills-lock.json(제외 유지)이다. map01 SHA-256은 `e651e982…08c7`로 위임 값·coder·tester 기록과 같다.
- `.codeblock` 변경이 없다. 새 속성은 모두 기존 스크립트에 들어갔다.
- 승인 범위 밖 변경은 없다. 가격·효과 값, 공격 동작 길이, `SkillAttackCount`, 판정 규칙, 3-1 HP 막대 겹침은 바뀌지 않았다.
- `.ui` 내부 값은 셸로 읽지 않았다. coder·tester 기록, tester의 UIBuilder 읽기와 `ui_lint` 독립 실행으로 대조했다.

**map01 재저장(+2줄) — 예외 해당**

- 바뀐 것은 RunManager 값의 `"ShopNext": ""`·`"ShopBought": ""` 두 줄뿐이다. 둘 다 회차 3에서 만든 `@Sync` string 속성의 기본값(빈 문자열)이고 발판·엔티티·좌표는 그대로다(tester foothold 13개 재확인).
- 회차 중 Maker가 범위 밖 파일을 다시 저장했고 내용이 기본값뿐이다. Plan 3-2 시작 조건 4와 CLAUDE.md "회차 중 Maker 재저장분"에 맞는다. 커밋 메시지·Plan·WorkRecord에 기록되어 있다.
- 남은 차이(비차단 메모 **REV-StageRun-N09**): map01에는 지운 `ResultRedMeso`(1213행 `"ResultRedMeso": 0`)가 남아 있다. 새 `RunHitBonus`·`RunTakenRate`·`RunMaxHpBonus` 기본값도 아직 없다. Maker가 다시 쓰지 않았기 때문이다. 없는 속성의 값은 쓰이지 않고, 빠진 값은 스크립트 기본값(0·1·0)이 된다. tester 콘솔에서 `LWA-`·`LEA-`도 0건이다(시험 스크립트 2건 제외). 다음 Maker 재저장 때 이 3~4줄이 바뀌어도 같은 예외(기본값만)로 다음 `[code]`에 넣으면 된다.

**새 `@Sync` 3개와 서버 권한**

- `RunHitBonus`(integer)·`RunTakenRate`(number)·`RunMaxHpBonus`(integer)는 표시용 복사본이다. 쓰는 곳은 서버 전용 `SyncRunEffects()` 하나다. 원본은 그대로 서버 전용 `_T.mods`다.
- 실제 효과는 바뀌지 않았다. `GetHitCountBonus`·`GetDamageTakenRate`는 계속 `_T.mods`를 읽으므로 클라이언트 값이 전투에 영향을 주지 않는다.
- `_T.mods`를 바꾸는 곳은 네 곳이고 모두 바로 뒤에 `SyncRunEffects`를 부른다.
  - `ResetRunEffects` 118행: 판 시작·재도전·종료·중단·초기화가 모두 이 경로를 지난다.
  - `AddMaxHp` 176행: 보물 MAX_HP는 415~416행에서 이 함수를 부른다.
  - 보물 HIT_COUNT 411행.
  - `RequestBuy` 904·906행. 포션 구매도 호출하지만 값이 같아 무해하다.
- `grep`으로 다른 쓰기 경로가 없음을 확인했다. 클라이언트(`RunScreenController.UpdateRunStatus`)는 읽기만 한다.
- 계획의 중단 조건("`@Sync`가 아닌 방식이나 새 RPC")에 걸리지 않는다.

**R37 타 간격**

- 식은 `count > 1`이고 `span > 0`일 때 `interval = min(HitInterval, span ÷ (count - 1))`이다. Plan R37과 같다.
  - 19타: 0.81/18 = 0.045로 기존 간격과 같다.
  - 20타 이상: 마지막 타가 0.81초다.
- `GetMaxHitSpanSec`는 ServerOnly이고, 호출처 `DoAttack`도 ServerOnly다. 표가 무효이면 0을 주어 기존 간격을 쓴다. 표가 무효이면 `ValidateRules` nil → 판 시작 거부가 먼저 일어난다.
- `MaxHitSpanSec` 검증은 기존 양의 유한 수 목록에 넣었다(경고 1회).
- QA 근거:
  - tester: 실제 W로 22타가 22 명중(HP −22)했다. 13·19·20타는 `fired`와 HP 감소가 같다.
  - coder: 10·13·19·20·22타 `lastAt` ≤ 0.810, `PlayerHitRule pass` 84/84.
- `CancelAttack`의 `attack cut short` 로그는 확인용이다. tester 1건은 몬스터 HP 15 프로브로 처치되어 남은 타가 취소된 정상 경로다.
- 동작 길이·판정 규칙·상태 전환을 바꾸지 않았다.

**`BuyLimit` 0 = 무제한**

- 서버 `RequestBuy` 886행: `item.BuyLimit > 0 and …`. 0이면 한도 검사를 건너뛰고 메소·HP 가득 검사로 넘어간다. 보낸 사람·단계·토큰·순번·상품 검사 순서는 그대로다.
- 클라이언트 상점 라벨 445행: `item.limit > 0 and …`다. limit 값은 데이터셋에서 `tonumber(...) or 0`으로 읽어 nil 비교가 없다.
- 로더는 `limit < 0` 또는 정수가 아니면 거부한다. 0·1·5 통과, −1·1.5·"abc"·빈 값 nil은 tester가 직접 호출로 확인했다.
- 1 이상이면 이전처럼 동작한다. 서버 메모리에서 1로 바꾸자 `reason=limit`으로 거부되고, 되돌리자 구매가 성공했다.
- `ShopBought` 동기화와 `LimitScope` 열은 남겼다. Plan R35·Q31 그대로다.

**`ResultRedMeso` 삭제 뒤 남은 참조**

- 제품 코드(`RootDesk`)에 `ResultRedMeso` 참조가 0건이다.
- `RunManager` 641·659행의 지역 변수 `lostMeso`는 `[VRF]` 결과 로그에만 남아 있다. 의도된 기록이라 문제없다.
- `RunScreenController`의 `resultMeso`·`resultNotice` 속성과 대입은 모두 지웠다. RunGroup에서는 `MesoText`·`NoticeText` 엔티티가 사라졌다(60→58).
- 남은 것은 map01의 직렬화 값 1줄뿐이다(위 N09).

**HUD(R33·R34) 보임 규칙**

- 보이는 조건은 `isOwner and phase ~= "IDLE" and phase ~= "RESULT" and not resultVisible`이다. Q29 "한 판 진행 중 내내, 결과 화면·판 없음에서 숨김"과 같다. 암전(FADEOUT/HOLD/FADEIN) 중에도 덮개 아래에 보인다.
- 갱신은 기존 `OnUpdate` 상태 키 비교 방식을 따른다(`_T.statusKey`). 새 갱신 방식을 만들지 않았다.
- 받는 피해는 `floor((1 - rate) × 100 + 0.5)`로 반올림한다. 0인 줄은 숨기고, 보이는 줄은 y 44·80·116으로 레드 메소 줄 위에 붙는다. Q28과 같다.
- tester가 구간별 보임·숨김, 값 일치, 사망·중단·`EndRun`·재도전 뒤 0과 숨김을 확인했다.

**관찰 분류**

| 관찰 | 분류 | 근거 |
| --- | --- | --- |
| RED 코인이 루비(붉은 보석)처럼 보임 | **사용자 확인(V11 2번)** | Q30에서 사용자가 고른 에셋이고 Plan대로 붙였다. Plan 중단 조건은 "레드 메소로 읽히지 않을 만큼 다른 그림"이다. 붉은 보석은 "레드"와 어긋나지 않아 tester·reviewer가 대신 판정하지 않는다. 바꾸면 planner가 AssetList "후보"에서 고르고 coder가 RUID만 바꾼다 |
| HUD가 오른쪽 끝에 가까움(x 1640~1880) | **사용자 확인(V11 2번)** | 여백 40은 왼쪽 `PlayerHpBar`(x 40)와 대칭이고, Plan 배치 기준 (−40, 32)대로다. 겹침 0은 계산과 캡처로 확인했다. 모바일 안전 영역은 Plan 위험에 적힌 미확인(CombatFoundation-F04, 7단계) |
| 너비 240(계획 약 360) | **결함 아님** | Plan은 "약 360"이고 배경 처리는 coder 선택이라고 적었다. 선택과 이유를 WorkRecord에 남겼다. tester는 캡처 3장에서 글자 잘림을 보고하지 않았다. 다만 reviewer가 그림을 직접 보지는 않았다. 크기가 작아 보이는지는 V11 2번에서 함께 본다 |
| 몬스터 동작 구간에 시전하면 일부 타가 빠짐(10타 중 4타) | **결함 아님, 사용자 확인(V11 3번)·추적 제안** | `targetHittableSegment` 규칙은 6fe910b 이전부터 있다(205행). R37 간격 압축과는 별개다. 같은 조건 재시전은 20/20이다. 다만 타수가 커질수록 빠지는 체감이 클 수 있어, 사용자가 이상하게 느끼면 규칙 변경 질문(planner)으로 다룬다 |
| 상점 NPC 이름 반복 | 사용자 관찰(V11 7번) | 회차 3 리뷰와 같다(서버 분포 균등, 확률 범위) |
| 결과 패널 제목→Stage 70, 나머지 85 | **결함 아님** | R32 "남은 줄 간격을 고르게"는 내용 줄(Stage~KeepText)에 대한 것이다. 제목(315)은 Plan에서 "그대로"로 고정했다. 내용 줄은 85로 고르다. 보기 어색하면 V11 5번에서 말하면 된다 |

**NOT_RUN 판단(모두 READY를 막지 않음)**

| 항목 | 처리 |
| --- | --- |
| 자연 JUST/PARRY 반격 ×2.2 | `GrantCounter` 프로브로 같은 반격 경로를 실제 W로 확인했다(22타 −44, 이후 `counterReady=false`). 자연 입력은 V11 3번 |
| V43·V52 파일 바이트 시험 | 추적 StageRun-T15 유지. 함수 직접 호출 PASS |
| 구매음·선택음 청각 | 호출 횟수는 PASS. 청각은 V11 4번 |
| 방패 1~3개 실제 구매로 쌓기 | 4개는 자연 구매, 1~3개는 `taken` 값 프로브로 같은 피해 식. 비율 계산은 결정적이라 충분하다 |
| 최종 승리 "결과 보기" | V11 6번(자연 완주). 결과 화면 구성은 성공 결과 프로브로 확인했다 |
| 나쁜 `MaxHitSpanSec` 표로 Play 재시작 | 검증 함수 nil과 경고 1회는 확인했다. 판 거부는 기존 `EnsureInitialized` 경로(회차 2·3에서 같은 정책 확인)다 |
| 다중 접속·모바일 | 추적 StageRun-T16 |

**회차 3-2 요구**

| ID | 판정 | 근거 |
| --- | --- | --- |
| R32 | 충족 | V49, 코드·엔티티 삭제, 참조 0 |
| R33 | 충족(아이콘 모양은 V11) | V50 |
| R34 | 충족 | V51 |
| R35 | 충족 | V52 |
| R36 | 충족(코드 변경 없음) | V53 9·6·5·3 / 가드 3·2·2·1 |
| R37 | 충족 | V54 |
| V55·V56·V11a | 충족 | `ui_lint` 오류 0, 회귀 PASS, 빌드·콘솔 0 |
| 결함 | 0건 | 비차단 메모 N09 추가(N07·N08 유지) |

QA 근거: 회차 3 전체는 c8d0dcd(회차 3 QA), 팝업 .ui는 6fe910b(3-1 QA), 3-2 변경분과 V56 회귀는 421cf02(3-2 QA)다. 3-2 QA가 상점·보상·승리 팝업·초기화를 새 버전에서 다시 확인했으므로 앞 근거를 이어 쓸 수 있다.

**사용자 V11 최종 목록(PC Maker, 421cf02)** — 3-1 리뷰의 목록을 이것으로 대신한다. 버튼은 모두 **실제 마우스로** 누른다.

1. **상점(Stage 4·9):** NPC·대사·상품 3종(아이콘·이름·효과·가격)·레드 메소·HP·다음 상대가 보인다. **같은 상품을 여러 번 살 수 있다**(검·방패 2개 이상, 포션은 HP가 가득이 아니면 계속). 못 살 때 버튼 글자는 "메소 부족"·"HP 가득"뿐이고 "더 살 수 없음"은 나오지 않는다. 버튼을 빠르게 여러 번 눌러도 한 번만 산다. "다음 보스로"로 나간다.
2. **오른쪽 아래 HUD:** 한 판 동안(전투·카드 선택·방·상점) 레드 메소 아이콘과 수량이 보이고, 전투 보상·보물·구매 때 바로 바뀐다. 검·방패·보물 강화를 얻으면 그 위에 "공격 횟수 +N", "받는 피해 -N%"(방패 1·2·3·4개 25·44·58·68), "최대 HP +N"이 나타난다. 결과 화면에서는 사라진다. **아이콘이 붉은 코인보다 보석처럼 보이는 것**과 **위치(오른쪽 끝에 가까움)·크기(너비 240)**가 괜찮은지 본다.
3. **효과 체감:** 포션은 바로 회복된다. 검을 1개 사면 13타, 여러 개면 16·19·22타가 공격 동작 안에서 모두 나간다. 방패는 받는 피해가 준다(12→9→6→5→3). 검을 산 뒤 저스트 회피 직후 반격이 전부 맞는지 본다(회차 1 F02). 몬스터가 움직이는 중에 치면 일부 타가 빠지는데(기존 규칙), 타수가 많을 때 어색한지 본다. 새 Stage 시작 때 지난 판정 알림이 다시 뜨지 않는지 본다(F01).
4. **소리:** 포션 구매음, 장비 구매음과 보물 강화음(같은 소리)이 어울리는지, 못 살 때 소리가 없는지 본다. 연속 구매 때 강화음(1.93초)이 겹쳐 들리는 것이 괜찮은지 본다.
5. **승리 팝업·결과 화면:** 승리 팝업에 레드 메소 줄(일반 +20, 중간보스 +40, 최종보스는 줄 없음)이 보이고 6줄일 때 겹침이 없다. 실패 결과 화면에는 "레드 메소 … 사라짐"과 소멸 안내가 **없고**, 도달 Stage·처치·EXP·"메소 —"·"아이템 —"·EXP 유지 줄이 고르게 놓인다. "재도전"을 누르면 산 것·강화·레드 메소가 사라진 채(HP 100, 공격 10타, HUD 강화 줄 없음, 레드 메소 0) 시작한다.
6. **자연 완주:** 10 Stage를 한 번 끝까지 하고 마지막 "결과 보기"를 누른다. 가격(40·80·60), 레드 메소 획득량, 무제한 구매 뒤의 난이도(포션·방패를 많이 살 때 너무 쉬운지)를 알려 준다.
7. **(관찰) 상점 NPC:** 세 명이 고르게 나오는 느낌인지 본다.
8. **기본값 확인(바꾸고 싶을 때만 말하면 됨):** 최종보스 레드 메소 0, 상점 대사 두 줄, 안 사고 나가기 허용, 진열 고정, 구매 실패음 없음, 결과 빈 칸 문구. 승리 팝업 위쪽이 몬스터 HP 막대를 가리는 것(3-1 관찰)은 사용자가 "플레이하면서 조정"으로 두었다. 바꾸고 싶으면 이때 (나) 21px 내리기를 말한다.

**회차 종료 때 planner 문서 정리(회차 3·3-1 리뷰 목록에 더함)**

- **[4단계 Feature](../Features/4_StageRun.md):**
  - 39행 결과 화면: "레드 메소 n — 사라짐"과 소멸 안내를 지운다.
  - "상점(임시)" 행을 실제 상점으로 바꾼다(포션·검·방패, 구매 무제한, 장비 겹침, 방패 곱하기).
  - 승리 팝업 레드 메소, 보물 강화, 19타 초과 분배, 오른쪽 아래 HUD(레드 메소·강화 수치, 보이는 시점)를 현재 동작으로 넣는다.
- **[로드맵](../DevelopmentRoadmap.md):**
  - 157행 재개 지점을 "회차 3 종료(c8d0dcd·6fe910b·421cf02), 다음은 조건부 회차 4 판단과 4단계 완료 판정"으로 바꾼다.
  - 81행 결정 목록에 2026-12-04 Q25~Q33(구매 무제한, HUD, 결과 안내 삭제, 19타 초과 분배)을 한 줄 더한다.
  - 규칙 충돌은 없다.
- **Plan:**
  - "회차 3 결과" 절을 만든다: 세 커밋과 트리, V35~V56 판정, V11 결과, 결함 V40-F01 닫음, 메모 N07·N08·N09.
  - 추적 갱신:
    - T15: V43·V52 파일 바이트 시험 NOT_RUN을 이어 둔다.
    - T16: HUD·상점 화면의 모바일 미확인을 더한다.
    - BattleResult-T06: 팝업 위 끝 56→35px를 더한다.
    - BattleResult-T03: 정지 팝업 2줄 모양 미확인을 더한다.
    - map01 저장 사고(회차 3 리뷰 제안)를 반영한다.
  - 새 추적 제안 두 가지:
    - 많은 타수에서 몬스터 동작 구간 타 빠짐의 체감. 시점은 6단계 몬스터 동작 일반화나 사용자 요청 때.
    - map01 `ResultRedMeso` 잔여 키(N09). 다음 Maker 재저장 때 사라지는지 확인한다.
- **[에셋 목록](../AssetList.md):** V11에서 RED 코인을 수락하면 "사용 예정"을 "사용 중"으로 옮긴다. 거부하면 후보에서 고르는 질문으로 바꾼다.
- **GameDesign:** §6·§7.2·§7.4는 3-2 계획 때 이미 고쳤다. 421cf02 동작과 대조해 충돌이 없다(HUD 위치·문구·숨김, 구매 무제한, 방패 곱하기, 19타 초과).

**reviewer가 검사하지 않은 범위:** Maker 실행, .ui 내부 값(기록과 tester UIBuilder 읽기로 대조), 실제 아이콘 모양과 소리, 공개 서버.

**다음 담당:** 메인 → 사용자 V11(위 1~8). 수락하면 planner가 위 문서를 정리하고, 메인이 `[StageRun][review]`로 회차 3 전체(c8d0dcd·6fe910b·421cf02)를 끝낸다. V11에서 아이콘 교체, HUD 위치·크기 변경, 팝업 (나)를 고르거나 결함이 나오면 같은 승인 범위에서 coder → tester → reviewer로 다시 돈다. 아이콘 교체는 planner의 에셋 질문부터 시작한다.

### 2026-12-05 reviewer — 회차 3 최종(READY)

**판정: READY.** 회차 3(R20~R22·R26~R37) 전체를 닫는다. 대상 버전은 `[code]` 421cf02(트리 1561587e…)이고, 이력은 c8d0dcd → 6fe910b → 421cf02다. 열린 결함은 0이다. 사용자 V11은 2026-12-05에 "모두 괜찮음"으로 수락됐다(3-2 리뷰 최종 목록 1~8). RED 코인 아이콘과 HUD 위치·크기는 그대로 두고, 승리 팝업이 HP 막대를 가리는 것도 (가) 그대로 둔다. **이 판정은 4단계 완료 승인이 아니다.**

**회차 종료 커밋에 넣을 Maker 재저장분(2026-12-04 20:20:21, tester QA 뒤) — 예외에 맞음**

| 파일 | 확인(`git diff -- map`, `git diff -- ui` 디렉터리 단위) | 판단 |
| --- | --- | --- |
| `map/map01.map` | RunManager 값에 `RunHitBonus` 0, `RunTakenRate` 1.0, `RunMaxHpBonus` 0이 추가되고 `ResultRedMeso` 줄이 삭제됐다. 다른 줄과 발판은 그대로다. SHA-256 7c573c0e…f278 | 새 `@Sync` 기본값 기록과 지운 속성 정리뿐이다. 스크립트 기본값(0·1·0)과 같다. **N09 해소** |
| `ui/CombatScreen` | 9곳에서 `IgnoreMapLayerCheck: false`가 `ImageRUID` 앞으로 자리만 옮겼다. 값 변화는 0이다 | 직렬화 순서뿐이다 |
| `ui/RunGroup` | `Panel` 자식 displayOrder 3건(BtnRetry 6→5, BlankMeso 8→6, BlankItem 9→7) | 3-2에서 지운 MesoText·NoticeText의 빈 번호를 채운 정리다. 형제 사이의 상대 순서가 같아 그리기 순서도 같다. 엄밀히 "기본값"은 아니지만 의미 있는 값 변경이 아니고, 13:45 재저장(순서만)과 같은 종류라 예외로 본다 |

- 세 파일 모두 제품 동작이 바뀌지 않는다. 따라서 421cf02의 QA·리뷰 근거를 그대로 쓴다.
- 규칙은 "다음 `[code]` 커밋"이다. 회차를 끝내므로 더 돌 coder가 없어 회차 종료 커밋에 넣는다. 이 커밋은 push 전에 `[code]`들과 함께 올라가므로 규칙의 목적(따로 push 방지)과 맞는다. 커밋 메시지에 세 파일과 내용을 적는다.

**planner 회차 종료 문서 — 실제 결과와 맞음**

- **Plan:**
  - 상태 줄, 회차 표, "회차 3 결과" 절이 맞다. 차수·트리·판정 흐름, V40-F01·N06~N09, V35~V56 상태와 한정, NOT_RUN이 리뷰·QA 기록과 같다.
  - 추적 T01 상점 몫·T10(한정)·T14 닫음이 근거와 맞다. 띄어쓰기는 현재 386행에서 고쳐졌다.
  - T15·T16 갱신, T17·T18 신설, BattleResult-T03·T06 추가가 맞다.
- **Feature:** 현재 동작과 맞다.
  - 상점(무제한, `BuyLimit` 0), 강화(방패 곱하기), 19타 초과 분배, HUD, 결과 화면(레드 메소 줄·안내 없음), 데이터 표(`MaxHitSpanSec`·ShopItemData), 책임 위치를 421cf02 코드와 대조했다.
  - 밸런스는 평가하지 않았다고 적었다.
- **로드맵:** 2026-12-04 결정 한 줄과 재개 지점("회차 3 종료, 조건부 회차 4 판단과 4단계 완료 판정")이 맞다. 앵커 `#회차-3-결과-2026-12-05-종료`가 Plan 제목과 맞는다.
- **AssetList:** 상점 아이콘 3, 소리 3(포션 구매음, 장비 구매음, 보물 강화음 같은 RUID), RED 코인을 "사용 중"으로 옮긴 것이 맞다.
  - 모두 421cf02 제품 데이터·UI에서 실제로 쓰고 있다.
  - V11 1번(아이콘), 2번(RED 코인), 4번(소리 청취)이 수락 대상이었다.
  - "임시"와 확정 조건(7단계 UI 아트, 9단계 전 소리)을 유지해 출시 확정으로 쓰지 않았다.
- **WorkRecord 머리·ChatRoles README 37행:** 상태·대상 버전·다음 행동이 맞다.
- GameDesign은 3-2 계획 때 반영돼 변경이 없다.

**남은 것(차단 아님):** NOT_RUN과 추적은 Plan "회차 3 결과"·추적 T06~T08·T11~T13·T15~T18에 있다. 회차 3 범위에서 READY를 막는 항목은 없다.

**다음 사용자 판단:** 조건부 회차 4(1인 격리·실제 맵 전환)를 열지 정한다. 열지 않으면 4단계 완료를 판정한다. 완료 판정 때는 로드맵 §2 단계 표 4번 기준과 남은 NOT_RUN·추적의 이월 위치를 함께 보고, 아래 "완료 시 이관할 내용"을 정리한다.

**다음 담당:** 메인 → `[StageRun][review] READY` 회차 종료 커밋(문서와 위 재저장 3건, `skills-lock.json` 제외) → push 전 비밀값·개인정보 검사 → push.

## 완료 시 이관할 내용

- Feature(`4_StageRun`): Run 뼈대·Stage 진행·암전·결과·재도전의 현재 동작, 3단계 Feature의 "회수는 4단계" 문구 정정(Plan 위험·주의 "문서 정합"). **2026-12-05 회차 3까지 반영함**(상점·전투 보상·보물 강화·한 판 한정 강화·HUD·결과 화면). **2026-12-05 완료 판정 반영함**(현재 결과·한계·완료 판정 결정·이월 위치). 3단계 Feature의 "회수는 4단계" 문구 정정은 회차 1 때 처리했다.
- Plan 추적: ~~StageRun-T01(탐험 카드·상점 임시), StageRun-T02(임시 HP)~~ 둘 다 닫음. 4단계 완료 때 남는 열린 추적은 T06~T08·T11~T13·T15~T18과 Plan "3단계·이전 단계에서 넘어온 것 분류" 표의 유지·이후 항목(BattleResult-T03·T05·T06·T07·T08 (나)(다)·T09)이다. 각 항목의 "다시 볼 시점"이 5~9단계 Plan이나 후속 계획으로 옮겨 갈 위치를 사용자 판정 때 정한다. **2026-12-05 이관함:** [Plan 완료 판정 "이월" 표](../Plans/4_StageRun.md#4단계-완료-판정-2026-12-05)에 항목별 단계를 적었고, 새 T19(출시 설정)를 추적에 더했다. 원 계획 행(CombatCore V12·FU-02, CombatFoundation F03, CombatPause F01)과 로드맵 §3·§4도 6단계로 고쳤다.
- 이 WorkRecord에만 있는 근거 중 남길 것: 회차 3 밸런스 자료(10 Stage 자연 완주 1회의 HP·레드 메소 흐름, "2026-12-04 tester — 회차 3 QA"), 저장 사고 경위(T18, run.md 2026-12-02~04 항목), 회차 3-2 HUD 크기 선택 이유(coder 3-2 절). 삭제 전에 Plan 결과 절이나 추적으로 요약을 옮긴다. **2026-12-05 이관함:** 밸런스 자료와 HUD 너비 이유는 [Plan 완료 판정 "WorkRecord에서 옮긴 근거"](../Plans/4_StageRun.md#4단계-완료-판정-2026-12-05)에, 저장 사고 경위는 이미 [T18](../Plans/4_StageRun.md#추적)에 요약돼 있다.
- run.md: 4단계 완료 때 상태를 닫고 원본 링크(Plan·Feature)만 남긴다(메인).
