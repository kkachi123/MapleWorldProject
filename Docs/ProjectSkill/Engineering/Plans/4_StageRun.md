# 4단계 — StageRun — 10 Stage Run 계획

## 목표·상태

플레이어 한 명이 한 판(Run)을 시작해 **정해진 10개 Stage를 순서대로 지나고**, 도중에 쓰러지면 실패 결과, 10번째 Stage의 최종보스를 처치하면 성공 결과를 본다. Stage 사이에는 암전으로 넘어가며, 이전 방의 공격·예약·입력 차단이 다음 방에 남지 않는다. 실패하면 한 판만 끝나고 그 판에서 이미 얻은 경험치는 유지된다. 결과 화면에서 재도전하면 새 판이 처음부터 시작된다. 다른 플레이어는 그 판의 전투·진행에 관여하지 않는다.

- 상태: **회차 1 수정 차수 1-2 진행 중(사용자 V11 결함 StageRun-V11-F01 수정·F02 규칙 예외 구현).** 2026-11-29 사용자 "4단계 시작해 줘"(계획 시작) → 같은 날 Q1~Q7·스크린샷 상한 답 → 사용자 "회차 1 시작"(구현 승인) → coder `[code]` e8fb8c8 → tester FAIL 0 → reviewer WAITING(결함 0) → 사용자 V11에서 F01·F02([회차 1 수정 차수 1-2](#회차-1-수정-차수-1-2-사용자-v11-결함-f01f02)). 회차 2·3은 미착수이며 따로 시작 지시가 필요하다.
- run: `.pipeline/20261129-stage4-run/run.md`(메인 관리). 기준 버전 6ac2913(origin/main).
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

- 포함: 요구 StageRun-R01~R23(아래 회차별). 1번 마을(헤네시스) 기준 한 판.
- 제외:
  - 시작 화면·마을 선택·대장간·스킬 강화·프로필(GameDesign §7.2·§7.3). 메소(영구 재화) 지급·저장, 장비·강화·스킬 포인트, DataStorage(5단계). 결과 화면의 "메소·아이템 정산"은 4단계에서 한 판 한정 요소 소멸 안내까지만 한다.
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

상태: 회차 1 R01~R13은 **구현 후 확인 대기**(2026-11-29 coder, [WorkRecord](../WorkRecords/StageRunWorkRecord.md)). 회차 2·3(R14~R23)은 미착수.

### 회차 1 — Run 뼈대·Stage 진행·암전·결과·재도전

| ID | 요구 |
| --- | --- |
| R01 | **Run 수명.** 서버가 Run 소유자 단위로 `시작 → Stage 진행 → 종료(성공·실패·중단) → 결과 표시` 상태를 소유한다. Play 시작 때 자동으로 Run을 시작하고(Q3) `runId`를 발급한다(제안: `userId-run순번`). 종료는 runId당 한 번만 확정한다. 중단(Stop·접속 종료·맵 이탈)은 성공·실패가 아니며 결과 화면을 열지 않고 판을 지운다(Q7 기본안) |
| R02 | **Stage 순서 데이터.** 10개 Stage의 종류(탐험·상점·중간보스·최종보스)와 순서를 `RunStageData`에서 읽는다. 코드에 순서를 하드코딩하지 않는다. 표 검증 실패면 경고 1회 뒤 Run을 시작하지 않는다(기존 표 정책) |
| R03 | **방 전환.** `암전 → 이전 방 정리 → 방 준비·플레이어 BattlePos2 즉시 배치 → 밝힘 → 방 UI·전투 시작` 순서(Q1). 암전 중 입력 차단. 같은 전환 요청이 두 번 와도 한 번만 진행(중복 선택·입장 차단). 이전 방의 대기 공격·칸 표시·이펙트 추적·정지 저장 목록·입력 차단 출처·슬로우·그로기·반격 창·홀드가 남지 않는다 |
| R04 | **전투 방 연결.** Run이 Stage마다 상대 키를 정해 `MonsterManager`에 넘긴다(3단계 Q11). `MonsterManager`는 무작위 행 고르기 대신 받은 키로 스폰한다. 4단계 상대는 모든 전투·보스 Stage에서 머쉬맘(Q4). 전투 id는 `runId` 접두를 붙인다(3단계 Q13 확장). 정산 기록의 `runId`를 채운다 |
| R05 | **승리 뒤 다음 Stage(Q6).** 전투 승리 → 정산(3단계 그대로) → die 끝 모습에서 기존 승리 결과 팝업(승리·EXP·Level 전후·레벨업 토스트·연출) → 팝업 버튼 **"다음 Stage"** → 암전 → 다음 Stage. 최종보스(Stage 10) 승리면 팝업 버튼은 "결과 보기"이고 누르면 Run 성공 결과 화면(planner 기본안, 문구는 V11에서 확인) |
| R06 | **실패(사망) = 한 판 종료(Q7).** 플레이어 패배 확정 → Run 실패 확정(1회) → Run 실패 결과 화면. 사망한 그 전투의 EXP는 0(3단계 R04·R08 그대로). **그 판에서 이미 정산한 EXP와 Level은 그대로 둔다(회수·레벨 되돌림 없음).** 패배 때 3단계 패배 결과 팝업 대신 Run 실패 결과 화면을 바로 연다(planner 기본안) |
| R07 | **Run 결과 화면(Q3).** 새 화면, simplefantasy. 성공·실패, 도달 Stage(예: "Stage 6/10"), 처치 기록(처치한 상대 이름 목록), 그 판 EXP 획득 내역(정산 기록 `grantedExp` 합과 전투별), 실패면 "그 판에서 얻은 EXP는 유지됩니다"(기본안 문구, 바꿀 수 있음 L13), 한 판 한정 요소 소멸 안내 문구. 버튼 "재도전" 하나. 결과 표시는 기록을 읽기만 하므로 다시 열어도 지급하지 않는다. 결과 화면 중 입력 차단 출처 `"runresult"` |
| R08 | **재도전(T01 대체).** 결과 화면 "재도전"으로 새 Run 시작. 플레이어 부활(실패였으면)·최대 HP·BattlePos2, Stage 1부터, 새 runId. Level·EXP는 그대로 이어 간다. 3단계 `RequestRestart`·결과 팝업 "다시 전투" 경로는 삭제하거나 이 경로로 바꾼다. 같은 요청 두 번은 한 번만. 진행 중 플래그가 오류로 남지 않게 한다(T02) |
| R09 | **부활·복귀(T04).** 자동 부활 억제는 유지하고, 부활은 재도전에서만 한다. 부활 경로가 없는 사망(예: 결과 화면 없이 사망이 남는 경우)을 만들지 않는다. 전투 밖 사망은 Run 실패로 처리한다. `RespawnPosition`은 Run 시작·재도전 때 BattlePos2로 정한다 |
| R10 | **Stage 진행 표시(Q3).** 전투 HUD에 "헤네시스 · Stage n/10"을 **몬스터 HP 막대 바로 아래 가운데**에 보인다. 마을 표시 이름은 데이터(`RunRuleData`)에서 읽는다(마을 표는 6단계). 방 전환 뒤 값이 바뀐다. BattleSignals·판정 문구와 겹치지 않는다(겹치면 coder가 멈추고 배치를 묻는다) |
| R11 | **1인 격리(최소, Q2).** 위 "격리". Run 소유자 한 명만 대결·진행·입력 대상이다. 다른 사용자는 Run을 시작하지 못한다 |
| R12 | **회차 1 HP(Q5 절충).** 각 전투 방에 들어갈 때 플레이어 HP를 최대로 둔다. 몬스터는 방마다 새로(표 HP). 회차 2의 R23이 이 임시 처리를 대체한다(StageRun-T02) |
| R13 | **회차 1의 임시 Stage 내용(Q4).** 탐험 Stage는 카드 없이 전투 방으로 바로 들어가고, 상점 Stage는 "상점(준비 중)" 안내를 "다음" 버튼으로 통과한다(기존 PopupGroup 모양). 회차 2·3에서 대체한다(StageRun-T01) |

- 3단계 정산 기록(R08a)의 쓸모: 회수에는 더 이상 쓰지 않는다. `runId`를 채워 결과 화면의 그 판 EXP 내역과 `[VRF]` 확인에 쓴다. 열 정리·삭제는 요구가 아니다(필요하면 L12).

### 회차 2 — 방 카드·보물·안식처·HP 유지 (구현 전 나중 질문 L1~L5 답 필요)

| ID | 요구 |
| --- | --- |
| R14 | **방 카드 3장 생성.** 탐험 Stage마다 서버가 전투·보물·안식처 중 3장을 뽑는다. 같은 종류는 최대 2장. 뽑기 가중치는 L3. 같은 Stage에서 다시 열어도 같은 카드(서버 기록) |
| R15 | **방 선택 팝업.** 상단 마을·다음 Stage, 가운데 카드 3장(아이콘·이름·짧은 설명), 현재 HP·레드 메소(GameDesign §7.5). 한 장을 고르면 중복 선택 차단 → 암전. 팝업 중 입력 차단. 모양은 L4(기본안 simplefantasy) |
| R16 | **보물 방.** 무작위 보상 1회 지급·결과 표시 → 다음 Stage. 보상 종류·범위는 L1 |
| R17 | **안식처 방.** HP 회복 1회·회복량과 회복 뒤 HP 표시 → 다음 Stage. 회복량·조건은 L2 |
| R18 | **레드 메소(한 판 한정 재화).** 보물·전투 보상으로 얻고 상점에서 쓴다. Run 끝·사망 때 0으로 소멸. 서버 소유·표시 `@Sync`. 얻는 곳·양은 L1·L6 |
| R19 | **NPC 배경·대화(최소).** 보물·안식처에 마을 NPC 배치·짧은 대화·선택지. 범위는 L5(회차 3으로 미룰 수 있음) |
| R23 | **Stage 사이 HP 유지로 전환(Q5).** 회차 1의 "매 전투 최대 HP"(R12)를 없애고, 한 판 안에서 남은 HP로 다음 방에 들어간다. 최대 HP는 Run 시작·재도전 때만. 회복은 안식처(R17)와 회차 3 상점 소비아이템. StageRun-T02를 닫는다 |

### 회차 3 — 상점·보스

| ID | 요구 |
| --- | --- |
| R20 | **고정 상점.** Stage 4·9. 레드 메소로 한 판 한정 장비·소비아이템 구매(가격·효과 표시, 구매 결과). 다음 상대가 중간보스인지 최종보스인지 표시. 상품·가격·효과는 L6, `shop-package` 적용 여부는 L7. StageRun-T01의 상점 몫을 닫는다 |
| R21 | **한 판 한정 효과.** 상점 장비·소비아이템·보물의 임시 강화가 전투 수치에 적용되고 Run 끝·사망 때 사라진다. 서버 합산·HP 단일 적용 유지(로드맵 §3 "5:" 합산 경계의 한 판 한정 보정 몫만) |
| R22 | **보스 Stage.** Stage 5 중간보스·Stage 10 최종보스(머쉬맘) 배정과 상점의 다음 보스 표시. 중간보스는 6단계까지 머쉬맘 임시(Q4). 실제 중간보스를 앞당기려면 L8과 몬스터 질문 절차 |

### 회차 4(조건부) — 격리·실제 맵 전환

사용자 지시로만 연다. 사용자별 인스턴스 맵·룸의 Maker 로컬 동작을 시험 1건으로 먼저 확인하고, 결과를 보고 사용자가 정한다. 열면 CombatFoundation-F03·CombatPause-F01·CombatCore-FU-02·CombatCore-V12·3단계 V04 맵 이탈을 함께 본다(L11).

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
| `ShopItemData` | 3 | `id`, `VillageId`, `ShopStageNo`, `ItemType`(`EQUIP`·`CONSUMABLE`), `Name`, `Description`, `IconRuid`, `PriceRedMeso`, `EffectType`, `EffectValue` | 값은 L6. `shop-package`를 쓰면 그 구조를 따른다(L7) |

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
| 상점 | 3 | 상품 목록·가격·구매 버튼·보유 레드 메소. `shop-package` 검토(L6·L7) |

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
| 회차 1 — Run 뼈대 | R01~R13. 카드·보물·안식처·상점 없이 "Stage 1~10을 전투(상점은 임시 통과)로 지나 성공·실패·재도전"까지 한 판이 돈다 | ① Q1~Q7·스크린샷 상한 — **충족**(2026-11-29). ② 사용자 구현 지시 — **충족**(2026-11-29 "회차 1 시작", 기준 303a2e1) | **수정 차수 1-2 진행 중**: `[code]` e8fb8c8 → tester FAIL 0·reviewer WAITING(결함 0) → 사용자 V11 결함 F01(수정 `[code]` b328a47)·F02(규칙 예외 구현 중). 수정 뒤 같은 버전 tester → reviewer → 사용자 V11(F01·F02 항목) |
| 회차 2 — 방 카드·보물·안식처·HP 유지 | R14~R19·R23. StageRun-T01 탐험 몫·T02를 닫는다 | 회차 1 사용자 V11 수락, L1~L5 답, 시작 지시 | 미착수 |
| 회차 3 — 상점·보스 | R20~R22. StageRun-T01 상점 몫을 닫는다 | 회차 2 수락, L6~L9 답, 시작 지시 | 미착수 |
| 회차 4(조건부) — 격리·맵 전환 | 위 "회차 4" | 사용자 지시(L11) | 미정 |

각 회차: coder → 메인 `[StageRun][code]` 로컬 커밋 → 같은 버전 tester → reviewer → 사용자 V11. 4단계 완료(로드맵 단계 표 4번 완료 기준)는 회차 3까지 끝난 뒤(회차 4를 열었다면 그 뒤) 사용자가 판정한다.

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
| StageRun-V11-F02 | 저스트 회피 성공 직후 공격해도 상대가 맞지 않는다 | **규칙 예외 구현 중**. 원인은 2026-11-05 규칙 "공격 점프(출발·복귀) 중 맞지 않음"이다. 저스트 슬로우로 늘어난 복귀 점프(약 1초) 동안 친 공격이 막히고 ×2.2 기회도 소비된다. 2단계 회차 C(5a605ba)부터 있던 동작이며 4단계 회귀가 아니다. 2026-11-29 사용자 결정 "저스트 성공 때만 복귀 중 맞음": 저스트 회피에 성공한 그 공격의 복귀 점프 동안에만 몬스터가 맞고, 그 밖에는 기존 규칙을 유지하며 수치는 바꾸지 않는다([GameDesign §4.2](../GameDesign.md) 예외로 반영) |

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

### 회차 2·3 확인 기준 (방향만, 회차 시작 때 planner가 채움)

- 회차 2: 카드 3장 종류 제한(같은 종류 최대 2장) 반복 표본, 같은 Stage 다시 열기에서 같은 카드, 카드 중복 선택 1회, 보물 지급·안식처 회복 1회, 레드 메소 Run 끝·사망 소멸, 팝업 중 입력 차단, Stage 사이 남은 HP 유지(R23)와 Run 시작·재도전 때만 최대 HP.
- 회차 3: 구매 1회(중복 클릭·잔액 부족 거부), 한 판 한정 효과 적용과 소멸, 상점의 다음 보스 표시, 보스 Stage 상대, 10 Stage 자연 플레이 1회 완주(사용자 V11).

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
12. **인계**: Stop → 편집 모드 확인, WorkRecord(`WorkRecords/StageRunWorkRecord.md`, 회차 시작 때 생성) 개발 절(변경 파일·검증·미실시·Maker 재저장 목록·displayOrder·`RunRuleData` 위치 결정), 이 Plan 회차 1 상태를 "구현 후 확인 대기"로. commit은 하지 않는다(메인).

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
- **격리:** 소유자 기준으로 바꾸지만 다른 사용자가 동시에 플레이하지는 못한다. 인스턴스 맵·룸은 Maker 로컬 Play 동작이 확인되지 않았다. 실제 다중 접속은 Maker에서 확인할 수 없어 NOT_RUN이다.
- **실제 맵 전환 추적:** CombatFoundation-F03·CombatPause-F01·CombatCore-FU-02·3단계 V04는 4단계에 실행 경로가 없다(사용자 승인, 새 시점은 아래 분류와 로드맵 §4).
- **die 유지와 암전:** 승리 팝업이 die 끝 모습 뒤에 열리고(3단계), 암전은 버튼 뒤라 처치 모습이 가려지지 않는다. 팝업 덮개·암전 패널 표시 순서는 V15에서 본다.
- **세션 메모리:** Stop·Play 다시 시작이면 판·Level이 처음으로 돌아간다(5단계 전 정상).
- **문서 정합:** [3단계 Feature](../Features/3_BattleResult.md)에는 "4단계 회수용 정산 기록"과 "회수는 4단계" 문구가 당시 결정으로 남아 있다. 회차 1 Feature 정리 때 현재 결정(회수 없음)을 함께 적는다. [3단계 Plan](3_BattleResult.md)은 완료 기록이라 고쳐 쓰지 않는다.
- **MSW 공통:** 새 `.mlua`는 Refresh로 `.codeblock`이 생겨야 등록된다. `.model`·`.ui`는 빌더 전용. UI 컴포넌트는 서버에서 nil. `SpawnByModelId` parent는 맵 엔티티. Play 중 편집·refresh 금지.

## 추적

| ID | 내용 | 다시 볼 조건·시점 |
| --- | --- | --- |
| StageRun-T01 | 회차 1 임시 Stage 내용(탐험 = 카드 없이 전투, 상점 = 준비 중 안내 통과, Q4) | 회차 2(탐험 몫, R14·R15)·회차 3(상점 몫, R20)에서 대체·삭제 |
| StageRun-T02 | 회차 1 임시 HP(매 전투 최대 HP, Q5 절충) | 회차 2 R23에서 남은 HP 유지로 바꾸고 닫는다 |

## 3단계·이전 단계에서 넘어온 것 분류

| ID·항목 | 분류 | 처리 |
| --- | --- | --- |
| BattleResult-T01 "다시 전투" | **포함(회차 1)** | R05 "다음 Stage"·R08 재도전으로 대체, 기존 경로 삭제 |
| BattleResult-T02 restarting 플래그 | **포함(회차 1)** | R08 |
| BattleResult-T03 정지 팝업과 결과 팝업 | 제외(유지) | 4단계에도 전투 중 정지 팝업 경로를 만들지 않는다 |
| BattleResult-T04 부활·`RespawnPosition` | **포함(회차 1)** | R09 |
| BattleResult-T05 첫 W 무반응 | 관찰 유지 | 회차 1 tester가 Run 시작 직후 첫 입력을 기록 |
| BattleResult-T06 Run 결과 화면 UI·Q21 겹침 | **일부 포함(회차 1)** | R07·R10·UI 표. 전체 다듬기는 7단계 |
| BattleResult-T07 HUD 동기화 가드 | 제외(유지) | 레벨 표를 바꾸지 않고, 회수가 없어 Level이 내려가는 경로도 없다 |
| BattleResult-T08 (가) 상대 비우기 짝 | **포함(회차 1)** | 방 전환으로 `CurrentMonster`를 비우는 새 경로마다 `CurrentMonsterDataId` 0 |
| BattleResult-T08 (나)(다)·② | 이후 | 다른 몬스터 초상은 6단계(Q4 (가)), 현지화는 LocaleDataSet 도입 때 |
| BattleResult-T09 상대 정보 적용 기록 | 제외(7단계), 관찰 | 방 전환으로 상대가 자주 바뀌므로 tester가 이름·초상이 비어 남는지 본다. 보이면 결함 후보 |
| 3단계 "4단계로 넘기는 것": runId·전투 id 접두 | **포함(회차 1)** | R01·R04 |
| 같은 곳: 실패 시 그 판 EXP 회수·회수 표시·문구 | **취소(2026-11-29 사용자 Q7)** | 회수하지 않는다. 실패 결과 화면의 "그 판 EXP 유지" 문구(R07)로 바뀜. R08a 기록은 결과 화면 내역·확인용으로만 쓴다 |
| 같은 곳: GameDesign §7.4 "마을명 · Stage n/10" 자리 | **포함(회차 1)** | R10, Q3(GameDesign §7.4에 반영) |
| 3단계 V04 맵 이탈 중 종료(NOT_RUN) | **시점 변경(Q1)** | 4단계에 실제 맵 이탈 경로 없음. 새 시점: 맵이 실제로 둘 이상이 되는 첫 회차(4단계 조건부 회차 4를 열면 그때, 아니면 6단계 이후 마을·맵 구성에서 맵을 늘릴 때). planner 제안: 늦어도 7단계 기초 검증 Plan에서 확인 여부를 사용자가 정한다 |
| CombatFoundation-F03, CombatPause-F01, CombatCore-FU-02 | **시점 변경(Q1)** | 위 V04와 같은 새 시점. 각 원 계획 행과 로드맵 §4에 반영 |
| CombatCore-V12(외부 환경) | **시점 변경(Q2)** | 4단계 회차 1은 소유자 고정이라 실제 다른 사용자 환경 확인이 없다. 조건부 회차 4(인스턴스) 또는 다중 접속 확인 회차. 원 계획 행에 반영 |
| CombatCore-FU-27, CombatPause-F02 | 제외(유지) | 전투 중 팝업 정지 경로를 만들지 않는다 |
| CombatCore-FU-28 취소 뒤 몬스터 표시 | 일부 포함 | 방 전환이 이전 몬스터를 지워 표시 공백이 다음 방에 남지 않는다(V03). 패배 뒤 몬스터 stand는 3단계 그대로 |
| CombatCore-FU-18 스크린샷 상한 | **적용** | 위 스크린샷 상한 |
| CombatFoundation-F04 UI PC·모바일 | 일부 | 새 UI는 PC Maker V11만, 모바일 NOT_RUN |
| CombatCore-FU-06 주황버섯 행 | **6단계 유지(Q4 (가))** | 4단계는 머쉬맘 한 행. 6단계 일반 몬스터 추가 때 `RunMonsterPoolData`에 행을 더하고 몬스터 질문 절차 |
| CombatCore-FU-21 위 버튼 스킬 아이콘 | 제외 | 5단계 |

## 나중 질문 (회차 2·3 이후, 구현 전에 묻기)

| ID | 질문 | 선택지·추천(초안) | 회차 |
| --- | --- | --- | --- |
| L1 | 보물 보상 종류·범위 | (가) 레드 메소(범위 값 필요)·한 판 한정 능력치 강화(종류·양 필요) 중 하나 무작위, 메소(영구)는 5단계 추천 / (나) 레드 메소만 | 2 |
| L2 | 안식처 회복량·조건 | (가) 최대 HP의 비율(값 필요) / (나) 고정량 / (다) 전부 회복. R23(HP 유지)과 함께 정한다 | 2 |
| L3 | 카드 뽑기 규칙 | (가) 세 종류 같은 가중치, 같은 종류 최대 2장만 적용 추천 / (나) 종류별 가중치를 표로 / (다) 전투 최소 1장 보장 같은 추가 규칙(GameDesign에 없음, 새 규칙) | 2 |
| L4 | 방 카드 모양·아이콘 | (가) simplefantasy 부품 + msw-search 아이콘 후보 중 사용자 선택 추천 / (나) 임시 단색 카드 | 2 |
| L5 | NPC 배경·대화 범위 | (가) 회차 2는 NPC 없이 문구만, NPC·대화는 회차 3 또는 6단계 / (나) 회차 2에 리나·마야·밍밍부인 배치와 짧은 대화(MSWPackages `dialog-package` 검토) | 2 |
| L6 | 상점 상품·가격·효과·레드 메소 획득원 | 상품 2~3개(예: HP 물약·공격력 한 판 강화)·가격·효과는 사용자가 정함. 전투 승리에도 레드 메소를 줄지 | 3 |
| L7 | `shop-package` 적용 | (가) README를 먼저 보고 맞으면 적용, 아니면 직접 / (나) 직접 만듦 | 3 |
| L8 | 중간보스 | (가) 6단계까지 머쉬맘 임시(Q4) 추천 / (나) 4단계 회차 3에서 실제 중간보스 추가(몬스터 질문 절차) | 3 |
| L9 | 결과 화면의 메소·아이템 정산 칸 | (가) 4단계는 한 판 한정 요소 소멸 안내만, 메소 정산은 5단계 추천 / (나) 칸만 미리 둠 | 3 |
| L10 | 실패 시 드롭·장비 유지 범위 | GameDesign §8 미정. 4단계에는 드롭·장비가 없어 5단계에서 묻는다 | 5단계 |
| L11 | 회차 4(격리·맵 전환) 열기 | 4단계 안에서 열지, 맵이 늘어나는 단계로 미룰지 | 회차 3 뒤 |
| L12 | 3단계 정산 기록(R08a)의 Before·After 열 정리 | (가) 그대로 둠(결과 화면·디버그) 추천 / (나) 쓰지 않는 열을 줄임(코드 변경) | 필요할 때 |
| L13 | 실패 결과 화면 문구 | 기본안 "그 판에서 얻은 EXP는 유지됩니다". 바꾸려면 V11에서 알려 주면 된다 | 회차 1 V11 |
