# GrowthSave — 임시 작업 기록

- 연결 Plan: [5단계 GrowthSave Plan](../Plans/5_GrowthSave.md)
- 상태·갱신일: 회차 1 R01-F01 수정 완료(2026-12-05, coder), tester 재검증 대기. 설계 변경(Title 맵 분리)으로 한 번 멈췄다가 사용자 결정(map01 오버레이 시작 화면을 회차 1 임시 진입점으로 유지)으로 재개·완료했다.
- 삭제 조건: 5단계 완료 판정 뒤 필요한 결과는 Features로 옮기고, 미완료 추적은 Plan에 연결한 다음 링크를 정리하고 삭제한다.

## 현재 재개 지점
- 회차 1 개발·기본 검증이 끝났고 리뷰 CHANGES_REQUIRED(R01-F01)를 고쳤다(개발 기록 "CHANGES_REQUIRED 수정"). 다음 담당은 tester(R01-F01 재검증과 회귀)이다. 메인이 coder 재수정 커밋을 만든 뒤 그 해시를 대상 버전으로 쓴다.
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
| GrowthSave-V07 저장 실패 | PASS | `TestSaveMode=FAIL`: 1·2번째 실패 모두 code 1000004, 변경 유실 0(dirty=Profile 유지), 안내는 연속 실패 중 1회(`notified` 전후), 다음 저장에서 재전송 성공(seq3). `PARTIAL`: 첫 키만 저장, 실패 키 Progress가 dirty로 남고 다음 저장이 그 키만 재전송. 안내 토스트는 시작 화면 위에 실제로 보임(스크린샷 `maker_play_20261205_183609_595.png`, 화면 위쪽 중앙). 사실만: ToastGroup 순서 3이 StartGroup 4 아래라 시작 화면의 어두운 막 아래에 깔려 흐리게 보인다(가려지지는 않음) |
| GrowthSave-V08 로드 실패 | PASS | 두 번 실패(`TestLoadFailCount=2`): 재시도 1회 후 FAILED, 경고 1회, 시작 화면 "저장 데이터를 불러오지 못했습니다…", `Save refused reason=notLoaded`(저장 호출 0), 시작 요청 `reason=load`, 이후 Play에서 저장 값이 그대로(빈 값 덮어쓰기 0). 첫 번째만 실패(`=1`): 재시도로 READY, 값 정상(Lv5·262 유지) |
| GrowthSave-V09 키 구성 | PASS | 저장 문자열은 `henesys`·`henesys-10` id만, 순번·개수 키 없음, 키는 Profile·Progress만(Gear·Items·Skills·Loadout 없음). `RunStageData.csv` 데이터 행을 역순으로 바꿔도(원 바이트 복원) 기존 진행 `henesys-10/2/SUCCESS`·Lv5·메소 262를 그대로 읽고 10 Stage도 id별로 정상 |
| GrowthSave-V10 호출 빈도 | PASS | 소스 Grep: 저장소 호출은 `PlayerSaveManager`의 `BatchGetAndWait`(로드 1회)·`BatchSetAsync/AndWait`뿐, `OnUpdate` 없음, `OnEndPlay`는 타이머 정리만, 주기 타이머 300초. 한 판 저장 호출 = 판 종료 `trigger=runEnd` 1회(판마다 확인), 중단(Abort)은 저장 호출 없이 다음 저장 때까지 dirty 유지(관찰) |
| GrowthSave-V11b 이탈 저장 | PASS | Maker Stop에서 `UserLeaveEvent`가 온다(여러 Play에서 확인). dirty Profile(meso=10)을 만든 뒤 Stop → `trigger=leave mode=AndWait keys=Profile` 저장 → 다음 Play에서 meso=10 로드. dirty 없으면 "Save skipped reason=leave" |
| GrowthSave-V12 시작 화면 흐름 | PARTIAL | 로직 경로로 시작 화면 → 던전 시작 → 성공·실패 → 결과 → 시작 화면으로 → 다시 던전 시작 모두 끊김 없음, 새 판마다 새 runId(`-2` 등)·HP 100/100·레드 메소 0·방패(받는 피해 비율) 1로 초기화. 실제 마우스: 시작 화면 "던전 시작" 2회 성공. **"시작 화면으로" 실제 클릭은 NOT_RUN**(마우스 도구가 UI에 전달되지 않는 상태, 같은 상태에서 시작 버튼도 안 눌림이라 제품 결함으로 단정하지 않음, 아래 NEEDS_DECISION). "준비 중" 버튼 3개는 컨트롤러가 클릭 핸들러를 연결하지 않음(소스 확인), 마우스 시험은 NOT_RUN. 쓰러진 채 시작 화면(시작 화면 중 전투 입력 차단 포함)은 시험하지 않음 |
| GrowthSave-V13 표 오류 | PASS | 7개 표를 파일 바이트로 망가뜨리고 Refresh → Play, 경고 1회·그 기능 거부, 복원 뒤 SHA-256 일치(CSV·userdataset 모두): `GrowthRuleData`(AutoSaveSec 10) → 로드 FAILED reason=table·시작 거부, `PlayerLevelData`(SkillPointGain 문자) → 경고·레벨 표 거부, `TreasureRewardData`(알 수 없는 RewardType) → 경고·`RollTreasure` nil, `RoomCardData`(열 누락) → 경고·`reason=table` 시작 거부, `RestData`(알 수 없는 HealType)·`ShopItemData`(BuyLimit -1)·`RunRuleData`(MaxHitSpanSec 문자) → 각각 경고 1회·RunCatalog 거부·시작 거부. RunCatalog는 첫 오류에서 멈추므로 RunCatalog 표 4개는 따로 시험했다. 복원 뒤 `git status`는 `skills-lock.json`뿐 |
| GrowthSave-V14 회귀 | PARTIAL | PASS: 상점 방패 2개 곱하기(0.75 → 0.5625, 60씩 차감, 같은 seq 재전송 `reason=duplicate`), TransitionGroup(순서 6)이 RunGroup(5)·StartGroup(4)보다 위에서 방 전환 중 켜짐(맨 위 유지), 정산 전투 id당 1회·패배 EXP 0·중복 VICTORY 무시, 결과 화면 구성. NOT_RUN: 4단계 F01(알림 재표시)·F02(저스트 뒤 복귀 중 적중)·×2.2·가드 40%(실제 전투 입력 필요, 이 커밋은 전투 파일을 바꾸지 않음) |
| GrowthSave-V15 빌드·로그 | PASS | `maker_build_logs` 오류 0. 콘솔의 `LEA-`는 모두 tester 프로브(MakerScript 라인)에서 난 것(LEA-2002·2011·3051 타이머 누수는 프로브 타이머) |
| GrowthSave-V16 사용자 직접 확인 | 자료 제공 | 스크린샷 4장(아래), 실제 마우스 "시작 화면으로"는 사용자 확인 필요 |

**저장소 복원(Q10).** 시작 시 기록한 Profile `{"spUsed":0,"exp":20,"v":1,"level":2,"spOwned":1,"meso":10}`, Progress `{"v":1,"villages":{"henesys":{"clearCount":0,"bestStageId":"henesys-01","lastResult":"FAIL"}}}`, Gear·Items·Skills·Loadout 없음. 시험 뒤 프로브로 같은 문자열을 되돌리고(메모리도 다시 불러 dirty 0) Stop → Play에서 다시 읽어 문자열 일치·나머지 키 없음을 확인했다.

**NEEDS_DECISION·관찰(결함 확정 아님).**
- GrowthSave-V12-N01(확인 필요): 결과 화면 "시작 화면으로"를 실제 마우스로 누르는 시험을 못 했다. 앞서 시험 중 그 버튼 영역에 클릭이 전달되지 않았고(ScreenTouch만 도착, UI 터치·ButtonClickEvent 없음), 뒤에는 시작 화면 버튼도 안 눌렸다. 버튼 위에 막는 UI(활성 그룹·RaycastTarget 형제)는 없었다(UI 그룹 순서·Enable·자식 목록 확인). 같은 입력 도구가 한동안 시작 버튼은 정상으로 눌렀으므로 입력 도구·환경 상태로 보지만 단정하지 못한다. V16에서 사용자가 실제 마우스로 눌러 보면 확정된다.
- GrowthSave-V06-F01(low, 관찰): `RequestStartRun`의 중복 방지가 기억한 마지막 seq(RunManager `_T.startSeq`)보다 작거나 같은 값을 거부한다. 위조로 큰 seq(예 7)를 한 번 보내면 정상 클라이언트의 seq 1이 `reason=duplicate`로 거부되어 맵을 다시 열 때까지 시작 버튼이 안 먹는다. 정상 UI로는 일어나지 않고 위조한 본인만 막힌다(출시 최대 인원 1명).
- 관찰: 시작 화면 동안 위쪽 몬스터 HP 막대가 "0 / 0"으로 보인다(스크린샷). 중단(Abort)은 저장을 부르지 않아 얻은 메소가 다음 저장 시점까지 dirty로 남는다(Plan 저장 시점과 같음, 비정상 종료 때 유실 가능).

**V16 사용자 확인 자료**(스크린샷 폴더 `<Maker 스크린샷 폴더>/`): `maker_play_20261205_182405_115.png`(빈 저장소 시작 화면: Lv.1·메소 아이콘+0·"던전 시작"·대장간/스킬 강화/프로필 "준비 중" 잠금), `maker_play_20261205_182556_927.png`(성공 결과: "이번 판 메소 +117"·"시작 화면으로"), `maker_play_20261205_183106_602.png`(실패 결과 "이번 판 메소 +0"), `maker_play_20261205_183609_595.png`(저장 실패 안내 토스트가 시작 화면 위쪽에 흐리게 보임). 사용자가 볼 것: 메소 아이콘·문구가 레드 메소와 구분되는지, 결과 화면 버튼을 실제 마우스로 눌러 시작 화면으로 돌아가는지, 안내 토스트가 흐려도 읽히는지, 판 뒤 메소 증가와 Stop → Play 뒤 유지.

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

## 완료 시 이관할 내용
- Features: 회차 1로 바뀐 4단계 동작(시작 화면·"시작 화면으로"·"이번 판 메소 +n"·보물 비중)은 `Features/4_StageRun.md`에 이미 반영했다. 5단계 Feature는 회차 종료 때 새로 쓴다.
- Plans: 회차 2(Title 맵·맵 선택·맵 이동)에서 이 임시 시작 화면을 옮기거나 재사용한다.
