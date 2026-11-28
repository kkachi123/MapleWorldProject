# BattleResult — 임시 작업 기록

- 연결 Plan: [3단계 Plan](../Plans/3_BattleResult.md) (FeatureKey BattleResult, 회차 1 = R01~R09·R08a·R11·R12·R13)
- 연결 run: `.pipeline/20261120-stage3-battle-result/run.md`
- 상태·갱신일: 회차 1 coder 구현·기본 검증 종료, 같은 버전 tester 대기 (2026-11-28)
- 삭제 조건: 3단계 회차 1·2 완료 후 필요한 결과는 Features에, 미완료 추적은 Plans에 이관하고 링크를 정리한 뒤 삭제

## 현재 재개 지점

회차 1 구현을 마쳤다. 커밋(`[BattleResult][code]`)은 메인이 하고, 그 커밋 해시를 tester·reviewer의 대상 버전으로 쓴다. tester가 같은 버전으로 V01~V11a를 확인한다. 막는 조건은 없다. 사용자 판단이 필요한 항목 두 가지는 아래 "개발 기록 > 사용자 확인 필요"에 있다.

## 역할 간 인계

- 인계일·다음 담당·승인 범위: 2026-11-28, tester. 사용자 "회차 1 시작"(2026-11-28)이 승인한 R01~R09·R08a·R11·R12·R13.
- 변경 파일: 아래 "개발 기록 > 변경 파일". 기준 커밋은 5166949이고 coder 커밋 해시는 메인이 적는다.
- 이미 확인한 조건: 개발 기록의 "기본 검증". 미확인은 그 표의 NOT_RUN과 "미실시" 절.
- 다음 행동: tester는 같은 버전에서 Plan "확인 기준"의 V01~V11a를 실행한다(스크린샷 최대 5장).
- Maker 최종 관찰 모드·담당·사용 종료 여부: 편집 모드(`maker_get_current_map` = map01, mode edit, 2026-11-28 확인). Play 아님. coder의 Maker 사용은 끝났다.

## 감독·인계 기록

(메인 조율 채팅이 채운다.)

## 개발 기록

### 2026-11-28 coder

#### 시작 확인

- 작업 트리: `.pipeline/.../run.md`만 메인 수정(수정하지 않음). 기준 5166949.
- `maker_get_current_map` = map01 / `0a0972ef-ad23-4e24-af63-afbd53120c1d`, mode edit. `map/map01.map`의 루트 엔티티 id와 일치, `MapBuilder.read().getTileMapMode()` = 0(MapleTile). 플레이어 Body는 `RigidbodyComponent`.
- `map/map01.map` SHA-256(작업 전·후 동일, 이번에 의도해서 고치지 않음): `22b6acbf8163ca880c30a4b2597a4b043954ba75d147e019660cb0d58de4987e`.

#### 사망 모습 사전 확인 (Plan 절차 2, 스크린샷 1)

- 코드 변경 전, Play에서 서버 프로브로 `RespawnDuration`을 크게 한 뒤 `PlayerComponent:ProcessDead`로 사망시켰다(`pc.Hp = 0`만으로는 엔진이 사망 처리하지 않는다. 사망은 `ProcessDead` 또는 네이티브 피격 경로에서만 일어난다).
- 14초 넘게 `StateComponent` = `DEAD`, 아바타 `ActionState` = `Dead`가 유지됐다. `RespawnTime`은 약 1억 초 뒤로 잡혀 자동 부활이 막혔다. 즉 **자동 부활만 막으면 기존 엔진 기본 `DEAD` 모습이 그대로 유지된다**(새 애니메이션을 연결하지 않았다). 서버 `Respawn()`을 부르면 즉시 `Hp = MaxHp`, 한 프레임 뒤 `IDLE`, `RespawnPosition` 우선으로 선다.
- 스크린샷: `<Maker 스크린샷 폴더>/maker_play_20261128_124604_260.png`. 사망한 아바타가 서 있는 흰 몸(유령 같은 모습)으로 보이고 누워 있는 자세는 아니다. 이 외형이 "쓰러진 모습"으로 충분한지는 사용자 판단이 필요하다.
- 기존 세팅 목록(애니메이션 규칙): 플레이어 ActionSheet GUARD→alert·ATTACK→attack·MOVE→walk, DEAD는 엔진 기본(`StateToAvatarBodyActionSheet` 키 `DEAD` → `dead`). 이번에 어떤 것도 추가·변경하지 않았다. 사용자가 다른 동작(예: 누운 모습)을 원하면 후보를 찾아 기존 목록과 함께 다시 묻는다.

#### 변경 파일 (제품, 커밋에 넣을 것)

| 파일 | 요지 |
| --- | --- |
| `RootDesk/MyDesk/Managers/MonsterManager.mlua` | 전투 수명(R01·R02·R03·R04·R05·R12). 상태 `BattlePhase`(READY·ACTIVE·ENDED)·`BattleId`·`BattleResult`(@Sync), 전투 id = `userId-순번`(진행 진입 때 발급), `EvaluateBattle`(승패 한 번 확정, 같은 판정 순간 양쪽 불능이면 패배 우선), `EndBattle`(정산 호출·대결 쌍 해제·패배 시 몬스터 Home 복귀), `UpdateResult`/`ShowResult`(결과 표시 시점: 승리는 die 마지막 프레임 고정 뒤, 패배는 즉시), `RequestRestart`(Server RPC, 요청자·종료·표시됨·id 일치·진행 중 아님 검증)·`RestartBattle`(새 몬스터를 먼저 스폰, 실패하면 결과 유지 / 플레이어 부활·최대 HP / 새 전투 준비), `AbortBattle`(대결 상대가 사라지면 승패·정산·결과 없이 READY), `DoSpawn`이 boolean 반환·레벨 표 무효면 거부·`KillExp`·이름 보관. `BattlePos2` 속성 추가(기본값 = 맵의 BattlePos2 id) |
| `RootDesk/MyDesk/Player/PlayerLevelComponent.mlua` (새) | R07·R08·R08a·R09. Level·Exp·RequiredExp @Sync(Play 동안만), `Settle`(전투 id당 1회·이월·다단·최고 레벨 버림, 기록 한 줄: battleId·runId(비움)·result·monsterKey·killExp·grantedExp·level/exp 전후), `GetRecord`, 결과 표시용 `ShowBattleResult`(Client RPC, 팝업·레벨업 토스트). 클라이언트는 정산을 부를 수 없다(ServerOnly) |
| `RootDesk/MyDesk/Catalog/PlayerLevelCatalog.mlua` (새) | `PlayerLevelData` 로드·검증(Level 연속·최고 레벨 행만 RequiredExp 빈 칸·나머지는 양의 정수). 무효면 경고 1회, 스폰 거부 |
| `RootDesk/MyDesk/Catalog/CombatRuleCatalog.mlua` | `MonsterStatData`에 `KillExp` 열(0 이상 정수, 빈 칸은 default 행) 검증, 새 열 종류 `nonnegint`, [VRF] 로그에 KillExp |
| `RootDesk/MyDesk/DataSet/MonsterStatData.csv` | `KillExp` 열 추가(`default`=0, `mushmom`=120, 기존 값 불변, BOM·CRLF 유지) |
| `RootDesk/MyDesk/DataSet/PlayerLevelData.csv` / `.userdataset` (새) | Plan Q4 값 그대로(1~4레벨 100·150·200·250, 5레벨 빈 칸). userdataset CoreVersion 26.11.0.0(`Environment/config`), EntryKey UUID 새로 생성, `serveronly` true |
| `RootDesk/MyDesk/Monster/MonsterAttackMotion.mlua` | `IsDieFinished`(승리 결과 표시 시점), `BeginHomeReturn`(기본 = 지금 자리에서 stand), die 고정 안 하는 경우 `dieNoFreeze` 표시 |
| `RootDesk/MyDesk/Monster/OrangeMushroom/OrangeMushroomAttack.mlua` | `BeginHomeReturn`(Q15 가: 이미 Home이면 바로 stand, 아니면 기존 복귀 점프(jump 클립) 뒤 stand, Home을 못 잡았으면 제자리 stand), ATTACK 상태가 아니어도 패배 뒤 복귀 점프는 이어짐(DEAD면 중단) |
| `RootDesk/MyDesk/Player/PlayerHealthComponent.mlua` | `RespawnDuration` = 100000000으로 자동 부활 억제(R03 a). 부활은 "다시 전투"의 서버 요청에서만 |
| `RootDesk/MyDesk/UI/UIPopup.mlua` | `OpenResult`·`OnClickResult`·`UpdateResult`·`ResetResult`·`DisconnectResult`·`GetResultManager` 추가. 정지 요청 없이 같은 팝업 모양을 연다(버튼은 "다시 전투" 하나, 취소 버튼 숨김). 입력 차단 출처 "result". 전투 중 정지 팝업 경로(`Open`)는 그대로(결과 팝업이 열려 있으면 거부만 추가). 결과 팝업일 때만 패널을 `ResultPanelOffsetY`(기본 230 UI px)만큼 위로 올림 |
| `RootDesk/MyDesk/UI/CombatHpBarController.mlua` | R13: 플레이어·몬스터 HP 문자 0 하한(바는 기존에 이미 0~1 클램프) |
| `Global/DefaultPlayer.model` | `script.PlayerLevelComponent` 추가(ModelBuilder). 빌더가 숫자 표기(1 → 1.0)와 파일 끝 줄바꿈을 정규화했다(값은 같음) |
| `RootDesk/MyDesk/Catalog/PlayerLevelCatalog.codeblock`, `RootDesk/MyDesk/Player/PlayerLevelComponent.codeblock` | Maker Refresh가 새 스크립트용으로 생성(직접 만들지 않음) → `[code]` 커밋에 포함 |

Plan 표와 달리 건드리지 않은 것: `PlayerStateControl.mlua`(`SetInputBlocked(…, source)`가 이미 임의 출처를 받아 새 출처 "result"를 코드 변경 없이 쓴다), `ui/PopupGroup.ui`·`ui/ToastGroup.ui`(UIBuilder로 열람만, 쓰지 않음), `map/map01.map`.

#### 설계 메모 (tester·reviewer 참고)

- 승패 확정은 `MonsterManager.EvaluateBattle`이 `RefreshDuelPlayer` 맨 앞(및 `OnUpdate`)에서 한 번 한다. 플레이어 `Hp ≤ 0` 또는 `IsDead`면 패배(몬스터도 불능이면 `simultaneous=true`, EXP 0), 아니면 몬스터 불능이면 승리. 먼저 관찰한 쪽이 결과이고 종료 뒤에는 다시 확정하지 않는다(`BattlePhase`가 ENDED로 바뀐 뒤 `EndBattle`은 ACTIVE에서만 동작).
- 종료(ENDED) 동안 `RefreshDuelPlayer`가 새 대결 쌍을 세우지 않아 `CurrentPlayer`가 nil이다. 그래서 몬스터는 공격을 시작하지 않고(`GetDuelPlayer` nil) 플레이어 공격은 대상이 없다(`GetOpponent` nil).
- 결과 팝업은 `PlayerLevelComponent:ShowBattleResult`(Client RPC)로 열린다. 서버가 정산 기록 값만 인자로 넘긴다. 같은 전투를 다시 보내면 팝업이 새로 열리지 않고(`opened=false`) 토스트도 한 번만 난다.
- "다시 전투" 클릭은 서버 요청만 보내고, 팝업은 동기화된 `BattleId`가 이 팝업의 전투 id에서 바뀐 것을 본 뒤 닫는다(요청 응답이 1초 없으면 다시 누를 수 있다).
- `RestartBattle`은 새 몬스터 준비 중 애니메이션 클립 동기 로드로 한 프레임 이상 걸린다. 그 사이 같은 요청이 끼어들어 두 번 스폰하는 것을 처음에 관찰해 `_T.restarting` 가드를 넣었다(두 번째는 `reason=busy`로 거부).
- 승리 결과 표시는 첫 구현에서 die 클립 동기 로드 중(고정 시각이 아직 없을 때) 너무 일찍 열렸다. `IsDieFinished`가 "die 클립이 있는데 시작·고정 전이면 미완료"로 보도록 고쳤고, 수정 뒤 `Battle result send` 시계 5.001 ≥ `MonsterDie freeze` 시계 4.985로 확인했다.

#### 기본 검증 (Maker MCP 실제 근거, 한 개발 주기 안에서 여러 Play)

빌드: 마지막 `maker_refresh_workspace` 뒤 `maker_build_logs`의 `Error`·`Warn` 검색 0건(전체 로그는 기존 Info `LIA-1113/1114/1115`가 많다). Play 중 `maker_console_logs`의 `LEA-`·`attempt to` 0건, 새 Warning은 V08에서 일부러 낸 데이터 경고뿐.

| 기준 | 결과 | 근거(요약) |
| --- | --- | --- |
| V01 승리 1회 | PASS(자연 공격 일부, 마지막 타는 프로브) | 자연 공격 `RequestChangeState("ATTACK")`(입력 수락 지점 호출)로 HP 100→0, `Battle end … VICTORY` 1회, `Settle … killExp=120 granted=120 before=Lv1/0 after=Lv2/20 records=1`. 정산 전까지 Level·EXP 불변(`before`가 Lv1/0). 팝업은 die 고정(clock 4.985) 뒤 5.001에 열림. 같은 전투에 정산·결과 1회씩 |
| V02 패배 1회 | PASS(자연 사망 1회 + 프로브 사망 2회) | 자연 사망(몬스터 공격 9타): `DEFEAT`, 정산 `granted=0 before=Lv2/20 after=Lv2/20`, 사망 6초 뒤 `dead=true state=DEAD`(자동 부활 없음), 몬스터 `IDLE`·x=3.000(= Home)·`MonsterHome return start fromX=0.750 homeX=3.000 duration=0.500`, `CombatPause abort` 0건, 결과 표시 동안 새 공격 0 |
| V03 동시 전투 불능 | PASS(프로브) | 플레이어 `Hp = 0` 설정 뒤 같은 호출에서 몬스터 `ApplyDamage` → `DEFEAT simultaneous=true`, `Settle … granted=0`, 결과 1개 |
| V04 중단 | 일부 PASS | Play 중(ACTIVE)·결과 팝업이 열린 채 Stop → 다음 Play가 정상(Lv1·새 전투 id 1, 이전 팝업·입력 차단 없음, Stop 뒤 `Settle`·결과 로그 0). 정지 프로브 중 Stop과 실제 맵 이탈은 NOT_RUN |
| V05 중복 지급 방지 | PASS | 같은 id로 `Settle` 2회 → 둘 다 nil, `Settle duplicate ignored`, Level·EXP·기록 수 불변. `ShowResult` 2회 → `opened=false`·팝업 추가 없음. 클라이언트 `RequestRestart` 2회 연속 → 첫 번째만 `accepted`, 두 번째 `rejected reason=busy`(가드 추가 뒤). 첫 구현에서는 둘 다 받아 스폰이 두 번 일어났다가 가드를 넣어 고쳤다 |
| V06 다시 전투 반복 | PASS | 승리 → 다시 전투(1), 패배 → 다시 전투(2), 프로브 승리 → 다시 전투(3), 프로브 패배 → 다시 전투(4)까지: 매번 새 전투 id(`-1`→`-2`→…), 몬스터 1개(`GetChildComponentsByTypeName` 개수 1)·HP 100, 플레이어 HP 100·위치 (0.00, 0.58)·`IDLE`(패배 뒤 `wasDead=true`로 부활), Level·EXP·기록 유지, 입력 차단 해제 |
| V07 Level 계산 | PASS(프로브) | 정확히 필요량(Lv1/0+100 → Lv2/0), 1 초과(+101 → Lv2/1), 이월(Lv1/50+100 → Lv2/50), 다단(Lv1/0+400 → Lv3/150), Lv4→Lv5(Lv4/200+120 → Lv5/0, granted 50), Lv5 승리(granted 0). 기록 Before·After 일치 |
| V08 데이터 오류 | PASS | KillExp 빈 칸 → default 행 값 0으로 로드·스폰. KillExp `1.5` → `MonsterStatData invalid KillExp` 경고 1회·`spawn refused reason=stats`. 레벨 표 열 누락(`RequiredExp`→`NeedExp`) → `PlayerLevelData missing or required columns missing`·`reason=levelTable`. Level 빈틈 → `PlayerLevelData Level gap`. 잘못된 수(`abc`) → `PlayerLevelData invalid RequiredExp`. 임시 변경은 모두 원 바이트로 복원, 복원 뒤 SHA-256 일치(`MonsterStatData.csv` `397e8693b0d5c0d341f4e46c820cbb29873244d9148b44934ebbf272868aecb9`, `PlayerLevelData.csv` `a16dc31da272c6730739fd6d6452a7dd803fe11f1f2834b8c735a7b4c84daf78`), 복원 뒤 정상 로드 |
| V09 HP 표시 하한 | PASS | 자연 사망에서 서버 `Hp = -8`, 클라이언트 HP 문자 `0 / 100`(스크린샷으로도 확인). 피해 숫자 쪽은 건드리지 않음 |
| V10 2단계 회귀 | 일부 PASS | 자연 공격 1회: `HitEvent` 10개 합 10 = 몬스터 HP 감소 10, die 시작 로그가 몬스터당 1회·마지막 프레임 고정. 예고·대응, ×2.2 반격, 슬로우·그로기, 정지 프로브·사망 우선은 이번에 실행하지 않았다(NOT_RUN, tester가 확인) |
| V11a 빌드·로그 | PASS | 위 "빌드" 참고 |

#### 스크린샷 (상한 4장 중 4장 사용)

1. 사망 모습 사전 확인: `.../maker_play_20261128_124604_260.png`
2. 승리 결과 팝업(패널이 가운데, 올리기 전 레이아웃): `.../maker_play_20261128_125202_338.png`
3. 패배 결과 팝업(HP `0 / 100`, 올리기 전 레이아웃): `.../maker_play_20261128_125318_295.png`
4. 레벨업 토스트 + 패널을 올린 최종 레이아웃(토스트 지속을 프로브로 12초로 늘려 촬영, 아래 "사용자 확인 필요" 2번): `.../maker_play_20261128_125535_341.png`

(경로 앞부분은 모두 `<Maker 스크린샷 폴더>/`.)

#### 사용자 확인 필요

1. **사망 모습**: 위 사전 확인대로 엔진 기본 `DEAD` 모습이 유지되지만 흰 유령 같은 서 있는 모습이다. "쓰러진 채"로 충분한지 V11 2번에서 봐야 한다. 부족하면 새 애니메이션이 필요하며, 연결 전에 기존 세팅 목록(위)과 후보를 사용자에게 보여 주고 묻는다.
2. **결과 팝업 위치**: 기존 팝업 패널은 화면 가운데를 가려 플레이어·몬스터가 안 보였다(스크린샷 2·3). V11 2번(몬스터가 처음 자리에서 서 있음)을 사용자가 볼 수 있도록 결과 팝업일 때만 패널을 230 UI px 위로 올렸다(`UIPopup.ResultPanelOffsetY`, 0이면 이전 위치). 이는 Plan에 없는 표시 조정이므로 마음에 들지 않으면 값을 0으로 되돌린다. 뒤의 어두운 배경(알파 0.6)은 그대로다.

#### 미실시·남은 것

- 실제 키보드 `W` 입력 1회만 실행했고, 나머지 공격은 같은 입력 수락 지점(`PlayerStateControl:RequestChangeState`)을 프로브로 불렀다. 방향키·WASD·화면 버튼 전체 입력 차단은 tester가 본다(결과 팝업이 열릴 때 `InputBlocked=true`, 로그 확인만 함).
- 치명타 직전까지 Level·EXP 불변과 치명타 뒤 남은 타격·HitEvent가 더 오는 경우의 중복 정산(V01 세부)은 프로브(`ApplyDamage` 1회)와 자연 공격으로만 봤다. 남은 타격 이후 정산 1회는 `settled[battleId]`가 막는다(소스 근거).
- 모바일·실기기 터치, 정지 프로브 중 Stop, 실제 맵 이탈, 재접속, 다중 접속은 NOT_RUN 예정(Plan).
- 실패한 시도: ① `pc.Hp = 0`만으로 사망시키려던 것(엔진이 사망 처리하지 않음 → `ProcessDead` 사용). ② 첫 구현의 "다시 전투" 중복 수락(가드 추가). ③ 첫 구현의 승리 결과 표시 시점(`IsDieFinished` 수정).

#### Maker 재저장·범위 밖 변경

- 이번 범위가 아닌 파일의 Maker 재저장은 관찰되지 않았다(`git status --porcelain`로 확인: `ui/*.ui`·`map/map01.map`·다른 `.userdataset`·`Global/common.gamelogic` 변경 없음). 기존 `.userdataset`의 CoreVersion 26.10.0.0은 그대로다.
- `Global/DefaultPlayer.model`은 ModelBuilder 정규화로 diff가 크다(숫자 표기 `1` → `1.0` 등, 값은 같음).

#### tester에게 넘길 주의점

- Console 로그는 Play 사이에 지워지지 않는다(`maker_clear_logs` 금지). 로그를 읽을 때 `search`를 구체적으로 쓰고 시각을 확인한다. 전투 id는 Play마다 `userId-1`부터 다시 시작한다.
- 사망 프로브: `pc.Hp = 0`만으로는 사망하지 않는다. 서버(`server_main`)에서 `pc.Hp = 0` 다음 `pc:ProcessDead(pc.UserId)`를 쓴다. V03은 같은 호출에서 `pc.Hp = 0` → 몬스터 `health:ApplyDamage(math.floor(health.Hp))` 순서로 한다.
- 같은 컨텍스트의 새 `maker_execute_script`는 이전에 돌던 스크립트(`wait` 루프)를 멈춘다.
- "다시 전투" 버튼은 실제 마우스 클릭이 동작했다(`maker_mouse_input`). 올리기 전 레이아웃에서는 시뮬레이터 좌표 (958, 401)이었고, 패널을 올린 최종 레이아웃에서는 대략 (958, 631)이다(1920x1080, 왼쪽 아래 원점). 스크린샷으로 좌표를 다시 확인한다.
- 레벨업 토스트는 기본 2초 남짓이라 촬영이 어렵다. 시험할 때만 클라이언트 프로브로 `_UIToast.duration = 12`를 써도 된다(Stop하면 원래대로).
- 서버 `Respawn()`은 `Hp = MaxHp`를 즉시 채우고 `IsDead()`는 한 프레임 뒤에 풀린다. 다시 전투 직후 한 프레임은 `dead=true`일 수 있다.
- 결과 팝업을 연 채 Stop해도 입력 차단·UI가 남지 않는다(`UIPopup.OnEndPlay` → `ResetResult`).

## QA 기록

(tester가 채운다.)

## 리뷰 기록

(reviewer가 채운다.)

## 완료 시 이관할 내용

- Features: 3단계 회차 1 결과(전투 수명 상태, 승리·패배 정산·결과 팝업, 다시 전투 임시 경로, Level·EXP 표 값).
- Plans: 회차 2(R10 HUD, 레벨업 연출 Q8·Q9), `BattleResult-T01`(다시 전투 임시 경로 대체), 4단계 회수·runId, 실제 맵 이탈·정지 프로브 중 Stop(V04 NOT_RUN) 추적.
