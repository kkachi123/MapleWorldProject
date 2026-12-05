# GrowthSave — 임시 작업 기록

- 연결 Plan: [5단계 GrowthSave Plan](../Plans/5_GrowthSave.md)
- 상태·갱신일: 회차 1 개발 완료(2026-12-05, coder). 설계 변경(Title 맵 분리)으로 한 번 멈췄다가 사용자 결정(map01 오버레이 시작 화면을 회차 1 임시 진입점으로 유지)으로 재개·완료했다. tester 대기
- 삭제 조건: 5단계 완료 판정 뒤 필요한 결과는 Features로 옮기고, 미완료 추적은 Plan에 연결한 다음 링크를 정리하고 삭제한다.

## 현재 재개 지점
- 회차 1 개발·기본 검증이 끝났다. 다음 담당은 tester(회차 1 V01~V16)이다. 메인이 coder 로컬 커밋을 만든 뒤 그 해시를 대상 버전으로 쓴다.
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

## QA 기록
- (tester가 채운다)

## 리뷰 기록
- (reviewer가 채운다)

## 완료 시 이관할 내용
- Features: 회차 1로 바뀐 4단계 동작(시작 화면·"시작 화면으로"·"이번 판 메소 +n"·보물 비중)은 `Features/4_StageRun.md`에 이미 반영했다. 5단계 Feature는 회차 종료 때 새로 쓴다.
- Plans: 회차 2(Title 맵·맵 선택·맵 이동)에서 이 임시 시작 화면을 옮기거나 재사용한다.
