# BattleResult — 임시 작업 기록

- 연결 Plan: [3단계 Plan](../Plans/3_BattleResult.md) (FeatureKey BattleResult, 회차 1 = R01~R09·R08a·R11·R12·R13, 회차 2 = R10·레벨업 연출, 2-2 = R10 보완 ①②·R15 ①②, 2-3 = R10 보완 ③·R15 보완 ③④)
- 연결 run: `.pipeline/20261120-stage3-battle-result/run.md`
- 상태·갱신일: **회차 1 종료**(2026-11-28, READY — 사용자 V11 수락, 대상 `[code]` ee9cb9e, 트리 f641f341). **회차 2 종료**(2026-11-29, READY — 사용자 V11(2-3b) "모두 괜찮음"으로 회차 2 전체 수락). 회차 2 `[code]`(모두 로컬, 회차 종료 커밋 때 push): 3dd0cb6(2) → 487b5e7(2-2) → a592baf(2-3) → fff90a2(2-3a) → 778871c(2-3b, 트리 a2da6130). 각 차수 tester PASS(결함 0) → reviewer WAITING(제품 결함 0) → 사용자 V11 수락. 3단계 요구는 모두 완료이고 3단계 완료 판정은 사용자 결정이다
- 삭제 조건: 3단계 회차 1·2 완료 후 필요한 결과는 Features에, 미완료 추적은 Plans에 이관하고 링크를 정리한 뒤 삭제. 이관은 2026-11-29 끝냈다(아래 "완료 시 이관할 내용"). 삭제 여부는 메인이 사용자에게 묻는다(그 전에는 삭제하지 않음)

## 현재 재개 지점

회차 1을 끝냈다(coder → `[code]` 98fc391 → 사용자 승인으로 문서 경로 2줄만 고친 ee9cb9e, 제품 blob 동일 → tester FAIL 0 → reviewer WAITING 결함 0 → 사용자 V11 "모두 좋음"). 회차 1 결과는 [3단계 Feature](../Features/3_BattleResult.md), 사용자 결정·추적(T01~T06)은 [3단계 Plan](../Plans/3_BattleResult.md)의 "회차 1 결과"·"추적"에 옮겼다. 아래 회차 1 개발·QA·리뷰 기록은 근거로 남긴다.

회차 2(R10 Level·EXP HUD, 레벨업 연출)는 아래 "회차 2 개발"·"회차 2 QA"·"회차 2 리뷰"까지 끝났고, 2026-11-28 사용자 V11 1~5를 수락했다. 수정 회차 2-2(EXP 막대 노랑·Lv 글자, 플레이어 HP 왼쪽 아래, 몬스터 HP 위 가운데 보스형)도 "회차 2-2 개발·QA·리뷰"까지 끝났고 2026-11-28 사용자 V11(2-2) 1~5를 수락했다(결과는 Plan "회차 2-2 결과", 이름 출처 위험은 Plan 추적 T08). 수정 회차 2-3(Lv 라벨 3배, 초상, 이름·초상 출처 묶기)과 그 초상 틀 수정 2-3a·2-3b도 아래 각 개발·QA·리뷰 절까지 끝났고, 2026-11-29 사용자 V11(2-3b) "모두 괜찮음"으로 회차 2 전체를 수락했다. 회차 2 결과는 [3단계 Plan](../Plans/3_BattleResult.md) "회차 2 결과"와 [3단계 Feature](../Features/3_BattleResult.md), 남은 위험은 Plan "추적"(T06~T09)으로 옮겼다. 3단계에 남은 요구·회차는 없다. 다음 AI 담당 작업은 없다(3단계 완료 판정과 이 기록·run 정리 여부는 메인이 사용자에게 묻는다).

## 역할 간 인계

- 인계일·다음 담당·승인 범위: 2026-11-29 planner 회차 2 마감 정리(문서만). 다음 담당 없음. 남은 승인 범위 없음.
- 대상 Plan/요구 ID·변경 파일/버전: 회차 1 R01~R09·R08a·R11·R12·R13 완료(대상 ee9cb9e). 회차 2 R10·레벨업 연출(3dd0cb6), 2-2 R10 보완 ①②·R15 ①②(487b5e7), 2-3 R10 보완 ③·R15 보완 ③④(a592baf), 2-3a(fff90a2)·2-3b(778871c, 트리 a2da6130) 초상 틀 수정 모두 AI 확인·사용자 V11 수락. 변경 파일은 각 회차 개발 기록의 "변경 파일".
- 이미 확인한 조건·미확인: QA·리뷰 기록과 [Feature NOT_RUN](../Features/3_BattleResult.md#반영-결과확인-범위).
- 다음 행동: 메인이 회차 종료 `[review]` 커밋·push, 사용자에게 3단계 완료 판정과 이 기록·run 삭제 여부를 묻는다. 다음 단계는 자동으로 시작하지 않는다.
- Maker 최종 관찰 모드·담당·사용 종료 여부: 2-3b tester 종료 때 편집 모드(2026-11-29, `maker_get_current_map` mode edit, map01, 사용 종료). 그 뒤 reviewer·planner는 Maker를 쓰지 않았다. 현재 연결 상태로 간주하지 않는다.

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

### 회차 2 개발 (2026-11-28 coder)

대상 범위: R10(Level·EXP HUD), R11 중 레벨업 연출. 사용자 확정 선택: Q8 (가) simplefantasy `Slider_HP_01`, Q9 이펙트 (가) `LevelUp_Fast`·소리 (가) `AchievmentComplete`, Q17 (가) 정산 순간, Q18 (가), 스크린샷 coder 3. 기준 버전: 커밋 23daab0 + 작업 트리의 미커밋 문서(Plan·로드맵·run). 정산 기록·EXP 계산·회차 1 동작은 바꾸지 않았다.

#### 시작 확인

- `maker_get_current_map` = map01 / `0a0972ef-ad23-4e24-af63-afbd53120c1d`, mode edit(이전 담당 사용 없음). `MapBuilder.read("map/map01.map").getTileMapMode()` = 0(MapleTile). 플레이어 Body는 `RigidbodyComponent`(회차 1 확인).
- `map/map01.map`은 이번에 고치지 않았다(작업 전·후 `git status`에 없음). 커밋 blob `cb3cf573ee153a0036a832eaa2735cb62c7140e3`, SHA-256 `fea8f278fd912a7d820d1ea2f8be3303f8a552ca77af9859f5cd9b365b113062`(2026-11-28 [ops] 23daab0 재저장 반영 값).
- `ui/DefaultGroup.ui`·`ui/PopupGroup.ui`·`ui/ToastGroup.ui`는 열람만 했다(UIBuilder `getComponent`).

#### 변경 파일 (제품, 커밋에 넣을 것)

| 파일 | 요지 |
| --- | --- |
| `RootDesk/MyDesk/UI/LevelExpHudController.mlua` (새) | `@Logic`, 클라이언트 전용(메서드마다 `@ExecSpace("ClientOnly")`). 로컬 플레이어(`_UserService.LocalPlayer`)의 `PlayerLevelComponent` `@Sync` `Level`·`Exp`·`RequiredExp`를 읽기만 한다. 셋 중 하나가 바뀔 때마다 셋을 함께 다시 읽어 "Lv.N"·"EXP a / b"와 채움 너비(최대 544 × 비율 0~1 클램프)를 다시 그린다. `RequiredExp` = 0이면 나눗셈 없이 "MAX"와 가득 찬 막대. `[VRF] LevelExpHud draw …` 로그. 아래 "설계 메모" 1번 |
| `RootDesk/MyDesk/UI/LevelExpHudController.codeblock` | Maker Refresh가 만듦(직접 만들지 않음) → `[code]` 커밋에 포함 |
| `ui/CombatScreen.ui` | UIBuilder로 루트 아래 새 부모 `LevelExpHud`(bottom-center, 690×40, 아래에서 36 UI px) 추가: `Level`(글자 "Lv.1", #FFFFFF@24), `Bar`(Slider_HP_01 Img_BG, 560×32 Sliced, 색 #FFFFFF) → 자식 `Fill`(Img_Bar, 왼쪽 기준 너비 변경 Sliced, 높이 16, 색 #FFFFFF, 처음 너비 0)·`Value`(글자 "EXP 0 / 100", #FFFFFF@24). 기존 23개 엔티티는 바꾸지 않음(`git diff --stat` 삭제 0줄). 컨트롤러 바인딩 3개(`levelText`·`valueText`·`fillTransform`)는 `write({ bind })`로 주입. `ui_lint` clean |
| `RootDesk/MyDesk/Player/PlayerLevelComponent.mlua` | `Settle` 끝(기록·값 갱신·로그 뒤)에서 `level > levelBefore`일 때만 새 `PlayLevelUpFx`를 한 번 부름(여러 레벨이 올라도 한 번). `PlayLevelUpFx`(ServerOnly): `_CombatRuleCatalog:GetPlayerActionFx("levelup")` → `_EffectService:PlayEffectAttached`(플레이어에 붙여 재생) → `PlayMonsterSound("levelup", …)`(가드와 같은 소리 경로). 행이 없으면 연출만 건너뛴다. EXP 계산·기록·`ShowBattleResult`(토스트)는 그대로 |
| `RootDesk/MyDesk/DataSet/PlayerActionFxData.csv` | `levelup,d92f2ec742d94285af771d33086773d3,dbb38b4f04044499906bd7a2ca9c4d7c` 한 행 추가(BOM·CRLF 유지, 새 열 없음). `.userdataset`은 Maker가 다시 저장하지 않았다(변경 없음) |
| `Docs/ProjectSkill/Engineering/AssetList.md` | "3단계 회차 2 에셋" 4행(막대 배경·채움, 레벨업 이펙트·소리) |

#### 설계 메모 (tester·reviewer 참고)

1. **동기화 기본값 가드.** 첫 Play 때 `@Sync` 값이 도착하기 전 기본값(Lv1·EXP 0·필요량 0)이 한 번 "MAX"·가득 찬 막대로 그려졌다(`[VRF]` `draw level=1 exp=0 required=0 … MAX` 1줄). 그래서 `level <= 1 and exp == 0 and required == 0`이면 그리지 않는다(표에서 Lv1은 최고 레벨일 수 없다). 고친 뒤 Play 시작 로그는 `Lv.1 | EXP 0 / 100` 1줄이다. 참고: 이전 Play의 첫 줄(`MAX`)이 콘솔에 남아 있다(로그를 지우지 않았다).
2. **붙여 재생(플레이어를 따라감).** `_EffectService`에는 고정 위치 `PlayEffect`(가드가 사용)와 부모 엔티티에 붙는 `PlayEffectAttached`(`Environment/NativeScripts/Service/EffectService.d.mlua`)가 있다. 정산 순간에는 플레이어가 die 중에도 움직일 수 있어 고정 위치면 이펙트가 제자리에 남는다. 그래서 `PlayEffectAttached(clip, 플레이어 엔티티, (0,0,0), 0, (1,1,1), false)`로 붙였다. 스크린샷(아래 3)에서 이펙트가 플레이어 발 위치를 중심으로 나왔다. 크기 1배(원본 596×649 px = 약 6×6.5 월드 단위)로 화면 높이의 약 40%를 덮는다 — 이펙트 크기는 사용자 V11 항목이다.
3. **연출 시점 = 정산 순간.** `Settle`(승리 확정 순간, 머쉬맘 HP 0, die 재생 시작)에서 부른다. 결과 팝업은 그 뒤 die가 끝나면 열린다. HUD 값은 `@Sync`가 바뀌면 바로 그려진다(같은 초에 `[VRF] LevelExpHud draw`).
4. 소리는 서버가 `_SoundService:PlaySound(…, 플레이어 userId)`로 그 플레이어 클라이언트에만 재생한다(기존 `PlayMonsterSound`). coder는 소리를 직접 듣지 못했다(재생 호출 로그만 확인).
5. 막대 채움은 Sliced + 너비 변경(Filled 아님). 스크린샷에서 늘어난 모양 이상은 보이지 않아 Tiled로 바꾸지 않았다. 글자는 테마 문서의 `Text_Level`·`Text_Value` 짝(#FFFFFF@24, 외곽선 없음)을 그대로 썼다. 채움 부품 원래 색이 빨강 계열이라 EXP 막대가 빨갛게 보인다(Q8 (가) 선택 결과, 색 #FFFFFF 명시).

#### 기본 검증 (Maker MCP 실제 근거, 한 Play 주기: 첫 Play에서 설계 메모 1을 발견해 고친 뒤 다시 한 번 Play)

빌드: 마지막 `maker_refresh_workspace` 뒤 `maker_build_logs` `error`·`warn` 검색 각 0건. Play 중 `maker_console_logs`의 `LEA-`·`attempt to`·`Warning` 검색 0건.

| 기준 | 결과 | 근거(요약) |
| --- | --- | --- |
| V12 HUD 처음 값 | PASS | Play 시작 `[VRF] LevelExpHud draw level=1 exp=0 required=100 ratio=0.000 width=0.0 text=Lv.1 \| EXP 0 / 100`. 스크린샷 1: 화면 아래에 "Lv.1"과 막대 안 "EXP 0 / 100", 십자 버튼·채팅과 겹치지 않음 |
| V13 정산 반영 | PASS(프로브 킬) | 실제 키 W 1회 뒤 몬스터 HP 93, 그 동안 HUD draw 로그 없음(불변). `ApplyDamage`로 처치 → `Settle`·`[VRF] LevelExpHud draw level=2 exp=20 required=150 ratio=0.133 width=72.5` 같은 초(18:10:13, 결과 전송 18:10:14보다 앞). 두 번째 승리 Lv2/140, 세 번째 승리 Lv3/110/200. 패배(`ProcessDead`): 서버 값 2/140/150 그대로, HUD draw 로그 없음 |
| V14 레벨업 연출 1회 | PASS | `[VRF] LevelUp fx id=… level=a->b`가 정산마다: 전투 1(1→2) 1회, 전투 2(레벨업 없음) 0회, 전투 3(패배) 0회, 전투 4(2→3) 1회, 프로브 다단 `Settle`(1→3, killExp 400) 1회, 프로브 Lv4→Lv5 1회, 프로브 Lv5 승리(grantedExp 0) 0회. 같은 전투 결과 다시 열기 2회(`ShowResult`)는 `opened=false`·연출 로그 0·토스트 추가 없음. "다시 전투" 클라이언트 요청 3회 모두 새 id·새 머쉬맘·Level 유지. `LevelUp effect serial=…`와 `sfx kind=levelup` 로그 짝 확인. 레벨업 토스트 로그 2회(전투 1·4, 회차 1과 같음) |
| V15 최고 레벨 | PASS | 프로브 Lv4/EXP 200 → 승리 `after=Lv5/0 granted=50` → HUD `draw level=5 exp=0 required=0 ratio=1.000 width=544.0 text=Lv.5 \| MAX`. 이어서 Lv5 승리 `Settle` `granted=0`·연출 0·오류 0. 스크린샷 3에서 "Lv.5", 막대 가득 "MAX" 확인 |
| V16 배치·테마 | PASS(자체) | UIBuilder로 사각형을 읽어 계산(1920×1080 중앙 원점): HUD 부모 [-345,-504,345,-464], 십자 버튼 아래 끝 y=-430, 공격 버튼 [-70,-270,70,-130], HP 바·BattleSignals·UIChat [-940,69,-242,508] 모두 겹침 0(모바일 전용 `DefaultGroup` 버튼·조이스틱 포함 0). `ui_lint` clean(L011 정보만). 한 화면 한 테마: 십자 버튼과 같은 simplefantasy. 글자 짝은 `Text_Level`/`Text_Value` #FFFFFF@24 그대로. 부품 색 #FFFFFF 명시 |
| V17 회귀 | 일부 PASS | 실제 W 입력 1회로 몬스터 HP 감소 확인, 결과 팝업이 열린 동안 실제 W·D 입력 후 서버 상태 `IDLE`·x 0.000 유지(입력 차단), 다시 전투 3회·패배 1회·정산 1회씩·die 후 결과 팝업(전송 로그) 정상. **하지 않은 것(tester가 본다):** 예고·대응·패링 반격 ×2.2, 피해 합 = HP 감소 10타 전수, 슬로우·그로기, 정지 프로브, 동시 불능 프로브 |
| V11a 빌드·로그 | PASS | 위 "빌드" 참고 |

#### 스크린샷 (상한 3장 중 3장 사용)

1. HUD 처음 값(전투 중): `<Maker 스크린샷 폴더>/maker_play_20261128_180945_246.png`
2. 처치 직후 HUD 변경(Lv.2, EXP 20 / 150, 붉은 채움 일부): `<Maker 스크린샷 폴더>/maker_play_20261128_181013_694.png`. 찍은 순간이 처치와 같은 초라 레벨업 이펙트는 아직 시작 전이었고 몬스터 쪽 피격 번쩍임만 보인다.
3. 레벨업 이펙트 크기·위치와 최고 레벨 MAX: `<Maker 스크린샷 폴더>/maker_play_20261128_181138_715.png`. 프로브로 Lv5(MAX)로 둔 뒤 `PlayLevelUpFx`를 반복 호출해 찍었고, 결과 팝업(전투 4)이 열려 있어 이펙트가 검은 덮개 아래로 어둡게 보인다(Plan 위험 항목의 그 상황을 일부러 본 것이 아니라 시험 순서 때문이다). **정산 순간 연출이 덮개 없이 밝게 보이는 모습은 coder가 스크린샷으로 확인하지 못했다**(사용자 V11 2번, tester 스크린샷 3장 중).

(경로 앞부분은 모두 `<Maker 스크린샷 폴더>/`.)

#### 사용자 확인 필요

1. **레벨업 이펙트 크기·위치·소리:** 1배 재생이 화면 높이의 약 40%를 덮는다(스크린샷 3). 크게 느껴지면 `LevelUp` 연출 배율(`PlayLevelUpFx`의 `Vector3(1, 1, 1)`)을 줄이는 작은 수정이다. 소리는 coder가 듣지 못했다.
2. **막대 모양:** Slider_HP_01 채움 원색이 빨강 계열이라 EXP 막대가 붉다(Q8 (가) 선택 결과). 글자는 외곽선 없이 흰색이라 밝은 배경 위에서 "Lv.N"이 얇게 보일 수 있다.

#### 미실시·남은 것

- 사람 손으로 머쉬맘을 10번 때려 치명타 직전까지 HUD가 그대로인지 보는 것: 실제 키 W 1회와 처치 프로브로 갈음했다(HUD 값은 서버 정산에서만 바뀌므로 전투 중 변화 경로가 없다).
- 모바일·실기기 안전 영역·터치, 다중 접속: NOT_RUN(Plan 예정).
- 시험 보조: 시각 확인용으로 `PlayLevelUpFx("TST-visual…", …)`를 서버 프로브에서 직접 호출했다(Play 안에서만, Stop으로 사라짐). 콘솔에 `TST-` id의 `LevelUp fx` 로그가 남아 있다. 실제 정산 id는 `<userId>-<순번>` 형식이라 구분된다.
- `maker_clear_logs`는 쓰지 않았다. 이 Play들 이전 로그가 콘솔에 남아 있다.

#### Maker 재저장·범위 밖 변경

- Maker 재저장으로 바뀐 범위 밖 파일 없음(`git status --porcelain`: 이번 변경 목록과 문서 3종뿐. `map/map01.map`·다른 `ui/*.ui`·`.userdataset`·`Global/*` 변경 없음).
- `ui/CombatScreen.ui`는 빌더 기록으로 diff가 크다(새 엔티티 5개 +783줄, 기존 엔티티 값 변경 없음).

#### 인계

- Stop → `maker_refresh_workspace` → `maker_get_current_map` mode edit(map01) 확인(2026-11-28). 이전 QA·리뷰(회차 1 98fc391)는 이 변경에 적용하지 않는다.
- tester가 볼 것: V12~V17(위 "하지 않은 것" 포함), 정산 순간 레벨업 이펙트가 덮개 없이 보이는 모습(스크린샷 3장 중), 소리가 나는지(로그 `sfx kind=levelup`), Lv5 "MAX", 다시 전투 뒤 HUD 값 유지, 이전 연출이 남지 않는지.

### 회차 2-2 개발 (2026-11-28 coder)

대상 범위: R10 보완 ①②(EXP 노랑·Lv 글자), R15 ①②(플레이어 HP 왼쪽 아래, 몬스터 HP 위 가운데 보스형). 사용자 확정: Q19~Q24 모두 (가), Q22 `#F7DA6F`, Q23 lvIcon 라벨 + 외곽선 숫자, 스크린샷 coder 2. 기준 버전: 커밋 3dd0cb6(트리 802df669089e7c787c0dfc4c5adc764f0e506b03) + 작업 트리 미커밋 문서. 제품 파일은 3dd0cb6과 같은 상태에서 시작했다. HP 값·0 하한·피해 규칙·정산·레벨업 연출은 바꾸지 않았다. 새 애니메이션·이펙트는 붙이지 않았다.

#### 시작 확인

- 한 번 API 한도로 중단된 뒤 재개한 구현이다. 재개 시 `maker_get_current_map` = map01 / `0a0972ef-ad23-4e24-af63-afbd53120c1d`, mode edit(Play 아님). 작업 트리의 `ui/CombatScreen.ui` 변경은 Maker 재저장으로 키 순서만 바뀐 8줄(`IgnoreMapLayerCheck` 위치)이었고, 중단 전 의미 있는 UI 변경은 없었다. 중단 전 coder 스크린샷도 없었다(Maker 스크린샷 폴더에 이번 Play 이전 새 파일 없음). 이 변경 위에 아래 구현을 했다.
- `MapBuilder`로 `TileMapMode`를 다시 읽지 않았다(이번 범위가 맵을 건드리지 않고 회차 2에서 0 확인). `map/map01.map`은 고치지 않았다. SHA-256 `fea8f278fd912a7d820d1ea2f8be3303f8a552ca77af9859f5cd9b365b113062`(작업 전·후 같음).
- `ui/DefaultGroup.ui`·`ui/ToastGroup.ui`·`ui/PopupGroup.ui`는 UIBuilder로 읽기만 했다.

#### 변경 파일 (제품, 커밋에 넣을 것)

| 파일 | 요지 |
| --- | --- |
| `ui/CombatScreen.ui` | UIBuilder(`load` → `patch`·`patchComponent`·`text`·`sprite` → `write({ bind })`)로만 편집. 기존 엔티티 id를 모두 유지했다(바인딩 대상 7개 id 전후 비교 같음). 새 엔티티 2개(`MonsterHpBar/Name`, `LevelExpHud/LevelLabel`). `ui_lint` clean. 아래 "변경 요지" |
| `RootDesk/MyDesk/UI/CombatHpBarController.mlua` | `monsterFullWidth` 352 → 892. 속성 `monsterNameLabel`(TextGUIRendererComponent) 추가, UUID는 `write({ bind })`가 주입. 몬스터가 바뀔 때(현재 상대가 유효할 때만) 이름 글자를 `current.Name`으로 설정. `[VRF]` 로그 3종(플레이어 그림, 몬스터 그림·이름, 이름 설정). HP 값·색·하한 계산은 그대로 |
| `RootDesk/MyDesk/UI/LevelExpHudController.mlua` | `levelText.Text`를 "Lv.N"에서 숫자만 "N"으로 바꿈(한 줄). 값 읽기·MAX 규칙·가드는 그대로 |
| `Docs/ProjectSkill/Engineering/AssetList.md` | 회차 2 에셋 표에 EXP 채움 교체·Lv 라벨 2행, 글자 짝 문장 갱신 |

변경 요지(`ui/CombatScreen.ui`, 좌표는 1920×1080 UI px, "위에서"·"아래에서"는 화면 끝부터):

| 엔티티 | 이전 | 이후 |
| --- | --- | --- |
| `PlayerHpBar` | 왼쪽 위, x 40~400, 위에서 200~244 | 왼쪽 아래 기준점(피벗 0,0), 360×44 그대로, x 40~400, 아래에서 32~76. 자식 `Fill`(352×36)·`Label` 그대로 |
| `MonsterHpBar` | 오른쪽 위, x 1520~1880, 위에서 200~244 | 위 가운데 기준점(피벗 0.5,1), 900×48, x 510~1410, 위에서 24~72. 어두운 배경·비율 색 채움은 그대로(Q19 (가)) |
| `MonsterHpBar/Fill` | 352×36 | 892×40(안쪽 4 px), `monsterFullWidth` 892와 일치 |
| `MonsterHpBar/Label` | 352×36, #FFFFFF@20 굵게, 외곽선 검정 0.2 | 300×40 가운데, `#FFFFFF@26B+o#2D2D2D`(FaceDilate 0.2) |
| `MonsterHpBar/Name`(새) | — | 왼쪽 가운데 기준점, x 526~806(막대 안 왼쪽 16 px), 280×40, 왼쪽 맞춤 `#FFFFFF@26B+o#2D2D2D`. 저장된 처음 글자는 빈 문자열(데이터 값을 박지 않음) |
| `LevelExpHud/Bar/Fill` | `abb4776c…`(빨강 그림), 색 #FFFFFF | `a40db267d5044076954c1ffa2f4ca862`(Slider_06 마스크), 색 `#F7DA6F`, Sliced·너비 변경 유지, 위치·높이 그대로 |
| `LevelExpHud/Bar/Value` | #FFFFFF@24, 외곽선 없음 | `#FFFFFF@24B+o#2D2D2D`(굵게, 외곽선 두께 0.2, FaceDilate 0.2) |
| `LevelExpHud/Level` | "Lv.1" #FFFFFF@24, x 0~120 | 숫자만("1"), `#FFFFFF@36B+o#2D2D2D`, 왼쪽 맞춤, 화면 x 679~739(60×40) |
| `LevelExpHud/LevelLabel`(새) | — | `176b2949864c4c609b6d31a2924845b1` 56×24, Simple, 색 #FFFFFF 명시, 화면 x 615~671. 라벨·숫자·Bar(745~) 사이 겹침 0 |

이름 읽는 방법(Plan 지시): `MonsterManager.DoSpawn`이 `_SpawnService:SpawnByModelId(row.modelid, row.name, …)`로 몬스터를 만들어 엔티티 `Name`이 MonsterData `name`이다. 이 엔티티 이름이 동기화되어 클라이언트가 `CurrentMonster.Name`을 읽으면 "머쉬맘"이 나온다(실제 Play 로그로 확인). `_DataService:GetTable("MonsterData")`도 클라이언트에서 읽을 수 있지만(`serveronly=false`) 현재 몬스터 엔티티에서 행을 가리킬 키가 없어 쓰지 않았다. 서버(`MonsterManager`) 변경은 없다. 전제: 몬스터를 `row.name`으로 이름 붙여 스폰하는 지금 구조.

Lv 라벨 확인(msw-sprite-ruid): msw-search `get`으로 `176b2949…`가 `sprite`(28×12, 중심 0.5·0.4167)임을 확인했다. 스프라이트라 `ImageRUID`에 그대로 쓴다(접두사·animationclip 문제 없음). 실제 화면에도 보였다(스크린샷 1·2).

#### 기본 검증 (Maker MCP 실제 근거, 한 Play 주기)

빌드: `maker_refresh_workspace` 뒤 `maker_build_logs` 전체 99건은 모두 Info(LIA 1114·1115)이고 `Error`·`monsterNameLabel` 검색 0건(`LEA` 검색의 9건도 `ClearStart` 등 메서드 이름에 걸린 LIA Info). Play 중 `maker_console_logs`의 `LEA-`·`attempt to` 검색 0건. UIBuilder `write()`의 `ui_lint` clean.

| 기준 | 결과 | 근거(요약) |
| --- | --- | --- |
| V18 배치 | PASS(자체) | UIBuilder로 읽은 사각형으로 계산: 몬스터 HP 위 24~72·x 510~1410, BattleSignals(위 100~280, x 510~1410)와 간격 28 px 겹침 0, PC 예약 구역(0~260×0~170, 1700~1920×0~130) 겹침 0. 플레이어 HP 아래 32~76·x 40~400: Level·EXP 띠(x 615~, 아래 36~76)와 215 px, 십자 버튼(x 720~)과 320 px, 모바일 조이스틱(아래 130~)과 54 px, 모바일 점프·공격 버튼 겹침 0. 자식도 부모 안: 몬스터 `Name` x 526~806 ↔ `Label` x 810~1110 겹침 0. Q21 대로 겹침 기록만: UIChat(x 20~718, 위 32~471)와 몬스터 막대 x 510~718 구간 208×40, 레벨업 토스트(x 854~1067, 위 24~104)와 213×48, 결과 팝업 덮개(`PopupBack`)와 막대 전체. `ui_lint` clean |
| V19 HP 막대 값 | PASS(coder 몫) | `[VRF] CombatHpBar monster draw hp=100.0/100.0 width=892.0 text=100 / 100 name=머쉬맘`, 프로브 `ApplyDamage(10)` 뒤 `hp=90.0/100.0 width=802.8`. 플레이어는 실제 몬스터 공격으로 `88/100 width=309.8`·`76/100`·`64/100`…(자연 피격) 그리고 프로브 HP 1 → 몬스터 공격으로 음수(-11) 때 `width=0.0 text=0 / 100`(R13 하한). 다시 전투(클라이언트 `OnClickResult` 호출 → 서버 `[VRF] Battle restart accepted`) 뒤 새 머쉬맘 `hp=100.0/100.0 width=892.0 name=머쉬맘`, 플레이어 `100/100 width=352.0`. 바인딩 쌍(플레이어 Fill·Label, 몬스터 Fill·Label, 이름) 모두 그림 로그에 나옴 |
| V20 EXP·Lv 표시 | PASS(coder 몫, 처치 1회) | 처음 `[VRF] LevelExpHud draw level=1 exp=0 required=100 ratio=0.000 width=0.0 text=1 \| EXP 0 / 100`, 프로브 처치 뒤 `level=2 exp=20 required=150 ratio=0.133 width=72.5 text=2 \| EXP 20 / 150`. 스크린샷 2에서 채움이 노랑, Lv 라벨 이미지·숫자 보임. **Lv5(MAX) 화면은 이번에 하지 않았다**(tester·V11, 코드는 MAX 경로를 바꾸지 않았고 "MAX" 문자열은 Value 글자 그대로) |
| V21 회귀 | 일부 PASS | 처치 1회에 `[VRF] LevelUp fx … level=1->2` 1회, 결과 팝업 `[VRF] BattleResult popup open … inputBlocked=true`·`shown … result=VICTORY opened=true levelUp=true`, 다시 전투 1회 정상(새 id), 패배(`result=DEFEAT opened=true levelUp=false`) 1회 정상. **하지 않은 것(tester):** 입력 차단 중 실제 키 입력, 다시 전투 반복 3회, 레벨업 이펙트 장면 화면 확인 |
| V11a 빌드·로그 | PASS | 위 "빌드" 참고 |

시험 보조(Play 안에서만, Stop으로 사라짐): 서버 프로브로 몬스터 `ApplyDamage(10)`·`ApplyDamage(200)`, 플레이어 `PlayerComponent.Hp = 60`·`= 1` 설정, 클라이언트 프로브로 `_UIPopup:OnClickResult()` 호출. 콘솔에 `[VRF] PROBE c2-2` 로그와 이 시험의 `[VRF]` 로그가 남아 있다(`maker_clear_logs`는 쓰지 않았다).

#### 스크린샷 (상한 2장 중 2장 사용)

1. 전투 중 새 배치 전체: `<Maker 스크린샷 폴더>/maker_play_20261128_225049_720.png` — 위 가운데 큰 막대(이름 "머쉬맘", 100 / 100), 왼쪽 아래 플레이어 막대, 아래 가운데 Lv 라벨·숫자·EXP 막대. 판정 문구·십자 버튼과 겹치지 않음. 캡처 크기가 572×322라 글자 가장자리와 라벨 세부는 coder가 자세히 보지 못했다.
2. 처치 직후 HUD: `<Maker 스크린샷 폴더>/maker_play_20261128_225109_621.png` — Lv 2, 노랑 EXP 채움 일부("EXP 20 / 150"), 몬스터 막대 0 / 100(이름 유지), 플레이어 막대 36 / 100(노랑 구간 색, 아래 "사용자 확인 필요" 참고). 이 순간은 결과 팝업 전이라 레벨업 이펙트가 화면 가운데 보인다.

#### 사용자 확인 필요

1. **노랑 두 가지가 같은 화면에 있다:** EXP 채움 `#F7DA6F`(아래 가운데)와 플레이어 HP 막대의 HP 비율 중간 구간 노랑(20~50%, 지금 왼쪽 아래로 옮겨 EXP 띠와 같은 높이 줄이다)이 비슷한 노랑이다. 스크린샷 2에서 플레이어 HP 36 / 100이 노랑이라 EXP 막대와 같은 줄에서 헷갈릴 수 있다. Plan Q22 (나) 설명에 있던 점이며 사용자가 (가)를 고른 결과다. 바꾸려면 Q22 색 또는 HP 색 변경 구간을 다시 정한다(규칙 변경이라 coder가 임의로 하지 않았다).
2. **Lv 라벨(2배 키운 픽셀 그림)의 모양:** 작은 캡처로는 읽히지만 선명한지는 사용자 V11에서 본다(안 맞으면 Q23 (다) 글자만 "Lv.N"으로).

#### 미실시·남은 것

- 사람 손 입력(W 공격·입력 차단), Lv5 MAX 화면, 레벨업 토스트·결과 팝업이 위쪽 막대와 겹친 화면, 채팅 창을 연 상태의 겹침, 모바일·실기기 안전 영역·터치, 다중 접속: NOT_RUN(tester·사용자 V11).
- `GameDesign.md` §7.4: Plan 예정 처리에서 planner 몫("planner, 사용자 승인 뒤")이라 coder는 고치지 않았다(메인에 알림).
- `MapBuilder.getTileMapMode()`는 이번 범위가 맵을 건드리지 않아 다시 읽지 않았다.

#### Maker 재저장·범위 밖 변경

- 범위 밖 파일 변경 없음. `git status --porcelain`: 문서 4종(run·로드맵·Plan·WorkRecord, 메인·planner 기록)과 이번 제품 3개(`ui/CombatScreen.ui`, 컨트롤러 `.mlua` 2개). 새 `.codeblock`·`.directory` 없음(새 `.mlua` 없음). `map/map01.map`·다른 `ui/*.ui`·`Global/*`·`.userdataset` 변경 없음.
- `ui/CombatScreen.ui`는 Maker 재저장 8줄(키 순서)이 먼저 있었고 그 위에 빌더 기록을 얹었다. 이번 빌더 기록으로 같은 파일에서 새 엔티티 2개와 값 변경이 생긴다.
- 과정 메모: 조사용 UIBuilder 읽기 스크립트를 처음 한 번 `.ui` 경로를 인자로 넘겨 셸에서 실행했다(경로 문자열이 명령에 있었음, 읽기 전용·훅 통과). 이후는 경로를 스크립트 안에만 두었다.

#### 인계

- Stop → `maker_refresh_workspace` → `maker_get_current_map` mode edit(map01), 2026-11-28. 이전 QA·리뷰(회차 2 3dd0cb6)는 이 변경에 적용하지 않는다.
- tester가 볼 것: V18~V21·V11a를 같은 버전으로(스크린샷 3장: 전투 중 새 배치, 처치 뒤 HUD, 결과 팝업·레벨업 토스트가 열린 상태의 위쪽 막대 겹침). 특히 Lv5 "MAX"에서 노랑 채움이 가득 찬 모습과 Value 글자 외곽선, 이름 표시가 다시 전투 뒤에도 유지되는지, HP 색 노랑 구간(20~50%)과 EXP 노랑의 구분.

### 회차 2-3 개발 (2026-11-28 coder)

대상 범위: R10 보완 ③(Lv 라벨 크게), R15 보완 ③(몬스터 초상)·④(이름·초상 출처 묶기). 사용자 확정(2026-11-28): Q25~Q28 모두 (가), 스크린샷 coder 1. 기준 버전: 커밋 487b5e7(트리 00bcd4e7) + 작업 트리 미커밋 문서. 제품 파일은 487b5e7과 같은 상태에서 시작했다. HP 값·0 하한·피해·정산·스폰 규칙, 레벨업 연출, 2-2에서 수락한 배치는 바꾸지 않았다. 새 애니메이션·이펙트는 붙이지 않았다(초상은 정지 스프라이트).

#### 시작 확인

- `maker_get_current_map` = map01 / `0a0972ef-ad23-4e24-af63-afbd53120c1d`, mode edit(Play 아님). 이전 담당(tester) 사용 종료 상태. `map/map01.map`은 고치지 않았고(TileMapMode는 이번 범위가 맵을 건드리지 않아 다시 읽지 않았다) SHA-256 `fea8f278fd912a7d820d1ea2f8be3303f8a552ca77af9859f5cd9b365b113062`(작업 전·후 같음).
- 클라이언트가 MonsterData를 읽는지 실제로 확인했다: Play 중 `[VRF] CombatHpBar opponent id=1 name=머쉬맘 portrait=00763612… shown=true`(클라이언트 로그). `MonsterData.userdataset`의 `serveronly`는 false다.

#### 변경 파일 (제품, 커밋에 넣을 것)

| 파일 | 요지 |
| --- | --- |
| `ui/CombatScreen.ui` | UIBuilder(`load` → `patch`·`sprite`·`patchComponent` → `write({ bind })`)로만 편집. 기존 엔티티 id 30개 전후 비교 같음(바인딩 UUID 불변). 새 엔티티 3개(`MonsterHpBar/Portrait`, `Portrait/Image`, `Portrait/Line`). `ui_lint` clean(오류·경고 0) |
| `RootDesk/MyDesk/UI/CombatHpBarController.mlua` | 속성 `portraitRoot`(Entity)·`portraitImage`(SpriteGUIRendererComponent) 추가(UUID는 `write({ bind })`가 주입). `ApplyOpponentInfo`·`WarnOnce` 추가. 몬스터 엔티티 이름(`current.Name`)을 읽던 코드를 지우고 동기화된 행 id의 MonsterData 행에서 이름·초상을 함께 읽음. HP 값·색·하한 계산은 그대로 |
| `RootDesk/MyDesk/Managers/MonsterManager.mlua` | `@Sync` 속성 `CurrentMonsterDataId`(integer, 0 = 상대 없음) 추가. `DoSpawn` 성공 때 `CurrentMonster`와 함께 `math.floor(row.id)`로 정하고 `OnEndPlay`에서 0으로 비움. 스폰 `[VRF]` 로그에 `dataId` 추가. 스폰·전투 수명·정산 경로는 그대로 |
| `RootDesk/MyDesk/DataSet/MonsterData.csv` | 새 열 `portrait`, 머쉬맘 행 `00763612e00a41ec8574262fbe220f96`. 다른 열·행 그대로. `.userdataset`은 열 정보를 담지 않아 바뀌지 않았고 Maker 재저장으로 바뀐 파일도 없었다 |
| `Docs/ProjectSkill/Engineering/AssetList.md` | Lv 라벨 3배 기록, 초상 그림·틀 바닥·틀 테두리 3행 |

변경 요지(`ui/CombatScreen.ui`, 1920×1080 UI px, "아래에서"·"위에서"는 화면 끝부터):

| 엔티티 | 이전 | 이후 |
| --- | --- | --- |
| `LevelExpHud` | 폭 690(x 615~1305), 아래에서 36~76 | 폭 718(x 601~1319), 높이·세로 위치 그대로 |
| `LevelExpHud/LevelLabel` | 56×24, x 615~671 | 84×36(3배), x 601~685, 아래에서 38~74. 그림 `176b2949…`·Simple·#FFFFFF 그대로 |
| `LevelExpHud/Level` | 부모 왼쪽에서 64(x 679~739) | 92(x 693~753) |
| `LevelExpHud/Bar` | 130(x 745~1305), 560 폭 | 158(x 759~1319), 560 폭 그대로(`Fill` 최대 544 그대로, `LevelExpHudController` 변경 없음) |
| `MonsterHpBar/Portrait`(새) | — | 48×48, 막대 왼쪽 바깥(피벗 오른쪽 가운데, 막대 왼쪽 가장자리에서 -8), x 454~502·위에서 24~72. 바닥 `1e5e576f…` Sliced #1B223D. 저장 상태는 Enable false(컨트롤러가 그림이 있을 때만 켠다) |
| `Portrait/Image`(새) | — | 40×40 가운데, Simple·`PreserveSprite` AspectOnly(비율 유지), 색 RGB #FFFFFF, 저장 상태 알파 0·빈 RUID(컨트롤러가 그림을 넣을 때 `ImageRUID`와 알파 1을 함께 넣는다) |
| `Portrait/Line`(새) | — | 48×48, 테두리 `30dbddd9…` Sliced #FFFFFF |

`ui_lint`: 처음 `Portrait/Image`가 "빈 RUID인데 보임(L008)" 경고였다. 런타임에 RUID를 넣는 구조라 저장 상태를 알파 0으로 바꾸고 컨트롤러가 그림과 함께 알파 1을 넣게 해서 오류·경고 0(clean)이 되었다. 새 `.mlua`가 없어 `.codeblock`·`.directory` 생성은 없다.

이름·초상 출처(Q28): 클라이언트가 `monsterManager.CurrentMonsterDataId`를 읽어 `_DataService:GetTable("MonsterData"):FindRow("id", …)` 한 행에서 `name`과 `portrait`를 함께 읽는다. 행 id 0이면 이름을 비우고 초상 틀째 숨긴다. 행이 없으면(없는 id) 이름도 못 읽으므로 빈 칸·초상 숨김과 경고 한 번(`row missing`). 행은 있는데 `portrait`가 비면 이름은 그리고 초상만 숨김과 경고 한 번. 같은 행 id(1)가 다시 정해져도 값 변경 이벤트에 기대지 않고, 상대 엔티티가 바뀌면(`CurrentMonster` 변경, 다시 전투 포함) 적용 기록을 지워 다시 맞춘다. HP 막대는 계속 `CurrentMonster`만 쓴다. 결과 팝업의 상대 이름은 서버 `_T.monsterName`(= 행 `name`)이라 바뀌지 않았다. T08 ①(스폰 이름을 바꿔도 화면 이름이 깨지지 않음)·③(상대가 없으면 이름을 비움)을 이번에 닫았다. ②(엔티티 이름·현지화)는 그대로다.

#### 기본 검증 (Maker MCP 실제 근거, 한 Play 주기)

빌드: `maker_refresh_workspace` 뒤 `maker_build_logs` 전체 97건은 모두 Info(LIA 1114·1115)이고 `Error`·`CurrentMonsterDataId`·`portrait` 검색 0건. mlua diagnose `MonsterManager` 오류 0·경고 0, `CombatHpBarController`도 오류 0·경고 0(Info만). Play 중 `maker_console_logs`의 `LEA-`·`attempt to` 검색 0건. 참고: 콘솔 로그는 이전 Play의 로그가 남아 있어(`maker_clear_logs` 금지) 아래는 이번 Play(23:21:56 이후) 시각의 줄만 근거로 쓴다.

| 기준 | 결과 | 근거(요약) |
| --- | --- | --- |
| V22 Lv 라벨 | PASS(자체) | UIBuilder 사각형으로 계산: `LevelLabel` 84×36(x 601~685), `Level` 693~753, `Bar` 759~1319, 띠 601~1319. 서로 겹침 0. `PlayerHpBar`(x 40~400)와 201, 십자 버튼(x 720~1200, 아래에서 110~)과 세로 34, 모바일 점프(x 1426~)와 107 떨어짐. 그림 RUID·Simple 그대로. `ui_lint` clean. 값은 V20과 같음: 처음 `[VRF] LevelExpHud draw level=1 exp=0 required=100 … | EXP 0 / 100`, 프로브 처치 뒤 `level=2 exp=20 required=150 ratio=0.133 width=72.5`(23:22:31). 스크린샷에서 "LV." 글자와 아이콘이 읽힘(작은 캡처를 크게 잘라 확인) |
| V23 초상 배치·부품 | PASS(자체) | 위 변경 요지의 사각형. 초상 x 454~502·위에서 24~72는 BattleSignals(위에서 100~, x 510~)·PC 예약 구역(x 0~260 / 1700~)과 겹침 0. 막대(x 510~)와 간격 8. 스크린샷에서 틀(둥근 어두운 바닥+테두리)이 깨지지 않고 그림이 틀 안에 들어옴. 바닥·테두리 모두 simplefantasy. UIChat(x 20~718, 위 32~471)와는 초상 48×40이 겹침(2-2 Q21과 같은 범주, 기록만) |
| V24 이름·초상 출처 | PASS(coder 몫) | 스폰 `[VRF] MonsterManager spawned parent=map01 x=3.0 dataId=1`(서버 23:21:56), 클라이언트 `[VRF] CombatHpBar opponent id=1 name=머쉬맘 portrait=00763612e00a41ec8574262fbe220f96 shown=true`(같은 줄에 이름·초상·행 id). 프로브: 서버에서 `CurrentMonsterDataId = 0` → `opponent id=0 name= portrait= shown=false`(23:22:17), `= 99` → `Warning [CombatHpBar] opponent info: row missing id=99` 1건(23:22:22), `= 1` → `opponent id=1 name=머쉬맘 … shown=true` 복구(23:22:26). 프로브 처치 → 다시 전투(클라이언트 `OnClickResult`) 뒤 서버 `spawned … dataId=1`(23:22:37)과 클라이언트 `opponent id=1 name=머쉬맘 … shown=true` 재적용(23:22:37), 같은 시각 `CombatHpBar monster draw hp=100.0/100.0 width=892.0 … name=머쉬맘`. 처치~다시 전투 사이에는 행 id가 1로 유지돼 이름·초상이 남음(재적용 로그 없음). 결과 팝업 이름은 서버 `_T.monsterName`(코드 변경 없음)이라 정산·결과 로그(`Battle result send … VICTORY granted=120`, 23:22:32)가 정상. `portrait` 칸이 빈 행 시험은 하지 않았다(표에 그런 행이 없음, 코드 경로만 확인) |
| V25 회귀 | 일부 PASS | 프로브 처치 1회: `[VRF] LevelUp fx … level=1->2` 1회, `BattleResult shown … result=VICTORY opened=true levelUp=true`, `LevelUp toast level=2`(23:22:31~32). 다시 전투 1회 정상(새 머쉬맘 HP 100/100·너비 892). **하지 않은 것(tester):** 다시 전투 반복 3회, 입력 차단 중 실제 키 입력, 패배 경로, Lv5 MAX 화면(코드는 MAX 경로를 바꾸지 않았다), 처치 뒤 HP·EXP 색 구간 화면 확인 |
| V11a 빌드·로그 | PASS | 위 "빌드" 참고 |

시험 보조(Play 안에서만, Stop으로 사라짐): 서버 프로브로 `CurrentMonsterDataId`를 0·99·1로 바꾸고 몬스터 `ApplyDamage(200)`, 클라이언트 프로브로 `_UIPopup:OnClickResult()` 호출. 콘솔에 `[VRF] PROBE c2-3` 로그가 남아 있다. 시험값은 모두 Play 안에서만 바꿨고 Stop으로 사라졌다(`maker_clear_logs`는 쓰지 않았다).

#### 스크린샷 (상한 1장 중 1장 사용)

1. 전투 중 전체 화면: `<Maker 스크린샷 폴더>/maker_play_20261128_232202_130.png`(825×464) — 위쪽 막대 왼쪽 초상(머쉬맘 얼굴이 둥근 어두운 틀 안에 들어감)·"머쉬맘" 이름·100 / 100, 아래 가운데 "LV." 라벨과 레벨 숫자 "1"·EXP 막대, 왼쪽 아래 플레이어 막대. 캡처가 작아 초상과 라벨은 같은 캡처를 잘라 확대해 봤다. 라벨은 "LV." 글자가 읽히고 숫자·막대와 겹치지 않았다. 초상 틀은 깨지지 않았다.

#### 사용자 확인 필요

1. **초상 그림이 틀 밖으로 살짝 튀어나옴:** 머쉬맘 그림(120×112 → 40×37)의 주황 모자 윗부분이 둥근 틀 테두리 위로 몇 픽셀 올라와 보인다(틀 둥근 안쪽 영역이 그림보다 작다). 틀이 깨진 것은 아니고(중단 조건 아님) 그림 크기(예: 36×36)나 틀 안 위치를 줄이면 해결될 수 있다. Plan이 40×40을 확정해 coder가 바꾸지 않았다. 사용자 V11(2-3)에서 모양을 본다.
2. **Lv 라벨(3배)의 선명도:** 3배에서 "LV." 글자가 읽히는 것은 확인했다. 가장자리가 부드럽게 보이는지는 사용자 V11(2-3)에서 본다(안 맞으면 Q23 (다) 글자만 "Lv.N").

#### 미실시·남은 것

- 사람 손 입력(W 공격·입력 차단), Lv5 MAX 화면, 패배 경로, 다시 전투 반복, 채팅 창을 연 상태의 겹침, 모바일·실기기 안전 영역·터치, 다중 접속, 다른 몬스터 초상(상대가 머쉬맘 하나): NOT_RUN(tester·사용자 V11).
- `GameDesign.md` §7.4 초상 그림 추가: Plan 예정 처리에서 planner 몫이라 coder는 고치지 않았다.

#### Maker 재저장·범위 밖 변경

- 범위 밖 파일 변경 없음. `git status --porcelain`: 문서 5종(run·로드맵·GameDesign·Plan·WorkRecord, 메인·planner 기록, 이 절 추가 포함)과 이번 제품 4개(`ui/CombatScreen.ui`, `CombatHpBarController.mlua`, `MonsterManager.mlua`, `MonsterData.csv`) + `AssetList.md`. 새 `.codeblock`·`.directory` 없음. `map/map01.map`·다른 `ui/*.ui`·`Global/*`·`.userdataset` 변경 없음. Stop·refresh 뒤에도 Maker 재저장으로 바뀐 범위 밖 파일 없음.

#### 인계

- Stop → `maker_refresh_workspace` → `maker_get_current_map` mode edit(map01), 2026-11-28. 이전 QA·리뷰(회차 2-2 487b5e7)는 이 변경에 적용하지 않는다.
- tester가 볼 것: V22~V25·V11a를 같은 버전으로(스크린샷 1장: 전투 중 전체 화면, 확대는 잘라서). 특히 다시 전투 뒤 이름·초상 유지, `CurrentMonsterDataId` 프로브(0·없는 id·복구), 초상 틀 모양, "LV." 라벨 선명도, HP 막대·EXP 회귀.

### 회차 2-3a 개발 (2026-11-28 coder, 초상 틀 Simple)

대상 범위: 회차 2-3 수정 2-3a(Plan "회차 2-3 수정(2-3a)"). 사용자 V11(2-3) 응답(2026-11-28): "초상 틀 Simple로". 기준 버전: 커밋 a592baf(트리 3288a1ee) + 작업 트리 미커밋 문서(run·Plan·WorkRecord QA·리뷰 절). 코드(.mlua)·데이터 변경 없음. 이 절을 쓰는 시점부터 회차 2-3의 tester·reviewer 결과(a592baf)는 초상 틀 모양 항목에 적용하지 않는다(제품 파일이 바뀜).

#### 시작 확인

- `maker_get_current_map` = map01 / `0a0972ef-ad23-4e24-af63-afbd53120c1d`, mode edit(Play 아님). 이전 담당(reviewer·planner)은 Maker를 쓰지 않았고 tester 사용은 끝난 상태. `map/map01.map`은 고치지 않았다(범위가 맵을 건드리지 않아 TileMapMode는 다시 읽지 않음, 이전 확인 0). SHA-256 `fea8f278fd912a7d820d1ea2f8be3303f8a552ca77af9859f5cd9b365b113062`(작업 전·후 같음).

#### 변경 파일 (제품, 커밋에 넣을 것)

| 파일 | 요지 |
| --- | --- |
| `ui/CombatScreen.ui` | UIBuilder(`load` → `patchComponent` → `write`)로만 편집. `MonsterHpBar/Portrait`(바닥 `1e5e576f…`)와 `MonsterHpBar/Portrait/Line`(테두리 `30dbddd9…`)의 `SpriteGUIRendererComponent.Type`을 Sliced(1) → Simple(0)으로. 크기(48×48)·위치·색(#1B223D·#FFFFFF)·RUID·엔티티 id·바인딩·`Portrait/Image`(40×40) 불변. `git diff --stat` = 2줄 추가·2줄 삭제(두 부품의 `Type` 한 값씩). 변경 뒤 blob `2b3c6b1ed9a02a8db45715db461986e11b368108`(전: `083cf6ee…`) |

UIBuilder 값 확인(변경 뒤 다시 읽음): `Portrait` Type=0(Simple)·RUID `1e5e576f…`·색 (0.106, 0.133, 0.239, 1)·48×48·id `17932d4b-b5fc-44d8-87d2-d0a8ec1c449a`. `Portrait/Line` Type=0·RUID `30dbddd9…`·색 (1,1,1,1)·48×48·id `e68b76a3-dd83-4185-ba1c-77cdd1159ea3`. `Portrait/Image` Type=0 그대로·40×40·id `f270ed3f-716b-432e-8e7d-e4ff17ec9d01`. 엔티티 경로 33개 전후 같음. `write()`의 `ui_lint`: clean(오류·경고 0). 새 `.mlua`가 없어 `.codeblock`·`.directory` 생성 없음.

#### 기본 검증 (Maker MCP 실제 근거, 한 Play 주기)

빌드: `maker_refresh_workspace` 뒤 `maker_build_logs` 전체 97건 모두 Info(LIA 1114·1115)이고 `error` 검색 0건(2-3과 같은 건수). Play 중 `maker_console_logs`의 `LEA-`·`attempt to` 검색 0건. 콘솔에 이전 Play 로그가 남아 있어(`maker_clear_logs` 금지) 아래는 이번 Play(23:39 이후) 시각의 줄만 근거로 쓴다.

| 기준 | 결과 | 근거(요약) |
| --- | --- | --- |
| 두 부품 Simple·크기 불변 | PASS | 위 UIBuilder 값. Play 중 클라이언트 프로브로도 `baseType=Simple lineType=Simple`, 초상 켜짐(`enable=true`), 그림 알파 1.0, 그림 RUID 들어감(`[VRF] PROBE c2-3a portrait …`, 23:40:12) |
| 전투 중 초상 | 아래 "화면 관찰"과 스크린샷 | 클라이언트 `[VRF] CombatHpBar opponent id=1 name=머쉬맘 portrait=00763612… shown=true`(23:39:07) 이어 스크린샷 23:39:14 |
| 다시 전투 뒤 유지 | PASS | 서버 `spawned … dataId=1`(23:40:06), 같은 시각 클라이언트 `opponent id=1 name=머쉬맘 … shown=true` 재적용, 서버 `[VRF] Battle restart accepted oldId=…-1 wasDead=true hp=100 monsterHp=100.0`(23:40:06). 직후 위 프로브로 초상 켜짐·그림 알파 1·Simple 확인(23:40:12) |

시험 보조(Play 안에서만, Stop으로 사라짐): 서버 프로브로 몬스터 `ApplyDamage(200)`(이 시점 플레이어가 이미 패배해 결과 팝업이 열려 있었다: `[VRF] BattleResult shown … result=DEFEAT`, 23:39:53), 클라이언트 프로브로 `_UIPopup:OnClickResult()` 호출(= "다시 전투" 클릭 경로). 콘솔에 `[VRF] PROBE c2-3a …` 로그가 남아 있다(`maker_clear_logs`는 쓰지 않았다). 시험값은 Play 안에서만 바꿨고 Stop으로 사라졌다.

#### 화면 관찰 (스크린샷 상한 1장 중 1장, 좋고 나쁨은 사용자 판단)

스크린샷: `<Maker 스크린샷 폴더>/maker_play_20261128_233914_834.png`(825×464, 해상도 1920×1080). 전투 중 전체 화면이다. 초상 영역(UI 454~502·위에서 24~72)을 잘라 16배 확대하고 48×48 사각형 경계를 겹쳐 봤다(잘라낸 파일은 임시 작업 폴더에만 있다).

- 틀(바닥+테두리)은 Simple로 늘어나지 않고 원본 모양 그대로 48×48 안에 들어온다. 모양은 **둥근 달걀형·원에 가까운 어두운 남색 틀**이다(사각 모서리 틀이 아니다). 테두리 두께가 얇고 고르다. 가로 폭은 48의 거의 전부, 세로는 사각형 경계 안에 들어온다.
- 그림(머쉬맘 얼굴)은 틀 가운데보다 **위쪽으로 치우쳐** 있다. 주황 모자 윗부분이 사각형 경계(48×48) 위로 화면 높이 기준 약 5 px(UI 약 12 px) 틀 밖으로 튀어나온다. 얼굴은 틀 안 위쪽에 있고, 몸통 아랫부분은 틀 안 아래쪽 남색 바탕만 보인다(그림 스프라이트가 몬스터 발 기준 피벗이라 가운데 정렬로 위로 올라간 것으로 추정, 확인하지 않음).
- 2-3(Sliced)에서 tester가 기록한 모자 튀어나옴(약 14~16 UI px)과 비교하면 Simple로 바뀌어도 모자가 틀 위로 올라오는 정도는 크게 줄지 않았다. 달걀형도 그대로다(틀 부품 자체가 둥근 모양으로 보임).
- 이름 "머쉬맘"·HP 막대 100 / 100·막대 위치는 2-3과 같다. 초상과 막대 사이 간격 8은 유지된다.

**결론: Simple로 바꾼 것만으로는 사용자가 본 두 가지(모자가 틀 위로 튀어나옴, 달걀형)가 같은 모양으로 남는다.** 크기·그림 위치 조정은 사용자 결정이라 더 손대지 않았다(Plan 중단 조건).

#### 사용자 확인 필요

1. 초상 틀 모양: 위 관찰대로 달걀형 틀과 모자 튀어나옴이 남는다. 허용할지, 그림 크기·위치(예: 그림 크기를 줄이거나 아래로 내리기)·틀 크기를 바꿀지, 틀 부품을 다른 것으로 바꿀지는 사용자 결정이다.

#### 미실시·남은 것

- 사람 손 입력, 빈 `portrait` 행, 채팅 창을 연 상태의 겹침, 모바일·실기기, 다중 접속, 다른 몬스터 초상: NOT_RUN(범위 밖이거나 이번 변경과 무관).
- V22·V24·V25 회귀 재확인은 하지 않았다(두 부품의 `Type` 값만 바뀐 변경이라 값·로직 경로는 같다). tester가 초상 화면만 본다.

#### Maker 재저장·범위 밖 변경

- 범위 밖 파일 변경 없음. `git status --porcelain`: 문서 3종(run·Plan·WorkRecord, 메인 기록·이 절 추가 포함)과 제품 `ui/CombatScreen.ui` 하나. Stop·refresh 뒤에도 Maker 재저장으로 바뀐 파일 없음. `map/map01.map` SHA-256 불변.

#### 인계

- Stop → `maker_refresh_workspace` → `maker_get_current_map` mode edit(map01), 2026-11-28. 이전 QA·리뷰(a592baf)는 초상 틀 모양 항목에 적용하지 않는다.
- tester가 볼 것: 초상 화면만. 같은 버전으로 전투 중 초상이 정사각형 틀(48×48) 안에 어떻게 보이는지, 다시 전투 뒤 유지(스크린샷 1장, 확대는 잘라서). 모자 튀어나옴·달걀형은 사용자 판단(NEEDS_DECISION)으로 기록.

### 회차 2-3b 개발 (2026-11-29 coder, 정사각형 초상 틀·그림 맞춤)

대상 범위: 회차 2-3 수정 2-3b(Plan "회차 2-3b", R15 보완 ③ 초상 모양). 사용자 결정(2026-11-29): "정사각형 틀+그림 맞춤", Plan 추천 (가). 기준 버전: 커밋 fff90a2 + 작업 트리(run·Plan 문서, Maker 재저장분 `ui/CombatScreen.ui`·`map/map01.map`·`MonsterData.userdataset`). 코드(.mlua)·데이터 변경 없음. 위치·크기(48×48, x 454~502, 위에서 24~72)·그림 RUID·이름·초상 출처·바인딩은 그대로다. 이 절을 쓰는 시점부터 2-3·2-3a의 tester·reviewer 결과는 초상 틀 모양 항목에 적용하지 않는다(제품 파일이 바뀜).

#### 시작 확인

- `maker_get_current_map` = map01 / `0a0972ef-ad23-4e24-af63-afbd53120c1d`, mode edit(Play 아님), 이전 담당 사용 종료 상태. `MapBuilder`로 `TileMapMode` = 0(MapleTile)을 읽었다(이번 범위가 맵을 건드리지는 않는다).
- **작업 트리 재저장 대조(Plan coder 절차 3):** 작업 트리 `ui/CombatScreen.ui`를 UIBuilder로 읽고, `git show HEAD:…` 내용을 임시 파일로 꺼내 같은 UIBuilder로 읽어 엔티티별 JSON을 의미 단위(키 순서 무시)로 비교했다. 결과: 엔티티 33개(루트 포함, Plan이 센 34개는 1 차이 — 이전 2-3a 기록의 33개와 같음)가 HEAD와 경로·엔티티 id 모두 같고, 의미 있는 차이는 `PlayerHpBar/Fill`·`PlayerHpBar/Label`의 `UITransformComponent.Position.y`(엔진이 관리하는 파생 값, HEAD -22 → 작업 22 부호만 바뀜, `anchoredPosition`·크기·피벗·그 밖의 값은 같음) 두 개뿐이다. 바인딩 대상 id(`CombatHpBarController`·`CombatInputController`·`LevelExpHudController` 속성 기본값 UUID 전부)가 현재 파일에 그대로 있다. HUD 16개의 위치·크기·RUID·색·글자(2-2·2-3·2-3a 기록 값)와 버튼 4개(140×140, 십자 x 720~1200·아래에서 110~, 공격 버튼 [-70,-270,70,-130]), BattleSignals(x 510~1410, 위에서 100~280)가 이전 기록과 같다. → 중단하지 않고 이 파일 위에서 편집했다.
- 범위 밖 재저장 파일 처리: `map/map01.map`(MonsterManager `CurrentMonsterDataId: 0` 1줄 추가)·`MonsterData.userdataset`(`CoreVersion` 26.10 → 26.11 1줄)은 고치지 않았다. 작업 전·후(Play·Stop·refresh 뒤 포함) `map/map01.map` SHA-256 `dc8614e3157531a9a1b47189087d298bc74722a47d8e1bffbeee4b045747ff6a`(2-3a까지의 `fea8f278…`와 다르다 — 위 Maker 재저장), `MonsterData.userdataset` blob `c7990469b1ff8d46dcacbd5a27aa94c14d400306`(HEAD `04fe0105…`).

#### 변경 파일 (제품, 커밋에 넣을 것)

| 파일 | 요지 |
| --- | --- |
| `ui/CombatScreen.ui` | UIBuilder(`load` → `patchComponent`·`addComponent`·`rename`·`patch` → `write`)로만 편집. 기존 엔티티 id 불변(`Portrait` `17932d4b…`, `Image` `f270ed3f…`, 예전 `Line` `e68b76a3…`). `ui_lint` clean(오류·경고 0). 작업 트리 파일 blob(Stop 뒤) `b4d478ef950767d41c77129ca2d296112a34b472`(HEAD `2b3c6b1ed9a02a8db45715db461986e11b368108`). HEAD 대비 줄 수(611 추가·596 삭제)에는 Maker 재저장의 키 순서·파생 값 차이가 섞여 있다 |
| `Docs/ProjectSkill/Engineering/AssetList.md` | 초상 틀 바닥·테두리 두 행(`1e5e576f…`·`30dbddd9…`)을 새 틀 두 행(`9eee37f2…`)으로 교체 |

변경 요지(`ui/CombatScreen.ui`, 1920×1080 UI px):

| 엔티티 | 이전(2-3a) | 이후 |
| --- | --- | --- |
| `MonsterHpBar/Portrait` | 48×48, `1e5e576f…`(둥근 마스크) Simple, 색 #1B223D, 위치·피벗·id 그대로 | 48×48(x 454~502·위에서 24~72 그대로), `9eee37f21d974889947d021f08bcda62`(Tint_Square_R10) Sliced, 색 #FFFFFF(바깥 틀·테두리 역할), `MaskComponent` Shape Rect(0) 추가. 저장 상태 Enable false 그대로 |
| `Portrait/Base`(예전 `Portrait/Line`, 이름만 바꿔 id 재사용) | 48×48 `30dbddd9…` Simple, 색 #FFFFFF(테두리) | 44×44, `9eee37f2…` Sliced, 색 #1B223D(예전 바닥 색을 그대로 복사: r 0.105882354·g 0.13333334·b 0.239215687), 그리는 순서 0(Image보다 먼저) |
| `Portrait/Image` | 40×40 가운데(y 0), Simple·AspectOnly, 알파 0·빈 RUID | 40×40·Simple·AspectOnly 그대로, 위치 y **-18**, 그리는 순서 1. 저장 상태(알파 0·빈 RUID)는 컨트롤러가 그림과 함께 넣는 구조 그대로 |

그림 보정 최종값: y **-18**(Plan 시작값). 스크린샷 1장에서 잰 위아래 여백 차이가 0.1 UI px 안이라 **조정하지 않았다**(아래 "화면 관찰"). 안쪽 바닥을 새 엔티티가 아니라 `Line` 재사용으로 만든 이유: Plan "다시 쓰거나" 허용, 엔티티 수·id 유지. 이름은 역할에 맞게 `Base`로 바꿨다(코드·바인딩이 `Line`을 참조하지 않음: 속성 기본값 전수 확인).

#### 기본 검증 (Maker MCP 실제 근거, 한 Play 주기)

빌드: `maker_refresh_workspace` 뒤 `maker_build_logs` 97건 모두 Info(LIA 1114·1115, 2-3a와 같은 건수)이고 `rror` 검색 0건. Play 중 `maker_console_logs`의 `LEA-`·`attempt to`·`rror` 검색 모두 0건. UIBuilder `write()`의 `ui_lint`: clean. 콘솔에 이전 Play 로그가 남아 있을 수 있어(`maker_clear_logs` 금지) 아래는 이번 Play(10:21 이후) 시각의 줄만 근거로 쓴다.

| 기준 | 결과 | 근거(요약) |
| --- | --- | --- |
| V26 틀 구조 | PASS | UIBuilder로 다시 읽음: `Portrait` 48×48·위치 (-8, 0)·피벗 (1, 0.5) 그대로, RUID `9eee37f2…`·Type Sliced(1)·색 (1,1,1,1)·MaskComponent Shape Rect(0, Enable true). `Base` 44×44·`9eee37f2…`·Sliced·색 #1B223D·그리는 순서 0, `Image` 40×40·Simple·PreserveSprite AspectOnly·y -18·그리는 순서 1(Base 뒤). `Portrait`·`Image` id 불변, 저장 상태 Portrait Enable false·Image 알파 0·빈 RUID. lint 오류·경고 0. 런타임 프로브(클라이언트 `[VRF] PROBE c2-3b`, 10:22:10): `portrait enable=true mask=true maskEnable=true maskShape=Rect frameType=Sliced baseType=Sliced imgType=Simple imgPres=AspectOnly imgAlpha=1.0 imgY=-18.0` |
| V27 화면 | PASS(coder 몫, 아래 한계) | 아래 "화면 관찰" |
| V28 회귀 | PASS(coder 몫) | 클라이언트 `[VRF] CombatHpBar opponent id=1 name=머쉬맘 portrait=00763612e00a41ec8574262fbe220f96 shown=true`(10:21:24), 몬스터 HP 그림 `hp=100.0/100.0 width=892.0 text=100 / 100 name=머쉬맘`. 서버 프로브로 몬스터 처치(`PROBE c2-3b kill … dataId=1`, 10:22:26) → 이 시점 플레이어가 이미 패배해 결과 팝업이 열려 있었다(`BattleResult shown … result=DEFEAT`, 10:22:10) → 클라이언트 프로브로 `_UIPopup:OnClickResult()`(= "다시 전투" 클릭 경로) → 서버 `Battle restart accepted … wasDead=true hp=100 monsterHp=100.0`(10:22:31), 같은 시각 클라이언트 `opponent id=1 name=머쉬맘 … shown=true` 재적용과 `monster draw hp=100.0/100.0 width=892.0`. 프로브로 다시 전투 뒤 초상 켜짐·마스크 켜짐·그림 알파 1.0·RUID 들어감 확인(10:22:36) |
| V11a 빌드·로그 | PASS | 위 "빌드" 참고 |

시험 보조(Play 안에서만, Stop으로 사라짐): 서버 프로브로 몬스터 `ApplyDamage(200)`, 클라이언트 프로브로 `_UIPopup:OnClickResult()` 호출·초상 컴포넌트 읽기. 콘솔에 `[VRF] PROBE c2-3b …` 로그가 남아 있다(`maker_clear_logs`는 쓰지 않았다).

#### 화면 관찰 (스크린샷 상한 1장 중 1장, 좋고 나쁨은 사용자 판단)

스크린샷: `<Maker 스크린샷 폴더>/maker_play_20261129_102126_943.png`(599×337, 해상도 1920×1080이라 화면 픽셀 1개 = UI 약 3.2 px). 전투 중 전체 화면이다. 초상 영역(UI x 430~530·위에서 10~86)을 같은 캡처에서 잘라 24배 확대(최근접)하고 48×48 사각형 경계(x 454~502·위에서 24~72)를 겹쳐 봤다(잘라낸 파일은 임시 작업 폴더에만 있다).

- 틀: **정사각형, 모서리만 조금 둥근** 모양(달걀형 아님). 바깥 흰 2 px 테두리가 위·좌·우에서 옅게 보이고(하늘색 배경 위라 밝은 푸른 흰색), 안쪽은 어두운 남색 바닥이다. 확대 이미지에서 48×48 경계 안에 틀이 가득 들어차고 경계 밖으로 나온 틀 픽셀은 없다.
- 그림(머쉬맘 얼굴): **틀 가운데**, 경계 밖으로 나온 픽셀 없음. 확대 이미지에서 그림 위·아래 끝이 경계에서 각각 약 4.8 UI px·4.7 UI px 떨어져 있어 위아래 여백 차이 약 0.1 UI px, 좌우는 약 -0.5 UI px(공차 안). 2-3a에서 관찰한 12 UI px 모자 튀어나옴은 사라졌다. 몸통 아랫부분이 틀 안 아래쪽까지 내려와 남색 빈 공간이 사라졌다.
- 이름 "머쉬맘"·HP 막대 100 / 100·막대 위치는 2-3과 같고 초상과 막대 사이 간격 8도 유지.
- **한계(통과로 세지 않음):** 그림이 보정으로 틀 안에 들어와 있으므로 `MaskComponent`가 실제로 틀 밖을 자르는지는 이 캡처로 볼 수 없다. 컴포넌트가 붙고 켜져 Shape Rect임은 런타임 프로브로 확인했다. 자르기 동작(예: 그림 y를 0으로 되돌려 모자가 튀어나오게 한 뒤 잘리는지)은 스크린샷 상한(coder 1장) 때문에 하지 않았다. 해상도가 낮아(UI 3.2 px/픽셀) 1~2 UI px 이내의 모서리·여백 미세 차이는 구분하지 못한다. 다른 몬스터 그림의 보정값은 미실시(Plan 위험: 피벗이 다르면 -18 부근이 안 맞을 수 있음).

#### 사용자 확인 필요

1. Plan V11(2-3b): 전투 시작 때 초상이 작은 정사각형 틀(모서리만 살짝 둥긂)이고 머쉬맘 그림이 틀 가운데에 있으며 틀 밖으로 나오지 않는지, 처치 뒤 "다시 전투"에서도 같은지, 이름·HP 막대·Lv 라벨은 그대로인지. 위 관찰은 coder의 해석이며 모양이 괜찮은지는 사용자 판단이다.

#### 미실시·남은 것

- `MaskComponent`가 틀 밖을 자르는 동작의 화면 확인, 사람 손 입력, 빈 `portrait` 행, 채팅 창을 연 상태의 겹침, 모바일·실기기, 다중 접속, 다른 몬스터 초상: NOT_RUN(tester·사용자 V11 또는 범위 밖).
- V22·V24·V25 전체 회귀 재확인은 하지 않았다(UI 틀 값만 바꾼 변경이라 코드·데이터 경로는 같다). 위 V28 로그로 이름·초상 출처·다시 전투 재적용만 확인했다.

#### Maker 재저장·범위 밖 변경

- 시작 때 이미 작업 트리에 있던 Maker 재저장 3개(`ui/CombatScreen.ui` 키 순서·파생 값, `map/map01.map` 1줄, `MonsterData.userdataset` 1줄)는 위 "시작 확인"대로다. `ui/CombatScreen.ui`는 이번 빌더 기록이 그 위에 얹혀 `[code]` 커밋에 함께 들어간다. `map/map01.map`·`MonsterData.userdataset`은 이번 범위가 아니므로 고치지 않았고 메인이 커밋에 포함하기로 한 대로 둔다.
- Stop·refresh 뒤 `git status --porcelain`: 문서(run·Plan·AssetList·WorkRecord)와 `ui/CombatScreen.ui`·`map/map01.map`·`MonsterData.userdataset`뿐이다. 이번에 새로 생긴 범위 밖 재저장 파일은 없다. 새 `.codeblock`·`.directory` 없음(새 `.mlua` 없음).
- 과정 메모: 조사용 UIBuilder 읽기 명령을 처음 한 번 셸에서 실행할 때 `.ui` 경로 문자열이 명령에 있어 훅이 막았다(`git diff --stat` 명령, 아무것도 실행되지 않음). 이후 경로는 빌더 스크립트 파일 안에만 두었다.

#### 인계

- Stop → `maker_refresh_workspace` → `maker_get_current_map` mode edit(map01), 2026-11-29. 이전 QA·리뷰(2-3 a592baf, 2-3a fff90a2 기준)는 초상 틀 모양 항목에 적용하지 않는다.
- tester가 볼 것: 초상 화면만(스크린샷 상한 1장, 전투 중, 확대는 잘라서). 정사각형 틀·그림 가운데·틀 밖 픽셀 없음, 다시 전투 뒤 유지(로그·프로브), `[VRF] CombatHpBar opponent …` 재적용. 마스크 자르기 동작(그림 y를 프로브로 0으로 되돌려 모자가 튀어나올 위치에서 잘리는지)은 정상 상태 확인과 스크린샷 1장을 나눠야 해서, 상한을 늘릴지는 메인·사용자 판단이다.

## QA 기록

### 회차 1 QA (2026-11-28 tester, 독립 실행)

#### 대상 버전·환경

- 대상: 커밋 `98fc391e312dbaf44cd6520def05dbff723b0b73`, 트리 `6fbb1435e8b32c18f3540cd3de58a6129a2d2d5d`, 부모 `5166949`. 시작 확인: `git rev-parse HEAD`·`HEAD^{tree}` 일치, `git diff --stat 5166949 HEAD` 19 files(coder 기록과 같은 목록, `map/`·`ui/`·`Environment/`·`Global/common.gamelogic` 변경 없음), `git status --porcelain` = 메인의 run.md 변경만.
- `map/map01.map`: 커밋 blob `9c49bf19d241bb6fc0f51078b0ed2e48f4c12f87`과 같음(시작·종료 동일). SHA-256 `22b6acbf8163ca880c30a4b2597a4b043954ba75d147e019660cb0d58de4987e`.
- Maker: 시작 `maker_get_current_map` = map01 / `0a0972ef-ad23-4e24-af63-afbd53120c1d`, mode edit(coder 사용 종료 확인). 맵 TileMapMode 0은 coder 조회와 Plan 근거를 따랐고 이번에 MapBuilder로 다시 읽지 않았다(맵 미수정). 종료 시 stop → refresh → `maker_get_current_map` mode edit.
- 코드 변경 없음(테스트 중 제품 파일 불변). V08 때문에 DataSet 2개를 임시로 바꿨고 원 바이트로 복원했다. 복원 뒤 SHA-256: `MonsterStatData.csv` `397e8693b0d5c0d341f4e46c820cbb29873244d9148b44934ebbf272868aecb9`, `PlayerLevelData.csv` `a16dc31da272c6730739fd6d6452a7dd803fe11f1f2834b8c735a7b4c84daf78`(원본과 일치, 복원 후 `git status`에 변경 없음).
- 방법: 실제 키보드(`maker_keyboard_input` W·A·D·S·↑←→↓)·실제 마우스(`maker_mouse_input`: 화면 버튼, "다시 전투")를 입력 경로 검사에 썼다. 승패·정산·재시작·정지 시험은 `maker_execute_script` 서버·클라이언트 프로브(논리 경로 검사)를 썼다. 시험 값(플레이어 HP 복구·`Level`/`Exp` 설정·`_UIToast.duration`=12)은 Play 안에서만 조절했고 Stop으로 사라졌다. `maker_clear_logs` 미사용. 로그는 Play 사이에 쌓여 있어(coder 기록 포함) 내 프로브의 `[TST]` 줄과 시각(13:02:56 이후)으로 구분했다.
- 스크린샷 4장(상한 5): 경로 앞부분 `<Maker 스크린샷 폴더>/`. ① `maker_play_20261128_130410_475.png` 승리 팝업(자연 승리), ② `maker_play_20261128_130546_561.png` 패배 팝업(HP 0 / 100, 머쉬맘 Home에서 stand), ③ `maker_play_20261128_130720_714.png` 레벨업 토스트(지속 12초로 늘림), ④ `maker_play_20261128_130730_630.png` 다시 전투 직후.

#### 기준별 판정

| 기준 | 판정 | 근거(요약) |
| --- | --- | --- |
| V01 승리 1회 | PASS | Play 시작(Lv1/0)에서 실제 W 탭 1회 + 입력 수락 지점(`RequestChangeState`) 반복으로 HP 100→0. 종료 직전 모든 행 `lv=1/0 rec=0`, 승리 뒤 `phase=ENDED res=VICTORY`, 기록 1줄 `granted=120 1/0→2/20 killExp=120 runId=''`. 승리 뒤에도 공격 요청을 계속 보냈지만(남은 타격·HitEvent) 정산 1회·`Battle result send` 1회(13:03:52). 결과 시점: 프로브 승리(`h:ApplyDamage`)에서 end 260.913 → die 끝 프레임 고정(`IsDieFinished`) 261.724 = 결과 전송 261.724(고정 직후, 선행 없음). 승리 팝업 스크린샷 ① 확인 |
| V02 패배 1회 | PASS | 자연 사망(방어 없음, 12×9타). 사망 clock 165.746(13:05:42), 사망 당시 몬스터는 도약 중 x=0.75로 `MonsterHome return start fromX=0.750 homeX=3.000 duration=0.500`. 사망 15초 뒤(clock 180.678) `phase=ENDED res=DEFEAT pHp=-8 dead=true pl=DEAD`, 몬스터 `IDLE` x=3.000 stand 클립, `curPlayer=nil`, 기록 `DEFEAT granted=0 killExp=120 2/20→2/20`. 결과 표시 동안 몬스터 상태 변화(ATTACK) 0건(변화 로그만 기록하는 모니터에서 사망 뒤 변화 없음). `CombatPause abort` 0건. 자동 부활 없음(`RespawnTime` 100000165.7). 패배 팝업 스크린샷 ② 확인 |
| V03 동시 전투 불능 | PASS(프로브) | 같은 호출에서 `pc.Hp=0` → 몬스터 `ApplyDamage(Hp)`: `res=DEFEAT`, 기록 `DEFEAT granted=0`, 팝업 1개(클라이언트 `패배 … 획득 EXP 0`). 참고: 이 프로브는 `ProcessDead`를 부르지 않아 플레이어가 `IsDead=false`·IDLE인 채 Hp 0이다(승패 판정의 "HP ≤ 0" 분기를 시험). 사망 상태와 함께인 동시 불능은 시험하지 않았다 |
| V04 중단 | PASS(일부) / 맵 이탈 NOT_RUN | ① 전투 중(ACTIVE) Stop → 로그 `Battle abort id=…-10 reason=duel lost settle=none result=none`, 다음 Play `phase=ACTIVE id=…-1 lv=1/0 recs=0`, 입력 차단·팝업 없음. ② 정지 팝업(`_UIPopup:Open`, 서버 `IsPaused=true`) 중 Stop → 다음 Play `paused=false frozen=0`, 몬스터 Body·State Enable true, 클라이언트 `wait(1)`가 1.01초에 완료(시간 배율 정상), 차단 없음. ③ 결과 팝업(패배) 중 Stop → 다음 Play `res=''`, `isResult=false`, 버튼 "확인"·취소 버튼 Enable 복원, 차단 없음. 실제 맵 이탈 경로는 없다(NOT_RUN, CombatFoundation-F03) |
| V05 중복 지급 방지 | PASS | 같은 id `Settle` 2회 → 둘 다 nil, Lv/EXP/기록 수 불변. `ShowResult` 2회 → 클라이언트 `opened=false` 2줄·토스트 추가 없음. 클라이언트에서 `Settle` 호출(ServerOnly) → 클라이언트·서버 값 불변. 클라이언트 `RequestRestart` 잘못된 id 2회 → `rejected reason=id`, 올바른 id 연속 2회 → 첫 번째만 `accepted`(두 번째 `reason=busy`) |
| V06 다시 전투 반복 | PASS | 한 Play에서 다시 전투 9회(실제 마우스 클릭 4회, 클라이언트 요청 5회+중복 시험). 매번 새 id(`-1`→`-10`), 몬스터 1개·`children=14`(맵 자식 목록 시작 때와 동일), HP 100, 플레이어 (0.00, 0.58)·HP 100·IDLE(패배 뒤 부활 `dead=false`), Level·EXP·기록 누적 유지, `paused=false frozen=0`, 정지 저장 목록 비어 있음. 사이클: 승리→패배→동시불능→승리를 3초 안에 반복해도 동일. 이펙트 추적·칸 표시는 화면 확인 못 했고(NOT_RUN), 스크린샷 ④(다시 전투 직후)에는 예고 칸·이펙트 잔존이 보이지 않는다 |
| V07 Level 계산 | PASS | `Level`/`Exp` 설정 후 `Settle`: Lv1/0+100→Lv2/0, +101→2/1, Lv1/50+100→2/50, Lv1/0+400→3/150, Lv4/200+120→5/0(granted 50), Lv5+120→5/0(granted 0), Lv4/0+1000→5/0(granted 250), Lv2/149+1→3/0, +0 승리→변화 없음, 패배→granted 0, KillExp 음수·빈 id·알 수 없는 result → nil. 기록 Before·After 일치 |
| V08 데이터 오류 | PASS(2건) | ① `PlayerLevelData` 4행 Level 7(빈틈): 경고 1회 `PlayerLevelData Level gap`, `spawn refused reason=levelTable`, 몬스터 0개·`phase=READY`·`curMonster=nil`. ② `mushmom` KillExp 빈 칸: 정상 스폰, 사용값 0(default 행), 승리 `granted=0`. 두 번 모두 원 바이트 복원·해시 일치·refresh 뒤 빌드 오류 0. 열 누락·잘못된 수(`abc`)·KillExp `1.5`는 이번에 다시 하지 않았다(coder 기록만, NOT_RUN) |
| V09 HP 표시 하한 | PASS | 자연 사망에서 서버 `Hp=-8`, 클라이언트 HP 문자 `0 / 100`(스크린샷 ②). 피해 숫자는 건드리지 않았고 HP 감소 12와 일치(100→88→76 …) |
| V10 2단계 회귀 | PASS(일부) | 클라이언트 봇이 동기화된 예고 값(`TelegraphRemaining`)을 보고 실제 입력 수락 지점(`RequestChangeState`)으로 대응. 확인: 패링 6회(`kind=PARRY rate=0`, HP 불변)·그로기(몬스터 `ATTACK→STUN` 1.517초→IDLE)·패링 뒤 반격 `manual cast count=10 factor=2.2`(몬스터 HP 100→80, 기본 10 대비 2배대)·저스트 회피 2회(`kind=JUST`, 슬로우 `duration=2.0 rate=0.5`, `ActionRate 1→0.5→1.0` 약 1.98초)·무방어 피격 `HIT` 12(100→88→76→64→52→40)·예고 앞 가드 `GUARD rate=0.4`(88→84)·특수 `UNGUARDABLE rate=1`(84→72)·die 1회 고정. 정지(`_UIPopup:Open`) 중 사망 → 정지 해제(`paused=false`)·결과 팝업이 열림(사망 우선, 아래 별도 항목). 이번에 하지 않은 것: 화면의 예고 칸·이펙트 모양, 슬로우·정지 중 이펙트 화면, 방향 대응 ANY 세부 경우 전수, 실제 사람 타이밍(저스트·패링 창)은 봇 입력이라 사용자 확인 대상. 이번 변경이 건드린 2단계 파일은 `MonsterAttackMotion`·`OrangeMushroomAttack`·`PlayerHealthComponent`뿐이며 위 경로에서 회귀는 보이지 않았다 |
| V11a 빌드·로그 | PASS | 시작·종료 `maker_build_logs`(`error`·`warn` 검색) 0건, 모든 Play(7회)에서 `LEA-`·`attempt to`·`LWA-` 0건. 새 경고는 V08 ①에서 일부러 낸 `PlayerLevelData Level gap` 1건 |
| 입력 차단(결과 팝업) | PASS | 승리 결과 팝업이 열린 상태(`InputBlocked=true`, `isResult=true`)에서 실제 키 W·A·D·S·↑←→↓와 화면 버튼 4개(공격·←·↓·→)를 차례로 눌렀지만 플레이어 `StateComponent` IDLE·x 0.000 유지(15초 모니터에 변화 줄 0). 대조: 차단이 없을 때 같은 화면 공격 버튼 클릭은 `pl=ATTACK`, 실제 W 탭도 공격(몬스터 HP 100→90)이다 |
| "다시 전투" 실제 마우스 | PASS | 시뮬레이터 좌표 (960, 634)(1920x1080, 아래 왼쪽 원점)를 4회 클릭 → 매번 팝업 닫힘, 새 id, 새 머쉬맘, 차단 해제 |
| 코드 대조(위조·범위) | PASS | `Settle`·`ShowResult`·`EndBattle` 등은 `ServerOnly`, 클라이언트가 부를 수 있는 서버 진입은 `MonsterManager.RequestRestart`(Server RPC) 하나로, `senderUserId`의 사용자 엔티티 = 현재 대결 플레이어·`ENDED`·id 일치·결과 표시됨·`busy` 아님을 서버가 확인한다. `ShowBattleResult`는 `Client` RPC(서버→클라이언트, 서버 값 변경 없음). `Level`·`Exp`·`BattlePhase`·`BattleId`·`BattleResult`는 `@Sync`(클라이언트 쓰기는 전파되지 않음). 변경 19개 파일은 Plan 표의 책임 범위 안이며 `PlayerStateControl`·`ui/*.ui`·`map/map01.map` 미변경. `Global/DefaultPlayer.model`은 hook 규칙상 셸로 diff를 읽지 못해 줄 단위로 보지 않았다(런타임에서 `script.PlayerLevelComponent`가 붙어 동작하고 다른 컴포넌트 영향은 보이지 않음) |

#### 부가 관찰·한계

- 사망 우선 경계(V10 일부): 정지 팝업 중 사망 시 서버 `AbortCombat` → 정지 해제 → 결과 팝업(`isResult=true`, `blocked=true`)이 열렸고, "다시 전투" 클릭 뒤 버튼 "확인"·취소 버튼·차단 모두 복원됐다. 문제 없음.
- Play 직후 첫 실제 W 탭 1회는 반응이 없었다(13:03경). 원인 미확정(입력 포커스·상태 일시 가능). 이후 W·화면 버튼은 매번 동작했다. 재현 조건을 못 잡아 결함으로 올리지 않는다.
- 결과 팝업을 230 UI px 위로 올린 상태에서 레벨업 토스트("레벨 업! Lv.4")의 알약이 팝업 위쪽 가장자리와 겹친다(스크린샷 ③, 글자는 읽힘). 토스트 지속은 시험용 12초로 늘린 상태였고 기본(약 2초)은 확인하지 않았다. 사용자 판단 항목이다.
- Plan V11 3번 문구 "두 번째 레벨업(누적 270 → Lv3)"은 데이터와 맞지 않는다: 승리 한 번 120이라 두 번째 승리 뒤는 Lv2/EXP 140, Lv3는 **세 번째 승리**(누적 360, Lv3/EXP 110)에서 된다(실측 Lv2/140 → Lv3/110). 제품 결함이 아니라 Plan 문구 오류로 보고 planner·reviewer에게 알린다.
- 판정 순간 `EXP 기록`: R08a 기록의 `killExp`는 패배 때도 표 값(120)이 남고 `grantedExp`만 0이다(Plan "killExp(표 값)"과 일치).
- 환경 오류(MCP 인증·연결 등) 없음. 재시도 없음.

#### 미실시(통과로 세지 않음)

- 실제 맵 이탈 중 종료, 모바일·실기기 터치, 재접속, 다중 접속.
- V08 일부(열 누락·잘못된 수·`KillExp` 잘못된 값).
- 화면의 예고 칸·이펙트·슬로우/정지 중 이펙트, 레벨업 토스트 기본 지속 시간, 사람의 입력 타이밍 감각(V11).
- `Global/DefaultPlayer.model` 줄 단위 diff.

#### 사용자 V11 확인 안내

모두 PC Maker에서 Play로 한다. Play 직후 Lv1·EXP 0이다.

1. 방어 없이 W(또는 ↑)를 반복해 머쉬맘 HP를 0으로 만든다(10회 정도, 맞아도 된다). die 끝 모습에서 멈춘 뒤 승리 팝업이 위쪽에 뜬다: 승리 / 상대 머쉬맘 / 획득 EXP 120 / `Lv.1 (EXP 0) → Lv.2 (EXP 20)` / 레벨 업!, 그리고 "레벨 업! Lv.2" 토스트(약 2초).
2. 팝업이 떠 있는 동안 방향키·WASD·화면 버튼을 눌러 본다. 캐릭터가 아무 동작도 하지 않아야 한다.
3. "다시 전투"를 누른다. 팝업이 닫히고 새 머쉬맘(HP 100/100)과 가운데 칸 HP 가득 플레이어가 선다. Level·EXP는 그대로여야 한다.
4. 이번에는 아무것도 하지 않고 맞는다(약 9타, 약 35~40초). 확인할 것: 플레이어가 쓰러진 채 패배 팝업이 뜬다 / 획득 EXP 0 / Level·EXP 그대로 / 플레이어 HP 문자 `0 / 100` / 5초 이상 지나도 일어나지 않음 / 머쉬맘은 처음 자리(오른쪽)에서 서 있음.
5. 다시 전투를 눌러 이어서 승리한다. Lv3는 **세 번째 승리**에 된다(두 번째 승리 뒤는 `Lv.2 (EXP 140)`, 세 번째는 `Lv.2 (EXP 140) → Lv.3 (EXP 110)`). Plan의 "누적 270" 문구는 틀렸다.
6. 이상이 없으면 결과 팝업·토스트 모양과 "다시 전투" 동작을 V11 5번으로 본다.

특히 볼 두 가지(coder 지적):
- 쓰러진 모습: 누운 자세가 아니라 엔진 기본 DEAD 모습, 곧 **흰 유령처럼 서 있는 모습**이다. "쓰러진 채"로 충분한지 판단해 주세요. 부족하면 새 애니메이션이 필요하며 연결 전에 기존 세팅 목록(GUARD→alert·ATTACK→attack·MOVE→walk, DEAD 엔진 기본)과 후보를 보여 주고 묻는다.
- 결과 팝업 위치: 플레이어·몬스터가 보이도록 결과 팝업만 **위로 230px 올렸다**(Plan에 없던 표시 조정). 마음에 들지 않으면 `UIPopup.ResultPanelOffsetY`를 0으로 되돌린다. 레벨업 토스트가 팝업 위쪽 가장자리와 겹쳐 보이는지도 함께 봐 주세요.
- 참고(선택): 동시 전투 불능 프로브 시연은 사용자가 원할 때 tester가 시연한다.

### 회차 2 QA (2026-11-28 tester, 독립 실행)

#### 대상 버전·환경

- 대상: 커밋 `3dd0cb6aefe207fc77bdb3febf70f11a59093d3c`, 트리 `802df669089e7c787c0dfc4c5adc764f0e506b03`. 시작·종료 `git rev-parse HEAD`·`HEAD^{tree}` 일치(coder 기록과 같음). 제품 blob 대조: `PlayerActionFxData.csv` e7f00a0, `PlayerLevelComponent.mlua` 1284f86, `LevelExpHudController.mlua` 5682782, `LevelExpHudController.codeblock` d02f17a, `ui/CombatScreen.ui` 2c32687(`git ls-tree`) 모두 같음. `git status --porcelain` = 메인의 run.md 변경만(시작·종료 동일). `map/map01.map` blob cb3cf57, SHA-256 `fea8f278fd912a7d820d1ea2f8be3303f8a552ca77af9859f5cd9b365b113062`(시작·종료 동일), `PlayerActionFxData.csv` SHA-256 `932939bfbf72c97e624385f20202dc67120adba25956ce87a0725cd825a14763`.
- Maker: 시작 `maker_get_current_map` = map01 / `0a0972ef-ad23-4e24-af63-afbd53120c1d`, mode edit(coder 사용 종료 확인). 맵은 수정하지 않아 `TileMapMode` 0은 coder·회차 1 근거를 따르고 다시 읽지 않았다. 종료는 stop → `maker_refresh_workspace` → `maker_get_current_map` mode edit. 제품·모델·UI·DataSet 파일 변경 0(Maker 재저장으로 바뀐 범위 밖 파일 없음).
- 방법: 입력 경로는 실제 키보드 W 1회(`maker_keyboard_input`)와 실제 마우스 "다시 전투" 클릭 1회(`maker_mouse_input`, (958, 631))를 썼다. 나머지 공격·승패·정산·재시작·정지·패링 대응은 `maker_execute_script` 프로브(논리 경로 검사: 클라이언트에서 입력 수락 지점 `PlayerStateControl:RequestChangeState` 호출, 서버에서 `ApplyDamage`·값 조절)다. 시험 값(플레이어 HP 복구, `Level`/`Exp` 설정, 결과 팝업 지연 방지용 `_T.resultShown`, 서버 `Settle` 직접 호출)은 Play 안에서만 조절했고 Stop으로 사라졌다. `maker_clear_logs` 미사용. 콘솔 로그는 coder 기록이 남아 있어 내 프로브 `[TQ]` 줄과 시각(18:17 이후)으로 구분했다. 로그 id는 Play마다 `userId-1`부터라 coder 때와 겹친다.
- 로드: msw-general·msw-ui-system·msw-scripting(verify-checklist)·builder-protocol core/ui·ui-fundamentals와 Foundation 참조 4개·platform-maple. 제품 파일은 수정하지 않았고 `.ui`는 UIBuilder로만 읽었다.

#### 기준별 판정

| 기준 | 판정 | 근거(요약) |
| --- | --- | --- |
| V12 HUD 처음 값 | PASS | Play 시작마다(2회) HUD `Lv.1 \| EXP 0 / 100`, 채움 너비 0.0, 서버·로컬 값 1/0/100(`[TQ] p2 t0`). 첫 `[VRF] LevelExpHud draw`는 `level=1 exp=0 required=100 ... Lv.1 \| EXP 0 / 100` 1줄이고 `MAX` 줄 없음(동기화 기본값 가드 동작). 스크린샷 1: 화면 아래 중앙에 "Lv.1"과 막대 안 "EXP 0 / 100", 십자 버튼·좌상단 채팅과 겹치지 않음 |
| V13 정산 반영 | PASS | 자연 승리(실제 W 1회 + 클라이언트 공격 호출): 치명타 직전(몬스터 HP 10) HUD `Lv.2 \| EXP 20 / 150`(불변), 승리 확정 순간 HUD `Lv.2 \| EXP 140 / 150`(w=507.7 = 544×140/150), 결과 팝업 열림(+0.8초)에도 같은 값, 입력 차단 true. 다음 승리 `Lv.3 \| EXP 110 / 200`(w=299.2). 첫 승리(프로브 처치) Lv1/0→Lv2/20(w=72.5, 정산 직후 HUD 확인). 패배 자연 1회(방어 없음, 사망)와 동시 불능 프로브: HUD `Lv.1 \| EXP 0 / 100`·`Lv.3 \| EXP 150 / 200` 그대로(w=0.0·408.0), 서버 기록 granted 0. HUD 값은 서버 정산 직후, 결과 팝업보다 약 0.8초 먼저 바뀐다(Q17 (가)) |
| V14 레벨업 연출 1회 | PASS | `[VRF] LevelUp fx` + `sfx kind=levelup` 로그를 정산마다 확인: 첫 승리(Lv1→2) 1회, 같은 Play 두 번째 승리(레벨업 없음, Lv2/20→2/140) 0회(`fx id=…-3` 검색 0건), 패배 0회(이 Play의 id `-1`에는 coder 때 줄만 있음), 세 번째 승리(Lv2→3) 1회, 동시 불능 0회(`fx id=…-7` 0건), 프로브 다단 `Settle`(Lv1→3, killExp 400) 1회, Lv4→5 정산 1회, Lv5 승리(granted 0) 0회(`fx id=…-6` 0건), 같은 id `Settle` 두 번째는 nil이고 연출 줄 추가 없음. 팝업 다시 열기(`ShowResult` 2회)는 `opened=false` 2줄·`records 3→3`·토스트 추가 0·연출 0. 레벨업 토스트(`[VRF] LevelUp toast`)는 팝업이 열린 승리 레벨업에서만 1회씩(Lv3, Lv5). 연출 호출은 `PlayEffectAttached` 반환 serial 로그가 정산마다 1개 |
| V15 최고 레벨 | PASS | 프로브로 Lv4/200/250에 두고 자연 `EndBattle` 경로 승리(`ApplyDamage`): `after=Lv5/0`, granted 50, 연출 1회, HUD `Lv.5 \| MAX` 막대 가득(w=544.0). 이어서 다시 전투 후 Lv5 승리: granted 0, 연출 0, HUD 그대로 MAX·w=544.0, 오류 0. 스크린샷 3: "Lv.5"와 막대 가득 "MAX"(붉은 채움) |
| V16 배치·테마 | PASS(스크린샷은 일부) | UIBuilder로 사각형을 읽어 계산(1920×1080 중앙 원점): HUD 부모 x[-345,345]·y[-504,-464], 십자 버튼 최하단 y=-430(간격 34 UI px), 공격 버튼 y[-270,-130], 채팅 x[-940,-242]·y[69,508], BattleSignals·HP 바는 위쪽, 모바일 전용 버튼·조이스틱(`ActivePlatform` 2: x[-750,-550], [466,887])과도 겹침 0. 하위: Level x[-345,-225], Bar x[-215,345], 채움 최대 544 + 왼쪽 8 = 552 ≤ 560. `b.validate()` [] / `lintUiFile` 13건 모두 정보 L011(피벗), 오류·경고 0. 부품: Bar·Fill RUID가 Plan Q8 (가)와 같고(`43cdc2e1…`·`abb4776c…`) 색 #FFFFFF, Sliced(Type 1), 글자 `Level`·`Value` #FFFFFF@24 외곽선 없음. 스크린샷 1·3에서 막대·글자가 늘어나 깨져 보이지 않음. 십자 버튼의 테마(simplefantasy)가 같은지는 coder 기록을 따랐고 RUID를 다시 대조하지 않았다 |
| V17 회귀 | PASS(항목별 아래) | ① 자연 공격 1회: `hitEvents=10 hitEventTotal=10`, 몬스터 HP 100→90(피해 합 = HP 감소). ② 패링 반격 ×2.2: `parry.guard`에 가드 입력 → `kind=PARRY rate=0`, 반격 공격 `manual cast count=10 factor=2.2`, 몬스터 HP 100→80(피해 2×10). ③ 저스트 슬로우: 저스트 회피(`kind=JUST rate=0`, 이 Play에서 5회: parry.any·right·left 계열) 때마다 `slow applied duration=2.0 rate=0.5` 5줄. ④ 그로기: PARRY 뒤 `groggy applied` 1회. ⑤ 무방어 피격: 특수 `special.random` → `kind=HIT rate=1`. ⑥ 정지: `_UIPopup:Open` 중 서버 `IsPaused=true`, `Close` 뒤 `paused=false`·전투 ACTIVE 유지(참고: 정지 중에는 클라이언트 `wait`이 멈춰 같은 스크립트로 닫지 못했고 다른 스크립트로 닫음. 정지 시계 동작 그대로). ⑦ 동시 전투 불능(`pc.Hp=0` + 몬스터 `ApplyDamage` 같은 호출): `DEFEAT simultaneous=true`, granted 0, HUD 불변, 기록 7→8 1건. ⑧ 자연 패배 1회: 쓰러진 뒤 HUD 불변, 연출 0, 결과 팝업 전송. ⑨ 결과 팝업 중 입력 차단: 팝업 열림 시 `InputBlocked=true`, 다시 전투 뒤 false. ⑩ 다시 전투: 실제 마우스 클릭 1회로 새 id·새 머쉬맘·HUD 값 유지(Lv.2 EXP 140 / 150), 이후 클라이언트 요청으로도 매번 새 id(`-1`→`-7`)·Level 유지 |
| V11a 빌드·로그 | PASS | 시작·종료 `maker_build_logs` `error`·`warn` 검색 0건. Play 3회의 `maker_console_logs`: `LWA-`·`attempt to` 0건. `LEA-` 2건은 내 프로브 스크립트(`MakerScript` 스택, 패배 직후 `CurrentPlayer`가 nil인 상태에서 서버 프로브를 보낸 것)가 낸 `LEA-2007`이며 제품 스크립트 오류가 아니다 |
| 소리 재생 호출 | PASS(호출만) / 청취 NOT_RUN | 승리 레벨업 정산마다 `[VRF] sfx kind=levelup ruid=dbb38b4f user=있음` 1줄(서버 `Settle`→`PlayLevelUpFx`→`PlayMonsterSound`). 이번 Play의 정산 시각 18:19:10·18:20:46·18:21:17에 1줄씩. 소리 자체는 들어 보지 못함 |
| 정산 순간 이펙트(덮개 없이 밝게) | NOT_RUN(스크린샷 못 잡음) | 호출·serial 로그는 정산마다 1회(위). 그러나 화면으로는 확인하지 못했다. 스크린샷 2(`maker_play_20261128_181909_935.png`)는 같은 메시지로 처치 프로브와 `screenshot`을 보냈는데 처치(서버 t=119.277)보다 앞서 찍혀 HUD가 아직 `Lv.1`이고 이펙트가 없다. 스크린샷 3은 처치 후 약 2.3초에 찍혀 결과 팝업·검은 덮개가 이미 열린 뒤다. 상한 3장을 모두 써서 더 찍지 않았다. 실제 화면은 사용자 V11 2번이 처음 확인한다 |
| 다시 전투 뒤 HUD 유지·이전 연출 잔존 | PASS(HUD) / 연출 잔존 NOT_RUN | HUD 유지는 위(실제 클릭 뒤 Lv.2 140/150, 이후 Level 유지). 연출 잔존은 이펙트가 서버·클라이언트 모두 엔티티 트리(플레이어 자식 `AvatarRoot` 1개, 맵 자식 14개)에 나타나지 않아 트리로 확인할 수 없었고(레벨업 처치 전후 9초 샘플링 변화 0), 화면 확인은 못 했다. 로그상 새 전투에서 연출 호출 0회 |

#### coder가 알린 관찰 두 가지 — 사실 확인

1. **이펙트 크기:** 화면으로는 못 봤다. 수치만 확인: 클립 596×649 px(Plan 후보 표), `PlayEffectAttached` 배율 (1,1,1), PC 화면 높이 7.2 월드 단위(1 단위 = 100 px)라서 클립 전체 높이는 화면 높이의 약 90%이고 coder가 본 "약 40%"는 보이는 빛줄기 부분일 가능성이 있다(플레이어 배율이 1이 아니면 달라짐, 확인 안 함). 좋고 나쁨은 사용자 판단이다(NEEDS_DECISION).
2. **EXP 막대 채움 색:** 스크린샷 3에서 최고 레벨 가득 찬 막대가 붉은·진갈색 계열로 보인다(사실 확인, 색 #FFFFFF 명시에도 부품 원색이 붉은 계열). 막대 배경은 어두운 테두리 판이다. 좋고 나쁨은 사용자 판단이다(NEEDS_DECISION).

#### 부가 관찰·한계

- 스크린샷 3장 사용: ① `<Maker 스크린샷 폴더>/maker_play_20261128_181721_508.png` HUD 정산 전(`Lv.1`, `EXP 0 / 100`) ② `<Maker 스크린샷 폴더>/maker_play_20261128_181909_935.png` 정산 순간을 노렸으나 처치 전 장면(위) ③ `<Maker 스크린샷 폴더>/maker_play_20261128_182119_223.png` 레벨업(Lv4→5) 승리 결과 팝업·"레벨 업! Lv.5" 토스트 + 아래쪽 HUD `Lv.5 MAX`. 한 장은 목적(정산 순간 이펙트)을 이루지 못했다.
- 같은 메시지에서 여러 도구를 보낼 때 `maker_execute_script` 호출은 호출당 약 0.4~0.6초씩 걸리고 `screenshot`은 직전 호출 직후 바로 찍힌다(타이밍 시험 시 참고). 정산 순간 장면은 처치 후 `die` 길이(약 0.8초) 안에 찍어야 결과 팝업 덮개 전에 잡힌다.
- 서버 `ShowResult`는 `resultShown=true`면 더 열지 않는다. 정산 순간 장면을 노린 첫 Play의 두 번째 전투(Lv1→2, 프로브 처치)와 마지막 Play(연출 잔존 확인용)에서는 시험용으로 이 값을 true로 두어 팝업·토스트가 없다. 그 전투는 로그·HUD만 근거로 썼다. Lv2→3 등 나머지 레벨업 승리는 팝업·토스트가 정상으로 열렸다.
- 환경 오류 없음(MCP 인증·연결·도구 거절 없음). 재시도 없음.
- Play 직후 첫 W 탭은 이번에는 정상 동작(18:17:26 `manual cast id=1 count=10`)이었다. [BattleResult-T05]는 재현되지 않았다.

#### 미실시(통과로 세지 않음)

- 정산 순간 레벨업 이펙트가 덮개 없이 밝게 보이는 실제 화면, 이펙트 크기·위치의 화면 판단, 소리 청취, 이전 연출 잔존의 화면 확인.
- 모바일·실기기 안전 영역·터치, 다중 접속, 방향 대응 ANY 세부 전수와 사람 타이밍(저스트·패링 창)은 봇 입력으로만 봤다(V11 대상).
- 레벨업 토스트 기본 지속 시간 확인(회차 1과 같은 경로).
- 첫 Play의 `@Sync` 도착 전 첫 프레임(수 ms)은 프로브로 포착하지 못했다. 가장 이른 프로브(Play 시작 약 1~2초)와 첫 draw 로그는 기본값 `Lv.1 | EXP 0 / 100`이며 `.ui` 저장값도 같은 글자·너비 0이라 어색한 표시는 로그상 없다.

#### 사용자 V11(회차 2) 확인 안내 점검

Plan 안내 5개는 시험 결과와 맞다. 보완 권장 두 가지:
- 2번: 레벨업 이펙트·소리는 "머쉬맘 HP가 0이 되는 순간" 시작하고 결과 팝업은 약 0.8초 뒤에 열려 검은 덮개로 가려지므로, 이펙트는 처치 직후 약 1초 안에 눈여겨보라고 적는 것이 좋다. HUD가 Lv2, EXP 20 / 150으로 바뀌는 시점도 같은 순간(팝업보다 약 0.8초 먼저)이다.
- 3번: 다시 전투 버튼은 실제 클릭이 동작했다. 두 번째 승리(Lv2, EXP 140 / 150)·세 번째 승리(Lv3, EXP 110 / 200)와 레벨업 연출 유무가 맞다.

### 회차 2-2 QA (2026-11-28 tester, 독립 실행)

#### 대상 버전·환경

- 대상: 커밋 `487b5e7c9f6f814dd201c6a626f2cecaefd36f21`, 트리 `00bcd4e78a6106fd73aafc72b32fa7ccc209a0bb`(부모 3dd0cb6). 시작·종료 `git rev-parse HEAD`·`HEAD^{tree}` 일치(coder 기록과 같음). 제품 blob 대조(`git ls-tree`): `CombatHpBarController.mlua` 10a89cd, `LevelExpHudController.mlua` 821dfe4, `ui/CombatScreen.ui` a062559 모두 같음. `git status --porcelain` = 메인의 run.md 변경만(시작·종료 동일). `map/map01.map` SHA-256 `fea8f278fd912a7d820d1ea2f8be3303f8a552ca77af9859f5cd9b365b113062`(시작·종료 동일). 이 회차 시험 중 제품 파일 변경 0, Maker 재저장 범위 밖 파일 0.
- Maker: 시작 `maker_get_current_map` = map01 / `0a0972ef-ad23-4e24-af63-afbd53120c1d`, mode edit(coder 사용 종료 확인). 맵을 건드리지 않아 `TileMapMode` 0은 회차 1·2 근거를 따르고 다시 읽지 않았다. 종료는 Stop → `maker_get_current_map` mode edit. 빌드 로그 `error`·`warn` 검색 0건(시작), `rror` 0건(종료). `maker_refresh_workspace`는 쓰지 않았다(제품 변경 없음). `maker_clear_logs` 미사용: 로그는 coder 기록이 남아 있어 시각(22:55 이후)·`[TQ]` 표지로 구분했다.
- 방법: UI 배치는 UIBuilder로만 읽어(스크립트 파일 안에 경로) 사각형을 직접 계산했고 `lintUiFile`·`validate()`를 돌렸다. 실행은 Play 2회. 입력 경로는 실제 `maker_keyboard_input` W·위 화살표, 실제 `maker_mouse_input` "다시 전투" 클릭(좌표 958, 631)을 썼다. 승패·값 조절·타이밍은 `maker_execute_script` 서버 프로브(논리 경로 검사: 몬스터 `ApplyDamage`, 플레이어 `Hp`, `Level`/`Exp`/`RequiredExp` 설정)이고 Play 안에서만 바꿨으며 Stop으로 사라졌다.
- 로드: msw-general·msw-ui-system·msw-scripting(verify-checklist)·builder-protocol core/ui §3과 Foundation 참조 4개·platform-maple(map01 TileMapMode 0).

#### 기준별 판정

| 기준 | 판정 | 근거(요약) |
| --- | --- | --- |
| V18 배치 | PASS(채팅을 연 겹침은 NOT_RUN) | UIBuilder 사각형(1920×1080, "위에서"·"아래에서"): `MonsterHpBar` 위 가운데 900×48, x 510~1410, 위에서 24~72. `BattleSignals` x 510~1410, 위에서 100~280 → 간격 28 px, 겹침 0. PC 예약 구역(0~260×0~170, 1700~1920×0~130)과 겹침 0. 자식: `Fill` 892×40(x 514~1406), `Label` 300×40 가운데, `Name` 280×40 왼쪽(x 526~806) — `Name`·`Label`(x 810~1110) 겹침 0. `PlayerHpBar` 왼쪽 아래 x 40~400, 아래에서 32~76, `Fill` 352×36: Level·EXP 띠(x 615~1305, 아래 36~76)와 215 px, 십자 버튼(x 720~, 아래 110~)과 320 px, 모바일 조이스틱(x 210~410, 아래 130~330)과 세로 54 px, 모바일 점프·공격 버튼(오른쪽)과 겹침 0. HUD 안: `LevelLabel` x 615~671, `Level` x 679~739, `Bar` x 745~1305(왼쪽에서 130+). 오차 없음. `lintUiFile`: 정보 L011 15건(피벗)만, 오류·경고 0. `validate()` []. 겹침 기록만(Q21): UIChat(x 20~718, 위 32~471)와 몬스터 막대 x 510~718 구간 208×40, 레벨업 토스트(x 854~1067, 위 24~104)와 213×48, 결과 팝업 덮개와 막대 전체. 스크린샷 1에서 새 배치가 보이고 판정 문구·십자 버튼과 겹치지 않음 |
| V19 HP 막대 값 | PASS | 처음 `[VRF] CombatHpBar monster draw hp=100.0/100.0 width=892.0 text=100 / 100 name=머쉬맘`. 실제 W 공격 1회(manual cast count=10) 뒤 `hp=90.0/100.0 width=802.8 text=90 / 100`. 플레이어는 자연 피격 `88/100 width=309.8`. 처치 `hp=0.0/100.0`, 이름 유지. 패배(자연, 방어 없이 피격 누적): `player draw hp=-8/100 width=0.0 text=0 / 100`(R13 하한). 다시 전투 4회 모두 새 머쉬맘 `100.0/100.0 width=892.0 text=100 / 100 name=머쉬맘`(22:56:39·22:57:36·22:58:07·22:58:18, 패배 뒤 부활 `wasDead=true` 1회 포함), 플레이어 100 / 100. 바인딩 쌍(플레이어 Fill·Label, 몬스터 Fill·Label, 이름) 모두 그림 로그에 나옴. 스크린샷 1: 위 가운데 막대에 "머쉬맘"·"100 / 100", 왼쪽 아래 플레이어 막대 |
| V20 EXP·Lv 표시 | PASS(화면 선명도는 사용자 판단) | `.ui` 값: `LevelExpHud/Bar/Fill` 그림 `a40db267…`, 색 (0.969, 0.855, 0.435)=`#F7DA6F`, Sliced. `Value`·`Level` 글자 외곽선 #2D2D2D 0.2, `LevelLabel` `176b2949…` 56×24. 값은 이전 회차와 같다: 처음 `level=1 exp=0 required=100 width=0.0 text=1 \| EXP 0 / 100`, 첫 승리 `level=2 exp=20 required=150 ratio=0.133 width=72.5 text=2 \| EXP 20 / 150`, Lv5 `level=5 exp=0 required=0 ratio=1.000 width=544.0 text=5 \| MAX`(Lv4/200/250 설정 뒤 승리, granted 50, `Settle … after=Lv5/0`). 화면: 스크린샷 2에서 노랑 채움 일부·"EXP 20 / 150" 외곽선 글자·Lv 숫자 "2"가 읽힌다. Lv5 MAX는 결과 팝업 덮개 아래(스크린샷 3)에서 노랑 채움이 가득 차고 "MAX"가 보이나 어둡게 가려져 깨끗한 MAX 화면은 못 잡았다(스크린샷 상한 3장) |
| V21 회귀 | PASS(항목별) | ① 레벨업 연출 1회: 내 Play에서 `LevelUp fx` id -2(Lv1→2)·-3(Lv4→5) 각 1회, 레벨업 없는 승리(Lv5, granted 0, id -4)·패배(id -1)는 0회, 토스트 `LevelUp toast level=2`·`level=5` 각 1회. ② 정산 1회: `Settle` 전투 id당 1줄(`records` 1→4), 같은 id 중복 없음. ③ 결과 팝업 중 실제 키 입력 차단: 두 번째 Play에서 팝업 열림(`popup open … inputBlocked=true` 22:58:51) 뒤 22:58:55~57에 W·위 화살표 실제 탭 → `manual cast` 새 로그 0(마지막 줄은 이전 Play의 22:56:43). 첫 Play에서는 같은 W가 팝업이 닫힌 뒤 `manual cast id=5 count=10` 1회로 동작. ④ 다시 전투 반복: 실제 마우스 클릭 4회 + 두 번째 Play 1회, 매번 새 id·`popup closed inputBlocked=false`. ⑤ HP 0 하한: 위 V19. ⑥ 같은 id 레벨업 연출은 정산 1회와 함께 1회뿐 |
| V11a 빌드·로그 | PASS | 시작·종료 `maker_build_logs` `error`·`warn`·`rror` 0건. Play 2회의 `maker_console_logs`: `attempt to`·`LEA-`·`LWA-`·`rror` 검색 0건 |

#### 스크린샷(상한 3장 중 3장 사용, 이 폴더는 메이커 기본 스크린샷 폴더)

1. 전투 중 새 배치 전체: `<Maker 스크린샷 폴더>/maker_play_20261128_225523_938.png` (572×322). 위 가운데 큰 막대(이름 "머쉬맘", 100 / 100), 왼쪽 아래 플레이어 막대(76 / 100, 초록), 아래 가운데 "Lv" 라벨·숫자 1·EXP 막대(비어 있음, "EXP 0 / 100").
2. 처치 직후 HUD: `<Maker 스크린샷 폴더>/maker_play_20261128_225659_551.png` (825×464). 레벨업 이펙트가 화면 가운데에 보이는 순간(결과 팝업 열리기 직전). Lv 2, 노랑 EXP 채움 일부 "EXP 20 / 150", 플레이어 HP 40 / 100(노랑), 몬스터 막대 0 / 100.
3. 결과 팝업·레벨업 토스트가 열린 상태: `<Maker 스크린샷 폴더>/maker_play_20261128_225746_377.png` (825×464). Lv4→5 승리. 토스트 "레벨 업! Lv.5"가 위쪽 막대 가운데 위에 있고 팝업 패널이 위쪽 막대의 아래쪽을 덮는다. 아래 HUD는 덮개로 어둡다.

캡처는 PowerShell로 잘라 3~8배로 키워(원본 파일은 그대로) 확인했다.

#### 화면에서 본 사실(좋고 나쁨은 사용자 판단, NEEDS_DECISION)

- **Lv 라벨 모양·선명도:** 825×464 캡처를 8배 키운 모습에서 라벨은 회색 금속 캡슐 안에 작은 흰 표식 몇 개가 있는 모양이다. 이 캡처 크기에서는 글자 "Lv"로 읽히지 않는다(572×322 캡처에서는 더 작다). 실제 화면(1920×1080, 56×24)에서의 읽힘은 못 봤다. 숫자(외곽선 흰 글자)는 또렷하다.
- **노랑 두 가지:** 스크린샷 2에서 EXP 채움(옅은 금빛 `#F7DA6F`)과 플레이어 HP 40 / 100 채움(진한 노랑, HP 20~50% 구간색)이 같은 줄에 있고 색이 달라 보이지만 둘 다 노란 계열이다. 이 순간 HP 글자 "40 / 100"의 앞 글자가 노랑 채움 위에 걸려 흰 글자 대비가 낮아 보인다(HP 글자는 외곽선 없는 #FFFFFF@20).
- **EXP 막대 모양:** 어두운 배경 + 노랑 채움. 채움 끝이 둥글고 Sliced로 늘어나 깨져 보이지 않는다. "EXP 20 / 150" 외곽선 글자가 노랑 위에서 읽힌다.
- **겹침(Q21 (가)):** 스크린샷 3에서 토스트가 위쪽 막대의 숫자 자리("0 / 100")를 가리고, 팝업 패널이 막대 아래쪽을 덮는다. 막대 안 이름 "머쉬맘"은 왼쪽에 보인다. 팝업은 모달이라 표시만 겹친다.
- 레벨업 이펙트가 막대 위쪽까지 닿는 모습(스크린샷 2)이 보인다. 새 애니메이션·이펙트를 붙이지 않았고 회차 2 그대로다.

#### 결함

없음.

#### 관찰(결함 아님)

- 두 번째 Play에서 "다시 전투" 클릭 직후(약 0.0~0.2초) 보낸 W 한 번은 `manual cast`가 없었고, 약 4초 뒤 두 번째 W는 `manual cast id=3`으로 동작했다. 첫 Play에서는 클릭 뒤 W가 바로 동작했다. 사람 타이밍으로 볼 항목이고 [BattleResult-T05](첫 W 무반응)와 같은 계열일 수 있다. 결함으로 올리지 않았다.
- 첫 Play 중 자연 패배가 내가 기다리는 동안 일어나(22:56:00, 방어 없이 피격 누적) 패배 경로(HP 0 하한 글자, 결과 팝업, 부활 후 다시 전투)를 실제로 확인했다.
- 첫 Play의 첫 `[VRF] CombatHpBar monster draw`는 `hp=0/0 width=0.0 name=`(몬스터 관리자 찾기 전 한 프레임)이고 곧 `100.0/100.0 … name=머쉬맘`으로 바뀐다. 로그상 표시 이상 없음(이전 회차와 같음).
- 로그 읽기 `maker_console_logs`는 검색어가 넓으면(예: `CombatCore`, `LevelUp`) coder 기록까지 합쳐 길게 나온다. 좁은 문구로 읽는 것이 좋다.

#### 미실시(통과로 세지 않음)

- 채팅 창을 연 상태의 겹침(사각형 계산으로만 208×40 기록. 스크린샷 상한 소진, 엔진 채팅 UI는 마우스 시뮬레이터로 열리지 않을 수 있음).
- 깨끗한 Lv5 MAX 화면(덮개 없는 상태), 실제 해상도에서 Lv 라벨 읽힘, 소리 청취, 모바일·실기기 안전 영역·터치, 다중 접속, 사람 타이밍(저스트·패링 창).
- 노랑 채움 가득 찬 막대의 외곽선 "MAX" 글자: 로그로 `MAX` 문자열·너비 544.0만 확인했고 화면에서는 어둡게만 보았다.

#### 사용자 V11(회차 2-2) 확인 안내 점검

Plan 안내 5개는 시험 결과와 맞다. 보완 권장:
- 1번: 판정 문구·십자 버튼과 겹치지 않음은 확인됐다. 채팅 창을 연 상태는 시험하지 못했으니 보고 싶으면 사용자가 열어 본다(막대 왼쪽 x 510~718 구간).
- 3번: 처치하면 레벨업 이펙트가 화면 가운데에 약 1초 보인 뒤 결과 팝업이 열린다. 그 뒤 EXP 막대·Lv 숫자를 보려면 "다시 전투"를 누르거나 처치 직후 아래쪽을 보면 된다. Lv 라벨(2배 키운 작은 그림)이 "Lv"로 읽히는지, 노랑 두 가지(EXP·HP 중간 구간)가 헷갈리는지도 같이 본다.
- 4번: 레벨업 승리일 때만 토스트가 위쪽 막대 가운데에 겹친다(약 2초). 레벨업이 없는 승리·패배는 팝업만 막대 아래쪽에 겹친다.

#### 인계

Stop → `maker_get_current_map` mode edit(map01), 2026-11-28. 사용 종료. 범위 밖 재저장 파일 없음. 이 QA는 487b5e7에만 적용한다.

### 회차 2-3 QA (2026-11-28 tester, 독립 실행)

#### 대상 버전·환경

- 대상: 커밋 `a592bafb779b8c8206a4f0db022db3193e8fdaec`, 트리 `3288a1eeb16237986403fa9248c41564b1ba0f85`(부모 487b5e7). 시작·종료 `git rev-parse HEAD`·`HEAD^{tree}` 일치(메인 지시값과 같음). 제품 blob(`git ls-tree`): `MonsterData.csv` 0aeb177, `MonsterManager.mlua` e2fa905, `CombatHpBarController.mlua` b16d3bb, `ui/CombatScreen.ui` 083cf6e 모두 같음. `git diff --stat 487b5e7 a592baf` 제품 4개(csv 4줄·MonsterManager 8줄·CombatHpBarController 52줄·CombatScreen.ui 487줄)와 문서 6개. `git status --porcelain` = 메인의 run.md 변경만(시작·종료 동일). `map/map01.map` SHA-256 `fea8f278fd912a7d820d1ea2f8be3303f8a552ca77af9859f5cd9b365b113062`(시작·종료 동일). 시험 중 제품 파일 변경 0, Maker 재저장으로 바뀐 범위 밖 파일 0.
- Maker: 시작 `maker_get_current_map` = map01 / `0a0972ef-ad23-4e24-af63-afbd53120c1d`, mode edit(coder 사용 종료 확인), `maker_get_world_info` worldId `970621b29ba945369d3dc8e90c301186`. `MapBuilder.read(...).getTileMapMode()` = 0(MapleTile). `maker_refresh_workspace`는 쓰지 않았다(제품 변경 없음). `maker_clear_logs` 미사용: 이전 Play 로그가 남아 있어 시각(23:26:41 이후)·`[T23x]` 표지로 구분했다. 종료는 Stop → `maker_get_current_map` mode edit.
- 방법: UI 배치는 UIBuilder로만 읽어(스크립트 파일 안에 경로) 사각형을 직접 계산했고 `lintUiFile`·`validate()`를 돌렸다. 실행은 Play 1회. 실제 입력: `maker_keyboard_input` W·위 화살표(결과 팝업 열림 중), `maker_mouse_input` "다시 전투" 클릭(좌표 958, 631) 5회. 승패·값 조절은 `maker_execute_script`(서버 `server_main`·클라이언트) 프로브로 논리 경로 검사이며 Play 안에서만 바꿨고 Stop으로 사라졌다(몬스터 `ApplyDamage(500)`, 플레이어 `Hp`=0, `PlayerLevelComponent` Level·Exp·RequiredExp 설정, `CurrentMonsterDataId` 0·99·1). 로드: msw-general·msw-ui-system·msw-scripting(verify-checklist)·Foundation 참조 4개·platform-maple·builder-protocol core/ui §3·EnvGuides.

#### 기준별 판정

| 기준 | 판정 | 근거(요약) |
| --- | --- | --- |
| V22 Lv 라벨 | PASS(화면 선명도는 사용자 판단) | UIBuilder 사각형(1920×1080): `LevelExpHud` x 601~1319(718), `LevelLabel` 84×36 x 601~685, `Level` 693~753, `Bar` 759~1319(560), `Bar/Fill` 최대 544·`Value` 767~1311. 서로 겹침 0. `PlayerHpBar`(x 40~400)와 201, `BtnBack`(x 720~860, 아래에서 110~250)와 세로 34, 모바일 점프(x 1426~)와 107 떨어짐. 그림 `176b2949…`·Simple·#FFFFFF 그대로. `lintUiFile` 오류·경고 0(정보 L011 16건 피벗), `validate()` []. 값: 시작 `Level` 글자 1·라벨 84×36(`[T23]` probe). 스크린샷(1장) 확대에서 "LV." 글자와 작은 화살표 표식이 읽힌다 |
| V23 초상 배치·부품 | PASS(모양은 사용자 판단) | `MonsterHpBar/Portrait` 48×48 x 454~502·위에서 24~72, `Image` 40×40(x 458~498, Simple·`PreserveSprite` 1), `Line` 48×48. 바닥 `1e5e576f…` Sliced #1B223D, 테두리 `30dbddd9…` Sliced #FFFFFF. 막대(x 510~)와 간격 8, `BattleSignals`(x 510~, 위에서 100~)·PC 예약 구역(x 0~260 / 1700~)과 겹침 0. 저장 상태 `Portrait` Enable false·`Image` 알파 0·빈 RUID(런타임에 켬). Play 중 클라이언트 프로브: `portraitEnable=true imgA=1.0`, `Portrait` 48×48, `Image`·`Line`의 `ImageRUID` MODDataRef 있음. 스크린샷 확대에서 틀(둥근 어두운 바닥+은빛 테두리)이 깨지지 않고 그림이 틀 안에 들어옴 |
| V24 이름·초상 출처 | PASS(빈 portrait 행 경로는 NOT_RUN) | 스폰 `[VRF] MonsterManager spawned … dataId=1`(서버 23:26:41), 클라이언트 `[VRF] CombatHpBar opponent id=1 name=머쉬맘 portrait=00763612e00a41ec8574262fbe220f96 shown=true`(같은 줄 이름·초상·행 id). 다시 전투 3회(서버 처치 → 결과 팝업 → 실제 마우스 클릭): 복귀 뒤 `portraitEnable=true imgA=1.0 name=머쉬맘 hpText=100 / 100 fillW=892.0 dataId=1`이 매번 같음(전투 id -2·-3·-4). 결과 팝업 열림 중에도 이름 유지(`name=머쉬맘 portraitEnable=true hpText=0 / 100 phase=ENDED result=VICTORY`). 프로브: `CurrentMonsterDataId=0` → `portraitEnable=false name=''`(`opponent id=0 … shown=false`), `=99` → `portraitEnable=false name=''`·경고 `[CombatHpBar] opponent info: row missing id=99` 이번 Play에서 1건(23:28:25), `=1` → `portraitEnable=true imgA=1.0 name='머쉬맘'` 복구. 패배 경로(아래 V25)에서도 이름·초상 유지. 결과 팝업 상대 이름은 서버 `_T.monsterName`(코드 변경 없음)이라 `Battle result send … VICTORY/DEFEAT` 정상. `portrait` 칸이 빈 행: Play 안에서 표를 바꿀 방법이 없고(DataSet 읽기 전용, 데이터 파일 수정 금지) 표에 그런 행도 없어 NOT_RUN. 코드 대조만: `portrait==""`이면 이름은 그리고 초상 틀만 숨기며 경고 1회(`portrait empty`) |
| V25 회귀 | PASS(HP 중간값은 일부) | ① 정산 전투 id당 1줄: `Settle` id -1~-5 각 1줄, `records` 1→5. ② 레벨업 연출 1회: `[VRF] LevelUp fx` id -1(Lv1→2, 23:27:19)·-3(Lv2→3, 23:27:54)·-5(Lv4→5, 23:28:58) 각 1회, 레벨업 없는 승리(id -2)와 패배(id -4)는 0회. Lv5 승리는 `granted=50 before=Lv4/200 after=Lv5/0`(남은 경험치 50만 지급). ③ HP 값: 처음 몬스터 `100 / 100 width 892`, 처치 `0 / 100 fillW 0.0`, 다시 전투 뒤 모두 `100 / 100 892.0`, 플레이어 패배 `0 / 100`(R13 하한, 프로브 Hp=0), 다시 전투 뒤 `100 / 100`. 일반 피격으로 HP가 중간 값(예: 90 / 100)이 되는 그림은 이번에 읽지 않았다(실제 W 1회 `manual cast id=11`은 확인, 그 피해 값은 미관찰 — 이 변경은 `UpdateBar`를 건드리지 않았다). ④ 결과 팝업 중 실제 키 입력 차단: 23:27:20 `popup open … inputBlocked=true` 뒤 실제 W·위 화살표·W 탭 → `manual cast` 새 로그 0(마지막 줄은 이전 Play의 23:06:24), 팝업을 "다시 전투"로 닫은 뒤 W 한 번은 `manual cast id=11`(23:29:12)로 동작. ⑤ 다시 전투 반복: 실제 마우스 클릭 5회(승리 3·패배 1·Lv5 1) 모두 새 전투 id(-2~-6)·`phase=ACTIVE`. 한 번은 클릭 직후 1초 안 프로브가 아직 `ENDED`·이전 id였고 약 6초 뒤 `ACTIVE`(-4)였다(서버 왕복 지연으로 보이며 이름·초상은 복귀 뒤 정상). ⑥ 패배 경로: 서버 프로브로 `Hp=0` → `Battle end … DEFEAT`·`Settle … granted=0 before=Lv3/110 after=Lv3/110 records=4`·`BattleResult shown … DEFEAT levelUp=false`, 패배 직후 `name=머쉬맘 portraitEnable=true playerText=0 / 100`, 클릭 뒤 `name=머쉬맘 monsterText=100 / 100 playerText=100 / 100 phase=ACTIVE`(-5). ⑦ Lv5 MAX: 승리 후 "다시 전투" → 덮개 없는 상태 값 `level=5 value=MAX fillW=544.0 labelSize=84×36`(`[T23p]`, 전투 -6 ACTIVE) |
| V11a 빌드·로그 | PASS | 시작·종료 `maker_build_logs` `rror` 0건·`arn` 0건. Play 중 `maker_console_logs` `LEA-` 0건·`attempt to` 0건. 경고는 프로브로 일부러 낸 `row missing id=99` 1건뿐 |

#### 스크린샷(상한 1장 중 1장 사용)

1. 전투 중 전체 화면: `<Maker 스크린샷 폴더>/maker_play_20261128_232646_878.png`(825×464). 위 가운데 막대 "머쉬맘 100 / 100"(초록 채움), 막대 왼쪽 초상, 왼쪽 아래 플레이어 막대 88 / 100, 아래 가운데 "LV." 라벨·숫자 1·"EXP 0 / 100". 같은 캡처를 PowerShell로 잘라 12~14배로 키워(원본은 그대로) 봤다.

#### 화면에서 본 사실(좋고 나쁨은 사용자 판단, NEEDS_DECISION)

- **초상 그림이 틀 위로 튀어나옴:** 14배 확대에서 머쉬맘의 주황 모자 윗부분(약 6~7 캡처 px, UI로 약 14~16 px)이 둥근 틀 테두리 위로 올라온다. 틀 안쪽은 어두운 바닥에 얼굴(살색 부분)만 들어오고 모자는 틀 밖에 걸친다. 틀은 깨지지 않았다. coder 관찰과 같다.
- **초상 틀 모양:** 틀 바깥 모양은 달걀형에 가깝고(48×48 Sliced) 막대와 간격이 있다. 그림이 틀보다 커서 정사각형 틀 안에 꽉 차지 않는다.
- **Lv 라벨 선명도:** 회색 금속 캡슐 안에 "LV."와 작은 화살표 표식. 확대에서는 계단 모양 가장자리가 있는 정수 3배 도트 느낌이고 흐림은 보이지 않았다. 825×464 캡처 크기에서는 작아서 읽는 데 확대가 필요하다. 실제 1920×1080 해상도에서의 읽힘은 사용자 확인.
- **이름 위치:** 막대 안 왼쪽 "머쉬맘", 가운데 "100 / 100"이 겹치지 않는다.

#### 결함

없음.

#### 관찰(결함 아님)

- 첫 W 무반응(T05 계열)은 이번에 재현되지 않았다. 다시 전투 뒤 실제 W 1회가 바로 동작했다(`manual cast id=11`). 사람 타이밍으로 볼 항목은 그대로 남는다.
- 첫 `[VRF] CombatHpBar opponent id=0 name= portrait= shown=false`가 `id=1`보다 먼저 한 번 찍힌다(몬스터 관리자 찾기 전 한 프레임, 이전 회차 HP 로그와 같은 현상). 화면 이상 없음.
- `maker_console_logs`는 검색어가 넓으면(예: `manual cast`, `result=DEFEAT`, `popup closed`) 이전 Play 기록까지 합쳐 길게 나온다. 프로브가 직접 찍는 `[T23x]` 표지를 쓰면 짧다.

#### 미실시(통과로 세지 않음)

- 채팅 창을 연 상태의 겹침: 엔진 채팅 UI는 `/ui` 아래에 없고(`DefaultGroup`·`CombatScreen`·`PopupGroup`·`ToastGroup`만) 마우스 시뮬레이터는 엔진 UI를 누르지 못한다. 스크린샷 상한도 1장이라 못 봤다. 사각형 계산으로만 기록: Plan 기준 UIChat x 20~718, 위에서 32~471이 초상 x 454~502와 막대 x 510~718 구간에 겹친다(2-2 Q21과 같은 범주).
- `portrait` 빈 행 경로(위), 다른 몬스터 초상(상대가 머쉬맘 하나), 실제 해상도에서 Lv 라벨 읽힘, 덮개 없는 Lv5 MAX 화면의 눈으로 본 모습(값은 위 ⑦만), HP 중간값 화면, 소리 청취, 모바일·실기기, 다중 접속, 사람 타이밍.

#### 사용자 V11(회차 2-3) 확인 안내 점검

Plan 안내 4개는 시험 결과와 맞다. 보완 권장:
- 1번: "LV." 글자는 3배에서 확대 시 읽힌다. 실제 화면에서 읽히는지는 사용자 판단이므로 그대로 둔다(안 읽히면 Q23 (다) "Lv.N" 글자).
- 2번: 틀 모양을 볼 때 "모자 윗부분이 틀 위로 튀어나온다"는 사실을 같이 안내하면 판단이 쉽다.
- 3번: "다시 전투를 눌러도 그림·이름이 그대로"는 3회 반복·패배 뒤·Lv5 뒤에서 확인됐다. 단, 처치한 순간 결과 팝업이 몬스터 막대 아래쪽을 덮어 그림은 팝업 뒤에 있다.
- 4번: 처치 때 EXP 노랑·레벨업 연출·결과 팝업이 2-2와 같다는 안내는 로그(연출 1회·정산 1회)와 맞다. 시각 모습은 사용자 확인.

#### 인계

Stop → `maker_get_current_map` mode edit(map01), 2026-11-28. 사용 종료. 범위 밖 재저장 파일 없음. 이 QA는 a592baf에만 적용한다.

### 회차 2-3b QA (2026-11-29 tester, 독립 실행)

범위: 초상 화면만(V26~V28, V11(2-3b) 안내, 스크린샷 상한 1장). 2-3a(fff90a2)의 초상 틀 모양 항목은 이 2-3b로 대체됐다. 2-3a에서 모양 외 값(크기 48×48·위치·그림 RUID·이름·출처·바인딩)은 이번 값 확인에 그대로 포함해 같은 결과였다.

#### 대상 버전·환경

- 대상: 커밋 `778871cc3772c2dd0ac7febbc9beb52bf2468161`, 트리 `a2da6130ae05e005ac1a75862a8b1d459ea13e70`(부모 fff90a2). 시작·종료 `git rev-parse HEAD`·`HEAD^{tree}` 일치(메인 지시값과 같음). 제품 blob(`git ls-tree`): CombatScreen UI 파일 `b4d478e`, `map/map01.map` `1a6c073`, `MonsterData.userdataset` `c799046` 모두 지시값과 같고 종료 때도 같음. `git status --porcelain` = 메인의 run.md 변경만(시작·종료 동일). `map/map01.map` 작업 트리 SHA-256 `dc8614e3157531a9a1b47189087d298bc74722a47d8e1bffbeee4b045747ff6a`(시작·종료 동일, 커밋 blob과 같은 내용). 시험 중 제품 파일 변경 0, Maker 재저장으로 바뀐 범위 밖 파일 0.
- Maker: 시작 `maker_get_current_map` = map01 / `0a0972ef-ad23-4e24-af63-afbd53120c1d`, mode edit(coder 사용 종료 확인). 이번 범위는 맵을 건드리지 않아 `TileMapMode`는 coder 기록(0, MapleTile)을 그대로 쓰고 다시 읽지 않았다. `maker_clear_logs` 미사용: 이전 Play 로그가 남아 있어 시각(10:26:06 이후)과 `[VRF] PROBE t2-3b` 표지로 구분했다. 종료는 Stop → `maker_refresh_workspace` → `maker_get_current_map` mode edit.
- 방법: 초상 구조는 UIBuilder 읽기(스크립트 파일 안에 경로)·`lintUiFile`·런타임 프로브(클라이언트 `maker_execute_script`)로 봤다. 실행은 Play 1회. 승패 처치와 "다시 전투"는 서버 프로브(`MonsterHealthComponent:ApplyDamage(200)`)와 클라이언트 프로브(`_UIPopup:OnClickResult()`)이며 논리 경로 검사다(실제 마우스·키 입력 아님). 시험값은 Play 안에서만 바꿨고 Stop으로 사라졌다. 로드: msw-general·msw-ui-system·msw-scripting(verify-checklist)·Foundation 참조 4개·builder-protocol core/ui §3·platform-maple.

#### 기준별 판정

| 기준 | 판정 | 근거(요약) |
| --- | --- | --- |
| V26 틀 구조 | PASS | UIBuilder(대상 파일 읽음): 엔티티 33개. `MonsterHpBar/Portrait` 48×48·위치 (-8, 0)·앵커 왼쪽 가운데·피벗 (1, 0.5)(coder 기록과 같음), RUID `9eee37f2…`·Type Sliced(1)·색 (1,1,1,1)·`MaskComponent` Shape Rect(0)·Enable true, 저장 상태 Enable false. `Portrait/Base` 44×44·위치 (0,0)·`9eee37f2…`·Sliced·색 (0.106, 0.133, 0.239, 1)(#1B223D)·그리는 순서(displayOrder) 0. `Portrait/Image` 40×40·Simple·`PreserveSprite` 1(AspectOnly)·위치 y -18·그리는 순서 1(Base 뒤)·저장 상태 알파 0·빈 RUID. 자식 순서 Base, Image(런타임 `Children` 읽기로도 같음). 엔티티 id: `Portrait` `17932d4b…`, `Image` `f270ed3f…`, `Base` `e68b76a3…`(예전 `Line` 재사용) — `CombatHpBarController.mlua`의 `portraitRoot`·`portraitImage` 속성 기본값 UUID와 일치(바인딩 불변). `lintUiFile` 오류 0·경고 0(정보 L011 피벗 16건, 이번 변경과 무관한 기존 패턴). 런타임 프로브(`PROBE t2-3b`, 10:26:23): `portrait enable=true size=(48,48) pos=(-8,0) type=Sliced color=(1,1,1,1) mask=true maskEnable=true shape=Rect`, `base enable=true size=(44,44) type=Sliced color=(0.106,0.133,0.239,1)`, `image enable=true size=(40,40) pos=(0,-18) type=Simple preserve=AspectOnly color=(1,1,1,1)`. (프로브의 `sibling=false`는 내 프로브가 부모 비교를 잘못 쓴 것이라 근거로 쓰지 않는다. 자식 순서가 같은 근거다) |
| V27 화면 | PASS(모양 판단·마스크 자르기는 아래, 사용자 판단) | 스크린샷 1장(아래)에서 초상 영역(UI x 430~530·위에서 10~86)을 같은 캡처에서 잘라 24배 확대(최근접)해 봄. 틀: 가로·세로 모두 약 15 캡처 px(= UI 48)인 **정사각형, 모서리만 조금 둥긂**, 달걀형 아님. 틀 밖으로 나온 그림 픽셀 없음(틀 바깥 하늘색 배경만). 그림(머쉬맘 얼굴·주황 모자): 틀 안 가운데, 위아래·좌우 여백이 각각 1~2 캡처 px로 비슷함. 해상도가 낮아(캡처 1 px = UI 약 3.2 px) 3 UI px 이하의 여백 차이는 구분하지 못한다(coder가 잰 위 4.8·아래 4.7 UI px와 모순되지 않음). 2-3a에서 본 모자 튀어나옴·달걀형은 없다 |
| V28 회귀 | PASS | 서버 `[VRF] MonsterManager spawned … dataId=1`·`Battle begin id=…-1 monster=mushmom killExp=120`(10:26:06). 클라이언트 `[VRF] CombatHpBar opponent id=1 name=머쉬맘 portrait=00763612e00a41ec8574262fbe220f96 shown=true`(10:26:06, 바로 앞 한 줄 `id=0 … shown=false`는 관리자 찾기 전 한 프레임). 몬스터 HP 그림 `hp=100.0/100.0 width=892.0 text=100 / 100 name=머쉬맘`. 플레이어가 먼저 패배(10:26:52 `Battle end … result=DEFEAT`, `Settle … granted=0`, 결과 팝업 `shown … DEFEAT`) → 클라이언트 프로브 `_UIPopup:OnClickResult()`(= "다시 전투" 클릭 경로, 10:27:06) → 서버 `[VRF] Battle restart accepted oldId=…-1 wasDead=true hp=100 monsterHp=100.0`, 클라이언트 `opponent id=1 name=머쉬맘 portrait=00763612… shown=true` 재적용과 `monster draw hp=100.0/100.0 width=892.0 … name=머쉬맘`. 프로브(10:27:09): `portraitEnable=true mask=true imgAlpha=1.0 imgRuid=00763612e00a41ec8574262fbe220f96 imgPos=(0,-18) imgSize=(40,40)`. 다시 전투 뒤 서버 처치 프로브(`kill2 … phase=ACTIVE`, 10:27:11) → `Settle id=…-2 result=VICTORY granted=120 before=Lv1/0 after=Lv2/20`, 클라이언트 `LevelExpHud draw level=2 exp=20 required=150 ratio=0.133 width=72.5 text=2 | EXP 20 / 150`, `monster draw hp=0.0/100.0 width=0.0`. map01 새 기본값(`CurrentMonsterDataId: 0`)은 Play 시작에서 문제를 만들지 않았다: 스폰 직후 서버가 `dataId=1`로 채웠고 클라이언트 `opponent info` 경고 0건 |
| V11a 빌드·로그 | PASS | 시작 `maker_build_logs` 97건 전부 Info(LIA 1114·1115, 코드 변경 없음, 2-3b coder 기록과 같은 건수)이고 오류·경고 없음. Play 중·후 `maker_console_logs` `LEA-` 0건·`attempt to` 0건·`rror` 0건·`opponent info` 0건 |
| Mask 실제 자르기 | NOT_RUN | `MaskComponent`가 붙어 켜져 있고 Shape Rect임은 런타임 프로브로 확인(위). 그러나 그림이 보정(y -18)으로 이미 틀 안에 있어 자르기가 일어나는지는 값으로 볼 수 없다(`MaskComponent`는 `Padding`·`Shape`·`Softness`뿐, 자르기 결과를 읽는 속성이 없음). 화면 확인은 그림 y를 0으로 되돌려 모자가 틀 밖으로 나오는 위치에서 잘리는지 보는 두 번째 스크린샷이 필요해 상한(1장)을 넘으므로 하지 않았다 |

#### 스크린샷(상한 1장 중 1장 사용)

1. 전투 중 전체 화면: `<Maker 스크린샷 폴더>/maker_play_20261129_102627_272.png`(599×337, 해상도 1920×1080). 위 가운데 막대 "머쉬맘 100 / 100"(초록 채움)과 왼쪽 초상, 왼쪽 아래 플레이어 막대 52 / 100, 아래 가운데 "LV." 라벨·숫자 1·"EXP 0 / 100". 초상 영역만 같은 캡처에서 잘라 24배 확대(잘라낸 파일은 임시 작업 폴더에만 있음).

#### 화면에서 본 사실(좋고 나쁨은 사용자 판단)

- 초상 틀은 작은 정사각형이고 모서리만 살짝 둥글다. 흰색 테두리가 위·오른쪽에서 밝게, 왼쪽·아래는 해상도 때문에 회색에 가깝게 보인다(2 UI px 테두리를 1 캡처 px 미만으로 줄여 섞인 것으로 보이며 틀 모양 이상은 아님).
- 그림은 틀 안에서 가운데로 보이고 틀 밖 픽셀이 없다. 모자·몸통이 모두 틀 안에 있다.
- 이름 "머쉬맘"·HP 막대·Lv 라벨(작게 "LV." 캡슐)은 2-3과 같은 배치다.

#### 결함

없음.

#### 관찰(결함 아님)

- 이번 Play에서 내 처치 프로브가 한 번 늦어 플레이어가 먼저 패배했다(몬스터 공격이 3~4초 간격으로 계속되고 스크린샷·판독에 시간이 걸림). 그래서 첫 "다시 전투"는 패배 뒤 경로였고, 승리·정산·EXP 경로는 두 번째 전투에서 확인했다. 두 경로 모두 초상 유지·재적용이 같았다.
- `maker_console_logs`는 검색어 `[VRF]`처럼 넓으면 이전 Play까지 합쳐 24만 자로 나오므로 `PROBE t2-3b` 같은 표지와 짧은 검색어를 썼다.

#### 미실시(통과로 세지 않음)

- Mask 실제 자르기 화면 확인(위), 다른 몬스터 초상(상대가 머쉬맘 하나, 피벗이 다르면 y -18 보정이 안 맞을 수 있음 — Plan 위험), 빈 `portrait` 행, 채팅 창을 연 상태의 겹침, 실제 마우스·키 입력으로 "다시 전투"(이번은 논리 경로 프로브), 소리·모바일·실기기·다중 접속, 사람 체감.

#### 사용자 V11(회차 2-3b) 확인 안내 점검

Plan 안내 3개는 시험 결과와 맞다. 보완 권장 없음. 다만 1번의 "틀 밖으로 나오지 않는다"는 정상 보정 상태에서의 모습이고 마스크가 자르는 동작 자체는 확인되지 않았음을 reviewer가 알아야 한다. 안내 2번(처치 뒤 다시 전투)은 패배·승리 두 경로의 논리 프로브로 확인했다.

#### 인계

Stop → `maker_refresh_workspace` → `maker_get_current_map` mode edit(map01), 2026-11-29. 사용 종료. 범위 밖 재저장 파일 없음(`git status --porcelain` = run.md만). 이 QA는 778871c에만 적용한다.

## 리뷰 기록

### 회차 1 리뷰 (2026-11-28 reviewer, 독립 실행)

#### 판정: **WAITING**

회차 1 승인 범위(R01~R09·R08a·R11·R12·R13)의 구현과 AI 근거는 충족했다. 제품 결함으로 coder에게 돌릴 것은 없다. 남은 것은 필수 사용자 직접 확인(Plan V11 1~5)과 사용자 판단 3건(DEAD 모습·결과 팝업 위치·토스트 겹침), 그리고 planner의 Plan V11 3번 문구 수정이다. READY는 V11 수락 뒤에 판단한다. 이 판정은 단계 완료·배포 승인이 아니다.

#### 검토 버전 (git으로 직접 확인)

- `git rev-parse`: HEAD = `98fc391e312dbaf44cd6520def05dbff723b0b73`, 트리 `6fbb1435e8b32c18f3540cd3de58a6129a2d2d5d`, 부모 `5166949fe2b4e08a090dc0f64ba769bfc2737777`. coder 기록·QA 기록·run의 값과 같다.
- `git diff --stat 5166949 98fc391`: 19 files, 863+/61-. 개발 기록 "변경 파일" 목록과 같다. `map/`·`ui/`·`Environment/`·`Global/common.gamelogic` 변경 없음.
- `git ls-tree -r 98fc391` blob: `MonsterManager.mlua` 8c71f441, `PlayerLevelComponent.mlua` fc69338f, `UIPopup.mlua` 1b67de5b, `PlayerHealthComponent.mlua` 0e061c4f, `map/map01.map` 9c49bf19(QA 기록과 같음). `Global/DefaultPlayer.model`은 `git rev-parse`로 blob만 확인했다(5166949 ef9f4d42 → 98fc391 1e80888c).
- `git status --porcelain`: `.pipeline/.../run.md`, 이 WorkRecord 두 문서만 수정. 제품 파일은 커밋과 같다. 이 WorkRecord의 미커밋 변경은 QA 절 추가, 스크린샷 경로 3곳을 `<Maker 스크린샷 폴더>/`로 바꾼 것, 그리고 이 리뷰 절이다.
- coder 근거는 커밋 직전 작업 트리이고, 같은 내용이 그대로 98fc391이 됐다. tester 근거는 98fc391에서 직접 실행했다. 같은 버전으로 본다.

#### 리뷰에서 한 것과 하지 않은 것

- 한 것: 위 git 대조. 바뀐 `.mlua` 전부와 DataSet의 diff를 읽었다. `PlayerComponent.d.mlua`에서 `RespawnDuration`·`RespawnPosition`·`RespawnTime`(@Sync), `MoveToEntity`(Server), `ProcessDead`(Client), `Respawn`을 확인했다. `Global/DefaultPlayer.model`은 git blob 두 개를 node로 JSON 파싱해 의미 차이만 출력했다(내용은 출력하지 않음, ModelBuilder 미사용). 결과는 `Components`에 `script.PlayerLevelComponent` 1개 추가, `Values`에 그 `Enable=true` 1개 추가뿐이다. 기존 컴포넌트·값의 순서와 내용은 같아 "숫자 표기 정규화, 값 같음"이라는 coder 설명과 맞다.
- 하지 않은 것: Maker 제어·Play·프로브(역할상 금지), `ui/*.ui`·`map/map01.map` 내용 열람(이번에 바뀌지 않음, blob 일치로 갈음), ModelBuilder로 DefaultPlayer 읽기(위 blob 의미 비교로 갈음).
- 로드한 지침: msw-general, msw-ui-system, Foundation 참조 4개, platform-maple.md(map01 TileMapMode 0, 플레이어 Body Rigidbody), msw-scripting, msw-defaultplayer.

#### 요구별 판단

| ID | 판단 | 근거 |
| --- | --- | --- |
| R01 전투 수명 | 충족 | `BattlePhase` READY→ACTIVE→ENDED(@Sync). id = `userId-순번`, 진행 진입(`BeginBattle`) 때 발급(Q13 가). 종료 확정 `EndBattle`은 ACTIVE에서만 실행돼 id당 1회다. ENDED 동안 `RefreshDuelPlayer`가 곧바로 돌아가 `CurrentPlayer`가 nil로 남으므로 몬스터 공격 시작과 플레이어 공격 대상이 없다. 시작 문구 없음(Q10 가) |
| R02 승리 | 충족 | 몬스터 `IsDead` 또는 `Hp ≤ 0`을 관찰하면 VICTORY. 기존 사망 처리는 바꾸지 않았다 |
| R03 패배 표시 | 구현 충족, 사용자 판단 남음 | (a) `RespawnDuration` = 1억 초(서버, @Sync)로 자동 부활을 막는다. 부활은 `RestartBattleStep`의 `Respawn()`에서만 일어난다. (b) 살아 있는 몬스터만 `BeginHomeReturn`으로 복귀 점프 → stand. Home이 없으면 제자리 stand(Plan 위험 항목 제안과 같음). (c) R01과 같은 이유로 공격 시작 0(tester V02). DEAD 모습이 "쓰러진 모습"인지는 사용자 판단(아래 질문 1) |
| R04 동시 불능 | 충족(해석 기록) | `EvaluateBattle`은 플레이어 불능을 먼저 보고, 몬스터도 불능이면 `simultaneous=true` DEFEAT, EXP 0이다. "같은 판정 순간"은 서버 틱 하나로 구현됐다. 같은 틱 안에서 순서가 달라도 패배로 본다. 몬스터가 먼저 죽으면 기존 사망 처리가 대기 공격을 취소하므로 Q1 의도와 어긋나지 않는다. V03은 `ProcessDead` 없이 `Hp=0` 분기만 시험했다(tester 기록) |
| R05 중단 | 충족(맵 이탈 NOT_RUN) | 대결 상대가 사라지면 `AbortBattle`(정산·결과 없음). Stop 3종은 tester V04에서 PASS. 실제 맵 이탈은 경로가 없어 NOT_RUN(CombatFoundation-F03, 4단계) |
| R06 KillExp | 충족 | 열 추가, 기존 값 불변, `nonnegint` 검증. 빈 칸 = default 행(V08) |
| R07 Level 계산 | 충족 | 이월·다단·최고 레벨 버림. 표 검증: Level 연속, 마지막 행만 빈 칸. 무효면 경고 1회·스폰 거부(V07·V08) |
| R08 정산 1회 | 충족 | `Settle`은 ServerOnly이고 `settled[battleId]`로 막는다. 패배는 granted 0 기록. 결과 표시는 `GetRecord`만 읽는다 |
| R08a 기록 | 충족 | 필드 10개 모두 있음. `runId` "", `killExp`는 표 값(패배에도 120), `grantedExp`는 실제 반영량 |
| R09 소유·수명 | 충족 | `PlayerLevelComponent`(DefaultPlayer) 하나가 바꾼다. `Level`·`Exp`·`RequiredExp`는 @Sync이고 같은 호출에서 한 번에 바꾼다. `OnBeginPlay` 초기화로 세션 한정 |
| R11 결과 팝업·토스트 | 구현 충족, 사용자 판단 남음 | 정지 요청 없는 `OpenResult`. 기존 `Open`은 결과 팝업이 열려 있으면 거부만 추가했다. 내용 6항목, 버튼 하나(Q16 가), 레벨업 토스트는 처음 열 때만. 승리는 `IsDieFinished` 뒤, 패배는 즉시. 입력 차단 출처 "result"는 tester가 실제 키·화면 버튼으로 PASS. Plan 밖 위치 조정은 아래 "범위 밖 변경" 참고 |
| R12 다시 전투 | 충족 | 클라이언트가 부를 수 있는 서버 진입은 `RequestRestart`(Server RPC) 하나다. `senderUserId` 엔티티 = 대결 플레이어, ENDED, id 일치, 결과 표시됨, `busy` 아님을 확인한다. 새 몬스터를 먼저 스폰하고, 실패하면 결과를 유지한다. 플레이어는 BattlePos2·`Respawn`·`MaxHp`. Level·기록 유지(V06 9회) |
| R13 HP 하한 | 충족 | 문자 `max(0, …)`, 바는 기존 클램프. 같은 함수라 몬스터 HP 문자에도 적용된다(개발 기록에 적혀 있고 피해는 없음) |

#### 서버 권한·위조 경로

- 정산·결과 전송·종료 확정·재시작 본체는 모두 `ServerOnly`라 클라이언트 호출은 무시된다. `ShowBattleResult`는 `Client` RPC이고 마지막 인자 `pc.UserId`로 해당 클라이언트에만 보낸다. 받은 클라이언트의 UI만 바뀌고 서버 값은 바뀌지 않는다.
- `BattleId`·`BattlePhase`·`Level`·`Exp`는 @Sync라 클라이언트가 써도 서버에 전파되지 않는다.
- 결론: 클라이언트가 정산을 일으키거나 다른 전투 id로 재시작시킬 경로는 소스상 없다. tester V05 실측과도 맞다.

#### 경쟁 조건

- **다시 전투 `busy` 가드**: `DoSpawn` 안 `LoadAnimationClipAndWait`가 한 프레임 이상 막는다. 그동안 phase·id가 그대로라 두 번째 요청이 다른 검사를 모두 통과하므로 가드가 필요하고, 위치도 맞다(플래그를 막히는 호출 전에 세움). tester가 연속 2회에서 두 번째 `busy`를 확인했다.
- **die 고정 전 팝업**: `PlayDieOnce`는 동기 로드 전에 `dieStarted`를 세운다. `IsDieFinished`는 die 클립이 있으면 `dieFrozen` 또는 `dieNoFreeze`를 기다린다. tester 실측은 고정 261.724 = 전송 261.724로 앞서 열린 경우가 없다.
- **패배 직후 부활 한 프레임**: `Respawn()` 직후 `IsDead()`는 한 프레임 남지만, `RefreshDuelPlayer`의 기존 후보 조건(`not pc:IsDead()`)이 그 프레임에는 대결을 세우지 않는다. 그래서 바로 DEFEAT가 다시 확정되지 않는다(V06 패배 뒤 재시작 PASS와 맞음).

#### 남은 위험 (이번 판정을 막지 않음, 추적 권장)

1. `RestartBattle`에서 `RestartBattleStep`이 런타임 오류로 끊기면 `_T.restarting`이 true로 남는다. 그러면 이후 모든 요청이 `busy`가 되고, Stop 전에는 다시 전투를 할 수 없다. 지금 경로에서 오류가 날 곳은 보이지 않는다. 강화(예: 플래그 해제를 보장하는 구조)는 4단계에서 T01을 대체할 때 함께 보면 된다.
2. `OpenResult`는 정지 팝업이 열려 있으면(`isOpen`) false를 돌려준다. 이때 서버는 `resultShown=true`라 다시 보내지 않으므로, 결과 팝업 없이 ENDED에 멈출 수 있다. 정지 팝업을 여는 게임 안 경로는 없고(Q12 가), 프로브 시험에서는 사망 우선 해제가 먼저 와서 정상으로 열렸다(tester 부가 관찰). 전투 중 정지 팝업 경로를 만들 때(FU-27·CombatPause-F02) 함께 확인해야 한다.
3. 자동 부활 억제(`RespawnDuration` 1억 초)의 부작용: ACTIVE 전투 밖에서 사망하면 부활할 경로가 없다. 예를 들어 상대 몬스터가 무효인데 플레이어가 죽는 경우다. 지금 map01에는 다른 피해원이 없어 실제 경로는 없다. 4단계 Run 흐름(사망 = 한 판 종료)에서 부활·복귀를 다시 정할 때 이 값을 함께 본다. `RespawnPosition`도 BattlePos2로 남는다(지금은 영향 없음).
4. Play 직후 첫 실제 W 탭 무반응 1회(tester 관찰, 재현 미확정). 이번 변경과의 관련은 소스상 보이지 않는다. V11에서 다시 보이면 결함 후보로 올린다.

#### 범위 밖 변경·과정 이탈

- **`UIPopup.ResultPanelOffsetY` = 230(결과 팝업만 위로 이동)**: Plan R11의 "기존 모양"에 없던 표시 조정이다. 결과 팝업일 때만 적용되고 닫을 때 원래 위치로 돌아간다(`ResetResult`). 전투 중 정지 팝업 위치는 바뀌지 않는다. 값 0으로 되돌릴 수 있고, coder·tester가 숨기지 않고 사용자 판단으로 올렸다. 그래서 결함(CHANGES_REQUIRED)이 아니라 사용자 판단 항목으로 둔다. 사용자가 거절하면 coder가 기본값을 0으로 바꾸는 작은 수정이고, tester는 결과 팝업 위치·버튼 좌표만 다시 보면 된다.
- **사망 모습 사전 확인(Plan coder 절차 2)**: Plan은 "기존 모습이 '쓰러진 모습'으로 보이지 않으면 멈추고 사용자에게 묻는다"였다. coder는 흰 유령처럼 서 있는 모습을 보고도 멈추지 않고 구현을 계속했고, 판단은 V11로 넘겼다. 새 애니메이션은 연결하지 않아 애니메이션 규칙은 지켰다. 제품을 되돌릴 것은 없다. 다만 절차상 질문 시점이 늦어진 것으로 기록한다. 사용자가 부족하다고 하면 기존 세팅 목록(GUARD→alert·ATTACK→attack·MOVE→walk, DEAD 엔진 기본 `dead`)과 후보를 보여 주고 고르게 한 뒤 별도 수정 회차로 간다.
- `CombatHpBarController`의 0 하한이 몬스터 HP 문자에도 적용된 것은 같은 함수 한 줄이라 R13 범위 안의 부수 효과로 본다.
- `PlayerStateControl.mlua`·`ui/*.ui`·`map/map01.map`을 고치지 않은 것은 Plan 표의 "필요한 곳" 범위와 맞다.

#### QA 근거의 충분성·미실시 표기

- 일부 PASS가 숨겨지지 않았다. V04는 맵 이탈 NOT_RUN. V08은 tester 2건이고 3건(열 누락·`abc`·KillExp `1.5`)은 coder만 했다. 같은 내용의 커밋 직전 트리였고 그 뒤 수정 3건은 카탈로그 코드와 무관하다. 검증 코드도 소스로 확인해 회차 1 근거로 충분하다고 본다. V10은 봇 입력이라 사람 타이밍·화면 이펙트가 미확인이다.
- 봇 입력의 한계: 승패·정산·재시작 판정은 대부분 프로브나 입력 수락 지점(`RequestChangeState`) 호출이다. 실제 입력 경로는 W 탭, 입력 차단 검사의 키 8개·화면 버튼 4개, "다시 전투" 마우스 클릭으로 봤다. 저스트·패링 창의 사람 감각과 모바일 터치는 V11·NOT_RUN으로 남았고, 그렇게 표기돼 있다.
- 직접 실행하지 않은 테스트·없는 측정값을 완료 근거로 쓴 곳은 없다. 스크린샷은 coder 4/4, tester 4/5로 상한 안이다.
- 문서 상태 줄이 낡았다: Plan 상태 줄("같은 버전 tester 대기"), 이 WorkRecord 머리 "상태·갱신일", run "원본 연결"의 "R01~R14, Q1~Q14, 초안"·"R14 선택". 회차 종료 때 담당이 고치면 된다(판정에는 넣지 않음).

#### Plan V11 3번 문구 (planner 수정 제안)

- 판단: Plan 문구 오류다. 제품 결함이 아니다. 승리 1회 120 EXP이고 Lv3까지 누적 필요량은 100+150 = 250이다. 두 번째 승리 뒤 누적 240은 Lv2·EXP 140, 세 번째 승리 뒤 누적 360은 Lv3·EXP 110이다(tester 실측과 같음). "270"은 어떤 승리 횟수와도 맞지 않는다. 같은 표로 계산하면 Plan의 "여섯 번째 승리에 Lv5"(누적 720 ≥ 700)는 맞다.
- 고칠 문구(제안): "3. '다시 전투'를 누르면 새 머쉬맘과 새 전투가 시작되고, 플레이어는 가운데 칸에 HP 가득으로 선다. Level·EXP는 이전 값 그대로다. 처치를 반복해 두 번째 레벨업을 본다(승리 1회 120 EXP: 두 번째 승리 뒤 Lv2·EXP 140, **세 번째 승리**에 누적 360으로 Lv3·EXP 110. 패배한 전투는 EXP 0이라 세지 않는다)."
- 사용자 V11 안내 전에 planner가 고치는 것이 좋다. tester 안내 5번에는 이미 맞는 수치가 있다.

#### 담당별 다음 행동

- coder: 지금 고칠 것 없음. 사용자가 질문 1·2에서 바꾸기로 하면 그때 승인 범위 안의 수정만 한다.
- tester: 추가 실행 없음. 사용자가 원하면 동시 전투 불능 프로브 시연(Plan "프로브 시연"). 위치 조정을 되돌리는 수정이 오면 결과 팝업 위치·"다시 전투" 좌표·토스트 겹침만 다시 본다.
- planner: V11 3번 문구 수정. 남은 위험 1~3을 4단계 Plan(T01 대체·Run 사망 흐름)이나 FU-27 추적에 넣을지 판단한다.
- 메인: 사용자에게 아래 V11 질문을 전달한다. 커밋 98fc391 안의 로컬 사용자 경로 2곳은 push 전에 따로 결정을 받는다(이 판정과 무관한 참고 사항).

#### 사용자 판단 사항 (V11에서 함께 묻기)

1. **쓰러진 모습**: 패배하면 캐릭터가 누운 자세가 아니라 엔진 기본 DEAD 모습(흰 유령처럼 서 있는 모습)으로 남는다. 이것으로 "쓰러진 채"로 충분한가? 부족하면 기존 세팅 목록과 후보 동작을 보여 드리고 고르게 한다(새 애니메이션 연결은 그 뒤).
2. **결과 팝업 위치**: 플레이어·몬스터가 보이도록 결과 팝업만 화면 위쪽으로 230px 올렸다(Plan에 없던 조정. 전투 중 정지 팝업은 그대로). 이 위치로 둘까, 원래대로 화면 가운데로 되돌릴까?
3. **레벨업 토스트와 팝업 겹침**: 레벨업 토스트(약 2초)의 알약 모양이 올린 팝업의 위쪽 가장자리와 겹친다(글자는 읽힘. 촬영은 토스트를 12초로 늘린 상태였고 기본 2초 화면은 미확인). 겹침이 괜찮은가, 아니면 토스트나 팝업 위치를 조정할까?
4. V11 1~5 확인 결과(Plan 문구 수정 반영: Lv3는 세 번째 승리).

### 회차 2 리뷰 (2026-11-28 reviewer, 독립 실행)

#### 판정: **WAITING**

회차 2 승인 범위(R10 Level·EXP HUD, R11 중 레벨업 연출)의 구현과 AI 근거는 충족했다. 제품 결함으로 coder에게 돌릴 것은 없다. 남은 것은 필수 사용자 직접 확인(Plan 회차 2 V11 1~5)과 사용자 판단 2건(이펙트 크기, 막대 색)이다. 특히 정산 순간 이펙트가 덮개 없이 밝게 보이는 화면과 소리는 coder·tester 모두 보지 못했으므로 V11 2·5번이 첫 확인이다. READY는 V11 수락 뒤에 판단한다. 이 판정은 단계 완료·배포 승인이 아니다.

#### 검토 버전 (git으로 직접 확인)

- `git rev-parse`: HEAD = `3dd0cb6aefe207fc77bdb3febf70f11a59093d3c`, 트리 `802df669089e7c787c0dfc4c5adc764f0e506b03`, 부모 `23daab02469b0165d5ae44cdbd4b2af086f7cf47`. 개발·QA 기록·run의 값과 같다.
- `git diff --stat 23daab0 3dd0cb6`: 10 files, 1169+/15-. 제품 5개(`PlayerActionFxData.csv`, `PlayerLevelComponent.mlua`, 새 `LevelExpHudController.mlua`·`.codeblock`, `ui/CombatScreen.ui`)와 문서 5개(AssetList·로드맵·Plan·WorkRecord·run). 개발 기록 "변경 파일"과 같다. `map/`·`Environment/`·`Global/`·다른 `ui/*.ui` 변경 없음.
- `git ls-tree -r 3dd0cb6` blob: `PlayerActionFxData.csv` e7f00a07, `PlayerLevelComponent.mlua` 1284f86a, `LevelExpHudController.mlua` 56827828, `LevelExpHudController.codeblock` d02f17a6, `ui/CombatScreen.ui` 2c326872, `map/map01.map` cb3cf573. QA 기록의 blob과 모두 같다.
- `git status --porcelain`: run.md(메인)·이 WorkRecord(tester QA 절, 그리고 이 리뷰 절)만 수정. 제품 파일은 커밋과 같다.
- coder 근거는 커밋 직전 작업 트리이고 그대로 3dd0cb6이 됐다. tester는 3dd0cb6에서 직접 실행했다. 같은 버전으로 본다.

#### 리뷰에서 한 것과 하지 않은 것

- 한 것: 위 git 대조. 바뀐 `.mlua` 2개와 CSV의 diff 전부를 읽었다. `EffectService.d.mlua`에서 `PlayEffect`(고정 위치)·`PlayEffectAttached`(부모에 붙임) 서명을 확인했다. `ui/CombatScreen.ui`는 git blob 두 개(b1c22751 → 2c326872)를 node로 JSON 파싱해 엔티티 단위로 비교했다(UIBuilder·셸 열람 없음, 내용 전체는 출력하지 않음). 결과: 기존 23개 엔티티 변경 0·삭제 0, 엔티티 밖 부분 같음, 새 엔티티 5개(`LevelExpHud`·`Level`·`Bar`·`Bar/Fill`·`Bar/Value`). 같은 방법으로 화면의 ImageRUID를 뽑아 msw-ui-kit `simplefantasy.ruids.json`과 대조했다. 십자 버튼 `e314c09b…`(Btn_Attack)·아이콘들·새 막대 `43cdc2e1…`(Slider Img_BG)·`abb4776c…`(Slider Img_Bar)가 모두 simplefantasy이고, HP 바의 `2860136c…`·`f0911af5…`는 Plan 기준 1이 말한 직접 만든 단색 막대라 테마 섞임이 아니다. `.codeblock`은 Maker 형식(EntryKey UUID, CoreVersion 26.11.0.0, Type 5)이다. 문서 diff와 작업 트리 diff에서 로컬 사용자 경로·이메일·키·토큰을 검색해 0건(걸린 것은 공개 CDN 썸네일 주소 형식과 codeblock EntryKey뿐).
- 참고(과정): 처음 blob id를 찾을 때 `git ls-tree`에 `ui/` 폴더 경로를 한 번 넘겼다(내용은 읽지 않고 blob id 목록만 출력). 그 뒤로는 blob id만 썼다.
- 하지 않은 것: Maker 제어·Play·프로브·스크린샷(역할상 금지), UIBuilder로 `.ui` 읽기(위 blob 비교로 갈음), 소리 청취.
- 로드한 지침: msw-general, msw-ui-system, Foundation 참조 4개(platform·workspace·entity·authoring), msw-ui-kit(simplefantasy 문서·RUID 표 검색). map01 TileMapMode 0·플레이어 Body Rigidbody는 회차 1 근거를 따르며 이번 변경은 맵·Body와 무관하다.

#### 요구별 판단

| ID | 판단 | 근거 |
| --- | --- | --- |
| R10 Level·EXP HUD | 구현 충족, 사용자 확인 남음 | 새 `LevelExpHudController`(@Logic, 메서드 모두 ClientOnly)는 `_UserService.LocalPlayer`의 `PlayerLevelComponent` `Level`·`Exp`·`RequiredExp`를 읽고 UI 글자·채움 너비만 바꾼다. 서버 값·정산 기록을 쓰는 곳이 없다(읽기만). 셋 중 하나가 바뀌면 셋을 함께 다시 그리고 비율은 0~1로 자른다. `RequiredExp` = 0이면 나눗셈 없이 "MAX"·가득 찬 막대(Q18 가). 바인딩 기본값 UUID 3개(`5cbc8edb…`·`3b97782d…`·`2bea0d69…`)가 새 `.ui` 엔티티 id와 같다. 배치는 bottom-center 기준점, 690×40, 아래에서 36 UI px(Plan 기준 2의 "bottom stretch"와 다르나 가운데 고정 너비 띠로 겹침 0을 tester가 계산·확인. 기준의 목적인 겹침 회피는 지켰다). 막대 채움 Sliced(Type 1)·너비 변경, Filled 미사용(기준 5). 부모 하나 아래 배경·채움·글자(기준 6). V12·V13·V15·V16 tester PASS |
| R11(회차 2) 레벨업 연출 | 구현 충족, 사용자 확인 남음 | `Settle` 끝(기록·@Sync 갱신 뒤)에서 `level > levelBefore`일 때만 `PlayLevelUpFx` 1회. `settled[battleId]` 검사 뒤라 같은 id 재정산·결과 다시 열기·다시 전투에서는 다시 오지 않는다. 다단 상승도 1회, 패배는 레벨이 오를 수 없어 0회, Lv5 승리는 granted 0이라 0회. 이펙트·소리 RUID는 CSV `levelup` 행(Plan 데이터 제안 그대로, 새 열 없음)이고 사용자 선택(Q9 가·가)과 같다. 시점은 승리 확정 순간(Q17 가). 토스트(`ShowBattleResult`)는 바뀌지 않았다. V14 tester PASS(로그 기준) |

#### ExecSpace·권한

- `Settle`·`PlayLevelUpFx`는 ServerOnly이고 서버 `Settle` 안에서만 부른다. 클라이언트가 연출이나 정산을 일으킬 경로는 없다. 이펙트는 서버에서 `_EffectService`로 내며 기존 가드 이펙트(`PlayerGuardComponent.SetGuarding`, ServerOnly)와 같은 방식이다. 소리는 기존 `PlayMonsterSound`로 그 플레이어 userId에만 낸다.
- HUD 컨트롤러는 클라이언트 전용이고 UI 컴포넌트만 만진다(UI는 서버에서 nil이라는 규칙과 맞음).

#### 범위 안 변경 확인

- 정산 기록·EXP 계산·`ShowBattleResult`·`MonsterManager`·`UIPopup`은 바뀌지 않았다(`PlayerLevelComponent` diff는 호출 1줄 + 새 메서드뿐). 회차 1 동작 불변은 tester V17 회귀(피해 합, ×2.2, 슬로우·그로기, 정지, 동시 불능, 패배, 입력 차단, 다시 전투)와 맞다.
- 한 화면 한 테마: 위 RUID 대조로 확인(simplefantasy만).
- 새 애니메이션: 사용자가 고른 `LevelUp_Fast` 하나뿐. 플레이어 ActionSheet·아바타 동작 변경 없음.
- `.codeblock`은 Maker 생성(직접 만든 흔적 없음). `.userdataset`은 바뀌지 않았다.
- 부품 색: Plan 기준 4는 "`#FFFFFF` 또는 테마 문서의 `color:` 값"이라 `#FFFFFF`는 기준 안이다. 참고로 테마 문서는 `Img_Bar`에 `color:#FF0000`을 적고 있고, 이 부품은 색 입힘 마스크(`tint`)가 아니라 원래 빨강 계열 그림이다. 그래서 색 값만 바꿔서는 초록 EXP 막대가 되지 않는다(사용자 판단 2 참고).

#### @Sync 도착 전 가드 (`level <= 1 and exp == 0 and required == 0`이면 그리지 않음)

- 현재 데이터(Lv1 필요량 100, 최고 Lv5)에서는 올바르다. 실제 상태가 Lv1·EXP 0·필요량 0이 되는 경우는 없고, 첫 도착 전에는 `.ui`에 저장된 "Lv.1"·"EXP 0 / 100"·너비 0이 보인다. 값이 부분 도착해도 셋을 함께 다시 그리고 비율을 자르므로 1을 넘거나 음수인 표시는 없다(tester V12·V13).
- 가드가 틀리는 엣지(지금 경로 없음, 판정을 막지 않음):
  1. 사용자가 `PlayerLevelData.csv`를 한 행(Lv1, RequiredExp 빈 칸 = 최고 레벨 1)으로 고치면 실제 값이 Lv1·0·0이라 "MAX"를 영원히 그리지 않고 `.ui` 저장값 "EXP 0 / 100"이 남는다. `PlayerLevelCatalog` 검증은 행 0개만 거부하고 한 행 표는 유효로 받는다(소스 확인).
  2. 레벨 표가 무효면 서버 `RequiredExp`가 0으로 남아 HUD가 그려지지 않고 저장값 "EXP 0 / 100"이 보인다. 이때는 스폰도 거부되어 전투가 없으므로 영향은 표시뿐이다.
  3. `.ui` 저장 글자 "EXP 0 / 100"은 지금 표의 Lv1 필요량과 같은 고정 문자다. 사용자가 Lv1 필요량을 바꾸면 도착 전 한 프레임 동안 옛 숫자가 보일 수 있다(도착하면 바로 고쳐짐).
- 권장(추적): 가드를 데이터 추정 대신 "동기화 도착"으로 판단하는 방식(예: `RequiredExp` 기본값을 도달 불가 값으로 두기)은 다음에 `PlayerLevelComponent`나 HUD를 고칠 때(5단계 영구 저장 연결 또는 7단계 다듬기) 함께 보면 된다. planner가 Plan 추적(T07 등)에 넣을지 판단한다.

#### tester NOT_RUN·NEEDS_DECISION의 반영

- 정산 순간 이펙트를 덮개 없이 밝은 화면으로 본 근거: **없음**(coder 스크린샷 3은 결과 팝업 덮개 아래, tester 스크린샷 2는 처치 전, 3은 팝업 뒤). 호출·serial 로그는 정산마다 1회라 "연출이 1회 호출됨"까지만 AI 근거다. 화면 표시는 사용자 V11 2번이 첫 확인이다. 통과로 세지 않는다.
- 소리: `sfx kind=levelup` 호출 로그만 있다. 청취는 사용자 V11 2·5번이 첫 확인이다.
- 이전 연출 잔존: 이펙트가 엔티티 트리에 나타나지 않아 트리로 확인하지 못했다(NOT_RUN). 소스상 반복 재생(`isLoop=false`)이 아니고 재생은 정산 1회뿐이라 새 전투에서 다시 나오는 경로는 없다(V14 로그 0회와 맞음). 다만 "다시 전투"를 이펙트가 끝나기 전에 누르면 붙은 이펙트가 플레이어와 함께 BattlePos2로 옮겨 가 잠깐 이어 보일 수 있다(표시만, 소스 추론). V11 3번에서 함께 본다.
- 이펙트 크기(NEEDS_DECISION): 클립 596×649 px, 배율 1 → 약 6×6.5 월드 단위로 PC 화면 높이 7.2의 약 90%가 클립 경계다(tester 계산). 눈에 보이는 빛기둥 크기는 사용자 판단이다. 바꾸려면 `PlayLevelUpFx`의 `Vector3(1, 1, 1)` 배율 한 곳이다.
- 막대 색(NEEDS_DECISION): 채움 부품 원래 그림이 빨강 계열이라 EXP 막대가 붉다. 사용자가 다른 색을 원하면 색 값이 아니라 부품 교체가 필요하다(예: Plan Q8 (가2) simplefantasy 초록 마스크 또는 (라) 단색 막대). 그때는 planner·사용자 선택 → coder 작은 수정 → tester HUD 화면 재확인이다.

#### tester V11 2번 보완 제안의 타당성

- 타당하다. 근거: 연출은 `Settle`(승리 확정 = 머쉬맘 HP 0) 순간에 시작하고, 결과 팝업은 die 고정 뒤(tester 실측 약 0.8초 뒤) 검은 60% 덮개와 함께 열린다. 그래서 이펙트가 밝게 보이는 구간은 처치 직후 약 1초 안이다. HUD가 Lv2·EXP 20 / 150으로 바뀌는 것도 같은 순간이다. 소리(2.38초)는 덮개와 무관하게 팝업이 열린 뒤에도 이어진다.
- 문구 제안(planner 또는 메인이 V11 안내에 반영): "2. 머쉬맘을 때리는 동안 HUD는 그대로다. 마지막 타로 HP가 0이 되는 순간 HUD가 Lv2, EXP 20 / 150으로 바뀌고, 같은 순간 플레이어 위에 레벨업 빛기둥과 알림음이 나온다. 약 1초 뒤 결과 팝업이 검은 덮개와 함께 열려 이펙트가 어두워지므로, 이펙트 밝기·크기는 처치 직후 1초 안에 본다. 결과 팝업과 토스트는 회차 1과 같다."

#### QA 근거의 충분성·미실시 표기

- 일부 PASS·NOT_RUN이 숨겨지지 않았다. 승패·정산은 대부분 프로브와 입력 수락 지점 호출이고, 실제 입력은 W 1회·"다시 전투" 클릭 1회다. 회차 2 변경은 입력 경로를 건드리지 않아 이 정도로 충분하다고 본다.
- 직접 실행하지 않은 테스트·없는 측정값을 완료 근거로 쓴 곳은 없다. 스크린샷은 coder 3/3, tester 3/3으로 상한 안이다(tester 1장은 목적을 이루지 못했다고 스스로 적었다).
- tester V11a의 `LEA-2007` 2건은 tester 프로브 스크립트(`MakerScript` 스택)가 낸 것으로 기록돼 있고 제품 스크립트 오류가 아니다. 근거가 기록과 맞다.
- 문서 상태 줄이 낡았다(판정에 넣지 않음, 회차 종료 때 정리): 이 WorkRecord 머리 "상태·갱신일"(로컬 커밋·tester 대기), Plan 상태 줄의 "사용자가 이것들을 고르기 전에는 coder를 시작하지 않는다"와 R10 행·회차 나누기의 "tester 대기", Plan 절 제목 "회차 2 범위 (… 사용자 선택 대기)", run "다음 행동·대기 사유".

#### 담당별 다음 행동

- coder: 지금 고칠 것 없음. 사용자가 이펙트 배율이나 막대 부품을 바꾸기로 하면 그때 승인 범위 안의 작은 수정만 한다.
- tester: 추가 실행 없음. 위 수정이 오면 HUD 화면(막대)·정산 순간 이펙트 화면만 다시 본다. 정산 순간 장면은 처치 프로브와 `screenshot`을 따로 보내 처치 뒤 약 0.3~0.8초 안에 찍는다(tester 부가 관찰).
- planner: V11 2번 문구 보완(위 제안), @Sync 가드 엣지를 추적에 넣을지 판단, 회차 종료 때 낡은 상태 줄 정리.
- 메인: 사용자에게 아래 V11 질문을 전달한다.

#### 사용자 판단 사항 (V11에서 함께 묻기)

1. **V11 1~5 확인 결과.** 특히 2번은 처치 직후 약 1초 안에 레벨업 빛기둥이 밝게 보이는지, 알림음이 들리는지 본다(AI가 화면·소리를 확인하지 못한 첫 확인이다).
2. **레벨업 이펙트 크기:** 1배 재생이면 빛기둥 클립 경계가 화면 높이의 약 90%다. 이대로 둘까, 줄일까(줄이면 배율 한 값 수정)?
3. **EXP 막대 색:** 고른 simplefantasy 막대는 채움 그림 자체가 빨강 계열이라 EXP 막대가 붉게 보인다. 이대로 둘까, 다른 부품(초록 마스크 (가2) 등)으로 바꿀까? 바꾸면 부품 교체라 작은 수정 회차가 필요하다.
4. (참고) "Lv.N" 글자는 외곽선 없는 흰색이라 밝은 배경 위에서 얇게 보일 수 있다(coder 지적). 테마 짝 그대로라 결함은 아니다.

### 회차 2-2 리뷰 (2026-11-28 reviewer, 독립 실행)

#### 판정: **WAITING**

회차 2-2 승인 범위(R10 보완 ①②, R15 ①②, 사용자 Q19~Q24 (가)·Q22 `#F7DA6F`·Q23 lvIcon 라벨 + 외곽선 숫자)의 구현과 AI 근거는 충족했다. 제품 결함으로 coder에게 돌릴 것은 없다. 남은 것은 필수 사용자 직접 확인(Plan 회차 2-2 V11 1~5)과 사용자 판단 2건(Lv 라벨 읽힘, 노랑 두 가지), 그리고 planner의 GameDesign §7.4 반영(Q24 (가))이다. 특히 사용자 요청 "Lv 글자도 잘 보이게" 중 **"Lv" 라벨 이미지가 읽히는지는 AI 근거로 충족을 보이지 못했다**(아래). READY는 V11 수락 뒤에 판단한다. 이 판정은 단계 완료·배포 승인이 아니다.

#### 검토 버전 (git으로 직접 확인)

- `git rev-parse`: HEAD = `487b5e7c9f6f814dd201c6a626f2cecaefd36f21`, 트리 `00bcd4e78a6106fd73aafc72b32fa7ccc209a0bb`, 부모 `3dd0cb6aefe207fc77bdb3febf70f11a59093d3c`. QA 기록·run의 값과 같다.
- `git diff --stat 3dd0cb6 487b5e7`: 8 files, 834+/83-. 제품 3개(`CombatHpBarController.mlua`, `LevelExpHudController.mlua`, `ui/CombatScreen.ui`)와 문서 5개(AssetList·로드맵·Plan·WorkRecord·run). 개발 기록 "변경 파일"과 같다. `map/`·`Environment/`·`Global/`·다른 `ui/*.ui`·DataSet·`.codeblock` 변경 없음.
- `git ls-tree -r 487b5e7` blob: `CombatHpBarController.mlua` 10a89cd, `LevelExpHudController.mlua` 821dfe4, `ui/CombatScreen.ui` a062559(부모 2c32687). QA 기록의 blob과 모두 같다.
- `git status --porcelain`: run.md(메인)·이 WorkRecord(tester QA 절, 그리고 이 리뷰 절)만 수정. 제품 파일은 커밋과 같다.
- coder 근거는 커밋 직전 작업 트리이고 그대로 487b5e7이 됐다. tester는 487b5e7에서 직접 실행했다. 같은 버전으로 본다.

#### 리뷰에서 한 것과 하지 않은 것

- 한 것: 위 git 대조. 바뀐 `.mlua` 2개 diff 전부와 `CombatHpBarController` 전체, `MonsterManager`의 스폰·이름 사용 부분을 읽었다. `ui/CombatScreen.ui`는 git blob 두 개(2c32687 → a062559)를 node로 JSON 파싱해 엔티티 id 단위로 비교했다(키 순서 무시, UIBuilder·셸 열람 없음, 셸 명령에 `.ui` 경로 없음). 결과: 엔티티 28 → 30, 삭제 0, 새 2개(`MonsterHpBar/Name` b6a44b3f…, `LevelExpHud/LevelLabel` 9a175d90…), 값이 바뀐 기존 엔티티 7개(`PlayerHpBar`, `MonsterHpBar`, `MonsterHpBar/Fill`, `MonsterHpBar/Label`, `LevelExpHud/Level`, `LevelExpHud/Bar/Fill`, `LevelExpHud/Bar/Value`), 나머지 21개 같음, 엔티티 밖 부분 같음(Maker 재저장 키 순서 차이만). 바뀐 값은 모두 개발 기록 "변경 요지" 표와 같다. msw-ui-kit simplefantasy 문서·RUID 표와 대조했다. 커밋 diff와 작업 트리 diff의 추가 줄에서 로컬 사용자 경로·이메일·키·토큰을 검색해 0건.
- 하지 않은 것: Maker 제어·Play·프로브·스크린샷(역할상 금지), 스크린샷 파일 열람, UIBuilder로 `.ui` 읽기(위 blob 비교로 갈음).
- 로드한 지침: msw-general, msw-ui-system, Foundation 참조 4개(platform·workspace·entity·authoring), msw-ui-kit(simplefantasy). map01 `TileMapMode` 0·플레이어 Body Rigidbody는 회차 1 근거를 따르며 이번 변경은 맵·Body와 무관하다.
- 참고(과정): blob id를 찾을 때 `git ls-tree -r` 출력에 파일 이름 일부를 검색어로 걸었다(경로 인자 아님, blob id만 출력).

#### 요구별 판단

| ID | 판단 | 근거 |
| --- | --- | --- |
| R10 보완 ① EXP 노랑 | 충족, 사용자 확인 남음 | `Bar/Fill` 그림 `abb4776c…` → `a40db267…`(simplefantasy Slider_06, 테마 기록 `color:` 있는 색 입힘 마스크), 색 (0.969, 0.855, 0.435) = `#F7DA6F`(Q22 가). Type 1(Sliced)·FillAmount 1 그대로, 너비 계산·위치·높이 그대로. 배경 `43cdc2e1…` 그대로 |
| R10 보완 ② Lv·EXP 글자 | EXP 숫자·Lv 숫자 충족, **"Lv" 라벨 읽힘은 미확인(사용자 판단)** | `Value`: 굵게, 외곽선 #2D2D2D 0.2, FaceDilate 0.2. `Level`: "N"만, @36 굵게 외곽선 #2D2D2D 0.2(Q23 가). 새 `LevelLabel` `176b2949…` 56×24 Simple, 색 #FFFFFF 명시. 컨트롤러는 문자열 한 줄만 바뀌고 값 읽기·MAX·가드 그대로. tester V20 PASS(값·구성), 숫자는 캡처에서 또렷함. 라벨은 아래 별도 판단 |
| R15 ① 플레이어 HP 왼쪽 아래 | 충족, 사용자 확인 남음 | 기준점(0,0)·피벗(0,0), 360×44, x 40~400·아래에서 32~76. 자식 `Fill` 352×36·`Label` 그대로, `playerFullWidth` 352 그대로 |
| R15 ② 몬스터 HP 위 가운데 보스형 | 충족, 사용자 확인 남음 | 기준점(0.5,1), 900×48, x 510~1410·위에서 24~72. `Fill` 892×40과 `monsterFullWidth` 892 일치(Plan 위험 "채움 최대 너비" 해소). `Label` 300×40 `#FFFFFF@26B+o#2D2D2D`. 이름(Q20 가)은 새 `Name` 280×40 왼쪽. 어두운 배경·비율 색 채움 그대로(Q19 가). tester V19 PASS(892·802.8, 다시 전투 4회 이름 유지) |

#### 범위 안 변경 확인

- **불변 확인:** HP 0 하한·비율·색 계산(`UpdateBar`)은 바뀌지 않았다. 피해·정산·레벨업 연출 경로(`MonsterManager`·`PlayerLevelComponent`·DataSet)는 이 커밋에서 바뀌지 않았다. 컨트롤러 추가분은 이름 글자 설정과 `[VRF]` 로그(Maker Play에서만)뿐이다. tester V21 회귀 PASS와 맞다.
- **엔티티 id·바인딩:** 삭제 0이라 기존 바인딩 대상(플레이어 Fill 4bde14d9·Label 6ee6b176, 몬스터 Fill ee5fbab5·Label ddaf0f9d, HUD Level 5cbc8edb·Value 3b97782d·Fill 2bea0d69)이 모두 같은 id로 남았다. 새 속성 `monsterNameLabel` 기본값 b6a44b3f…는 새 `Name` 엔티티 id와 같다. MonsterManager 엔티티(9f77dce2…)는 맵 쪽이라 바뀌지 않았다.
- **한 화면 한 테마:** 테마 부품(배경 `43cdc2e1…`·채움 `a40db267…`·십자 버튼)은 모두 simplefantasy다. HP 막대는 회차 1부터의 직접 만든 단색 막대라 테마 섞임이 아니다. "Lv" 라벨 `176b2949…`만 테마 밖(msw-search, 메이플 이벤트 UI)이다. simplefantasy RUID 표에서 Level 이름이 붙은 부품은 배경·보석 아이콘·22×22 `Icon_Level`(tint)뿐이고 "Lv" 글자 부품은 없음을 확인했다. 사용자가 "MSW 리소스의 레벨 이미지"를 직접 요청하고 Q23 (가)를 골랐으므로 규칙(마지막 대안 msw-search)과 사용자 선택 모두에 맞다.
- **Filled 미사용:** EXP·HP 채움 모두 Type 1(Sliced)·FillAmount 1이고 너비로 줄인다.
- **테마 부품 color 명시:** 배경 #FFFFFF, 채움 마스크 #F7DA6F(마스크라 색 필수, 지켜짐), 라벨 #FFFFFF.
- **글자 짝:** 테마 문서에서 `Slider_HP_01`(배경 부품)의 글자 짝은 `Text_Value #FFFFFF@24`(외곽선 없음), `Slider_06`은 `#8C99B4@23`이다. EXP 숫자는 흰색을 그대로 두고 굵게·외곽선 #2D2D2D 0.2를 더했다. 외곽선 색·두께는 테마 문서 "Outline" 절의 최다 사용값(#2D2D2D x43, 0.2)이고, 어두운 외곽선은 대비를 올리기만 하므로 msw-ui-kit 규칙 4(색을 지어내지 말 것)의 위험(흰-밝음 겹침)과 반대 방향이다. Plan R10 보완 ②에 사용자 확정으로 적힌 값과 같다. Lv 숫자는 테마 그림 위가 아니라 장면 위 글자라 같은 외곽선 짝이면 충분하다. 몬스터 HP 글자는 직접 만든 막대 위라 규칙 4 대상이 아니다.

#### 몬스터 이름을 `CurrentMonster.Name`으로 읽는 방식

- **타당성:** `MonsterManager.DoSpawn`이 `_SpawnService:SpawnByModelId(row.modelid, row.name, …)`로 스폰하고, 결과 팝업의 "상대" 이름도 같은 `row.name`(`_T.monsterName`)이다. 막대 이름과 결과 팝업 이름은 출처가 같아 서로 어긋나지 않는다. 클라이언트에서 엔티티 이름이 동기화되어 읽힌다는 것은 coder·tester의 클라이언트 `[VRF]` 로그(`name=머쉬맘`, 다시 전투 4회 유지)로 실측됐다. Plan이 "서버 쪽 변경이 필요하면 멈춘다"고 했으므로 서버를 고치지 않는 이 방법은 범위 안에서 가장 작은 선택이다.
- **위험(이번 판정을 막지 않음, 추적 권장):**
  1. 표시가 "스폰 이름 = MonsterData `name`"이라는 암묵 규칙에 기댄다. 4단계 이후 여러 몬스터를 고유 이름(예: 번호 붙임)으로 스폰하거나 이름을 경로용 ASCII로 바꾸면, 오류 없이 막대 이름만 틀어진다.
  2. 엔티티 이름은 번역 키가 아니다. 다국어(LocaleDataSet)로 갈 때는 키를 따로 보내야 한다.
  3. 상대가 없을 때(`current` 무효) 이름 글자를 지우지 않아, 숫자가 "0 / 0"일 때도 이전 이름이 남는다. coder가 의도로 적었고(새 상대가 유효할 때만 바꿈), 지금 경로에서는 다시 전투 때 곧 새 머쉬맘으로 바뀐다.
  - 권장: 4단계에서 몬스터 표시 정보를 정할 때 `MonsterManager`의 동기화 속성(이름 키 또는 MonsterData 행 키)으로 바꾸는 것을 planner가 추적(T 항목)에 넣을지 판단한다.

#### tester NOT_RUN·NEEDS_DECISION의 반영

- **"Lv" 라벨 읽힘(핵심):** 근거는 tester의 825×464 캡처를 8배 키운 관찰("회색 금속 캡슐 안 작은 흰 표식, 'Lv'로 읽히지 않음")과 coder의 572×322 캡처뿐이다. 두 캡처 모두 Maker 게임 화면이 1920×1080보다 작아(약 0.43배·0.3배) 56×24 라벨이 약 24×10·17×7 px로 줄어든 상태라, 실제 해상도에서 읽히는지는 **확인되지 않았다(NOT_RUN)**. 반대로 "읽힌다"는 근거도 없다. 원본이 28×12 픽셀 그림을 2배 키운 것이라, 사용자가 같은 Maker 창 크기로 보면 tester와 같은 모습일 가능성이 높다. 그래서 사용자 요청 "Lv 글자도 잘 보이게"는 **숫자 부분은 AI 근거로 충족, "Lv" 라벨 부분은 미충족 가능성이 있는 미확인**으로 판정한다. 통과로 세지 않는다.
- **V11 전에 바꿀지(reviewer 의견):** 지금 바꾸지 않는다. 사용자가 이 이미지를 직접 요청해 Q23 (가)를 골랐고, Plan이 "작은 픽셀 그림을 키우면 흐릴 수 있다, 마음에 들지 않으면 (다)"를 미리 적어 두었으므로 AI가 선택을 뒤집을 근거가 아니다. 대신 V11 질문에 위 사실(확대 캡처에서 "Lv"로 읽히지 않음, 실제 해상도 미확인)을 **미리 붙여** 묻는 것이 낫다. 사용자가 읽히지 않는다고 하면 Plan Q23 (다)(이미지 없이 "Lv.N" `#FFFFFF@30B+o#2D2D2D`, 라벨 엔티티 끄기·`Level` 폭 조정·컨트롤러 문자열 한 줄)가 가장 작은 수정이고, 그때는 같은 회차 안의 작은 수정(coder → tester HUD 화면만 재확인)이다. 라벨을 더 크게(3배 이상) 하는 안은 승인 범위 밖이라 planner·사용자 결정이 필요하다.
- **노랑 두 가지:** EXP `#F7DA6F`와 HP 20~50% 구간 노랑(0.95, 0.77, 0.06)이 같은 줄에 있다. Q22 (나) 설명에 적혀 있던 점을 알고 사용자가 (가)를 골랐다. 규칙(색 구간) 변경이라 사용자 판단으로 둔다.
- **사실 정정(QA 기록):** tester는 "HP 글자는 외곽선 없는 #FFFFFF@20"이라고 적었지만 `.ui` 값은 `PlayerHpBar/Label` #FFFFFF@20 **굵게, 검정 외곽선 0.2**(FaceDilate 없음)다. 노랑 채움 위에서 대비가 낮아 보였다는 관찰 자체는 유효하다. 판정에는 영향이 없고, 사용자에게 물을 때는 "얇은 외곽선이 있지만 노랑 위에서 약해 보인다"로 전달하면 된다.
- **Q21 겹침:** 토스트가 막대 숫자 자리를, 팝업이 막대 아래쪽을 덮는다(tester 스크린샷 3). 사용자가 (가) "그대로 두고 4단계 T06"을 골랐으므로 V11 4번 확인 대상일 뿐 결함이 아니다.
- **깨끗한 Lv5 MAX 화면·채팅 창을 연 겹침:** NOT_RUN으로 표기돼 있고 숨겨지지 않았다. MAX는 로그(`text=5 | MAX`, 너비 544.0)로 값만 확인됐다.
- **다시 전투 직후 첫 W 무반응 1회:** T05 계열 관찰이고 이번 변경(UI·표시)과 입력 경로는 관련이 없다(소스상).

#### QA 근거의 충분성·미실시 표기

- 일부 PASS·NOT_RUN·NEEDS_DECISION이 숨겨지지 않았다. 이번에는 실제 W·위 화살표 입력과 실제 마우스 "다시 전투" 클릭 4회가 있어 입력 차단·다시 전투 회귀 근거가 회차 2보다 강하다.
- 직접 실행하지 않은 테스트·없는 측정값을 완료 근거로 쓴 곳은 없다. 스크린샷은 coder 2/2, tester 3/3으로 상한 안이다. 스크린샷 경로는 `<Maker 스크린샷 폴더>/`로 적혀 로컬 사용자 경로가 없다.
- coder 과정 메모(조사용 UIBuilder 읽기 스크립트를 한 번 `.ui` 경로를 인자로 셸에서 실행, 읽기 전용·훅 통과)는 스스로 기록했고 결과물에 영향이 없다.

#### 회차 2 전체를 닫을 수 있는지

- 회차 2 리뷰(WAITING)의 남은 항목은 모두 답이 왔다: V11 1~5 수락, 이펙트 크기 "그대로", 막대 색 → 2-2 노랑, "Lv.N 얇음"(참고 4) → 2-2 외곽선 숫자. 회차 2 쪽 제품 결함은 없다.
- 따라서 **회차 2-2 사용자 V11 수락 + planner의 GameDesign §7.4(Q24 가) 반영**이 되면 회차 2 전체를 하나로 닫을 수 있다. 사용자가 V11에서 Q23 (다) 같은 작은 수정을 고르면 그 수정 → tester HUD 재확인 → reviewer 뒤에 닫는다.
- 닫을 때 정리할 낡은 문서(판정에는 넣지 않음): 이 WorkRecord 머리 "상태·갱신일"·"현재 재개 지점"·"역할 간 인계"(아직 "Q19~Q24 선택 대기"·"2-2는 구현 승인이 없다"), run "다음 행동·대기 사유"(회차 2 Q8·Q9 문구), Plan R15 행·회차 나누기 2-2 행 상태. 회차 2·2-2 결과는 3단계 Feature로, 이름 출처 위험·T07은 Plan 추적으로 옮긴다.

#### 담당별 다음 행동

- coder: 지금 고칠 것 없음. 사용자가 Lv 라벨을 Q23 (다)로 바꾸거나 노랑 구간을 바꾸기로 하면 그때 승인 범위 안의 작은 수정만 한다.
- tester: 추가 실행 없음. 위 수정이 오면 HUD 화면만 다시 본다. 사용자가 원하고 스크린샷 추가를 승인하면, Maker 게임 화면을 크게 한 상태에서 HUD 아래쪽만 한 장 찍어 실제 크기에 가까운 라벨 모습을 볼 수 있다(조건: Play 중, 처치 전후 아무 때나).
- planner: GameDesign §7.4 반영(Q24 가, 사용자 승인 뒤), 이름 출처 위험의 추적 여부 판단, 회차 종료 때 낡은 상태 줄 정리와 Feature·추적 이관.
- 메인: 사용자에게 아래 V11 질문을 전달한다.

#### 사용자 판단 사항 (V11에서 함께 묻기)

1. **V11 1~5 확인 결과**(Plan 회차 2-2 안내, tester 보완 문구 포함: 레벨업 승리일 때만 토스트가 위쪽 막대 가운데에 약 2초 겹침).
2. **"Lv" 라벨 이미지:** AI 확대 캡처에서는 회색 캡슐 모양으로만 보이고 "Lv"로 읽히지 않았다(실제 해상도 화면은 미확인). 숫자는 또렷하다. 평소 보는 Maker 화면에서 "Lv"로 읽히는가? 읽히지 않으면 Q23 (다) 이미지 없이 "Lv.N" 외곽선 글자로 바꿀까?
3. **노랑 두 가지:** EXP 막대(옅은 금빛)와 플레이어 HP 20~50% 구간(진한 노랑)이 같은 줄에 있고, 그때 HP 숫자(얇은 검정 외곽선 흰 글자)가 노랑 위에서 약해 보인다. 이대로 둘까?

### 회차 2-3 리뷰 (2026-11-28 reviewer, 독립 실행)

#### 판정: **WAITING**

회차 2-3 승인 범위(R10 보완 ③, R15 보완 ③④, 사용자 Q25~Q28 모두 (가), 스크린샷 coder 1·tester 1)의 구현과 AI 근거는 충족했다. coder에게 돌릴 제품 결함은 없다. 남은 것은 필수 사용자 직접 확인(Plan 회차 2-3 V11 1~4)과 사용자 판단 2건(초상 그림이 틀 위로 튀어나옴·틀이 달걀형, Lv 라벨 실제 해상도 읽힘), 그리고 planner 몫인 GameDesign §7.4 초상 반영이다. 특히 사용자 요청 "작은 **정사각형**으로 프로필 사진"은 크기 값(48×48)으로는 맞지만, **화면에서 정사각형으로 보이는지는 AI 근거로 보이지 못했다**(tester: 달걀형에 가까움). READY는 V11 수락 뒤에 판단한다. 이 판정은 단계 완료·배포 승인이 아니다.

#### 검토 버전 (git으로 직접 확인)

- `git rev-parse`: 대상 `a592bafb779b8c8206a4f0db022db3193e8fdaec`, 트리 `3288a1eeb16237986403fa9248c41564b1ba0f85`, 부모 `487b5e7c9f6f814dd201c6a626f2cecaefd36f21`. 메인 지시·QA 기록·run과 같다.
- `git diff --stat 487b5e7 a592baf`: 10 files, 955+/46-. 제품 4개(`MonsterData.csv`, `MonsterManager.mlua`, `CombatHpBarController.mlua`, `ui/CombatScreen.ui`)와 문서 6개(run·AssetList·로드맵·GameDesign·Plan·WorkRecord). 개발 기록 "변경 파일"과 같다. `map/`·`Environment/`·`Global/`·`.userdataset`·`.codeblock`·다른 `ui/*.ui` 변경 없음.
- `git diff --raw` blob(옛 → 새): csv 64dec38 → 0aeb177, MonsterManager 8c71f44 → e2fa905, CombatHpBarController 10a89cd → b16d3bb, CombatScreen.ui a062559 → 083cf6e. 새 blob은 QA 기록과 모두 같고, 옛 .ui blob a062559는 회차 2-2 리뷰의 새 blob과 같다(2-2 위에 바로 쌓임). `MonsterData.userdataset` 04fe010은 변경 없음(`serveronly` false, 열 정보 없음).
- `git status --porcelain`: run.md(메인)·이 WorkRecord(tester QA 절, 그리고 이 리뷰 절)만 수정. 제품 파일은 커밋과 같다. coder 근거는 커밋 직전 작업 트리, tester는 a592baf에서 직접 실행했다. 같은 버전으로 본다.

#### 리뷰에서 한 것과 하지 않은 것

- 한 것: 위 git 대조. 제품 diff 전부, `CombatHpBarController` 전체, `MonsterManager`의 `OnInitialize`·`DoSpawn`·`OnEndPlay`와 `CurrentMonster`·`CurrentMonsterDataId`·`Destroy` 사용처 전부(Grep), `.d.mlua`(`DataService.GetTable`, `UserDataSet.FindRow`, `UserDataRow.GetItem`, `SpriteGUIRendererComponent.ImageRUID` = `DataRef`)를 읽었다. `.ui`는 blob 두 개를 node로 JSON 파싱해 엔티티 id 단위로 비교했다(키 순서 무시). `.userdataset`은 blob을 파싱했다. msw-ui-kit simplefantasy 데이터(테마 RUID 표·Rank·MirrorEntrance 샘플)와 부품을 대조했다. 커밋 diff와 작업 트리 diff의 추가 줄에서 로컬 사용자 경로·이메일·키·토큰을 검색해 0건.
- 하지 않은 것: Maker 제어·Play·프로브·스크린샷(역할상 금지), 스크린샷 파일 열람, UIBuilder로 `.ui` 읽기(blob 비교로 갈음).
- 로드한 지침: msw-general, msw-ui-system, Foundation 참조 4개(platform·workspace·entity·authoring), platform-maple(tester 기록 TileMapMode 0, 이번 변경은 맵·Body와 무관), msw-scripting + verify-checklist, msw-general dataset.md, msw-sprite-ruid, msw-ui-kit.
- **과정 이탈(reviewer 자신):** blob id를 확인하는 첫 `git ls-tree` 한 번에 `.ui` 파일 경로를 인자로 넣었다(메인 지시 "셸 명령에 모델·UI 파일 경로 문자열을 쓰지 마세요" 위반). 읽기 전용이고 출력은 blob id 한 줄이며 훅은 막지 않았다. 이후는 경로 없이 `git diff --raw`의 blob id로만 접근했다. 결과물에 영향은 없다.

#### 요구별 판단

| ID | 판단 | 근거 |
| --- | --- | --- |
| R10 보완 ③ Lv 라벨 크게 | 충족, **실제 해상도 읽힘은 사용자 판단** | blob 비교: `LevelExpHud` 690 → 718(Offset ±345 → ±359), `LevelLabel` 56×24 → 84×36(그림·Type·색 값 변경 없음), `Level` 64 → 92, `Bar` 130 → 158. 계산값 띠 x 601~1319, 라벨 601~685·아래에서 38~74, 숫자 693~753, 막대 759~1319(560 그대로) = Plan Q25 (가) 표와 같다. `LevelExpHudController` 변경 없음(채움 544 그대로). tester V22 PASS(겹침 0, lint 오류·경고 0) |
| R15 보완 ③ 몬스터 초상 | 배치·부품 충족, **모양(정사각형으로 보이는지)은 사용자 판단** | 새 엔티티 3개: `Portrait` 17932d4b(기준점 (0,0.5)·피벗 (1,0.5)·x −8, 48×48 → x 454~502, 바닥 `1e5e576f…` Sliced #1B223D, 엔티티 enable false), `Portrait/Image` f270ed3f(40×40 가운데, Simple, `PreserveSprite` 1, 빈 RUID·#FFFFFF 알파 0), `Portrait/Line` e68b76a3(48×48, `30dbddd9…` Sliced #FFFFFF). = Plan Q26 (가). 두 부품 모두 simplefantasy(테마 RUID 표 `Boss_Portrait_Line`/`Slot_01`, `Btn_Thumbnail` tint 마스크 → 샘플 색 #1B223D) |
| R15 보완 ④ 이름·초상 출처 묶기 | 충족 | 서버 `@Sync integer CurrentMonsterDataId`, `DoSpawn` 성공 때 `CurrentMonster`와 같은 자리에서 정하고 `OnEndPlay`에서 0. 클라이언트는 그 id 한 행에서 `name`·`portrait`를 함께 읽고 0·없는 행이면 둘 다 비움. tester V24 PASS(다시 전투 3회·패배·Lv5 뒤 유지, 프로브 0·99·1, 경고 1건) |

#### 범위 안 변경 확인

- **MonsterManager:** 바뀐 것은 속성 선언 1개, `DoSpawn` 한 줄(`math.floor(row.id)`), `OnEndPlay` 한 줄, `[VRF]` 로그 문자열뿐이다. 스폰 조건·수치 적용·패턴 검사·이전 몬스터 파괴·전투 수명(`BeginBattle`/`EndBattle`/`RestartBattle`)·정산·결과 이름(`_T.monsterName`)·피해 경로는 바뀌지 않았다. `row.id`는 `OnInitialize`의 `tonumber`로 이미 숫자 검증된 값이다.
- **ExecSpace·동기화 방향:** 값 쓰기는 모두 `ServerOnly` 메서드(`DoSpawn`·`OnEndPlay`) 안이고, 맵 엔티티 Component의 `@Sync`라 서버 → 클라이언트 한 방향이다. 클라이언트 쪽 새 메서드 `ApplyOpponentInfo`·`WarnOnce`는 `ClientOnly`이고 UI(클라이언트 전용)만 만진다.
- **API:** `_DataService:GetTable(string) → UserDataSet`, `UserDataSet:FindRow(string, string) → UserDataRow`(없으면 nil), `UserDataRow:GetItem(string) → string`, `ImageRUID = DataRef(...)`가 `.d.mlua`·msw-sprite-ruid와 맞는다. 초상 값은 스프라이트 RUID라 `thumbnail://`를 붙이지 않은 것이 규칙대로다. id 문자열은 `tostring(math.floor(...))`라 dataset.md의 "3.0" 함정도 피했다(실측 `FindRow` 성공).
- **매 프레임 비용:** `OnUpdate`마다 `ApplyOpponentInfo`를 부르지만 첫 줄에서 같은 id면 바로 돌아간다. 표 읽기·`ImageRUID` 대입은 id가 바뀌거나 상대 엔티티가 바뀔 때만이다.
- **동기화 순서:** `CurrentMonster`가 먼저 오면 적용 기록을 지우고 옛 id로 한 번 다시 그린 뒤 새 id가 오면 다시 그린다. id가 먼저 오면 새 id로 그리고 엔티티 변경 때 같은 값으로 다시 그린다. 어느 순서든 마지막 값으로 맞춰진다. 다시 전투처럼 id가 같아도 엔티티 변경으로 다시 맞춘다(Plan 위험 "같은 id(1) 재설정" 해소).
- **MonsterData 열 추가:** 서버 `OnInitialize`는 `id`·`name`·`modelid`를 열 이름으로만 읽어 새 열이 기존 검증을 깨지 않는다. MonsterData를 읽는 다른 스크립트는 없다(Grep). `.userdataset`은 열 정보를 담지 않아 바꿀 필요가 없고 실제로 바뀌지 않았다. csv의 BOM·줄바꿈은 그대로다.
- **UI blob 비교:** 엔티티 30 → 33, 삭제 0, 새 3개(위), 값이 바뀐 기존 엔티티 4개(`LevelExpHud`, `LevelLabel`, `Level`, `Bar`의 `UITransformComponent` 크기·위치만), 나머지 26개 같음, 엔티티 밖 부분 같음. 기존 바인딩 대상(HP 막대 4bde14d9·6ee6b176·ee5fbab5·ddaf0f9d, 이름 b6a44b3f, HUD 5cbc8edb·3b97782d·2bea0d69)이 모두 같은 id로 남았다. 새 속성 기본값 `portraitRoot` 17932d4b·`portraitImage` f270ed3f는 새 엔티티 id와 같다.
- **테마 부품 color 명시·Filled 미사용:** 바닥 #1B223D(tint 마스크라 색 필수, 테마 샘플 값), 테두리 #FFFFFF, 그림 RGB #FFFFFF(저장 알파 0, 그림을 넣을 때 알파 1). Type은 Sliced 1·Simple 0뿐이고 FillAmount 1이다.
- **문서:** AssetList 4행(Lv 라벨 3배 갱신, 초상 그림·바닥·테두리)은 실제 값과 같다. 로드맵·Plan·GameDesign 변경은 planner의 2-3 범위 정리와 Q24 반영이다. **GameDesign §7.4 그림에 초상은 아직 없다**(Plan 예정 처리상 Q26·Q27 답 뒤 planner 몫, coder도 미실시로 적음). 제품 판정과 무관한 남은 문서 일이다.

#### T08 ①③ 닫힘·② 남김의 타당성

- **① 닫힘 타당:** 화면 이름이 더 이상 엔티티 이름(`current.Name`)을 읽지 않는다. 스폰 이름(`SpawnByModelId`의 두 번째 인자)을 바꿔도 막대 이름·초상은 행 id로만 정해진다. 결과 팝업 이름도 같은 행 `name`이라 둘이 어긋나지 않는다.
- **③ 닫힘 타당(조건 하나):** 지금 소스에서 `CurrentMonster`를 비우는 곳은 `OnEndPlay` 하나이고 그곳에서 id도 0으로 비운다. 몬스터를 파괴하는 곳은 `DoSpawn` 안(새 상대 성공 뒤 이전 것, 또는 거부된 새 것)뿐이라 "상대 엔티티가 없어졌는데 id가 남는" 경로가 없다. 다만 이 짝은 두 자리에서 손으로 맞춘 것이므로, 4단계 상대 배정에서 `CurrentMonster`를 비우는 새 경로를 만들 때 id도 함께 비워야 한다(추적 권장).
- **② 남김 타당:** `name` 열은 여전히 표시 글자 그대로이고 현지화 키가 아니다. Plan대로 LocaleDataSet 도입 때 고친다.

#### tester NOT_RUN·NEEDS_DECISION의 반영

- **초상 모자가 틀 위로 튀어나옴·틀이 달걀형(핵심):** 그림 영역(40×40)은 틀 영역(48×48) 안쪽 4 px에 있으므로, 모자가 "틀 위로 약 14~16 UI px" 나온다는 관찰은 **보이는 틀 고리가 48×48 영역보다 훨씬 작고 둥글게(달걀형) 그려진다**는 뜻이다. 테마 샘플에서는 같은 두 부품을 140~163 크기에 쓰고 그림 비율도 약 0.89(124/140)로 이번(0.83)보다 커서, 그림 크기만의 문제로 보기 어렵다. reviewer 추정(미검증): 120×120용 Sliced 테두리를 48×48로 줄이면서 9-slice 모서리가 겹치거나 축소되어 모양이 바뀐 것이다. Plan 위험·중단 조건("Sliced 틀이 작을 때 … 깨지면 멈추고 묻는다(Simple로 축소 또는 테두리 없이 바닥만)")이 예고한 경우와 같은 범주다. coder·tester는 "깨지지 않음"으로 봤으므로 과정 위반은 아니지만, 사용자 요청 "정사각형"과 맞는지는 **미확인**으로 판정한다. 통과로 세지 않는다.
- **V11 전에 고칠지(reviewer 의견):** 지금 고치지 않고 V11(2-3)에서 사실을 붙여 묻는 것이 낫다. 이유: ① 40×40·48×48은 사용자가 Q26 (가)로 확정한 값이라 AI가 바꾸지 않는다. ② Plan이 이 경우의 대안(Simple·바닥만)을 사용자에게 묻도록 정해 두었다. ③ 사용자가 지금 모양을 괜찮다고 할 수도 있다. 사용자가 고치길 원하면, 크기 값을 그대로 두는 가장 작은 수정은 **틀 두 부품(바닥·테두리)의 Type을 Sliced → Simple**(원래 그림을 그대로 줄여 모양 유지)이다. 그림만 36×36으로 줄이는 안은 모양(달걀형)을 고치지 못할 수 있다. 64×64(Q26 (나))는 확정값 변경이라 사용자 선택이 필요하다. 수정이 오면 같은 회차 안의 작은 수정(coder `.ui`만 → tester 초상 화면만)이다.
- **Lv 라벨 선명도·실제 해상도 읽힘:** coder·tester 모두 825×464 캡처를 확대해 "LV."가 읽히고 계단 모양(정수 배율) 가장자리라고 기록했다. 2-2(2배)의 "읽히지 않음"에서 나아진 근거다. 실제 1920×1080 화면은 NOT_RUN으로 표기됐다. 안 읽히면 Q23 (다)("Lv.N" 글자)로 가는 것이 Plan 중단 조건이다.
- **빈 portrait 행:** 표에 그런 행이 없고 Play 중 표를 바꿀 수 없어 NOT_RUN. reviewer 소스 대조: `portrait == ""`이면 이름은 그리고 `portraitRoot.Enable = false`, 경고 1회. 경로는 맞다. 다른 몬스터가 생기는 4단계에서 실제로 볼 일이다.
- **채팅 창을 연 겹침·덮개 없는 MAX 화면:** NOT_RUN으로 숨김없이 표기됐다. 채팅 겹침은 2-2 Q21 (가)와 같은 범주(사용자 수락)이고, MAX는 값(`MAX`, 채움 544, 라벨 84×36)만 확인됐다.

#### 남은 위험 (이번 판정을 막지 않음)

1. `ApplyOpponentInfo`는 UI 엔티티가 무효여도 적용 기록(`appliedDataId`)을 남긴다. UI가 상대 id보다 늦게 유효해지면 같은 상대 동안 이름·초상을 다시 그리지 않는다. 지금 경로에서는 coder·tester 실측상 정상이다(첫 프레임 id 0 → 다음 프레임 id 1). 7단계 HUD 다듬기 때 "그리기 성공 때만 기록"으로 바꿀 수 있다.
2. 위 ③의 짝(`CurrentMonster` nil ⇔ id 0)은 손으로 맞춘 것이다. 4단계 상대 배정 때 함께 본다.

#### QA 근거의 충분성·미실시 표기

- PASS·NOT_RUN·NEEDS_DECISION이 숨겨지지 않았다. 이번 QA는 실제 마우스 "다시 전투" 클릭 5회, 결과 팝업 중 실제 W·위 화살표 차단, 패배 경로, Lv5까지 갔다. coder가 남긴 V25 미실시(다시 전투 반복·실제 키 차단·패배·Lv5 값)를 tester가 같은 버전에서 메웠다.
- 직접 실행하지 않은 테스트·없는 측정값을 완료 근거로 쓴 곳은 없다. 스크린샷은 coder 1/1, tester 1/1로 상한 안이며 경로는 `<Maker 스크린샷 폴더>/`로 적혀 로컬 사용자 경로가 없다. 캡처 확대는 원본을 바꾸지 않았다.
- "UI로 약 14~16 px"는 캡처 px을 비율로 환산한 추정값이고 그렇게 적혀 있다.

#### 회차 2 전체를 닫을 수 있는지

- 회차 2(3dd0cb6)·2-2(487b5e7)의 사용자 V11은 모두 수락됐고 남은 제품 결함은 없다. 따라서 **사용자 V11(2-3) 1~4 수락과 위 사용자 판단 2건의 답, planner의 GameDesign §7.4 초상 반영**이 되면 회차 2 전체(2, 2-2, 2-3)를 하나로 닫을 수 있다. 사용자가 틀 모양(Simple 등)이나 Lv 라벨(Q23 (다)) 수정을 고르면 그 작은 수정 → tester 해당 화면 → reviewer 뒤에 닫는다.
- 닫을 때 정리할 낡은 상태 줄(판정에는 넣지 않음):
  - 이 WorkRecord 머리 "상태·갱신일"(2-3 "구현 후 확인 대기, 커밋 전"), "현재 재개 지점"(2-3 "시작 조건: 사용자의 Q25~Q28 답 … 그 전에는 AI 담당 작업이 없다"), "역할 간 인계"(인계일·다음 담당 "Q25~Q28 선택 대기", "2-3은 구현 승인이 없다", "2-3 … 미착수"), "완료 시 이관할 내용"의 Plans 줄("남은 것: 회차 2(R10 HUD, 레벨업 연출 Q8·Q9)").
  - run "다음 행동·대기 사유"(아직 회차 2의 "planner 후보 준비 → 사용자 Q8·Q9 …").
  - Plan 회차 나누기 2-3 행 상태("구현 후 확인 대기 … 다음: 메인 `[code]`"), R10·R15 요구 행 상태, 목표·상태 줄("보완(회차 2-3)이 남았다"), 추적 T08(①③ 닫힘·② 남김으로 갱신, 위 ③ 조건 추가 여부는 planner 판단).
  - 로드맵 "다음 재개 지점"("Q25~Q28과 스크린샷 상한이 사용자 선택 대기 … 2-3 구현 승인 아님").
  - 회차 2·2-2·2-3 결과는 3단계 Feature로, 남은 위험(T07·T08, 위 남은 위험 1)은 Plan 추적으로 옮긴다.

#### 담당별 다음 행동

- coder: 지금 고칠 것 없음. 사용자가 초상 틀 모양 수정(예: 틀 두 부품 Simple)이나 Lv 라벨 Q23 (다)를 고르면 그 승인 범위의 작은 수정만 한다.
- tester: 추가 실행 없음. 위 수정이 오면 해당 화면만 다시 본다(초상이면 전투 중 위쪽 막대, Lv 라벨이면 아래 띠). 사용자가 스크린샷 추가를 승인하면 Maker 게임 화면을 크게 한 상태에서 초상·라벨을 각 1장 찍어 실제 크기에 가까운 모습을 볼 수 있다(조건: Play 중, 전투 진행 중).
- planner: GameDesign §7.4 그림에 초상 반영(V11에서 모양이 바뀌면 그 뒤), 회차 2 종료 때 위 낡은 상태 줄 정리와 Feature·추적 이관, T08 갱신.
- 메인: 사용자에게 아래 V11 질문을 전달한다.

#### 사용자 판단 사항 (V11(2-3)에서 함께 묻기)

1. **V11(2-3) 1~4 확인 결과**(Plan 회차 2-3 안내. tester 보완: 처치 순간에는 결과 팝업이 몬스터 막대 아래쪽을 덮어 초상이 팝업 뒤에 있다).
2. **초상 틀 모양:** 머쉬맘 모자 윗부분이 틀 고리 위로 튀어나오고, 틀이 정사각형보다 달걀형에 가깝게 보인다(AI 확대 캡처). 이대로 둘까? 바꾼다면 크기(48×48·그림 40×40)는 그대로 두고 틀을 원래 그림 모양대로 줄이는 방식(Simple)으로 바꿀까, 아니면 다른 안(그림 축소, 64×64 보스형, 테두리 없이 바닥만)을 고를까?
3. **"Lv" 라벨(3배):** AI 확대 캡처에서는 "LV."로 읽혔다. 평소 보는 Maker 화면에서도 읽히는가? 읽히지 않으면 Q23 (다) "Lv.N" 글자로 바꿀까?

### 회차 2-3a·2-3b 리뷰 (2026-11-29 reviewer, 독립 실행)

#### 판정: **WAITING**

2-3a(사용자 V11(2-3) "초상 틀 Simple로")와 2-3b(2026-11-29 사용자 선택 "정사각형 틀+그림 맞춤 (추천)", R15 보완 ③ 수정)의 구현과 AI 근거는 승인 범위 안이고 충족했다. coder에게 돌릴 제품 결함은 없다. 남은 것은 필수 사용자 직접 확인 V11(2-3b) 1~3과, 회차 2를 닫을 때 planner가 할 문서 정리다. 2-3a는 2-3b가 같은 두 부품을 다시 바꿔 화면 결과로는 대체됐고, 2-3a 기록(Simple로도 달걀형·모자 튀어나옴)은 2-3b로 가는 근거로만 쓴다. 이 판정은 회차 종료·단계 완료·배포 승인이 아니다.

#### 검토 버전 (git으로 직접 확인)

- `git rev-parse`: 대상 `778871cc3772c2dd0ac7febbc9beb52bf2468161`, 트리 `a2da6130ae05e005ac1a75862a8b1d459ea13e70`, 부모 `fff90a2c5a4033825264bda0acfc8f807bf40c8b`(2-3a), 그 부모 `a592bafb779b8c8206a4f0db022db3193e8fdaec`(2-3 리뷰 대상). 메인 지시·tester QA·run과 같다.
- `git diff --stat a592baf 778871c`: 7 files. 제품 3개(CombatScreen UI 파일, `map/map01.map` 1줄 추가, `MonsterData.userdataset` 1줄)와 문서 4개(run·AssetList·Plan·WorkRecord). `.mlua`·`.csv`·`.model`·`.codeblock`·`Global/`·다른 `ui/*.ui` 변경 없음 = "코드·데이터 변경 없음"과 같다.
- `git diff --raw` blob(옛 → 새): UI 083cf6e(2-3) → 2b3c6b1(2-3a) → b4d478e(2-3b), map01 cb3cf57 → 1a6c073, userdataset 04fe010 → c799046. 새 blob은 2-3b coder·tester 기록 값과 모두 같다.
- `git status --porcelain`: run.md(메인)·이 WorkRecord(tester 2-3b QA 절, 그리고 이 리뷰 절)만 수정. 제품 파일은 커밋과 같다. tester는 778871c에서 직접 실행했다(시작·종료 HEAD·트리 일치). 같은 버전으로 본다.

#### 리뷰에서 한 것과 하지 않은 것

- 한 것: 위 git 대조. UI는 blob 세 개(083cf6e·2b3c6b1·b4d478e)를 `git cat-file`로 꺼내 node로 JSON 파싱해 엔티티 id 단위로 의미 비교했다(키 순서 무시, 컴포넌트는 `@type` 단위). 셸 명령에는 blob id만 썼고 모델·UI 파일 경로 문자열은 쓰지 않았다. Position.y 부호 판단을 위해 2-2 전후 UI blob(2c32687·a062559)도 같은 방법으로 읽었다. map01·userdataset은 blob 간 `git diff`로 봤다. `CombatHpBarController.mlua` 바인딩 기본값과 `Line` 참조를 Grep했다. msw-ui-kit simplefantasy 데이터(테마 RUID 표·`ruids.json`·샘플)에서 `9eee37f2…`를 대조했다. `Environment/config` CoreVersion을 확인했다. 커밋·작업 트리 diff 추가 줄(UI·맵 제외 문서)에서 로컬 사용자 경로·이메일·키·토큰을 검색해 0건.
- 하지 않은 것: Maker 제어·Play·프로브·스크린샷(역할상 금지), 스크린샷 파일 열람, UIBuilder로 `.ui` 읽기·`ui_lint`(blob 비교로 갈음, lint는 coder·tester 기록).
- 로드한 지침: msw-general, msw-ui-system, Foundation 참조 4개(platform·workspace·entity·authoring), platform-maple(TileMapMode 0, coder 2-3b가 MapBuilder로 확인. 이번 변경은 맵·Body와 무관), msw-ui-system `component-api.md`(Mask·ImageType·PreserveSprite), msw-ui-kit.

#### 요구별 판단

| ID | 판단 | 근거 |
| --- | --- | --- |
| R15 보완 ③ 수정(2-3a) Simple | 범위 안, 결과는 2-3b로 대체 | blob 비교 083cf6e → 2b3c6b1: 엔티티 33 → 33, 바뀐 값은 `Portrait`·`Portrait/Line`의 `SpriteGUIRendererComponent.Type` 1 → 0 두 개뿐. 나머지 31개·엔티티 밖 같음 = 2-3a 개발 기록과 같다. 사용자가 본 두 문제(달걀형·모자 튀어나옴)가 남은 것은 coder 관찰로 정직하게 보고됐고, 사용자 판단으로 넘겼다 |
| R15 보완 ③ 수정(2-3b) 정사각형 틀·그림 맞춤 | 구조·값 충족, **화면 모양 수락은 사용자 V11(2-3b)** | blob 비교 2b3c6b1 → b4d478e(아래 "범위 안 변경 확인"). Plan 2-3b 목표 구조·V26 값과 같다. tester V26~V28·V11a PASS, V27 화면(정사각형·모서리 조금 둥긂·틀 밖 픽셀 없음·가운데)은 coder·tester 두 캡처가 서로 맞는다 |

#### 범위 안 변경 확인 (UI blob 2b3c6b1 → b4d478e)

- **엔티티:** 33 → 33, 삭제·추가 0, id 모두 유지. 값이 바뀐 엔티티는 5개다. 초상 3개(아래)와 PlayerHpBar 2개(파생 값, 아래 "Maker 재저장"). 나머지 28개와 엔티티 밖 부분(EntryKey·CoreVersion 26.11 등) 같음. 엔티티 배열 순서만 바뀌었다(Maker 재저장이 부모별로 다시 정렬, `MonsterHpBar/Name`·초상 3개가 MonsterHpBar 뒤로). 그리는 순서는 `displayOrder`로 정하며 이 네 엔티티 중 바뀐 것은 아래 Image·Base뿐이다.
- **`Portrait`(17932d4b):** RUID `1e5e576f…` → `9eee37f21d974889947d021f08bcda62`, Type 0 → 1(Sliced), 색 #1B223D → #FFFFFF, `MaskComponent`(Shape 0 = Rect, Padding 0, Softness 0, Enable true) 추가, `componentNames` 동기. 크기 48×48·anchoredPosition (-8, 0)·기준점 (0, 0.5)·피벗 (1, 0.5)·엔티티 enable false 그대로 = x 454~502·위에서 24~72 그대로.
- **`Portrait/Base`(e68b76a3, 예전 `Line`):** 이름·경로만 `Line` → `Base`, 48×48 → 44×44(Offset ±24 → ±22), RUID `30dbddd9…` → `9eee37f2…`, Type 0 → 1, 색 #FFFFFF → #1B223D(예전 바닥 값 그대로 0.105882354·0.13333334·0.239215687), displayOrder 1 → 0. id 재사용은 Plan "다시 쓰거나" 허용이고, 코드에 `Line`·e68b76a3 참조 없음(Grep).
- **`Portrait/Image`(f270ed3f):** anchoredPosition y 0 → -18(Offset y -38~2, 파생 Position y도 -18로 맞음), displayOrder 0 → 1. 크기 40×40·Simple·`PreserveSprite` 1(AspectOnly)·저장 알파 0·빈 RUID 그대로.
- **바인딩:** `CombatHpBarController`의 `portraitRoot` 17932d4b·`portraitImage` f270ed3f가 그대로 있다. 2-3 리뷰에 적은 다른 바인딩 대상(HP 막대·이름·HUD)도 값 변경 없음.
- **테마·부품 규칙:** `9eee37f2…`는 simplefantasy `Tint_Square_R10`(`ruids.json` kind CS, `tint: true` = 색 필수 마스크, `surface: true`). 두 겹 모두 색을 명시했다(#FFFFFF·#1B223D). 같은 테마 샘플이 40×40·105×105에도 쓰는 부품이라 48·44 Sliced 크기에 무리가 없다. 화면 전체 Sprite Type 분포는 Simple 15·Sliced 15이고 Filled(3)는 0. 새 부품도 simplefantasy라 한 화면 한 테마 상태는 2-3과 같다(Lv 라벨 그림은 2-2에서 사용자가 고른 기존 예외).
- **코드·데이터:** `.mlua`·`.csv` 변경 없음. 초상 그림 RUID(`00763612…`, MonsterData)·이름·출처(R15 ④)는 그대로다.

#### Maker 재저장분을 이 `[code]` 커밋에 넣은 처리

- **map01(cb3cf57 → 1a6c073):** MonsterManager 컴포넌트 값에 `"CurrentMonsterDataId": 0` 한 줄만 더해졌다. 2-3(a592baf)에서 더한 `@Sync integer` 속성의 기본값(0 = 상대 없음)을 Maker가 직렬화한 것이고 스크립트 기본값과 같다. tester V28: 스폰 직후 서버가 1로 채우고 `opponent info` 경고 0건.
- **MonsterData.userdataset(04fe010 → c799046):** `CoreVersion` 26.10 → 26.11 한 줄. `Environment/config` CoreVersion이 26.11.0.0이라 Maker 버전과 맞춘 재저장이다. 같은 종류의 재저장(MonsterStatData)을 회차 1 뒤 `[ops]` 23daab0으로 따로 넣은 선례가 있다.
- **CombatScreen PlayerHpBar `Fill`·`Label` Position.y -22 → +22(화면 영향 없음, 근거 3가지):** ① `Position`은 엔진이 관리하는 파생 값이고 UI 배치는 `anchoredPosition`·기준점·Offset·크기·피벗으로 정한다(platform.md §5, msw-ui-system). 이 다섯 값은 두 엔티티 모두 바뀌지 않았다. ② 값의 출처: 2-2 이전 UI(2c32687)에서는 부모 `PlayerHpBar`의 피벗이 (0, 1)(위 기준)이라 높이 44의 가운데 기준점이 피벗 아래 22 = -22가 맞았다. 2-2(a062559)에서 부모를 왼쪽 아래(피벗 (0, 0))로 옮겼는데 자식의 저장된 파생 값은 -22로 남았다. 피벗이 아래면 가운데 기준점은 피벗 위 22이므로 이번 재저장의 +22가 지금 배치와 맞는 값이고, 예전 값이 낡은 캐시였다(같은 파일의 다른 자식, 예: `Portrait` (-458, -24)·`Image` (-24, -18)도 기준점 계산과 맞는다). ③ 낡은 -22가 저장된 상태로 2-2·2-3 tester가 플레이어 HP 채움·글자를 막대 안에서 확인했고(V19·V25 PASS) 사용자도 V11(2-2) 수락했다. 즉 엔진은 로드할 때 기준점에서 다시 계산한다. 2-3b tester 캡처에서도 왼쪽 아래 플레이어 막대 52 / 100이 정상으로 보였다.
- **처리 판단: 타당.** 이유: ① CombatScreen은 빌더 저장이 재저장분 위에 얹혀 분리할 수 없다. ② map01·userdataset 두 줄은 값·동작 변화가 없고, map01은 이 회차(2-3) 코드가 만든 속성의 기본값이라 회차 범위와 이어진다. ③ CLAUDE.md상 `[ops]`는 커밋 때 push하는데, push하면 아직 push하지 않은 회차 `[code]` 커밋(3dd0cb6~fff90a2)이 함께 나가 "회차 커밋은 회차 종료 때 한 번에"와 충돌한다(메인 결정 사유와 같음). ④ 커밋 메시지 본문과 run(2026-11-29 기록)에 포함 사실과 의미 차이가 적혀 있어 추적할 수 있다. 참고: Plan "Maker 재저장 파일 처리"의 기본(분리, map01은 의도적으로 고치지 않았으면 커밋하지 않고 SHA-256)과는 다른 처리이므로, 같은 상황이 반복되면 이 예외(회차 진행 중 `[ops]` push 불가 → 그 회차 `[code]`에 명시 포함)를 FileStructure §7 또는 CLAUDE.md에 적을지 메인·사용자가 정한다(제품 판정과 무관).

#### tester NOT_RUN의 반영 (통과로 세지 않음)

- **Mask 실제 자르기 화면:** NOT_RUN 그대로 둔다. 컴포넌트가 붙어 켜져 있고 Shape Rect임은 값·런타임 프로브로 확인됐다. 사용자 요청("작은 정사각형 프로필", V11(2-3b) 1번 "틀 밖으로 나오지 않는다")은 **지금 머쉬맘 보정 상태의 화면**으로 coder·tester가 각각 확인했으므로, 이번 회차의 필수 근거는 Mask 자르기 동작 없이도 채워졌다. 다만 reviewer 계산으로 `Image` 사각형은 y -38~2로 틀(-24~24) 아래로 14 UI px 나가 있다. 화면에서 그림이 가운데에 보이는 것은 머쉬맘 스프라이트 피벗(발 기준으로 추정) 덕이고, 피벗이 다른 그림이면 아래쪽이 틀 밖으로 나가는 것을 Mask가 막아야 한다. 그래서 Mask 확인은 **다른 몬스터 초상을 넣을 때(4·6단계, T08 "행별 보정 열" 검토와 함께)** 꼭 볼 항목으로 남긴다. 지금 보려면 조건: 사용자가 tester 스크린샷 1장 추가를 승인하고, Play 중 전투 진행 상태에서 클라이언트 프로브로 `Image` y를 0으로 되돌려 모자가 틀 위로 나오는 위치에서 잘리는지 본 뒤 되돌린다(Play 안 시험값, Stop으로 사라짐).
- **다른 몬스터 보정값:** 상대가 머쉬맘 하나라 경로가 없다. Plan 위험·T08에 이미 적혀 있다.
- **실제 마우스 "다시 전투":** 이번 tester는 논리 경로 프로브였다. 같은 UI 코드 경로의 실제 클릭은 2-3 tester가 5회 확인했고 이번 변경은 코드를 바꾸지 않았다. 사용자 V11(2-3b) 2번이 실제 경로다.

#### QA 근거의 충분성·미실시 표기

- PASS·NOT_RUN이 숨겨지지 않았다. 스크린샷은 2-3a coder 1/1, 2-3b coder 1/1·tester 1/1로 상한 안이며 경로는 `<Maker 스크린샷 폴더>/`로 적혀 로컬 사용자 경로가 없다. 확대는 같은 캡처를 잘랐다.
- coder의 "위 4.8·아래 4.7 UI px"는 캡처 1 px = UI 약 3.2 px 해상도의 추정이고, tester가 "3 UI px 이하 차이는 구분 못함, 모순 없음"으로 한계를 적었다. 과장된 측정값을 완료 근거로 쓴 곳은 없다.
- tester 프로브 `sibling=false`를 근거에서 스스로 뺀 기록이 있다(적절).

#### 문서 정확성 (작은 것, 판정을 막지 않음)

- AssetList 새 행 "기록 100×100"은 msw-ui-kit 데이터와 다르다. `ruids.json` 기록 크기는 40×40이고 테마 문서 표기가 100×100이다(Plan 2-3b 표 "기록 크기 40×40(문서 100×100)"이 맞다). 회차 종료 때 planner가 고친다.
- Plan 2-3b 원문의 "엔티티 34개(루트 포함)"는 실제 33개다(coder가 1 차이를 기록함). 결과에는 영향 없음.

#### 회차 2 전체를 닫을 수 있는지

- 회차 2(3dd0cb6)·2-2(487b5e7)는 사용자 V11 수락, 2-3(a592baf)은 V11(2-3) 1~4와 Lv 라벨 수락, 초상 틀만 2-3a·2-3b로 이어졌다. 남은 제품 결함은 없다. 따라서 **사용자 V11(2-3b) 1~3 수락**이 오면 회차 2 전체(2, 2-2, 2-3, 2-3a, 2-3b)를 하나로 닫을 수 있다. 사용자가 초상을 더 바꾸길 원하면 같은 방식의 작은 수정(coder `.ui`만 → tester 초상 화면만 → reviewer) 뒤에 닫는다.
- 닫을 때 planner가 정리할 것:
  - GameDesign §7.4 그림에 초상(위쪽 몬스터 HP 막대 바깥 왼쪽 48×48 정사각형 틀, MonsterData `portrait` 열) 반영 — 지금 GameDesign에 초상 언급이 없다(Grep 0건).
  - 이 WorkRecord 머리 "상태·갱신일"(2-3·2-3a·2-3b "커밋 전"), "현재 재개 지점"(2-3 "시작 조건: 사용자의 Q25~Q28 답 … AI 담당 작업이 없다"), "역할 간 인계"("Q25~Q28 선택 대기", "2-3은 구현 승인이 없다", "2-3 … 미착수"), "완료 시 이관할 내용" Plans 줄("남은 것: 회차 2(R10 HUD, 레벨업 연출 Q8·Q9)").
  - run "다음 행동·대기 사유"(아직 회차 2 시작 전 문구 "planner 후보 준비 → 사용자 Q8·Q9 …"), "대상 버전"(23daab0), "Maker"·"실행 주체" 줄.
  - Plan: 목표·상태 줄("보완(회차 2-3)이 남았다"), R10·R15 요구 행 상태("보완 ③(2-3) 구현 후 확인 대기"), 회차 나누기 2-3 행("구현 후 확인 대기 … 다음: 메인 `[code]`"), 2-3a·2-3b 상태 문단, V11(2-3b) 결과 문단 추가.
  - Plan 추적: T08 갱신(①③ 닫힘·② 남김은 이미 적힘, 2-3 리뷰의 "`CurrentMonster`를 비우는 새 경로 때 행 id도 비울 것" 조건, 이번 "다른 몬스터 초상 때 Mask 자르기 화면 확인"), 2-3 리뷰 남은 위험 1(`appliedDataId` 기록 시점)을 T 항목으로 옮길지.
  - 로드맵 "다음 재개 지점", AssetList 크기 표기(위).
  - 회차 2·2-2·2-3(a·b) 결과는 3단계 Feature로, NOT_RUN(Mask 자르기, 다른 몬스터 초상, 빈 portrait 행, 채팅 겹침, 실제 해상도 Lv 라벨, 모바일·다중 접속)은 Feature "확인 범위"에 옮긴다.
  - 3단계 완료 여부는 회차 2 종료 뒤 사용자 결정이다(이 판정이 정하지 않음).

#### 담당별 다음 행동

- coder: 지금 고칠 것 없음.
- tester: 추가 실행 없음. 사용자가 Mask 자르기 확인을 원하고 스크린샷 1장 추가를 승인하면 위 조건으로 그 화면만 본다.
- planner: 사용자 V11(2-3b) 수락 뒤 위 "닫을 때 정리할 것".
- 메인: 사용자에게 아래 V11(2-3b)를 전달한다. 재저장분 포함 처리의 규칙 문서화 여부를 함께 알린다.

#### 사용자 판단 사항 (V11(2-3b))

1. **V11(2-3b) 1~3 확인 결과**(Plan 2-3b 안내 그대로): 전투 시작 때 위쪽 머쉬맘 HP 막대 왼쪽 초상이 작은 정사각형 틀(모서리만 살짝 둥긂)이고 그림이 틀 가운데·틀 밖으로 나오지 않는지, 처치 뒤 "다시 전투"에도 같은지, 이름·HP 막대·Lv 라벨은 그대로인지. 참고로 틀 바깥 흰 테두리는 2 UI px라 하늘색 배경 위에서 옅게 보일 수 있다(coder·tester 관찰).
2. (선택) 틀 밖 자르기(Mask) 동작을 지금 화면으로 볼지(tester 스크린샷 1장 추가), 아니면 다른 몬스터를 넣는 4·6단계에서 볼지. reviewer 추천: 4·6단계에서(지금 상대가 머쉬맘 하나라 실제 화면에 영향 없음).

## 완료 시 이관할 내용

- Features: ~~3단계 회차 1 결과(전투 수명 상태, 승리·패배 정산·결과 팝업, 다시 전투 임시 경로, Level·EXP 표 값)~~ → 2026-11-28 [3단계 Feature](../Features/3_BattleResult.md)로 옮겼다. ~~회차 2 결과(HUD·레벨업 연출·HP 막대 배치·Lv 라벨·초상, 사용자 결정, NOT_RUN)~~ → 2026-11-29 같은 Feature로 옮겼다.
- Plans: ~~회차 1 사용자 결정, 남은 위험 4건, 세밀한 UI 구조 시점~~ → 2026-11-28 [3단계 Plan](../Plans/3_BattleResult.md) "회차 1 결과"·"추적"(T01~T06)으로 옮겼다. ~~회차 2 사용자 결정·차수별 버전, 남은 위험(T07 동기화 가드, T08 이름·초상 출처 남은 것, T09 `appliedDataId` 기록 시점), Maker 재저장분 포함 처리 사실~~ → 2026-11-29 Plan "회차 2 결과"·"추적"·"Maker 재저장 파일 처리"로 옮겼다. 4단계로 넘길 것은 Plan "4단계로 넘기는 것"이다. 정지 팝업 중 Stop은 tester V04에서 PASS라 추적하지 않고, 실제 맵 이탈만 CombatFoundation-F03으로 남는다.
