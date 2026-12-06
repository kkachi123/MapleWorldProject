# GrowthSave — 임시 작업 기록

- 연결 Plan: [5단계 GrowthSave Plan](../Plans/5_GrowthSave.md)
- 상태·갱신일: 회차 1 재리뷰 WAITING(2026-12-06, 대상 62e9bea). coder가 고칠 결함은 없고, 사용자 직접 확인 V16(실제 마우스로 던전 시작·시작 화면으로, 시작 화면 모습, 메소 유지, 토스트·HP 0/0, 암전 순서 5→6)을 기다린다. 설계 변경(Title 맵 분리)으로 한 번 멈췄다가 사용자 결정(map01 오버레이 시작 화면을 회차 1 임시 진입점으로 유지)으로 재개·완료했다.
- 삭제 조건: 5단계 완료 판정 뒤 필요한 결과는 Features로 옮기고, 미완료 추적은 Plan에 연결한 다음 링크를 정리하고 삭제한다.

## 현재 재개 지점
- 회차 1 개발·QA·재검증·재리뷰가 끝났다(재리뷰 WAITING, 대상 62e9bea). 다음은 사용자 V16 직접 확인이다. 실제 클릭이 되지 않으면 V12-N01을 결함으로 coder에게 돌린다. 확인되면 reviewer가 READY로 닫고, planner가 회차 종료 문서(추적 V06-F01·T01·T02·T15 F02, 3·4단계 Plan 정리, 회차 2 시작 조건)를 정리한다.
- 코드·표·UI·모델은 `maker_build_logs` 오류 0건이다. Maker는 편집 모드이고 coder의 사용은 끝났다.
- Title 맵·맵 이동·맵 선택은 만들지 않았고 맵 이동 준비 코드도 없다(회차 2).

## 역할 간 인계
- 인계일·다음 담당·승인 범위: 2026-12-05 / tester / 5단계 회차 1(R01~R10, BattleResult-T07, StageRun-T15 경고 경로)
- 대상 Plan/요구 ID·변경 파일/버전: 아래 "변경 파일" 참고. 버전 해시는 메인이 coder 커밋 뒤 적는다.
- 이미 확인한 조건: 아래 "실제 검증". 미확인: "미실시".
- 다음 행동: tester가 "tester 안내"의 훅·프로브로 V01~V16을 독립 실행한다.
- Maker 최종 관찰 모드·담당·사용 종료 여부: 편집 모드(map01) / coder / 사용 종료.

## 감독·인계 기록
- (메인 채팅이 채운다)

## 개발 기록

### 회차 1 (2026-12-05, coder)

기준 커밋 6eaa229. map01 SHA-256 시작·Play 전후·종료 모두 `7c573c0e9c0c70ce56bbb64f6a62036eb0d0a5728de95a9fd24d534825f9f278`(불변), map01 Foothold(layer 1) 13개(MapBuilder 읽기 전용). `skills-lock.json`은 범위 밖 기존 변경이다. 범위 밖 Maker 재저장 파일은 없었다.

#### 변경 파일

| 구분 | 파일 | 상태 |
| --- | --- | --- |
| 신규 mlua | `RootDesk/MyDesk/Player/GrowthSaveConfig.mlua` | 완료 |
| 신규 mlua | `RootDesk/MyDesk/Player/PlayerProfileComponent.mlua` | 완료 |
| 신규 mlua | `RootDesk/MyDesk/Player/PlayerSaveManager.mlua` | 완료 |
| 신규 mlua | `RootDesk/MyDesk/Catalog/GrowthRuleCatalog.mlua` | 완료 |
| 신규 mlua | `RootDesk/MyDesk/UI/StartScreenController.mlua` | 완료 |
| Maker 생성 | 위 5개의 `.codeblock` | 완료 |
| 신규 표 | `RootDesk/MyDesk/DataSet/GrowthRuleData.csv`·`.userdataset` | 완료 |
| 변경 표 | `PlayerLevelData.csv`(SkillPointGain 열), `TreasureRewardData.csv`(henesys-mesoperm 행) | 완료 |
| 변경 mlua | `Catalog/PlayerLevelCatalog`, `Catalog/RunCatalog`, `Player/PlayerLevelComponent`, `UI/LevelExpHudController`, `Managers/RunManager`, `UI/RunScreenController` | 완료 |
| 신규 UI | `ui/StartGroup.ui`(GroupOrder 5) | 완료 |
| 변경 UI | `ui/RunGroup.ui`(BtnRetry → BtnHome "시작 화면으로", BlankMeso → MesoText "이번 판 메소 +n"), `ui/TransitionGroup.ui`(GroupOrder 5 → 6) | 완료 |
| 변경 모델 | `Global/DefaultPlayer.model`(script.PlayerProfileComponent·script.PlayerSaveManager 추가, ModelBuilder) | 완료 |
| 문서 | 이 파일, `Features/4_StageRun.md`(회차 1로 바뀐 동작 계약만) | 완료 |

- GroupOrder 변경 이유: CombatScreen(1)이 StartGroup(1) 위에 그려졌다(GroupOrder는 GroupType과 무관하게 전역 비교로 보임). Popup 2·Toast 3·Run 4는 그대로 두고 StartGroup 5·TransitionGroup 6으로 올려 암전 덮개가 계속 맨 위다. 기존 `TransitionGroup.ui` 한 값 변경이다(사용자 결정 필요 사항으로 보고).
- 후속 회차를 위해 저장 키 문자열만 `GrowthSaveConfig`에 미리 둔 것은 Plan의 6키 구조(Q7)를 따른 것이다. 회차 1은 Profile·Progress만 쓴다.

#### 요구별 구현 위치

| 요구 | 구현 위치 |
| --- | --- |
| R01 불러오기·`IsLoadSuccess` 게이트 | `PlayerSaveManager.BeginLoad/LoadOnce/FetchKeys`(BatchGetAndWait 1회, 모든 페이지), `PlayerProfileComponent.PostOnLoadedDataFromDB`(새 플레이어는 StartMeso·Lv1·EXP0·SP0, 더럽히지 않음), 판 시작 거부는 `RunManager.RequestStartRun`의 load 사유. Maker는 없는 키도 값 nil 항목으로 돌려주므로 nil·빈 값을 새 플레이어로 본다 |
| R02 저장 구조·시점 | `PlayerProfileComponent.SaveToDB/OnSavedToDB`(키별 더티·세대, 성공한 키·같은 세대만 clear), `PlayerSaveManager.SaveToDB/OnSaveResult`(바뀐 키만 BatchSet, 이탈은 AndWait·그 밖은 Async), 시점: `RunManager.EndRun`의 `RequestSave("runEnd")`, `StartAutoSave`(`SetTimerRepeat`, `GrowthRuleData.AutoSaveSec`), `HandleUserLeaveEvent`. `OnUpdate`·`OnEndPlay`에서 저장소 호출 없음 |
| R03 Level·EXP 저장·HUD | `PlayerLevelComponent`(`Ready`·`EnsureInit`·`ApplyLoaded` 클램프, `Settle`이 변경 때 `MarkProfileDirty`), `LevelExpHudController`는 `Ready` 전에는 그리지 않음(BattleResult-T07), Profile 키 JSON `{v, level, exp, meso, spOwned, spUsed}` |
| R04 영구 메소 | `PlayerProfileComponent.AddMeso`, 전투 승리 지급 `RunManager.OnBattleEnded`(`GrowthRuleCatalog:GetBattleMeso`, 전투 id당 1회), 보물 `RunManager.ApplyTreasure`의 MESO 분기(`RunCatalog.ValidateTreasure`가 MESO 허용), 결과 값 `RunManager.ResultMeso`(`@Sync`) → `RunScreenController`의 "이번 판 메소 +n" |
| R05 SP | `PlayerLevelCatalog.GetSkillPointGain`, `PlayerLevelComponent.Settle`이 도달한 각 레벨 값을 더해 `PlayerProfileComponent.AddSkillPoints`, 레벨은 능력치를 올리지 않음 |
| R06 진행 기록 | `PlayerProfileComponent.RecordRun`(마을 id별 최고 도달 Stage id·성공 횟수·마지막 결과, 비교는 표 StageNo, `RunCatalog.GetStageById`), `RunManager.EndRun`에서 한 번 호출, 중단(`AbortRun`)은 기록하지 않음. Progress 키 JSON `{v, villages={[villageId]={bestStageId, clearCount, lastResult}}}` |
| R07 시작 화면(임시) | `UI/StartScreenController`(보임 = `RunPhase` IDLE, 불러오기 상태·메소·레벨 표시, "던전 시작" 요청 번호, 입력 차단 `"startscreen"`, 잠긴 3칸은 요청 없음) + `ui/StartGroup.ui`, 서버 `RunManager.RequestStartRun`·`RequestReturnToStart`(`PrepareHome`·`FinishHome`)·자동 시작 제거, 결과 버튼 `RunScreenController.OnClickHome`. `AbortRun`은 쓰러진 소유자를 부활시켜 시작 화면에 쓰러진 채 서지 않게 함 |
| R08 요청 확인 | `RequestStartRun`: 요청자(`senderUserId`)·맵·`IsLoadSuccess`·`RunPhase` IDLE·처리 중(`busy`)·요청 번호 증가·표·자격 확인 후 한 번만 처리, 사유별 거부 로그. `RequestReturnToStart`: 소유자·runId·RESULT 단계 확인 |
| R09 실패 처리 | 로드: `BeginLoad`의 1회 재시도 → `FinishFailed`(FAILED, 저장 금지, 시작 화면 안내·시작 잠금). 저장: 실패한 키는 더러운 채 남아 다음 저장에서 재전송, 안내는 실패 한 번에 한 번(`failNotified`), 1000005는 경고 로그. 표 오류는 FAILED("table") |
| R10 표 | `GrowthRuleCatalog`(StartMeso·전투 메소 3종은 0 이상 정수, AutoSaveSec 30 이상, SaveSchemaVersion 양의 정수, id 중복·빈 칸은 경고 1회 뒤 기능 거부), `PlayerLevelCatalog`(SkillPointGain 필수 열, 빈 칸 0, 잘못된 값 경고 1회 뒤 거부), `RunCatalog.ValidateTreasure`(MESO) |

#### 실제 검증(Maker PC, Play 5회 모두 Stop 완료, 스크린샷 3/3 사용)

스크린샷(<Maker 스크린샷 폴더>/): `maker_play_20261205_180012_752.png`(시작 화면, GroupOrder 수정 전), `maker_play_20261205_180244_387.png`(결과 화면), `maker_play_20261205_180258_693.png`(시작 화면, 수정 뒤). 이후 확인은 로그와 프로브만 썼다.

- 새로고침 뒤 `maker_build_logs` 오류 0건(Info만, 비어 있는 타입 안내).
- 빈 저장 시작(R01): `GrowthRuleData ready startMeso=0 battleMeso=10/30/60 autoSaveSec=300 schema=1`, `Profile loaded fromSave=false meso=0 sp=0/0 level=1/0`, `Save load ok state=READY keys=Profile,Progress`. 시작 화면 LOADING → READY(Lv.1·메소 0), 자동 시작 없음, 전투 입력 차단 `startscreen`.
- 한 판 흐름(R07): 시작 요청 수락 → 카드 → 전투 승리(머쉬맘) → 메소 +10·Lv2(EXP 20/150)·SP +1(`spGain=1 spOwned=1`) → 결과 화면("이번 판 메소 +10", "시작 화면으로") → 홈 전환(`Run home prepared/finished`, 암전 후 IDLE) → 시작 화면 복귀(Lv.2·메소 10). 승리는 몬스터에 `ApplyDamage(99999)`, 판 종료는 `EndRun("FAILURE","probe-defeat")` 프로브다(자연 전투·클릭 아님).
- 저장(R02): 판 종료 `trigger=runEnd mode=Async keys=Profile,Progress` → `code=0 ok keys=2 dirtyAfter=none`. 저장소 값 Profile `{"meso":10,"spOwned":1,"exp":20,"level":2,"spUsed":0,"v":1}`, Progress `henesys-01`/clear 0/FAIL.
- 지속성(R03): Stop → Play 뒤 `Profile loaded fromSave=true meso=10 sp=1/0 level=2/20 progress=henesys:henesys-01/0/FAIL`, 재시작 뒤 첫 `LevelExpHud draw`가 `level=2 exp=20`(기본값 1/0이 아님).
- 불러오기 실패(R09): `TestLoadFailCount=2` + `ReloadForTest()` → 시도 1 실패 → 재시도 → `FAILED reason=load saveBlocked=true`, 시작 화면 FAILED 표시, 직접 `RequestStartRun(99)`은 `rejected reason=load`, 이 상태에서 Stop의 `UserLeaveEvent`는 `Save refused reason=notLoaded`(덮어쓰기 0).
- 저장 실패(R09·R02, Play 4): ① `TestSaveMode="FAIL"`, `TestSaveFailCount=2`로 더러운 Profile을 두 번 저장 → 둘 다 `code=1000004 FAILED dirtyAfter=Profile`(변경 유지), `notified=false` 뒤 `notified=true`(안내는 한 번만 나감). ② 다음 저장 `probeResend` → `Save call keys=Profile` → `code=0 ok dirtyAfter=none`(재전송 확인). ③ `TestSaveMode="PARTIAL"`로 Profile·Progress 둘 다 더러운 상태 저장 → `code=1000006 FAILED succeeded=1 dirtyAfter=Progress`(성공한 키만 clear) → 다음 저장에서 `keys=Progress`만 나가 `code=0`.
- 5분 주기(R02): Play 직후 타이머 생성 확인(`timerId=2`, 주기는 표 값 `AutoSaveSec=300` 그대로). 타이머가 부르는 `SaveToDB(false,"auto")`를 프로브로 직접 호출 → `trigger=auto mode=Async keys=Progress` → `code=0`. 5분 자연 발화는 기다리지 않았다.
- 이탈 저장(R02): 더러운 Profile(meso 10으로 되돌림)을 둔 채 Stop → `Save call trigger=leave mode=AndWait keys=Profile`. 이어서 Play 5에서 저장소 Profile `meso:10`(시험 중 값 20이 아님)을 확인했다. 이탈 AndWait의 결과 로그는 남지 않았고(종료 중) 재Play 값으로 확인했다.
- 저장소 확인(Play 5): Profile `{"spUsed":0,"exp":20,"v":1,"level":2,"spOwned":1,"meso":10}`, Progress `{"v":1,"villages":{"henesys":{"clearCount":0,"bestStageId":"henesys-01","lastResult":"FAIL"}}}`, Gear·Items·Skills·Loadout은 nil(값 없음).

#### 미실시(통과로 세지 않음)
- R10 표 오류의 파일 바이트 시험(열 누락·잘못된 값·id 중복·AutoSaveSec 30 미만)과 StageRun-T15 경고 경로: 코드만 작성, tester가 바이트로 확인한다(V13·V14).
- R08 중복·연타: 같은 요청 번호 재전송·`busy` 중 요청·판 중 요청·다른 사용자 위조 시험은 하지 않았다(거부 로그는 load 사유 하나만 확인).
- 실제 마우스 클릭(던전 시작·시작 화면으로)·모바일: 클라이언트 핸들러를 프로브로 불렀다.
- 보물 MESO 줄 실제 당첨과 대화창 "메소 +n (보유 m)", 중간보스·최종보스 메소(30·60), 다단 레벨업·최고 레벨 SP, 성공(SUCCESS) 판의 `clearCount`·최고 Stage 갱신, 자연 패배: 하지 않았다.
- 저장 실패 안내의 화면 표시(토스트 글자): 호출 직전 `notified` 플래그와 로그만 확인했다.
- 5분 타이머 자연 발화, 실제 접속 종료(UserLeave는 Maker Stop 경로만), 세대 경합(직렬화 뒤 값 변경 + 지연 저장 성공), 배포 환경 동작.
- 시작 화면 Dim 반투명은 화면에서 눈에 띄지 않았다(RunGroup의 기존 Dim과 같은 설정). 판단은 사용자 V16.

#### tester 안내
- 저장 키 실제 이름: `Profile`, `Progress`(회차 1 사용). `Gear`·`Items`·`Skills`·`Loadout`은 `GrowthSaveConfig`에 문자열로만 있고 쓰지 않는다. 컨테이너는 `_DataStorageService:GetUserDataStorage(PlayerComponent.UserId)`다(userId 17자리, ProfileCode와 다름). 문서에는 `{userId}`로 적는다.
- 시험 훅(Maker Play에서만 동작, 배포 동작에는 영향 없음, 런타임 값이라 Stop하면 초기화): server_main에서 `_GrowthSaveConfig.TestLoadFailCount = N` 뒤 `save:ReloadForTest()`(save = 플레이어의 `script.PlayerSaveManager`), `_GrowthSaveConfig.TestSaveFailCount = N`과 `TestSaveMode = "FAIL"` 또는 `"PARTIAL"`(FAIL = 저장 호출 없이 1000004, PARTIAL = 첫 키(Profile)만 저장하고 1000006).
- 프로브(플레이어 엔티티는 `/maps/map01`의 `Children` 중 `PlayerComponent`가 있는 것): 시작 `_StartScreenController:OnClickStart()`(client), 홈 `_RunScreenController:OnClickHome()`(client), 카드 `_RunScreenController:GetRun():RequestSelectRoom(stageNo, index)`(client), 몬스터 처치 `MonsterHealthComponent:ApplyDamage(99999)`(server_main), 판 종료 `MonsterManager` 엔티티의 `script.RunManager:EndRun("FAILURE","probe")`, 메소·진행 `profile:AddMeso(n,"probe")`·`profile:RecordRun("henesys","henesys-01",1,"FAILURE")`, 직접 저장 `save:RequestSave("probe")`·`save:SaveToDB(false,"auto")`, 저장소 읽기 `ds:BatchGetAndWait({"Profile","Progress"})` 뒤 `pages:GetCurrentPageDatas()`(`.KeyInfo.Key`, `.Value`; 없는 키는 Value nil). `[VRF]` 로그는 `maker_console_logs`의 `search`로 좁혀 읽는다(전체는 매우 길다).
- 저장소에 남은 시험값(시험 사용자 `{userId}`의 5단계 키): Profile `meso 10, spOwned 1, spUsed 0, level 2, exp 20, v 1`, Progress `henesys: bestStageId henesys-01, clearCount 0, lastResult FAIL, v 1`, 나머지 4키 비어 있음. tester는 시험 전에 이 값을 기록하고 Q10 방법(시험 사용자의 5단계 키만 프로브로 지움)으로 빈 저장 시험을 한 뒤 복원한다. 빈 저장에서 시작한 첫 Play는 위 "빈 저장 시작" 로그와 같아야 한다.
- 스크린샷: coder 3/3 사용(tester 4). 위 시작 화면 2장·결과 화면 1장.

#### 실패·폐기한 시도
- 첫 Play에서 시작 화면 아래로 CombatScreen 방향 버튼이 비쳐 보였다 → GroupOrder 조정(위).
- `PlayerSaveManager.OnSaveResult`의 `successKeys` 매개변수 형식 진단 오류 → 매개변수 형식을 `any`로 바꿔 해결.
- 첫 저장소 probe가 요약을 못 찍었던 이유는 없는 키가 항목은 있고 값 nil로 오기 때문이었다(코드에서 nil·빈 값을 새 플레이어로 처리).
- 작업용 임시 스크립트(`.builder-work`)는 삭제했다.

### CHANGES_REQUIRED 수정(R01-F01) (2026-12-05, coder)

대상 버전 0b980f8(회차 1 coder 커밋). 같은 승인 범위에서 결함 1건만 고쳤다.

- 결함: `PlayerProfileComponent.OnBeginPlay`가 조건 없이 Meso·SkillPointOwned·SkillPointUsed와 더티 플래그를 초기화했다. `PostOnLoadedDataFromDB`가 먼저 끝나면 불러온 값이 지워지고 다음 저장 때 영구히 사라질 수 있다(Maker는 모델 순서 덕에 재현되지 않았다).
- 수정(`RootDesk/MyDesk/Player/PlayerProfileComponent.mlua` 한 파일):
  - `EnsureInit()` 추가: `_T.profileInited`로 한 번만 Meso·SP를 0, 더티 플래그를 false, `_T.progress`를 `{}`로 만든다. `PlayerLevelComponent.EnsureInit`과 같은 방식이다.
  - `OnBeginPlay`는 `EnsureInit()`만 부른다(불러온 값을 덮지 않는다).
  - 먼저 오는 쪽이 초기화하도록 `PostOnLoadedDataFromDB`, `AddMeso`, `AddSkillPoints`, `RecordRun`, `SaveToDB`의 시작에서도 `EnsureInit()`을 부른다. 새 플레이어 값은 이전과 같다(StartMeso는 `PostOnLoadedDataFromDB`가 적용).
  - `_T.progress`도 같은 위험(OnBeginPlay가 먼저 만들거나, 나중에 와도 덮지 않음)이라 같은 가드로 막았다. 진행 기록의 읽기·쓰기·저장 형식과 다른 동작은 바꾸지 않았다.
- 검증(Maker, Play 2회, 모두 Stop, 스크린샷 없음):
  - `maker_refresh_workspace` 뒤 `maker_build_logs`: Info 137건, Error·Warning 0건.
  - Play 1: 시작 값은 저장소 값과 같다(`Profile loaded fromSave=true meso=10 sp=1/0 level=2/20 progress=henesys:henesys-01/0/FAIL`). READY 뒤 프로브로 `OnBeginPlay()`·`EnsureInit()`·`OnBeginPlay()`를 다시 불렀고, 전후 모두 meso=10, sp=1/0, 진행 기록 `henesys:henesys-01/0/FAIL`, 더티 false/false로 같았다.
  - Stop → Play 2: 다시 READY(`Save load ok state=READY`), meso=10, sp=1/0, 진행 기록 같음. 저장소 읽기: Profile `{spUsed 0, exp 20, v 1, level 2, spOwned 1, meso 10}`, Progress `{v 1, villages.henesys: clearCount 0, bestStageId henesys-01, lastResult FAIL}`, Gear·Items·Skills·Loadout은 nil.
  - 순서 뒤집힘(PostOnLoaded가 OnBeginPlay보다 먼저)은 Maker에서 직접 만들 수 없어 코드 경로로만 확인했다(PostOnLoaded가 `EnsureInit()`을 먼저 부르므로 이후 OnBeginPlay는 덮지 않는다). 순서를 바꿔 본 실행 시험은 하지 않았다.
- 저장소 잔여값: 시험 중 값을 바꾸지 않았다. tester 기록값과 같다(위 Play 2 저장소 읽기). 되돌릴 것 없음.
- map01 SHA-256: 시작·Play 전후·종료 모두 `7c573c0e9c0c70ce56bbb64f6a62036eb0d0a5728de95a9fd24d534825f9f278`(불변). 범위 밖 Maker 재저장 파일은 없었다. Maker 최종 모드는 편집 모드(map01), coder의 사용은 끝났다.
- 프로브 메모: `ds:BatchGetAndWait`는 `code, pages` 두 값을 돌려준다(`local code, pages = ...`).

## QA 기록

**tester(msw-tester 서브 에이전트, 2026-12-05).** 대상 버전: `[code]` 0b980f8fb5096f8a41857e34ceeee34cba9941ea, 트리 053124e163fb214e0a9d22d267558001815edb25. 시험 전·후·모든 Stop 뒤 `git status --porcelain`은 `skills-lock.json`뿐(범위 밖), `map/map01.map` SHA-256 7c573c0e9c0c70ce56bbb64f6a62036eb0d0a5728de95a9fd24d534825f9f278 변동 없음. 맵 map01(TileMapMode 0), Maker는 시험 뒤 편집 모드로 인계했다. 제품 파일은 고치지 않았다(V13 임시 변경만, 원 바이트 복원·SHA 일치). 시험 값(판정 함수·프로브·시험 훅)은 Play 안에서만 썼고 Stop으로 사라졌다. 사용자 ID는 `{userId}`로 쓴다.

**방법과 한계.** 서버 값·로그는 `maker_execute_script`(server_main·client)와 `[TST]`·`[VRF]` 로그로 확인했다. 실제 마우스는 시작 화면 "던전 시작"에서 2번 정상 동작했다(로그 스택에 MakerScript 없음). 그 뒤 같은 도구의 마우스 입력이 UI에 전혀 전달되지 않았다(아래 V12 참고, 이미 되던 시작 버튼도 안 눌림 → 제품이 아닌 입력 도구·환경 상태로 판단). 이 때문에 마우스가 필요한 항목은 로직 경로(`_RunScreenController:OnClickHome()` 등 클라이언트 호출)로 대신했고 그 부분은 아래에 따로 적었다. "실제 방어·패링 전투"는 하지 않았다(전투는 프로브로 몬스터를 처치).

| ID | 판정 | 근거·재현 요약 |
| --- | --- | --- |
| GrowthSave-V01 새 플레이어 | PASS | 시험 사용자의 5단계 키(Profile·Progress)를 기록 후 프로브로 삭제 → Play. Lv1·EXP0·메소0·SP0·진행 없음으로 시작, 로드 `BatchGet` 1회, 시작 화면 "Lv. 1 / 0 / 던전 시작". 저장은 판 종료·5분 주기·이탈에서만 나감(주기 저장은 300초 때 "dirty=none" 건너뜀 로그). 스크린샷 `<Maker 스크린샷 폴더>/maker_play_20261205_182405_115.png` |
| GrowthSave-V02 재접속 유지 | PASS | 판 4개(SUCCESS 2·FAILURE·중단)와 레벨업을 거친 뒤 Lv5/EXP0·메소262·SP 4/0·진행 `henesys-10/2/SUCCESS`. 저장 문자열 덤프가 서버 메모리와 같았고 Stop → Play 뒤에도 같음. 시작 화면 첫 표시가 처음부터 level=5 meso=262(HUD 첫 화면 일치, BattleResult-T07 해당 경로). 성공 결과 화면 스크린샷 `maker_play_20261205_182556_927.png` |
| GrowthSave-V03 임시 요소 비저장 | PASS(부분 주의) | 판 중(보물 "최대 HP +10" 강화 보유, 상점 방패 구매 상태는 별도 Play) Stop → Play: 판 없음(IDLE)·레드 메소 0·최대 HP 100·runId 빈 값. 저장 문자열은 Profile `{v,level,exp,meso,spOwned,spUsed}`와 Progress `{v,villages}`뿐이라 임시 값이 들어갈 자리가 없다. 레드 메소가 0 아닌 채 Stop한 시험은 따로 하지 않음 |
| GrowthSave-V04 메소 지급 | PASS(부분) | 일반 승리 10 · 중간보스 30 · 최종보스 60(한 판 runMeso 100 = 표 합, 메소 총합 162→262). 보물 MESO 행 +15·+17(10~20). 얻는 즉시 보유 메소 증가(보물 방에서 117→132 즉시). 실패(프로브 EndRun)·중단(AbortRun) 뒤에도 이미 얻은 메소 유지(132 유지, 162 유지), 중단은 진행 기록을 바꾸지 않음. 결과 "이번 판 메소 +n" 일치(+117 성공 결과 스크린샷, +0 실패 결과). 보물 분포 판정 함수 3000회 × 2 Play: RED_MESO 1813·1770 / MESO 598·621 / HIT_COUNT 295·322 / MAX_HP 294·287(6:2:1:1), MESO 값 10~20 균등. NOT_RUN: 결과 "다시 열기" 중복 지급(그 흐름은 이 회차에 없음), 실제 방어 패배(프로브 EndRun으로 대체), 3번째 새 Play 분포(2 Play만) |
| GrowthSave-V05 SP 지급 | PASS | Lv1→3 SP 2, Lv3→5 한 번에 SP +2(표 합 4 = 1~5레벨 합), 최고 레벨 Lv5에서 EXP 더해도 SP·EXP 변동 0, 같은 전투 id 재정산 무시. 최대 HP 100 전후 같음 |
| GrowthSave-V06 중복·위조 | PARTIAL | 프로브: seq 0·-5 → `reason=duplicate`, 정상 seq 7 한 번만 수락 후 같은 7·8 → `reason=phase`, RESULT 중 → `reason=phase`, 로드 FAILED 중 → `reason=load`. NOT_RUN: 실제 마우스 연타(마우스 도구 중단), 처리 중(busy)·`sender` 위조(다른 사용자 없음) |
| GrowthSave-V07 저장 실패 | PASS | `TestSaveMode=FAIL`: 1·2번째 실패 모두 code 1000004, 변경 유실 0(dirty=Profile 유지), 안내는 연속 실패 중 1회(`notified` 전후), 다음 저장에서 재전송 성공(seq3). `PARTIAL`: 첫 키만 저장, 실패 키 Progress가 dirty로 남고 다음 저장이 그 키만 재전송. 안내 토스트는 시작 화면 위에 실제로 보임(스크린샷 `maker_play_20261205_183609_595.png`, 화면 위쪽 중앙). 사실만: ToastGroup 순서 3이 StartGroup 5 아래라 시작 화면의 어두운 막 아래에 깔려 흐리게 보인다(가려지지는 않음) |
| GrowthSave-V08 로드 실패 | PASS | 두 번 실패(`TestLoadFailCount=2`): 재시도 1회 후 FAILED, 경고 1회, 시작 화면 "저장 데이터를 불러오지 못했습니다…", `Save refused reason=notLoaded`(저장 호출 0), 시작 요청 `reason=load`, 이후 Play에서 저장 값이 그대로(빈 값 덮어쓰기 0). 첫 번째만 실패(`=1`): 재시도로 READY, 값 정상(Lv5·262 유지) |
| GrowthSave-V09 키 구성 | PASS | 저장 문자열은 `henesys`·`henesys-10` id만, 순번·개수 키 없음, 키는 Profile·Progress만(Gear·Items·Skills·Loadout 없음). `RunStageData.csv` 데이터 행을 역순으로 바꿔도(원 바이트 복원) 기존 진행 `henesys-10/2/SUCCESS`·Lv5·메소 262를 그대로 읽고 10 Stage도 id별로 정상 |
| GrowthSave-V10 호출 빈도 | PASS | 소스 Grep: 저장소 호출은 `PlayerSaveManager`의 `BatchGetAndWait`(로드 1회)·`BatchSetAsync/AndWait`뿐, `OnUpdate` 없음, `OnEndPlay`는 타이머 정리만, 주기 타이머 300초. 한 판 저장 호출 = 판 종료 `trigger=runEnd` 1회(판마다 확인), 중단(Abort)은 저장 호출 없이 다음 저장 때까지 dirty 유지(관찰) |
| GrowthSave-V11b 이탈 저장 | PASS | Maker Stop에서 `UserLeaveEvent`가 온다(여러 Play에서 확인). dirty Profile(meso=10)을 만든 뒤 Stop → `trigger=leave mode=AndWait keys=Profile` 저장 → 다음 Play에서 meso=10 로드. dirty 없으면 "Save skipped reason=leave" |
| GrowthSave-V12 시작 화면 흐름 | PARTIAL | 로직 경로로 시작 화면 → 던전 시작 → 성공·실패 → 결과 → 시작 화면으로 → 다시 던전 시작 모두 끊김 없음, 새 판마다 새 runId(`-2` 등)·HP 100/100·레드 메소 0·방패(받는 피해 비율) 1로 초기화. 실제 마우스: 시작 화면 "던전 시작" 2회 성공. **"시작 화면으로" 실제 클릭은 NOT_RUN**(마우스 도구가 UI에 전달되지 않는 상태, 같은 상태에서 시작 버튼도 안 눌림이라 제품 결함으로 단정하지 않음, 아래 NEEDS_DECISION). "준비 중" 버튼 3개는 컨트롤러가 클릭 핸들러를 연결하지 않음(소스 확인), 마우스 시험은 NOT_RUN. 쓰러진 채 시작 화면(시작 화면 중 전투 입력 차단 포함)은 시험하지 않음 |
| GrowthSave-V13 표 오류 | PASS | 7개 표를 파일 바이트로 망가뜨리고 Refresh → Play, 경고 1회·그 기능 거부, 복원 뒤 SHA-256 일치(CSV·userdataset 모두): `GrowthRuleData`(AutoSaveSec 10) → 로드 FAILED reason=table·시작 거부, `PlayerLevelData`(SkillPointGain 문자) → 경고·레벨 표 거부, `TreasureRewardData`(알 수 없는 RewardType) → 경고·`RollTreasure` nil, `RoomCardData`(열 누락) → 경고·`reason=table` 시작 거부, `RestData`(알 수 없는 HealType)·`ShopItemData`(BuyLimit -1)·`RunRuleData`(MaxHitSpanSec 문자) → 각각 경고 1회·RunCatalog 거부·시작 거부. RunCatalog는 첫 오류에서 멈추므로 RunCatalog 표 4개는 따로 시험했다. 복원 뒤 `git status`는 `skills-lock.json`뿐 |
| GrowthSave-V14 회귀 | PARTIAL | PASS: 상점 방패 2개 곱하기(0.75 → 0.5625, 60씩 차감, 같은 seq 재전송 `reason=duplicate`), TransitionGroup(순서 6)이 RunGroup(4)·StartGroup(5)보다 위에서 방 전환 중 켜짐(맨 위 유지), 정산 전투 id당 1회·패배 EXP 0·중복 VICTORY 무시, 결과 화면 구성. NOT_RUN: 4단계 F01(알림 재표시)·F02(저스트 뒤 복귀 중 적중)·×2.2·가드 40%(실제 전투 입력 필요, 이 커밋은 전투 파일을 바꾸지 않음) |
| GrowthSave-V15 빌드·로그 | PASS | `maker_build_logs` 오류 0. 콘솔의 `LEA-`는 모두 tester 프로브(MakerScript 라인)에서 난 것(LEA-2002·2011·3051 타이머 누수는 프로브 타이머) |
| GrowthSave-V16 사용자 직접 확인 | 자료 제공 | 스크린샷 4장(아래), 실제 마우스 "시작 화면으로"는 사용자 확인 필요 |

**저장소 복원(Q10).** 시작 시 기록한 Profile `{"spUsed":0,"exp":20,"v":1,"level":2,"spOwned":1,"meso":10}`, Progress `{"v":1,"villages":{"henesys":{"clearCount":0,"bestStageId":"henesys-01","lastResult":"FAIL"}}}`, Gear·Items·Skills·Loadout 없음. 시험 뒤 프로브로 같은 문자열을 되돌리고(메모리도 다시 불러 dirty 0) Stop → Play에서 다시 읽어 문자열 일치·나머지 키 없음을 확인했다.

**NEEDS_DECISION·관찰(결함 확정 아님).**
- GrowthSave-V12-N01(확인 필요): 결과 화면 "시작 화면으로"를 실제 마우스로 누르는 시험을 못 했다. 앞서 시험 중 그 버튼 영역에 클릭이 전달되지 않았고(ScreenTouch만 도착, UI 터치·ButtonClickEvent 없음), 뒤에는 시작 화면 버튼도 안 눌렸다. 버튼 위에 막는 UI(활성 그룹·RaycastTarget 형제)는 없었다(UI 그룹 순서·Enable·자식 목록 확인). 같은 입력 도구가 한동안 시작 버튼은 정상으로 눌렀으므로 입력 도구·환경 상태로 보지만 단정하지 못한다. V16에서 사용자가 실제 마우스로 눌러 보면 확정된다.
- GrowthSave-V06-F01(low, 관찰): `RequestStartRun`의 중복 방지가 기억한 마지막 seq(RunManager `_T.startSeq`)보다 작거나 같은 값을 거부한다. 위조로 큰 seq(예 7)를 한 번 보내면 정상 클라이언트의 seq 1이 `reason=duplicate`로 거부되어 맵을 다시 열 때까지 시작 버튼이 안 먹는다. 정상 UI로는 일어나지 않고 위조한 본인만 막힌다(출시 최대 인원 1명).
- 관찰: 시작 화면 동안 위쪽 몬스터 HP 막대가 "0 / 0"으로 보인다(스크린샷). 중단(Abort)은 저장을 부르지 않아 얻은 메소가 다음 저장 시점까지 dirty로 남는다(Plan 저장 시점과 같음, 비정상 종료 때 유실 가능).

**V16 사용자 확인 자료**(스크린샷 폴더 `<Maker 스크린샷 폴더>/`): `maker_play_20261205_182405_115.png`(빈 저장소 시작 화면: Lv.1·메소 아이콘+0·"던전 시작"·대장간/스킬 강화/프로필 "준비 중" 잠금), `maker_play_20261205_182556_927.png`(성공 결과: "이번 판 메소 +117"·"시작 화면으로"), `maker_play_20261205_183106_602.png`(실패 결과 "이번 판 메소 +0"), `maker_play_20261205_183609_595.png`(저장 실패 안내 토스트가 시작 화면 위쪽에 흐리게 보임). 사용자가 볼 것: 메소 아이콘·문구가 레드 메소와 구분되는지, 결과 화면 버튼을 실제 마우스로 눌러 시작 화면으로 돌아가는지, 안내 토스트가 흐려도 읽히는지, 판 뒤 메소 증가와 Stop → Play 뒤 유지.

### 재검증(62e9bea) (2026-12-06, tester)

대상 버전: `[code]` 62e9beaa47e2e5d16f4f08d48bb99f355e9724c5, 트리 67551cd25c2bf0259a14d18435b7f148155b000c. 부모(0b980f8) 대비 바뀐 제품 파일은 `RootDesk/MyDesk/Player/PlayerProfileComponent.mlua` 하나(`EnsureInit()` 추가, R01-F01 수정). 시험 뒤 작업 트리는 `git status --porcelain`이 `.pipeline/20261205-stage5-r1/run.md`(메인 채팅 변경)·이 WorkRecord(QA 기록)·`skills-lock.json`뿐이고, `map/map01.map` SHA-256 7c573c0e9c0c70ce56bbb64f6a62036eb0d0a5728de95a9fd24d534825f9f278은 시험 전·Stop 뒤·종료 모두 같다. 제품 파일은 고치지 않았다. Maker는 편집 모드(map01)로 인계했다.

**0단계: 작업 트리 변경 사실 확인.** 사용량 한도로 재검증이 끊긴 뒤 작업 트리가 62e9bea와 달라져 있었다(map01.map에 `ResultMeso` 한 줄 추가, `GrowthRuleData.userdataset` 줄 끝 LF→CRLF, ui 파일 5개의 GroupOrder 교환(StartGroup 5→4, RunGroup 4→5)과 displayOrder 재번호). 이 변경은 내가 만든 것이 아니다. 나는 제품 파일을 편집하지 않았고(QA 기록만 썼다) GroupOrder 시험도 하지 않았다. 변경 시각은 2026-12-05 19:05:40(로컬)에 Maker가 파일을 한꺼번에 다시 저장한 것과 맞는다. 첫 시험 때 런타임이 StartGroup 4·RunGroup 5로 보인 것도 Maker 메모리 상태가 파일(StartGroup 5·RunGroup 4)과 달랐기 때문이며, 그 재저장으로 파일이 런타임 값에 맞춰졌다. `git checkout 62e9bea -- ui map RootDesk/MyDesk/DataSet`와 `maker_refresh_workspace`로 커밋 값으로 되돌렸고 `git status`·map01 SHA-256으로 확인했다(시험은 되돌린 뒤 값으로 진행). 이후 Maker가 다시 파일을 저장하지 않았다.

| 항목 | 판정 | 근거·재현 요약 |
| --- | --- | --- |
| R01-F01 불러온 값 덮어쓰기 방지 | PASS | READY 뒤 프로브로 `OnBeginPlay`·`EnsureInit`을 반복 호출해도 meso·SP·진행 기록·더티 플래그가 같다. 메소·SP를 바꿔 저장(meso 15·SP 2/0·진행 `henesys-03/0/FAIL`)한 뒤 Stop → Play에서도 같은 값으로 시작했고 불러온 직후 더티 없음. 시작 순서를 뒤집은 실행 시험은 Maker에서 만들 수 없어 하지 않았다(코드 경로는 coder 기록과 같음) |
| V01 빈 저장소(Q10 방식) | PASS | 기록(Profile meso 15·SP 2, Progress henesys-03) → 프로브로 Profile·Progress 삭제(읽기 nil 확인) → Stop → Play: `Profile loaded fromSave=false meso=0 sp=0/0 level=1/0 progress=`, `Save load ok state=READY keys=Profile,Progress`, 메모리 Lv1·EXP0·메소0·SP 0/0·더티 없음, 저장소는 부팅 뒤에도 비어 있음(첫 저장은 저장 시점에서만) |
| V02 유지 | PASS(부분) | R01-F01 시험의 Stop → Play 유지로 확인(meso·SP·진행 기록). 판 승리·실패·레벨업까지 거친 전체 흐름은 첫 시험(0b980f8)의 결과를 이어받고 이번에는 다시 돌리지 않았다(이 커밋은 프로필 초기화만 바꿈) |
| R07/V12 패배 → 결과 → 시작 화면 | PASS | 실제로 맞는 패배(가만히 서서 피격, HP 100 → -8, RESULT·쓰러짐)를 2번 했다. 각각 `_RunScreenController:OnClickHome()` 뒤 FADEOUT(쓰러진 채) → FADEIN(HP 100/100, 쓰러짐 아님) → IDLE, `Run place player wasDead=true hp=100/100`. 플레이어 위치 x는 BattlePos2의 x(0.00)와 같고 y는 발판 위(0.58, 판 시작 전과 같음). 쓰러진 채 시작 화면에 서지 않는다 |
| 시작 화면 중 전투 입력 차단 | PASS | 시작 화면(IDLE, `input block source=startscreen blocked=true`)에서 전투 키(공격·가드·좌·우)를 눌러도 전투 상태가 바뀌지 않았고, STAGE에서는 같은 키가 먹었다. 패배 → 시작 화면으로 돌아온 직후에도 `startscreen blocked=true`가 다시 걸린다(2번 모두) |
| StageRun-T15 F01 회귀 | PASS | 새 Stage(두 번째 판)가 서면 `HUD feedback baseline seq=10 kind=HIT shown=false`만 남고 그 순간 지난 판정(HIT)은 다시 보이지 않았다. 다음 `feedback=HIT`는 약 5초 뒤 새 적중(순번 증가)이다. 첫 판 시작도 `baseline seq=0 ... shown=false` |
| V04 3번째 새 Play 분포 | PASS | 판정 함수 3000회, DataStorage 호출 없음: MESO 631 · MAX_HP 295 · RED_MESO 1762 · HIT_COUNT 312(기대 6:2:1:1 = 1800:600:300:300 부근), MESO 값 최소 10·최대 20. 앞선 2 Play(RED_MESO 1813·1770, MESO 598·621, HIT_COUNT 295·322, MAX_HP 294·287)와 같은 범위 |
| V12-N01 실제 마우스 | NOT_RUN(환경 한계) | 아래 N01 참고 |
| QA 문구 정정 | 완료 | V07 "StartGroup 4" → StartGroup 5, V14 "RunGroup(5)·StartGroup(4)" → RunGroup(4)·StartGroup(5)로 고쳤다(커밋 값) |

**N01 사실(실제 마우스).** 이번 Play에서 `maker_mouse_input`으로 다음 세 곳을 눌렀지만 모두 ButtonClick이 오지 않았다. 판정에 쓰는 로그 `StartScreen start requested`·`RunScreen home requested`는 내가 로직 경로로 부른 것만 남았고 마우스에서 온 것은 없었다.
- 결과 화면 "시작 화면으로"(RESULT, 좌표 약 960,261): click 1회.
- 시작 화면 "던전 시작"(IDLE 확인 뒤, 좌표 약 960,490): click 1회, down/up 1회.
- 4단계 방 카드 1번(SELECT, 좌표 약 641,391)(대조): click 1회. 이 카드는 RunGroup 안이므로 StartGroup·결과 버튼만의 문제가 아니다.
- 좌표는 맞다(이전 시험에서 ScreenTouch가 같은 좌표에 도착, 버튼 크기·위치는 `UITransformComponent`로 확인, 버튼 Enable·그룹 Visible 모두 true). 같은 도구가 UI 버튼을 전혀 누르지 못하는 상태이고 도구 설명에도 엔진이 관리하는 UI는 누르지 못한다고 적혀 있다.
- 그룹 순서(GroupOrder)가 원인일 가능성은 증거가 없다. 커밋 값(StartGroup 5·RunGroup 4)으로 되돌린 뒤에도 StartGroup·RunGroup 두 곳 모두 안 눌렸고, 첫 시험에서 되던 시작 버튼 클릭은 런타임 순서 4/5 상태였다. 두 상태 모두에서 방 카드·결과 버튼의 실제 클릭을 비교해 본 것은 아니므로 coder용 결함 후보로만 남기며 시험으로 순서를 바꾸지 않았다. 사용자의 직접 확인(V16)이 필요하다.

**저장소 복원.** 시험 시작 기록값(이 재검증 직전)은 Profile `{"spUsed":0,"exp":20,"v":1,"level":2,"spOwned":1,"meso":10}`, Progress `{"v":1,"villages":{"henesys":{"clearCount":0,"bestStageId":"henesys-01","lastResult":"FAIL"}}}`, 나머지 네 키 없음이다. 시험 뒤 프로브로 같은 문자열을 쓰고 읽기로 문자열 일치(나머지 키 nil)를 확인했으며 메모리를 다시 불러 더티 없음·Lv2·EXP20·메소10·SP 1/0·진행 `henesys:henesys-01/0/FAIL`을 확인한 뒤 Stop했다.

**새 결함:** 없음.

## 리뷰 기록

### 회차 1 리뷰 (2026-12-05, msw-reviewer 서브 에이전트, Maker 사용 안 함)

**판정: CHANGES_REQUIRED.** 저장 뼈대·메소·SP·진행 기록·임시 시작 화면은 Plan R01~R10과 대부분 맞고 tester 근거도 같은 버전이다. 다만 불러온 메소·SP를 덮어쓸 수 있는 시작 순서 의존 결함(GrowthSave-R01-F01) 하나를 coder가 고쳐야 한다. 같은 재검증에서 R07 완료 기준 중 시험하지 않은 항목(쓰러진 채 복귀, 시작 화면 중 전투 입력 차단)과 F01 회귀를 tester가 채워야 한다. 이 판정은 사용자 단계 완료·출시 승인이 아니다.

**검토 버전·같은 버전 확인(git).**
- 대상 `[code]` 0b980f8fb5096f8a41857e34ceeee34cba9941ea, 트리 `git rev-parse 0b980f8^{tree}` = 053124e163fb214e0a9d22d267558001815edb25(run·QA 기록과 같음). 부모 6eaa229 대비 32개 파일(제품: mlua 11·codeblock 5·DataSet 4·ui 3·Global/DefaultPlayer.model 1, 나머지 문서).
- 리뷰 시점 `git diff --stat 0b980f8 -- RootDesk ui Global map` 출력 없음(제품 파일이 커밋 뒤 바뀌지 않음). `git status --porcelain`은 run.md·이 WorkRecord·`skills-lock.json`(범위 밖)뿐. map01 SHA-256 7c573c0e…f278(시작·종료 기록과 같음).
- 주요 blob(`git ls-tree -r 0b980f8`): PlayerSaveManager.mlua cb5e1e36, PlayerProfileComponent.mlua 97ac4514, PlayerLevelComponent.mlua 5ed23d99, GrowthSaveConfig.mlua eaeae3cc, StartScreenController.mlua 8ffbdc88, RunManager.mlua 676e53c8, DefaultPlayer.model 694d701f, StartGroup.ui 5a581169, RunGroup.ui d9865157, TransitionGroup.ui 44e8f7b3.
- tester 대상 = 0b980f8(QA 머리말). coder 기본 검증은 커밋 전 작업 트리에서 했고 커밋 뒤 제품 파일 변화가 없어 같은 내용으로 본다(git으로 확인 가능한 범위).

**요구별 대조(소스를 직접 읽음).**

| ID | 판단 | 근거 |
| --- | --- | --- |
| R01 | **결함 1건(F01)** | BatchGetAndWait 1회·모든 페이지·`IsLoadSuccess` 게이트·새 플레이어 기본값은 맞다. 그러나 아래 F01 |
| R02 | 충족 | 저장 시점: `EndRun`의 `RequestSave("runEnd")`(Async), `SetTimerRepeat(…, AutoSaveSec, AutoSaveSec)`(표 300, 검증 하한 30초), `HandleUserLeaveEvent`(AndWait). `OnUpdate`에 저장소 호출 없음, `OnEndPlay`는 타이머 정리만. 키별 더티·세대, `savedGenerations`는 호출마다 지역 테이블, `OnSavedToDB`는 성공 키 + 같은 세대만 clear(datastorage.md §8과 같음). 바뀐 키 없으면 저장소를 부르지 않음 |
| R03 | 충족 | `PlayerLevelComponent.Ready`(@Sync)를 값 적용 뒤 마지막에 켜고 HUD는 `Ready` 전에는 그리지 않음(T07을 추정 대신 신호로 바꿈). `EnsureInit`로 시작 순서와 무관 |
| R04 | 충족 | 전투 메소는 승리 분기 안 `_T.mesoPaid[battleId]`로 전투 id당 1회, StageType MIDBOSS 30·BOSS 60·그 밖 10. 보물 MESO는 보물 방 준비 때 1회. `AddMeso` 즉시 반영, 실패·중단 때 되돌리는 코드 없음. 결과 화면 `ResultMeso` = 그 판 `_T.runMeso` |
| R05 | 충족 | `Settle`이 오른 각 레벨의 `SkillPointGain` 합을 더함. 레벨이 HP·공격 수치를 바꾸는 코드 없음 |
| R06 | 충족 | `RecordRun(_RunCatalog.VillageId, reached.id, StageNo, kind)`, 최고 Stage 비교는 `GetStageById`의 StageNo. 저장 JSON은 `villages[villageId]` id 키만. `AbortRun`은 기록·저장 안 함 |
| R07 | 코드 충족, 시험 미완 | 자동 시작 제거, IDLE에서만 시작 화면, 잠긴 3칸은 핸들러 없음(요청 0), `SetBlock("startscreen")`, `PrepareHome`·`AbortRun`이 `PlacePlayer`로 부활. 단 "쓰러진 채 시작 화면 0"·"시작 화면 중 전투 입력 차단"은 tester가 시험하지 않았고 "시작 화면으로" 실제 클릭은 미확인(N01) |
| R08 | 충족(낮은 관찰 1건) | `RequestStartRun`: senderUserId·같은 맵·`IsLoadSuccess`·IDLE·busy·seq·표·자격. `RequestReturnToStart`: 소유자·RESULT·runId. V06-F01은 아래 |
| R09 | 충족 | 로드 1회 재시도 → FAILED(저장 거부·시작 잠금·안내), 실패 키는 더티 유지·재전송, 안내 `failNotified`로 1회, 1000005 경고, nil·빈 값 = 새 플레이어 |
| R10 | 충족 | `GrowthRuleCatalog`·`PlayerLevelCatalog`(SkillPointGain 빈 칸 0)·`RunCatalog.ValidateTreasure`(MESO). V13 바이트 시험 PASS |

- 수치: GrowthRuleData StartMeso 0·Battle 10·Midboss 30·Boss 60·AutoSaveSec 300·SaveSchemaVersion 1, PlayerLevelData SkillPointGain lv2~lv5 = 1, TreasureRewardData `henesys-mesoperm` MESO 10~20 Weight 2(전체 6:2:1:1). Plan 확정값과 같다.
- 보유 상태만 저장: Profile `{v, level, exp, meso, spOwned, spUsed}`, Progress `{v, villages}`. 레드 메소·`_T.mods`·runId·구매 기록이 들어갈 필드가 없다(증가량 복사 없음).
- 난수: 보물 추첨·금액은 기존 서버 `_UtilLogic:RandomDouble`·`RandomIntegerRange`(RunCatalog). 새 `math.random` 없음.
- 시험 훅: `TestLoadFailCount`·`TestSaveFailCount`·`ReloadForTest`는 모두 `Environment:IsMakerPlay()` 조건 안, 서버 전용. Plan V07 조건 충족.
- 범위: Title 맵·맵 이동·VillageData·장비·스킬 코드 없음. `GrowthSaveConfig`의 Gear·Items·Skills·Loadout 문자열 4개는 쓰이지 않는 상수(Plan 6키 Q7, coder 보고) — 수정 요구 없음. 새 애니메이션·사운드 연결 없음(MESO 행 RewardSound 빈 칸, 새 RUID는 에셋 목록에서 고른 A1·B1·C1 — UI 파일 바이트는 훅 규칙상 열지 않았고 coder 보고·스크린샷 근거).

**기존 자산 변경.**
- `TransitionGroup` GroupOrder 5 → 6: 정당하다. 원인은 StartGroup이 CombatScreen(1) 아래에 그려진 것이고, Plan 위험 항목("기존과 겹치지 않게, 암전 덮개가 가장 위")을 지키려면 암전을 한 칸 올려야 한다. 커밋의 GroupOrder: Default 0·CombatScreen 1·Popup 2·Toast 3·Run 4·Start 5·Transition 6 — 겹침 없음, 암전이 최상위. tester V14에서 전환 중 맨 위 확인.
- `RunGroup` BtnRetry → BtnHome("시작 화면으로"), BlankMeso → MesoText("이번 판 메소 +0"): 같은 엔티티 id의 이름·경로·글자만 바뀌었다(구조·컴포넌트 변경 없음). 컨트롤러 바인딩도 같은 UUID.
- `Global/DefaultPlayer.model`: 컴포넌트 이름 2개 추가뿐(Level → Profile → SaveManager 순).
- 4단계 Feature 계약 갱신: 시작 화면·Run 시작·HP·결과 화면·"시작 화면으로"·보물 비중·영구 메소·책임 위치·UI GroupOrder가 실제 코드와 맞다.

**결함·관찰 분류.**

| ID | 등급 | 수정 필요 | 처리 |
| --- | --- | --- | --- |
| **GrowthSave-R01-F01**(reviewer 신규) | 중(잠재적 영구 데이터 유실) | **예, coder** | `PlayerProfileComponent.OnBeginPlay`가 무조건 `Meso = 0`·`SkillPointOwned = 0`·`SkillPointUsed = 0`·더티 false로 되돌린다. `PlayerSaveManager.OnBeginPlay`가 먼저 돌아 불러오기(`PostOnLoadedDataFromDB`)가 끝난 뒤에 이 초기화가 오면 불러온 메소·SP가 0이 되고, 다음 변경 때 Profile 키가 그 값으로 저장돼 영구 유실된다. 코드 스스로 "시작 순서가 정해져 있지 않다"(PlayerLevelComponent)·"다른 컴포넌트의 시작 순서에 의존하지 않는다"(PlayerSaveManager)고 적었고 Level에는 `EnsureInit` 가드를 뒀지만 Profile에는 없다. 지금 Maker에서는 모델 순서대로 Profile이 먼저 돌아 재현되지 않았다(V02·V08 근거) — 순서가 바뀌는 회차 2 맵 이동·모델 컴포넌트 추가 때 위험이 커진다 |
| GrowthSave-V06-F01 | 낮음 | 이번 회차 아님 | 위조한 큰 seq가 본인의 정상 시작만 막는다(정상 UI 경로 없음, 최대 인원 1명). 회차 2 R28이 시작 경로를 맵 선택 → 맵 이동으로 다시 만들므로 그때 요청 번호 규칙(예: 마지막 번호와 같음만 중복 처리, 또는 판 종료 때 기준 초기화)을 함께 정한다. planner가 Plan 추적에 올린다 |
| GrowthSave-V12-N01 | NEEDS_DECISION | 결함 아님(미확정) | `RunGroup`은 이름·글자만 바뀌었고 막는 활성 UI가 없었다는 tester 확인, 같은 도구로 이미 되던 시작 버튼도 뒤에 안 눌린 점으로 보아 입력 도구 상태일 가능성이 높다. 단정하지 않고 **사용자 V16 실제 마우스**로 확정한다. coder 재수정 뒤 tester가 도구가 정상이면 한 번 더 실제 클릭을 시도한다(되면 PASS, 안 되면 NOT_RUN 유지) |
| 관찰: 시작 화면 위 토스트가 흐림 | UX | 아니오(V16) | ToastGroup 3 < StartGroup 5라 Dim 아래에 깔린다. 같은 이유로 판 종료 저장 실패 안내도 결과 화면(RunGroup 4) 아래에 뜬다(4단계부터의 순서). 읽을 수 있는지는 사용자 V16. 고친다면 회차 2 R30 GroupOrder 정리에서 한다 |
| 관찰: 시작 화면 동안 몬스터 HP "0 / 0" | 외관 | 아니오(V16) | 자동 시작 제거로 IDLE 상태가 처음 화면에 오래 보이게 됐다. 회차 2 R30(맵별 보일 그룹, Title은 전투 HUD 숨김)에서 해소되는 경로다. 사용자가 회차 1에서도 거슬린다고 하면 그때 결함으로 올린다 |
| 관찰: 중단(Abort) 때 저장 안 함 | 설계대로 | 아니오 | Plan R02 저장 시점(판 결과·5분·이탈)에 중단은 없다. 얻은 메소는 메모리에 남아 5분 주기·이탈 AndWait로 나간다. 비정상 종료 때 유실 가능성은 Plan 위험으로 남긴다 |
| StageRun-T15 F01·F02 전용 회귀 | 이월 처리 부족 | tester(F01) / planner(F02) | 두 번째 NOT_RUN이다. **F01**(새 판 때 지난 판정 알림 재표시 없음)은 이번 회차가 새 판 경로(재도전 → 시작 화면으로 + 던전 시작)를 바꿨으므로 재검증에서 실행한다(알림 발생은 프로브 가능, 새 판 진입은 실제 경로). **F02**(저스트 뒤 복귀 중 적중)는 전투 파일 변경이 없어 이번 회차 위험이 낮다. NOT_RUN을 통과로 세지 않고 planner가 Plan 이월 배치의 시점을 회차 2 V61(또는 사용자 V16 직접 플레이)로 명시한다 |

**tester 근거 점검.**
- PASS 항목은 `[VRF]`·`[TST]` 로그와 server_main 프로브 값으로 뒷받침된다(V01·V02·V05·V07·V08·V09·V10·V11b·V13·V15). V04 분포는 판정 함수 3000회 × 2 Play로 6:2:1:1과 맞다.
- NOT_RUN을 PASS로 센 곳은 없다. 다만 V03·V04는 "PASS(부분)"로 적혀 있으니 NOT_RUN 부분(V04: 새 Play 3번째 비교, 결과 다시 열기, 자연 패배)을 표시대로 따로 본다. 구현 원칙 §5의 "새 Play 3번 이상"이 2번뿐이다 → 재검증 때 판정 함수만으로 1번 더(DataStorage 호출 없음).
- **기록 오류(tester 수정):** QA 절 V07의 "ToastGroup 순서 3이 StartGroup 4 아래", V14의 "TransitionGroup(순서 6)이 RunGroup(5)·StartGroup(4)보다 위"는 틀렸다. 커밋 값은 **StartGroup 5·RunGroup 4**다(메인 확인과 같음). 결론(암전 최상위, 토스트가 시작 화면 아래)은 그대로다.
- 문서 불일치(가벼움): 이 파일 머리 "상태·갱신일"이 아직 "tester 대기"다. 메인이 회차 상태로 갱신한다.

**coder 수정 지시(CHANGES_REQUIRED, 승인 범위 안).**
- GrowthSave-R01-F01: `PlayerProfileComponent`의 시작 초기화가 불러온 값을 덮지 않게 한다. 기대 결과: (1) `OnBeginPlay`와 `PostOnLoadedDataFromDB`가 어느 순서로 와도 최종 Meso·SP·진행 기록 = 저장 값(새 플레이어면 StartMeso·0), 더티 false. (2) Level의 `EnsureInit`와 같은 방식(한 번만 기본값을 만들고 적용이 끝난 뒤에는 건드리지 않음)을 권한다. (3) 다른 동작·수치·UI·저장 시점은 바꾸지 않는다. (4) 검증: READY 뒤 server_main 프로브로 Profile의 시작 초기화 경로를 한 번 더 실행해도 Meso·SP가 그대로임을 `[VRF]`로 보이고, Stop → Play 재접속 값이 같은지 본다. 빌드 오류 0. map01 SHA 불변.

**tester 재검증 범위(새 `[code]` 커밋 기준).**
- R01-F01 수정 확인(위 기대 결과), V01·V02(재접속 유지) 다시.
- R07 미시험 항목: 전투 중 사망으로 실패 → 결과 → "시작 화면으로" 뒤 플레이어가 살아 BattlePos2에 서는지, 시작 화면이 떠 있는 동안 공격·가드·회피 키 입력의 효과·로그가 없는지(실제 키 입력).
- V12-N01: 도구가 정상이면 "시작 화면으로"·"준비 중" 버튼 실제 클릭을 다시 시도.
- StageRun-T15 F01 회귀, V04 보물 분포 새 Play 3번째 비교(판정 함수만).
- QA 절 GroupOrder 기록 수정.

**사용자 직접 확인(V16, 회차 종료 전 필수 → 재검증 뒤에도 남으면 WAITING).**
1. 시작 화면 모습, "준비 중" 3칸(C1 잠금), 메소 아이콘(B1 금색)·문구가 레드 메소와 구분되는지.
2. 결과 화면 "시작 화면으로"를 실제 마우스로 눌러 시작 화면으로 돌아가는지(V12-N01 확정), "던전 시작"으로 다시 판이 시작되는지.
3. 판 뒤 메소 증가와 결과 화면 "이번 판 메소 +n", Stop → Play 뒤 Lv·메소 유지.
4. 저장 실패 안내 토스트가 시작 화면 아래에 흐리게 깔려도 읽히는지(tester 캡처), 시작 화면 동안 몬스터 HP "0 / 0" 표시가 괜찮은지.
5. 사후 확인: 암전 덮개 GroupOrder 5 → 6 변경(최상위 유지).

**검사하지 않은 범위.** Maker 실행·입력은 하지 않았다(역할 밖). `.ui` 파일 내부(RUID·배치)는 훅 규칙상 바이트로 열지 않았고 git 차이의 이름·글자·GroupOrder만 봤다. MSW가 한 엔티티의 컴포넌트 `OnBeginPlay`를 모델 순서대로 부르는지는 문서로 확인하지 못했다(F01은 그 보장이 없다는 코드 자체의 전제에 근거).

**다음 담당:** coder(R01-F01) → tester(위 재검증 범위) → reviewer. planner는 V06-F01·T15 F02 이월 시점을 Plan 추적에 올린다(회차 종료 문서 작업 때).

### 회차 1 재리뷰(62e9bea) (2026-12-06, msw-reviewer 서브 에이전트, Maker 사용 안 함)

**판정: WAITING(사용자 V16).** R01-F01 수정은 맞고 재검증 근거도 충분하다. coder가 고칠 결함은 남지 않았다. 다만 R07 완료 기준 중 결과 화면 "시작 화면으로"·"던전 시작"의 실제 마우스 클릭은 커밋 상태에서 한 번도 확인되지 않았다(N01). 그래서 사용자 V16 직접 확인이 필수로 남는다. 이 판정은 단계 완료·출시 승인이 아니다.

**같은 버전 확인(git).**
- `git rev-parse 62e9bea^{tree}` = 67551cd25c2bf0259a14d18435b7f148155b000c(run·QA 기록과 같음).
- `git diff --stat 0b980f8 62e9bea`의 제품 파일은 `RootDesk/MyDesk/Player/PlayerProfileComponent.mlua` 하나다(+19/−12). 나머지는 run.md·WorkRecord다.
- 리뷰 시점 `git diff --stat 62e9bea -- RootDesk ui Global map`는 출력이 없다(작업 트리 제품 파일 = 커밋).
- `git status --porcelain`은 run.md·이 WorkRecord·`skills-lock.json`뿐이다. map01 SHA-256은 7c573c0e…f278이다.

**R01-F01 수정 대조(소스).**
- `EnsureInit()`가 `_T.profileInited`로 한 번만 기본값(Meso·SP 0, 더티 false, `_T.progress = {}`)을 만든다.
- `OnBeginPlay`·`PostOnLoadedDataFromDB`·`AddMeso`·`AddSkillPoints`·`RecordRun`·`SaveToDB`가 먼저 이를 부른다. 그래서 `PostOnLoadedDataFromDB`가 먼저 끝나도 뒤늦은 `OnBeginPlay`가 불러온 값을 덮지 않는다.
- 새 플레이어 값(StartMeso는 `PostOnLoadedDataFromDB`가 적용)과 저장 형식·시점은 그대로다. 지난 리뷰의 기대 결과 (1)~(3)을 충족한다.
- 순서 뒤집힘 실행 시험은 Maker에서 만들 수 없어 코드 경로와 재호출 프로브(coder·tester 둘 다)로 확인했다. 이것으로 충분하다고 본다.

**작업 트리 사건(2026-12-05 19:05:40 Maker 일괄 재저장)과 첫 QA 근거의 효력.**
- 사실: 첫 QA(0b980f8) 동안 Maker 메모리의 UI GroupOrder는 StartGroup 4·RunGroup 5였다. 커밋 파일 값은 StartGroup 5·RunGroup 4이고, 나머지(Default 0·CombatScreen 1·Popup 2·Toast 3·Transition 6)는 둘이 같다.
  - 그래서 첫 QA의 "StartGroup(4)"는 오기가 아니라 그때 런타임에서 실제로 관찰한 값이었다.
  - 지난 리뷰와 run.md의 "기록 오류(오기)" 표현은 이 사실로 바로잡는다. 정정된 QA 문구(StartGroup 5)는 파일 값이고, 관찰 당시 런타임 값은 4였다.
- 첫 QA 판정은 그대로 써도 된다. 효력은 아래와 같다.
  - 토스트 흐림(V07): Toast 3은 두 상태 모두에서 StartGroup(4든 5든)보다 아래다. 결론이 같아 유효하다.
  - 암전 최상위(V14): Transition 6은 두 상태 모두 최상위다. 유효하다.
  - 시작 화면·결과 화면 흐름(V12 로직 경로): StartGroup은 IDLE에서만, RunGroup 결과 화면은 RESULT·FADEOUT에서만 켜진다. 둘은 동시에 보이지 않으므로 두 그룹의 상대 순서가 결과를 바꾸지 않는다. 유효하다.
  - 저장·로드·메소·SP·표 판정(V01~V11b·V13·V15)은 GroupOrder와 무관하다. 유효하다.
  - **효력 제한:** 첫 QA의 "던전 시작 실제 마우스 2회 성공"은 파일과 다른 메모리 상태(4/5)에서 나온 근거다. 커밋 상태(5/4)의 실제 클릭 근거로 세지 않는다. 재검증에서는 커밋 상태에서 결과 버튼·시작 버튼·대조용 방 카드 모두 눌리지 않았다.
- 재검증이 커밋 값으로 돌았는지:
  - 파일 수준은 확인된다. tester가 `git checkout 62e9bea -- ui map RootDesk/MyDesk/DataSet`와 Refresh를 했고, 메인이 SHA·GroupOrder 0~6을 커밋 값으로 확인했다.
  - **Maker 런타임 GroupOrder가 Refresh 뒤 파일 값(5/4)이 됐는지는 기록에 프로브 근거가 없다.** 첫 회차에서도 builder 수정과 Refresh 뒤 메모리가 파일과 달랐으므로, Refresh만으로 맞춰졌다고 단정할 수 없다.
  - 다만 재검증 판정(R01-F01·V01·패배 뒤 복귀·입력 차단·T15 F01·V04 분포)은 모두 그룹 순서와 무관하다. 그래서 효력에는 영향이 없다.
- tester의 복원(`git checkout`)은 범위 밖 작업 트리 변경을 메인 확인 전에 버린 것이다. 내용이 Maker 생성 값(기본값 줄·줄바꿈·순서 재번호)뿐이라 손실은 없다. 다음부터는 멈추고 메인에 먼저 알리는 편이 계약(사용자 변경 가능성 확인)에 맞다. 판정에는 영향이 없다.

**재검증 근거 점검.**
- R01-F01·V01(Q10 방식, 기록·삭제·복원 일치)·V04 3번째 새 Play 분포는 PASS이고, 로그·프로브 근거가 있다.
- R07 "쓰러진 채 시작 화면 0"은 실제 피격 패배 2회 뒤 `wasDead=true hp=100/100`, BattlePos2 x 일치로 PASS다(복귀 요청은 로직 경로).
- "시작 화면 중 전투 입력 차단"은 실제 키 입력으로 PASS다. StageRun-T15 F01도 새 판 경로에서 PASS다.
- V02 PASS(부분)의 승계는 타당하다. 바뀐 파일은 Profile 초기화 하나이고, 판·레벨업 흐름이 부르는 메서드는 초기화 뒤 `EnsureInit`가 바로 돌아오는 것만 더해졌다. 메소·SP·진행 기록의 Stop → Play 유지는 다시 확인했다.
- NOT_RUN을 PASS로 센 곳은 없다. N01은 NOT_RUN(환경 한계)으로 정확히 적혔다.

**남은 결함·추적.**

| ID | 상태 | 처리 |
| --- | --- | --- |
| GrowthSave-R01-F01 | 해결(62e9bea) | — |
| GrowthSave-V12-N01 | NEEDS_DECISION → **사용자 V16** | 커밋 상태에서 실제 클릭 근거가 0건이다. 사용자가 PC Maker에서 "시작 화면으로"·"던전 시작"·방 카드를 직접 누른다. 안 눌리면 그때 결함(GroupOrder·입력 원인 조사)으로 coder에게 돌린다 |
| GrowthSave-V06-F01 | 낮음, 이월 | 회차 2 R28에서 요청 번호 규칙을 함께 정한다(planner가 Plan 추적에 등록) |
| **GrowthSave-T01(신규 추적 제안)** Maker 메모리 UI GroupOrder ≠ 파일 | 추적 | Maker가 StartGroup 4·RunGroup 5를 들고 있다가 재저장하면 파일이 다시 바뀐다. 이 변경은 의미 있는 값이라 CLAUDE.md의 "기본값 재저장 예외"로 `[code]`에 섞지 않고 사용자에게 알린다. 회차 2 R30(GroupOrder 정리) 때 최종 값을 정하고, 파일뿐 아니라 **Play 중 런타임 GroupOrder를 프로브로 덤프해 파일과 일치를 확인**하는 것을 완료 기준에 넣는다. 원인(새 UIGroup 추가 때 Maker의 순서 재배치로 추정, 미확인)도 그때 기록한다 |
| **GrowthSave-T02(신규 추적 제안)** Maker 재저장 때 생기는 기본값 차이 | 추적 | map01에 `RunManager.ResultMeso: 0` 기본값 줄이 추가되고(새 `@Sync` 속성), `GrowthRuleData.userdataset`이 CRLF가 된다. 다음 Maker 저장 때 다시 나올 수 있다. 내용이 기본값·줄바꿈뿐이면 CLAUDE.md 2026-11-29 규칙대로 다음 `[code]`에 함께 넣고 WorkRecord에 적는다. map01 SHA 기준값이 그때 바뀌므로 T18 대조 기준도 함께 갱신한다 |
| 토스트 흐림·시작 화면 동안 HP "0 / 0" | V16 | 사용자 판단이다. 고친다면 회차 2 R30에서 한다 |
| StageRun-T15 F02·×2.2·가드 40% 회귀 | NOT_RUN 이월 | 전투 파일 변경이 없다. planner가 회차 2 V61(또는 V16 직접 플레이)로 시점을 명시한다. 통과로 세지 않는다 |
| Abort 때 저장 안 함 | 설계대로 | Plan 위험에 남긴다 |

**사용자 직접 확인(V16).**
1. 시작 화면 모습: "준비 중" 3칸(C1), 메소 아이콘(B1)·문구가 레드 메소와 구분되는지.
2. **실제 마우스로 "던전 시작" → (방 카드 선택) → 판 → 결과 화면 "시작 화면으로" → 다시 "던전 시작"**(N01 확정, R07).
3. 판 뒤 메소 증가와 "이번 판 메소 +n", Stop → Play 뒤 Lv·메소 유지.
4. 저장 실패 안내 토스트가 시작 화면 아래에 흐리게 깔려도 읽히는지(tester 캡처), 시작 화면 동안 HP "0 / 0".
5. 사후 확인: 암전 GroupOrder 5 → 6.
6. 안내: Maker가 UI 그룹 순서를 파일과 다르게 들고 있을 수 있다(T01). 화면 결과는 같지만, Maker 저장 뒤 ui 파일이 바뀌면 메인이 알린다.

**다음 담당:** 사용자 V16 → (수락 시) 메인 회차 종료 커밋 / (클릭 안 되면) coder 조사. 회차 종료 문서 작업은 planner가 맡는다.
- Plan 추적에 V06-F01(→R28), T01·T02, T15 F02 이월 시점을 등록한다.
- 4단계 Plan T15 행에 F01 PASS(62e9bea)를 반영한다.
- 3단계 Plan BattleResult-T07을 R03 Ready 신호로 정리한다.
- GameDesign 흐름 문구(재도전 → 던전 시작·시작 화면으로)와 보물 비중을 승인 범위에서 맞춘다.
- 회차 2 시작 조건 중 "회차 1 종료"를 갱신한다.

### 회차 1 최종 판정(62e9bea, 사용자 V16 반영) (2026-12-06, msw-reviewer 서브 에이전트)

**판정: READY.** 대상 `[code]` 62e9bea(트리 67551cd2…000c)의 R01~R10, BattleResult-T07, StageRun-T15(V13·F01)에 필요한 근거가 갖춰졌다. 남은 필수 사용자 확인(V16)도 끝났다. READY는 5단계 완료·출시 승인이 아니다. 5단계 완료는 회차 1~5를 모두 마친 뒤 사용자가 판정한다.

**확인한 상태(git, 리뷰 시점).** HEAD 62e9bea. `git diff --stat 62e9bea -- RootDesk ui Global map` 출력 없음(사용자 Play 뒤에도 제품 파일 = 커밋, Maker 재저장 없음). `git status --porcelain`은 run.md·이 WorkRecord·`skills-lock.json`(범위 밖)뿐이다. map01 SHA-256 7c573c0e…f278.

**사용자 V16(2026-12-06).** 메인이 V16 1~5를 항목별로 안내했고, 사용자 원문 답은 "다 됨."이다.
- 충분성 판단: 충분하다고 본다.
  - 안내가 항목별(실제 마우스 클릭 흐름을 명시)이었고 답은 그 전체를 수락한 것이다.
  - V16은 원래 "사용자 판단" 항목이라 로그·캡처를 따로 요구하지 않는다.
  - 항목별 해석(1·2·3·5 확인, 4 문제 삼지 않음)은 메인의 정리다. 원문 "다 됨."을 함께 남긴다.
- 해석에 따른 결과
  - V12-N01은 해소했다. 사용자 PC Maker 실제 클릭으로 던전 시작 → 방 카드 → 판 → "시작 화면으로" → 다시 던전 시작이 동작했다. R07 완료 기준을 충족한다.
  - 토스트 흐림·HP "0 / 0"은 사용자가 수락했다. 고치지 않고 회차 2 R30 정리 때 참고만 한다.
  - 암전 GroupOrder 5 → 6은 사후 승인을 받았다.
- 한계: 사용자 Play 때 Maker 런타임 GroupOrder가 파일 값(5/4)이었는지는 확인하지 않았다(T01). 두 그룹은 동시에 보이지 않아 결과는 같다고 본다(재리뷰 근거).

**남은 추적(회차 1 READY를 막지 않음).**

| ID | 내용 | 처리·시점 |
| --- | --- | --- |
| GrowthSave-V06-F01 | 위조한 큰 seq가 본인의 정상 시작을 막음(낮음) | 회차 2 R28에서 요청 번호 규칙과 함께 정함 |
| GrowthSave-T01 | Maker 메모리 UI GroupOrder(Start 4·Run 5)가 파일(5·4)과 다를 수 있음 | 재저장 때 `[code]`에 섞지 않고 사용자에게 알림. 회차 2 R30에서 최종 값 결정, 완료 기준에 Play 중 런타임 GroupOrder 덤프 = 파일 |
| GrowthSave-T02 | Maker 재저장 기본값 차이(map01 `ResultMeso: 0`, userdataset CRLF) | 기본값·줄바꿈뿐이면 다음 `[code]`에 포함(CLAUDE.md 2026-11-29), T18 SHA 기준 갱신 |
| StageRun-T15 F02·×2.2·가드 40% 회귀 | NOT_RUN(전투 파일 변경 없음) | 회차 2 V61(또는 사용자 직접 플레이)로 이월, 통과로 세지 않음 |
| Abort 때 저장 안 함 | 설계대로(R02 저장 시점 밖) | Plan 위험에 유지 |

**다음 담당:** 메인 회차 종료(`[GrowthSave][review] READY` 커밋·push) → planner 회차 종료 문서 작업. 목록은 재리뷰 절과 같고, 아래 두 가지만 더한다.
- V16 결과(원문 "다 됨.", N01 해소, 토스트·HP 표시 수락, GroupOrder 5→6 사후 승인)를 Plan·Feature에 반영한다.
- 4단계 Feature의 "준비가 실패해도 다시 던전 시작(T10 성격, 재현 미확인)" 문구는 그대로 둔다(이번 회차에서 확인하지 않음).

## 완료 시 이관할 내용
- Features: 회차 1로 바뀐 4단계 동작(시작 화면·"시작 화면으로"·"이번 판 메소 +n"·보물 비중)은 `Features/4_StageRun.md`에 이미 반영했다. 5단계 Feature는 회차 종료 때 새로 쓴다.
- Plans: 회차 2(Title 맵·맵 선택·맵 이동)에서 이 임시 시작 화면을 옮기거나 재사용한다.
