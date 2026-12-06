# 4단계 — StageRun — 10 Stage Run 계획

## 목표·상태

플레이어 한 명이 한 판(Run)을 시작해 **정해진 10개 Stage를 순서대로 지나고**, 도중에 쓰러지면 실패 결과, 10번째 Stage의 최종보스를 처치하면 성공 결과를 본다. Stage 사이에는 암전으로 넘어가며, 이전 방의 공격·예약·입력 차단이 다음 방에 남지 않는다. 실패하면 한 판만 끝나고 그 판에서 이미 얻은 경험치는 유지된다. 결과 화면에서 재도전하면 새 판이 처음부터 시작된다. 다른 플레이어는 그 판의 전투·진행에 관여하지 않는다.

- 상태: **4단계 완료(2026-12-05 사용자 판정).** 회차 1·2·3을 마쳤고 조건부 회차 4는 열지 않았다(Q34 (가)). 판정 근거와 이월은 [4단계 완료 판정](#4단계-완료-판정-2026-12-05)에 있다. 열린 추적(T06~T08·T11~T13·T15~T19)이 남아 이 Plan은 유지한다.
  - 회차 1: READY — 사용자 V11 수락, 2026-11-30([회차 1 결과](#회차-1-결과-2026-11-30-종료)).
  - 회차 2: READY — 사용자 V11 수락, 2026-12-02([회차 2 결과](#회차-2-결과-2026-12-02-종료)).
  - 회차 3(3·3-1·3-2): READY — 사용자 V11 수락, 2026-12-05([회차 3 결과](#회차-3-결과-2026-12-05-종료)). 마지막 `[code]`는 421cf02다.
  - 현재 동작은 [4단계 Feature](../Features/4_StageRun.md), 남은 것은 [추적](#추적)에 있다.
- run: [run](https://github.com/kkachi123/MapleWorldProject/blob/54d4bfd7abe661daef6a152f3c910dbd3f5241bb/.pipeline/20261129-stage4-run/run.md)(메인 관리). 기준 버전 6ac2913(origin/main).
- FeatureKey: **StageRun**(로드맵 단계 이름 "10 Stage Run"에서). 파일 규칙 `{단계}_{FeatureKey}.md`. 요구·확인 ID 접두사는 `StageRun-`.
- 상위 규칙: [GameDesign §1·§2·§3(Stage 순서·Stage 사이 HP·방 진입과 화면 전환)·§4.2(플레이어 공격이 맞는 조건과 2026-11-29 저스트 예외, 끝)·§5·§6·§7.2·§7.4·§7.5·§7.6](../GameDesign.md), [로드맵 §2 4단계 행·§3 "4:"·§4](../DevelopmentRoadmap.md). 3단계에서 넘어온 것은 [3단계 Plan "4단계로 넘기는 것"·추적](3_BattleResult.md#4단계로-넘기는-것).
- 2026-11-29 규칙 반영(planner): Q5(Stage 사이 HP)·Q6(승리 뒤 흐름)은 GameDesign §3, Q7(실패 시 EXP 유지)은 GameDesign §6·§8과 로드맵 §2·§3에 반영했다. Q7은 2026-11-20 결정(3단계 Q2 "그 판 EXP 전부 회수, 레벨 되돌림 포함")을 바꾼 것이다. Q3의 Stage 표시 위치는 GameDesign §7.4 초안에 반영했다.

## 사용자 결정 (2026-11-29, Q1~Q7)

| ID | 결정 | 반영 |
| --- | --- | --- |
| Q1 | **(가) map01 한 맵 안에서 방 교체 + 직접 만든 검은 화면 덮개.** 가림·밝힘 각 0.4초, 값은 데이터. 실제 맵 전환 확인 3건(CombatFoundation-F03·CombatPause-F01·CombatCore-FU-02)과 3단계 V04 맵 이탈은 4단계에 확인 경로가 없어 뒤로 미룬다는 설명을 듣고 골랐다 | R03, `RunRuleData`, [추적 시점 변경](#3단계이전-단계에서-넘어온-것-분류), 로드맵 §4 |
| Q2 | **(가) 정적 map01 + Run 소유자 1명 고정.** 진짜 격리(사용자별 인스턴스)는 조건부 회차 4 | R11, 회차 4 |
| Q3 | **진입: Play 시작 때 Run 자동 시작. 결과: 새 Run 결과 화면**(simplefantasy, 버튼 "재도전" 하나). **Stage 표시: "헤네시스 · Stage n/10"을 몬스터 HP 막대 바로 아래 가운데** | R01·R07·R10, GameDesign §7.4 |
| Q4 | **(가) 모든 전투·중간보스·최종보스 상대 = 머쉬맘 한 행**(같은 수치). 회차 2·3 전까지 탐험 = 카드 없이 전투, 상점 = "준비 중" 안내 버튼 통과 | R04·R13, [StageRun-T01](#추적) |
| Q5 | **절충안.** 회차 1은 매 전투를 최대 HP로 시작한다. 회복 수단(안식처 등)이 생기는 회차 2부터 남은 HP를 다음 방으로 이어 간다. 한 판 시작·재도전 때는 최대 HP | R12(회차 1), R23(회차 2), [StageRun-T02](#추적), GameDesign §3 |
| Q6 | **(가) 기존 승리 결과 팝업의 버튼을 "다음 Stage"로.** 누르면 암전 뒤 다음 Stage | R05, GameDesign §3 |
| Q7 | **사용자 직접 입력 "회수는 하지 말고 종료만 -> 이 방식으로 갈게".** 실패(도중 사망) 시 그 판에서 이미 정산한 EXP는 회수하지 않고 레벨도 되돌리지 않는다. Run만 종료(결과 화면 → 재도전). 사망한 그 전투의 EXP 0(3단계 규칙)은 그대로. 중단(Stop·접속 종료·맵 이탈)은 결과 없이 판 소멸(planner 기본안, 회수 자체가 없어져 남은 차이는 결과 표시 여부뿐) | R06·R07, GameDesign §6·§8, 로드맵 §2·§3 |
| 스크린샷 상한 | 회차 1 coder 3장·tester 4장 | [스크린샷 상한](#스크린샷-상한-combatcore-fu-18-적용) |

## 이미 정해진 규칙(따름)

| 규칙 | 출처 |
| --- | --- |
| 한 판 = `탐험×3 → 상점 → 중간보스 → 탐험×3 → 상점 → 최종보스`, 총 10 Stage. 상점·보스도 각각 1 Stage | GameDesign §1·§3, 로드맵 §3 "4:" |
| 탐험 Stage는 방 카드 3장 중 1장 선택. 후보는 전투·보물·안식처. 같은 종류는 3장 안에서 0~2장. 상점은 무작위 후보가 아니다 | GameDesign §3 |
| 전투 승리 또는 보물·안식처 이용 완료 뒤 다음 Stage. 사망하면 남은 Stage와 관계없이 실패 결과 | GameDesign §3 |
| 방 진입 순서: 방 선택 → 암전 → 방 준비·플레이어 배치(전투는 `BattlePos2` 즉시 배치, 입장 걷기 없음) → 밝힘 → 방 UI. 전투 승리 뒤에는 승리 결과 팝업의 "다음 Stage" 버튼 → 암전(Q6) | GameDesign §3, 로드맵 §3 "1:"·"4:" |
| Stage 사이 플레이어 HP는 유지(회차 1만 임시로 매 전투 최대 HP, Q5) | GameDesign §3 |
| 적 HP 0이면 die 1회 재생·끝 모습 정지. 플레이어 HP 0이면 한 판 종료. 같은 순간 양쪽 HP 0 = 패배 우선(EXP 0) | GameDesign §4.2 끝 |
| 1인 전용, 각 전투는 플레이어 1명 대 현재 상대 1개체. 단일 소유권 유지, 다중 대상 체계 없음 | GameDesign §1·§4.2, 로드맵 §1 |
| 1인 게임이라는 이유로 서버 월드에 접속자가 항상 한 명이라고 가정하지 않는다 | 로드맵 §3 "4:" |
| 처치 EXP는 각 전투 종료 후 정산, 이미 정산한 EXP는 다시 지급하지 않는다. 한 판 결과는 EXP 획득 내역을 표시한다 | GameDesign §6 |
| **실패(도중 사망) 시 그 판에서 이미 정산한 EXP는 유지, 레벨 되돌림 없음. 사망한 전투의 EXP는 0**(2026-11-29 사용자 결정, 2026-11-20 회수 결정 대체) | GameDesign §6·§8 |
| 3단계 임시 "다시 전투"(BattleResult-T01)를 방 흐름으로 대체 | 로드맵 §3 "4:" |
| 한 판 한정 요소(레드 메소·상점 장비·상점 소비아이템·임시 강화)는 방 사이 유지, 한 판 종료·사망 시 소멸 | GameDesign §2·§6 |
| 방 선택·상점·결과 화면·암전 중에는 뒤의 전투 입력을 차단(키보드·터치 동일) | GameDesign §7.6 |
| 대표 콘텐츠와 최소 보상·구매·회복으로 한 판을 먼저 완성. 상품·장비·강화·영구 저장 연동은 5단계, 종류·수량 확대는 6·8단계 | 로드맵 §3 "4:" |
| Level·EXP는 Play 세션 서버 메모리(영구 저장 5단계). 메소(영구 재화)도 5단계 | 3단계 Q3, 로드맵 §2 5단계 |
| 몬스터·보스를 추가하거나 공격 구성을 바꾸면 Plan 확정 전에 사용자에게 묻는다 | planner 계약 |
| 에셋은 MSW 리소스(msw-search)에서 찾고, 없으면 사용자 제공·msw-painter 중 묻는다. 새 애니메이션 연결 전 기존 세팅 목록을 보여 주고 묻는다 | 로드맵 §1, 작업 규칙 |
| 상점·인벤토리·저장 등 표준 시스템은 구현 전에 MSWPackages 적용 가능성을 검토 | 로드맵 §3 "5:" |

## 현재 처리 (2026-11-29 planner, 6ac2913 구조만 읽음)

코드를 고치지 않고 Grep·Read로 구조만 봤다. coder가 시작할 때 다시 확인한다.

- 맵: `map/map01.map` 하나. `TileMapMode` 0(MapleTile), 플레이어 Body `RigidbodyComponent`(3단계 기록. coder가 MapBuilder로 다시 확인).
- 전투 수명: `Managers/MonsterManager.mlua`(map01의 맵 @Component, ServerOnly)가 `BattlePhase`(READY·ACTIVE·ENDED)·`BattleId`(`userId-순번`)·`BattleResult`를 `@Sync`로 가진다. `OnBeginPlay`에 `DoSpawn`으로 MonsterData에서 **무작위 행 하나**를 스폰한다(지금 행은 머쉬맘 하나). `EndBattle`이 `PlayerLevelComponent:Settle`을 부르고, `ShowResult`가 결과 팝업을 연다. `RequestRestart`→`RestartBattle`→`RestartBattleStep`이 3단계 임시 "다시 전투"(T01)다.
- **대결 쌍 조건**: `RefreshDuelPlayer`는 맵의 사용자가 **정확히 1명**일 때만 대결 쌍을 세운다. 두 번째 사용자가 같은 맵에 들어오면 진행 중 전투가 `AbortBattle("duel lost")`로 끊긴다.
- Level·EXP: `Player/PlayerLevelComponent.mlua`(`@Sync` Level·Exp·RequiredExp, 서버 `Settle`, 정산 기록 `_T.records`, 기록의 `runId`는 비어 있음).
- 부활: `Player/PlayerHealthComponent.mlua`가 `RespawnDuration`을 1억 초로 둬 자동 부활을 막는다(T04). 부활은 `RestartBattleStep`의 `pc:Respawn()`뿐이다.
- UI: `ui/CombatScreen.ui`(HP 막대·Level·EXP 띠·십자 버튼·BattleSignals), `ui/PopupGroup.ui`(`UI/UIPopup`. 정지 팝업 `Open`과 결과 팝업 `OpenResult`·버튼 1개), `ui/ToastGroup.ui`, `ui/DefaultGroup.ui`. 입력 차단은 `PlayerStateControl.SetInputBlocked(blocked, source)`의 출처별 차단(지금 `"result"` 출처 있음).
- DataSet: `MonsterData`(`id,name,modelid,portrait`, 행 1개 머쉬맘), `MonsterStatData`(`KillExp` 포함), `PlayerLevelData`, `PlayerBaseStatData`, `CombatRuleData`, `MonsterAttackPatternData`, `MonsterSoundData`, `PlayerActionFxData`, `AttackSkillData`. Run·Stage·방 카드용 표는 없다.
- 엔진 API(`.d.mlua`에서 이름만 확인, 동작 미확인): `_ScreenTransitionService`(ClientOnly, 맵 이동 페이드 설정으로 보임), `_RoomService`·`_InstanceMapService`(ServerOnly, 인스턴스 맵·룸 생성·이동). Maker 로컬 Play에서 인스턴스가 동작하는지는 참조 문서에 없다.

## 범위

- 포함: 요구 StageRun-R01~R31(아래 회차별). 1번 마을(헤네시스) 기준 한 판.
- 제외:
  - 시작 화면·마을 선택·대장간·스킬 강화·프로필(GameDesign §7.2·§7.3). 메소(영구 재화) 지급·저장, 장비·강화·스킬 포인트, DataStorage(5단계). 결과 화면의 "메소·아이템 정산"은 4단계에서 빈 칸만 둔다(회차 3 R30). 한 판 한정 요소 소멸 안내는 2026-12-04 사용자 결정으로 두지 않는다(R32).
  - 새 일반 몬스터·실제 중간보스 추가(6단계, 몬스터 질문 절차). Q4 (가)로 4단계 상대는 머쉬맘 한 행이다.
  - 실패 시 EXP 회수·레벨 되돌림(2026-11-29 Q7로 규칙에서 빠짐).
  - 사용자별 인스턴스 격리·실제 맵 전환(조건부 회차 4, Q1·Q2).
  - 마을 목록·해금(6단계), 콘텐츠 행 확대(8단계), 전체 UI 아트 다듬기(7단계).
  - 몬스터 동작 일반화와 2단계 부채(CombatCore-FU-04·05·16·29·30 등, 6단계).
  - 모바일·실기기·지연 있는 실접속 확인(NOT_RUN 예정, 7단계 이후).

## 맵·전환·격리 (Q1·Q2 확정)

- **맵:** map01 한 맵. 암전 동안 이전 상대를 지우고 다음 방의 상대를 스폰한 뒤 플레이어를 `BattlePos2`로 옮기고 밝힌다. 배경은 4단계에서 바꾸지 않는다(방마다 배경을 바꾸는 일은 요구가 아님).
- **암전:** 직접 만든 화면 전체 검은 덮개(모든 UI 위 UIGroup, 투명도 tween). 가림 0.4초, 방 준비가 끝날 때까지 검은 화면 유지, 밝힘 0.4초. 값은 `RunRuleData`에 둔다. 암전 중 입력 차단 출처 `"transition"`. 엔진 `_ScreenTransitionService`는 같은 맵 안 전환에 쓰지 않는 것을 기본으로 한다(coder가 `.d.mlua`로 다시 확인).
- **격리:** 서버가 첫 Run 시작 사용자를 **Run 소유자**로 정한다. 대결 쌍·방 진행·입력은 소유자 기준으로만 움직이고, 두 번째 사용자가 같은 맵에 와도 소유자의 전투·전환을 끊지 않는다(지금의 "맵에 1명일 때만" 조건을 소유자 조건으로 바꿈). 다른 사용자는 Run을 시작하지 못하고 "다른 플레이어가 진행 중" 안내를 본다. 소유자가 맵을 떠나거나 접속을 끊으면 그 Run은 중단(결과 없음)이고, 그 뒤 남은 사용자 중 한 명이 새 Run을 시작할 수 있다(planner 기본안).

## 요구

상태: 회차 1 R01~R13은 **완료**(2026-11-30 사용자 V11 수락, [회차 1 결과](#회차-1-결과-2026-11-30-종료)). 회차 2 R14~R19·R23~R25도 **완료**(2026-12-02 사용자 V11 수락, [회차 2 결과](#회차-2-결과-2026-12-02-종료)). 회차 3 R20~R22·R26~R31은 구현 승인·미착수.

### 회차 1 — Run 뼈대·Stage 진행·암전·결과·재도전

| ID | 요구 |
| --- | --- |
| R01 | **Run 수명.** 서버가 Run 소유자 단위로 `시작 → Stage 진행 → 종료(성공·실패·중단) → 결과 표시` 상태를 소유한다. Play 시작 때 자동으로 Run을 시작하고(Q3) `runId`를 발급한다(제안: `userId-run순번`). 종료는 runId당 한 번만 확정한다. 중단(Stop·접속 종료·맵 이탈)은 성공·실패가 아니며 결과 화면을 열지 않고 판을 지운다(Q7 기본안) |
| R02 | **Stage 순서 데이터.** 10개 Stage의 종류(탐험·상점·중간보스·최종보스)와 순서를 `RunStageData`에서 읽는다. 코드에 순서를 하드코딩하지 않는다. 표 검증 실패면 경고 1회 뒤 Run을 시작하지 않는다(기존 표 정책) |
| R03 | **방 전환.** `암전 → 이전 방 정리 → 방 준비·플레이어 BattlePos2 즉시 배치 → 밝힘 → 방 UI·전투 시작` 순서(Q1). 암전 중 입력 차단. 같은 전환 요청이 두 번 와도 한 번만 진행(중복 선택·입장 차단). 이전 방의 대기 공격·칸 표시·이펙트 추적·정지 저장 목록·입력 차단 출처·슬로우·그로기·반격 창·홀드가 남지 않는다 |
| R04 | **전투 방 연결.** Run이 Stage마다 상대 키를 정해 `MonsterManager`에 넘긴다(3단계 Q11). `MonsterManager`는 무작위 행 고르기 대신 받은 키로 스폰한다. 4단계 상대는 모든 전투·보스 Stage에서 머쉬맘(Q4). 전투 id는 `runId` 접두를 붙인다(3단계 Q13 확장). 정산 기록의 `runId`를 채운다 |
| R05 | **승리 뒤 다음 Stage(Q6).** 전투 승리 → 정산(3단계 그대로) → die 끝 모습에서 기존 승리 결과 팝업(승리·EXP·Level 전후·레벨업 토스트·연출) → 팝업 버튼 **"다음 Stage"** → 암전 → 다음 Stage. 최종보스(Stage 10) 승리면 팝업 버튼은 "결과 보기"이고 누르면 Run 성공 결과 화면(planner 기본안, 문구는 V11에서 확인) |
| R06 | **실패(사망) = 한 판 종료(Q7).** 플레이어 패배 확정 → Run 실패 확정(1회) → Run 실패 결과 화면. 사망한 그 전투의 EXP는 0(3단계 R04·R08 그대로). **그 판에서 이미 정산한 EXP와 Level은 그대로 둔다(회수·레벨 되돌림 없음).** 패배 때 3단계 패배 결과 팝업 대신 Run 실패 결과 화면을 바로 연다(planner 기본안) |
| R07 | **Run 결과 화면(Q3).** 새 화면, simplefantasy. 성공·실패, 도달 Stage(예: "Stage 6/10"), 처치 기록(처치한 상대 이름 목록), 그 판 EXP 획득 내역(정산 기록 `grantedExp` 합과 전투별), 실패면 "그 판에서 얻은 EXP는 유지됩니다"(기본안 문구, 바꿀 수 있음 L13), ~~한 판 한정 요소 소멸 안내 문구~~(2026-12-04 R32로 삭제). 버튼 "재도전" 하나. 결과 표시는 기록을 읽기만 하므로 다시 열어도 지급하지 않는다. 결과 화면 중 입력 차단 출처 `"runresult"` |
| R08 | **재도전(T01 대체).** 결과 화면 "재도전"으로 새 Run 시작. 플레이어 부활(실패였으면)·최대 HP·BattlePos2, Stage 1부터, 새 runId. Level·EXP는 그대로 이어 간다. 3단계 `RequestRestart`·결과 팝업 "다시 전투" 경로는 삭제하거나 이 경로로 바꾼다. 같은 요청 두 번은 한 번만. 진행 중 플래그가 오류로 남지 않게 한다(T02) |
| R09 | **부활·복귀(T04).** 자동 부활 억제는 유지하고, 부활은 재도전에서만 한다. 부활 경로가 없는 사망(예: 결과 화면 없이 사망이 남는 경우)을 만들지 않는다. 전투 밖 사망은 Run 실패로 처리한다. `RespawnPosition`은 Run 시작·재도전 때 BattlePos2로 정한다 |
| R10 | **Stage 진행 표시(Q3).** 전투 HUD에 "헤네시스 · Stage n/10"을 **몬스터 HP 막대 바로 아래 가운데**에 보인다. 마을 표시 이름은 데이터(`RunRuleData`)에서 읽는다(마을 표는 6단계). 방 전환 뒤 값이 바뀐다. BattleSignals·판정 문구와 겹치지 않는다(겹치면 coder가 멈추고 배치를 묻는다) |
| R11 | **1인 격리(최소, Q2).** 위 "격리". Run 소유자 한 명만 대결·진행·입력 대상이다. 다른 사용자는 Run을 시작하지 못한다 |
| R12 | **회차 1 HP(Q5 절충).** 각 전투 방에 들어갈 때 플레이어 HP를 최대로 둔다. 몬스터는 방마다 새로(표 HP). 회차 2의 R23이 이 임시 처리를 대체한다(StageRun-T02) |
| R13 | **회차 1의 임시 Stage 내용(Q4).** 탐험 Stage는 카드 없이 전투 방으로 바로 들어가고, 상점 Stage는 "상점(준비 중)" 안내를 "다음" 버튼으로 통과한다(기존 PopupGroup 모양). 회차 2·3에서 대체한다(StageRun-T01) |

- 3단계 정산 기록(R08a)의 쓸모: 회수에는 더 이상 쓰지 않는다. `runId`를 채워 결과 화면의 그 판 EXP 내역과 `[VRF]` 확인에 쓴다. 열 정리·삭제는 요구가 아니다(필요하면 L12).

### 회차 2 — 방 카드·보물·안식처·HP 유지 (처음 방향. 구체안은 [회차 2 범위](#회차-2-범위-2026-11-30-planner))

| ID | 요구 |
| --- | --- |
| R14 | **방 카드 3장 생성.** 탐험 Stage마다 서버가 전투·보물·안식처 중 3장을 뽑는다. 같은 종류는 최대 2장. 뽑기 가중치는 L3. 같은 Stage에서 다시 열어도 같은 카드(서버 기록) |
| R15 | **방 선택 팝업.** 상단 마을·다음 Stage, 가운데 카드 3장(아이콘·이름·짧은 설명), 현재 HP·레드 메소(GameDesign §7.5). 한 장을 고르면 중복 선택 차단 → 암전. 팝업 중 입력 차단. 모양은 L4(기본안 simplefantasy) |
| R16 | **보물 방.** 무작위 보상 1회 지급·결과 표시 → 다음 Stage. 보상 종류·범위는 L1 |
| R17 | **안식처 방.** HP 회복 1회·회복량과 회복 뒤 HP 표시 → 다음 Stage. 회복량·조건은 L2 |
| R18 | **레드 메소(한 판 한정 재화).** 보물·전투 보상으로 얻고 상점에서 쓴다. Run 끝·사망 때 0으로 소멸. 서버 소유·표시 `@Sync`. 얻는 곳·양은 L1·L6 |
| R19 | **NPC 배경·대화(최소).** 보물·안식처에 마을 NPC 배치·짧은 대화·선택지. 범위는 L5(회차 3으로 미룰 수 있음) |
| R23 | **Stage 사이 HP 유지로 전환(Q5).** 회차 1의 "매 전투 최대 HP"(R12)를 없애고, 한 판 안에서 남은 HP로 다음 방에 들어간다. 최대 HP는 Run 시작·재도전 때만. 회복은 안식처(R17)와 회차 3 상점 소비아이템. StageRun-T02를 닫는다 |

### 회차 3 — 상점·보스 (처음 방향. 구체안은 [회차 3 범위](#회차-3-범위-2026-12-02-planner))

| ID | 요구 |
| --- | --- |
| R20 | **고정 상점.** Stage 4·9. 레드 메소로 한 판 한정 장비·소비아이템 구매(가격·효과 표시, 구매 결과). 다음 상대가 중간보스인지 최종보스인지 표시. 상품·가격·효과는 L6, `shop-package` 적용 여부는 L7. StageRun-T01의 상점 몫을 닫는다 |
| R21 | **한 판 한정 효과.** 상점 장비·소비아이템·보물의 임시 강화가 전투 수치에 적용되고 Run 끝·사망 때 사라진다. 서버 합산·HP 단일 적용 유지(로드맵 §3 "5:" 합산 경계의 한 판 한정 보정 몫만) |
| R22 | **보스 Stage.** Stage 5 중간보스·Stage 10 최종보스(머쉬맘) 배정과 상점의 다음 보스 표시. 중간보스는 6단계까지 머쉬맘 임시(Q4). 실제 중간보스를 앞당기려면 L8과 몬스터 질문 절차 |

### 회차 4(조건부) — 격리·실제 맵 전환

사용자 지시로만 연다. 사용자별 인스턴스 맵·룸의 Maker 로컬 동작을 시험 1건으로 먼저 확인하고, 결과를 보고 사용자가 정한다. 열면 CombatFoundation-F03·CombatPause-F01·CombatCore-FU-02·CombatCore-V12·3단계 V04 맵 이탈을 함께 본다(L11).

**열지 않음(2026-12-05 사용자 결정 Q34 (가)).** 위 문단은 기록으로 남긴다. 사유는 세 가지다.
1. 완료 기준의 "다른 플레이어가 진행에 관여하지 않는다"는 R11 소유자 고정으로 충족한다고 사용자가 정했다(Q35 (가)).
2. 사용자별 동시 진행(인스턴스 룸)은 만들지 않는다. 출시 설정에서 월드 인스턴스 최대 인원을 1명으로 둔다(Q36, StageRun-T19).
3. 실제 맵 전환 확인 4건은 맵이 실제로 늘어나는 6단계로 간다. 인스턴스 시험은 6단계 Plan의 첫 시험이다(Q37 (가)). → 2026-12-05 사용자 씬 분리 요구로 둘 다 5단계 회차 2로 당겼다([5단계 Plan](5_GrowthSave.md#사용자-결정-2026-12-05-씬-분리)).

상세는 [4단계 완료 판정](#4단계-완료-판정-2026-12-05)에 있다.

## 데이터 (DataSet 표 구조)

**열 구조 제안**이며 값은 질문 답·기존 값을 쓴다. 첫 열 `id`(DataSet 규칙), 빈 칸은 default 행 값(기존 정책), 열을 뒤에 더해도 기존 행이 깨지지 않게 기본값을 둔다(로드맵 §1 확장 원칙). 마을·Stage는 순번이 아니라 고유 id로 적는다(5단계 저장 대비). 표 이름 `{대상}Data`, 로더 `Catalog/{대상}Catalog`([FileStructure §3](../FileStructure.md)).

| 표 | 회차 | 열 후보 | 메모 |
| --- | --- | --- | --- |
| `RunStageData` | 1 | `id`, `VillageId`(`henesys`), `StageNo`(1~10), `StageType`(`EXPLORE`·`SHOP`·`MIDBOSS`·`BOSS`), `MonsterKey`(보스 Stage의 상대 키, 탐험은 비움) | 10행. 4단계 값: 1~3·6~8 `EXPLORE`, 4·9 `SHOP`, 5 `MIDBOSS`·`mushmom`, 10 `BOSS`·`mushmom` |
| `RunMonsterPoolData` | 1 | `id`, `VillageId`, `RoomType`(`BATTLE`), `MonsterKey`, `Weight` | 탐험 전투 방 상대 후보. 4단계는 `mushmom` 한 행(Q4). 6단계에서 주황버섯·초록버섯 행을 더한다 |
| `RunRuleData` | 1 | 이름별 행: `FadeOutSec`=0.4, `FadeInSec`=0.4, `VillageDisplayName`=헤네시스, (회차 2) `CardCount`=3, `SameTypeMax`=2 | 3장·최대 2장은 GameDesign 규칙이라 표에 두어도 값을 바꾸지 않는다. 기존 `CombatRuleData`에 행을 더하는 대안은 coder가 기존 로더 구조를 보고 정해 WorkRecord에 적는다. `VillageDisplayName`은 6단계 마을 표가 생기면 그쪽으로 옮긴다 |
| `RoomCardData` | 2 | `id`(`battle`·`treasure`·`rest`), `Name`, `Description`, `IconRuid`, `Weight` | 값은 L3·L4 |
| `TreasureRewardData` | 2 | `id`, `VillageId`, `RewardType`(`RED_MESO`·`STAT_BUFF`·…), `Min`, `Max`, `Weight` | 범위는 L1. 메소(영구)는 5단계 |
| `RestData` | 2 | `id`, `VillageId`, `HealType`(`PERCENT`·`FLAT`), `HealValue` | 값은 L2 |
| `ShopItemData` | 3 | `id`, `VillageId`, `ShopStageNo`, `ItemType`(`EQUIP`·`CONSUMABLE`), `Name`, `Description`, `IconRuid`, `PriceRedMeso`, `EffectType`, `EffectValue` | 처음 제안이다. 확정 열·값은 [회차 3 데이터 값](#데이터-값-회차-3) |

- Run 상태(소유자·현재 Stage·runId·처치 기록·카드·레드 메소·한 판 한정 효과)는 서버 메모리에만 둔다. DataStorage는 5단계다. Stop하면 판이 사라진다(저장 실패가 아님).

## UI (msw-ui-kit 테마 simplefantasy)

한 화면 한 테마를 지킨다(3단계 회차 2 T06 기준 1~6을 새 UI에도 적용). `.ui`는 UIBuilder로만 읽고 고친다. UI는 클라이언트 전용이고 서버는 값만 보낸다.

| 화면 | 회차 | 확정·기본안 |
| --- | --- | --- |
| 암전 | 1 | 화면 전체 검은 패널, 가장 위 UIGroup, 투명도 tween 0.4초·0.4초, 터치를 막는다(Q1) |
| Stage 진행 표시 | 1 | `CombatScreen.ui`에 "헤네시스 · Stage n/10", 몬스터 HP 막대 바로 아래 가운데(Q3). 글자 색·외곽선은 테마 문서 짝 |
| 승리 결과 팝업 | 1 | 기존 `PopupGroup` 결과 팝업, 버튼 "다음 Stage"(Stage 10은 "결과 보기")(Q6) |
| Run 결과 화면 | 1 | 새 `.ui` 루트 UIGroup(제안 `ui/RunGroup.ui`, 암전 패널과 같은 파일 가능), simplefantasy 패널·버튼, 버튼 "재도전" 하나(Q3) |
| 상점 준비 중 안내 | 1(임시) | 기존 `PopupGroup` 팝업 모양에 문구 + "다음" 버튼(Q4) |
| 방 선택 팝업 | 2 | simplefantasy 카드 3장 가로, 카드 아이콘은 msw-search 후보 중 사용자 선택(L4) |
| 보물·안식처 결과 | 2 | 공통 NPC 대화·선택지 틀(L5) |
| 상점 | 3 | 상품 목록·가격·구매 버튼·보유 레드 메소. 직접 만든다(Q18, [회차 3 범위](#회차-3-범위-2026-12-02-planner)) |

- 기존 전투 중 정지 팝업 경로(`UIPopup.Open`)는 바꾸지 않는다.
- 3단계 Q21(레벨업 토스트·결과 팝업과 위쪽 몬스터 HP 막대 겹침)은 Run 결과 화면과 Stage 표시를 만들 때 다시 본다(T06 이월). 암전 패널·Run 결과 화면·결과 팝업 덮개(검은 60%)의 표시 순서(displayOrder)를 coder가 정해 WorkRecord에 적는다.

## 예정 처리 (경계)

책임 배치는 [FileStructure §4](../FileStructure.md)를 따른다. 새 최상위 폴더는 만들지 않는다. 이름은 제안이다.

| 책임 | 위치(제안) | 경계 |
| --- | --- | --- |
| Run 수명·Stage 순서·방 전환·재도전·소유자 | 새 `Managers/RunManager.mlua`(맵 @Component, ServerOnly). map01의 `MonsterManager`가 붙은 맵 엔티티에 MapBuilder로 붙인다(map01.map 변경, `[code]`에 포함). `MonsterManager`를 넓히지 않고 나누는 이유: 전투 한 번(3단계)과 한 판(4단계)의 수명이 다르다 | 맵 단위 수명. `@Logic`에 두지 않는다(Q1 (가)라 맵을 넘지 않음) |
| 전투 시작 입력·결과 보고 | `Managers/MonsterManager.mlua`: 받은 키로 스폰, 전투 id에 runId 접두, 결과를 RunManager에 알림, 소유자 기준 대결 쌍(R11), `RequestRestart`·`RestartBattle` 대체(T01·T02). 상대를 비우는 새 경로에서 `CurrentMonsterDataId`도 0으로(T08 (가)) | 1:1 단일 소유권·HP 단일 적용·정지 시계·die 1회 정지 유지 |
| 정산 기록 runId | `Player/PlayerLevelComponent.mlua`: `Settle`이 runId를 받아 기록에 채움. 그 판 EXP 합·처치 기록 조회 | 서버만 값 변경. Level·EXP 계산·정산 1회 규칙은 바꾸지 않는다. 회수 함수는 만들지 않는다 |
| 부활·복귀·HP | `Player/PlayerHealthComponent.mlua`(T04), 전투 방 진입 때 최대 HP(R12, 회차 2에서 R23으로 대체) | 자동 부활 억제 유지 |
| 표 로더 | 새 `Catalog/RunCatalog.mlua`(@Logic) | 경고 1회·무효면 Run 거부 |
| DataSet | `DataSet/RunStageData`·`RunMonsterPoolData`·`RunRuleData`(`.userdataset`·`.csv` 짝, CoreVersion은 그때의 `Environment/config`, EntryKey UUID 새로 생성) | 값은 위 표 |
| 암전·Run 결과·Stage 표시·승리 팝업 버튼 | 새 `UI/RunScreenController.mlua`(@Logic, 클라이언트), 새 `.ui`, `ui/CombatScreen.ui`(Stage 글자), `UI/UIPopup.mlua`·`ui/PopupGroup.ui`(결과 버튼 문구·동작) | UIBuilder 전용, 바인딩 주입 |
| 입력 차단 | `PlayerStateControl.SetInputBlocked(…, "transition")`·`"runresult"` 새 출처 | 정지(`CombatPause`) 시계를 전환·결과 표시에 쓰지 않는다 |

## 회차 나누기

| 회차 | 범위 | 시작 조건 | 상태 |
| --- | --- | --- | --- |
| 회차 1 — Run 뼈대 | R01~R13. 카드·보물·안식처·상점 없이 "Stage 1~10을 전투(상점은 임시 통과)로 지나 성공·실패·재도전"까지 한 판이 돈다 | ① Q1~Q7·스크린샷 상한 — **충족**(2026-11-29). ② 사용자 구현 지시 — **충족**(2026-11-29 "회차 1 시작", 기준 303a2e1) | **종료(READY — 사용자 V11 수락, 2026-11-30)**. `[code]` e8fb8c8 → 1-2 b328a47 → 1-3 9350bf7([회차 1 결과](#회차-1-결과-2026-11-30-종료)) |
| 회차 2 — 방 카드·보물·안식처·HP 유지 | R14~R19·R23과 T01 탐험 몫·T02·T03·T04·T05([회차 2 범위](#회차-2-범위-2026-11-30-planner)) | ① 회차 1 사용자 V11 수락 — **충족**(2026-11-30). ② 2026-11-30 "다음 작업 시작"(계획 시작) — 충족. ③ 막는 질문 Q8~Q13·스크린샷 상한 답 — **충족**(2026-11-30). ④ 에셋 선택(카드 아이콘 3·NPC 3) — **충족**(2026-11-30). ⑤ 사용자 구현 지시 — **충족**(2026-11-30 "회차 2 시작", 기준 79048e2) | **종료(READY — 사용자 V11 수락, 2026-12-02)**. `[code]` fc81142 → 2-1 ee53b15 → 2-2 149a1c1([회차 2 결과](#회차-2-결과-2026-12-02-종료)) |
| 회차 3 — 상점·보스 | R20~R22·R26~R31, T10·T14와 T01 상점 몫을 닫고 T15를 확인한다 | 회차 2 수락 — **충족**(2026-12-02). 시작 지시 — 2026-12-02 "회차 3 시작"(계획 준비). Q14~Q24 답과 Plan 확정 — **충족**(2026-12-02). 소리 선택 — **충족**(2026-12-02). 사용자 구현 지시 — **충족**(2026-12-02 "구현 시작") | **종료(READY — 사용자 V11 수락, 2026-12-05)**. `[code]` c8d0dcd → 3-1 6fe910b(V40-F01) → 3-2 421cf02(사용자 V11 중 요청 R32~R37)([회차 3 결과](#회차-3-결과-2026-12-05-종료)) |
| 회차 4(조건부) — 격리·맵 전환 | 위 "회차 4" | 사용자 지시(L11) | **열지 않음(2026-12-05 사용자 결정 Q34 (가))** |

각 회차: coder → 메인 `[StageRun][code]` 로컬 커밋 → 같은 버전 tester → reviewer → 사용자 V11. 4단계 완료(로드맵 단계 표 4번 완료 기준)는 회차 3까지 끝난 뒤(회차 4를 열었다면 그 뒤) 사용자가 판정한다. **2026-12-05 사용자가 회차 4를 열지 않고 4단계를 완료로 판정했다([완료 판정](#4단계-완료-판정-2026-12-05)).**

## 확인 기준

### 회차 1 AI 확인 (tester, 같은 버전)

`[VRF]` 로그·`maker_execute_script` 프로브·서버 값으로 본다. 로그만으로 화면 통과를 주장하지 않는다. 10 Stage를 매번 끝까지 싸우면 길어서, Stage를 건너뛰는 시험은 프로브(서버 함수 호출로 현재 Stage를 경계에 둠)로 하고 그 사실을 적는다.

| ID | 조건·방법 | 기대 결과 |
| --- | --- | --- |
| V01 Run 시작 | Play 시작 | 자동으로 runId 1개·Stage 1·소유자 = 그 사용자, 입력 차단 없음, 전투 id가 runId로 시작 |
| V02 Stage 순서 | 자연 승리 2회 + 프로브로 Stage 3·4·5·9·10 경계 | 표 순서대로 종류 바뀜(4·9 상점 임시 안내, 5·10 보스 머쉬맘), Stage 표시 = 서버 Stage |
| V03 전환 순서·잔존 | 승리 팝업 "다음 Stage" 뒤 전환 시각 기록, 전환 중 입력·두 번째 전환 요청, 슬로우·그로기 중 승리 | 팝업 닫힘→암전(0.4초)→정리→배치(BattlePos2)→밝힘(0.4초)→전투 순서, 암전 중 입력 무시, 전환 1회. 이전 대기 공격·칸 표시·이펙트 추적·입력 차단 출처·슬로우·그로기 0 |
| V04 성공 | 프로브로 Stage 10에 두고 자연 승리 | 승리 팝업 버튼 "결과 보기" → Run 성공 1회, 결과 화면(성공·Stage 10/10·처치 기록·EXP 내역), 다음 Stage 없음 |
| V05 실패·EXP 유지 | 승리 2회(EXP 얻음) 뒤 패배 | Run 실패 1회, 패배 전투 EXP 0, Level·EXP = 패배 직전 값(회수 없음), 결과 화면 실패·도달 Stage·처치 2·그 판 EXP 합·"유지" 문구, 레벨업 연출 0 |
| V06 실패 경계 | 승리 0회 패배, 레벨업 직후 패배, 최고 레벨(Lv5)에서 패배, 동시 전투 불능(프로브) | 모두 Level·EXP 변화 없음, 실패 결과 1개 |
| V07 중복 방지 | 결과 화면 2회 열기, "다음 Stage"·"재도전" 요청 2회, 클라이언트에서 전환·Run 시작 요청 | 지급 증가 0, 전환·재도전 1회, 클라이언트 요청 거부 |
| V08 재도전 | 실패·성공 뒤 재도전 3회 이상 | 새 runId·Stage 1·새 머쉬맘·플레이어 BattlePos2·HP 최대(부활), Level·EXP 이어짐, 3단계 "다시 전투" 경로 0 |
| V09 부활 | 패배 뒤 10초 대기 | 자동 부활 0, 재도전에서만 부활 |
| V10 중단 | 전투 중·전환 중·결과 화면 중 Stop | 결과 화면 0, 남은 예약·입력 차단·UI 없음, 다음 Play 정상 시작 |
| V11b 격리(가능한 범위) | 두 번째 사용자 조건을 프로브로 흉내 낼 수 있으면 실행, 아니면 소스 대조(어느 쪽인지 적음) | 소유자 전투·전환이 끊기지 않음, 다른 사용자 Run 시작 거부. 실제 다중 접속은 NOT_RUN |
| V12 회차 1 HP | 피해를 받고 승리 → 다음 방 | 다음 전투 시작 HP = 최대(R12) |
| V13 3단계 회귀 | 3단계 V01·V02·V05·V07 핵심, HUD V12~V15 핵심, 2단계 V10 핵심(피해 일치·×2.2·die 1회) | 3단계와 같다(결과 팝업 버튼 문구·패배 시 Run 결과 화면만 바뀜) |
| V14 데이터 오류 | RunStageData 열 누락·Stage 빈틈·모르는 StageType, RunRuleData 시간 값 오류(임시 변경 → 원 바이트 복원, SHA-256 일치) | 경고 1회·Run 시작 거부, 복원 뒤 정상 |
| V15 배치·테마 | UIBuilder 사각형으로 Stage 글자·결과 화면·암전 패널 겹침 계산, `ui_lint`, 스크린샷 | Stage 글자가 HP 막대 바로 아래 가운데, 의도한 덮개 외 겹침 0, lint 오류 0, 한 화면 한 테마 |
| V11a 빌드·로그 | refresh 뒤 `maker_build_logs`, Play 중 `maker_console_logs` | 빌드 오류 0, 런타임 Error 0 |

### 회차 1 사용자 직접 확인 (V11, PC Maker)

모두 게임 안 실제 경로가 있다. Stage 10까지 자연 플레이는 머쉬맘과 8번 싸워 길다. 원하면 tester가 Play 중 `maker_execute_script`로 현재 Stage를 9로 둔 뒤 사용자가 Stage 10만 직접 싸우는 "프로브 시연"으로 6번을 본다(프로브로 수락하면 10 Stage 자연 완주는 회차 3 V11에서 따로 본다).

1. Play를 시작하면 Stage 1 전투가 바로 시작되고, 몬스터 HP 막대 바로 아래 가운데에 "헤네시스 · Stage 1/10"이 보인다.
2. 머쉬맘을 처치하면 승리 팝업이 뜨고 버튼이 "다음 Stage"다. 누르면 화면이 검게 가려졌다 밝아지며 Stage 2 전투가 가운데 칸, HP 가득으로 시작된다. 가려진 동안 키·버튼이 동작하지 않는다.
3. Stage 4(상점)에서 "준비 중" 안내가 뜨고 "다음" 버튼으로 Stage 5로 넘어간다.
4. 도중에 일부러 쓰러지면 실패 결과 화면에 도달 Stage·처치 기록·그 판에서 얻은 EXP와 "유지" 문구가 보이고, 화면 아래 Lv·EXP는 쓰러지기 전 값 그대로다.
5. "재도전"을 누르면 Stage 1부터 새 판이 시작된다. 쓰러져 있던 캐릭터가 가운데 칸에 HP 가득으로 선다.
6. (프로브 시연 가능) Stage 10 승리 뒤 "결과 보기"로 성공 결과 화면이 보인다.

**NOT_RUN 예정(통과로 세지 않음):** 실제 다중 접속(격리), 모바일·실기기 터치·안전 영역, 실제 맵 전환(CombatFoundation-F03·CombatPause-F01·CombatCore-FU-02·3단계 V04, 새 시점은 아래 분류), 재접속 뒤 Run(세션 메모리, 범위 밖).

### 회차 1 수정 차수 1-2 (사용자 V11 결함 F01·F02)

**사용자 V11 결과(2026-11-29, 대상 `[code]` e8fb8c8):** 위 1~6 가운데 아래 두 결함 외 나머지 항목은 수락했다. reviewer가 올린 Plan 밖 조정 1~5는 추천안을 그대로 유지한다. 그 다섯 가지는 다음과 같다.

1. `RunRuleData.FadeAckTimeoutSec`=1.5
2. 재도전도 암전을 거친다.
3. 활성 마을을 `RunStageData.VillageId`에서 파생한다.
4. 팝업·결과 화면 색 차이는 7단계 다듬기로 넘긴다.
5. 실패 문구 L13 "그 판에서 얻은 EXP는 유지됩니다"는 그대로 둔다.

상세 근거는 WorkRecord에 있다.

| ID | 결함 | 처리 |
| --- | --- | --- |
| StageRun-V11-F01 | Stage 시작(방 전환·재도전)마다 지난 전투의 판정 알림(피격·패링 등)이 다시 뜬다 | **수정**, `[code]` b328a47(로컬). 원인은 클라이언트 판정 문구의 기준 순번이 새 대결 쌍에서 초기화되지 않은 것이다. 4단계 회귀다. 같은 커밋에 reviewer 정리 N01(쓰지 않는 `SetRunId` 삭제)을 넣었다 |
| StageRun-V11-F02 | 저스트 회피 성공 직후 공격해도 상대가 맞지 않는다 | **규칙 예외 구현**, `[code]` 9350bf7(수정 차수 1-3, 2026-11-30 사용자 V11 수락). 원인은 2026-11-05 규칙 "공격 점프(출발·복귀) 중 맞지 않음"이다. 저스트 슬로우로 늘어난 복귀 점프(약 1초) 동안 친 공격이 막히고 ×2.2 기회도 소비된다. 2단계 회차 C(5a605ba)부터 있던 동작이며 4단계 회귀가 아니다. 2026-11-29 사용자 결정 "저스트 성공 때만 복귀 중 맞음": 저스트 회피에 성공한 그 공격의 복귀 점프 동안에만 몬스터가 맞고, 그 밖에는 기존 규칙을 유지하며 수치는 바꾸지 않는다([GameDesign §4.2](../GameDesign.md) 예외로 반영) |

**tester 확인 기준(수정 뒤 같은 버전).** 2단계 규칙 보충이라 확인 범위는 4단계 회차 1 안에 둔다.

| ID | 조건·방법 | 기대 결과 |
| --- | --- | --- |
| V16 저스트 뒤 복귀 중 피격 | 저스트 회피 성공(가능하면 자연 입력, 안 되면 프로브로 적고) → 몬스터 복귀 점프 중 공격 | 그 공격이 맞는다(`targetHittableSegment` 거부 0), 피해가 ×2.2로 한 번 적용되고 기회 소비 1회, HP 감소 = 피해 숫자 |
| V17 평소는 그대로 막힘 | 가드 성공·일반 회피·패링 성공 뒤, 그리고 저스트가 아닌 공격의 출발·복귀 점프 중 공격 | 기존처럼 막힌다(`targetHittableSegment` 거부). 패링 뒤 그로기·반격 창 동작은 2단계와 같다 |
| V18 허용이 이어지지 않음 | 저스트 성공 공격의 복귀가 끝난 뒤 다음 공격 패턴의 출발 점프, 복귀 점프 중 승리 → 방 전환·재도전 뒤 첫 공격 | 허용은 그 한 번의 복귀 점프에서만 쓰인다. 다음 공격의 점프와 새 방·새 판에서는 막힌다 |
| V19 Stage 시작 알림(F01) | 판정(HIT·PARRY 등) 직후 승리 → 방 전환, 패배 → 재도전 | 새 Stage 시작 때 이전 판정 문구가 뜨지 않는다. 새 전투의 실제 판정은 정상 표시 |
| V13 회귀 | 2단계 V10 핵심(피해 일치·×2.2·die 1회), 슬로우·그로기·정지 중 동작 | 2단계와 같다(V16 예외 외 변화 없음) |

**사용자 V11(수정 차수):**

1. Stage가 바뀌거나 재도전할 때 지난 판정 알림이 뜨지 않는다.
2. 저스트 회피 성공 직후 바로 공격하면 머쉬맘이 맞고 큰 피해(×2.2)가 나온다.
3. 가드나 일반 회피 뒤 머쉬맘이 점프해 돌아가는 동안 공격하면 지금처럼 맞지 않는다.
4. (reviewer 추가) 쓰러진 뒤 결과 화면의 "재도전" 버튼이 실제 마우스로 한 번에 눌린다.

### 회차 2·3 확인 기준 (방향만, 회차 시작 때 planner가 채움)

- 회차 2: 카드 3장 종류 제한(같은 종류 최대 2장) 반복 표본, 같은 Stage 다시 열기에서 같은 카드, 카드 중복 선택 1회, 보물 지급·안식처 회복 1회, 레드 메소 Run 끝·사망 소멸, 팝업 중 입력 차단, Stage 사이 남은 HP 유지(R23)와 Run 시작·재도전 때만 최대 HP.
- 회차 3: 구매 1회(중복 클릭·잔액 부족 거부), 한 판 한정 효과 적용과 소멸, 상점의 다음 보스 표시, 보스 Stage 상대, 10 Stage 자연 플레이 1회 완주(사용자 V11). 확정 기준은 [V35~V48](#확인-기준-회차-3-tester-같은-버전)이다.

## 회차 1 coder 절차

### 시작 조건

1. ~~Q1~Q7 답과 스크린샷 상한 사용자 확인~~ **충족**: 2026-11-29 사용자 답(위 [사용자 결정](#사용자-결정-2026-11-29-q1q7)). 규칙 반영(GameDesign §3·§6·§7.4·§8, 로드맵 §2·§3·§4)도 2026-11-29 planner가 했다.
2. ~~사용자 구현 지시~~ **충족**: 2026-11-29 사용자 "회차 1 시작"(기준 303a2e1).
3. 기준 버전: 이 Plan 확정이 들어간 커밋. `git status --porcelain`이 비어 있거나, 범위 밖 변경이 있으면 SHA-256을 run에 적고 커밋에서 뺀다.
4. Maker 편집 모드, Play 중 아님, `maker_get_current_map`이 map01·root id와 일치, `MapBuilder.read("map/map01.map").getTileMapMode()` = 0.
5. 다른 담당이 Maker를 쓰고 있지 않음.

### 순서

1. **스킬·참조 로드**: msw-scripting + `references/verify-checklist.md`, msw-general `references/dataset.md`·`entity.md`·builder-protocol(core + map, 모델을 고칠 때만 model), msw-ui-system + `references/runtime-patterns.md`·`component-api.md`·`ui-hierarchy.md`·`ui-motion.md`(암전 tween), builder-protocol-ui §3, msw-ui-kit(simplefantasy 부품), msw-general `references/animation-state.md`(사망·stand 유지 확인).
2. **사전 확인(코드 변경 전)**: 같은 맵 안에서 플레이어를 BattlePos2로 즉시 옮기는 방법(3단계 `MoveToEntity`·`Respawn` 경로)이 1단계 이동·복귀 계약과 충돌하지 않는지 소스로 본다. 사망 모습은 3단계 엔진 기본 `DEAD`를 그대로 쓴다(새 애니메이션 없음). 새 애니메이션이 필요해 보이면 멈추고 기존 세팅 목록을 넘겨 묻는다.
3. **데이터**: RunStageData·RunMonsterPoolData·RunRuleData 짝 생성(위 값) → `maker_refresh_workspace` → `maker_build_logs`.
4. **로더**: `RunCatalog` 검증·경고 1회·무효면 Run 거부.
5. **정산 기록 runId**: `PlayerLevelComponent.Settle`에 runId 전달·기록, 그 판 EXP 합·처치 기록 조회. 회수 함수는 만들지 않는다.
6. **MonsterManager 연결**: 키 입력 스폰, 전투 id 접두, 결과 보고, 소유자 기준 대결 쌍, T01 경로 대체, T02 플래그, T08 (가).
7. **RunManager**: Run 자동 시작·소유자·Stage 진행·전환 상태·성공·실패·중단·재도전. map01 맵 엔티티에 MapBuilder로 부착.
8. **부활·복귀(T04)·회차 1 HP(R12)**.
9. **UI**: 암전 패널·Run 결과 화면·Stage 표시·승리 팝업 버튼("다음 Stage"/"결과 보기")·상점 임시 안내(UIBuilder, 바인딩 주입), 입력 차단 출처.
10. **`[VRF]` 로그**: runId·소유자·Stage·전환 단계(시각)·결과·그 판 EXP 합·재도전·거부 이유.
11. **기본 검증**: V01~V05·V07·V08·V10·V12·V11a를 한 Play 주기 안에서 최소 1회씩, V13 핵심 회귀. 스크린샷은 상한 안에서만.
12. **인계**: Stop → 편집 모드 확인, WorkRecord([StageRunWorkRecord](https://github.com/kkachi123/MapleWorldProject/blob/54d4bfd7abe661daef6a152f3c910dbd3f5241bb/Docs/ProjectSkill/Engineering/WorkRecords/StageRunWorkRecord.md), 회차 시작 때 생성) 개발 절(변경 파일·검증·미실시·Maker 재저장 목록·displayOrder·`RunRuleData` 위치 결정), 이 Plan 회차 1 상태를 "구현 후 확인 대기"로. commit은 하지 않는다(메인).

### 중단 조건

- 같은 맵 안 즉시 배치가 기존 이동·복귀 계약(1단계)과 충돌함 → 멈추고 planner·사용자 판단.
- Stage 표시가 HP 막대 아래 가운데에서 BattleSignals·판정 문구와 겹침 → 멈추고 배치를 묻는다.
- 결과·전환을 위해 기존 정지 팝업 경로의 동작을 바꿔야 함 → 멈춤.
- map01.map·`Global/`을 위 표 밖으로 고쳐야 함, 또는 새 맵이 필요해짐 → 범위 확인.
- 3단계·2단계 회귀(V13) 실패를 같은 회차에서 두 번 고쳐도 남음 → 보고.
- 환경 오류(MCP 인증·연결, 다른 월드, Stop 실패, 도구 거절) → [EnvGuides](../../EnvGuides/README.md)대로 `WAITING_ENV`.

### Maker 재저장 파일 처리

[CLAUDE.md](../../../../CLAUDE.md)의 "회차 중 Maker 재저장분" 규칙과 [FileStructure §7](../FileStructure.md)를 따른다. 이번에 빌더로 고친 `map/map01.map`·`ui/*.ui`는 `[code]`에 넣는다.

### 스크린샷 상한 (CombatCore-FU-18 적용)

2026-11-29 사용자 확정. 화면 표시 확인이 필요한 항목만 찍고 나머지는 로그·프로브로 본다.

- coder: 최대 3장. 암전이 걷힌 직후 다음 Stage 전투 화면(Stage 표시 포함) 1, 실패 결과 화면 1, 성공 결과 화면 1.
- tester(회차 1): 최대 4장. 암전 중 화면 1, 실패 결과 화면 1, 성공 결과 화면 1, 상점 임시 안내 1.

## 위험·주의

- **상대가 머쉬맘뿐:** 한 판에 머쉬맘과 8번 싸운다. 체감 반복이 크고 V11이 길다. 탐험·중간보스·최종보스 난이도 차이는 6단계 전까지 없다.
- **회차 1의 HP:** 매 전투 최대 HP라 회차 1의 한 판은 실제 목표보다 쉽다. 회차 2(R23)에서 바뀌면 같은 8연전이 어려워지므로 안식처 회복량(L2)을 함께 정해야 한다.
- **실패해도 EXP 유지:** 실패의 손해는 진행 Stage와 한 판 한정 요소뿐이다(EXP·Level은 남음). 반복 플레이로 레벨이 계속 오르는 구조이며, 레벨에 따른 능력치·스킬 포인트가 생기는 5단계에서 밸런스를 다시 본다.
- **격리:** 소유자 기준으로 바꾸지만 다른 사용자가 동시에 플레이하지는 못한다. 인스턴스 맵·룸은 Maker 로컬 Play 동작이 확인되지 않았다. 실제 다중 접속은 NOT_RUN이다. Maker Play의 Add a MultiPlayer로 사용자를 더해 시험할 수 있을 가능성이 있지만(MSW 문서 "Creating Instance Map"), 시험 전이라 미확인이다. 2026-12-05 Q38 (가)로 고쳤다(이전 문구: "실제 다중 접속은 Maker에서 확인할 수 없어 NOT_RUN"). 같은 날 결정으로 출시 때는 월드 인스턴스 최대 인원이 1명이라 동시 접속을 전제하지 않는다(StageRun-T19).
- **실제 맵 전환 추적:** CombatFoundation-F03·CombatPause-F01·CombatCore-FU-02·3단계 V04는 4단계에 실행 경로가 없다(사용자 승인, 새 시점은 아래 분류와 로드맵 §4).
- **die 유지와 암전:** 승리 팝업이 die 끝 모습 뒤에 열리고(3단계), 암전은 버튼 뒤라 처치 모습이 가려지지 않는다. 팝업 덮개·암전 패널 표시 순서는 V15에서 본다.
- **세션 메모리:** Stop·Play 다시 시작이면 판·Level이 처음으로 돌아간다(5단계 전 정상).
- **문서 정합:** [3단계 Feature](../Features/3_BattleResult.md)의 "4단계 회수용 정산 기록"·"회수는 4단계" 문구에는 2026-11-30 회차 1 종료 때 현재 결정(회수 없음)을 덧붙였다. [3단계 Plan](3_BattleResult.md)은 완료 기록이라 고쳐 쓰지 않는다.
- **MSW 공통:** 새 `.mlua`는 Refresh로 `.codeblock`이 생겨야 등록된다. `.model`·`.ui`는 빌더 전용. UI 컴포넌트는 서버에서 nil. `SpawnByModelId` parent는 맵 엔티티. Play 중 편집·refresh 금지.

## 회차 2 범위 (2026-11-30 planner)

2026-11-30 사용자 "다음 작업 시작"으로 회차 2 계획을 시작했다. 같은 날 사용자가 막는 질문 Q8~Q13과 스크린샷 상한에 답해 범위를 확정했다([답](#막는-질문-회차-2--2026-11-30-사용자-답)). 에셋도 같은 날 골랐다([에셋](#회차-2-에셋-2026-11-30-사용자-선택)). 이후 사용자가 "회차 2 시작"을 지시해 구현했고, 2026-12-02 종료했다([결과](#회차-2-결과-2026-12-02-종료)). 계획 기준 버전 e9721cc(origin/main), 구현 기준 79048e2. 아래는 계획 당시 내용이며, 실제로 달라진 점은 결과 절에 있다.

### 지금 구조 (e9721cc, 소스 구조만 읽음)

- `Managers/RunManager`(map01 서버 컴포넌트)의 단계는 IDLE·STAGE·CLEAR·SHOP·FADEOUT·HOLD·FADEIN·RESULT다. 동기화 값은 RunId·RunPhase·StageNo·StageType·VillageName·OwnerUserId·Fade 값·PopupToken·Result 값들이다.
  - 전환: `BeginTransition(action)` → `UpdateTransition`(FADEOUT → 가림 알림 → HOLD `PrepareStage` → FADEIN → `ActivateStage`).
  - 요청: `RequestAdvance(token)`(CLEAR·SHOP 확인)와 `RequestRetry(runId)`(RESULT 확인)가 단계를 확인한다.
  - 방 배치: `PlacePlayer(player, fullHp)`가 BattlePos2에 세우고, 지금은 전투 방마다 fullHp=true다(R12).
- `UI/RunScreenController`(클라이언트)는 동기화 값을 매 프레임 읽어 암전·Stage 글자·결과 화면·상점 안내를 그린다. 입력 차단 출처는 `"transition"`·`"runresult"`, 상점 안내는 PopupGroup 경로를 쓴다.
- `Catalog/RunCatalog`는 RunStageData·RunMonsterPoolData·RunRuleData를 읽는다. 탐험 Stage는 지금 RunMonsterPoolData로 바로 전투다(T01).
- 전투 밸런스 자료(DataSet 값):
  - 머쉬맘 HP 100, 공격 12, 공격 간격 3.0초에 예고 0.5~1.57초(평균 약 1.1초)가 붙어 약 4초에 한 번 공격한다.
  - 플레이어 최대 HP 100, 기본 공격 10타×1 = 10이라 반격 ×2.2를 쓰지 않으면 머쉬맘 1마리에 공격 10번이다.
  - 받는 피해는 피격 12, 가드 4(40%), 저스트·패링 0, 특수(가드 불가)는 피하지 못하면 12다. 회복 없이 피격 9번이면 쓰러진다.
  - **자연 플레이에서 전투 한 번에 받는 평균 피해는 측정한 적이 없다.** 회차 1 시험은 HP를 조절해 승패를 만들었다. 그래서 이번 회차 tester가 V33으로 표본을 잰다.

| 전투당 평균 실수(피격 12) | 전투당 피해 | 회복 없이 버티는 전투 수 | 8전 합계 피해 |
| --- | --- | --- | --- |
| 1번 | 12 | 8 | 96 |
| 2번 | 24 | 4 | 192 |
| 3번 | 36 | 2 | 288 |

한 판의 전투 수는 보스 2번(Stage 5·10)과, 탐험 6번 중 전투 카드를 고른 횟수를 더한 값이다. 전투를 최대로 하면 8번이다.

### 요구 (회차 2)

| ID | 요구 | 질문 |
| --- | --- | --- |
| R14 | **방 카드 생성.** 탐험 Stage에 들어갈 차례가 되면 서버가 전투·보물·안식처 중 3장을 뽑아 Run 상태에 그 Stage 카드로 기록한다. 같은 종류는 3장 안에서 최대 2장이다. 같은 Stage에서 다시 보내도 같은 카드다. 카드 수·같은 종류 최대는 `RunRuleData`, 종류 정의·가중치는 `RoomCardData`에 둔다 | Q8 |
| R15 | **방 선택 팝업.** 상단에 "헤네시스 · Stage n/10", 가운데에 카드 3장(아이콘·이름·짧은 설명), 아래에 현재 HP·레드 메소를 둔다(GameDesign §7.2·§7.5). 고르면 서버 요청 1회 → 서버가 소유자·단계·Stage·카드 번호를 확인 → 암전 → 고른 방 순서다. 중복 선택과 위조 번호는 거부한다. 팝업 중 전투 입력은 막힌다(새 출처 `"roomselect"`). 새 단계 `SELECT` | Q11·Q13 |
| R16 | **보물 방.** 암전이 걷히면 빈 방(BattlePos2)에서 보상을 1회 지급하고 결과(얻은 양·합계)를 보인다. 버튼 "다음" → 다음 Stage. 지급은 방 준비 때 서버가 한 번만 확정하고, 결과를 다시 열어도 다시 지급하지 않는다. 보상 표 `TreasureRewardData` | Q10 |
| R17 | **안식처 방.** 같은 방식으로 HP를 1회 회복한다(최대 HP를 넘지 않음). 회복량과 회복 뒤 HP를 보이고 "다음" → 다음 Stage. 회복 표 `RestData` | Q9 |
| R18 | **레드 메소.** 서버가 Run마다 가진다(`@Sync`). Run 시작·재도전·Run 종료(성공·실패·중단) 때 0이 된다. 방 선택 팝업·보물 결과·Run 결과 화면("레드 메소 n — 사라짐")에 보인다. 쓰는 곳(상점)은 회차 3이다 | Q10 |
| R19 | **NPC 1명과 짧은 대사(Q12 (나)).** 보물·안식처 방에 NPC 한 명을 세운다. 위치는 플레이어 반대편 칸(제안: 머쉬맘이 서던 Home 쪽)이다. **NPC는 리나·마야·밍밍부인 3명 중 방이 열릴 때마다 서버가 같은 확률로 1명을 고른다**(2026-11-30 사용자 "마야도 넣고 랜덤으로"). 고른 NPC는 카드처럼 Run 상태에 그 Stage 값으로 기록해, 다시 보내거나 다시 열어도 같은 방에서는 같은 NPC다. 같은 판에서 연속으로 같은 NPC가 나오는 것을 막는 규칙은 두지 않는다. 대사는 NPC가 아니라 방 종류(보물·안식처)를 따른다. 서버가 방 준비 때 NPC 엔티티를 놓고 방을 떠날 때 지운다. 이전 방 정리와 같은 경로다. 대화창에는 NPC 이름·대사 1~2줄과 버튼 "다음"을 두고, 보상·회복 결과 줄을 같은 창에 함께 보인다. 선택지는 없다. dialog-package는 쓰지 않는다. **회차 3 재사용 설계:** NPC(이름·stand 클립·비중)와 방 종류별 대사를 데이터 두 표로 나눈다(`RoomNpcData`·`RoomLineData`, 아래 데이터 열). NPC를 더하는 일은 행 하나를 더하는 일로 끝나야 한다. 대화창은 "이름 + 대사 + 결과 줄 + 버튼 1~N개"를 받는 공통 패널 하나로 만든다(`RunScreenController`). 회차 3 상점은 같은 패널에 상품 목록 영역과 버튼을 더해 쓴다 | Q12 |
| R23 | **Stage 사이 HP 유지(Q5, T02 닫음).** 전투 방 진입의 fullHp를 끈다. 최대 HP는 Run 시작·재도전 때만이고, 회복은 안식처뿐이다(소비아이템은 회차 3). 몬스터는 방마다 표 HP다 | Q9 |
| R24 | **흐름.** 탐험 Stage에 들어갈 차례면 방 선택 팝업이 먼저 뜬다. 그 밖에는 지금처럼 바로 암전한다. **Play 시작·재도전 때도 Stage 1 카드 선택부터다**(Q13 (가), 빈 방 BattlePos2에서 고름 → 암전 → 방). 회차 1에서 수락한 "Play 시작 = 바로 Stage 1 전투"(회차 1 V11 1번)를 바꾼다. 승리 팝업 "다음 Stage" 다음이 탐험이면 카드 팝업, 상점·보스면 바로 암전이다. 보물·안식처 "다음"도 같다. 상점(Stage 4·9) 안내는 회차 1 그대로다(T01 상점 몫 유지) | Q13 |
| R25 | **전환 안정화(T03·T04·T05).** ① `BeginTransition` 안에서 지금 단계가 전환을 시작할 수 있는 단계인지 다시 확인한다(카드 선택이 새 시작점). ② 전환 중(FADEOUT~FADEIN) 플레이어가 쓰러지면 전환을 마친 뒤 Run 실패로 확정한다. 결과가 빠지거나 부활 없이 남는 경로를 만들지 않는다. ③ 방 준비 중 실행 오류가 나도 `busy`가 풀리고, 판은 중단(결과 없음)으로 정리된다(오류 경로는 프로브로 확인) | — |

- 데이터 열 후보:
  - `RoomCardData`: `id`(battle·treasure·rest), `Name`, `Description`, `IconRuid`, `Weight`
  - `TreasureRewardData`: `id`, `VillageId`, `RewardType`(`RED_MESO`), `Min`, `Max`, `Weight`
  - `RestData`: `id`, `VillageId`, `HealType`(`PERCENT`·`FLAT`·`FULL`), `HealValue`
  - `RoomNpcData`(R19): `id`, `NpcName`, `StandClipRuid`, `Weight`. 세 행(리나·마야·밍밍부인), Weight 모두 1이다. 그림은 [에셋](#회차-2-에셋-2026-11-30-사용자-선택)에 있다
  - `RoomLineData`(R19): `id`(treasure·rest), `Line1`, `Line2`. 값은 [대사 기본안](#npc-대사-기본안)이다. 표 이름은 coder가 바꿀 수 있지만, NPC와 대사는 따로 둔다
  - 값: `RoomCardData` 세 행 Weight 1(Q8), `TreasureRewardData` RED_MESO 30~60(Q10), `RestData` PERCENT 50(Q9)
  - `RunRuleData`에 `CardCount` 3·`SameTypeMax` 2 행을 더한다. 이 둘은 GameDesign 규칙이라 값을 바꾸지 않는다.
  - 표 오류면 경고 1회 뒤 Run 시작을 거부한다(기존 정책).
- UI(제안):
  - 방 선택 팝업은 `ui/RunGroup.ui`에 새 패널로 둔다. 결과 화면과 같은 그룹이고 GroupOrder 4이며, 동시에 뜨지 않는다.
  - 보물·안식처는 NPC 대화창(R19 공통 패널)에 대사와 결과를 함께 보인다. 위치는 화면 아래쪽 또는 가운데이며, coder가 겹침을 계산해 정한다. 상점 안내(회차 1 PopupGroup)는 회차 3에서 이 패널로 옮긴다.
  - UIBuilder로만 고치고, 테마는 simplefantasy다.
- 제외(회차 3 이후):
  - 상점 구매·상품, 한 판 한정 능력치·장비 효과(R20~R22)
  - 전투 승리 레드 메소(L6)
  - 메소(영구, 5단계), 새 몬스터(6단계)
  - 전투 HUD의 레드 메소 표시(7단계 다듬기 후보 → 2026-12-04 사용자 요청으로 회차 3-2 R33에 들어옴)

### 이번 회차의 추적 분류

| ID | 분류 | 처리 |
| --- | --- | --- |
| StageRun-T01 | **탐험 몫 닫음, 상점 몫 유지** | 탐험은 카드로 대체(R14·R24). 상점 준비 중 안내는 회차 3까지 둔다 |
| StageRun-T02 | **닫음** | R23 |
| StageRun-T03 | **포함** | R25 ① |
| StageRun-T04 | **포함** | R25 ②. HP가 이어지면서 전환 직전 피해가 다음 방에 남으므로 이번에 막는다 |
| StageRun-T05 | **포함** | R25 ③. RunManager 전환·준비 경로를 이번에 고치기 때문이다 |
| StageRun-T06·T07·T08 | 유지 | 각 시점(6·7단계, 관찰) |
| BattleResult-T06 Q21 겹침 | 관찰 | 카드 팝업과 레벨업 토스트가 함께 보이는지 tester가 본다 |

### 막는 질문 (회차 2) — 2026-11-30 사용자 답

| ID | 답 |
| --- | --- |
| Q8 | (가) 같은 확률, 같은 종류 최대 2장 |
| Q9 | (가) 최대 HP 50%, 연출은 ① 문구만 |
| Q10 | (가) 레드 메소 30~60 |
| Q11 | (가) simplefantasy 틀 `Base_Card_01`에 아이콘 A1 Icon_Sword·A2 Icon_Chest·A3 Icon_Potion(2026-11-30 사용자 선택. A1은 공격 버튼과 다른 틴트 색) |
| Q12 | **(나) NPC 1명과 짧은 대사**(추천안이 아님). dialog-package는 쓰지 않으므로 StageRun-T09는 생기지 않는다. NPC는 리나·마야·밍밍부인 중 방마다 무작위 1명이다(2026-11-30 사용자 에셋 선택·정정) |
| Q13 | 사용자 입력 "디자인대로 진행" = (가) Stage 1 카드부터. 스크린샷 상한은 coder 3장·tester 4장 |

규칙이 된 답(Q8·Q9·Q10·Q12·Q13)은 GameDesign §3·§5·§6·§8에 반영했다(2026-11-30 planner).

<details><summary>질문 원문(2026-11-30)</summary>

추천은 (가)다. 숫자는 데이터라 V11 뒤에도 CSV로 바꿀 수 있다.

| ID | 질문 | 선택지 | 추천·이유 |
| --- | --- | --- | --- |
| Q8 (L3) | 카드 3장은 어떻게 뽑나요? | (가) 세 종류 같은 확률, 같은 종류 최대 2장만 / (나) 종류별 비중을 표로(예: 전투 2·보물 1·안식처 1) / (다) (가) + 전투 최소 1장 보장(새 규칙) | (가). GameDesign 그대로다. 다만 (가)면 3장 중 전투가 0장인 확률이 약 25%(24가지 중 6가지)라, 전투를 피해 안전하게 갈 수 있다(대신 EXP가 적다) |
| Q9 (L2) | 안식처 회복량과 회복 연출은? | 회복: (가) 최대 HP의 50% / (나) 30% / (다) 전부 회복. 연출: ① 문구·숫자만 ② 기존 레벨업 이펙트·소리(`LevelUp_Fast`·`AchievmentComplete`) 재사용 ③ 새 회복 이펙트·소리 검색 후 선택 | (가)+①. 회차 2에는 회복 수단이 안식처뿐이다. 위 표처럼 전투당 실수 2번이면 회복 없이 4전에서 쓰러진다. 50%면 안식처 1번이 실수 4번을 메운다. 연출은 새 에셋 없이 시작하고 V11에서 본다 |
| Q10 (L1) | 보물 보상은 무엇으로 할까요? | (가) 레드 메소만, 범위 30~60 무작위 / (나) 레드 메소만, 범위 50~100 / (다) 레드 메소 또는 한 판 한정 능력치 강화(회차 3 효과 체계를 앞당김) | (가). 쓰는 곳(상점 가격)이 회차 3이라 범위는 상대값이며 회차 3에서 가격과 함께 다시 맞춘다. 능력치 강화 보물은 회차 3 R21과 함께 넣는다(GameDesign 보물 후보 중 메소(영구)는 5단계) |
| Q11 (L4) | 카드 모양과 아이콘은? | (가) simplefantasy 패널 카드 + 종류별 아이콘(검·상자·하트/침대류)은 MSW 리소스 검색 후보 2~3개씩을 보여 드리고 선택 / (나) 아이콘 없이 색·글자 카드(임시, 7단계 교체) / (다) msw-painter로 직접 그림 | (가). 에셋은 사용자가 고르는 원칙이다. 선택하면 planner가 후보를 찾아 구현 전에 한 번 더 묻는다. 빨리 가려면 (나) |
| Q12 (L5) | 보물·안식처에 NPC·대화를 넣을까요? | (가) 회차 2는 NPC 없이 문구 팝업만, NPC·대화는 회차 3 상점과 함께 공통 틀로 / (나) 회차 2에 NPC 그림 1명 + 대사 1~2줄 + 확인 버튼(직접 만든 틀) / (다) MSWPackages `dialog-package` 도입(한 글자씩 출력·선택지·이름·초상, DataSet 대화. Space 키 진행이라 전투 키와 충돌 검토 필요) | (가). GameDesign은 보물·안식처·상점 대화를 같은 틀로 정하므로, 상점이 생기는 회차 3에서 한 번에 만드는 편이 중복이 적다. NPC 그림(리나·마야·밍밍부인)은 그때 리소스 후보로 묻는다 |
| Q13 | Run 시작 흐름과 스크린샷 상한은? | 흐름: (가) Play 시작·재도전 때도 Stage 1 카드 팝업부터(빈 방에서 고르고 → 암전 → 방) / (나) Stage 1은 지금처럼 바로 전투, 카드는 Stage 2부터. 상한: coder 3장·tester 4장 | (가)·상한 제안대로. GameDesign Stage 1~3은 모두 탐험 카드다. (가)면 회차 1에서 수락한 "Play 시작 = 바로 전투"가 바뀐다 |

</details>

- 플레이어 새 애니메이션은 필요하지 않다. 보물·안식처 방에서 플레이어는 stand로 서 있다. 새 이펙트·소리도 없다(Q9 ①).
- NPC는 고른 리소스 팩의 stand 클립 하나만 재생한다. 기존 프로젝트에 NPC 애니메이션 세팅은 없다. say·blink 같은 다른 클립은 쓰지 않는 것을 기본안으로 한다.
- 나중 질문 L1~L5는 위 Q8~Q12로 옮겼다. L6~L13은 회차 3 이후다.

### 회차 2 에셋 (2026-11-30 사용자 선택)

**선택 결과(2026-11-30 사용자):**
- 카드 틀은 `Base_Card_01`이다(planner 기본안 유지).
- 카드 아이콘은 전투 A1 `Icon_Sword`, 보물 A2 `Icon_Chest`, 안식처 A3 `Icon_Potion`이다. 셋 다 추천안이다.
  - A1은 회차 E 공격 버튼(↑)과 같은 그림이다. 카드에서는 틴트 색을 공격 버튼과 다르게 준다. 색은 coder가 simplefantasy 글자·강조색 안에서 고르고 스크린샷으로 보인다.
  - 세 아이콘 모두 틴트 부품이라 `color`를 반드시 지정한다.
- NPC는 리나(N1)·마야(N2)·밍밍부인(N3) 3명이다. 사용자 입력은 처음 "2명, 리나랑 밍밍부인"이었고, 정정 입력은 "npc는 그냥 마야도 넣고 랜덤으로 나오게 해줘"였다.
  - 보물·안식처 방이 열릴 때마다 서버가 같은 확률(`RoomNpcData` Weight 1)로 1명을 고른다.
  - 방별 고정 배정은 하지 않는다.
- 대사는 아래 기본안 그대로이고, 방 종류를 따른다. 값은 CSV에 두고, 사용자가 V11에서 고칠 수 있다.
- 아래 후보 표는 기록으로 남긴다. 고르지 않은 B1~B8은 미선택이다.

- 썸네일은 링크로 볼 수 있다.
- simplefantasy 부품은 리소스 검색 API에 없어 썸네일 링크가 없다(테마 문서의 RUID). 고르면 coder 스크린샷으로 확인한다.
- planner는 이름·크기·태그로만 골랐고, 그림을 직접 확인하지 못했다.

**카드 틀(테마 부품, 추천 1개):** simplefantasy `Base_Card_01` 196×264, `552a11490267476daec41dac4e8fd920`, Sliced, 글자 #757474. 카드 3장 가로 배치용이다.

**카드 아이콘** (A = simplefantasy 우선 추천, B = MSW 리소스 대안). 한 화면 한 테마 원칙상 세 아이콘을 같은 묶음(A 또는 B)에서 고르기를 권한다.

| 카드 | 후보 | 이름 | RUID | 종류 | 크기 | 썸네일 |
| --- | --- | --- | --- | --- | --- | --- |
| 전투 | A1 | simplefantasy Icon_Sword(틴트, 색 지정 필요) | 3119d2807ea7466e8e9056d0590a35cc | 테마 부품(sprite) | 60×60 | 없음. 지금 공격 버튼(↑)에 쓰는 아이콘과 같음 |
| 전투 | B1 | 영웅의 글라디우스 | 8dc53a706b0f4d16947870f96153ddb8 | sprite(item) | 32×32 | https://mod-resource-search-images.dn.nexoncdn.co.kr/maplestory_world/8dc53a706b0f4d16947870f96153ddb8.png |
| 전투 | B2 | 화려한 검 | ca56486c7c394341b8e845653fb8ed73 | sprite(item) | 32×32 | https://mod-resource-search-images.dn.nexoncdn.co.kr/maplestory_world/ca56486c7c394341b8e845653fb8ed73.png |
| 전투 | B3 | 낡은 철검 | d0ff3ba326c74df4b81f37108d3cd2ce | sprite(item) | 28×28 | https://mod-resource-search-images.dn.nexoncdn.co.kr/maplestory_world/d0ff3ba326c74df4b81f37108d3cd2ce.png |
| 보물 | A2 | simplefantasy Icon_Chest | 50baeda901af47d78bd8264f5b903d5b | 테마 부품(sprite) | 60×60 | 없음 |
| 보물 | B4 | 보물상자(매직박스) | 20724aa0526d4f6cba6a9695a07e1126 | sprite(item) | 32×28 | https://mod-resource-search-images.dn.nexoncdn.co.kr/maplestory_world/20724aa0526d4f6cba6a9695a07e1126.png |
| 보물 | B5 | 해적왕의 보물상자 | c57ec2e68acf4c3ab6213052d1a78bbc | sprite(item) | 32×32 | https://mod-resource-search-images.dn.nexoncdn.co.kr/maplestory_world/c57ec2e68acf4c3ab6213052d1a78bbc.png |
| 보물 | B6 | (이름 없음, 소비 아이템 상자류) | a35c8fabe25e462f8750acadb2ffbf02 | sprite(item) | 76×80 | https://mod-resource-search-images.dn.nexoncdn.co.kr/maplestory_world/a35c8fabe25e462f8750acadb2ffbf02.png |
| 안식처 | A3 | simplefantasy Icon_Potion(틴트, 색 지정 필요) | 1d302b29bdce4e0ebf1ec903e363550c | 테마 부품(sprite) | 60×60 | 없음 |
| 안식처 | B7 | 빨간 포션 | 234aca1a4ce946119b68e3717991e775 | sprite(item) | 28×28 | https://mod-resource-search-images.dn.nexoncdn.co.kr/maplestory_world/234aca1a4ce946119b68e3717991e775.png |
| 안식처 | B8 | 두근두근 하트 | 68c0d452563e464d9ac306f3bd938166 | sprite(item) | 32×32 | https://mod-resource-search-images.dn.nexoncdn.co.kr/maplestory_world/68c0d452563e464d9ac306f3bd938166.png |

- 추천: A1·A2·A3. 같은 테마라 크기와 화풍이 맞는다.
- B 묶음은 32px 안팎의 아이템 아이콘이라 카드 안에서 2배 정도 키우면 흐릴 수 있다.

**NPC** (resource_pack, npc. stand 클립을 쓰고, 썸네일은 stand 움직임 그림)

| 후보 | 이름 | 팩 | stand 클립 RUID | 크기 | 썸네일 |
| --- | --- | --- | --- | --- | --- |
| N1 | 리나 | npc/1010100.img | b8c2435f7932499cb9e78cbc402e4399 | 52×68 | https://mod-resource-search-images.dn.nexoncdn.co.kr/maplestory_world/b8c2435f7932499cb9e78cbc402e4399.gif |
| N2 | 마야 | npc/1012101.img | 166c21f165a442f9ad2eb6df8a75d435 | 44×72 | https://mod-resource-search-images.dn.nexoncdn.co.kr/maplestory_world/166c21f165a442f9ad2eb6df8a75d435.gif |
| N3 | 밍밍부인 | npc/1012106.img | c35aa5c9cee94ff48fbd3f2b001de5e5 | 48×72 | https://mod-resource-search-images.dn.nexoncdn.co.kr/maplestory_world/c35aa5c9cee94ff48fbd3f2b001de5e5.gif |

- 선택: 셋 모두(방마다 무작위 1명). 셋 다 GameDesign §5 헤네시스 NPC 목록에 있다.
- 각 팩에는 stand 외에 say·eye(또는 blink)·move(또는 hair) 클립이 있지만 쓰지 않는다.

### NPC 대사 기본안

| 방 | 대사(1~2줄) | 결과 줄(서버 값) |
| --- | --- | --- |
| 보물 | "여기까지 오다니 대단하네요!" / "작은 선물이에요. 조심히 가세요." | "레드 메소 +{n} (합계 {total})" |
| 안식처 | "많이 지쳐 보이네요." / "잠깐 쉬었다 가요. 힘이 날 거예요." | "HP +{n} ({hp} / {max})" |

대사는 방 종류를 따르고(누가 나와도 같은 방이면 같은 대사), `RoomLineData`의 데이터라 V11 뒤에도 CSV로 바꿀 수 있다.

### 확인 기준 (회차 2, tester 같은 버전)

| ID | 조건·방법 | 기대 결과 |
| --- | --- | --- |
| V20 카드 규칙 | 프로브로 카드 생성 200회 이상, 자연 흐름 표본. **새 Play 비교(2026-12-02 추가):** 새 Play를 3번 이상 켜고 같은 조작으로 Stage 1 카드·첫 보물 금액·NPC를 비교한다(난수 직접 호출·가중치 조작·카드 강제 없음) | 같은 종류 3장 0회, 종류 분포가 Q8 답과 맞음, 3장. 새 Play마다 같은 순서가 되풀이되지 않음(한 항목만 우연히 같은 것은 정상) |
| V21 같은 카드 | 같은 Stage에서 팝업 다시 보내기, 클라이언트 재요청 | 같은 카드 |
| V22 선택 1회 | 카드 연타, 클라이언트 위조(잘못된 번호·Stage·단계·다른 사용자) | 전환 1회, 위조 거부 |
| V23 보물 | 보물 방 3회 이상 | 지급 1회·범위 안, 레드 메소 합 = 지급 합, 결과 다시 열기 증가 0 |
| V24 안식처 | HP 40·90·100에서 안식처 | 회복량 = Q9 값, 최대 HP 상한, 결과 문구 = 서버 값 |
| V25 HP 유지 | 피해 받고 승리 → 다음 전투·보물·안식처·상점·보스 | 남은 HP 그대로(T02 닫음), Run 시작·재도전만 최대 |
| V26 레드 메소 소멸 | 보물 뒤 실패·성공·Stop·재도전 | 결과 화면 "사라짐" 표시, 새 판 0 |
| V27 흐름 | Run 시작·재도전(Q13), 승리 뒤 다음이 탐험·상점·보스인 경우, 보물·안식처 "다음" | R24 순서. 상점 Stage 4·9 앞 카드 없음 |
| V28 입력 차단 | 카드 팝업·보물·안식처 결과 중 키·화면 버튼 | 전투 동작 0, 닫힌 뒤 정상 |
| V34 NPC·대사(R19) | 보물·안식처 방 각 2회 이상, 그 뒤 전투·상점·보스 방, 재도전. NPC 고르기는 프로브로 300회 이상, 결과 다시 열기 | NPC가 방마다 1명 stand로 보임(빈 그림 0), 세 명 모두 나옴, 분포가 Weight 1:1:1과 맞음, 같은 방에서 다시 열어도 같은 NPC, 방을 떠나면 엔티티 0, 이름 = `RoomNpcData`, 대사 = 방 종류의 대사, 플레이어·HP 막대·대화창과 겹침 0, 다른 방에 NPC 0 |
| V29 전환 안정화 | `BeginTransition` 잘못된 단계 호출(프로브), 전환 중 HP 0(프로브), 방 준비 중 오류 주입(프로브, 가능하지 않으면 소스 대조라고 적음) | 거부, 실패 결과 1회·부활 경로 있음, `busy` 해제·판 중단·다음 판 정상 |
| V30 데이터 오류 | 새 표 5개(`RoomNpcData`·`RoomLineData` 포함)와 `RunRuleData` 새 행 오류(임시 변경 → 원 바이트 복원, SHA-256) | 경고 1회·Run 시작 거부, 복원 뒤 정상 |
| V31 배치·테마 | UIBuilder 사각형·`ui_lint`·스크린샷 | 카드 팝업이 Stage 글자·HP 막대·십자 버튼과 의도한 덮개 외 겹침 0, lint 오류 0, simplefantasy |
| V32 회귀 | 회차 1 V01~V12 핵심, V16~V19(F01·F02) | 같다(흐름은 R24만 바뀜) |
| V33 밸런스 자료 | 자연 입력 전투 3회 이상, 전투마다 받은 피해·걸린 시간 기록 | 판정 아님. Q9 회복량 검토 자료 |
| V11a 빌드·로그 | refresh 뒤 빌드, Play 중 콘솔 | 오류 0 |

**사용자 V11(회차 2, PC Maker):**

1. Play 직후 Stage 1에 카드 3장이 뜨고, 고르면 암전 뒤 그 방으로 간다(회차 1의 "바로 전투"에서 바뀜, Q13).
2. 보물 방에서 NPC가 짧게 말하고 레드 메소를 주며, 방 선택 팝업에 합계가 보인다.
3. 안식처에서 NPC가 짧게 말하고 HP가 회복된다.
4. 전투에서 깎인 HP가 다음 방에도 그대로 남는다.
5. 실패하거나 재도전하면 레드 메소가 사라지고 HP는 가득 찬다.
6. 할 수 있으면 10 Stage를 끝까지 한 번 해 보고 난이도(회복량·보상)를 알려 주면 된다. 필수는 아니다.

### 회차 2 coder 절차

**시작 조건:**

1. ~~Q8~Q13 답과 에셋 선택~~ **충족**(2026-11-30). 카드 틀은 Base_Card_01, 아이콘은 A1·A2·A3다. NPC는 리나·마야·밍밍부인 중 무작위 1명이고, 대사는 기본안이다.
2. ~~사용자 구현 지시~~ **충족**(2026-11-30 "회차 2 시작", 기준 79048e2).
3. 기준 버전: 이 Plan이 들어간 커밋, `git status --porcelain`이 깨끗할 것.
4. Maker 편집 모드, map01·`TileMapMode` 0.
5. 다른 담당이 Maker를 쓰지 않을 것.

**순서:**

1. 스킬·참조 로드: msw-scripting + verify-checklist, msw-general dataset·builder-protocol, msw-ui-system + runtime-patterns·component-api, builder-protocol-ui §3, msw-ui-kit simplefantasy.
2. 데이터: 새 표 5개(`RoomCardData`·`TreasureRewardData`·`RestData`·`RoomNpcData`·`RoomLineData`, `.userdataset`+`.csv`, 새 EntryKey)와 `RunRuleData` 행 → `RunCatalog` 검증.
3. RunManager:
   - `SELECT` 단계, 카드 생성·기록, `RequestSelectRoom(stageNo, index)`
   - 보물·안식처 방 준비(지급·회복 1회 확정)와 "다음" 요청
   - 레드 메소 `@Sync`
   - R23(fullHp 끔), R24 흐름, R25 ①②③
4. NPC(R19): NPC `.model`을 `RootDesk/MyDesk/Models/`에 ModelBuilder로 만든다. 방식은 coder가 정해 WorkRecord에 적는다. 3명에게 각각 모델을 만들 수도 있고, 공통 모델 하나를 두고 생성 뒤 `StandClipRuid`로 그림만 바꿀 수도 있다. 어느 쪽이든 NPC를 더하는 일은 `RoomNpcData` 행 추가로 끝나야 한다. 서버는 방 준비 때 Weight로 NPC를 고르고 그 Stage 값으로 기록한다. MapleTile이라 몸체 없이 그림만이고, 바닥 기준 위치에 둔다. 서버가 방 준비 때 map01을 부모로 생성하고, 방을 떠날 때 지운다. 플레이어를 보게 FlipX를 확인한다.
5. UI: 방 선택 패널(RunGroup), NPC 대화 공통 패널(이름·대사·결과 줄·버튼), 결과 화면 레드 메소 줄, 입력 차단 `"roomselect"`.
6. `[VRF]` 로그: 카드·선택·지급·회복·레드 메소·HP·NPC 생성·삭제·전환 거부 이유.
7. 기본 검증: V20~V28·V34·V11a를 한 Play 주기 안에서, V32 핵심. 스크린샷은 상한 안에서 찍는다(카드 팝업·보물 NPC 대화·안식처 NPC 대화).
8. 인계: Stop → 편집 모드, WorkRecord 개발 절. commit은 메인이 한다.

**중단 조건:** 회차 1과 같다. 추가로 아래 세 경우에 멈춘다.
- 카드 팝업이 기존 UI와 겹친다.
- 아이콘이 고른 후보로 보이지 않는다.
- 새 애니메이션·이펙트가 필요해진다.

**스크린샷 상한(확정, 2026-11-30 사용자, Q13):**
- coder 3장: 카드 팝업, 보물 NPC 대화, 안식처 NPC 대화.
- tester 4장: 위 셋과 레드 메소 소멸이 보이는 실패 결과 화면.

### 위험·주의 (회차 2)

- **난이도:** HP가 이어지면 머쉬맘 8연전이 회차 1보다 크게 어려워진다. 자연 플레이 피해를 측정한 적이 없어서, Q9 값은 V33과 V11을 본 뒤 CSV로 다시 맞출 수 있다.
- **전투 회피:** Q8 (가)에서 전투 카드를 피해 가면 EXP가 줄지만, 쓰러질 위험도 줄어든다. 의도에 맞는지 V11에서 본다.
- **레드 메소 쓸 곳 없음:** 회차 3 상점 전까지는 모으기만 한다. 범위(Q10)는 회차 3 가격과 함께 다시 본다.
- **흐름 변경(확정, Q13):** 회차 1에서 수락한 "Play 시작 = 바로 전투"가 "Play 시작 = 카드 선택"으로 바뀐다. Feature 문서의 Run 시작 줄도 회차 2 종료 때 바꾼다.
- **NPC 작업 추가(Q12 (나), 2026-11-30 추가):** 회차 2 작업이 NPC 모델(3개 또는 공통 1개), 무작위 선택·기록, 생성·삭제, 대화 패널만큼 늘어난다. 세 그림의 크기(52×68·44×72·48×72)가 달라 바닥 높이와 대화창 위치가 NPC마다 맞는지 본다. 회차 3 상점이 이 패널을 그대로 쓸 수 있게 이름·대사·결과 줄·버튼 영역을 처음부터 나눠 둔다.
- **NPC 방향·위치(2026-11-30 추가):** 메이플 NPC 그림은 대개 왼쪽을 본다. 플레이어(BattlePos2) 쪽을 보도록 FlipX가 필요한지 스크린샷으로 확인한다. NPC는 플레이어와 겹치지 않는 Home 쪽 칸에 서고, 대화창이 NPC나 HP 막대를 가리지 않아야 한다(V34).
- **아이콘 중복(2026-11-30 추가, 사용자 A1 선택):** A1 Icon_Sword는 회차 E 공격 버튼(↑)에 이미 쓴다. 카드에서는 틴트 색을 공격 버튼과 다르게 준다. 그래도 헷갈리는지는 V11에서 사용자가 본다.
- **NPC 무작위(2026-11-30 추가):** 판이 짧으면 같은 NPC만 연속으로 볼 수 있다. 연속 중복을 막는 규칙은 두지 않기로 했다(사용자 정정 지시). 문제로 보이면 V11에서 따로 묻는다.
- **그림 미확인(2026-11-30 추가):** planner는 이름·크기·태그로만 골랐고 그림을 직접 보지 않았다. 고른 simplefantasy 부품은 썸네일 링크도 없다. coder 스크린샷에서 다르게 보이면 중단 조건(아이콘이 고른 후보로 보이지 않음)으로 멈춘다.

## 회차 1 결과 (2026-11-30 종료)

- **판정: READY(사용자 V11 수락).** 한 승인 범위 안에서 세 번 구현했다. 차수마다 같은 버전 tester(FAIL 0) → reviewer WAITING(결함 0, 사용자 확인만 남음) → 사용자 V11 순서였다. 4단계 완료가 아니다. 회차 2·3과 조건부 회차 4가 남았다.

| 차수 | `[code]` (트리) | 범위 | 사용자 V11 |
| --- | --- | --- | --- |
| 1 | e8fb8c8 (736b3935) | R01~R13 | 2026-11-29: 결함 F01·F02 보고, 나머지 수락("나머지는 ㄱㅊ은 것 같음"), Plan 밖 조정 1~5 추천안 유지 |
| 1-2 | b328a47 (6f5bb3ea) | StageRun-V11-F01 수정, reviewer N01(`SetRunId` 삭제) | 1-3과 함께 확인 |
| 1-3 | 9350bf7 (d3f61ffe) | StageRun-V11-F02 규칙 예외(저스트 성공 공격의 복귀 점프만 피격), Maker 재저장분 | 2026-11-30 수정 차수 1~4 "모두 괜찮음"(실제 마우스 재도전 포함) |

- **요구:** R01~R13 완료. R14~R23은 회차 2·3이다. 3단계 넘어온 것 중 BattleResult-T01(다시 전투)·T02(restarting 플래그)·T04(부활·`RespawnPosition`)·T08 (가)(상대 비우기 짝)와 runId·전투 id 접두는 이번 회차로 처리했다.
- **AI 확인 요약**(대상 버전 같음, git 대조):
  - 회차 1 tester: V01~V12·V14 PASS. 단 V02 Stage 9 도착, V07 일부, V10 결과 화면 중 Stop, V11b는 프로브이거나 미실행이다. V13·V15는 부분 PASS다.
  - 수정 차수 tester: V16~V19 PASS(저스트는 자연 키 입력), V13 부분 PASS.
  - 빌드·런타임 오류는 0이다(시험 도구 타이머 흔적 `LEA-3051` 제외).
  - 상세는 [WorkRecord](https://github.com/kkachi123/MapleWorldProject/blob/54d4bfd7abe661daef6a152f3c910dbd3f5241bb/Docs/ProjectSkill/Engineering/WorkRecords/StageRunWorkRecord.md) QA·리뷰 절에 있다.
- **사용자 결정:**
  - F02 규칙 예외 "저스트 성공 때만 복귀 중 맞음"(2026-11-29, [GameDesign §4.2](../GameDesign.md), 2단계 규칙 보충은 [CombatCore 후속 계획](CombatCore.md)에 연결).
  - TransitionGroup GroupOrder 5 그대로 커밋(2026-11-30). 파일 값이 Maker 재저장으로 10에서 5로 바뀌었고, 5도 다른 그룹(0~4)보다 커서 덮개는 가장 위다.
  - Plan 밖 조정 1~5 추천안 유지([수정 차수 절](#회차-1-수정-차수-1-2-사용자-v11-결함-f01f02)).
- **재저장분 기록:**
  - `ui/CombatScreen.ui`의 재저장 변경(엔티티 배열·키 순서만, 의미 변화 0)은 e8fb8c8에 들어갔다. 이 변경은 회차 시작 전(기준 303a2e1)부터 작업 트리에 있었다. 이번 회차에 UIBuilder로 Stage 글자를 더한 범위 안 파일이라 함께 넣었다. 따라서 CLAUDE.md의 "회차 중 Maker 재저장분" 규칙을 그대로 적용한 경우가 아니다(reviewer 2026-11-29 판단).
  - 9350bf7의 재저장분은 둘로 나뉜다.
    - map01의 `script.RunManager` 기본값 직렬화, CombatScreen·RunGroup 순서 변경: 그 규칙의 예외(기본값·순서뿐)에 해당한다.
    - TransitionGroup 10→5: 값 변경이라 예외가 아니며, 사용자 결정으로 넣었다.
- **측정값(F02):**
  - 저스트 확정 뒤 약 0.6초 안에 공격을 시작하면 10타 모두 맞고, 약 1.0초까지는 일부만 맞는다.
  - 반격 기회(×2.2)는 2.0초 그대로다(tester 2026-11-30). GameDesign §4.2에 옮겼다.
- **NOT_RUN**(통과로 세지 않음):
  - 실제 다중 접속·지연(`set_latency`), 모바일·실기기 터치, 실제 맵 전환(새 시점은 [분류](#3단계이전-단계에서-넘어온-것-분류))
  - 10 Stage 자연 완주: Stage 2→9는 프로브로 건너뜀. 회차 3 V11에서 본다.
  - 결과 화면 중 Stop(tester 실행), 암전이 결과 화면·HUD를 덮는 순간의 화면
  - `ui_lint`·UIBuilder 사각형 계산(tester). reviewer 정적 실행은 ERROR·WARN 0이었다.
  - 3단계 Q21(레벨업 토스트와 Stage 글자·HP 막대 겹침, [BattleResult-T06](3_BattleResult.md#추적) 이월)
  - 전투 중 정지 팝업 동작(게임 안 경로 없음)
- **관찰(닫음):** tester의 Maker 시뮬 클릭이 "재도전" 버튼에 간헐적으로 전달되지 않았다. reviewer는 제품 결함 근거가 없다고 판단했고, 사용자가 실제 마우스로 한 번에 눌림을 확인했다(V11 4).
- **남은 위험:** 아래 추적 StageRun-T03~T08(T03~T05는 회차 2에서 닫음).

## 회차 2 결과 (2026-12-02 종료)

- **판정: READY(사용자 V11 수락).** 한 승인 범위 안에서 세 번 구현했다. 마지막 버전 149a1c1에서 reviewer의 열린 결함은 0이었고, 남은 필수 확인은 사용자 V11뿐이었다. 4단계 완료가 아니다.

| 차수 | `[code]` (트리) | 범위 | 판정 흐름 |
| --- | --- | --- | --- |
| 2 | fc81142 (a3a559de) | R14~R19·R23~R25 | tester FAIL 0 → reviewer CHANGES_REQUIRED(StageRun-V34-F01) |
| 2-1 | ee53b15 (71b5c1d0) | V34-F01·N04 수정, 카드 설명 줄바꿈, Maker 재저장 4개 | tester FAIL 0 → reviewer WAITING, 새 Play 3번 비교 요청 → StageRun-V20-F01 FAIL 확정 |
| 2-2 | 149a1c1 (973f5868) | V20-F01 수정 | tester FAIL 0 → reviewer WAITING(열린 결함 0) → 2026-12-02 사용자 V11 "모두 괜찮음" |

- **결함·메모 처리:**
  - **StageRun-V34-F01(수정):** NPC가 바닥에서 약 0.42 유닛 떠 있었다. 발판 높이를 구해(`GetGroundY`) 그 위에 세운다.
  - **N04(수정):** 제품 코드에 남은 오류 주입 훅 `_T.failNextPrepare`를 지웠다.
  - **StageRun-V20-F01(수정):** 새 Play 3번의 첫 카드(전투·보물·전투)·보물 금액(+48)·NPC(마야)가 모두 같았다. `math.random`이 Maker의 새 Play마다 같은 순서를 냈다. 7곳(`RunCatalog` 5, `MonsterAttackComponent` 2)을 서버 `_UtilLogic` 난수로 바꿨다. 확률·가중치·수치는 바꾸지 않았다.
- **사용자 결정(2026-12-02):**
  - 카드 설명 줄바꿈: "함께 고치기"(회차 2-1).
  - `RoomCardData` UseService 1→0: "0으로 커밋에 포함"(회차 2-1).
  - `MonsterAttackComponent` 난수 2곳: "함께 고치기". 원래 회차 2 범위 밖(2단계 코드)이라 이 결정으로 범위를 넓혔다(회차 2-2).
- **재저장분 기록(ee53b15):** map01의 `RunManager` @Sync 기본값 8개, `NPCs.directory`의 StudioVersion 표기, RunGroup 키 순서(값 차이 0)는 CLAUDE.md "회차 중 Maker 재저장분" 예외에 해당한다. `RoomCardData` UseService는 값 변경이라 예외가 아니며 위 사용자 결정으로 넣었다.
- **요구:** R14~R19·R23·R24·R25 완료.

**확인 상태**(상세는 [WorkRecord](https://github.com/kkachi123/MapleWorldProject/blob/54d4bfd7abe661daef6a152f3c910dbd3f5241bb/Docs/ProjectSkill/Engineering/WorkRecords/StageRunWorkRecord.md) QA·리뷰 절. fc81142는 전체, ee53b15·149a1c1은 변경분과 그 영향만 다시 확인했다)

| ID | 상태 | 한정 |
| --- | --- | --- |
| V20 | PASS | ee53b15의 새 Play 비교는 FAIL이었고 149a1c1에서 PASS. 새 Play A~D의 카드·금액·NPC 조합이 모두 달랐다. E=A, G=F는 카드만 같았고 reviewer가 우연으로 판단했다 |
| V21·V23~V28·V31 | PASS | V31 암전 시각은 회차 1 근거. `ui_lint` 오류 0·경고 40(동시에 뜨지 않는 화면끼리의 겹침) |
| V22 | PASS | 다른 사용자 위조는 NOT_RUN(T16) |
| V29 | PASS | ③ 방 준비 오류 주입은 fc81142에서 실행했다. 훅을 지운 뒤는 소스 대조다 |
| V34 | PASS | 선택·기록·생성·삭제·대사는 fc81142, 바닥 높이는 ee53b15(세 NPC y 0.58, 발판 0.58000004) |
| V11a | PASS | 시험 도구 타이머 `LEA-3051` 제외 |
| V30 | **부분** | tester는 검증 함수 28건을 직접 호출했다. 파일 바이트 시험은 coder가 3개 표(`RoomLineData`·`RunRuleData`·`RoomNpcData`)만 했고 tester는 NOT_RUN(T15) |
| V32 | **부분** | F01·F02와 핵심 경로만 확인. 회차 1 V07·V09·V11b·V13 일부 NOT_RUN(T15) |
| V33 | **자료만** | 판정 아님. 방어 없는 자연 전투 1회(44.6초, 받은 피해 96). 방어를 포함한 표본은 NOT_RUN(T15) |

- **사용자 V11(2026-12-02, PC Maker, 149a1c1):** 목록 1~8에 "모두 괜찮음"이라고 답했다.
  - 목록 1~7은 다음과 같다. 문구 전문은 WorkRecord "회차 2-2 리뷰" 절에 있다.
    1. 카드 문구·아이콘
    2. "다음 Stage" 실제 마우스 클릭과 카드 팝업의 토스트·쓰러진 몬스터 배경
    3. 공격 순서·대응
    4. HP 유지
    5. 보물 NPC·대화창·합계와 안식처 회복
    6. 실패 결과와 재도전 클릭
    7. 새 Play마다 다름
  - 8번 난이도는 선택 항목이고 **따로 의견이 없었다.** 난이도 평가나 V33 통과로 세지 않는다.
- **NOT_RUN**(통과로 세지 않음):
  - 다른 사용자 위조, 다중 접속·지연, 모바일·실기기, 실제 맵 전환
  - 10 Stage 자연 완주(회차 3 V11)
  - 발판 없는 경로의 실제 판 중단, special.random 칸의 분포·Play 간 비교, 공개 서버의 난수
  - 위 표의 V30·V32·V33 남은 부분
  - 149a1c1의 패배 흐름(AI). 사용자 V11 6번이 실패 결과·재도전을 확인했다
  - 레벨업 토스트와 카드 팝업이 겹치는 화면(AI, [BattleResult-T06](3_BattleResult.md#추적) 이월)
- **관찰(닫음):** tester의 Maker 시뮬 클릭이 결과 팝업·재도전 버튼에 전달되지 않는 때가 있었다. 회차 1과 같은 현상이며, 사용자가 실제 마우스 클릭을 V11 2·6번에서 확인했다.
- **추적 변화:** T01 탐험 몫과 T02~T05를 닫고 T10~T16을 새로 만들었다(아래).

## 회차 3 범위 (2026-12-02 planner)

2026-12-02 사용자 "회차 3 시작"으로 계획을 준비했고, 같은 날 사용자가 Q14~Q24에 답해 범위를 확정했다. 이어서 소리를 고르고 "구현 시작"으로 **구현을 승인했다.** 조사 기준 버전은 86b7a4a이고 제품 코드는 149a1c1과 같다.

### 조사 결과

**사실(소스·CSV를 읽음. 실행하지 않음)**

- **상점 Stage:** `RunManager`는 SHOP 단계와 팝업 토큰만 세운다. 상대를 지우고 NPC는 없다. 화면은 `UIPopup` 결과 팝업을 빌린 "준비 중" 안내다(T01 상점 몫).
- **레드 메소:** 서버 정수 `RedMeso`(@Sync)다. 늘어나는 곳은 `ApplyTreasure` 하나, 0이 되는 곳은 판 시작·종료·중단이다. 쓰는 경로가 없다.
- **표 검증:** `RunCatalog`의 `ValidateLines`는 `treasure`·`rest`만, `ValidateTreasure`는 `RED_MESO`만 받는다. 상점 대사나 강화 보상 행을 넣으려면 코드도 고쳐야 한다.
- **대화 패널:** `DialogPanel`은 ROOM 단계에만 보이고 버튼도 ROOM만 확인한다. 상점에 쓰려면 조건을 넓히고 상품 목록을 더해야 한다.
- **플레이어 공격:** `PlayerCombatComponent.DoAttack`이 시전 때 `WeaponAttack(1) × SkillDamage(1) × 반격 배율`을 고정한다. `CalcDamage`는 **타격마다 내림**한다. 한 번에 10타라 일반 공격은 10, 몬스터 HP는 100이다.
  - 그래서 타격당 피해를 1.2배나 1.5배로 올려도 일반 공격은 그대로 1이다. 반격은 2.2배가 2로 내려가 한 번에 20이다.
  - 정수로 늘어나는 것은 타수(`SkillAttackCount`)나 타격당 +1(2배)이다.
- **플레이어가 받는 피해:** `PlayerHealthComponent.ResolveIncomingDamage`가 몬스터 공격력(12) × 방어 결과를 내림해 HP에 한 번 적용한다.
- **최대 HP:** `PlayerHealthComponent.OnBeginPlay`가 접속 때 한 번만 표 값(100)을 쓴다. 판마다 되돌리는 코드가 없다.
- **회복:** `ApplyRest`에 비율·고정·전체 회복과 상한 처리가 있다.
- **입력:** 키는 방향키와 WASD만 쓴다. 소비아이템 키·버튼은 없다. 전투 HUD에 레드 메소 표시가 없다.
- **결과 화면:** 레드 메소와 한 판 한정 요소가 사라졌다는 안내가 이미 있다.
- **중간보스:** `RunStageData` Stage 5·10이 모두 `mushmom`이다. 수치 표는 몬스터 키로 찾으므로 같은 키면 수치도 같다.

**추정(실행 확인 필요)**

- 효과는 서버의 한 판 한정 보정 값 하나로 모으고 공격 시전·받는 피해·최대 HP 세 곳에서 읽는 것이 가장 작다. 기본값 표에는 쓰지 않는다(로드맵 §3 "5:" 합산 경계).
- 보정을 비울 자리는 `BeginNewRun`(최대 HP로 채우기 전)·`ClearRunValues`·`EndRun`·`AbortRun`이다.
- 구매 요청은 기존 요청 양식(소유자·단계·토큰 확인)을 따를 수 있다.
- 타수를 13으로 늘리면 마지막 타격이 약 0.54초(지금 0.405초)라 공격 동작 0.84초 안이다. 저스트 뒤 전부 맞는 시간 여유는 그만큼 줄 수 있다.

### 레드 메소 예상 보유액 (계산, 실측 아님)

확정값은 20/40과 보물 강화 25%다(아래 마지막 줄). 세 상품을 하나씩 사면 180이다.

전제: 보물 30~60 균등(평균 45), 카드 세 종류 같은 가중치, 같은 종류 최대 2장. 카드 3장에 보물이 있을 확률은 20/27(약 74%)이고 전투도 같다. "우선"은 그 카드가 있으면 고르고 없으면 다른 쪽을 고르는 경우다.

| 전투 승리 / 중간보스 지급 | Stage 4 도착: 보물 우선 · 무작위 · 전투 우선 · 전투만 | Stage 9 도착까지 번 총액(안 썼을 때) |
| --- | --- | --- |
| 0 / 0(지금) | 100 · 45 · 35 · 0 | 200 · 90 · 70 · 0 |
| 10 / 20 | 108 · 55 · 57 · 30 | 236 · 130 · 134 · 80 |
| **20 / 40(확정)** | 116 · 65 · 79 · 60 | 271 · 170 · 199 · 160 |
| 30 / 60 | 123 · 75 · 102 · 90 | 307 · 210 · 263 · 240 |

- "전투만"은 매번 전투 카드가 나왔다고 본 값이다.
- 지급이 없을 때 보물 우선으로 Stage 4에 40 이상을 가질 확률은 93%, 60 이상은 84%, 80 이상은 74%, 100 이상은 51%, 120 이상은 34%다.
- Q19에서 보물의 25%를 강화로 바꾸면 보물의 평균 레드 메소는 45에서 33.75로 준다. 20/40 지급일 때 Stage 4는 보물 우선 91·무작위 54·전투 우선 71, Stage 9까지 총액은 221·148·181이다.

### `shop-package` 검토 (L7, 원격 문서만 읽음. 설치·복사 안 함)

- README는 제목이 "WorldShop System"이고 유료 월드 상품(WorldShopService)을 설명한다. 실제 폴더에는 `PlayerShop`·`ShopDataSet` 등 일반 상점 코드가 있어 **README와 코드가 맞지 않는다.**
- 제공: 상품 표(가격·아이콘·보상 아이템·구매 제한·판매 기간), 구매 검증 순서, 구매 횟수 저장, GM 도구. 재화 차감과 아이템 지급은 콜백으로 직접 만들어야 한다.
- 맞지 않는 점:
  - 구매 횟수를 DataStorage 저장 대상으로 다루고 판마다 초기화하지 않는다. 우리 레드 메소·상점 상품은 저장하지 않는다.
  - 예제 재화는 저장하는 메소(기본 100만)다. 저장은 예제 `PlayerDBManager`가 맡고 `DefaultPlayer` 컴포넌트 추가가 필요하다.
  - 효과 종류·Stage·마을 열이 없다. 화면은 자체 그림이라 simplefantasy로 다시 만들어야 한다.
  - 구매 요청에 우리 판의 소유자·단계·토큰 확인이 없다.
- 관련 패키지: `inventory-package`는 장착·직업·저장·관리 도구까지 있고 `resource-package`는 재화를 DB에 자동 저장한다(README). 한 판 한정에는 크다. 5단계 영구 장비·메소 때 다시 검토한다(로드맵 §3 "5:").
- 결정(Q18): 직접 만든다. 화면 구성(제목·보유 재화·상품 칸: 이름·아이콘·설명·가격·구매)만 참고한다.

### 질문과 사용자 답 (2026-12-02, 선택 답변)

| ID | 답 | 추천과 다른 점 |
| --- | --- | --- |
| Q14 (L6) | 전투 승리 20, 중간보스 승리 40 | 추천 |
| Q15 (L6) | 3종: 빨간 포션 40(HP +30), 검 80(10타 → 13타), 방패 60(받는 피해 25% 감소) | 추천 |
| Q16 (L6) | 포션은 사는 즉시 회복 | 추천 |
| Q17 (L8) | Stage 5 중간보스는 6단계까지 머쉬맘 | 추천 |
| Q18 (L7) | 직접 만든다(`shop-package` 쓰지 않음) | 추천 |
| Q19 | 보물의 25%를 강화로: 레드 메소 75%, 타수 +1 12.5%, 최대 HP +10 12.5% | 추천 |
| Q20 | 상점 NPC는 리나·마야·밍밍부인 중 무작위 | 추천(칼 고정)이 아님. 새 NPC 없음 |
| Q21 | 메이플 아이템 그림: 빨간 포션·낡은 철검·나무 방패 | 추천 |
| Q22 | 직접 입력 "구입 전용 사운드는 넣어줘. (포션은 회복음, 강화 전용음 등)". 이어서 소리 선택: 포션 P1, 장비 E1, 보물 강화는 장비 소리와 같게([에셋](#회차-3-에셋)) | 추천(문구만)이 아님. 이펙트·동작은 요청하지 않아 넣지 않는다 |
| Q23 (L9) | 결과 화면에 메소·아이템 빈 칸을 미리 둔다 | 추천(안내만)이 아님 |
| Q24 | 캡처 한도 coder 3장·tester 4장 | 추천 |
| 묻지 않는 기본안 | "이대로 진행" | 추천 |

**"이대로 진행"에 들어간 구매 규칙(사용자 결정):**

- ~~같은 장비는 한 판에 1개, 포션은 상점마다 2개까지다.~~ **2026-12-04 회차 3-2로 바뀜:** 구매 횟수 제한 없음(R35, Q31 (가)). 장비 효과는 겹친다.
- HP가 가득이면 포션 구매를 거부하고 레드 메소를 쓰지 않는다.
- 두 상점의 상품과 가격은 같다. 할인·되팔기·구매 확인 창은 없다.
- 장비는 사는 즉시 적용된다.
- 최대 HP가 늘면 현재 HP도 같은 만큼 는다. 새 판은 원래 값에서 시작한다.

**사용자가 구현 시작과 함께 수락한 기본값(2026-12-02, V11에서 변경 가능):**

- 구매 실패음은 없다. 버튼 잠금과 이유 문구로 알린다.
- 최종보스 승리에는 레드 메소를 주지 않는다. 뒤에 상점이 없고 판이 바로 끝나기 때문이다.
- 보물 강화는 여러 번 받으면 더해진다. 타수 상한은 두지 않는다. 최대 19타(기본 10 + 검 3 + 탐험 6번 모두 타수 +1)이고 마지막 타격이 계산상 0.81초라 공격 동작 0.84초 안이다. **2026-12-04 회차 3-2로 바뀜:** 철검을 여러 개 사면 19타를 넘을 수 있어, 19타 초과면 모든 타를 0.81초 안에 고르게 나눈다(R37, Q32 (가)).
- 방패 효과는 방어 결과와 곱한 뒤 한 번만 내림한다(12 → 9, 가드 12×0.4×0.75 = 3.6 → 3). 방패 여러 개는 곱해진다(R36, 2026-12-04 Q25 (가)).
- 승리 팝업에 "레드 메소 +n" 한 줄을 더한다. ~~전투 HUD에는 레드 메소를 넣지 않는다(회차 2에서 정한 7단계 후보 그대로. 준비 초안의 HUD 추가는 뺐다).~~ **2026-12-04 회차 3-2로 바뀜:** 전투 HUD 오른쪽 아래에 레드 메소·강화 수치를 보인다(R33·R34).
- 나가는 버튼은 "다음 보스로"다.
- 결과 화면의 빈 칸 문구는 "메소 —"와 "아이템 —"이다.

**planner 기본값(사용자에게 따로 묻지 않음, V11에서 확인):**

- 상품은 무작위로 진열하지 않는다("두 상점 동일"에서 나온 기본값).
- 안 사고 나갈 수 있다.
- 상점 대사 두 줄([데이터 값](#데이터-값-회차-3)의 `RoomLineData` `shop` 행).

<details><summary>질문 원문과 선택지(2026-12-02)</summary>

| ID | 질문 | 선택지(추천은 굵게) | 영향 |
| --- | --- | --- | --- |
| Q14 (L6) | 전투에서 이겨도 레드 메소를 줄까요 | **(가) 준다: 전투 20, 중간보스 40** / (나) 적게: 10, 20 / (다) 안 준다(보물만) | (다)면 전투만 고른 사람은 상점에서 아무것도 못 산다. GameDesign §6 전투 보상에 레드 메소를 더하는 규칙 변경이다 |
| Q15 (L6) | 무엇을 얼마에 팔까요 | **(가) 3종: 빨간 포션 40(HP +30), 검 80(공격 10타→13타), 방패 60(받는 피해 25% 감소)** / (나) 2종: 포션·검 / (다) 4종: (가)+목걸이 70(최대 HP +30) / (라) 직접 정함 | (가) 하나씩 모두 사면 180이라 두 상점에 걸쳐 고르게 된다. 검은 공격 횟수가 10번에서 8번으로 준다. 방패는 12 피해를 9로 줄인다. 같은 비율 강화(예: 공격력 +20%)는 내림 때문에 효과가 없다 |
| Q16 (L6) | 소비아이템은 언제 쓰나요 | **(가) 사는 즉시 회복** / (나) 보관했다가 방 선택·상점에서 버튼으로 사용 / (다) 보관했다가 전투 중에도 버튼·숫자 1 키로 사용 | (가)가 가장 작지만 "방 사이에 유지되는 소비아이템"은 아직 없게 된다. (나)는 보관 수·버튼, (다)는 전투 HUD·입력 규칙·동작 중 사용 제한까지 늘어 회차를 나누는 편이 낫다 |
| Q17 (L8) | Stage 5 중간보스 상대 | **(가) 6단계까지 머쉬맘 유지** / (나) 이번에 새 중간보스 추가 | (나)면 공격 동작·속성·범위·비중을 따로 묻는 절차와 새 모델이 필요해 별도 회차가 된다 |
| Q18 (L7) | 상점을 어떻게 만들까요 | **(가) 직접 만든다** / (나) `shop-package`의 핵심 코드를 고쳐 쓴다 | 위 검토. (나)는 저장·판 초기화·효과·화면을 바꿔야 해 일이 더 많다 |
| Q19 | 보물 방의 한 판 한정 강화(GameDesign §6에서 회차 3과 함께 하기로 함) | **(가) 넣는다: 레드 메소 75%, 타수 +1 12.5%, 최대 HP +10 12.5%** / (나) 비율을 50%·25%·25%로 / (다) 뒤로 미룬다(레드 메소만) | (가)·(나)는 보물에서 레드 메소가 줄고 무작위 확인이 늘어난다. (다)는 GameDesign 문구의 시점을 바꿔야 한다 |
| Q20 | 상점 NPC | **(가) 칼 고정(헤네시스 무기상점, 새 NPC)** / (나) 리나·마야·밍밍부인 중 무작위 / (다) 도로 고정(헤네시스 시장, 새 NPC) | (가)·(다)는 상점 전용 NPC 지정이 필요하다. (나)는 새 그림이 없다 |
| Q21 | 상품 아이콘 | **(가) 메이플 아이템 그림** / (나) simplefantasy 테마 아이콘 | (가)는 28~32px라 크게 키우면 흐릴 수 있다. (나)는 화풍이 맞지만 방패 그림을 찾지 못했고 카드·공격 버튼과 같은 그림을 다시 쓴다 |
| Q22 | 구매·회복 연출 | **(가) 새 연출 없이 문구와 숫자만** / (나) 구매 버튼에 기본 클릭음만 / (다) 지금 쓰는 레벨업 이펙트·소리를 구매 때도 사용 / (라) 새 이펙트·소리를 고른다 | (다)는 레벨업과 헷갈릴 수 있다. (라)는 후보를 듣고 보는 과정이 더 필요하다 |
| Q23 (L9) | 결과 화면의 메소·아이템 정산 칸 | **(가) 4단계는 지금처럼 사라짐 안내만** / (나) 빈 칸을 미리 둔다 | 저장되는 메소는 5단계에 생긴다 |
| Q24 | 화면 캡처 한도 | **(가) coder 3장·tester 4장(회차 2와 같음)** / (나) coder 2장·tester 3장 / (다) coder 5장·tester 6장 | 적으면 화면 확인을 사용자 V11이 더 맡는다 |

</details>

### 회차 3 에셋

**확정(2026-12-02 사용자 Q20·Q21).** 그림은 planner가 보지 못했다. 썸네일은 `https://mod-resource-search-images.dn.nexoncdn.co.kr/maplestory_world/{RUID}.png`다.

| 용도 | 이름 | RUID |
| --- | --- | --- |
| 포션 아이콘 | 빨간 포션(sprite 28×28, 원본 아이템 02000000) | 234aca1a4ce946119b68e3717991e775 |
| 검 아이콘 | 낡은 철검(sprite 28×28) | d0ff3ba326c74df4b81f37108d3cd2ce |
| 방패 아이콘 | 멀쩡한 나무 방패(sprite 32×32) | 0f878cbbe2f9429293e6bcaa0f7428c7 |
| 상점 NPC | 리나·마야·밍밍부인(`RoomNpcData` 그대로) | [AssetList](../AssetList.md#4단계-회차-2-에셋) |

고르지 않은 후보(칼·도로·목걸이·테마 아이콘)는 [AssetList 후보](../AssetList.md#후보-쓰지-않음-기록만)에 있다.

**소리(Q22) — 2026-12-02 사용자 선택: 포션 P1, 장비 E1, 보물 강화 T1(E1과 같은 소리), 실패음 없음(F1, 구현 시작과 함께 수락).** 아래 표는 선택과 후보 기록이다. 2026-12-02 msw-search 래퍼로 effect(소리) 타입·길이·원본 경로를 확인했다. **planner는 소리를 듣지 못했다.** 이름과 경로로만 골랐고, 검색 색인의 자동 설명은 실제 소리와 다를 수 있다.

| 용도 | 후보 | 근거(원본 경로) | 길이 | RUID |
| --- | --- | --- | --- | --- |
| 포션 회복음 | **P1 빨간 포션 사용음(선택)** | `sound/item.img 02000000/Use`. 고른 포션 아이콘과 같은 아이템 번호 | 0.52초 | 8206315ffeb7418fa4a70e927dcb2e5c |
| 포션 회복음 | P2 힐 스킬 적중음 | `sound/skill.img 2301002/Hit`(힐 팩 `_audio/Hit`) | 0.52초 | 4b30c20fe39447409fd6a13d5a792669 |
| 포션 회복음 | P3 "회복" 스킬 소리 | `sound/skill.img 80001678/Hit` | 1.80초 | 11a23310ff6341c08fb1d379be6d61de |
| 장비 구매(강화)음 | **E1 강화 성공음(선택)** | `sound/game.img EnchantSuccess` | 1.93초 | c638b287d5de4200aa9d2aca9593d76d |
| 장비 구매(강화)음 | E2 좋은 결과음 | `sound/item.img 05069000/resultGood` | 1.20초 | dc5dfd9b011f46cf81c9eff86b1bd320 |
| 장비 구매(강화)음 | E3 "장신구 강화" 스킬 사용음 | `sound/skill.img 80002364/Use` | 2.82초 | c7ca19d16086461cbe4714da72bd873c |
| 보물 방 강화 획득음 | **T1 장비 구매음과 같은 소리(선택)** | E1과 같음 | 1.93초 | c638b287d5de4200aa9d2aca9593d76d |
| 보물 방 강화 획득음 | T2 다른 소리(E2) / T3 소리 없음 | 사용자는 "구입 전용"을 요청했으므로 없음도 가능 | — | — |
| 구매 실패음 | **F1 소리 없음(수락)** | 요청하지 않았다. 버튼 잠금과 이유 문구로 알린다 | — | — |
| 구매 실패음 | F2 짧은 오류음 | `sound/farmse.img 17` | 0.89초 | 174d501eccd04eadbd6c6411d4ade7e7 |

**듣는 방법**

1. 링크: `https://mod-resource-search-images.dn.nexoncdn.co.kr/maplestory_world/{RUID}.ogg`. 표의 소리 7개 모두 주소가 응답했고, P1·P2·E1은 ogg 파일 머리(`OggS`)까지 확인했다. 브라우저가 바로 재생하지 않고 파일로 받을 수 있다(응답 종류가 일반 파일).
2. Maker: 1칸 점프음을 고를 때 쓴 방법이다([2단계 Plan §22.17.4](https://github.com/kkachi123/MapleWorldProject/blob/5efe005d4bd5bf45453e52f6ff692780b3b63135/Docs/ProjectSkill/Engineering/Plans/2_CombatCore.md)). 구현 뒤 `ShopItemData.csv`의 `BuySound`를 후보 값으로 바꾸고 Refresh → Play → 구매로 듣는다. V11에서 다시 고를 수 있다.

**소리 재생 규칙(확정 설계)**

- 서버가 구매를 확정한 순간 그 사용자에게만 한 번 재생한다. 기존 경로 `_CombatRuleCatalog:PlayMonsterSound(kind, ruid, player)`를 다시 쓴다(음량 1.0, `_SoundService:PlaySound(ruid, 1.0, userId)`).
- 거부, 중복 요청, 화면 다시 열기에는 재생하지 않는다.
- 보물 강화음은 암전 중 지급 시점이 아니라 방이 밝아져 ROOM 단계가 되는 `ActivateStage`에서 한 번 재생한다. 레드 메소 보상에는 소리가 없다.
- RUID는 데이터 열(`ShopItemData.BuySound`, `TreasureRewardData.RewardSound`)에 둔다. 빈 칸이면 소리만 없다.

### 요구 (회차 3)

| ID | 요구와 완료 기준 | 근거 |
| --- | --- | --- |
| R20 | **고정 상점.** Stage 4·9에서 NPC·대사·상품 3종(아이콘·이름·효과·가격)·보유 레드 메소·다음 상대(중간보스/최종보스와 이름)가 보인다. 구매 1회에 차감 1회·효과 1회다. 잔액 부족·~~한도 초과~~(2026-12-04 R35로 제한 없음)·HP 가득 포션·다른 사용자·다른 단계·지난 토큰·없는 상품은 거부되고 값이 변하지 않는다. "준비 중" 안내 코드가 남지 않는다(T01 닫음) | Q15·Q16·Q18 |
| R21 | **한 판 한정 효과.** 타수·받는 피해 비율·최대 HP 보정을 서버가 판마다 가진다. 다음 전투의 실제 수치에 반영되고 표시와 같다. 성공·실패·중단·재도전 뒤 새 판에는 남지 않는다. 기본값 표와 저장에 쓰지 않으며 HP 단일 적용은 그대로다 | Q15·기본안 |
| R22 | **보스 Stage.** Stage 5·10 상대는 표대로 머쉬맘이고 상점의 다음 상대 표시와 같다. 새 몬스터는 없다 | Q17 |
| R26 | **전투 승리 레드 메소.** 일반 전투 20, 중간보스 40을 전투 id마다 한 번 지급한다. 패배·최종보스·결과 다시 열기는 0이다. 승리 팝업에 한 줄로 보인다 | Q14 |
| R27 | **보물 강화 보상.** 레드 메소 75%, 타수 +1 12.5%, 최대 HP +10 12.5%(Weight 6·1·1). 방마다 한 번 확정하고 결과 줄에 얻은 것을 보인다. 서버 `_UtilLogic` 난수를 쓴다(구현 원칙 §5) | Q19 |
| R28 | **상점 NPC.** 회차 2 방식으로 세 명 중 같은 확률로 1명이다. 같은 상점에서는 바뀌지 않고 떠나면 지운다. T14를 함께 닫는다 | Q20 |
| R29 | **구매 전용 소리.** 위 "소리 재생 규칙"이다. 이펙트·동작은 넣지 않는다 | Q22 |
| R30 | **결과 화면 빈 칸.** 기본 문구는 "메소 —"와 "아이템 —"이다. 숫자 0이나 획득처럼 보이는 표현을 쓰지 않는다. 성공·실패 모두 같다. 실제 정산은 5단계다 | Q23 |
| R31 | **재도전 준비 실패 복구(T10).** 재도전 준비가 실패해도 쓰러진 채 멈추지 않고 새 판을 시작할 수 있다 | 추적 T10 |

**제외:** 무작위 진열·할인·되팔기, 보관형 소비아이템과 새 입력 키, 구매 이펙트·동작, ~~전투 HUD 레드 메소(7단계 후보)~~(2026-12-04 회차 3-2 R33으로 들어옴), 영구 메소·저장·인벤토리·제작(5단계), 새 몬스터(6단계), 실제 격리·맵 전환(회차 4), UI 아트 확정(7단계).

### 데이터 값 (회차 3)

| 표 | 변경 |
| --- | --- |
| `ShopItemData`(새 표) | 열: `id`, `VillageId`, `ItemType`, `Name`, `Description`, `IconRuid`, `PriceRedMeso`, `EffectType`, `EffectValue`, `LimitScope`(`RUN`·`STAGE`), `BuyLimit`, `BuySound`. 두 상점이 같아 `ShopStageNo`는 두지 않는다 |
| — 행 `red_potion` | henesys, CONSUMABLE, 빨간 포션, 40, `HEAL_FLAT` 30, STAGE 2(2026-12-04 회차 3-2: `BuyLimit` 0 = 무제한), `BuySound` 8206315ffeb7418fa4a70e927dcb2e5c |
| — 행 `iron_sword` | henesys, EQUIP, 낡은 철검, 80, `HIT_COUNT` 3, RUN 1(회차 3-2: `BuyLimit` 0), `BuySound` c638b287d5de4200aa9d2aca9593d76d |
| — 행 `wooden_shield` | henesys, EQUIP, 나무 방패, 60, `DAMAGE_TAKEN_RATE` 0.75, RUN 1(회차 3-2: `BuyLimit` 0), `BuySound` c638b287d5de4200aa9d2aca9593d76d |
| `TreasureRewardData` | 지금 RED_MESO 30~60 행의 Weight를 6으로. 새 행 `HIT_COUNT` 1~1 Weight 1, `MAX_HP` 10~10 Weight 1. 새 열 `RewardSound`: 강화 두 행은 c638b287d5de4200aa9d2aca9593d76d, 레드 메소 행은 빈 칸 |
| `RunRuleData` | 새 행 `BattleRedMeso` 20, `MidbossRedMeso` 40, `BossRedMeso` 0 |
| `RoomLineData` | 새 행 `shop`: "어서 오세요! 필요한 걸 골라 보세요." / "다음 상대는 만만치 않을 거예요."(planner 기본안, V11에서 변경 가능) |
| 그대로 | `RunStageData`(5·10 머쉬맘), `RoomNpcData`, `AttackSkillData`, `PlayerBaseStatData` |

상품 표 오류·모르는 효과 종류·잘못된 RUID는 기존 정책대로 경고 1회 뒤 판 시작을 거부한다.

### 책임 위치 (회차 3)

| 책임 | 위치 | 경계 |
| --- | --- | --- |
| 구매 요청·검증·차감·구매 횟수·판 한정 보정·전투 지급 | `Managers/RunManager.mlua`(서버) | 요청은 토큰과 상품 id만 받는다. 가격·효과는 서버가 표에서 읽는다. 전투 지급은 `OnBattleEnded`의 VICTORY 분기다. 보정은 `BeginNewRun`(최대 HP로 채우기 전)·`ClearRunValues`·`EndRun`·`AbortRun`에서 비운다 |
| 표 읽기·검증·보물 뽑기 | `Catalog/RunCatalog.mlua` | `ValidateLines`에 `shop`, `ValidateTreasure`에 새 종류를 더한다 |
| 타수 보정 | `Player/PlayerCombatComponent.mlua` `DoAttack` | 시전 때 지역 값에만 더한다. `SkillAttackCount`(표 값)를 바꾸지 않는다 |
| 받는 피해 보정 | `Player/PlayerHealthComponent.mlua` `ResolveIncomingDamage` | 방어 비율과 곱한 뒤 한 번만 내림한다. 판정 종류는 바꾸지 않는다 |
| 최대 HP 보정·원복 | RunManager가 서버에서 `MaxHp`를 바꾼다 | 새 판은 표 값(100)으로 되돌린 뒤 HP를 채운다 |
| 상점 화면·결과 빈 칸 | `UI/RunScreenController.mlua`, `ui/RunGroup`(UIBuilder) | 대화 공통 패널을 다시 쓰고 상품 목록을 더한다. 서버 값을 읽기만 한다. 입력 차단 출처는 `"roomselect"`를 함께 쓴다 |
| 승리 팝업 한 줄 | `MonsterManager.ShowResult` → `PlayerLevelComponent.ShowBattleResult` | 지급한 값을 읽어 보이기만 한다 |
| 상점 안내 잔재 | `UI/UIPopup.mlua`의 상점 문구·주석, `UpdateShopNotice` 삭제 | 정지 팝업(`Open`)과 승리 결과(`OpenResult`)의 동작은 유지한다 |

### 확인 기준 (회차 3, tester 같은 버전)

| ID | 조건·방법 | 기대 결과 |
| --- | --- | --- |
| V35 상점 표시·NPC | Stage 4·9 도착. NPC는 프로브 300회 이상과 **새 Play 3번 이상** 비교 | 상품·가격·효과·보유액이 표·서버 값과 같음, 다음 상대 정확, NPC 1명·1:1:1 분포, Play마다 같은 순서가 되풀이되지 않음, 떠나면 0 |
| V36 구매 1회·거부 | 구매, 버튼 연타, 잔액이 정확히 같음·1 부족, ~~장비 두 번째, 포션 세 번째, 다음 상점의 포션~~(2026-12-04 회차 3-2 V52로 대체), HP 가득 포션 | 성공마다 차감·효과 1회, 거부 때 값 변화 0 |
| V37 위조 | 없는 상품·다른 단계·지난 토큰(프로브). 다른 사용자는 환경이 없으면 NOT_RUN | 거부와 로그, 값 변화 0 |
| V38 효과 | 상품과 보물 강화마다 전후 전투(자연 입력과 프로브를 구분) | 10 → 13타, 반격 배율 유지, 12 → 9·가드 3, 포션 +30(상한), 최대 HP +10과 현재 HP +10. 마지막 타격이 공격 동작 안. 저스트 뒤 전부 맞는 시간을 다시 잼(GameDesign §4.2 측정값과 비교, 자료) |
| V39 소멸 | 구매·강화 뒤 실패·성공·재도전·중단 | 새 판에서 타수 10·받는 피해 1배·최대 HP 100·구매 횟수 0·레드 메소 0 |
| V40 전투 지급 | 일반·중간보스·최종보스 승리, 패배, 결과 다시 열기 | 20·40·0·0, 중복 0, 팝업 표시 = 서버 값 |
| V41 보물 무작위 | 한 Play 안 800회 이상 분포와 **새 Play 3번 이상** 같은 조작 비교(구현 원칙 §5) | 75·12.5·12.5와 맞음, 세 종류 모두 나옴, 레드 메소 30~60, Play마다 같은 순서가 되풀이되지 않음, 결과 줄 = 실제 적용 |
| V42 흐름·차단 | 안 사고 나가기, 사고 나가기, 상점 중 키·화면 버튼 | 다음 보스로 1회 진행, 전투 동작 0 |
| V43 데이터 오류 | `ShopItemData`와 바뀐 표의 오류 행, T15의 V30 남은 표(원 바이트 복원, SHA-256) | 경고 1회·판 거부, 복원 뒤 정상 |
| V44 배치·테마 | `ui_lint`, 사각형 계산, 한도 안 캡처 | 오류 0, 버튼 88×88 이상·간격 16 이상, 의도하지 않은 겹침 0, 아이콘이 고른 그림으로 보임 |
| V45 재도전·NPC | T10 준비 실패(재현 또는 소스 대조라고 적음), T14 NPC 연속 생성 | R31, NPC 1명만 남음 |
| V46 회귀 | 회차 1·2 핵심, T15의 V32 남은 부분, V33 방어 포함 전투 표본 | 같음. V33은 자료이며 판정이 아님 |
| V47 소리 | 포션·장비 구매, 거부, 연타, 화면 다시 열기, 보물 강화와 레드 메소 | `[VRF] sfx` 로그가 성공마다 1줄(표의 RUID, 소유자), 거부·중복·다시 열기·레드 메소는 0줄. 보물 강화음은 ROOM 시작 뒤. 실제 소리는 사용자 V11 |
| V48 결과 빈 칸 | 성공·실패 결과 | "메소 —"·"아이템 —" 표시, 숫자 없음, 기존 줄과 겹침 0 |
| V11a | 빌드·콘솔 | 오류 0 |

**사용자 V11(회차 3, PC Maker):**

1. 상점 두 곳(Stage 4·9)에서 NPC·상품·가격·다음 상대를 보고 하나 이상 산다.
2. 포션을 사면 바로 회복되고, 검과 방패가 다음 전투에서 느껴진다.
3. 구매 소리가 어울리고, 못 사는 때에는 소리가 나지 않는다.
4. 전투 승리 때 레드 메소가 들어오고, 보물 방에서 가끔 강화가 나온다(확률이라 한 판에 안 나올 수 있다).
5. 판이 끝나면 산 것과 강화가 사라지고, 결과 화면에 메소·아이템 빈 칸이 보인다.
6. 10 Stage를 자연 플레이로 한 번 끝까지 하고 가격·난이도를 알려 준다.

### 회차 3 coder 절차

**한 회차로 한다.** 답이 모두 작은 범위이고 상점·보정·보물 강화가 같은 보정 값을 쓰기 때문이다.

**시작 조건:**

1. 막는 질문 Q14~Q24 답 — **충족**(2026-12-02).
2. 소리 선택 — **충족**(2026-12-02, P1·E1·T1, 실패음 없음).
3. 사용자 구현 지시 — **충족**(2026-12-02 "구현 시작").
4. 기준 버전은 이 Plan이 들어간 커밋이다. 범위 밖 미커밋 파일은 SHA-256을 run에 적고 커밋에서 뺀다.
5. Maker 편집 모드, map01·`TileMapMode` 0, 다른 담당이 Maker를 쓰지 않음.

**순서:**

1. 스킬·참조 로드: 회차 2와 같다. msw-combat-system과 msw-defaultplayer(타수·받는 피해·HP), msw-sprite-ruid(아이콘)를 더한다.
2. 데이터와 `RunCatalog` 검증.
3. 판 한정 보정 값과 비우는 자리(R21), 전투·피해·최대 HP 세 곳 연결.
4. 전투 지급(R26)과 승리 팝업 한 줄.
5. 상점 서버: NPC(R28, T14)·구매 요청·거부·소리(R20·R29).
6. 상점 화면과 다음 상대 표시, "준비 중" 안내 삭제(T01).
7. 보물 강화(R27)와 소리.
8. 결과 빈 칸(R30), 재도전 복구(R31).
9. `[VRF]` 로그: 구매·거부 이유·차감·보정 값·지급·보물 종류·소리·NPC.
10. 기본 검증: V35~V42·V47·V48·V11a를 가능한 한 적은 Play 주기로. 새 Play 비교는 주기를 따로 센다.
11. 인계: Stop → 편집 모드, WorkRecord 개발 절. commit은 메인이 한다.

**중단 조건:** 회차 1·2와 같다. 추가로 아래에서 멈춘다.

- 새 이펙트·동작·입력 키가 필요해진다.
- 타수가 늘어 공격 동작 시간이나 판정 규칙을 바꿔야 한다.
- 상점·결과 화면이 기존 UI와 겹쳐 줄·크기 조정만으로 풀리지 않는다.
- 아이콘이 고른 그림으로 보이지 않거나 소리 재생에서 오류가 난다.

**스크린샷 상한(확정, 2026-12-02 사용자 Q24):**

- coder 3장: 상점, 구매 뒤 상점, 보물 강화 결과 또는 결과 화면 빈 칸.
- tester 4장: 상점 Stage 4, 상점 Stage 9, 실패 결과 화면, 승리 팝업.

### 위험·미확인 (회차 3)

- 가격·효과의 밸런스를 실제 플레이로 재지 않았다. 피해 표본은 방어 없는 전투 1회(받은 피해 96)뿐이다(T15).
- 타수가 늘면 데미지 숫자가 많아지고 저스트 뒤 전부 맞는 시간 여유가 준다. V38에서 다시 잰다.
- 최대 HP 변경은 재도전·부활·안식처 비율 회복과 순서가 얽힌다. V39에서 본다.
- 강화 성공음(1.93초)과 레벨업음(2.38초)은 길다. 연속 구매 때 겹쳐 들릴 수 있어 V11에서 듣는다.
- 아이콘은 28~32px라 크게 키우면 흐릴 수 있다. 그림과 소리를 planner가 직접 확인하지 못했다.
- 패키지 확인은 원격 README와 일부 코드의 요약이며 실행하지 않았다.

## 회차 3-2 범위 (2026-12-04 planner)

회차 3 안의 추가 수정이다. 회차 4가 아니다. 회차 3의 요구·확인 기준 가운데 아래에서 바꾸는 것만 바뀌고 나머지는 그대로다.

### 배경

회차 3-1(6fe910b) 뒤 사용자 V11 중 요청(2026-12-04):

> "문제는 아니고 굳이 레드메소 사라짐, 이번판 한정요소는 사라졌습니다 같은건 굳이 공지할 필요없음. 좌측위 혹은 우측하단 에 레드메소(이미지 + 메소량) , 강화수치(공,방 수치 등)을 표시만 해줘. 또 상점 구매가1번 한정이던데 제한 두지말고 나머지는 플레이하면서 조정할게."

사용자는 "계획 맡기기"를 골랐다. 3-1 reviewer 관찰(6줄 승리 팝업이 몬스터 HP 막대를 16 → 37px 가림)은 위 "나머지는 플레이하면서 조정"에 들어가 3-2에서 다루지 않는다.

### 현재 구현 (planner 소스 확인, 6fe910b 기준)

| 항목 | 현재 | 위치 |
| --- | --- | --- |
| 결과 화면 안내 | `MesoText` "레드 메소 N — 사라짐", `NoticeText` "이번 판 한정 요소(…)는 사라졌습니다". `KeepText` "그 판에서 얻은 EXP는 유지됩니다", R30 빈 칸 "메소 —"·"아이템 —" | `RunScreenController` `resultMeso`·`resultNotice`(204·206행), `ui/RunGroup.ui` `Panel` |
| 전투 HUD 레드 메소 | 없음. 카드 선택 아래줄 "HP a / b     레드 메소 n"(270행), 상점 `Meso`에만 있다 | `RunScreenController` |
| 강화 수치 | 서버 전용 `_T.mods = { hit, taken, maxHp }`. 동기화 값이 없어 클라이언트가 모른다. 보물 결과 문구에만 한 번 나온다 | `RunManager` `ResetRunEffects`(108행)·`RequestBuy`(853행) |
| 구매 제한 | `ShopItemData` `LimitScope`·`BuyLimit`: 포션 STAGE 2, 철검·방패 RUN 1. 넘으면 "더 살 수 없음" | `RunManager.RequestBuy` limit 거부, `RunCatalog` 검증(`BuyLimit` 1 이상) |
| 방패 | `mods.taken *= 0.75` 곱하기, 피해 계산 뒤 한 번 내림 | `RequestBuy`, 피해 경로 |
| 공격 횟수 | `count = SkillAttackCount(10) + GetHitCountBonus`, 타 간격 0.045초 고정. 공격 동작 약 0.84초(14프레임)라 19타(0.81초)까지 들어간다. 20타째(0.855초)부터는 ATTACK 상태가 끝나 `CancelAttack`(333행)으로 조용히 사라진다 | `PlayerCombatComponent` 158~165행 |

제한을 풀면 철검 2개부터 20타 이상이 가능해진다(10 + 3 + 3 + 3 + 보물). 그러면 R21 "표시와 같다"가 깨지므로 R37로 정한다.

### 요구 (R32~R37, 2026-12-04 사용자 답 반영)

| ID | 요구 | 근거 |
| --- | --- | --- |
| StageRun-R32 | 결과 화면(성공·실패)에서 레드 메소 줄(`MesoText`)과 한 판 한정 요소 소멸 안내(`NoticeText`)를 엔티티째 지운다. EXP 유지 줄(`KeepText`)·R30 빈 칸("메소 —"·"아이템 —")은 그대로 둔다. 빈 자리는 남은 줄 간격을 고르게 맞추고 패널 크기는 유지한다. `resultMeso`·`resultNotice` 속성과 코드도 지운다. `RunManager.ResultRedMeso`를 다른 곳에서 쓰지 않으면 지운다 | 사용자 "공지할 필요없음", Q26 (가) |
| StageRun-R33 | 한 판이 진행되는 동안(전투·카드 선택·방·상점·암전) 전투 화면 오른쪽 아래에 레드 메소를 **RED 코인 아이콘 + 수량**으로 보인다. 결과 화면과 판이 없을 때는 숨긴다. 수량은 서버 `RedMeso`와 같고, 전투 보상·보물·구매·Run 시작·재도전 뒤 바로 맞는다 | 사용자 요청, Q27·Q29·Q30 (가) |
| StageRun-R34 | 같은 묶음에서 레드 메소 줄 위로 "공격 횟수 +N", "받는 피해 -N%", "최대 HP +N"을 보인다. 값이 0(받는 피해는 비율 1)인 줄은 숨긴다. 받는 피해 N = `round((1 - 비율) × 100)`(1개 25, 2개 44, 3개 58, 4개 68). 표시 값은 서버의 실제 보정 값과 같고, 새 Run·재도전에서 바로 숨는다. 값은 새 `@Sync` 값으로 내려 주며 서버 전용 `_T.mods`는 그대로 쓰고 바뀌는 곳마다 함께 고친다 | 사용자 요청, Q28 (가) |
| StageRun-R35 | 상점 구매 횟수 제한을 없앤다. `ShopItemData.BuyLimit` 0 = 무제한으로 정하고 세 상품 모두 0으로 둔다(열·`LimitScope`·`ShopBought` 동기화·제한 거부 코드는 남겨 1 이상이면 지금처럼 동작). 남는 거부: 레드 메소 부족, HP 가득(포션), 위조·중복 요청(보낸 사람·단계·토큰·순번·상품). 상점 버튼에 "더 살 수 없음"이 나오지 않는다 | 사용자 "제한 두지말고", Q31 (가) |
| StageRun-R36 | 방패를 여러 개 사면 받는 피해 비율이 곱해진다(0.75ⁿ, 지금 코드 그대로). 피해는 방어 비율과 곱한 뒤 한 번 내림하고 0 이상이다(`PlayerHealthComponent` 90행 `math.max(0, …)` 그대로). 0이 되는 경우(일반 방패 9개·가드 6개 이상)는 현실적으로 오지 않아 따로 처리하지 않는다 | Q25 (가) |
| StageRun-R37 | 한 번 공격의 타수가 19를 넘으면 타 간격을 `MaxHitSpanSec ÷ (타수 - 1)`로 줄여 모든 타가 공격 동작 안에서 맞는다. `MaxHitSpanSec`은 `RunRuleData` 새 행(값 0.81)이다. 19타 이하는 지금 간격 0.045초 그대로다(간격 = `min(0.045, MaxHitSpanSec ÷ (타수 - 1))`). 동작 길이·판정 규칙·`SkillAttackCount`는 바꾸지 않는다 | R21 "표시와 같다", Q32 (가) |

### 범위

- 포함: R32~R37, `[VRF]` 로그, V49~V56.
- 제외(바꾸지 않음): 가격·효과 값(사용자 "플레이하면서 조정"), 승리 팝업이 몬스터 HP 막대를 가리는 문제(3-1 관찰), 카드 선택 아래줄·상점 `Meso` 표시(그대로 둠, HUD와 함께 보여도 된다), 메소(골드)·아이템 정산(7단계), 새 상품·새 효과·새 이펙트·새 입력, 공격 동작 길이·애니메이션 변경, 모바일 전용 배치(PC 기준 1920×1080), 회차 4.

### 질문과 사용자 답 (Q25~Q33, 2026-12-04 답변 완료)

사용자가 9개 모두 추천안 (가)를 골랐고 "반영 뒤 바로 구현"을 선택했다. 이 답으로 GameDesign §6·§7.2·§7.4를 고쳤다.

| ID | 질문 | 사용자 답 |
| --- | --- | --- |
| StageRun-Q25 | 방패 여러 개의 받는 피해 | (가) 곱하기 유지. 1~4개 약 -25·-44·-58·-68%. 피해 12 기준 9·6·5·3, 가드 중 3·2·2·1 |
| StageRun-Q26 | 결과 화면 레드 메소 줄 | (가) 줄째 삭제(소멸 안내도 삭제) |
| StageRun-Q27 | 레드 메소·강화 수치 위치 | (가) 우측 하단 |
| StageRun-Q28 | 강화 수치 문구 | (가) "공격 횟수 +N" / "받는 피해 -N%" / "최대 HP +N", 효과 없는 줄 숨김 |
| StageRun-Q29 | 보이는 시점 | (가) 한 판 진행 중 내내, 결과 화면·판 없음에서 숨김 |
| StageRun-Q30 | 레드 메소 아이콘 | (가) RED 코인 `4f659e2797414aa280b54187fccd1e5a` |
| StageRun-Q31 | 구매 제한 | (가) 전부 무제한, `BuyLimit` 0 = 무제한, 열 유지 |
| StageRun-Q32 | 19타 초과 | (가) 0.81초 안에 고르게 나눔, 구간 길이는 `RunRuleData` 새 행 |
| StageRun-Q33 | 스크린샷 상한 | (가) coder 2장 / tester 3장 |

### 에셋

| 용도 | 에셋 | 비고 |
| --- | --- | --- |
| 레드 메소 아이콘 | RED 코인 `4f659e2797414aa280b54187fccd1e5a`(sprite 28×28, item/etc/0431.img 04310088) | 사용자 Q30. planner는 모습을 보지 못했다. 원래 크기의 1~1.5배(28~42px)로만 키우고 `color` #FFFFFF를 넘긴다. [에셋 목록](../AssetList.md) "사용 예정"에 넣었다 |
| HUD 배경 | `PlayerHpBar` 배경과 같은 그림·색(`2860136c…`, (26, 26, 26) 알파 60/255) | 좌우 대칭, 새 에셋 없음. 정확한 RUID는 `CombatScreen` `PlayerHpBar`에서 UIBuilder로 읽는다 |
| 글자 | `StageLabel`과 같게: 흰색, 외곽선 #2D2D2D 0.2, 크기 22 | 새 글꼴 없음 |
| 소리 | 없음 | 표시만 한다 |

### 배치 기준

- `CombatScreen`에 묶음 하나(예 `RunStatus`)를 오른쪽 아래 앵커로 둔다. 위치 약 (-40, 32), 너비 약 360, 높이는 4줄 기준 약 130. 맨 아래 줄이 레드 메소(아이콘 + 수량), 위로 공격 횟수·받는 피해·최대 HP.
- 겹치면 안 되는 것: `PlayerHpBar`(왼쪽 아래 x 40~400), 버튼 4개(가운데 아래, 가장 오른쪽 `BtnForward` x 약 1060~1200), `LevelExpHud`(x 약 601~1319), `BattleSignals`·`Toast`·`MonsterHpBar`(위 가운데), `UIChat`(왼쪽 위), PC 예약 영역(왼쪽 위 260×170, 오른쪽 위 220×130). 결과 `Panel`(x 460~1460)·`SelectPanel`(x 410~1510)·`ShopPanel`(x 260~1660, 아래 끝 y 약 465)은 `RunGroup`(순서 4)이 위에 그리며 HUD(아래 y 32~162)와 세로로도 떨어져 있다. 모달 패널이 열리면 `Dim`(60%)이 HUD를 덮어도 된다.
- 줄을 숨기면 남은 줄이 아래로 붙는다(레드 메소 줄 위치는 고정). 배경은 보이는 줄 수에 맞추거나 줄마다 둔다(coder 선택, WorkRecord에 적음).
- 바인딩은 `stageLabel`처럼 `RunScreenController` 속성에 UUID로 넣는다(UIBuilder 바인딩 주입). 갱신·보임은 `RunScreenController.OnUpdate`(455행)의 기존 상태 키 비교 방식을 따르고 새 갱신 방식은 만들지 않는다.

### 책임 위치

| 파일 | 바뀌는 것 |
| --- | --- |
| `RootDesk/MyDesk/Managers/RunManager.mlua` | 강화 `@Sync` 값 3개(예 `RunHitBonus` integer, `RunTakenRate` number, `RunMaxHpBonus` integer)를 `ResetRunEffects`·구매(`RequestBuy`)·보물 지급에서 `_T.mods`와 함께 고침. `BuyLimit` 0이면 제한 검사를 건너뜀. `ResultRedMeso`를 더 쓰지 않으면 삭제 |
| `RootDesk/MyDesk/UI/RunScreenController.mlua` | 결과 화면 `resultMeso`·`resultNotice` 삭제(R32), HUD 바인딩·갱신·보임(R33·R34), 상점 버튼 이유 문구에서 무제한이면 "더 살 수 없음" 판정을 건너뜀(R35) |
| `RootDesk/MyDesk/Player/PlayerCombatComponent.mlua` | `DoAttack` 타 간격 계산만(R37) |
| `RootDesk/MyDesk/Catalog/RunCatalog.mlua` | `BuyLimit` 검증을 0 이상 정수로. `MaxHitSpanSec` 읽기(양의 유한 수, 없거나 틀리면 기존 정책대로 경고 1회·판 거부)와 조회 경로 |
| `RootDesk/MyDesk/DataSet/ShopItemData.csv` | 세 행 `BuyLimit` 0. 다른 값·문구는 그대로 |
| `RootDesk/MyDesk/DataSet/RunRuleData.csv` | 새 행 `MaxHitSpanSec,0.81` |
| `ui/CombatScreen` | HUD 묶음 추가(UIBuilder) |
| `ui/RunGroup` | 결과 패널 `MesoText`·`NoticeText` 삭제와 줄 간격(UIBuilder) |
| `map/map01.map` | 새 `@Sync` 속성 기본값이 Maker 재저장으로 들어가고, `ResultRedMeso`를 지우면 그 키가 빠짐(재저장 예외, `[code]`에 포함) |

### 문서 충돌 정리 (2026-12-04 반영 완료)

| 문서·위치 | 처리 |
| --- | --- |
| 이 Plan "범위"(69행)·R07(97행) | 소멸 안내 없음(R32)으로 고침 |
| 이 Plan 회차 2 제외(382행)·회차 3 결정(732·742·743·744행)·R20(816행)·회차 3 제외(826행)·데이터 값(833~835행)·V36(861행) | 회차 3-2로 바뀐 내용을 표시함(원문은 줄을 그어 남김) |
| [GameDesign](../GameDesign.md) §6 상점 표·구매 규칙 | 방패 곱하기(Q25), 구매 횟수 제한 없음·장비 겹침·19타 초과 분배(Q31·Q32) |
| GameDesign §7.2 전투 HUD·결과 화면 | 레드 메소·강화 수치 추가, 레드 메소 줄·소멸 안내 없음 |
| GameDesign §7.4 초안 그림과 설명 | 레드 메소·강화 수치를 오른쪽 아래로, 보이는 시점·문구 한 줄 |
| GameDesign §7.6(메소·레드 메소 혼동 방지) | 충돌 아님, 유지 |
| [에셋 목록](../AssetList.md) | RED 코인을 "사용 예정"에, 다른 아이콘 후보를 "후보"에 넣음 |
| [4단계 Feature](../Features/4_StageRun.md) 39행·[로드맵](../DevelopmentRoadmap.md) 재개 지점 | **회차 종료 때** 현재 동작으로 고침(로드맵은 규칙 충돌 없음) |

### 확인 기준 (회차 3-2, tester 같은 버전)

| ID | 확인 | 방법 |
| --- | --- | --- |
| StageRun-V49 | 결과 화면(성공·실패)에 레드 메소 줄·소멸 안내가 없고, EXP 유지 줄·R30 빈 칸은 그대로, 줄 사이 빈 구멍·겹침 없음 | 캡처 1 + 텍스트 값 프로브 |
| StageRun-V50 | 레드 메소 수량이 서버 `RedMeso`와 같고, 전투 보상·보물·구매·Run 시작·재도전·사망 뒤 새 판에서 바로 맞음. 한 판 진행 중(전투·카드 선택·방·상점·암전) 보이고 결과 화면·판 없음에서 숨음. 아이콘이 RED 코인으로 보임 | `[VRF]` 로그 + 표시 텍스트 프로브, 캡처 |
| StageRun-V51 | 강화 수치 표시 = 서버 보정 값 = 실제 전투(타수·받는 피해·최대 HP). 철검·방패·보물 지급마다 갱신, 0인 줄 숨김, 받는 피해 문구 -25·-44·-58·-68%, 새 Run·재도전에서 즉시 숨김 | 로그 + 프로브, 실제 공격 1회 타수 |
| StageRun-V52 | 구매 제한 없음: 철검 2·3번째, 방패 2번째, 포션 3번째 이상, 다음 상점에서 다시 구매 성공. 남는 거부(레드 메소 부족·HP 가득·위조·중복)는 그대로. 빠른 연타에서 1회만 차감, 성공 1회당 소리 1회. "더 살 수 없음"이 나오지 않음. `BuyLimit` 1 행을 프로브로 넣으면 지금처럼 거부(되돌림 경로) | 로그 + 프로브(V36 대체) |
| StageRun-V53 | 방패 1~4개의 받는 피해: 일반 12 → 9·6·5·3, 가드 → 3·2·2·1 | 프로브로 보정 설정 후 피해 계산 |
| StageRun-V54 | 10·13·19타 간격 0.045초 그대로. 20·22타에서 마지막 타 ≤ 0.81초, 모든 타가 ATTACK 상태 안에서 맞음(명중 수 = 타수). `MaxHitSpanSec` 오류 행이면 경고 1회·판 거부. F02 저스트 회피·반격 회귀 | 로그(타 시각·명중 수) + 프로브 |
| StageRun-V55 | HUD가 "배치 기준"의 어떤 것과도 겹치지 않음. `ui_lint` 오류·경고 없음 | 사각형 계산 + `ui_lint` + 캡처 |
| StageRun-V56 | 회차 3 핵심 회귀: V35(상점 표시)·V38(타수 반영)·V39(소멸: 새 판 강화 0, 구매 횟수 0, 레드 메소 0)·V40(전투 지급·승리 팝업)·V47(소리) | 로그·프로브 |
| V11a | 빌드·콘솔 오류 0 | 빌드 로그·콘솔 |
| StageRun-V11(3-2) | 사용자 자연 플레이: HUD 위치·읽기, 제한 없는 구매, 결과 화면 | 사용자 |

### coder 절차 (회차 3-2)

**시작 조건:**

1. ~~Q25~Q33 답~~ **충족**(2026-12-04, 모두 (가)).
2. ~~아이콘 선택~~ **충족**(RED 코인).
3. ~~사용자 구현 지시~~ **충족**(2026-12-04 "반영 뒤 바로 구현").
4. 기준 버전: 이 Plan·GameDesign·AssetList 반영이 들어간 커밋(메인). 작업 트리 미커밋 분류는 **메인이 확인함**(2026-12-04): `map/map01.map` +2줄(`ShopNext`·`ShopBought` 기본값, 발판 그대로)과 `ui/RunGroup`(값 차이 0, 엔티티 60/60 순서만, 비엔티티 부분 같음)은 13:45:14 Maker 재저장 2건이며 재저장 예외로 다음 `[code]` 커밋에 넣는다. **coder는 이 둘을 그대로 두고 시작한다.** `RunGroup`을 UIBuilder로 고칠 때 재저장분이 함께 덮여도 된다. `skills-lock.json`은 범위 밖이라 건드리지 않는다.
5. Maker 편집 모드, Play 중 아님, 현재 맵 map01, `TileMapMode` = 0.

**순서:**

1. 스킬·참조 로드: msw-scripting + `verify-checklist.md`, msw-general `dataset.md`·builder-protocol(core + ui, map은 읽기만), msw-ui-system + `component-api.md`·`runtime-patterns.md`·`ui-fundamentals.md`, msw-sprite-ruid.
2. 데이터·로더: `ShopItemData` `BuyLimit` 0, `RunRuleData` `MaxHitSpanSec` 0.81, `RunCatalog` 검증 → refresh → 빌드 로그.
3. `RunManager`: 강화 `@Sync` 값 3개와 갱신 지점, `BuyLimit` 0 건너뛰기, `ResultRedMeso` 정리.
4. `PlayerCombatComponent`: R37 간격 계산.
5. UI: `CombatScreen` HUD 묶음(UIBuilder, 바인딩 주입), `RunGroup` 결과 패널 줄 삭제·간격.
6. `RunScreenController`: HUD 갱신·보임(R33·R34), 결과 문구 삭제(R32), 상점 이유 문구(R35).
7. `[VRF]` 로그: 레드 메소 변화(이유·값), 강화 값 변화, 구매 성공·거부 이유, 타 수·간격·명중 수.
8. 기본 검증: V49~V56·V11a를 가능한 한 적은 Play 주기로.
9. 인계: Stop → 편집 모드, WorkRecord 개발 절(변경 파일·검증·미실시·Maker 재저장 목록·HUD 배경 처리 선택). commit은 메인이 한다.

**중단 조건:** 회차 3과 같다. 추가로 아래에서 멈춘다.

- HUD가 기존 UI와 겹쳐 크기·위치 조정으로 풀리지 않는다.
- RED 코인 아이콘이 보이지 않거나 레드 메소로 읽히지 않을 만큼 다른 그림이다(캡처를 붙여 보고하고, 다른 아이콘을 직접 고르지 않는다).
- 19타 초과 처리가 R37을 넘어 동작 시간·판정 규칙·상태 전환 변경을 요구한다.
- 강화 수치를 동기화하려면 `@Sync`가 아닌 방식(table 등)이나 새 RPC가 필요해진다.
- 새 이펙트·동작·입력이 필요해진다.
- 작업 트리에 위 시작 조건 4번 밖의 새 미커밋 변경이 생겼다.

**스크린샷 상한(확정, 2026-12-04 사용자 Q33):**

- coder 2장: 전투 HUD(강화 수치가 1줄 이상 보이는 상태), 결과 화면.
- tester 3장: 전투 HUD(강화 있음), 상점 위 HUD, 결과 화면.

### 위험·미확인 (회차 3-2)

- 무제한 포션: HP 가득이 아니면 상점마다 원하는 만큼 회복할 수 있어 난이도가 내려간다. 사용자가 플레이로 조정하기로 했다.
- 철검을 여러 개 사면 데미지 숫자가 많아지고 저스트 뒤 반격 시간 여유가 준다. 20타 이상은 타 간격이 0.045초보다 짧아져 숫자가 더 촘촘하다(V54에서 F02 회귀).
- RED 코인 그림·크기를 planner가 직접 보지 않았다. 28px 그림을 크게 키우면 흐리다.
- 우측 하단 HUD는 PC 기준이다. 모바일 안전 영역은 확인하지 않았다.

## 회차 3 결과 (2026-12-05 종료)

- **판정: READY(사용자 V11 수락).** 한 승인 범위 안에서 세 번 구현했다. 3-2는 사용자가 V11 도중 요청한 변경(R32~R37)이다. 마지막 버전 421cf02에서 reviewer의 열린 결함은 0이었고, 남은 필수 확인은 사용자 V11뿐이었다. 4단계 완료가 아니다.

| 차수 | `[code]` (트리) | 범위 | 판정 흐름 |
| --- | --- | --- | --- |
| 3 | c8d0dcd (7c4a4448) | R20~R22·R26~R31 | tester FAIL 0 → reviewer CHANGES_REQUIRED(StageRun-V40-F01) |
| 3-1 | 6fe910b (d18f1166) | V40-F01 수정, N06 | tester FAIL 0 → reviewer WAITING(열린 결함 0) |
| 3-2 | 421cf02 (1561587e) | R32~R37(결과 안내 삭제, 레드 메소·강화 HUD, 구매 무제한, 방패 곱하기, 19타 초과 분배) | tester FAIL 0 → reviewer WAITING(열린 결함 0) → 2026-12-05 사용자 V11 "모두 괜찮음" |

- **결함·메모 처리:**
  - **StageRun-V40-F01(수정, 6fe910b):** 승리 팝업 6줄일 때 구분선이 "레벨 업!" 줄을 가로질렀다. 팝업 패널 508→550, 메시지 상자 260→320, 구분선 −45→−83, 버튼 −139→−172로 옮겼다. 문구·글자 크기·코드는 그대로다.
  - **N06(수정, 6fe910b):** `RunScreenController`의 관계없는 띄어쓰기 한 줄을 되돌렸다.
  - **N07(설명):** 서버 구매 번호는 판 단위로 비우고 클라이언트 번호는 접속 동안 커진다. 위조 프로브가 큰 번호를 보내 정상 구매가 `duplicate`로 막힌 것은 시험 오염이다. [Feature](../Features/4_StageRun.md)에 한 줄 적었다.
  - **N08(고치지 않음):** `ApplyTreasure`의 MAX_HP 분기는 소유자 무효일 때 `self._T.owner.PlayerComponent`를 바로 읽는다. `PrepareStage`가 소유자를 먼저 확인해 지금 경로에서는 생기지 않는다.
  - **N09(해소):** 421cf02의 map01에는 지운 `ResultRedMeso` 키가 남고 새 `@Sync` 기본값 3개가 없었다. 2026-12-04 20:20:21 Maker 재저장으로 `ResultRedMeso`가 지워지고 `RunHitBonus` 0·`RunTakenRate` 1.0·`RunMaxHpBonus` 0이 들어갔다(발판 그대로). 이 재저장분은 회차 종료 커밋에 들어간다.
- **Plan과 다르게 한 점(reviewer 허용):**
  - 상점 화면은 대화 패널(`DialogPanel`)을 다시 쓰지 않고 같은 테마의 별도 `ShopPanel`로 만들었다. 상점에 내 HP를 함께 보인다("HP 가득" 이유용).
  - `BuildShopNext`에 보스가 아닌 다음 Stage 분기가 있다. 지금 표에서는 나오지 않는다.
  - `ShopItemData`가 3행을 넘으면 경고 뒤 판을 거부한다. 서버 `[VRF] PlayerHealth damage` 로그를 더했다.
  - 오른쪽 아래 HUD는 너비 240(Plan 약 360)이다. 배경 처리는 coder 선택으로 Plan에 열어 두었다.
- **사용자 결정:**
  - 2026-12-04 "이번에 고치기"(V40-F01, 회차 3-1).
  - 2026-12-04 map01·RunGroup을 커밋본으로 되돌리기(아래 T18 사고).
  - 2026-12-04 V11 도중 요청과 Q25~Q33 모두 (가), "반영 뒤 바로 구현"(회차 3-2).
  - 2026-12-05 V11 수락. RED 코인 아이콘(tester가 붉은 보석처럼 보인다고 관찰)과 HUD 위치·크기를 그대로 둔다. 승리 팝업이 몬스터 HP 막대를 더 가리는 것은 (가) 그대로 둔다. 바꿀 것 없음.
- **재저장분 기록:** 2026-12-04 13:45:14 Maker 재저장(map01 `ShopNext`·`ShopBought` 기본값 2줄, RunGroup 값 차이 0)은 421cf02에 넣었다. 2026-12-04 20:20:21 재저장 3건(map01 위 N09, CombatScreen 값 차이 0, RunGroup의 `Panel` 자식 displayOrder 재번호)은 회차 종료 커밋에 넣는다. 모두 CLAUDE.md "회차 중 Maker 재저장분" 예외다.
- **요구:** R20~R22·R26~R37 완료. R36은 코드 변경 없이 기존 곱하기를 확인했다.

**확인 상태**(상세는 [WorkRecord](https://github.com/kkachi123/MapleWorldProject/blob/54d4bfd7abe661daef6a152f3c910dbd3f5241bb/Docs/ProjectSkill/Engineering/WorkRecords/StageRunWorkRecord.md) QA·리뷰 절. c8d0dcd는 전체, 6fe910b는 팝업 변경분, 421cf02는 3-2 변경분과 V56 회귀를 확인했다)

| ID | 상태 | 한정 |
| --- | --- | --- |
| V35 상점 표시·NPC | PASS | 상점 NPC가 마야로 자주 나온 관찰은 서버 400회 분포(1:1:1)로 판정했다. 사용자 V11 7번 수락 |
| V36 구매·거부 | PASS | 횟수 한도 부분은 3-2에서 V52로 바뀌었다. 실제 마우스는 421cf02에서 방패 버튼 3연타 → 구매 1번, 나머지는 사용자 V11 |
| V37 위조 | PASS | 다른 사용자는 NOT_RUN(T16) |
| V38 효과 | PASS | 13타(c8d0dcd)·14타(6fe910b)·22타(421cf02), 방패 9·가드 3. 저스트 뒤 전부 맞는 시간 재측정은 NOT_RUN, 사용자 V11 3번 수락 |
| V39 소멸 | PASS | 최대 HP 보정이 있는 채 사망·부활 순서는 NOT_RUN, 소스로 닫음 |
| V40 전투 지급 | PASS | 20·40·0·패배 0. V40-F01은 6fe910b에서 닫음 |
| V41 보물 무작위 | PASS | 800회 73.4·13.6·13.0%, 새 Play마다 다름 |
| V42 흐름·차단 | PASS | |
| V43 데이터 오류 | PASS(함수 프로브) | 검증 함수에 잘못된 행 12종. 파일 바이트 시험은 NOT_RUN(T15) |
| V44 배치·테마 | PASS | `ui_lint` 오류 0(6fe910b) |
| V45 재도전·NPC | PASS | T10 준비 실패 재현은 NOT_RUN, R31은 소스 대조 |
| V46 회귀 | **부분** | 자연 플레이 문제 없음. 회차 1 F01·F02 전용 시험은 NOT_RUN, 사용자 V11 3번 수락 |
| V47 소리 | PASS(로그) | 성공마다 1줄, 거부·중복 0줄. 청각은 사용자 V11 4번 수락 |
| V48 결과 빈 칸 | PASS | 6fe910b 실패 결과 캡처. 3-2에서 결과 화면이 R32로 바뀌어 V49로 다시 봤다 |
| V49 결과 안내 삭제 | PASS | 레드 메소 줄·소멸 안내 없음, 내용 줄 간격 85(제목→Stage 70, 사용자 수락) |
| V50·V51 HUD | PASS | 구간별 보임·숨김, 값 = 서버 값 = 실제 효과, 받는 피해 −25·−44·−58·−68% |
| V52 구매 무제한 | PASS | 검·방패 4개씩, 다음 상점 재구매, `BuyLimit` 1 되돌림 경로. 파일 바이트 시험은 NOT_RUN(T15) |
| V53 방패 1~4개 | PASS | 9·6·5·3, 가드 3·2·2·1. 1~3개는 보정 값 프로브 |
| V54 19타 초과 | PASS | 22타 22 명중, 마지막 타 ≤ 0.81초. 자연 JUST/PARRY 반격은 NOT_RUN(`GrantCounter` 프로브로 같은 경로) |
| V55 배치 | PASS | CombatScreen `ui_lint` 오류·경고 0, HUD x 1640~1880·y 32~180 겹침 0 |
| V56 회귀 | PASS | V35·V38·V39·V40·V47 |
| V11a | PASS | 빌드·콘솔 오류 0(시험 스크립트 흔적 제외) |

- **사용자 V11(2026-12-05, PC Maker, 421cf02):** reviewer "회차 3-2 리뷰" 절의 최종 목록 1~8(상점·HUD·효과 체감·소리·승리 팝업과 결과 화면·자연 완주·상점 NPC·기본값)에 "모두 괜찮음"이라고 답했다. 가격·난이도에 대한 따로 의견은 전달받지 않았다. 밸런스 평가로 세지 않는다.
- **NOT_RUN**(통과로 세지 않음):
  - 다른 사용자 위조, 다중 접속·지연, 모바일·실기기(새 HUD·상점 화면 포함), 실제 맵 전환
  - 파일 바이트 데이터 오류 시험(V43·V52, T15)
  - 회차 1 F01·F02 전용 회귀, 자연 JUST/PARRY 반격, 저스트 뒤 13타 이상 시간 여유
  - T10 재도전 준비 실패 재현, 최대 HP 보정 뒤 사망·부활 순서
  - 정지 팝업 2줄 실제 화면(게임 안 경로 없음, BattleResult-T03)
- **관찰(사용자 수락):** 고타수에서 몬스터 동작 구간에 친 일부 타가 빠지는 기존 규칙(`targetHittableSegment`)의 체감. T17로 추적한다.
- **추적 변화:** T01 상점 몫·T10·T14를 닫고, T15·T16을 갱신하고, T17·T18을 새로 만들었다. BattleResult-T03·T06에 한 줄씩 더했다(아래).

## 4단계 완료 판정 (2026-12-05)

- **판정: 완료(사용자 판정, 2026-12-05).** 조건부 회차 4는 열지 않았다. 마지막 제품 버전은 `[code]` 421cf02이고, 회차 3 종료 커밋은 fc01549(`[StageRun][review] READY`, origin/main)다. 이 판정 뒤 제품 파일 변경은 없다.
- 경과: 2026-12-05 사용자가 "회차 4 검토"를 골랐다. planner가 계획 검토만 했고(문서 수정 없음), 같은 날 사용자가 아래 Q34~Q38에 답했다.

| ID | 질문 | 사용자 답 |
| --- | --- | --- |
| Q34 | 회차 4를 열지 | **(가) 열지 않고 4단계를 완료한다** |
| Q35 | 완료 기준 "1인 진행 격리"의 뜻 | **(가) 다른 사람의 관여를 막는 것. R11로 충족** |
| Q36 | 사용자별 동시 진행(인스턴스 룸)의 시점 | 사용자 원문 "안넣을거임". 구현하지 않는다. 메인 추가 질문에 **"최대 인원 1명으로 고정"**을 골랐다. 출시(9단계) 설정에서 월드 인스턴스 최대 인원을 1명으로 두어 접속자마다 자기 서버를 받는다([StageRun-T19](#추적)) |
| Q37 | 인스턴스 시험의 위치 | **(가) 6단계 Plan의 첫 시험.** 최대 인원 1명 결정으로 사용자별 격리 목적은 없어졌다. 이 시험은 6단계의 마을↔Run 맵 구조(인스턴스 맵을 쓸지, 일반 맵 이동으로 할지)를 정하고, 실제 맵 전환 확인 4건(CombatFoundation-F03·CombatPause-F01·CombatCore-FU-02·3단계 V04)의 실행 경로를 마련하기 위한 시험이다 |
| Q38 | 위험 문구 "실제 다중 접속은 Maker에서 확인할 수 없어" | **(가) "Add a MultiPlayer 가능성 있음, 시험 전 미확인"으로 고침**([위험·주의](#위험주의)) |

- 최대 인원 근거: MSW 문서 "Release World > Max Number of Players"(한 월드 인스턴스에 1~100명)와 "World Instances"(최대 인원을 넘으면 새 월드 인스턴스가 생김). 메인이 msw-mcp 문서 검색으로 확인했다. 설정은 사용자가 출시 화면에서 한다.

### 완료 기준별 근거 (로드맵 §2 단계 표 4번)

| 기준 | 충족 근거 | 한정 |
| --- | --- | --- |
| 개발 범위: 방 카드 3장, 전투·보물·안식처, 고정 상점·보스, 암전 전환, 결과 화면·재도전, 실패 시 회수 없이 한 판 종료 | 회차 1(R01~R13)·회차 2(R14~R19·R23~R25)·회차 3(R20~R22·R26~R37)을 모두 구현했다. 각 회차는 같은 버전 tester FAIL 0, reviewer 열린 결함 0, 사용자 V11 수락이다([회차 1](#회차-1-결과-2026-11-30-종료)·[회차 2](#회차-2-결과-2026-12-02-종료)·[회차 3](#회차-3-결과-2026-12-05-종료) 결과) | 상대는 머쉬맘 하나(6단계), 가격·난이도 밸런스는 판정하지 않음 |
| 정해진 10개 Stage가 연결된다 | 회차 1 V02(1→6 자연 클릭, 9→10). 회차 3 tester 자연 플레이 1회(Stage 1~10 전투·방·상점·보스 끝까지 SUCCESS, 버튼은 컨트롤러 직접 호출, 전투는 실제 키 입력). 사용자 V11 회차 3-2 목록 6번(자연 완주) "모두 괜찮음" | 사용자가 10 Stage를 손으로 끝까지 했는지는 기록이 없다([Feature](../Features/4_StageRun.md) "이 문서에 없는 평가") |
| 도중 사망·최종보스 처치로 실패·성공을 구분한다 | 회차 1 V04·V05·V06(성공, 실패·EXP 유지, 실패 경계), 회차 3 V49(성공·실패 결과 화면). 실패 결과는 자연 사망으로도 확인 | 성공 결과 화면 일부는 프로브 `EndRun` 근거다 |
| 이전 방 예약이 남지 않는다 | 회차 1 V03(슬로우·그로기 잔존 0)·V16~V19(지난 알림 재표시 0, F01·F02), 회차 2 V29(전환 안정화), 회차 3 V39(한 판 한정 소멸)·V45(NPC 1명만) | 회차 1 F01·F02 전용 회귀는 NOT_RUN([T15](#추적)) |
| 다른 플레이어가 진행에 관여하지 않는다 | R11 소유자 고정. 회차 1 V11b(가상 두 번째 사용자 프로브), 회차 2 V22·회차 3 V37(위조 요청 거부, 같은 사용자 기준). Q35 (가)로 이 기준의 뜻을 "관여 차단"으로 정했다. 출시 때는 최대 인원 1명이라 같은 서버에 다른 사용자가 없다(T19) | 실제 다중 접속과 다른 사용자 위조는 NOT_RUN이다. T19 결정으로 더는 확인 대상이 아니다 |

### 다중 접속 결정(T19)의 영향

| 구분 | 항목 |
| --- | --- |
| **필요 없어진 확인** | 같은 맵 다중 접속 시험, 다른 사용자 위조(V22·V37의 다른 사용자 부분, [T16](#추적) 일부), [CombatCore-V12](CombatCore.md)의 "다른 플레이어가 같은 맵에 있는 환경" 부분, 사용자별 인스턴스 룸 구현과 그 회귀 |
| **여전히 필요한 확인** | 출시 설정 값과 배포 환경에서 두 번째 접속자가 새 월드 인스턴스로 들어가는지(T19, 9단계). 공개 서버 난수(T13, 9단계. 확인 단위가 "월드 인스턴스가 새로 뜰 때마다"가 됨). 지연 있는 실접속(9단계 배포 환경). 모바일 안전 영역(T16 남은 부분, CombatFoundation-F04, 7단계). CombatCore-V12의 비전투 몬스터 부분(6단계 마을 맵에 그런 개체를 둘 때). 실제 맵 전환 4건(6단계) |
| **유지하는 코드** | R11 소유자 검사와 같은 사용자 위조 거부는 그대로 둔다. Maker 다중 시험·설정 누락 대비 방어이며 따로 확인 회차를 두지 않는다 |
| **5단계에 주는 조건** | DataStorage는 모든 월드 인스턴스가 공유한다(msw-general `workspace.md` 기준). 최대 인원 1명이어도 저장은 플레이어별 키로 둔다 |

### 남은 NOT_RUN (통과로 세지 않음)

- 실제 맵 전환: CombatFoundation-F03·CombatPause-F01·CombatCore-FU-02·3단계 V04 맵 이탈.
- 모바일·실기기: 카드 팝업, 대화창, `ShopPanel`, 오른쪽 아래 HUD 포함.
- 다중 접속·다른 사용자 위조: T19로 확인 대상에서 뺌. 지연 있는 실접속은 남음.
- 공개 서버 난수(T13).
- 파일 바이트 데이터 오류 시험(V30·V43·V52)과 회차 1 F01·F02 전용 회귀(T15).
- 발판 없는 자리의 실제 판 중단(T11), special.random 분포(T12).
- 자연 JUST/PARRY 반격, 저스트 뒤 13타 이상 시간 여유, 고타수 구간 누락 체감(T17).
- T10 재도전 준비 실패 재현, 최대 HP 보정 뒤 사망·부활 순서: 소스 대조로 닫았고 관찰되면 결함 후보.
- 정지 팝업 2줄 실제 화면(BattleResult-T03).
- 가격·회복량·난이도 밸런스: 사용자 "플레이하면서 조정". 아래 밸런스 자료를 5단계 성장 밸런스와 7단계에서 함께 본다.

### 이월

| 항목 | 이월 위치 |
| --- | --- |
| [StageRun-T19](#추적) 출시 설정(월드 인스턴스 최대 인원 1명) | **9단계** 출시 체크 항목(로드맵 §3 "9:"). 사용자별 동시 진행은 구현하지 않음 |
| CombatFoundation-F03·CombatPause-F01·CombatCore-FU-02·3단계 V04 | **5단계 회차 2**(2026-12-05 사용자 씬 분리 요구로 6단계에서 당김, [5단계 Plan](5_GrowthSave.md#사용자-결정-2026-12-05-씬-분리)). 맵이 실제로 둘 이상이 될 때. 마을↔Run 맵 구조 시험(Q37)과 함께. 각 원 계획 행과 로드맵 §4 |
| CombatCore-V12 | 다른 플레이어 부분은 필요 없음(T19). 비전투 몬스터 부분은 **6단계** 마을 맵에 그런 개체를 둘 때 |
| T16 | 다중 접속·다른 사용자 위조는 필요 없음(T19). 모바일 안전 영역은 **7단계** CombatFoundation-F04 |
| T06 return 스냅샷 규칙 | 새 return 경로를 더할 때, 늦어도 **6단계** 몬스터 동작 일반화 |
| T07 MonsterKey 표 확인 | **6단계** `RunMonsterPoolData`에 몬스터 행을 더할 때 |
| T08 F01 알림 경계 | **7단계** HUD 다듬기 |
| T11 발판 없음 판 중단 | 맵·NPC 위치를 바꿀 때, 늦어도 **6단계**(새 맵을 만들면 그때) |
| T12 special.random 분포 | 공격 패턴을 바꿀 때, 늦어도 **6단계** 몬스터 추가 |
| T13 공개 서버 난수 | **9단계** 배포 환경 확인(T19와 함께) |
| T15 파일 바이트 시험·F01/F02 전용 회귀 | 5단계 회차 1에서 파일 바이트 시험·F01 PASS(62e9bea). 남은 F02·반격 ×2.2·가드 40%는 **5단계 회차 2 V61** |
| T17 고타수 구간 누락 체감 | 사용자 요청 때, 늦어도 **6단계** 몬스터 동작 일반화 |
| T18 map01 저장 사고 방지 | 상시 규칙. 새 맵(5단계 회차 2 Title 맵)을 만들 때 다시 적용 |
| BattleResult-T03 정지 팝업 | 전투 중 정지 경로를 실제로 쓸 때 |
| BattleResult-T05 첫 W 무반응 | 관찰 유지 |
| BattleResult-T06 결과 화면 다듬기(승리 팝업이 HP 막대를 가리는 폭 포함) | **7단계** |
| BattleResult-T07 HUD 동기화 가드 | 5단계 회차 1 R03에서 `Ready` 신호로 정리(62e9bea, [3단계 Plan 추적](3_BattleResult.md#추적)) |
| BattleResult-T08 (나)(다)·② | 다른 몬스터 초상은 **6단계**, 현지화는 LocaleDataSet 도입 때 |
| BattleResult-T09 상대 정보 적용 기록 | **7단계**, 관찰 |

### WorkRecord에서 옮긴 근거

- **회차 3 밸런스 자료(tester 자연 플레이 1회, 판정 아님):** 방어는 가끔이고 W 위주였다. HP는 Stage 1 승리 뒤 76/100, Stage 3 직전 52/100, 중간보스 전 92/110, 중간보스 승리 때 28/110, 최종보스 승리 때 74/110이었다. 레드 메소는 Stage 4 도착 때 40(다른 Play 76·37·70), Stage 9 도착 때 124였다(보물 +34·+50이 큼). Stage 4에서는 방패(60)와 검(80)을 함께 사지 못했고, Stage 9에서는 검+포션을 살 수 있었다. 회차 2 V33(방어 없는 한 전투)은 44.6초, 받은 피해 96이었다. 사람 플레이의 난이도 근거로는 약하다.
- **회차 3-2 HUD 너비 240(Plan 약 360):** 플레이어 HP 막대와 대칭 자리이고, EXP 막대(x 601~1319)·앞 회피 버튼과 떨어지게 했다. 줄마다 기본 패널을 두어 강화 줄이 0~3개로 바뀌어도 빈 상자가 남지 않는다(coder 선택, 사용자 V11 수락).
- **map01 저장 사고 경위:** [T18](#추적)에 요약했다.

## 추적

| ID | 내용 | 다시 볼 조건·시점 |
| --- | --- | --- |
| StageRun-T01 | 회차 1 임시 Stage 내용(탐험 = 카드 없이 전투, 상점 = 준비 중 안내 통과, Q4) | **탐험 몫 닫음(2026-12-02):** R14·R24로 카드 선택부터 들어간다(V20·V21·V22·V27). **상점 몫 닫음(2026-12-05):** 회차 3 R20 상점으로 대체했고 "준비 중" 코드가 0건이다(V35·V42 PASS, 사용자 V11 1번) |
| StageRun-T02 | 회차 1 임시 HP(매 전투 최대 HP, Q5 절충) | **닫음(2026-12-02):** R23으로 남은 HP를 이어 간다(V25 PASS, 사용자 V11 4번) |
| StageRun-T03 | `RunManager.BeginTransition` 자체는 단계를 다시 확인하지 않는다. 호출처 두 곳(`RequestAdvance`·`RequestRetry`)이 확인한다(2026-11-30 reviewer 권고) | **닫음(2026-12-02):** R25 ①. `BeginTransition`이 SELECT·CLEAR·ROOM·SHOP·RESULT가 아니면 거부한다(V29 ① PASS) |
| StageRun-T04 | 전환 단계(FADEOUT·HOLD·FADEIN) 중 플레이어 사망을 확인하지 않는다. 자연 경로에서는 생기지 않는다(전환은 CLEAR·SHOP·RESULT에서만 시작, 2026-11-29 reviewer 남은 위험 1) | **닫음(2026-12-02):** R25 ②. 전환 중 쓰러지면 밝힌 뒤 실패로 간다(V29 ② PASS, 프로브) |
| StageRun-T05 | `busy` 고착: 방 준비 중 런타임 오류가 나면 `busy`가 true로 남아 `RunManager.OnUpdate`가 계속 건너뛰고 판이 멈춘다(Stop까지 복구 불가). 3단계 `restarting`(BattleResult-T02)과 같은 구조이며 실제로 일어난 적은 없다(reviewer 남은 위험 2) | **닫음(2026-12-02, 한정):** R25 ③. 방 준비 오류면 `busy`를 풀고 판을 중단한다. 실행 근거는 fc81142의 오류 주입이고, 훅을 지운 뒤(ee53b15·149a1c1)는 소스 대조다(V29 ③). 재도전 준비 실패 뒤의 새 판 시작은 T10 |
| StageRun-T06 | F02 예외는 "구간이 return이고 현재 공격 순번이 저스트 순번과 같음"에 기댄다. 같은 공격 순번에서 구간을 다시 "return"으로 만드는 새 경로(예: 패배 외 Home 복귀)를 더하면 그 앞에서 스냅샷을 지워야 한다(2026-11-30 reviewer 남은 위험 2) | 몬스터 복귀 경로를 더하거나 바꿀 때, 늦어도 **6단계** 몬스터 동작 일반화 검토 때 확인 |
| StageRun-T07 | 보스·후보 표의 `MonsterKey`가 MonsterData에 있는지 표를 읽을 때 확인하지 않는다. 없으면 그 Stage에서 `AbortRun("prepare failed")`로 판이 결과 없이 끝나고 약 1초 뒤 새 판이 저절로 시작된다(잘못된 데이터에서만, 2026-11-29 reviewer 남은 위험 3) | **6단계**에서 `RunMonsterPoolData`에 새 몬스터 행을 더할 때 로더 검증에 넣는다 |
| StageRun-T08 | F01 수정의 경계: 전투 중 대결 쌍이 한 프레임 무효로 보이는 동시에 판정이 들어오면 그 알림 한 번이 표시되지 않는다. 지금 그런 경로는 없다(2026-11-30 reviewer 남은 위험 1) | 판정 알림 누락이 관찰되면 결함 후보. **7단계** HUD 다듬기 때 함께 본다 |
| StageRun-T09 | 쓰지 않는 번호(Q12에서 NPC 틀을 회차 2에 넣어 만들지 않았다) | — |
| StageRun-T10 | 재도전 준비가 부활 전에 실패하거나 오류가 나면 `AbortRun`으로 IDLE이 된다. `IsEligible`은 살아 있는 플레이어만 받으므로, 쓰러진 채면 새 판이 시작되지 않을 수 있다. 소스 추론이며 실행으로 확인하지 않았다(2026-12-02 reviewer 제안, planner 소스 대조) | **닫음(2026-12-05, 한정):** 회차 3 R31로 재도전 준비가 실패해도 쓰러진 채 멈추지 않게 했다. 근거는 소스 대조이고 실패 재현은 NOT_RUN이다(V45). 재도전 뒤 판이 시작되지 않는 것이 관찰되면 결함 후보 |
| StageRun-T11 | NPC 자리에 발판이 없을 때의 실제 판 중단(`GetGroundY` nil → `SpawnNpc` false → `AbortRun`)은 NOT_RUN. `GetGroundY`가 nil을 주는 것만 프로브로 봤다 | 맵이나 NPC 위치를 바꿀 때, 늦어도 **6단계** |
| StageRun-T12 | special.random 목표 칸의 1~3번 분포와 Play 간 차이는 NOT_RUN(나온 칸은 1·2뿐, 표본 부족) | 공격 패턴을 바꿀 때, 늦어도 **6단계** 몬스터 추가 때 |
| StageRun-T13 | 공개 서버(실제 월드)의 난수가 시작마다 다른지는 NOT_RUN. V20 새 Play 비교는 Maker 근거다. **2026-12-05 갱신:** 최대 인원 1명(T19)이면 접속자마다 자기 월드 인스턴스(서버)를 받는다. 그래서 확인 단위가 "월드 인스턴스가 새로 뜰 때마다 난수가 다른지"가 된다. 필요성은 그대로다 | **9단계** 배포 환경 확인 때(T19 출시 설정 확인과 함께) |
| StageRun-T14 | `SpawnNpc`는 스스로 이전 NPC를 지우지 않고 앞선 `ClearNpc` 호출에 기댄다. 지금 경로는 모두 먼저 지운다. 비차단 메모: `RunManager` 303행 `local npc =_SpawnService` 띄어쓰기 | **닫음(2026-12-05):** 회차 3 R28. 상점·방마다 NPC 1명만 남고 떠나면 0명(V35·V45 PASS) |
| StageRun-T15 | 회차 2 확인의 남은 부분. V30 파일 바이트 시험(tester 전체, coder는 `RoomCardData`·`TreasureRewardData`·`RestData`), V32 회차 1 V07·V09·V11b·V13 일부, V33 방어를 포함한 자연 전투 표본. **2026-12-05 갱신:** 회차 3에서도 파일 바이트 시험(V43 `ShopItemData`·바뀐 표, V52 `BuyLimit`·`MaxHitSpanSec`)은 NOT_RUN이고 검증 함수 직접 호출만 PASS다. V46 회차 1 F01·F02 전용 회귀도 NOT_RUN(사용자 V11 3번 수락). 방어를 섞은 자연 표본은 회차 3 tester 밸런스 자료(10 Stage 완주 1회, HP·레드 메소 흐름)가 있으나 판정이 아니다. **2026-12-06 갱신(5단계 회차 1, 62e9bea):** 파일 바이트 시험은 7개 표(`GrowthRuleData`·`PlayerLevelData`·`TreasureRewardData`·`RoomCardData`·`RestData`·`ShopItemData` `BuyLimit`·`RunRuleData` `MaxHitSpanSec`)를 바이트로 망가뜨려 경고 1회·기능 거부·원 바이트 복원을 확인해 PASS(GrowthSave-V13). F01 전용 회귀(새 판 때 지난 판정 알림 재표시 없음) PASS. F02(저스트 뒤 복귀 중 적중)·반격 ×2.2·가드 40%는 NOT_RUN(전투 파일 변경 없음) | 남은 F02·×2.2·가드 40%: **5단계 회차 2 V61**(또는 사용자 직접 플레이, [5단계 Plan 추적](5_GrowthSave.md#추적)). 가격·회복을 조정할 때 회차 3 밸런스 자료를 함께 본다 |
| StageRun-T16 | V22 다른 사용자 위조와 회차 2 새 화면(카드·대화창)의 다중 접속·모바일 NOT_RUN. **2026-12-05 갱신:** 회차 3 V37 다른 사용자 위조, 상점 `ShopPanel`과 오른쪽 아래 HUD(x 1640~1880)의 모바일 안전 영역도 NOT_RUN | **2026-12-05 갱신(T19):** 다중 접속과 다른 사용자 위조 확인은 필요 없어졌다. 출시 때 한 월드 인스턴스에 한 명뿐이라 다른 사용자가 같은 Run에 요청을 보낼 경로가 없다. R11 소유자 검사와 같은 사용자 위조 거부는 Maker 다중 시험·설정 누락 대비 방어로 남기며, 따로 확인 회차를 두지 않는다. 남는 것은 모바일 안전 영역(카드·대화창·`ShopPanel`·오른쪽 아래 HUD)이다. [CombatFoundation-F04](CombatFoundation.md)(7단계)와 함께 확인한다 |
| StageRun-T17 | 타수가 많을 때 몬스터 동작 구간에 친 일부 타가 빠지는 체감. 규칙(`targetHittableSegment`)은 6fe910b 이전부터 있고 R37 간격 압축과 별개다. 421cf02 tester 표본에서 몬스터 동작 중 10타 시전이 4타만 맞았고 같은 조건 재시전은 20/20이었다. 사용자는 2026-12-05 V11에서 수락했다 | 사용자가 어색하다고 하면 planner 규칙 변경 질문. 늦어도 **6단계** 몬스터 동작 일반화 때 함께 본다 |
| StageRun-T18 | **map01 저장 사고(2026-12-02):** c8d0dcd 커밋 직후 tester Play가 켜진 채 API 한도로 세션이 끊겼고, 20:26:26 Maker 전체 저장으로 map01 발판이 13→0이 되고 화면 파일들이 다시 저장됐다(원인은 추정). 2026-12-04 사용자 결정으로 메인이 map01·RunGroup을 c8d0dcd 커밋본으로 복구했고(SHA-256 bbcb76fd…8236), 이후 tester가 발판 13·`GetGroundY` 0.58000004를 확인했다. **재발 방지:** 담당은 Play를 반드시 Stop으로 끝내고 편집 모드로 인계한다. 메인은 커밋 전마다 map01 SHA-256과 발판 수를 이전 커밋과 대조하고, 발판·엔티티가 바뀐 재저장은 예외로 넣지 않고 사용자에게 알린다 | 상시 규칙(회차마다). 담당이 Play 중 끊기거나 Maker가 범위 밖 파일을 저장한 때 반드시 |
| StageRun-T19 | **출시 설정: 월드 인스턴스 최대 인원 1명(9단계 출시 체크 항목). 사용자별 동시 진행은 구현하지 않음(2026-12-05 사용자 결정).** 근거는 MSW 문서 "Release World > Max Number of Players"(한 월드 인스턴스 1~100명)와 "World Instances"(최대 인원을 넘으면 새 월드 인스턴스 생성)다. 메인이 msw-mcp 문서 검색으로 확인했다. 설정은 사용자가 출시 화면에서 하며 AI가 바꾸지 않는다. 이 결정으로 다중 접속·다른 사용자 위조 확인(T16 일부, CombatCore-V12의 다른 플레이어 부분)은 필요 없어졌다. R11 소유자 검사는 방어로 남긴다. DataStorage는 모든 월드 인스턴스가 공유하므로 5단계 저장은 플레이어별 키로 둔다 | **9단계** 출시 설정 확인. 설정값이 1명인지, 배포 환경에서 두 번째 접속자가 새 월드 인스턴스로 들어가 서로의 Run이 보이지 않는지 확인한다. 공개 서버 난수(T13)도 함께 본다 |

## 3단계·이전 단계에서 넘어온 것 분류

| ID·항목 | 분류 | 처리 |
| --- | --- | --- |
| BattleResult-T01 "다시 전투" | **포함(회차 1)** | R05 "다음 Stage"·R08 재도전으로 대체, 기존 경로 삭제 |
| BattleResult-T02 restarting 플래그 | **포함(회차 1)** | R08 |
| BattleResult-T03 정지 팝업과 결과 팝업 | 제외(유지) | 4단계에도 전투 중 정지 팝업 경로를 만들지 않는다. **2026-12-05 추가:** 6fe910b에서 PopupGroup 패널이 550으로 커져 정지 팝업 2줄의 위아래 여백 모양은 실제 화면 미확인이다(값으로는 겹침 구조 아님). 정지 팝업 경로를 실제로 쓰는 단계에서 본다 |
| BattleResult-T04 부활·`RespawnPosition` | **포함(회차 1)** | R09 |
| BattleResult-T05 첫 W 무반응 | 관찰 유지 | 회차 1 tester가 Run 시작 직후 첫 입력을 기록 |
| BattleResult-T06 Run 결과 화면 UI·Q21 겹침 | **일부 포함(회차 1)** | R07·R10·UI 표. 전체 다듬기는 7단계. **2026-12-05 추가:** 6fe910b에서 승리 팝업 위 끝이 위에서 56→35px로 올라가 몬스터 HP 막대를 가리는 폭이 16→약 37px이 됐다. 사용자가 V11에서 (가) 그대로 두었다(내리려면 `UIPopup.ResultPanelOffsetY` 230→209) |
| BattleResult-T07 HUD 동기화 가드 | 제외(유지) | 레벨 표를 바꾸지 않고, 회수가 없어 Level이 내려가는 경로도 없다 |
| BattleResult-T08 (가) 상대 비우기 짝 | **포함(회차 1)** | 방 전환으로 `CurrentMonster`를 비우는 새 경로마다 `CurrentMonsterDataId` 0 |
| BattleResult-T08 (나)(다)·② | 이후 | 다른 몬스터 초상은 6단계(Q4 (가)), 현지화는 LocaleDataSet 도입 때 |
| BattleResult-T09 상대 정보 적용 기록 | 제외(7단계), 관찰 | 방 전환으로 상대가 자주 바뀌므로 tester가 이름·초상이 비어 남는지 본다. 보이면 결함 후보 |
| 3단계 "4단계로 넘기는 것": runId·전투 id 접두 | **포함(회차 1)** | R01·R04 |
| 같은 곳: 실패 시 그 판 EXP 회수·회수 표시·문구 | **취소(2026-11-29 사용자 Q7)** | 회수하지 않는다. 실패 결과 화면의 "그 판 EXP 유지" 문구(R07)로 바뀜. R08a 기록은 결과 화면 내역·확인용으로만 쓴다 |
| 같은 곳: GameDesign §7.4 "마을명 · Stage n/10" 자리 | **포함(회차 1)** | R10, Q3(GameDesign §7.4에 반영) |
| 3단계 V04 맵 이탈 중 종료(NOT_RUN) | **시점 변경(Q1)** | 4단계에 실제 맵 이탈 경로 없음. 새 시점: 맵이 실제로 둘 이상이 되는 첫 회차(4단계 조건부 회차 4를 열면 그때, 아니면 6단계 이후 마을·맵 구성에서 맵을 늘릴 때). planner 제안: 늦어도 7단계 기초 검증 Plan에서 확인 여부를 사용자가 정한다. **2026-12-05:** 회차 4를 열지 않아 6단계로 간다. 6단계 Plan 첫 시험인 마을↔Run 맵 구조 시험과 함께 본다(Q37 (가)). **2026-12-05(씬 분리):** 5단계 회차 2로 당김 |
| CombatFoundation-F03, CombatPause-F01, CombatCore-FU-02 | **시점 변경(Q1)** | 위 V04와 같은 새 시점. 각 원 계획 행과 로드맵 §4에 반영. **2026-12-05:** 6단계로 확정(위 V04와 같음). **2026-12-05(씬 분리):** 5단계 회차 2로 당김 |
| CombatCore-V12(외부 환경) | **시점 변경(Q2)** | 4단계 회차 1은 소유자 고정이라 실제 다른 사용자 환경 확인이 없다. 조건부 회차 4(인스턴스) 또는 다중 접속 확인 회차. 원 계획 행에 반영. **2026-12-05(T19):** 다른 플레이어 부분은 최대 인원 1명 결정으로 필요 없어졌다. 비전투 몬스터가 같은 맵에 있는 부분은 6단계 마을 맵에 그런 개체를 둘 때 남는다 |
| CombatCore-FU-27, CombatPause-F02 | 제외(유지) | 전투 중 팝업 정지 경로를 만들지 않는다 |
| CombatCore-FU-28 취소 뒤 몬스터 표시 | 일부 포함 | 방 전환이 이전 몬스터를 지워 표시 공백이 다음 방에 남지 않는다(V03). 패배 뒤 몬스터 stand는 3단계 그대로 |
| CombatCore-FU-18 스크린샷 상한 | **적용** | 위 스크린샷 상한 |
| CombatFoundation-F04 UI PC·모바일 | 일부 | 새 UI는 PC Maker V11만, 모바일 NOT_RUN |
| CombatCore-FU-06 주황버섯 행 | **6단계 유지(Q4 (가))** | 4단계는 머쉬맘 한 행. 6단계 일반 몬스터 추가 때 `RunMonsterPoolData`에 행을 더하고 몬스터 질문 절차 |
| CombatCore-FU-21 위 버튼 스킬 아이콘 | 제외 | 5단계 |

## 나중 질문 (회차 2·3 이후, 구현 전에 묻기)

L6~L9는 2026-12-02 [회차 3 범위](#회차-3-범위-2026-12-02-planner)의 질문으로 옮겨 답을 받았다(L6 → Q14·Q15·Q16, L7 → Q18, L8 → Q17, L9 → Q23). 아래 표의 L6~L9는 질문 초안 기록이다.

| ID | 질문 | 선택지·추천(초안) | 회차 |
| --- | --- | --- | --- |
| L1~L5 | 보물·안식처·카드 뽑기·카드 모양·NPC | 2026-11-30 회차 2 막는 질문 Q10·Q9·Q8·Q11·Q12로 옮겼다([회차 2 범위](#회차-2-범위-2026-11-30-planner)) | 2 |
| L6 | 상점 상품·가격·효과·레드 메소 획득원 | 상품 2~3개(예: HP 물약·공격력 한 판 강화)·가격·효과는 사용자가 정함. 전투 승리에도 레드 메소를 줄지 | 3 |
| L7 | `shop-package` 적용 | (가) README를 먼저 보고 맞으면 적용, 아니면 직접 / (나) 직접 만듦 | 3 |
| L8 | 중간보스 | (가) 6단계까지 머쉬맘 임시(Q4) 추천 / (나) 4단계 회차 3에서 실제 중간보스 추가(몬스터 질문 절차) | 3 |
| L9 | 결과 화면의 메소·아이템 정산 칸 | (가) 4단계는 한 판 한정 요소 소멸 안내만, 메소 정산은 5단계 추천 / (나) 칸만 미리 둠 | 3 |
| L10 | 실패 시 드롭·장비 유지 범위 | GameDesign §8 미정. 4단계에는 드롭·장비가 없어 5단계에서 묻는다 | 5단계 |
| L11 | 회차 4(격리·맵 전환) 열기 | 4단계 안에서 열지, 맵이 늘어나는 단계로 미룰지. **답(2026-12-05): 열지 않음**(Q34 (가), [완료 판정](#4단계-완료-판정-2026-12-05)) | 회차 3 뒤 |
| L12 | 3단계 정산 기록(R08a)의 Before·After 열 정리 | (가) 그대로 둠(결과 화면·디버그) 추천 / (나) 쓰지 않는 열을 줄임(코드 변경) | 필요할 때 |
| L13 | 실패 결과 화면 문구 | 기본안 "그 판에서 얻은 EXP는 유지됩니다". 바꾸려면 V11에서 알려 주면 된다 | 회차 1 V11 |
