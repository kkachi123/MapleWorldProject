# StageRun — 임시 작업 기록

- 연결 Plan: [4단계 Plan](../Plans/4_StageRun.md) 회차 1(R01~R13). run: `.pipeline/20261129-stage4-run/run.md`
- 상태·갱신일: 2026-11-29 coder 회차 1 구현·기본 검증 종료. tester·reviewer·사용자 V11 대기.
- 삭제 조건: 4단계 완료(회차 3까지, 사용자 판정) 뒤 필요 결과는 Feature로, 미완료 추적은 Plan으로 이관하고 링크 정리 후 삭제.

## 현재 재개 지점

회차 1 구현이 끝나 coder 단계가 끝났다. 다음 담당은 같은 버전의 tester다. 메인이 `[StageRun][code]` 로컬 커밋을 만든 뒤 그 해시를 대상 버전으로 쓴다(이 기록 작성 시점은 커밋 전, 기준 303a2e1). Maker는 편집 모드로 인계했다.

## 역할 간 인계

- 인계일·다음 담당·승인 범위: 2026-11-29, tester. 사용자 "회차 1 시작"(구현 승인, R01~R13).
- 변경 파일·버전: 아래 "개발 기록 > 변경 파일".
- 이미 확인한 조건: 개발 기록의 "기본 검증". 미확인: 같은 절 "미실시·부분".
- 다음 행동: tester가 V01~V15 중 미실시·부분 항목(V06 경계, V09 자연 10초 대기, V14 데이터 오류 복원, V15 겹침 계산)을 포함해 같은 버전으로 독립 확인.
- Maker 최종 관찰 모드·담당·사용 종료: 편집 모드(`maker_get_current_map` mode=edit, map01·root id 0a0972ef…과 일치), coder 사용 종료.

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

**표시 순서(displayOrder, UIGroup GroupOrder):** CombatScreen 1(HUD), PopupGroup 2(승리 팝업·상점 안내, 덮개 검은 60% 포함), ToastGroup 3, **RunGroup 4(Run 결과 화면)**, **TransitionGroup 10(암전 덮개, 가장 위)**. 모두 `GroupType` 2(UIType)는 기존 Popup·Toast와 같은 값. 암전은 TransitionGroup 루트의 `CanvasGroup.GroupAlpha`를 실시간(`ElapsedSeconds`)으로 바꾸고 투명해지면 루트를 `Enable=false`로 둔다.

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

## QA 기록

(tester가 작성)

## 리뷰 기록

(reviewer가 작성)

## 완료 시 이관할 내용

- Feature(`4_StageRun`): Run 뼈대·Stage 진행·암전·결과·재도전의 현재 동작, 3단계 Feature의 "회수는 4단계" 문구 정정(Plan 위험·주의 "문서 정합").
- Plan 추적: StageRun-T01(탐험 카드·상점 임시), StageRun-T02(임시 HP).
