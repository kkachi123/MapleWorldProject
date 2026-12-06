# 3단계 — BattleResult — 전투 한 방 완성 계획

## 목표·상태

머쉬맘 1개체와의 전투 한 번이 **준비 → 진행 → 승리 또는 패배 → 정산 → 결과 표시**로 한 번씩만 진행된다. 승리하면 처치 경험치를 전투가 끝난 뒤 한 번만 Level·EXP에 반영하고, 결과를 다시 열거나 같은 요청이 두 번 와도 다시 지급하지 않는다. 결과 팝업의 "다시 전투"로 새 전투를 반복할 수 있다. 화면 하단에 메이플식 Level·EXP를 표시한다(회차 2).

- 상태: **3단계 완료(2026-11-29 사용자 판정).** 남은 추적 T01~T09와 NOT_RUN은 아래 [추적](#추적)과 [3단계 Feature](../Features/3_BattleResult.md) "반영 결과·확인 범위"에 그대로 둔다. 4단계는 사용자 시작 지시 뒤에 시작한다. **회차 1 종료(2026-11-28, READY — 사용자 V11 수락, 대상 `[code]` ee9cb9e). 회차 2 종료(2026-11-29, READY — 사용자 V11(2-3b) "모두 괜찮음"으로 회차 2 전체 수락).** 회차 2는 `[code]` 3dd0cb6(2, Level·EXP HUD·레벨업 연출) → 487b5e7(2-2, HUD 배치) → a592baf(2-3, Lv 라벨 3배·초상·이름 출처) → fff90a2(2-3a, 초상 틀 Simple) → 778871c(2-3b, 정사각형 틀·그림 맞춤, 트리 a2da6130)이고, 각 수정마다 같은 버전 tester PASS(결함 0) → reviewer WAITING(제품 결함 0) → 사용자 V11 수락이다. 결과는 [회차 2 결과](#회차-2-결과-2026-11-29-종료)다. **3단계 요구(R01~R13·R08a·R15)는 모두 완료**이고 남은 회차는 없다. 2026-11-29 사용자가 3단계를 완료로 판정했다. 수정 회차 범위는 [회차 2-3 범위](#회차-2-3-범위-2026-11-28-planner-사용자-확정)와 [회차 2-2 범위](#회차-2-2-범위-2026-11-28-planner-사용자-확정)다. 회차 2 원래 범위는 [회차 2 범위](#회차-2-범위-2026-11-28-planner)다(Q8·Q9·Q17·Q18·스크린샷 상한 2026-11-28 사용자 확정). Q1~Q16·스크린샷 상한은 2026-11-20 확정, 회차 1 구현은 2026-11-28 사용자 "회차 1 시작"으로 승인했다. 회차 1 결과는 아래 [회차 1 결과](#회차-1-결과-2026-11-28-종료)와 [3단계 Feature](../Features/3_BattleResult.md), 근거는 [BattleResult WorkRecord](https://github.com/kkachi123/MapleWorldProject/blob/44f53e61ed80bf0515b3154982c3dca607dab750/Docs/ProjectSkill/Engineering/WorkRecords/BattleResultWorkRecord.md)다. 남은 추적은 [추적](#추적)이다.
- run·WorkRecord: 2026-11-29 사용자 결정으로 3단계 완료 뒤 삭제했다(정리됨). 원문은 기준 커밋 44f53e6의 [run](https://github.com/kkachi123/MapleWorldProject/blob/44f53e61ed80bf0515b3154982c3dca607dab750/.pipeline/20261120-stage3-battle-result/run.md)·[BattleResultWorkRecord](https://github.com/kkachi123/MapleWorldProject/blob/44f53e61ed80bf0515b3154982c3dca607dab750/Docs/ProjectSkill/Engineering/WorkRecords/BattleResultWorkRecord.md)다. 아래 본문의 "WorkRecord" 언급도 모두 이 기준 커밋의 기록을 뜻한다.
- 상위 규칙: [GameDesign §4.2 끝·§6·§7.2·§7.4·§7.6](../GameDesign.md), [로드맵 §2 3단계 행·§3 "3:"](../DevelopmentRoadmap.md).
- 2026-11-20 사용자 결정 Q2("그 판 EXP 전부 회수", "회수는 4단계에서")는 GameDesign §6·§8과 로드맵 §2·§3에, Q1(패배 우선)은 사용자 "둘 다 반영"으로 GameDesign §4.2 끝·§8 전투 구성 행에 반영했다. 그 밖의 규칙·수치는 바꾸지 않았다.

## 이미 정해진 규칙(따름)

| 규칙 | 출처 |
| --- | --- |
| 1인, 각 전투는 플레이어 1명 대 현재 상대 1개체. 단일 소유권 유지, 다중 대상 체계를 만들지 않는다 | GameDesign §1·§4.2, 로드맵 §1 |
| 적 HP 0이면 그 전투 승리. die 1회 재생 뒤 끝 프레임 정지(2단계 완료). 암전·다음 Stage 전환은 4단계 | GameDesign §4.2 끝 |
| 플레이어 HP 0이면 한 판 종료 | GameDesign §4.2 끝 |
| 처치 경험치는 해당 전투 종료 후 정산하고 Level·EXP를 갱신한다. 전투 중에는 즉시 반영하지 않는다 | GameDesign §6 |
| 이미 정산한 경험치는 중복 지급하지 않는다. 전투 종료 정산과 Run 결과를 구분한다 | GameDesign §6, 로드맵 §3 "3:" |
| **사망(실패) 시 그 판에서 얻은 경험치는 전부 회수한다(레벨 되돌림 포함). 구현은 4단계**(2026-11-20 사용자 결정, Q2) | GameDesign §6·§8 |
| 레벨에 따른 스킬 포인트 지급·사용은 5단계 | GameDesign §6, 로드맵 §3 "5:" |
| 전투 HUD 하단에 메이플식 Level·EXP. 전투 중 정산 전 값 유지, 종료 후 반영 | GameDesign §7.4 |
| 결과 화면·암전 중에는 뒤의 전투 입력을 차단한다(키보드·터치 동일) | GameDesign §7.6 |
| 사망·맵 이탈·종료는 재개보다 우선한다 | GameDesign §4.3, [0단계](../Features/0_CombatPause.md) |
| DataSet = 정적 데이터, DataStorage = 플레이어별 결과(5단계 연결) | 로드맵 §1·§3 "5:" |
| 에셋은 MSW 리소스(msw-search)에서 찾고, 없으면 사용자 제공·msw-painter 중 무엇으로 할지 묻는다 | 로드맵 §1 에셋 원칙 |
| 새 애니메이션을 연결하기 전에 기존 세팅 목록을 사용자에게 보여 주고 무엇을 쓸지 묻는다 | 사용자 요청(작업 규칙) |

## 사용자 결정 (2026-11-20, Q1~Q7)

Q10~Q16(모두 (가))과 스크린샷 상한도 같은 날 확정했다. "남은 질문 > 회차 1 결정"과 "회차 1 coder 절차 > 스크린샷 상한"에 있다. Q1은 GameDesign §4.2 끝·§8 전투 구성 행에도 반영했다.

| ID | 결정 | 반영 |
| --- | --- | --- |
| Q1 | **패배 우선.** 같은 판정 순간 양쪽이 HP 0이면 처치를 인정하지 않고 패배, EXP 0 | R04 |
| Q2 | 사망(실패) 시 **그 판 EXP 전부 회수**(레벨 되돌림 포함). **회수는 4단계에서.** 3단계에서는 사망한 전투의 EXP만 0 | R08·R08a, GameDesign §6·§8, 로드맵 §2·§3 |
| Q3 | Level·EXP는 **Play 동안만(서버 메모리)**. 영구 저장은 5단계 | R09 |
| Q4 | 기본안대로: MonsterStatData `KillExp` 열, 새 PlayerLevelData(`Level`, `RequiredExp`), 아래 CSV 값, 이월·다단 상승·최고 레벨에서 더 쌓지 않음 | R06·R07 |
| Q5 | 결과 팝업의 **"다시 전투" 버튼.** 새 머쉬맘, 플레이어는 BattlePos2·최대 HP(패배면 부활) | R12 |
| Q6 | 플레이어는 **쓰러진 채 유지**(자동 부활을 막음). 몬스터는 **공격 취소 뒤 Home 위치에서 stand** | R03 |
| Q7 | **결과 팝업 + 레벨업 토스트**(기존 모양, 정지 요청 없이 엶). 승리는 die 직후, 패배는 쓰러진 직후 | R11 |

## 현재 처리 (2026-11-20 planner 소스 읽기, 기준 198ce80)

- 대상 맵: map01, `TileMapMode` 0(MapleTile), 플레이어 Body `RigidbodyComponent`(근거 [2단계 Feature](../Features/2_CombatCore.md)·2단계 MapBuilder 조회. coder가 시작할 때 다시 확인).
- 전투 시작: 별도 단계가 없다. `Managers/MonsterManager`(맵 @Component)가 `OnBeginPlay`에 MonsterData 행 하나로 몬스터를 한 번 스폰하고, 매 틱 `RefreshDuelPlayer`가 "맵의 유일한 생존 사용자 + 생존 몬스터 + 기본 능력치 준비"이면 대결 쌍을 세운다. 다시 스폰하는 경로는 없다.
- 승리: `Monster/MonsterHealthComponent.ApplyDamage`가 HP 0에서 `IsDead`·사망음·대기 공격 취소·효과 정리·die 클립·`DEAD` 상태를 한 번 처리한다. 그 뒤 승리·정산·결과 처리는 없다.
- 패배: 플레이어 HP·사망은 네이티브 `PlayerComponent`가 소유한다. 플레이어 `DEAD`는 `PlayerStateSet.stateset`의 엔진 StateType(`NSPawnDead`)이고, `PlayerStateControl`이 따로 정한 ActionSheet는 GUARD→alert·ATTACK→attack·MOVE→walk뿐이다(사망 모습은 엔진 기본). 엔진 기본 `RespawnDuration` 5초 뒤 자동 부활하면 대결 쌍이 다시 서서 전투가 저절로 이어진다(2026-11-20 tester 관찰 O-3). 공격이 취소된 몬스터는 그 자리·그 클립으로 남는다([CombatCore-FU-28](CombatCore.md)). 몬스터의 기존 복귀 동작은 `OrangeMushroomAttack`의 Home 포물선 복귀(jump 클립) → stand다.
- Level·EXP: 코드·데이터·UI 모두 없다.
- 팝업·토스트: `UI/UIPopup`·`UI/UIToast`는 있으나 게임 안에서 부르는 곳이 없다([CombatCore-FU-27](CombatCore.md)). `UIPopup`은 전투 정지 요청용이며 서버가 **플레이어 사망 상태면 정지 요청을 거부**한다(`CombatPauseComponent.RequestPopupPause`). 입력 차단은 `PlayerStateControl.SetInputBlocked(blocked, source)`의 출처별 차단이 있다.
- 플레이어 HP 표시: `UI/CombatHpBarController`가 `PlayerComponent.Hp`를 그대로 쓴다. 음수 문자가 보일 수 있다(화면 미관찰, [CombatCore-FU-22](CombatCore.md)).

## 범위

- 포함: 요구 BattleResult-R01~R13(R10은 회차 2, 보완은 2-2·2-3), R15(회차 2-2, 보완은 2-3, 2026-11-28 사용자 요청). 맵은 map01 하나, 상대는 머쉬맘 하나.
- 제외:
  - Run·Stage 흐름, 방 카드, 암전, 다음 Stage 전환, Run 결과 화면(4단계). **실패 시 그 판 EXP 회수·레벨 되돌림의 실제 처리도 4단계**다. 3단계는 그 처리에 필요한 기록만 남긴다(R08a).
  - 3단계 "다시 전투"는 검증용 임시 경로이며 4단계 방 흐름이 대체한다(추적 [`BattleResult-T01`](#추적)).
  - 메소·드롭·장비 재료·소비아이템 보상(4·6단계). 실패 시 드롭·장비 유지 범위는 여전히 미결정이다.
  - 영구 저장(DataStorage, 5단계). 스킬 포인트, 레벨에 따른 능력치 변화(5단계). 3단계 레벨업은 표시만 한다.
  - 다른 몬스터·중간보스, 방별 상대 배정 규칙의 실제 구현(4·6단계).
  - 전투 중 팝업을 여는 새 기능, 모바일·실기기·다중 접속 확인.
  - [CombatCore-FU-29](CombatCore.md)(도약 균등화 잔존 코드). `OrangeMushroomAttack`을 고치더라도 이 정리는 범위가 아니다.

## 요구

ID 접두사는 `BattleResult-`다. 상태: 모든 요구 **완료**. 회차 1 요구는 2026-11-28(AI 확인 + 사용자 V11 수락, 대상 ee9cb9e), R10·R15와 보완은 2026-11-29(회차 2 전체, AI 확인 + 사용자 V11 수락, 최종 대상 778871c). R14는 쓰지 않았다(Q10 (나)를 고르지 않음).

| ID | 요구 | 회차·상태 |
| --- | --- | --- |
| R01 | **전투 수명 경계.** 서버가 전투마다 `준비 → 진행 → 종료(승리·패배·중단) → 정산 → 결과 표시` 상태를 소유한다. 진행으로 들어갈 때 전투 id를 발급하고, 종료는 전투 id당 한 번만 확정한다. 진행 상태에서만 플레이어 공격·몬스터 공격 시작을 받는다(기존 대결 쌍 규칙 유지). 시작 문구·준비 시간은 없다(Q10 (가)) | 1 · 완료 |
| R02 | **승리 확정.** 현재 상대의 사망 확정 순간 한 번. 기존 사망 처리(die 1회·정지, 사망음, 대기 공격 취소)를 그대로 쓴다 | 1 · 완료 |
| R03 | **패배 확정과 표시.** 플레이어 HP ≤ 0 또는 사망 상태가 된 순간 한 번. (a) 엔진 자동 부활을 막고 쓰러진 모습을 결과 표시 동안 유지한다. 부활은 "다시 전투"에서만 한다. (b) 몬스터는 대기 공격·효과를 취소한 뒤 Home 위치에서 stand로 선다. Home으로 가는 방식은 Q15 (가)(기존 복귀 동작). (c) 결과 표시 동안 몬스터는 공격을 시작하지 않는다. 쓰러진 모습은 엔진 기본 `DEAD` 모습(2026-11-28 사용자 수락, [회차 1 결과](#회차-1-결과-2026-11-28-종료)) | 1 · 완료 |
| R04 | **동시 전투 불능 = 패배 우선(Q1).** 같은 판정 순간 양쪽이 전투 불능이면 패배로 확정하고 처치를 인정하지 않는다(EXP 0). 서로 다른 순간이면 먼저 확정된 쪽이 결과다 | 1 · 완료(프로브) |
| R05 | **중단.** 맵 이탈·접속 종료·Stop으로 끝난 전투는 승리·패배가 아니며 정산·결과 표시를 하지 않는다. 승리 확정 순간에 이미 끝난 정산은 유지한다 | 1 · 완료(맵 이탈 NOT_RUN) |
| R06 | **처치 경험치 데이터.** `DataSet/MonsterStatData.csv`에 `KillExp` 열. 빈 칸은 default 행 값. 0 이상의 정수 | 1 · 완료 |
| R07 | **Level·EXP 데이터와 계산.** 새 `DataSet/PlayerLevelData`(아래 CSV). 시작 Lv1·EXP 0. 남는 EXP는 다음 레벨로 이월하고, 한 번의 정산에서 여러 레벨이 오를 수 있다. 표의 가장 큰 Level이 최고 레벨이며, 최고 레벨이면 EXP를 더 쌓지 않는다(EXP 0 유지, 넘친 양은 버림) | 1 · 완료 |
| R08 | **전투 종료 정산(1회).** 승리 확정 뒤 서버에서 전투 id당 한 번만 정산한다. 패배·동시 전투 불능은 EXP 0으로 기록만 남긴다. 같은 id 정산 요청이 다시 오면 아무것도 하지 않는다. 클라이언트는 정산을 요청할 수 없다. 결과 표시와 이후 단계는 정산 기록만 읽는다 | 1 · 완료 |
| R08a | **4단계 회수용 정산 기록(planner 판단, Q2).** 플레이어 서버 메모리에 전투마다 한 줄: `battleId`, `runId`(3단계는 비움), `result`(VICTORY·DEFEAT), `monsterKey`, `killExp`(표 값), `grantedExp`(실제 반영량. 최고 레벨이면 줄어듦), `levelBefore`·`expBefore`·`levelAfter`·`expAfter`. 이유: 4단계 회수는 "판 첫 정산의 Before로 되돌림"이 최고 레벨 상한·이월이 있어도 정확하고, `grantedExp` 합은 결과 화면의 획득 내역 표시에 쓴다. 3단계는 기록만 하고 회수하지 않는다. 기록 수명은 Play 세션 | 1 · 완료 |
| R09 | **Level·EXP 소유·수명(Q3).** 서버의 플레이어 단위 소유자 하나가 Level·EXP·정산 기록을 바꾸고, HUD·결과 표시용 값을 동기화한다. Play 세션 동안만 유지(Stop·Play 다시 시작이면 Lv1·EXP 0) | 1 · 완료 |
| R10 | **Level·EXP HUD.** 화면 하단 메이플식 표시. 전투 중에는 정산 전 값, 정산 뒤 새 값. 모양·에셋은 Q8, 자세한 요구는 [회차 2 범위](#회차-2-범위-2026-11-28-planner). 2026-11-28 사용자 요청으로 EXP 막대 노랑·Lv 글자 잘 보이게를 더한다([회차 2-2](#회차-2-2-범위-2026-11-28-planner-사용자-확정)), 이어서 Lv 라벨 크게([회차 2-3](#회차-2-3-범위-2026-11-28-planner-사용자-확정)) | 2 · **완료**(2026-11-29). 3dd0cb6 V11 1~5 수락, 보완 ①②(2-2, 487b5e7) V11(2-2) 수락, 보완 ③(2-3, a592baf) V11(2-3) Lv 라벨 3배 수락 |
| R11 | **결과 팝업·레벨업 토스트(Q7).** 기존 PopupGroup·UIPopup·UIToast 모양을 쓰고 **정지 요청 없이** 연다. 승리는 die 재생이 끝난 직후, 패배는 쓰러진 직후에 연다(추가 대기 없음). 팝업 내용: 승리·패배, 상대 이름(MonsterData `name`), 획득 EXP(패배 0), Level·EXP 전→후, 레벨업이면 그 문구, "다시 전투" 버튼(Q16 (가)). 레벨업이면 토스트 1회(문구만, 연출은 Q9·회차 2). 팝업이 떠 있는 동안 전투 입력을 키보드·WASD·화면 버튼 모두 막는다. 결과 표시는 정산 기록을 읽기만 하므로 다시 열어도 지급하지 않는다. 기존 전투 중 정지 팝업 경로는 바꾸지 않는다. 결과 팝업만 위로 230 UI px(`UIPopup.ResultPanelOffsetY`) 올린 것은 Plan 밖 표시 조정이었고 2026-11-28 사용자가 그대로 두기로 했다 | 1 · 완료 |
| R12 | **다시 전투(Q5, 임시 T01).** "다시 전투" 버튼 → 서버 요청. 서버는 요청자 = 현재 대결 플레이어, 현재 전투 종료됨, 전투 id 일치를 확인한다. 이전 머쉬맘을 지우고 새로 스폰(표 HP), 플레이어는 BattlePos2·최대 HP(패배였으면 부활)로 두고 새 전투 id로 시작한다. Level·EXP·정산 기록은 유지한다. 같은 id로 두 번 오면 두 번째는 무시한다 | 1 · 완료 |
| R13 | **플레이어 HP 표시 하한(FU-22).** 플레이어 HP 문자·바는 0 아래로 보이지 않는다. 패배 판정은 "HP ≤ 0 또는 사망 상태"로 통일한다. 피해 숫자는 그대로(Q14 (가)) | 1 · 완료 |
| R15 | **전투 HUD HP 막대 배치(2026-11-28 사용자 요청).** 플레이어 HP 막대는 화면 왼쪽 아래, 몬스터 HP 막대는 화면 위쪽 가운데에 보스 HP처럼 크게 둔다. HP 값·0 하한(R13)·피해 규칙은 바꾸지 않는다. 자세한 것은 [회차 2-2 범위](#회차-2-2-범위-2026-11-28-planner-사용자-확정). 막대 옆 작은 정사각형 초상과 이름·초상 출처는 [회차 2-3](#회차-2-3-범위-2026-11-28-planner-사용자-확정) | 2-2 · **완료**(2026-11-29). ①②(487b5e7) V11(2-2) 수락, 보완 ④(2-3, a592baf) V11(2-3) 수락, 보완 ③ 초상은 2-3 → 2-3a(fff90a2) → 2-3b(778871c) 정사각형 틀로 V11(2-3b) 수락 |

### Q4 값 (CSV, 2026-11-20 사용자 수락)

사용자가 나중에 CSV를 직접 고쳐 바꿀 수 있다(Maker Refresh → Play로 반영, 2단계 표와 같은 방식). 이 값은 규칙이 아니라 데이터다.

`RootDesk/MyDesk/DataSet/MonsterStatData.csv`(열 추가, 기존 값 불변):

```csv
id,MaxHp,AttackDamage,AttackInterval,KillExp
default,100,12,3.0,0
mushmom,100,12,3.0,120
```

`RootDesk/MyDesk/DataSet/PlayerLevelData.csv`(새 표, 첫 열 `id`는 DataSet 규칙. `RequiredExp` = 그 레벨에서 다음 레벨까지 필요한 EXP, 최고 레벨 행은 비움):

```csv
id,Level,RequiredExp
lv1,1,100
lv2,2,150
lv3,3,200
lv4,4,250
lv5,5,
```

- 이 표에는 default 행이 없다. 빈 칸을 default 행 값으로 채우는 기존 규칙 대신, **마지막 행의 빈 `RequiredExp` = 최고 레벨**로 읽는다(다른 행의 빈 칸은 오류).
- 검증(제안, 기존 표와 같은 정책): Level은 1부터 빈틈없이 연속, 최고 레벨 행이 아닌 행의 RequiredExp는 양의 정수, KillExp는 0 이상 정수. 열 누락·잘못된 값이면 경고 1회 뒤 몬스터 스폰을 거부한다(전투를 시작하지 않음). 일부 행·이전 캐시로 진행하지 않는다.
- 이 값이면 첫 승리(120)에 Lv2·EXP 20이 되고, 여섯 번째 승리에 Lv5(최고)에 닿는다.

## 예정 처리 (경계)

책임 배치는 [FileStructure §4](../FileStructure.md)를 따른다. 새 최상위 폴더는 만들지 않는다.

| 책임 | 위치 | 경계 |
| --- | --- | --- |
| 전투 수명·결과 확정·전투 id·다시 전투 | 추천: 기존 `Managers/MonsterManager.mlua` 확장(맵 @Component, 대결 쌍 소유자. `.map` 변경 없음). 별도 컴포넌트가 필요하면 `Managers/`에 만들고 MonsterManager와 같은 엔티티에 MapBuilder로 붙인다(map01.map 변경. 이유를 [WorkRecord](https://github.com/kkachi123/MapleWorldProject/blob/44f53e61ed80bf0515b3154982c3dca607dab750/Docs/ProjectSkill/Engineering/WorkRecords/BattleResultWorkRecord.md#개발-기록)에 적고 `[code]` 커밋에 포함) | 맵 단위 수명, ServerOnly. `@Logic`에 두지 않는다 |
| Level·EXP·정산 기록 | 새 `Player/PlayerLevelComponent.mlua`(이름 제안). 기존 플레이어 스크립트 컴포넌트가 붙은 플레이어 모델에 ModelBuilder로 추가(대상 모델은 coder가 `ModelBuilder.read`로 확인. `Global/` 기존 모델이면 제자리 수정만) | 서버만 값 변경, 표시용 값 `@Sync`. Level·EXP는 한 번에 바꾼다(중간 조합 노출 방지) |
| 표 로더 | KillExp: `Catalog/CombatRuleCatalog.mlua`(`GetMonsterStats` 확장). 레벨 표: 새 `Catalog/PlayerLevelCatalog.mlua`(`{대상}Catalog` 규칙, @Logic) | 기존 경고 1회·거부 정책 |
| DataSet | `DataSet/MonsterStatData.csv` 열 추가, 새 `DataSet/PlayerLevelData.userdataset`·`.csv` 짝. 새 `.userdataset`의 CoreVersion은 그때의 `Environment/config` 값(현재 26.11.0.0) | `.userdataset` EntryKey UUID 새로 생성 |
| 패배 표시 | 자동 부활 억제: 플레이어 쪽(`Player/PlayerHealthComponent.mlua` 등, 방법은 `.d.mlua`·msw-defaultplayer로 결정). 몬스터 Home 복귀·stand: `Monster/OrangeMushroom/OrangeMushroomAttack.mlua`·`Monster/MonsterAttackMotion.mlua`·`Monster/@StateControl/MonsterStateControl.mlua` 중 필요한 곳 | 기존 사망 우선·정지 중단 경로 유지 |
| 결과 팝업·토스트 | `UI/UIPopup.mlua`(정지 없이 여는 경로 추가), 필요하면 새 `UI/BattleResultController.mlua`(이름 제안). `ui/PopupGroup.ui`는 UIBuilder로만 읽고 고친다. `UI/UIToast.mlua`는 기존 `ShowMessage` 사용 | UI는 클라이언트 전용. 서버 → 클라이언트는 정산 기록 값만 전달 |
| 입력 차단 | `Player/@StateControl/PlayerStateControl.mlua`의 `SetInputBlocked(…, "result")` 같은 새 출처 | 정지(`CombatPause`) 시계를 결과 표시에 쓰지 않는다 |
| HP 표시 하한 | `UI/CombatHpBarController.mlua` | 표시만. HP 단일 적용 경계는 그대로 |

2단계 계약 유지: HP 단일 적용, 몬스터 쪽 피해 숫자 = HP 감소, 판정 0.20초·Pos2 조건, 슬로우·그로기, 정지 시계, die 1회 정지. 맵 엔티티 배치·위치는 바꾸지 않는다.

## 회차 나누기

| 회차 | 범위 | 시작 조건 | 상태 |
| --- | --- | --- | --- |
| 회차 1 — 전투 경계·승패·정산·결과 | R01~R09, R08a, R11, R12, R13 | 아래 [회차 1 coder 절차](#회차-1-coder-절차)의 시작 조건 | **완료** 2026-11-28(READY — 사용자 V11 수락, ee9cb9e) |
| 회차 2 — Level·EXP HUD·레벨업 연출 | R10, R11 중 레벨업 연출(Q9). 자세한 범위는 [회차 2 범위](#회차-2-범위-2026-11-28-planner) | ① 회차 1 사용자 V11 수락 — **충족**(2026-11-28). ② Q8·Q9·Q17·Q18 답 — **충족**(2026-11-28 사용자: Q8 (가), Q9 이펙트 (가)·소리 (가), Q17 (가), Q18 (가)). ③ 사용자 시작 지시 — **충족**(2026-11-28 "회차 2 시작"). ④ 회차 2 coder·tester 스크린샷 상한 사용자 확인 — **충족**(2026-11-28 coder 3·tester 3) | 구현 3dd0cb6 → tester PASS → reviewer WAITING → 사용자 V11 1~5 수락(2026-11-28). 배치 변경 요청으로 수정 회차 2-2를 더함 |
| 회차 2-2 — HUD 배치 수정(회차 2 안의 수정 회차) | R10 보완 ①②(EXP 노랑·Lv 글자), 새 R15 ①②(HP 막대 배치). [회차 2-2 범위](#회차-2-2-범위-2026-11-28-planner-사용자-확정) | ① 회차 2 V11 1~5 수락 — **충족**(2026-11-28). ② 사용자 요청 — **충족**(2026-11-28 "UI 배치 몇개만 바꿔줘"). ③ Q19~Q24 답과 스크린샷 상한 사용자 확인 — **충족**(2026-11-28 사용자: Q19~Q24 모두 (가), Q22 `#F7DA6F`, Q23 lvIcon 라벨 + 외곽선 숫자, 스크린샷 coder 2·tester 3) | 구현 487b5e7 → tester V18~V21 PASS → reviewer WAITING → 사용자 V11(2-2) 1~5 수락(2026-11-28). 추가 요청 2가지로 수정 회차 2-3을 더함 |
| 회차 2-3 — Lv 라벨 크게·몬스터 초상(회차 2 안의 수정 회차) | R10 보완 ③(Lv 라벨 크기), R15 보완 ③(초상)·④(이름·초상 출처). [회차 2-3 범위](#회차-2-3-범위-2026-11-28-planner-사용자-확정) | ① 회차 2-2 V11 수락 — **충족**(2026-11-28). ② 사용자 요청 — **충족**(2026-11-28 "lv라벨 이미지 크기를 늘려봐 … 작은 정사각형으로 프로필 사진 정도"). ③ Q25~Q28 답과 스크린샷 상한 사용자 확인 — **충족**(2026-11-28 사용자: Q25~Q28 모두 (가), 스크린샷 coder 1·tester 1) | **완료** 2026-11-29. 구현 a592baf → tester PASS → reviewer WAITING → 사용자 V11(2-3) 1~4·Lv 라벨 수락, 초상 틀만 수정 2-3a(fff90a2)·2-3b(778871c, 각 tester PASS·reviewer WAITING) → 사용자 V11(2-3b) "모두 괜찮음". 회차 2 전체 종료 |

각 회차: coder → 메인 `[BattleResult][code]` 로컬 커밋 → 같은 버전 tester → reviewer → 사용자 V11.

## 회차 2 범위 (2026-11-28 planner)

2026-11-28 사용자 "회차 2 시작" 뒤 planner가 범위를 확인했다. 기준은 23daab0(작업 트리 깨끗)의 소스를 읽은 것이다. **2026-11-28 사용자 선택 확정:** Q8 (가) simplefantasy `Slider_HP_01`, Q9 이펙트 (가) `LevelUp_Fast`·소리 (가) `AchievmentComplete`, Q17 (가) 정산 순간, Q18 (가) "Lv.N"·"EXP a / b"·MAX·바로 바뀜, 레벨업 RUID는 `PlayerActionFxData` `levelup` 행, 스크린샷 coder 3·tester 3. 규칙·수치는 바꾸지 않는다.

### 현재 처리 (23daab0 소스 읽기)

- 값: `Player/PlayerLevelComponent`가 `@Sync` `Level`·`Exp`·`RequiredExp`(최고 레벨이면 0)를 가진다. 서버의 `Settle`이 셋을 한 번에 바꾼다.
- 시점: `MonsterManager.EndBattle`이 **승리 확정 순간**(머쉬맘 HP 0, die 재생 전)에 `Settle`을 부른다. 결과 팝업은 die가 끝 프레임에서 멈춘 뒤 `ShowResult` → `ShowBattleResult`로 열린다. 그래서 `@Sync` 값은 die 재생 중에 이미 바뀌고, 팝업은 그보다 늦게 열린다.
- 레벨업 표시: 팝업이 열린 직후 `UIToast.ShowMessage("레벨 업! Lv.N")` 1회뿐이다(약 2초). 이펙트·소리는 없다.
- 결과 팝업: `ui/PopupGroup.ui`의 `PopupBack`이 화면 전체를 검은색 60%로 덮는다. 그 아래 월드 이펙트는 어둡게 보인다.
- HUD: `ui/CombatScreen.ui`. 좌상단·우상단 HP 바(`UI/CombatHpBarController`, @Logic, 채움 너비를 비율로 바꿈, 회색 막대+흰 숫자 20), 위쪽 가운데 BattleSignals, 아래쪽 가운데 십자 버튼(BtnAttack·BtnGuard·BtnBack·BtnForward, simplefantasy 테마 버튼). 버튼 아래 끝은 화면 아래에서 110 UI px이며, 그 아래는 비어 있다. Level·EXP 표시는 없다.
- `ui/DefaultGroup.ui`의 UIChat이 켜져 있다(위치는 coder가 UIBuilder로 확인).
- 효과 데이터: `DataSet/PlayerActionFxData.csv`(`id,EffectClip,EffectSound`)에 `guard` 행 하나. `PlayerGuardComponent`가 `_CombatRuleCatalog:GetPlayerActionFx`로 읽어 `_EffectService:PlayEffect`와 소리를 재생한다.

### 요구 (회차 2)

| ID | 요구 | 출처 |
| --- | --- | --- |
| R10 | **Level·EXP HUD.** `ui/CombatScreen.ui` 화면 맨 아래, 십자 버튼 아래 빈 띠에 Level과 EXP 막대·숫자를 둔다. 값은 로컬 플레이어 `PlayerLevelComponent`의 `@Sync` 값만 읽는다(클라이언트 전용, 서버 값을 바꾸지 않음). Play 시작은 Lv1·EXP 0. 전투 중에는 정산 전 값을 유지하고, 정산 뒤 새 값을 보인다(바뀌는 시점은 Q17). 최고 레벨(`RequiredExp` = 0)이면 막대를 가득 채우고 숫자 대신 "MAX"를 보인다(제안, Q18). 모양·에셋은 Q8, 숫자 모양은 Q18. "다시 전투" 뒤에도 값을 유지한다 | GameDesign §7.4, R09 |
| R11(회차 2 부분) | **레벨업 연출.** 정산에서 레벨이 오르면 플레이어에게 레벨업 이펙트와 소리를 정산 1회당 한 번 재생한다. 한 번에 여러 레벨이 올라도 한 번이다(제안). 레벨이 오르지 않은 승리·패배·팝업 다시 열기·다시 전투에서는 재생하지 않는다. 기존 레벨업 토스트(문구)는 그대로 둔다. 에셋은 Q9, 시점은 Q17. Q9 "문구만"을 고르면 이 요구는 하지 않는다 | Q7, Q9 |

- 데이터(제안): 이펙트·소리 RUID는 코드에 넣지 않고 `PlayerActionFxData.csv`에 `levelup` 행을 더한다(기존 열 그대로, 새 열 없음). 사용자가 CSV만 고쳐 바꿀 수 있다. 이 행은 데이터이며 규칙 변경이 아니다.

### 제외 (회차 2)

- 결과 팝업·토스트 배치 다시 보기, Run 결과 화면의 획득 내역(4단계, [BattleResult-T06](#추적)).
- 전체 아트 스타일, HP 바·BattleSignals의 테마 교체, EXP 채움 애니메이션(tween), 획득 EXP 떠오르는 숫자(7단계 다듬기).
- 레벨에 따른 능력치·스킬 포인트, 영구 저장(5단계).
- 새 캐릭터 애니메이션(플레이어 ActionSheet 변경 없음). 레벨업 이펙트는 플레이어 위에 따로 재생하는 효과이며 아바타 동작을 바꾸지 않는다.
- 모바일·실기기 안전 영역 화면 확인, 다중 접속(NOT_RUN 예정).

### T06 중 이번 회차가 맡는 HUD 구조 기준

[BattleResult-T06](#추적)의 "HUD 테마" 몫이다. 이번 회차는 아래 기준을 **Level·EXP 띠에만** 적용한다. 기존 HP 바·버튼·BattleSignals는 바꾸지 않는다.

1. **한 화면 한 테마.** `CombatScreen.ui`의 테마 부품은 Q8에서 고른 한 테마만 쓴다. 지금 버튼이 simplefantasy이므로, 다른 테마(casualrpg·cutecasual)를 고르면 같은 화면에 두 테마가 섞인다(msw-ui-kit 규칙 위반). 그때는 버튼 테마도 함께 바꾸는지 사용자에게 다시 묻는다(이번 범위 밖). 직접 만든 단색 막대(Q8 (라))는 테마 부품이 아니므로 섞임이 아니다.
2. **기준점.** 화면 아래 가로 늘이기 기준점(bottom stretch)에 둔다. 위치는 `anchoredPosition`과 크기로만 정한다. 십자 버튼(아래 끝 110 UI px)과 겹치지 않고, UIChat과도 겹치지 않는다. 겹침을 피할 수 없으면 coder가 멈추고 배치를 묻는다.
3. **안전 영역.** msw-ui-system `ui-fundamentals.md` §9 기준을 따른다. 모바일 화면 확인은 NOT_RUN으로 남긴다.
4. **부품 색·글자.** 테마 부품에는 색을 명시한다(`#FFFFFF` 또는 테마 문서의 `color:` 값). 글자 색·외곽선은 테마 문서의 그 부품 짝을 그대로 쓴다(외곽선이 있으면 함께). 임의 색을 만들지 않는다.
5. **막대 채움.** 채움 이미지의 너비를 비율로 바꾼다(HP 바와 같은 방식, Sliced). 테마 기록에 `(Filled)`로 적힌 부품도 Filled로 쓰지 않는다. 늘어나 보이면 Tiled로 바꾼다.
6. **트리.** Level·EXP 띠는 부모 하나 아래에 배경·채움·글자를 둔다(같이 움직이고 켜고 끔). `.ui`는 UIBuilder로만 읽고 고치며, 컨트롤러 바인딩은 빌더의 바인딩 주입을 쓴다.

### Q8 후보 — Level·EXP 막대 모양

UI-kit 부품은 리소스 검색 색인에 없어 썸네일이 없다(일괄 조회 8/8 없음). coder가 만든 뒤 스크린샷으로 처음 본다. 크기는 테마 기록의 원래 크기이며, 띠 너비에 맞춰 Sliced로 늘린다.

| 안 | 테마·부품 | 배경 | 채움 | 글자 | 지금 HUD와 어울림 |
| --- | --- | --- | --- | --- | --- |
| **(가) 추천** | simplefantasy(MapleSlash) `Slider_HP_01` | `43cdc2e197284fb0bf38df527fc2b07b` 408×32 | `abb4776c564b4afea134319bb2dd65f2` 392×16(원래 빨강 계열, 너비 조절로 사용) | 값 `#FFFFFF`@24 | 지금 버튼과 같은 테마라 한 화면 한 테마를 지킨다. 같은 테마의 `Slider_01`(뒤판 `657b7cfd04194c96a535284c8a31a82e` 408×32, 빛 `3760ac1482da4dba8aaffb1d77561e5e` 412×36, 막대 뒤 `b40fb4e695224780b6cdb59e46e42ace` 392×16, 레벨 글자 `#FFFFFF`@24)를 대신 써도 된다 |
| (가2) | simplefantasy 샘플의 EXP 방식(AdventureEntrance) | 색 입힘 마스크 `cea88f94d3dd499dad1d8664cbcef81f` 65×65, 색 `#A6A5A2` | 같은 RUID, 색 `#5ED872`(초록) | EXP `#58B024`@20 굵게 | 같은 테마. 초록 EXP 막대라 메이플 EXP 느낌에 더 가깝다. 단순한 마스크라 테마 장식은 적다 |
| (나) | casualrpg(MapleSoulHero) `EXP_Bar_1` | `74bb4691124d4b2fb3888ac4ff0fb73c` 534×38 | `b19f49260f144e00b185f2ee43b7821a` 1084×36 | Lv `#ECEDED`@24 굵게+외곽선 `#000000`+테두리 `#000000`/72%, 숫자 `#FFFFFF`@20 | 원래 게임 HUD의 실제 EXP 막대라 모양은 가장 알맞다. 그러나 simplefantasy 버튼과 한 화면에 섞인다(기준 1) |
| (다) | cutecasual(ChuChuBurger) | `Slider_Green_Frame` `bad929e2e53e44b88e741e92723590b8` 44×32 | `Gauge_Green_Bar` `0078192ecde6496ea86f6980f69961a3` 44×32 | `#FFFFFF`@26+외곽선 `#698E10` | 둥글고 귀여운 모양이라 메이플식 전투 HUD와 덜 맞고, 테마도 섞인다 |
| (라) 임시 | 직접 만든 막대+숫자(HP 바와 같은 방식) | `2860136c06ab075439721c027de365af` Sliced 어두운 반투명 | `f0911af597259044aa624a11332c0595` Sliced, 초록·노랑 단색 | `#FFFFFF`@20 | 지금 HP 바와 똑같아 가장 잘 어울리고 위험이 적다. 아트는 UI 아트 스타일을 정할 때(7단계) 바꾼다 |

- 배치 제안(모든 안 공통): 화면 아래 0~110 UI px 사이의 가로 띠. 왼쪽에 "Lv.N", 가운데 막대, 막대 위나 오른쪽에 EXP 숫자. 정확한 위치·크기는 기준 2·5 안에서 coder가 정하고 스크린샷으로 보인다.
- 참고: simplefantasy 샘플 HUD_Adventure는 화면 가로 전체 1920×15의 얇은 EXP 막대와 `#C8FFC8`@22 굵게 비율 글자, `#FFFFFF`@25·35 굵게 레벨 글자를 쓴다. 그 막대 효과 이미지는 샘플 전용(kind S)이라 쓰지 않는다.

### Q9 후보 — 레벨업 이펙트·소리

리소스 묶음(resource_pack)을 먼저 찾았으나 레벨업 묶음은 없었다(스킬·몬스터 묶음만 나옴). 그래서 animationclip·소리를 찾았다. 썸네일 주소는 `https://mod-resource-search-images.dn.nexoncdn.co.kr/maplestory_world/<RUID>.gif`이다. 메이플 원래 `basiceff.img/LevelUp`과 `sound/game.img/LevelUp`은 색인에서 찾지 못했다.

이펙트(animationclip):

| 안 | RUID | 경로·모양 | 크기·프레임 |
| --- | --- | --- | --- |
| **(가) 추천** | `d92f2ec742d94285af771d33086773d3` | `effect/basiceff.img/LevelUp_Fast`. 메이플 레벨업 빛기둥(단풍잎)의 빠른 판. 아래쪽 기준점이라 플레이어 발밑에 두면 된다 | 596×649, 20프레임 |
| (나) | `58a7d48901d64cc8a4a5d7c2a6c1174c` | `basiceff.img/flagStar`. 금색 별 터짐. simplefantasy 계정 레벨업 샘플의 효과와 같은 RUID | 156×165, 15프레임 |
| (다) | `7d1146acc8ce47958fa6065fb5db559d` | `ui/uiwindowevent.img` 훈련 이벤트의 상승 효과. 작은 금색 고리 | 114×112, 8프레임 |

소리(effect = 소리, 썸네일 없음):

| 안 | RUID | 경로·설명 | 길이 |
| --- | --- | --- | --- |
| **(가) 추천** | `dbb38b4f04044499906bd7a2ca9c4d7c` | `sound/achievementeff.img/AchievmentComplete`. 레벨 업·성공을 알리는 밝은 알림음 | 2.38초 |
| (나) | `27d1c68e69384b19b7fa24783ab315f8` | `sound/reactor.img/200004/2/Hit`. 색인 설명은 레벨이 올랐을 때의 밝은 효과음 | 0.58초 |
| (다) | `bea2f964baed492eb25d24317c30844b` | `sound/soundeff.img/MagicOrb/hit2`. 올라가는 음의 알림 | 1.91초 |

- (라) **문구만**: 이펙트·소리 없이 지금 토스트만 둔다. 그러면 회차 2는 R10만 한다.
- 이펙트와 소리는 따로 고를 수 있다(예: 이펙트 (가)·소리 (나)).
- 소리는 planner가 직접 들어 보지 못했다. 이펙트도 썸네일만 봤고 게임 안 크기는 coder 스크린샷에서 처음 본다.

### 기존 연출 세팅 (애니메이션 규칙, 23daab0)

| 대상 | 세팅 | 출처 |
| --- | --- | --- |
| 플레이어 동작 | GUARD→alert, ATTACK→attack, MOVE→walk, DEAD는 엔진 기본(흰 유령처럼 서 있는 모습, 2026-11-28 수락) | `PlayerStateControl` ActionSheet |
| 플레이어 기본 공격 | 스킬 이펙트 `5308ef85369c4f31843d6e8cde4b1012`(14프레임, 10타) | `AttackSkillData` `player.basic` |
| 플레이어 가드 | 이펙트 `318a46627eca4ae5b9c5d1fb16244e3c`, 소리 `605da1fc42f34ef4a1468387004a6223` | `PlayerActionFxData` `guard` |
| 플레이어 점프·사망 소리 | 엔진 기본 점프음 `a49c4b39…`, 사망음 `8727e134756141c58bf2f525a1598eee`(레벨업 소리 속성은 없음) | `MaplePreferencesLogic` 기본값 |
| 머쉬맘 동작 | Mushmom 묶음 클립(stand·jump·attack1·skill1·die 등, 목록은 [AssetList](../AssetList.md)). 패배 때 Home으로 jump 뒤 stand, 사망 die 1회 정지 | 2단계·회차 1 |
| 머쉬맘 공격 효과 | 좌·우 패링 = attack1 + 효과 `f135fc39…`(0.7배), 아무 방향·특수 = jump + `a49c4b39…`, 가드 = skill1 + `5da7bb48…` + 효과 `05113e9d…`(0.7배). 예고 프레임·먼지 프레임 구간 재생 | `MonsterAttackPatternData`, `MonsterAttackMotion` |
| 머쉬맘 소리 | `mushmom` 행 `c611ae50…`·`7c8e5f1e…`·`d48ec1cc…` | `MonsterSoundData` |
| 반격·그로기 | 패링 성공 `SparkRadialExplosion`(1.5배), 그로기 `StarVortex`(머리 위, 0.5배) | `MonsterStunComponent` 기본 입자 |
| UI | 결과 팝업(PopupGroup 패널 `499c70ea…`·버튼 `83b7e4bf…`, 검은 60% 덮개), 토스트(`7d614552ba7843049bb48ebd4509fb8f` 반투명, 흰 글자 27). 버튼 소리 없음(GameDesign) | `ui/PopupGroup.ui`·`ui/ToastGroup.ui` |

레벨업 이펙트·소리는 지금 하나도 연결되어 있지 않다. Q9에서 고른 것만 새로 연결한다.

### 예정 처리 (회차 2)

| 책임 | 위치 | 경계 |
| --- | --- | --- |
| Level·EXP 띠 | `ui/CombatScreen.ui`(UIBuilder로 루트 아래 새 부모 하나와 자식 추가. 기존 엔티티는 바꾸지 않음) | 위 T06 기준 1~6 |
| HUD 컨트롤러 | 새 `UI/LevelExpHudController.mlua`(이름 제안, `CombatHpBarController`처럼 @Logic·클라이언트). 로컬 플레이어의 `PlayerLevelComponent` 값으로 Level 글자·EXP 숫자·채움 너비를 바꾼다. `CombatHpBarController`를 넓히지 않고 나눈 이유: HP와 수명·값 출처가 달라 한 파일 한 책임을 지킨다 | 읽기만. `RequiredExp` = 0이면 나눗셈하지 않고 MAX. 비율은 0~1로 자른다 |
| 레벨업 연출 시점 | Q17 (가)면 `PlayerLevelComponent.Settle`이 레벨 상승을 알 때, (나)면 `ShowBattleResult`의 토스트 옆. 재생 방식은 기존 가드 효과(`_CombatRuleCatalog:GetPlayerActionFx` → `_EffectService:PlayEffect` → 소리)를 따른다. 붙여 재생할지(플레이어를 따라감)는 coder가 `.d.mlua`로 정해 [WorkRecord](https://github.com/kkachi123/MapleWorldProject/blob/44f53e61ed80bf0515b3154982c3dca607dab750/Docs/ProjectSkill/Engineering/WorkRecords/BattleResultWorkRecord.md#회차-2-개발-2026-11-28-coder)에 적는다 | 정산 1회당 1회. 정산 기록·EXP 계산은 바꾸지 않는다 |
| 데이터 | `DataSet/PlayerActionFxData.csv`에 `levelup` 행(Q9 결과). `.userdataset`은 Maker가 다시 저장하면 `[code]`에 넣는다 | 새 열 없음 |
| 에셋 기록 | `Docs/ProjectSkill/Engineering/AssetList.md`에 고른 부품·이펙트·소리 행 추가(coder, 사용자 선택 뒤) | 고르지 않은 후보는 적지 않는다 |
| 파일 구조 | 새 컨트롤러는 [FileStructure §4](../FileStructure.md) `UI/` 규칙. 새 `.ui` 파일은 만들지 않는다 | 새 폴더 없음 |

### 위험·주의 (회차 2)

- **팝업 덮개:** 레벨업 이펙트를 팝업이 열릴 때 재생하면 검은 60% 덮개 아래라 어둡게 보인다. 그래서 Q17 추천은 정산 순간(die 재생 중)이다.
- **@Sync 도착 순서:** `Level`·`Exp`·`RequiredExp`가 따로 도착하면 한 프레임 동안 맞지 않는 조합(예: 새 Level에 이전 RequiredExp)이 보일 수 있다. 컨트롤러는 셋 중 하나가 바뀔 때마다 셋을 함께 다시 읽고 비율을 0~1로 자른다. tester는 비율이 1을 넘거나 음수인 표시가 없는지 본다.
- **테마 섞임·부품 크기:** (나)·(다)는 버튼과 테마가 섞인다. 테마 부품 원래 크기가 띠와 달라 Sliced로 늘리면 가운데 무늬가 늘어날 수 있다. 썸네일이 없어 coder 스크린샷이 첫 확인이다.
- **UIChat 겹침:** 채팅 위치를 아직 보지 않았다. 겹치면 멈추고 묻는다(기준 2).
- **최고 레벨:** `RequiredExp` = 0에서 나눗셈 오류가 나지 않게 한다. Lv5에서 승리하면 grantedExp 0이라 레벨업 연출이 없다.
- **다시 전투:** 이전 레벨업 이펙트가 남거나 다시 재생되지 않는지, HUD 값이 유지되는지 본다.
- **움직이는 플레이어:** 플레이어가 die 중 움직일 수 있다. 붙여 재생하지 않으면 이펙트가 제자리에 남는다(coder가 정해 적음).
- **MSW 공통:** 새 `.mlua`는 Refresh로 `.codeblock`이 생겨야 등록된다. `.ui`는 빌더 전용이며 UI 컴포넌트는 서버에서 nil이다. Play 중 편집·refresh 금지.

### 확인 기준 (회차 2)

AI 확인(tester, 같은 버전). 회차 1 V01~V11a 번호에 이어 쓴다.

| ID | 조건·방법 | 기대 결과 |
| --- | --- | --- |
| V12 HUD 처음 값 | Play 시작 뒤 HUD 글자·채움 너비 프로브 | Lv1, EXP 0 / 100, 채움 0 |
| V13 정산 반영 | 자연 공격으로 승리. 치명타 직전·정산 직후·팝업 열림 때 HUD 값 기록. 패배 전투도 1회 | 치명타 직전까지 HUD 불변. 정산 뒤 HUD = 정산 기록 `levelAfter`·`expAfter`(첫 승리 Lv2, EXP 20 / 150). 바뀌는 시점은 Q17 결과대로. 패배는 불변 |
| V14 레벨업 연출 1회 | 레벨업 승리, 레벨업 없는 승리(두 번째), 패배, 팝업 다시 열기, 다시 전투, 프로브로 한 번에 2레벨 상승 | `[VRF]` 레벨업 연출 로그가 레벨업 정산마다 정확히 1회. 나머지 경우 0회. 토스트는 회차 1과 같다 |
| V15 최고 레벨 | 프로브로 Lv4 경계에 두고 승리 → Lv5, 이어서 한 번 더 승리 | Lv5에서 "MAX"(Q18)·채움 가득, 오류 로그 0. Lv5 승리는 연출 0 |
| V16 배치·테마 | UIBuilder로 띠·버튼·UIChat 사각형을 읽어 겹침 계산, `ui_lint` 결과, 스크린샷 | 겹침 0, lint 오류 0, 한 화면 한 테마(Q8 결과), 글자 짝이 테마 문서와 같음 |
| V17 회귀 | 회차 1 V01·V05·V06 핵심, V10 핵심(피해 일치·×2.2·die 1회), 결과 팝업 중 입력 차단 | 회차 1과 같다 |
| V11a 빌드·로그 | refresh 뒤 `maker_build_logs`, Play 중 `maker_console_logs` | 빌드 오류 0, 런타임 Error 0 |

사용자 직접 확인(V11, PC Maker, 회차 2). 모두 게임 안 실제 경로가 있다. **결과: 2026-11-28 사용자 "모두 괜찮은데 UI 배치 몇개만 바꿔줘"로 1~5 수락**(이펙트 크기·소리 포함 이상 없음, 이펙트 배율 1 유지). 배치 변경 4가지는 [회차 2-2](#회차-2-2-범위-2026-11-28-planner-사용자-확정)로 처리한다.

1. Play를 시작하면 화면 아래에 Lv1, EXP 0 / 100이 보이고 십자 버튼·채팅과 겹치지 않는다.
2. 머쉬맘을 때리는 동안 HUD는 그대로다. 마지막 타로 HP가 0이 되는 순간 HUD가 Lv2, EXP 20 / 150으로 바뀌고, 같은 순간 플레이어 위에 레벨업 빛기둥과 알림음이 나온다(Q9 결과). 약 1초 뒤 결과 팝업이 검은 덮개와 함께 열려 이펙트가 어두워지므로, 이펙트 밝기·크기는 처치 직후 1초 안에 본다. 결과 팝업과 토스트는 회차 1과 같다(2026-11-28 tester·reviewer 제안으로 문구 보완).
3. "다시 전투"로 두 번째 승리를 하면 Lv2, EXP 140 / 150이 되고 레벨업 연출은 없다. 세 번째 승리에 Lv3, EXP 110 / 200과 레벨업 연출이 나온다.
4. 일부러 져 보면 HUD 값이 바뀌지 않고 연출도 없다.
5. HUD 모양과 위치, 이펙트 크기·소리에 이상이 없다.

최고 레벨 "MAX"는 실제 경로가 있으나(여섯 번째 승리에 Lv5) 길어서 필수 항목에서 뺀다. 원하면 직접 해 본다. **NOT_RUN 예정:** 모바일·실기기 안전 영역과 터치, 다중 접속.

### 회차 2 스크린샷 상한 (제안)

화면 표시 확인이 필요한 항목만 찍는다(CombatCore-FU-18). 그 밖은 로그·프로브로 본다. 사용자 확인 전 제안이다.

- coder: 최대 3장. HUD 처음 값(전투 중), 처치 직후 HUD 변경과 레벨업 연출, 최고 레벨 MAX(프로브).
- tester: (가) **추천** 최대 3장 — 회차 2 항목만(HUD 정산 전, 정산 뒤와 레벨업 연출, MAX). 회차 1 화면은 사용자 V11로 수락했으므로 회귀는 로그·프로브로 본다. (나) 최대 7장 — 회차 1의 5장에 HUD 정산 전·후 2장을 더한다(회차 1 Plan의 이전 제안).
- Q9 "문구만"이면 레벨업 연출 장면 대신 정산 뒤 HUD만 찍는다(장 수는 같다).

### 회차 2 coder 절차 (사용자 선택 뒤)

1. **시작 조건:** 위 회차 나누기의 ②·④ 충족을 메인이 확인. 기준 버전은 회차 2 범위가 들어간 커밋. Maker 편집 모드, map01·`TileMapMode` 0 확인, 다른 담당이 Maker를 쓰지 않음.
2. **스킬·참조 로드:** msw-ui-system + `component-api.md`·`runtime-patterns.md`·`ui-fundamentals.md`, builder-protocol core + ui §3, msw-ui-kit + 고른 테마 문서(Q8 (라)면 제외), msw-scripting + `verify-checklist.md`, msw-sprite-ruid, msw-general `dataset.md`.
3. **읽기:** UIBuilder로 `CombatScreen.ui`·`DefaultGroup.ui`(UIChat 사각형). 겹침 없는 띠 위치를 계산한다. 겹침을 피할 수 없으면 멈춘다.
4. **데이터:** Q9 결과로 `PlayerActionFxData.csv`에 `levelup` 행 → Refresh → `maker_build_logs`.
5. **UI:** Level·EXP 띠를 UIBuilder로 만들고 컨트롤러 바인딩 주입.
6. **컨트롤러·연출:** HUD 갱신, 레벨업 연출 1회(Q17 시점). `[VRF]` 로그: HUD 값 변경, 레벨업 연출(battleId·levelBefore→levelAfter).
7. **기본 검증:** V12~V15·V11a를 한 Play 주기에서 최소 1회씩, V17 핵심. 스크린샷은 상한 안에서만.
8. **인계:** Stop → 편집 모드 확인, [WorkRecord 개발 절(회차 2)](https://github.com/kkachi123/MapleWorldProject/blob/44f53e61ed80bf0515b3154982c3dca607dab750/Docs/ProjectSkill/Engineering/WorkRecords/BattleResultWorkRecord.md#회차-2-개발-2026-11-28-coder), AssetList 행, 이 Plan 회차 2 상태를 "구현 후 확인 대기"로. commit은 하지 않는다(메인).

중단 조건: UIChat·버튼과 겹침을 피할 수 없음, 고른 테마 부품이 띠에서 깨져 보임(사용자에게 다른 안을 묻는다), 결과 팝업·정산 경로를 바꿔야 함, V17 회귀 실패를 두 번 고쳐도 남음, 환경 오류(`WAITING_ENV`).

### 회차 2 결과 (2026-11-28, 사용자 V11)

- 흐름: coder → 메인 `[code]` 3dd0cb6(트리 802df669, 로컬) → 같은 버전 tester(V12~V17 PASS, 결함 0) → reviewer **WAITING**(제품 결함 0) → 사용자 V11 "모두 괜찮은데 UI 배치 몇개만 바꿔줘".
- 수락: V11 1~5. 레벨업 이펙트 크기(배율 1)와 소리는 그대로 둔다. reviewer의 사용자 판단 2건 중 이펙트 크기는 "그대로", 막대 색은 아래 요청 1번(노랑)으로 답이 왔다.
- 새 요청 4가지(원문 요지): EXP 막대 색은 노랑, 플레이어 체력바는 좌하단, 몬스터 체력바는 상단 가운데에 크게(보스 HP 배치처럼), Lv 글자도 잘 보이게(MSW 리소스의 레벨 이미지를 찾아볼 것). 처리는 [회차 2-2](#회차-2-2-범위-2026-11-28-planner-사용자-확정)다. 회차 2는 2-2가 끝난 뒤 함께 닫는다.

## 회차 2-2 범위 (2026-11-28 planner, 사용자 확정)

**2026-11-28 사용자 선택 확정:** Q19 (가) 지금 막대를 위 가운데 900×48로 키움, Q20 (가) 막대 안 왼쪽 "머쉬맘", Q21 (가) 결과 표시 때 겹침은 4단계 T06에서, Q22 (가) `#F7DA6F`(채움은 `Slider_06` 마스크 `a40db267d5044076954c1ffa2f4ca862`), Q23 (가) lvIcon `176b2949864c4c609b6d31a2924845b1` 2배 + 외곽선 숫자 글자, Q24 (가) GameDesign §7.4 HP 위치 반영, 스크린샷 coder 2·tester 3(가). 규칙·수치는 바꾸지 않는다.

회차 2 안의 수정 회차다. 3dd0cb6 소스와 `.ui`(UIBuilder로 읽음), msw-ui-kit simplefantasy 문서·RUID 표, msw-search 결과로 범위를 정했다. **아래 Q19~Q24와 스크린샷 상한을 사용자가 고르기 전에는 구현 승인이 아니다.** HP·EXP 값, 피해·정산 규칙, 레벨업 연출은 바꾸지 않는다.

### 현재 HP 막대 구현 (3dd0cb6)

- 두 HP 막대 모두 **화면 UI**다. `ui/CombatScreen.ui`의 `PlayerHpBar`·`MonsterHpBar` 엔티티이고, `UI/CombatHpBarController.mlua`(@Logic, 클라이언트)가 그린다. 몬스터 머리 위 월드 HP 표시는 없다(스크립트·모델에 게이지 부품 없음). 그래서 "머리 위 표시를 없앨지"라는 결정은 생기지 않는다. 몬스터 막대는 옮기기만 한다.
- 컨트롤러는 엔티티 id(UUID 기본값)로 묶여 있다: 플레이어 `Fill`·`Label`, 몬스터 `Fill`·`Label`, MonsterManager 엔티티. 채움 최대 너비는 속성 `playerFullWidth` = 352, `monsterFullWidth` = 352다. 채움 색은 HP 비율로 바뀐다(50% 초과 초록, 20% 초과 노랑, 그 아래 빨강). 글자는 "현재 / 최대"이며 0 아래로 보이지 않는다(R13).
- 모양: 둘 다 직접 만든 막대(배경 `2860136c06ab075439721c027de365af` 어두운 반투명 Sliced, 채움 `f0911af597259044aa624a11332c0595` Sliced), 글자 #FFFFFF@20. 테마 부품이 아니다.

화면 배치(1920×1080, UIBuilder 사각형. "위에서"는 화면 위 끝부터, "아래에서"는 화면 아래 끝부터의 UI px):

| 요소 | 파일 | 기준점 | 가로 x | 세로 |
| --- | --- | --- | --- | --- |
| 플레이어 HP | CombatScreen | 왼쪽 위 | 40~400 | 위에서 200~244 (360×44) |
| 몬스터 HP | CombatScreen | 오른쪽 위 | 1520~1880 | 위에서 200~244 (360×44) |
| BattleSignals(판정·상태 문구 4줄) | CombatScreen | 위 가운데 | 510~1410 | 위에서 100~280 |
| Level·EXP 띠 | CombatScreen | 아래 가운데 | 615~1305 | 아래에서 36~76 |
| 십자 버튼 | CombatScreen | 아래 가운데 | 720~1200 | 아래에서 110~410 |
| UIChat | DefaultGroup | 왼쪽 위 | 20~718 | 위에서 32~471 |
| 레벨업 토스트 | ToastGroup | 위 가운데 | 853~1067 | 위에서 24~104 (팝업이 열릴 때 약 2초) |
| 결과 팝업 패널 | PopupGroup | 가운데, 230 위로 | 470~1451 | 위에서 56~564 (화면 전체 검은 60% 덮개 위) |
| 모바일 전용 조이스틱·점프·공격 | DefaultGroup | 왼쪽 아래·오른쪽 아래 | 210~410 / 1426~1630 / 1643~1847 | 아래에서 130~330 / 92~296 / 230~434 |
| PC 시스템 UI 예약 구역 | 엔진 | 왼쪽 위·오른쪽 위 | 0~260 / 1700~1920 | 위에서 0~170 / 0~130 (msw-ui-system `ui-fundamentals` §9.3) |

- 전투 중 정지 버튼은 없다(Q12 (가)). 위 가운데는 시스템 UI가 없는 안전한 곳이다(§9.3).
- EXP 막대 채움 `abb4776c564b4afea134319bb2dd65f2`(Slider_HP_01 `Img_Bar`)는 색 입힘 마스크가 아니라 빨강 그림이다(테마 기록 `color:#FF0000`). 그래서 색 값만 노랑으로 바꾸면 노랑이 되지 않는다(색을 곱하므로 붉거나 어둡게 남는다).
- `Level` 글자는 "Lv.N" #FFFFFF@24, `Value`는 "EXP a / b" #FFFFFF@24이며 둘 다 외곽선이 없다(테마 짝 그대로).

### 요구 (회차 2-2)

| ID | 요구 |
| --- | --- |
| R10 보완 ① | **EXP 막대 노랑.** 채움 그림을 같은 테마(simplefantasy)의 색 입힘 마스크로 바꾸고 노랑 색(Q22)을 준다. 배경 `43cdc2e1…`, 크기, 채움 너비 계산은 그대로다 |
| R10 보완 ② | **Lv·EXP 글자 잘 보이게.** Lv 표시는 Q23 방식으로 바꾼다. 노랑 채움 위의 흰 EXP 숫자는 대비가 낮으므로 테마 외곽선 짝 `#FFFFFF@24B+o#2D2D2D`(굵게, simplefantasy에서 가장 많이 쓴 외곽선 #2D2D2D, 두께 0.2)로 바꾼다. "MAX" 글자도 같다 |
| R15 ① | **플레이어 HP 왼쪽 아래.** 기준점 왼쪽 아래, 크기 360×44 그대로, x 40~400·아래에서 32~76(Level·EXP 띠와 같은 높이 줄). 채움 최대 352 그대로 |
| R15 ② | **몬스터 HP 위 가운데 보스형.** 기준점 위 가운데, 900×48, x 510~1410·위에서 24~72. 채움 892×40(안쪽 4 px), 숫자 글자 가운데 #FFFFFF@26B+o#2D2D2D(제안). `monsterFullWidth` = 892. 이름 표시는 Q20, 모양은 Q19 |

### 좌표 근거 (겹침 계산)

- **몬스터 HP(위 24~72, x 510~1410):** BattleSignals 위 끝(위에서 100)과 28 px 떨어진다. 폭을 BattleSignals와 같은 900으로 맞췄다. PC 예약 구역(x 260 안쪽·1700 바깥)과 겹치지 않는다. UIChat(x 718까지, 위에서 32~471)과는 x 510~718 구간이 겹친다 — 지금 플레이어 HP 막대도 UIChat 구역(x 40~400, 위에서 200~244) 안에 있었고 회차 1·2 V11에서 문제로 보고되지 않았다. 채팅 창을 열었을 때 가리는지는 V11에서 본다(아래 위험).
- **레벨업 토스트(위 24~104, x 853~1067):** 몬스터 HP 막대 가운데와 겹친다. 토스트는 승리 뒤 결과 팝업이 열릴 때 약 2초만 뜨고 그때 몬스터 HP는 0이다. Q21.
- **결과 팝업 패널(위에서 56부터):** 막대 아래쪽 16 px을 덮지만 팝업은 화면 전체 덮개와 함께 뜨는 모달이라 표시만 겹친다. Q21에 함께 묻는다.
- **플레이어 HP(아래 32~76, x 40~400):** Level·EXP 띠 왼쪽 끝 615와 215 px, 십자 버튼 왼쪽 끝 720과 320 px 떨어진다. 모바일 조이스틱 아래 끝(아래에서 130)과 54 px 떨어진다. 아래쪽에는 PC 예약 구역이 없다. 모바일 안전 영역 화면 확인은 NOT_RUN이다.
- **비워지는 자리:** 왼쪽 위·오른쪽 위(위에서 200~244)는 비게 된다.

### Q19~Q24 (사용자 결정 필요)

| ID | 질문 | 추천안 | 대안 |
| --- | --- | --- | --- |
| Q19 | 몬스터(보스형) HP 막대 모양 | (가) 지금 막대(어두운 배경 + 비율 색 채움)를 그대로 크게만. 아트는 7단계 다듬기에서 정한다 | (나) simplefantasy `Slider_HP_01`의 빨강 막대(배경 `43cdc2e197284fb0bf38df527fc2b07b` + 채움 `abb4776c564b4afea134319bb2dd65f2`)를 900 폭으로. EXP 막대에서 뺀 빨강 그림을 보스 HP에 쓰는 셈이다. 이때는 몬스터 막대의 비율 색 변경을 끄는 코드 수정이 필요하다 |
| Q20 | 막대에 몬스터 이름 표시 | (가) 표시한다. 막대 안 왼쪽에 "머쉬맘"(MonsterData `name`), 숫자는 가운데. GameDesign §7.4 초안의 "적 이름·HP"와 맞는다 | (나) 숫자만(지금과 같음) |
| Q21 | 결과 표시 때 위쪽 막대와 겹침 | (가) 그대로 둔다. 레벨업 토스트(약 2초)와 결과 팝업 패널이 몬스터 HP 막대 위에 겹쳐 뜬다. 토스트·팝업 배치는 4단계 결과 화면 구성 때 다시 본다([T06](#추적)) | (나) 이번에 토스트를 막대 아래(위에서 80 이하)로 옮긴다(`ui/ToastGroup.ui` 변경이 범위에 더해짐) |
| Q22 | EXP 노랑 색 값 | (가) `#F7DA6F` — simplefantasy 원본이 쓴 노랑(`Tint_RoundRect_H54` 글자색). 부드러운 금빛 노랑 | (나) `#F2C40F` — 지금 HP 막대 중간 구간 노랑과 같은 색(같은 화면에서 노랑 통일. 대신 HP 노랑 구간과 헷갈릴 수 있음). (다) 사용자가 색을 지정 |
| Q23 | Lv 표시 방식 | (가) "Lv" 라벨 이미지 + 외곽선 숫자 글자. 이미지 `176b2949864c4c609b6d31a2924845b1`(28×12, 2배 56×24로), 숫자 `#FFFFFF@36B+o#2D2D2D`. 아래 후보 표 | (나) 라벨 이미지 + 금색 숫자 이미지(ComboKill 숫자 세트. 자리마다 이미지를 바꾸는 코드가 필요하고, 0~9 RUID 10개를 coder가 모은다). (다) 이미지 없이 글자만 "Lv.N" `#FFFFFF@30B+o#2D2D2D`(simplefantasy HUD_Lobby 레벨 제목 짝) |
| Q24 | GameDesign §7.4 전투 화면 초안 반영 | (가) 반영한다: "플레이어 HP"를 왼쪽 아래(Level·EXP 줄), "적 이름·HP"를 위 가운데 큰 막대로 고친다. 같은 줄의 "마을명 · Stage n/10" 자리는 4단계에서 이 막대와 겹치지 않게 다시 정한다고 적는다 | (나) GameDesign은 그대로 두고 지금 배치는 3단계 임시 배치로만 기록 |

### EXP 노랑 — simplefantasy 안의 후보 (planner 판단)

UI-kit 부품은 리소스 색인에 없어 썸네일이 없다. 그래서 색 기록과 마스크 표시(`tint`)로 골랐다.

| 안 | RUID | 원래 크기·용도 | 판단 |
| --- | --- | --- | --- |
| **(가) 추천** | `a40db267d5044076954c1ffa2f4ca862` | 434×19, `Slider_06`의 막대·막대 배경(코어+샘플, 색 입힘 마스크, 원래 #C7D2DB로 씀) | 테마의 막대용 마스크라 색만 주면 노랑이 된다. 채움 자리(16 높이)에 Sliced로 늘린다 |
| (나) | `cea88f94d3dd499dad1d8664cbcef81f` | 65×65 Sliced 마스크(코어+샘플). 테마 샘플 AdventureEntrance의 EXP 막대가 배경 #A6A5A2·채움 #5ED872로 이 마스크를 썼다 | (가)가 띠에서 어색하면 대신 쓴다. 9-slice라 둥근 끝이 남을 수 있다 |
| (다) | `b40fb4e6…`·`849954dc…`·`e7abc7cb…` | 392×16, `Slider_01`의 막대 변형(채움과 같은 크기) | 색 기록이 없어 노랑인지 알 수 없다. 화면으로 봐야 해서 추천하지 않는다 |
| 제외 | `c374918215f14a1595886c2422e18388` | 376×8, HUD_Lobby EXP 마스크 | 샘플 전용(kind S)이라 쓰지 않는다 |

한 화면 한 테마: (가)·(나) 모두 simplefantasy라 지금 십자 버튼·막대 배경과 같다.

### Lv 표시 — MSW 리소스 검색 결과 (msw-search)

메이플 상태바의 "LV" 글자·레벨 숫자 이미지(StatusBar `lvNumber`, Basic `LevelNo`)는 색인에서 찾지 못했다. 찾은 것은 아래다. 미리보기 주소는 `https://mod-resource-search-images.dn.nexoncdn.co.kr/maplestory_world/<RUID>.png`이다. planner는 이미지를 직접 보지 못했고 색인 설명만 읽었다.

| 쓰임 | RUID | 경로 | 크기 | 색인 설명 요지 |
| --- | --- | --- | --- | --- |
| **"Lv" 라벨 (추천)** | `176b2949864c4c609b6d31a2924845b1` | `ui/uiwindowevent.img` TacticalRelay/lvIcon/-1·0 | 28×12 | 회색 금속 느낌의 레벨 표시 아이콘 |
| "Lv" 라벨 (대안) | `1b2d0ed4ad2f4a6dbdc573ab586e6222` | 같은 묶음 lvIcon/2 | 28×12 | 같은 아이콘의 다른 단계 모양 |
| 금색 숫자 0 | `b986fd0d6a9e40e4866bd96276712135` | `effect/basiceff.img` ComboKill/1/0 | 20×28 | 굵은 금색 숫자(콤보 숫자 세트 1) |
| 금색 숫자 1 | `42e8f46e97884b3ea7a726abf0d8e03c` | ComboKill/1/1 | 16×28 | 금색 그라데이션 숫자 1 |
| 금색 숫자(세트 2) | `bcba311a6f364600b6e93efe399342b3` | ComboKill/2/1 | 16×28 | 다른 숫자 세트 |
| 제외 | `bd70789be67c44238a1df47e98e98da0` | HyperStepup "Lv.5" | 24×16 | 숫자가 박힌 이벤트 이미지라 레벨마다 쓸 수 없다 |

- (가)의 라벨은 작은 픽셀 그림이라 2배로 키우면 흐릿할 수 있다. 사용자가 미리보기를 보고 마음에 들지 않으면 (다) 글자만으로 간다.
- 라벨 이미지는 simplefantasy 부품이 아니라 msw-search 결과다(테마에 "Lv" 글자 부품이 없어 msw-ui-kit 규칙의 마지막 대안). 글자 색·외곽선은 테마 짝을 쓴다.
- 참고: 최고 레벨에 simplefantasy `Icon_Max`(`b73ed4b7fd90461092b12163550c2e93`, 88×48)를 쓸 수 있지만 이번 요청 밖이라 넣지 않는다.

### 예정 처리 (회차 2-2)

| 책임 | 위치 | 경계 |
| --- | --- | --- |
| HP 막대 이동·확대 | `ui/CombatScreen.ui`(UIBuilder). `PlayerHpBar`·`MonsterHpBar`의 기준점·위치·크기를 빌더 기준점 이름으로 바꾸고 자식(Fill·Label) 크기를 맞춘다. 엔티티 id를 유지하거나, 바뀌면 바인딩을 다시 주입한다. 이름 글자(Q20 (가))는 `MonsterHpBar` 아래 새 자식 | 기존 다른 엔티티는 바꾸지 않는다 |
| HP 컨트롤러 | `UI/CombatHpBarController.mlua`: `monsterFullWidth` 892. Q20 (가)면 이름 글자 바인딩과 이름 읽기. Q19 (나)면 몬스터 막대 비율 색 변경 끄기 | 표시만. HP 값·0 하한 경계 그대로. 이름을 클라이언트에서 읽을 방법은 coder가 소스로 정한다. 서버 쪽(MonsterManager) 변경이 필요하면 멈추고 보고한다 |
| EXP 노랑·글자 | `ui/CombatScreen.ui`: `LevelExpHud/Bar/Fill` 그림을 (가) `a40db267…`로, 색 Q22. `Value` 글자 외곽선 짝. `Level`은 Q23 구성(라벨 이미지 자식 + 숫자 글자) | 띠 위치·크기 그대로 |
| Lv 컨트롤러 | `UI/LevelExpHudController.mlua`: Q23 (가)면 Level 글자를 숫자만("N")으로, (나)면 자리별 숫자 이미지, (다)면 문자열 그대로 | 값 읽기·MAX 규칙·가드 그대로([T07](#추적)은 이번에 고치지 않는다) |
| 에셋 기록 | `AssetList.md`: EXP 채움 교체, Lv 라벨(·숫자) 행 | 고르지 않은 후보는 적지 않는다 |
| GameDesign | Q24 (가)면 §7.4 초안 그림·문장(planner, 사용자 승인 뒤) | 규칙·수치 변경 없음 |

데이터(DataSet) 변경은 없다. Q21 (나)면 `ui/ToastGroup.ui` 위치 변경이 더해진다.

### 제외 (회차 2-2)

- 레벨업 연출·정산·HP 값 규칙 변경, 새 이펙트·애니메이션.
- BattleSignals·십자 버튼·Level·EXP 띠 위치 변경, Q21 (가)일 때 토스트·결과 팝업 위치.
- Stage 진행도(마을명·Stage n/10) 표시(4단계), 전체 아트·HP 막대 테마(Q19 (나)를 고르지 않으면 7단계).
- [T07](#추적) 동기화 가드 방식 변경, 모바일 화면·다중 접속 확인(NOT_RUN 예정).

### 위험·주의 (회차 2-2)

- **바인딩 끊김:** 막대를 다시 만들면 엔티티 id가 바뀌어 `CombatHpBarController`·`LevelExpHudController`의 UUID 기본값이 끊긴다. 빌더 패치로 id를 유지하거나 바인딩을 다시 주입하고, `.ui` 엔티티 비교로 확인한다.
- **기준점 덮어쓰기:** `AlignmentOption`이 불러올 때 기준점을 다시 정한다(`ui-fundamentals` §6). 기준점은 빌더 기준점 이름으로 바꾼다.
- **채움 최대 너비:** `monsterFullWidth`를 892로 바꾸지 않으면 큰 막대가 352까지만 찬다.
- **색 곱하기:** 비율 색 변경은 두 HP 막대에 계속 적용된다. Q19 (나)의 빨강 그림에 초록·노랑을 곱하면 색이 탁해지므로 그때는 몬스터 막대만 색 변경을 끈다.
- **이름 출처:** 서버 `MonsterManager._T.monsterName`은 클라이언트가 읽지 못한다. 클라이언트에서 MonsterData를 읽을 수 있는지 coder가 확인한다.
- **UIChat:** 채팅 창 구역(위 32~471)과 몬스터 막대 왼쪽 부분이 겹친다. 채팅 창이 투명 배경이라 지금은 문제로 보이지 않았지만, 채팅을 여는 경우는 V11에서 본다.
- **Lv 라벨:** 작은 픽셀 그림을 키우면 흐릴 수 있고, 다른 출처(메이플 이벤트 UI) 그림이라 테마와 결이 다를 수 있다. coder 스크린샷이 첫 확인이다.
- **4단계 충돌:** GameDesign §7.4 초안은 위 가운데에 "마을명 · Stage n/10"을 둔다. 4단계에서 보스 막대와 함께 자리를 다시 정해야 한다(Q24).
- **MSW 공통:** `.ui`는 빌더 전용, Play 중 편집·refresh 금지, UI는 클라이언트 전용.

### 확인 기준 (회차 2-2)

AI 확인(tester, 같은 버전). V12~V17에 이어 쓴다.

| ID | 조건·방법 | 기대 결과 |
| --- | --- | --- |
| V18 배치 | UIBuilder로 사각형을 읽어 겹침 계산, `ui_lint`(L012 예약 구역 포함), 스크린샷 | 몬스터 HP는 위 24~72·x 510~1410, BattleSignals·PC 예약 구역과 겹침 0. 플레이어 HP는 아래 32~76·x 40~400, Level·EXP 띠·십자 버튼·모바일 조이스틱·버튼과 겹침 0. lint 오류·경고 0. 토스트·결과 팝업·UIChat과의 겹침은 Q21 결과대로 기록만 |
| V19 HP 막대 값 | 전투 시작, 타격·피격 뒤, 패배, 다시 전투 | 몬스터 글자 100 / 100·채움 892, 타격 뒤 비율대로(예: 90 / 100 → 802.8). 플레이어 글자·채움이 HP와 같고 패배 때 0(R13). 다시 전투 뒤 새 머쉬맘 100 / 100. 이름(Q20)이 보임. 바인딩 3쌍 정상(그림 로그) |
| V20 EXP·Lv 표시 | 처음, 첫 승리, Lv5 | 채움 그림 = 고른 마스크, 색 = Q22. 값은 V12·V13·V15와 같다(Lv1 EXP 0 / 100, Lv2 EXP 20 / 150, Lv5 MAX). Lv 표시 = Q23 구성. EXP 숫자·MAX에 외곽선 |
| V21 회귀 | 회차 2 V14 핵심(레벨업 연출 1회), 회차 1 핵심(결과 팝업 중 입력 차단, 다시 전투), HP 0 하한 | 회차 2와 같다 |
| V11a 빌드·로그 | refresh 뒤 `maker_build_logs`, Play 중 `maker_console_logs` | 빌드 오류 0, 런타임 Error 0 |

사용자 직접 확인(V11, PC Maker, 회차 2-2). 모두 게임 안 실제 경로가 있다.

1. 전투를 시작하면 머쉬맘 HP 막대가 화면 위 가운데에 크게 보이고(Q20이면 이름 포함), 플레이어 HP 막대는 왼쪽 아래 Level·EXP 띠와 같은 줄에 보인다. 판정 문구·십자 버튼·채팅과 겹치지 않는다.
2. 머쉬맘을 때리면 위쪽 막대가, 맞으면 왼쪽 아래 막대가 줄어든다. 일부러 져서 HP가 0이 되면 0으로 보인다.
3. 처치하면 EXP 막대가 노랗게 일부 찬다(Lv2, EXP 20 / 150). Lv 표시와 EXP 숫자가 잘 보인다.
4. 결과 팝업과 레벨업 토스트가 열릴 때 위쪽 막대와의 겹침이 괜찮다(Q21).
5. "다시 전투"를 누르면 위쪽 막대가 새 머쉬맘 100 / 100으로 돌아온다.

**NOT_RUN 예정:** 모바일·실기기 안전 영역·터치, 채팅 창을 연 상태의 겹침(사용자가 원하면 V11에서 본다), 다중 접속.

### 회차 2-2 스크린샷 상한 (제안)

- coder: 최대 2장. 전투 중 새 배치 전체, 처치 뒤 HUD(노랑 EXP 일부·Lv 표시).
- tester: (가) **추천** 최대 3장 — 전투 중 새 배치 전체, 처치 뒤 HUD, 결과 팝업·레벨업 토스트가 열린 상태(위쪽 막대와 겹침). (나) 최대 2장 — 결과 표시 겹침은 사각형 계산으로만 본다.

### 회차 2-2 coder 절차 (사용자 선택 뒤)

1. **시작 조건:** 위 회차 나누기 2-2 행의 ③ 충족을 메인이 확인. 기준 버전은 이 범위가 들어간 커밋. Maker 편집 모드, map01·`TileMapMode` 0, 다른 담당이 Maker를 쓰지 않음.
2. **로드:** msw-ui-system + `component-api.md`·`ui-fundamentals.md`·`runtime-patterns.md`, builder-protocol core + ui §3, msw-ui-kit + simplefantasy 문서, msw-sprite-ruid, msw-scripting + `verify-checklist.md`.
3. **읽기:** UIBuilder로 `CombatScreen.ui`(바인딩 대상 엔티티 id 기록), `DefaultGroup.ui`·`ToastGroup.ui`·`PopupGroup.ui`(겹침 계산).
4. **UI:** HP 막대 이동·확대, EXP 채움 교체·색, 글자 외곽선, Lv 구성. 바인딩 유지 또는 다시 주입. `ui_lint` clean.
5. **스크립트:** `monsterFullWidth`, 이름(Q20), Lv 문자열(Q23), Q19 (나)면 색 변경 끄기. `[VRF]` 로그는 기존 그림 로그로 충분하면 더하지 않는다.
6. **기본 검증:** V18~V20·V11a, V21 핵심. 스크린샷은 상한 안에서만.
7. **인계:** Stop → 편집 모드, [WorkRecord 개발 절(회차 2-2)](https://github.com/kkachi123/MapleWorldProject/blob/44f53e61ed80bf0515b3154982c3dca607dab750/Docs/ProjectSkill/Engineering/WorkRecords/BattleResultWorkRecord.md#회차-2-2-개발-2026-11-28-coder), AssetList, 이 Plan 2-2 상태를 "구현 후 확인 대기"로. commit은 하지 않는다(메인).

중단 조건: 바인딩을 유지·재주입할 수 없음, 이름 표시에 서버 쪽 변경이 필요함, Lv 라벨이 화면에서 깨져 보임(사용자에게 (다)로 바꿀지 묻는다), 겹침 0을 지킬 수 없음, 환경 오류(`WAITING_ENV`).

### 회차 2-2 결과 (2026-11-28, 사용자 V11)

- 흐름: coder → 메인 `[code]` 487b5e7(트리 00bcd4e7, 로컬) → 같은 버전 tester(V18~V21·V11a PASS, 결함 0) → reviewer **WAITING**(제품 결함 0) → 사용자 V11(2-2) "lv라벨 이미지 크기를 늘려봐. 또 위쪽 hp에 이름 넣을 거면 작은 정사각형으로 프로필 사진 정도 보여주는 것도 좋을 것 같음. 나머지는 ㄱㅊ아."
- 수락: V11(2-2) 1~5. reviewer가 물은 사용자 판단 중 노랑 두 가지(EXP `#F7DA6F`와 HP 20~50% 구간 노랑이 같은 줄)와 Q21 겹침(레벨업 토스트·결과 팝업이 위쪽 막대 위에 뜸)도 그대로 둔다.
- 새 요청 2가지: Lv 라벨 이미지를 더 크게, 위쪽 몬스터 HP에 작은 정사각형 초상. 처리는 [회차 2-3](#회차-2-3-범위-2026-11-28-planner-사용자-확정)이다.
- 사실 정정(reviewer): QA 기록의 "플레이어 HP 글자 외곽선 없음"은 틀렸다. `PlayerHpBar/Label`은 #FFFFFF@20 **굵게, 검정 외곽선 0.2**다. 노랑 위에서 약해 보였다는 관찰은 유효하고, 사용자가 그대로 두기로 했다.
- 이름 출처 위험(reviewer 3가지)은 [T08](#추적)으로 옮겼다. 2-3의 Q28에 따라 일부를 이번에 닫는다.

## 회차 2-3 범위 (2026-11-28 planner, 사용자 확정)

**2026-11-28 사용자 선택 확정:** Q25 (가) Lv 라벨 3배 84×36·띠 폭 718, Q26 (가) 막대 밖 왼쪽 48×48 초상, Q27 (가) MonsterData 새 열 `portrait`(머쉬맘 행 `00763612e00a41ec8574262fbe220f96`), Q28 (가) MonsterManager에 행 id 동기화 값, 스크린샷 coder 1·tester 1(가). 규칙·수치는 바꾸지 않는다.

회차 2 안의 두 번째 수정 회차다. 487b5e7의 `ui/CombatScreen.ui`(UIBuilder로 읽음), `CombatHpBarController`·`LevelExpHudController`·`MonsterManager` 소스, `MonsterData` 표, msw-ui-kit simplefantasy 문서·샘플, msw-search 결과로 범위를 정했다. **아래 Q25~Q28과 스크린샷 상한을 사용자가 고르기 전에는 구현 승인이 아니다.** HP·EXP 값, 피해·정산 규칙, 레벨업 연출, 이미 수락한 배치(2-2)는 바꾸지 않는다. 새 애니메이션·이펙트는 연결하지 않는다. 초상은 정지 이미지다.

### 지금 배치 (487b5e7, UIBuilder 사각형)

1920×1080 UI px. "위에서"는 화면 위 끝부터, "아래에서"는 화면 아래 끝부터다.

| 요소 | 가로 x | 세로 | 비고 |
| --- | --- | --- | --- |
| `LevelExpHud`(띠, 아래 가운데) | 615~1305 (690) | 아래에서 36~76 (40) | 부모 |
| `LevelExpHud/LevelLabel` | 615~671 (56) | 아래에서 44~68 (24) | lvIcon `176b2949…` 28×12의 2배, Simple, 색 #FFFFFF |
| `LevelExpHud/Level`(숫자) | 679~739 (60) | 띠 높이 40 | `#FFFFFF@36B+o#2D2D2D`, 왼쪽 정렬 |
| `LevelExpHud/Bar` | 745~1305 (560) | 아래에서 40~72 (32) | 채움 최대 544(`LevelExpHudController.fullWidth`) |
| `PlayerHpBar` | 40~400 | 아래에서 32~76 | 2-2 |
| `MonsterHpBar` | 510~1410 (900) | 위에서 24~72 (48) | 2-2. `Fill` 514~1406(892), `Name` 526~806(280, 왼쪽 정렬), `Label` 810~1110(가운데) |
| 십자 버튼 | 720~1200 | 아래에서 110~410 | |
| UIChat | 20~718 | 위에서 32~471 | 2-2 Q21과 같은 겹침 범주 |
| PC 시스템 UI 예약 | 0~260 / 1700~1920 | 위에서 0~170 / 0~130 | |
| 모바일 조이스틱·점프 | 210~410 / 1426~1630 | 아래에서 130~330 / 92~296 | |

### 요구 (회차 2-3)

| ID | 요구 |
| --- | --- |
| R10 보완 ③ | **Lv 라벨 크게.** 같은 lvIcon(`176b2949864c4c609b6d31a2924845b1`)을 정수 배율로 키운다(Q25). 숫자 글자·EXP 막대와 겹치지 않게 띠 안 위치를 다시 잡는다. 레벨 값·MAX 규칙·가드([T07](#추적))는 그대로다 |
| R15 보완 ③ | **몬스터 초상.** 위쪽 몬스터 HP 막대 옆에 작은 정사각형 초상을 둔다(위치·크기 Q26). 틀은 simplefantasy 부품, 그림은 지금 상대의 정지 이미지(Q27). 이름 글자는 2-2 그대로 막대 안 왼쪽 |
| R15 보완 ④ | **이름·초상 출처 묶기.** 이름과 초상을 같은 MonsterData 행에서 함께 읽는다(Q28). 현재 상대가 없으면 둘 다 비운다 |

### Lv 라벨 크기 — 좌표 근거

- 띠 높이는 40이다. 3배(84×36)는 띠 안에 들어간다. 4배(112×48)는 위아래로 4씩 넘친다(아래에서 32~80). 넘쳐도 아래 끝 32는 화면 안이고, 위로는 십자 버튼(아래에서 110)까지 30 떨어져 겹침은 없다.
- 지금 띠 안 간격(라벨→숫자 8, 숫자→막대 6)을 유지하면 라벨이 넓어진 만큼 숫자·막대가 오른쪽으로 밀린다. 3배면 28, 4배면 56이다. 띠 폭을 그만큼 넓히면(가운데 기준 유지) 막대 길이 560·채움 최대 544와 코드 값은 그대로다.
- 넓힌 띠 왼쪽 끝(3배 601, 4배 587)과 `PlayerHpBar` 오른쪽 끝 400 사이는 201·187 떨어진다. 오른쪽 끝(1319·1333)은 모바일 점프 버튼(1426부터)과 겹치지 않는다. 십자 버튼과는 세로로 떨어져 있다.
- **픽셀 그림 배율:** 28×12 원본을 정수 배율(2·3·4배)로 키우면 원본 한 점이 같은 크기의 네모로 커져 가장자리가 고르게 남는다. 2.5배 같은 비정수 배율은 점 크기가 들쭉날쭉해진다. 그래서 3배·4배만 후보로 둔다. 그림의 필터 방식(Point·Bilinear)은 리소스 쪽 속성이고 `asset_update_resource_storage_info`로 바꿀 수 있지만, 이 그림은 우리가 올린 것이 아닌 공용 MSW 리소스라 바꿀 수 없다. 그래서 흐림은 화면으로만 확인한다. 2-2 tester는 8배 확대 캡처에서 "Lv"로 읽히지 않는다고 기록했다(실제 해상도 NOT_RUN). 3배도 읽히지 않으면 2-2 Q23 (다) 글자 "Lv.N"이 대안이다(중단 조건).
- 미리보기: `https://mod-resource-search-images.dn.nexoncdn.co.kr/maplestory_world/176b2949864c4c609b6d31a2924845b1.png`

| 안 | 라벨 | 띠 | 숫자 | 막대 | 코드 |
| --- | --- | --- | --- | --- | --- |
| **(가) 추천** 3배 | 84×36, x 601~685, 아래에서 38~74 | 718 폭, x 601~1319 | x 693~753 | x 759~1319 (560 그대로) | 바꾸지 않음 |
| (나) 4배 | 112×48, x 587~699, 아래에서 32~80(띠 위아래 4 넘침) | 746 폭, x 587~1333 | x 707~767 | x 773~1333 (560 그대로) | 바꾸지 않음 |
| (다) 3배, 띠 폭 유지 | 84×36, x 615~699 | 690 그대로 | x 707~767 | x 773~1305 (532로 줄임) | `fullWidth` 544 → 516, `Value` 폭도 줄임 |

### 초상 — 위치·틀

- **틀 부품(simplefantasy, 한 화면 한 테마):** 테마 샘플 Rank·MirrorEntrance의 초상 슬롯 구성을 작게 쓴다. 바닥 `1e5e576fa39554b4a9d4b356354219c6`(Sliced, 색 #1B223D) → 그림 → 테두리 `Boss_Portrait_Line` `30dbddd9ee1a4058a35a5b9926cc1234`(Sliced, 테마 기록 `Slot_01` 120×120, 색 #FFFFFF 명시). UI-kit 부품은 리소스 색인에 없어 미리보기 주소가 없다.
- 다른 테마 부품 `Icon_Portrait`(`aab053a3…`, 60×60)는 기본 인물 그림이 들어간 아이콘이라 틀로 쓰지 않는다.

| 안 | 위치·크기 | 이름·채움 | 코드 |
| --- | --- | --- | --- |
| **(가) 추천** 막대 바깥 왼쪽, 막대 높이와 같은 48×48 | x 454~502(막대와 8 간격), 위에서 24~72. 그림 40×40(머쉬맘 120×112 비율 유지 → 약 40×37) | 이름 글자·채움 892 그대로 | 그림 출처만(Q27·Q28) |
| (나) 막대 바깥 왼쪽, 보스형 64×64 | x 438~502, 위에서 16~80(막대 위아래 8 넘침). 그림 56×56 | 그대로 | 그대로 |
| (다) 막대 안 왼쪽 40×40 | x 514~554, 위에서 28~68 | 채움 시작을 558로 옮기고 `monsterFullWidth` 892 → 848, 이름 x 562~802 | 숫자 값 변경 |

- (가)·(나)는 초상이 MonsterHpBar의 자식으로 왼쪽 바깥에 붙는다. 묶음(초상+막대)의 가운데가 화면 가운데보다 28·36 왼쪽으로 치우친다. 막대를 옮기면 2-2에서 수락한 좌표가 바뀌므로 옮기지 않는다.
- (다)는 채움이 왼쪽 기준이라 초상을 채움 위에 겹치면 HP가 낮을 때(약 4% 아래) 채움이 초상 뒤에 완전히 가려진다. 그래서 (다)는 채움 시작을 옮겨야 한다.
- 세 안 모두 BattleSignals(위에서 100부터)·PC 예약 구역(x 260까지)과 겹치지 않는다. UIChat 구역(x 718까지)과는 막대처럼 겹치며, 2-2 Q21 (가)와 같은 범주로 기록만 한다.

### 초상 — 그림 출처

`MonsterData`에는 초상 열이 없다(`id,name,modelid` = `1,머쉬맘,model://mushmom`). 머쉬맘에 지금 연결된 세팅(AssetList, 모두 `mob/6130101.img`)은 아래다. 초상은 정지 이미지이므로 클립을 재생하지 않는다.

| 세팅 | RUID | 종류·크기 |
| --- | --- | --- |
| stand(대기) | `86015373d23b4b05bb8fcc6086354652` | 애니메이션 클립 120×112, **프레임 1장** = 스프라이트 `00763612e00a41ec8574262fbe220f96` |
| move | `c745828d831b42739b9a58c07f334864` | 클립 120×115, 6프레임 |
| jump | `5ecbcc4002a5491aafd7e1d3191c6ddc` | 클립 |
| hit(팩 hit1) | `90fee9416184420a9796a679751d1ec5` | 클립 |
| die(팩 die1) | `ec90f0b64a814c4980de89f496d360ec` | 클립 170×77, 6프레임 |
| attack1(2칸 공격) | `90c5456e2a8a45478df02500797a9afd` | 클립 |
| skill1(3칸 공격) | `b9345875a8134c7c9a1b6aed8551d808` | 클립 |

- **추천 그림:** stand 클립의 유일한 프레임인 스프라이트 `00763612e00a41ec8574262fbe220f96`(120×112, 색인 경로 `mob/6130101.img stand/0`). 미리보기 `https://mod-resource-search-images.dn.nexoncdn.co.kr/maplestory_world/00763612e00a41ec8574262fbe220f96.png`(stand 클립 미리보기 `…/86015373d23b4b05bb8fcc6086354652.gif`와 같은 모습). 스프라이트라 `thumbnail://` 접두사를 붙이지 않는다(msw-sprite-ruid 규칙). 클립 RUID를 그대로 넣으면 클립이 재생되므로 쓰지 않는다. 다른 세팅을 초상으로 쓰려면 위 표에서 고르고, 그때는 `thumbnail://<클립 RUID>`로 정지 썸네일을 쓴다.
- msw-search에서 머쉬맘 전용 초상·아이콘 그림은 찾지 못했다(검색어: 머쉬맘 초상·아이콘·보스 얼굴, mushmom portrait·icon, stand 클립 유사 검색). 찾은 것은 같은 팩의 클립·이펙트 프레임뿐이다.

### 이름·초상 출처 — 위험과 묶는 방법

- 지금(2-2) 이름은 클라이언트가 현재 몬스터 **엔티티 이름**(`CurrentMonster.Name`)을 읽는다. 서버 `MonsterManager.DoSpawn`이 `SpawnByModelId(row.modelid, row.name, …)`로 MonsterData `name`을 엔티티 이름에 넣는다는 암묵 규칙에 기댄다.
- reviewer 위험 3가지: ① 스폰 이름을 고유 이름·영문 키로 바꾸면 화면 이름이 깨진다. ② 엔티티 이름은 현지화 키가 아니다. ③ 현재 상대가 없어져도 이름을 지우지 않는다.
- 초상까지 엔티티 이름으로 찾으면(이름이 같은 MonsterData 행을 찾아 초상 열을 읽음) 위험이 두 배가 된다. 이름과 초상을 **같은 행 키 하나**로 읽게 묶는 것이 안전하다. 서버는 이미 스폰 때 MonsterData 행을 고르고(`row`) 결과 팝업 이름도 그 행 `name`(`_T.monsterName`)을 쓴다. 클라이언트도 MonsterData를 읽을 수 있다(`MonsterData.userdataset`의 `serveronly` = false, planner 파일 확인. 실제 읽기는 coder가 확인).

### Q25~Q28 (사용자 결정 필요)

| ID | 질문 | 추천안 | 대안 |
| --- | --- | --- | --- |
| Q25 | Lv 라벨 크기 | (가) 3배 84×36. 띠를 718 폭으로 넓혀 숫자·막대를 28 오른쪽으로 민다. 코드 변경 없음 | (나) 4배 112×48(띠 위아래로 4 넘침, 띠 746 폭). (다) 3배, 띠 폭 유지·EXP 막대를 532로 줄임(`fullWidth` 516 코드 변경) |
| Q26 | 초상 위치·크기 | (가) 막대 바깥 왼쪽 48×48(막대 높이와 같음), x 454~502. 이름·채움 그대로 | (나) 바깥 왼쪽 64×64 보스형(막대 위아래 8 넘침). (다) 막대 안 왼쪽 40×40(채움 시작 이동·`monsterFullWidth` 848, 이름 이동) |
| Q27 | 초상 그림 출처 | (가) `MonsterData`에 새 열 `portrait`(스프라이트 RUID)를 더하고 머쉬맘 행에 `00763612e00a41ec8574262fbe220f96`. 비우면 초상을 숨긴다. 다른 몬스터는 표에 RUID만 넣으면 된다 | (나) `.ui`에 같은 RUID를 고정(데이터·코드 변경 없음, 머쉬맘 전용 — 상대가 바뀌면 틀림). (다) 다른 세팅 이미지(위 표에서 골라 `thumbnail://`) |
| Q28 | 이름·초상을 묶는 방법 | (가) MonsterManager에 동기화 값 하나(현재 상대의 MonsterData 행 id, 이름 제안 `CurrentMonsterDataId`)를 더한다. 스폰 때 `CurrentMonster`와 함께 정하고, 상대가 없어지면 비운다. 클라이언트는 그 id의 행에서 이름·초상을 함께 그리고, 비면 둘 다 비운다. T08 ①③을 이번에 닫는다(서버 스크립트 작은 변경) | (나) 서버 변경 없이 지금처럼 엔티티 이름으로 찾는다(이름이 같은 행의 초상). T08 ①②③은 4단계 상대 배정 때 함께 고친다 |

- Q27 (나)를 고르면 Q28은 이름에만 해당한다.
- GameDesign §7.4 그림에는 초상을 Q26·Q27 답이 나온 뒤 planner가 더한다(지금은 HP 위치만 반영).

### 예정 처리 (회차 2-3)

| 책임 | 위치 | 경계 |
| --- | --- | --- |
| Lv 라벨 | `ui/CombatScreen.ui`(UIBuilder): `LevelExpHud` 폭, `LevelLabel` 크기, `Level`·`Bar` 위치(Q25) | 그림 RUID·색·Simple 그대로. 엔티티 id 유지 |
| Lv 컨트롤러 | Q25 (다)일 때만 `UI/LevelExpHudController.mlua` `fullWidth` 516 | 값 읽기·MAX·가드 그대로 |
| 초상 엔티티 | `ui/CombatScreen.ui`: `MonsterHpBar` 아래 새 자식 `Portrait`(바닥) → `Portrait/Image`(그림, 비율 유지) → `Portrait/Line`(테두리). 위치·크기 Q26 | 다른 엔티티는 바꾸지 않는다. Q26 (다)면 `Fill`·`Name` 위치도 |
| 초상 데이터 | Q27 (가)면 `DataSet/MonsterData.csv`에 `portrait` 열(머쉬맘 행 `00763612e00a41ec8574262fbe220f96`) | 다른 열·행 값 그대로. 표 짝과 Maker 반영 절차는 msw-general `dataset.md` |
| 서버 출처 | Q28 (가)면 `Managers/MonsterManager.mlua`: 동기화 행 id를 `DoSpawn` 성공 때 정하고, `CurrentMonster`를 비우는 곳에서 함께 비운다 | 스폰·전투 수명·정산 경로는 바꾸지 않는다 |
| HP 컨트롤러 | `UI/CombatHpBarController.mlua`: 초상 그림 바인딩, 이름·초상을 같은 행에서 그림(Q28), 비면 이름 비우고 초상 숨김. 행이 없거나 `portrait`가 비면 초상 숨김(경고 1회) | 표시만. HP 값·0 하한·채움 계산 그대로(Q26 (다)면 `monsterFullWidth`만) |
| 에셋 기록 | `AssetList.md`: 머쉬맘 초상(스프라이트 `00763612…`), 초상 틀 부품 2개, Lv 라벨 크기 변경 | 고르지 않은 후보는 적지 않는다 |
| GameDesign | §7.4 그림에 초상(Q26·Q27 답 뒤, planner) | 규칙·수치 변경 없음 |

### 제외 (회차 2-3)

- 새 애니메이션·이펙트, 초상 움직임(클립 재생), 피격 때 초상 반응.
- 2-2에서 수락한 위치(몬스터·플레이어 HP 막대, BattleSignals, 십자 버튼), 노랑 두 가지, Q21 겹침.
- 이름 현지화(T08 ②), [T07](#추적) 동기화 가드, Lv 라벨 그림 교체(3배도 안 읽힐 때만 사용자에게 다시 묻는다).
- 다른 몬스터 초상, 모바일·다중 접속 확인(NOT_RUN 예정).

### 위험·주의 (회차 2-3)

- **Sliced 틀이 작을 때:** 테두리·바닥은 원래 120~173 크기 슬롯용 Sliced 부품이다. 9-slice 테두리 두께가 24 px보다 두꺼우면 48×48에서 모서리가 겹쳐 깨진다(테두리 값은 리소스 쪽이라 `.ui`에서 보이지 않음). coder 스크린샷이 첫 확인이고, 깨지면 멈추고 묻는다(Simple로 축소 또는 테두리 없이 바닥만).
- **Lv 라벨 흐림:** 공용 리소스라 필터 방식을 바꿀 수 없다. 3배에서도 읽히지 않으면 멈추고 Q23 (다)를 묻는다.
- **바인딩:** 띠·막대 자식을 옮길 때 엔티티 id를 유지한다. 새 초상 그림은 `CombatHpBarController`에 바인딩을 주입한다.
- **런타임 RUID 대입:** 표의 문자열을 `ImageRUID`에 넣는 방식은 msw-sprite-ruid 규칙대로 한다(빈 값이면 그림을 숨김). UI는 클라이언트 전용이다.
- **동기화 순서(Q28 (가)):** 클라이언트가 새 행 id를 `CurrentMonster`보다 먼저 받거나 늦게 받을 수 있다. 행 id만으로 이름·초상을 그리고 `CurrentMonster`는 HP 막대에만 쓴다. 다시 전투 때 같은 id(1)가 다시 정해지면 값 변경 이벤트가 오지 않을 수 있으므로 그림은 값 비교가 아니라 매 확인 때 맞춘다(소스로 coder가 정함).
- **표 수정:** `MonsterData.csv`에 열을 더한 뒤 Maker 반영 전에는 서버·클라이언트가 옛 표를 읽는다. Play 중 refresh 금지.
- **MSW 공통:** `.ui`는 빌더 전용, Play 중 편집·refresh 금지.

### 확인 기준 (회차 2-3)

AI 확인(tester, 같은 버전). V18~V21에 이어 쓴다. 좌표는 추천안 기준이며, 다른 안을 고르면 위 표의 값으로 바꾼다.

| ID | 조건·방법 | 기대 결과 |
| --- | --- | --- |
| V22 Lv 라벨 | UIBuilder 사각형, `ui_lint`, 스크린샷 | Q25 (가): `LevelLabel` 84×36(x 601~685), `Level` 693~753, `Bar` 759~1319, 띠 601~1319. 서로 겹침 0, `PlayerHpBar`·십자 버튼·모바일 조이스틱·점프와 겹침 0. 그림 RUID `176b2949…`·Simple 그대로. lint 오류·경고 0. 값은 V20과 같다(Lv1 EXP 0 / 100 → Lv2 EXP 20 / 150) |
| V23 초상 배치·부품 | UIBuilder 사각형·RUID, 스크린샷 | Q26 (가): `Portrait` 48×48 x 454~502·위에서 24~72, 그림 40×40 안쪽. 바닥 `1e5e576f…`(#1B223D)·테두리 `30dbddd9…`(#FFFFFF) 모두 simplefantasy. BattleSignals·PC 예약 구역과 겹침 0. 틀이 깨지지 않음 |
| V24 이름·초상 출처 | 전투 시작, 다시 전투, 프로브 | Q28 (가): 스폰 뒤 동기화 행 id = 1, 같은 행에서 이름 "머쉬맘"·초상 `00763612…`(`[VRF]` 로그 한 줄에 함께). 다시 전투 뒤 같은 값. 프로브로 행 id를 비우면 이름 빈 칸·초상 숨김, 없는 id면 초상 숨김·경고 1회, 되돌리면 복구. 결과 팝업 상대 이름 "머쉬맘" 그대로 |
| V25 회귀 | V19(HP 글자·채움 892·비율색·0 하한), V20(EXP 노랑·Lv 숫자·MAX), V21 핵심(레벨업 연출 1회, 결과 팝업 중 입력 차단, 다시 전투) | 2-2와 같다 |
| V11a 빌드·로그 | refresh 뒤 `maker_build_logs`, Play 중 `maker_console_logs` | 빌드 오류 0, 런타임 Error 0 |

사용자 직접 확인(V11, PC Maker, 회차 2-3). 모두 게임 안 실제 경로가 있다.

1. 화면 아래 Lv 라벨이 전보다 커서 "Lv"로 읽히고, 레벨 숫자·EXP 막대와 겹치지 않는다.
2. 전투를 시작하면 위쪽 머쉬맘 HP 막대 왼쪽에 작은 정사각형 틀 안 머쉬맘 그림이 보이고, 막대 안 왼쪽에 "머쉬맘"이 보인다. 틀 모양이 괜찮다.
3. 머쉬맘을 때리면 막대가 줄어드는 것은 그대로다. 처치 뒤 "다시 전투"를 눌러도 그림·이름이 그대로 보인다.
4. 처치 때 EXP 노랑·레벨업 연출·결과 팝업은 2-2와 같다.

**NOT_RUN 예정:** 모바일·실기기 안전 영역, 다른 몬스터 초상(상대가 머쉬맘 하나), 채팅 창을 연 상태의 겹침, 다중 접속.

**V11(2-3) 결과 (2026-11-28 사용자):** "초상 틀 Simple로". 1~4와 Lv 라벨 3배는 수락. 초상 틀 수정 하나만 요청했다.

**회차 2-3 수정(2-3a, 같은 승인 범위):** 초상 틀 두 부품(바닥 `1e5e576fa39554b4a9d4b356354219c6`, 테두리 `30dbddd9ee1a4058a35a5b9926cc1234`)의 표시 방식을 Sliced → Simple로 바꾼다. 크기·위치·색(48×48, 그림 40×40, #1B223D·#FFFFFF)과 그 밖의 값은 그대로다. 확인: UIBuilder 값(두 부품 Simple, 크기 불변), ui_lint, 전투 중 초상이 정사각형 틀 안에 보이는지 캡처, 다시 전투 뒤 유지. 스크린샷 상한은 2-3과 같게 coder 1·tester 1. 다음: coder → 메인 `[code]` → tester(초상 화면만) → reviewer → 사용자 확인.

**2-3a 상태:** 끝(2026-11-28 coder, `[code]` fff90a2, 두 부품 Simple). 관찰: Simple로도 틀이 달걀형이고 모자가 틀 위로 튀어나옴([WorkRecord "회차 2-3a 개발"](https://github.com/kkachi123/MapleWorldProject/blob/44f53e61ed80bf0515b3154982c3dca607dab750/Docs/ProjectSkill/Engineering/WorkRecords/BattleResultWorkRecord.md#회차-2-3a-개발-2026-11-28-coder-초상-틀-simple)). 화면 결과는 2-3b가 같은 두 부품을 다시 바꿔 대체했고, 2-3a는 2-3b로 가는 근거로만 남는다(reviewer 2-3a·2-3b 리뷰). 2026-11-29 사용자 선택 "정사각형 틀+그림 맞춤 (추천)" → 아래 2-3b.

#### 회차 2-3b — 정사각형 초상 틀·그림 맞춤 (2026-11-29 planner, 같은 승인 범위)

**사용자 결정(2026-11-29):** "정사각형 틀+그림 맞춤 (추천)". simplefantasy의 정사각형 틀로 바꾸고, 그림을 틀 가운데에 맞춰 틀 밖으로 나가지 않게 한다(원래 요청 "작은 정사각형으로 프로필 사진 정도"). 초상 위치·크기 48×48, x 454~502, 위에서 24~72는 2-3 확정값이라 그대로 둔다. 그림 RUID·이름·초상 출처·코드는 바꾸지 않는다. **사용자 질문 없음** — 아래 추천안으로 바로 coder에 갈 수 있다.

**원인(2-3a 관찰):** ① 지금 바닥 `1e5e576f…`(`Btn_Thumbnail`, 색 입힘 마스크)와 테두리 `30dbddd9…`(`Boss_Portrait_Line`)는 부품 자체가 둥근 모양이라 Simple로 바꿔도 달걀형이다. ② 머쉬맘 스프라이트 `00763612…`(120×112)는 발 기준 피벗으로 보이며, 가운데 정렬·비율 유지(40×37)로 그리면 그림이 위로 치우쳐 모자가 48 사각형 위로 약 12 UI px 나간다. 공용 리소스라 피벗을 리소스 쪽(`asset_update_resource_storage_info`)에서 바꿀 수 없다(우리가 올린 리소스만 가능).

**틀 부품 후보(simplefantasy, 한 화면 한 테마, 샘플 전용 kind S 없음).** UI-kit 부품은 리소스 색인에 없어 planner가 그림을 보지 못했다. 이름·쓰임 기록으로 골랐고, 모양은 coder 스크린샷이 첫 확인이다.

| 안 | RUID | 원래 크기·종류 | 쓰는 법 | 판단 |
| --- | --- | --- | --- | --- |
| **(가) 추천** `Tint_Square_R10` 두 겹 | `9eee37f21d974889947d021f08bcda62` | 기록 크기 40×40(문서 100×100), Sliced, 색 입힘 마스크, kind CS | 바깥 48×48 색 #FFFFFF(테두리 역할, 지금 테두리와 같은 색) + 안쪽 44×44 색 #1B223D(바닥, 지금 바닥과 같은 색). 두 겹 차이 2 px이 테두리가 된다 | 이름 그대로 모서리 반지름 10의 사각형 마스크라 정사각형이 확실하다. 색을 명시해야 하는 마스크라 지금 색을 그대로 옮길 수 있다. 원래 크기 근처(40~100)라 Sliced 모서리가 겹칠 걱정이 적다 |
| (나) 아이템 슬롯 | `3bee7ba0853b4fe698ff6adb5c65480e` (`Item_Slot`·`Img_BG`) | 100×100, Sliced, kind CS, 색 기록 없음(#FFFFFF로 명시) | 한 장으로 바닥+틀. 샘플 Shop에서는 `Tint_Square_R15`(`6e8e561a…`, #000000/20%) 위에 같은 크기로 겹쳐 쓴다 | 테마의 실제 아이템 슬롯이라 "슬롯 틀" 느낌이 가장 강하다. 대신 색·밝기를 보지 못했다 |
| (다) 밝은 아이템 슬롯 | `aa931a755e5949699233b817029a3e36` (`Slot_Item`·`Img_Normal`) | 105×105, Sliced, kind CS | 한 장으로 바닥+틀 | 위에 어두운 글자(#343434)를 쓰는 밝은 슬롯이라 어두운 HP 막대 옆에서 튈 수 있다 |
| 제외 | `1e5e576f…`·`30dbddd9…` | — | — | 지금 부품(둥근 모양) |
| 제외 | `e314c09b…`(`Slot_03`) | — | — | 십자 버튼과 같은 둥근 버튼 바닥 |

**그림 맞춤 방법.** 근거: msw-ui-system `component-api.md` — `SpriteGUIRendererComponent.PreserveSprite` AspectOnly(1) = 비율 유지 맞춤, `MaskComponent`(Shape Rect(0)/Circle(1)) = 자식 UI를 모양대로 자름, 원형 프로필 예시 "Sprite(테두리) + Mask + 자식 그림"; builder-protocol-ui — `mask`는 SpriteGUIRenderer가 함께 붙고, 형제 순서가 그리는 순서다(나중 형제가 위).

| 안 | 방법 | 판단 |
| --- | --- | --- |
| **(가) 추천** 자르기 + 아래로 보정 | ① `Portrait`(바깥 틀, 48×48)에 `MaskComponent` Shape Rect(0)를 붙인다. 자식은 48 사각형 밖으로 그려지지 않는다. ② `Portrait/Image`는 40×40·AspectOnly 그대로 두고 위치만 아래로 옮겨 그림을 가운데에 맞춘다. 시작값 y = -18 UI px(관찰: 그림 아래 끝이 사각형 가운데 근처, 그림 높이 약 37 → 절반만큼 내림). coder가 스크린샷 1장에서 위아래 여백을 재어 한 번만 고치고 값을 적는다 | 다른 그림·피벗이어도 자르기가 틀 밖으로 나가는 것을 막고, 보정으로 가운데에 온다. 안쪽 바닥 44 안에 그림 40이 들어가 테두리를 덮지 않는다 |
| (나) 보정만 | 자르기 없이 위치 보정(필요하면 그림 36×36으로 줄임) | 머쉬맘에는 맞지만, 피벗이 다른 그림이면 다시 튀어나올 수 있다 |
| (다) 자르기만 | 보정 없이 자르기 | 모자 윗부분이 잘리고 아래가 비어 가운데가 아니다 |

**요구:** R15 보완 ③(초상) 수정 — 정사각형 틀과 그림 가운데 맞춤. 위치·크기·그림 RUID·이름·출처(④) 그대로.

**변경 파일:** `ui/CombatScreen.ui`(UIBuilder만), `AssetList.md`(초상 틀 바닥·테두리 행을 새 부품으로). 코드·데이터 변경 없음. 목표 구조(그리는 순서): `Portrait`(바깥 `9eee37f2…` 48×48 #FFFFFF, Mask Rect) → 안쪽 바닥(44×44 `9eee37f2…` #1B223D) → `Portrait/Image`(그림). 지금 `Portrait/Line`(테두리, Image 뒤에 그림)은 안쪽 바닥으로 다시 쓰거나(그리는 순서를 Image 앞으로) 지우고 새로 만든다. **`Portrait`·`Portrait/Image`의 엔티티 id는 유지한다**(`CombatHpBarController`의 `portraitRoot`·`portraitImage` 바인딩). (나)·(다) 틀로 바꿀 때는 바깥 한 장 + Mask, 안쪽 바닥 없음.

**확인 기준(AI, 같은 버전):**

| ID | 조건·방법 | 기대 결과 |
| --- | --- | --- |
| V26 틀 구조 | UIBuilder 값, `ui_lint` | `Portrait` 48×48·x 454~502·위에서 24~72 그대로, RUID `9eee37f2…`·Sliced·#FFFFFF·MaskComponent Rect. 안쪽 바닥 44×44·#1B223D가 Image보다 먼저 그려짐. `Portrait/Image` 40×40·AspectOnly·보정 y 값 기록. `Portrait`·`Image` id 불변. 저장 상태(Portrait Enable false, Image 알파 0·빈 RUID)는 2-3과 같음. lint 오류·경고 0 |
| V27 화면 | 전투 중 스크린샷을 잘라 확대, 48 사각형 경계를 겹쳐 봄 | 틀이 정사각형(모서리만 조금 둥금), 그림 픽셀이 48 사각형 밖에 없음, 그림 위아래 여백 차이가 작음(가운데로 보임) |
| V28 회귀 | 로그·프로브 | `[VRF] CombatHpBar opponent id=1 name=머쉬맘 portrait=00763612… shown=true`, 다시 전투 뒤 재적용, 몬스터 HP 그림 로그(너비 892), 빌드 오류 0·런타임 Error 0(V11a) |

**사용자 직접 확인(V11(2-3b), PC Maker):** 1. 전투를 시작하면 위쪽 머쉬맘 HP 막대 왼쪽 초상이 작은 정사각형 틀(모서리만 살짝 둥근)이고, 머쉬맘 그림이 틀 가운데에 있으며 틀 밖으로 나오지 않는다. 2. 처치 뒤 "다시 전투"를 눌러도 같다. 3. 이름·HP 막대·Lv 라벨은 그대로다.

**스크린샷 상한:** coder 1장·tester 1장(2-3과 같음). 확대는 같은 캡처를 잘라서 본다.

**coder 절차:**

1. 시작 조건: 메인이 이 문단을 확인하고 지시. Maker 편집 모드, map01, 다른 담당이 Maker를 쓰지 않음.
2. 로드: 2-3 coder 절차의 UI 쪽(msw-ui-system + `component-api.md`, builder-protocol core + ui §3, msw-ui-kit + simplefantasy 문서).
3. **작업 트리 재저장 확인 먼저:** 지금 작업 트리에는 Maker 재저장으로 보이는 변경 3개가 있다(`ui/CombatScreen.ui` 591줄 추가·591줄 삭제, `map/map01.map` 1줄 추가 — MonsterManager `CurrentMonsterDataId: 0` 기본값, `MonsterData.userdataset` 1줄 — CoreVersion). planner가 UIBuilder로 작업 트리 `CombatScreen.ui`를 읽은 결과(2026-11-29): 엔티티 33개(루트 포함. 처음 34개로 적었던 것은 출력 줄에 빌더의 "Loaded" 안내 한 줄을 함께 센 planner 계산 오류, 2026-11-29 정정). HUD 엔티티 16개(PlayerHpBar·MonsterHpBar·LevelExpHud와 자식)의 위치·크기·RUID·색·글자·Enable·엔티티 id는 [WorkRecord "회차 2-3·2-3a 개발"](https://github.com/kkachi123/MapleWorldProject/blob/44f53e61ed80bf0515b3154982c3dca607dab750/Docs/ProjectSkill/Engineering/WorkRecords/BattleResultWorkRecord.md#회차-2-3-개발-2026-11-28-coder)에 적힌 fff90a2 값과 모두 같다. HEAD 파일을 빌더 밖에서 읽을 수 없어 나머지 17개(버튼·BattleSignals 등)의 HEAD 대조는 하지 않았다. coder는 시작 때 UIBuilder로 다시 읽어 바인딩 대상 id(2-2·2-3에 적은 것)와 버튼·BattleSignals 위치가 이전 회차 기록과 같은지 확인하고, 그 파일 위에서 2-3b를 편집한다(빌더 저장이 재저장분을 덮으므로 `CombatScreen.ui`는 2-3b `[code]`에 함께 들어간다). `map01.map`·`MonsterData.userdataset`은 이번 범위가 아니므로 고치지 않고, 위 "Maker 재저장 파일 처리"대로 [WorkRecord](https://github.com/kkachi123/MapleWorldProject/blob/44f53e61ed80bf0515b3154982c3dca607dab750/Docs/ProjectSkill/Engineering/WorkRecords/BattleResultWorkRecord.md#회차-2-3b-개발-2026-11-29-coder-정사각형-초상-틀그림-맞춤)에 적고 메인에 알린다(`map01.map`은 SHA-256).
4. UI: 위 목표 구조. `ui_lint` clean.
5. 기본 검증: V26~V28 한 Play 주기. 스크린샷 1장으로 보정 값을 재고, 고치면 그 값을 적는다(추가 스크린샷 없이, 화면 확인은 tester).
6. 인계: Stop → 편집 모드, [WorkRecord "회차 2-3b 개발"](https://github.com/kkachi123/MapleWorldProject/blob/44f53e61ed80bf0515b3154982c3dca607dab750/Docs/ProjectSkill/Engineering/WorkRecords/BattleResultWorkRecord.md#회차-2-3b-개발-2026-11-29-coder-정사각형-초상-틀그림-맞춤), AssetList, 이 문단 상태를 "구현 후 확인 대기"로. commit은 메인.

**중단 조건:** (가) 부품이 정사각형으로 보이지 않거나 깨짐(→ 메인에 보고, planner가 (나)로 바꿀지 판단), Mask가 자식을 자르지 않음, `Portrait`·`Image` id를 유지할 수 없음, 바인딩이 끊김, 범위 밖 재저장 파일이 더 생김, 환경 오류(`WAITING_ENV`).

**위험:** 다른 몬스터는 스프라이트 피벗이 달라 보정 값(-18 부근)이 맞지 않을 수 있다. 자르기 덕에 틀 밖으로는 나가지 않지만 가운데가 아닐 수 있다. 다른 몬스터를 넣을 때(4·6단계) 행별 보정 열을 검토한다([T08](#추적) 다시 볼 때 함께).

**V11(2-3b) 결과 (2026-11-29 사용자):** "모두 괜찮음" — 1~3 수락(정사각형 틀·그림 가운데·틀 밖으로 안 나옴, 다시 전투 뒤 같음, 이름·HP 막대·Lv 라벨 그대로). reviewer가 물은 선택 항목(Mask 자르기 화면을 지금 볼지)은 사용자가 따로 고르지 않아 reviewer 추천대로 **다른 몬스터 초상을 넣을 때(4·6단계) 확인**한다([T08](#추적)).

**2-3b 상태:** 끝(2026-11-29, `[code]` 778871c, 트리 a2da6130 → tester V26~V28·V11a PASS(결함 0, Mask 자르기 화면 NOT_RUN) → reviewer WAITING(결함 0) → 사용자 V11(2-3b) 수락). 구현 기록: 제품 변경은 `ui/CombatScreen.ui`(빌더)이고, `Portrait` 바깥 `9eee37f2…` 48×48 #FFFFFF + `MaskComponent` Rect, 안쪽 바닥 `Portrait/Base`(예전 `Line` id 재사용) 44×44 #1B223D, `Portrait/Image` y -18 그대로 확정이다. 관찰: 정사각형 틀·그림 가운데(위아래 여백 차 약 0.1 UI px)·틀 밖 픽셀 없음. 같은 커밋에 Maker 재저장분 2개(`map/map01.map` 1줄, `MonsterData.userdataset` 1줄)를 넣었다(아래 "Maker 재저장 파일 처리"). 근거는 WorkRecord ["회차 2-3b 개발"](https://github.com/kkachi123/MapleWorldProject/blob/44f53e61ed80bf0515b3154982c3dca607dab750/Docs/ProjectSkill/Engineering/WorkRecords/BattleResultWorkRecord.md#회차-2-3b-개발-2026-11-29-coder-정사각형-초상-틀그림-맞춤)·["QA"](https://github.com/kkachi123/MapleWorldProject/blob/44f53e61ed80bf0515b3154982c3dca607dab750/Docs/ProjectSkill/Engineering/WorkRecords/BattleResultWorkRecord.md#회차-2-3b-qa-2026-11-29-tester-독립-실행)와 ["회차 2-3a·2-3b 리뷰"](https://github.com/kkachi123/MapleWorldProject/blob/44f53e61ed80bf0515b3154982c3dca607dab750/Docs/ProjectSkill/Engineering/WorkRecords/BattleResultWorkRecord.md#회차-2-3a2-3b-리뷰-2026-11-29-reviewer-독립-실행).

### 회차 2-3 스크린샷 상한 (제안)

- coder: 최대 1장 — 전투 중 전체 화면(위 초상·이름과 아래 Lv 라벨이 한 장에 들어감).
- tester: (가) **추천** 최대 1장 — 전투 중 전체 화면. 라벨·초상 확대는 같은 캡처를 잘라서 보고, 다시 전투 뒤 값은 로그·프로브로 본다. (나) 최대 2장 — 다시 전투 뒤 화면 1장을 더한다.

### 회차 2-3 coder 절차 (사용자 선택 뒤)

1. **시작 조건:** 위 회차 나누기 2-3 행의 ③ 충족과 사용자 시작 지시를 메인이 확인. 기준 버전은 이 범위가 들어간 커밋. Maker 편집 모드, map01·`TileMapMode` 0, 다른 담당이 Maker를 쓰지 않음.
2. **로드:** msw-ui-system + `component-api.md`·`ui-fundamentals.md`·`runtime-patterns.md`, builder-protocol core + ui §3, msw-ui-kit + simplefantasy 문서, msw-sprite-ruid, msw-scripting + `verify-checklist.md`(+ `@Sync` 규칙), Q27 (가)면 msw-general `dataset.md`.
3. **읽기:** UIBuilder로 `CombatScreen.ui`(바인딩 대상 엔티티 id 기록), `MonsterManager`·`CombatHpBarController`·`LevelExpHudController` 소스, MonsterData 표 짝.
4. **UI:** Lv 라벨·띠(Q25), 초상 3개 엔티티(Q26). 기존 엔티티 id 유지, 새 초상 그림 바인딩 주입. `ui_lint` clean.
5. **데이터·스크립트:** Q27 (가)면 `portrait` 열. Q28 (가)면 MonsterManager 동기화 행 id와 비우기, 컨트롤러가 같은 행에서 이름·초상. `[VRF]` 로그: 이름·초상·행 id를 한 줄로.
6. **기본 검증:** V22~V24·V11a, V25 핵심. 스크린샷은 상한 안에서만.
7. **인계:** Stop → 편집 모드, [WorkRecord 개발 절(회차 2-3)](https://github.com/kkachi123/MapleWorldProject/blob/44f53e61ed80bf0515b3154982c3dca607dab750/Docs/ProjectSkill/Engineering/WorkRecords/BattleResultWorkRecord.md#회차-2-3-개발-2026-11-28-coder), AssetList, 이 Plan 2-3 상태를 "구현 후 확인 대기"로. commit은 하지 않는다(메인).

중단 조건: 초상 틀이 작은 크기에서 깨져 보임, 3배 Lv 라벨이 여전히 "Lv"로 읽히지 않음(사용자에게 Q23 (다)를 묻는다), 클라이언트가 MonsterData 행을 읽지 못함, 바인딩을 유지·주입할 수 없음, 정산·전투 수명 경로를 바꿔야 함, 환경 오류(`WAITING_ENV`).

## 회차 2 결과 (2026-11-29 종료)

- 판정: **READY(사용자 V11 수락)**. 회차 2는 한 승인 범위 안에서 다섯 번 구현했다. 각 단계마다 같은 버전 tester PASS(결함 0) → reviewer WAITING(제품 결함 0, 사용자 확인만 남음) → 사용자 V11 수락이다.

| 차수 | `[code]` (트리) | 범위 | 사용자 V11 |
| --- | --- | --- | --- |
| 2 | 3dd0cb6 (802df669) | R10 Level·EXP HUD, R11 레벨업 연출(Q8·Q9·Q17·Q18 (가)) | 2026-11-28 1~5 수락 + 배치 요청 4가지 |
| 2-2 | 487b5e7 (00bcd4e7) | R10 보완 ①②(EXP 노랑 `#F7DA6F`, Lv 라벨 + 외곽선 숫자), R15 ①②(플레이어 HP 왼쪽 아래, 몬스터 HP 위 가운데 900×48·이름) | 2026-11-28 1~5·노랑 두 가지·Q21 겹침 수락 + 요청 2가지 |
| 2-3 | a592baf (3288a1ee) | R10 보완 ③(Lv 라벨 3배 84×36), R15 보완 ③(초상 48×48)·④(MonsterData 행 id로 이름·초상) | 2026-11-28 1~4·Lv 라벨 수락, "초상 틀 Simple로" |
| 2-3a | fff90a2 (4676eba7) | 초상 틀 두 부품 Sliced → Simple | (2-3b로 대체) 사용자 선택 "정사각형 틀+그림 맞춤" |
| 2-3b | 778871c (a2da6130) | 초상 틀 `Tint_Square_R10` 두 겹 + Mask Rect, 그림 y -18 | 2026-11-29 "모두 괜찮음" — 1~3 수락, 회차 2 전체 수락 |

- 사용자가 고르지 않고 추천안으로 둔 것: Mask 자르기 화면 확인은 다른 몬스터 초상을 넣을 때(4·6단계, [T08](#추적) (다)).
- GameDesign §7.4에 HP 막대 위치(Q24 (가))와 초상을 반영했다(2026-11-29 planner).
- 결과·NOT_RUN은 [3단계 Feature](../Features/3_BattleResult.md)로 옮겼다. 남은 위험은 [추적](#추적) T06~T09다.
- 회차 2 종료로 3단계 요구 R01~R13·R08a·R15가 모두 완료됐다. 2026-11-29 사용자가 3단계를 완료로 판정했다(로드맵 단계 표 3번 완료 기준: 승리·사망·정산 한 번만, 전투 중 EXP 미반영·종료 후 갱신, 결과를 다시 열어도 중복 지급 없음 — 회차 1 V01·V02·V05·V07, 회차 2 V12~V17로 확인).

## 회차 1 결과 (2026-11-28 종료)

- 흐름: coder 구현·기본 검증 → 메인 `[code]` 98fc391 → 같은 버전 tester(FAIL 0) → reviewer **WAITING**(제품 결함 0, 사용자 V11만 남음) → 사용자 V11 "모두 좋음" → **READY(사용자 V11 수락)**로 종료.
- 대상 버전: ee9cb9e36449a4de6ee41a6a9d3cc7050d9b7ead(트리 f641f3414af21b862eb2f8e08a066f7a5da7cdd8, 부모 5166949). 원래 98fc391이었고, 사용자 승인으로 [WorkRecord](https://github.com/kkachi123/MapleWorldProject/blob/44f53e61ed80bf0515b3154982c3dca607dab750/Docs/ProjectSkill/Engineering/WorkRecords/BattleResultWorkRecord.md)의 로컬 경로 2줄만 고쳐 다시 만들었다. 제품 blob은 같아 coder·tester·reviewer 근거가 그대로 유효하다.
- 결과는 [3단계 Feature](../Features/3_BattleResult.md), 근거는 [WorkRecord](https://github.com/kkachi123/MapleWorldProject/blob/44f53e61ed80bf0515b3154982c3dca607dab750/Docs/ProjectSkill/Engineering/WorkRecords/BattleResultWorkRecord.md)의 개발·QA·리뷰 기록이다. 이 종료 당시는 3단계 완료가 아니었다(회차 2 남음, 3단계 완료는 2026-11-29).

### 사용자 결정 (2026-11-28, V11)

| 항목 | 결정 | 반영 |
| --- | --- | --- |
| V11 1~5 | "모두 좋음" — 모두 수락 | R01~R09·R08a·R11~R13 완료 |
| 패배 때 쓰러진 모습 | 엔진 기본 `DEAD` 모습(누운 자세가 아니라 흰 유령처럼 서 있는 모습)을 그대로 쓴다. 새 애니메이션을 연결하지 않는다 | R03. 플레이어 ActionSheet(GUARD→alert·ATTACK→attack·MOVE→walk, DEAD 엔진 기본) 변경 없음 |
| 결과 팝업 위치 | 위로 230 UI px(`UIPopup.ResultPanelOffsetY` 기본 230)를 유지한다. Plan에 없던 표시 조정이었고 사용자가 수락했다. 전투 중 정지 팝업 위치는 그대로다 | R11. 0으로 바꾸면 이전 위치 |
| 레벨업 토스트와 팝업 겹침 | 토스트 알약이 올린 팝업 위쪽 가장자리와 겹치는 것은 괜찮다 | R11. 조정 없음 |
| 세밀한 UI 구조 | "나중에 (회차 1 종료)". 회차 2(HUD·테마 Q8), 4단계(Run 결과 화면), 7단계(전체 다듬기)에서 한다 | [BattleResult-T06](#추적) |

과정 메모: reviewer 기록대로 coder는 사망 모습 사전 확인(coder 절차 2)에서 서 있는 흰 모습을 보고도 멈추지 않고 구현을 이어 가 질문 시점이 V11로 늦어졌다(새 애니메이션은 연결하지 않아 애니메이션 규칙은 지켰다). 2026-11-28 사용자가 그 모습을 그대로 수락해 되돌릴 것은 없다.

## 추적

남은 위험·임시 경로·미뤄 둔 결정이다. 다시 볼 조건이 오기 전에는 작업 승인이 아니다.

| ID | 내용 | 다시 볼 조건·시점 |
| --- | --- | --- |
| BattleResult-T01 | "다시 전투"(R12)는 검증용 임시 경로다 | 4단계 방 흐름이 대체·삭제(4단계 Plan) |
| BattleResult-T02 | `RestartBattle`에서 `RestartBattleStep`이 런타임 오류로 끊기면 `_T.restarting`이 true로 남아, 이후 모든 다시 전투 요청이 `busy`로 거부된다(Stop 전에는 복구 불가). 지금 경로에서 오류가 날 곳은 소스상 보이지 않는다(2026-11-28 reviewer 남은 위험 1) | T01 대체 때 플래그 해제를 보장하는 구조와 함께 본다(4단계). 그 전에 `reason=busy` 거부가 반복 관찰되면 결함 후보로 올린다 |
| BattleResult-T03 | 정지 팝업이 열려 있으면 `OpenResult`가 false를 돌려주는데, 서버는 `resultShown=true`라 다시 보내지 않는다. 그래서 결과 팝업 없이 ENDED에 멈출 수 있다. 게임 안에 정지 팝업을 여는 경로가 없고(Q12 (가)), 프로브 시험에서는 사망 우선 해제가 먼저 와 정상으로 열렸다(reviewer 남은 위험 2) | 전투 중 정지 팝업을 여는 경로를 만들 때([CombatCore-FU-27](CombatCore.md)·[CombatPause-F02](CombatPause.md)) 함께 확인한다 |
| BattleResult-T04 | 자동 부활 억제(`PlayerHealthComponent`의 `RespawnDuration` = 1억 초) 때문에 ACTIVE 전투 밖에서 사망하면 부활할 경로가 없다(예: 상대 몬스터가 무효인데 플레이어가 죽는 경우). `RespawnPosition`도 BattlePos2로 남는다. 지금 map01에는 다른 피해원이 없어 실제 경로는 없다(reviewer 남은 위험 3) | 4단계 Run 흐름(사망 = 한 판 종료)에서 부활·복귀를 정할 때 이 값과 함께 본다 |
| BattleResult-T05 | Play 직후 첫 실제 W 탭 1회 무반응(2026-11-28 tester 관찰, 원인 미확정, 이후 W·화면 버튼은 매번 동작). 이번 변경과의 관련은 소스상 보이지 않는다(reviewer 남은 위험 4). 사용자 V11("모두 좋음")에서는 따로 보고되지 않았다 | 사용자 플레이나 다음 tester 실행에서 다시 보이면 재현 조건을 적어 결함 후보로 올린다 |
| BattleResult-T06 | 세밀한 UI 구조(결과 팝업·토스트 배치·HUD 테마 등). 회차 1은 기존 PopupGroup·ToastGroup 모양에 결과 팝업만 230 UI px 올린 상태로 수락했다 | 사용자 결정(2026-11-28): 회차 2(HUD·테마 Q8), 4단계(Run 결과 화면), 7단계(전체 다듬기). planner 제안: 결과 팝업 위치·토스트 겹침도 4단계 결과 화면 구성 때 함께 다시 본다. 2026-11-28 사용자 요청으로 회차 2-2에서 HP 막대 배치·EXP 색·Lv 글자를 바꾼다(R15·R10 보완). 그때 생기는 토스트·결과 팝업과 보스형 HP 막대의 겹침(Q21)도 4단계에서 다시 본다. 2026-11-29 회차 2 종료: HUD 테마(simplefantasy)·배치는 사용자 수락. 남은 것은 4단계(Run 결과 화면, Q21 겹침)와 7단계(전체 아트·임시 에셋 Lv 라벨·초상) |
| BattleResult-T07 | `LevelExpHudController`의 동기화 도착 전 가드(`level <= 1 and exp == 0 and required == 0`이면 그리지 않음)는 데이터로 추정한다. 틀리는 경우 3가지(지금 경로 없음, 2026-11-28 회차 2 reviewer): ① `PlayerLevelData`를 한 행(Lv1이 최고 레벨)으로 고치면 "MAX"를 끝내 그리지 않는다(`PlayerLevelCatalog`는 한 행 표를 유효로 받음). ② 레벨 표가 무효면 `RequiredExp` 0이 남아 HUD가 그려지지 않는다(스폰도 거부되어 표시만 영향). ③ `.ui`에 저장된 "EXP 0 / 100"은 고정 글자라 Lv1 필요량을 바꾸면 도착 전 한 프레임 옛 숫자가 보일 수 있다 | `PlayerLevelData` 구조를 바꿀 때, 5단계 영구 저장 연결 때, 또는 7단계 HUD 다듬기 때 "동기화 도착" 판단 방식(예: `RequiredExp` 기본값을 도달 불가 값으로)으로 함께 고친다. 회차 2-2·2-3에서는 고치지 않는다. **2026-12-06 정리(5단계 회차 1 R03, `[code]` 62e9bea, reviewer READY):** 데이터 추정 가드를 `PlayerLevelComponent.Ready`(@Sync) 신호로 바꿨다. 서버가 값(불러온 Level·EXP 포함)을 적용한 뒤 `Ready`를 켜고, `LevelExpHudController`는 `Ready` 전에는 그리지 않는다. 재접속 첫 HUD가 저장 값과 같음을 확인했다(GrowthSave-V02). ①(한 행 표)은 판단이 데이터에 기대지 않게 돼 경로가 없어졌다(코드 대조, 실행 시험 아님). ②(표 무효)·③(`.ui` 고정 글자 한 프레임)은 따로 시험하지 않았다 — 7단계 HUD 다듬기 때 본다 |
| BattleResult-T08 | 몬스터 이름·초상 출처. 2-2 당시 위쪽 몬스터 HP 막대의 이름은 클라이언트가 현재 몬스터 엔티티 이름을 읽었다. 서버가 스폰 때 MonsterData `name`을 엔티티 이름으로 쓴다는 암묵 규칙에 기댔다. 위험 3가지(2026-11-28 회차 2-2 reviewer): ① 스폰 이름을 고유 이름·영문 키로 바꾸면 화면 이름이 깨진다. ② 엔티티 이름은 현지화 키가 아니다. ③ 현재 상대가 없어져도 이름을 지우지 않는다. 지금 경로(머쉬맘 하나, 이름 그대로)에서는 드러나지 않는다 | **①③ 닫힘**(2026-11-28 사용자 Q28 (가), 2-3 a592baf: 서버 `@Sync CurrentMonsterDataId` 한 행에서 이름·초상을 함께 읽고 0이면 둘 다 비움. 2-3 reviewer 타당 판정, 2026-11-29 회차 2 사용자 수락). 남은 것: **②** 현지화(LocaleDataSet)를 도입할 때 `name` 열을 현지화 키로 바꾸면서 고친다. 함께 볼 것: **(가)** `CurrentMonster`(nil)와 `CurrentMonsterDataId`(0)의 짝은 `DoSpawn`·`OnEndPlay` 두 자리에서 손으로 맞췄다. 4단계 상대 배정 등에서 `CurrentMonster`를 비우는 새 경로를 만들면 행 id도 함께 비운다(2-3 reviewer 남은 위험 2). **(나)** 초상 그림 위치 보정(머쉬맘 y -18)은 스프라이트 피벗마다 달라질 수 있다. 다른 몬스터 초상을 넣을 때(4·6단계) MonsterData에 행별 보정 열을 둘지 정한다. **(다)** 같은 때 `Portrait`의 `MaskComponent`(Rect)가 틀 밖을 실제로 자르는지 화면으로 확인한다. 지금은 컴포넌트 값·런타임 프로브만 확인했고 자르기 화면은 NOT_RUN이다(2026-11-29 reviewer 추천, 사용자가 따로 고르지 않아 추천 유지). 빈 `portrait` 행 경로 화면도 그때 본다 |
| BattleResult-T09 | `CombatHpBarController.ApplyOpponentInfo`는 UI 엔티티가 아직 무효여도 적용 기록(`appliedDataId`)을 남긴다. UI가 상대 행 id보다 늦게 유효해지면 같은 상대 동안 이름·초상을 다시 그리지 않을 수 있다. 지금 경로에서는 coder·tester 실측상 정상이다(첫 프레임 id 0 → 다음 프레임 id 1)(2026-11-28 회차 2-3 reviewer 남은 위험 1) | 7단계 HUD 다듬기 때 "그리기에 성공했을 때만 기록"으로 바꾼다. 그 전에 이름·초상이 비어 남는 화면이 관찰되면 결함 후보로 올린다 |

회차 1의 NOT_RUN(실제 맵 이탈 중 종료, 모바일·실기기 터치, 재접속, 다중 접속, 화면의 예고 칸·이펙트 잔존, 사망 상태와 함께인 동시 불능 등)은 [3단계 Feature](../Features/3_BattleResult.md) "반영 결과·확인 범위"에 있다. 실제 맵 이탈은 [CombatFoundation-F03](CombatFoundation.md)에서 추적한다(시점: 5단계 회차 2, 2026-12-05 씬 분리).

## 회차 1 coder 절차

### 시작 조건

1. ~~사용자 구현 지시(메인 확인)~~ **충족**: 2026-11-28 사용자 "회차 1 시작"(2026-11-20 "Plan만 커밋" 뒤의 별도 지시).
2. ~~아래 "회차 1 기본값"(Q10~Q16)에 사용자 확인~~ **충족**: 2026-11-20 사용자 "모두 기본값"(Q10~Q16 모두 (가)), 스크린샷 상한 확정.
3. 기준 버전: 이 Plan 확정이 들어간 커밋. `git status --porcelain`이 비어 있거나, 범위 밖 변경이 있으면 SHA-256을 run에 적고 커밋에서 뺀다.
4. Maker 편집 모드, Play 중 아님, `maker_get_current_map`이 map01·root id와 일치. `MapBuilder.read("map/map01.map").getTileMapMode()` = 0.
5. 다른 담당이 Maker를 쓰고 있지 않음(tester·reviewer 종료 확인).

### 순서

1. **스킬·참조 로드**: msw-scripting + `references/verify-checklist.md`, msw-general `references/dataset.md`·`model.md`·builder-protocol(core + model, map을 고칠 때만 map), msw-defaultplayer, msw-ui-system + `references/runtime-patterns.md`·`component-api.md`, builder-protocol-ui §3, `references/animation-state.md`(사망 모습·몬스터 stand).
2. **사망 모습 사전 확인(애니메이션 규칙)**: 코드 변경 전에 지금 플레이어가 HP 0일 때 보이는 모습(엔진 기본 `DEAD` 매핑)을 Play에서 확인하고 스크린샷 1장(상한에 포함)을 남긴다. 자동 부활만 막아 **기존 모습을 그대로 유지**할 수 있으면 새 애니메이션을 연결하지 않는다. 기존 모습이 "쓰러진 모습"으로 보이지 않거나 부활을 막으면 모습이 바뀌면 **멈추고** 기존 세팅 목록(플레이어 ActionSheet GUARD→alert·ATTACK→attack·MOVE→walk, DEAD는 엔진 기본)과 후보 동작을 메인에 넘겨 사용자에게 묻는다. 몬스터 stand·Home 복귀(jump)는 기존 세팅이라 해당하지 않는다. 레벨업은 회차 1에서 문구 토스트뿐이라 해당하지 않는다(회차 2 연출은 Q9에서 같은 규칙).
3. **데이터**: MonsterStatData.csv에 `KillExp` 열 추가, PlayerLevelData 짝 생성(위 CSV) → `maker_refresh_workspace` → `maker_build_logs`.
4. **로더**: KillExp·레벨 표 읽기와 검증, 경고 1회, 무효면 스폰 거부.
5. **Level 소유자**: 플레이어 컴포넌트, 정산 함수(전투 id 중복 거부, 이월·다단·최고 레벨), 정산 기록(R08a), `@Sync` 표시 값. 모델에 붙일 때 ModelBuilder.
6. **전투 수명**: 전투 id 발급, 승리·패배·동시(패배 우선)·중단 확정 1회, 승리 때 정산 호출, 결과 표시 신호.
7. **패배 표시**: 자동 부활 억제, 쓰러진 모습 유지(2번 결과대로), 몬스터 공격·효과 취소 → Home → stand, 결과 표시 동안 공격 시작 없음.
8. **결과 팝업·토스트·입력 차단**: 정지 없이 여는 UIPopup 경로, 결과 내용, 레벨업 토스트, 입력 차단 출처 추가·해제.
9. **다시 전투**: 요청 검증, 이전 몬스터 제거·새 스폰, 플레이어 BattlePos2·최대 HP·부활, 입력 차단 해제, 새 전투 id. 이전 전투의 정지 저장 목록·칸 표시·이펙트 추적이 남지 않게 한다.
10. **HP 표시 하한**.
11. **`[VRF]` 로그**: 전투 id·결과·정산(grantedExp, Level·EXP 전후)·다시 전투·스폰 거부 이유.
12. **기본 검증**: 아래 AI 기준 V01·V02·V04(Stop)·V05·V06·V07·V09·V11a를 한 Play 주기 안에서 최소 1회씩, V10 핵심 회귀(피해 일치·×2.2·die 1회). 스크린샷은 상한 안에서만.
13. **인계**: Stop → 편집 모드 확인, [WorkRecord 개발 절](https://github.com/kkachi123/MapleWorldProject/blob/44f53e61ed80bf0515b3154982c3dca607dab750/Docs/ProjectSkill/Engineering/WorkRecords/BattleResultWorkRecord.md#2026-11-28-coder)(변경 파일·검증·미실시·Maker 재저장 목록), 이 Plan 회차 1 상태를 "구현 후 확인 대기"로. commit은 하지 않는다(메인).

### 중단 조건

- 사망 모습이 기존 설정으로 유지되지 않음(위 2번) → 사용자 질문으로 돌린다.
- 결과 팝업을 정지 없이 열려면 기존 전투 중 정지 팝업 경로의 동작을 바꿔야 함 → 멈추고 planner·사용자 판단.
- map01.map·`Global/` 파일을 위 표 밖으로 고쳐야 함 → 범위 확인.
- 2단계 회귀(V10) 실패를 같은 회차에서 두 번 고쳐도 남음 → 보고.
- 환경 오류(MCP 인증·연결, 다른 월드, Stop 실패, 도구 거절) → [EnvGuides](../../EnvGuides/README.md)대로 `WAITING_ENV`.

### Maker 재저장 파일 처리

- Refresh가 새로 만든 이번 회차 파일의 `.codeblock`·`.directory`는 `[code]` 커밋에 넣는다(직접 만들거나 고치지 않음).
- 이번 범위가 아닌 파일을 Maker가 다시 저장하면(CoreVersion 1줄 등, 예: `Global/common.gamelogic`, `ui/*.ui`, 다른 `.userdataset`, `map/map01.map`) 경로와 diff 요약을 [WorkRecord](https://github.com/kkachi123/MapleWorldProject/blob/44f53e61ed80bf0515b3154982c3dca607dab750/Docs/ProjectSkill/Engineering/WorkRecords/BattleResultWorkRecord.md#개발-기록)에 적고 메인에 알린다. 기본은 분리([FileStructure §7](../FileStructure.md) "범위 밖 재저장")이며, 메인이 `[ops]`로 따로 커밋하거나 남긴다. `map/map01.map`은 이번에 의도적으로 고치지 않았다면 커밋에 넣지 않고 SHA-256을 적는다.
- `ui/PopupGroup.ui`·플레이어 모델처럼 이번에 빌더로 고친 파일은 `[code]` 커밋에 넣는다.
- **회차 2에서 위 기본과 다르게 처리한 사실(2026-11-29, 기록만):** 2-3a 뒤 작업 트리에 Maker 재저장분 3개가 생겼다. `ui/CombatScreen.ui`(키 순서·파생 값 `Position.y`), `map/map01.map`(MonsterManager에 2-3에서 더한 `@Sync` 속성의 기본값 `"CurrentMonsterDataId": 0` 한 줄), `MonsterData.userdataset`(`CoreVersion` 26.10 → 26.11 한 줄). 메인이 세 파일을 모두 2-3b `[code]` 778871c에 넣었다. 사유: ① `CombatScreen.ui`는 2-3b 빌더 저장이 재저장분 위에 얹혀 나눌 수 없다. ② 나머지 두 줄은 값·동작 변화가 없다(map01은 2-3 코드가 만든 속성의 기본값). ③ `[ops]` 커밋은 커밋 때 push하는데, push하면 아직 push하지 않은 회차 `[code]` 커밋(3dd0cb6~fff90a2)이 함께 나가 "회차 커밋은 회차 종료 때 한 번에 push"와 충돌한다. 커밋 메시지 본문과 run에 포함 사실을 적었고, reviewer가 blob 비교로 의미 차이 없음과 처리 타당을 확인했다([WorkRecord "회차 2-3a·2-3b 리뷰" > "Maker 재저장분을 이 `[code]` 커밋에 넣은 처리"](https://github.com/kkachi123/MapleWorldProject/blob/44f53e61ed80bf0515b3154982c3dca607dab750/Docs/ProjectSkill/Engineering/WorkRecords/BattleResultWorkRecord.md#maker-재저장분을-이-code-커밋에-넣은-처리)). 이 Plan은 규칙을 바꾸지 않는다. 이후 CLAUDE.md 규칙으로 승격(b7c267d, 2026-11-29 사용자 결정 "회차 중 Maker 재저장분").

### 스크린샷 상한 (CombatCore-FU-18 적용)

화면 표시 확인이 필요한 항목만 찍는다. 그 밖은 로그·프로브로 확인한다.

- coder: 최대 4장. 사망 모습 사전 확인 1, 승리 결과 팝업 1, 패배 결과 팝업(HP 0 문자 포함) 1, 레벨업 토스트 1.
- tester(회차 1): 최대 5장. 승리 팝업, 패배 팝업과 HP 0 문자·몬스터 stand, 레벨업 토스트, 다시 전투 직후 화면, 결과 팝업 중 입력 차단 상태.
- 회차 2: 2026-11-28 planner 제안은 [회차 2 스크린샷 상한](#회차-2-스크린샷-상한-제안)이다(2026-11-28 사용자 확정: coder 3·tester 3).
- 2026-11-20 사용자 확정: coder 4장, 회차 1 tester 5장.

## 확인 기준

### AI 확인 (tester, 같은 버전)

결과는 `[VRF]` 로그·`maker_execute_script` 프로브·서버 값으로 본다. 로그만으로 화면 통과를 주장하지 않는다.

| ID | 조건·방법 | 기대 결과 |
| --- | --- | --- |
| V01 승리 1회 | 자연 공격으로 머쉬맘 HP 0. 치명타 뒤 남은 타격·HitEvent가 더 오게 한다 | 승리 종료 1회, 정산 1회, grantedExp = 120(Lv1 시작이면 Lv2·EXP 20). 치명타 직전까지 Level·EXP 불변. 결과 팝업은 die 끝 프레임 뒤에 열림 |
| V02 패배 1회 | 가드·회피 없이 맞아 HP 0. O-3(FU-28) 재현 기록: 사망 시각, 몬스터 상태·구간·x, `[VRF] CombatPause abort`를 같은 시계로 | 패배 종료 1회, EXP 0 기록(R08a), 5초 이상 지나도 자동 부활·전투 재시작 없음, 몬스터는 공격 취소 뒤 Home x에서 stand, 결과 표시 동안 몬스터 공격 시작 0 |
| V03 동시 전투 불능 | 프로브로 같은 서버 처리 순간 양쪽 치명 피해 | 패배 1개, 정산 EXP 0, 결과 팝업 1개 |
| V04 중단 | 전투 중 Stop, 정지 프로브 중 Stop. 맵 이탈은 실제 경로가 없어 NOT_RUN(4단계 [CombatFoundation-F03](CombatFoundation.md)) | 정산·결과 0, 남은 예약·입력 차단·UI 없음, 다음 Play 정상 시작 |
| V05 중복 지급 방지 | 같은 전투 id로 정산 함수 2회, 결과 팝업 2회 열기, 클라이언트에서 정산·다시 전투 요청 2회 | EXP 증가 1회, 클라이언트 정산 요청 거부, 다시 전투 1회 |
| V06 다시 전투 반복 | 승리·패배 뒤 다시 전투를 3회 이상 | 매번 새 전투 id, 새 머쉬맘 HP 100, 플레이어 BattlePos2·HP 100(패배 뒤 부활), Level·EXP·기록 유지. 이전 공격·효과·칸 표시·입력 차단 잔존 없음 |
| V07 Level 계산 | 프로브로 EXP를 경계 근처에 둔 뒤 정산: 정확히 필요량, 1 초과, 여러 레벨 한 번에, Lv4→Lv5, Lv5에서 승리 | 이월·다단 상승. Lv5 도달 때 넘친 양 버림·EXP 0, Lv5에서 grantedExp 0. 기록의 Before·After 일치 |
| V08 데이터 오류 | KillExp 빈 칸, 레벨 표 열 누락·Level 빈틈·잘못된 수(임시 변경 → 원 바이트 복원, SHA-256 일치) | 빈 칸은 default 행(0). 무효 표는 경고 1회·스폰 거부. 복원 뒤 정상 로드 |
| V09 HP 표시 하한 | 치명 피해가 남은 HP보다 큰 패배 | 플레이어 HP 문자·바 0. 피해 숫자는 실제 피해값 |
| V10 2단계 회귀 | 예고·대응, HitEvent 합 = HP 감소, ×2.2 반격, 슬로우·그로기, die 1회 정지, 정지 프로브·사망 우선 | 2단계와 같다 |
| V11a 빌드·로그 | refresh 뒤 `maker_build_logs`, Play 중 `maker_console_logs` | 빌드 오류 0, 런타임 Error 0. 새 Warning은 원인 기록 |

회차 1 결과: tester(ee9cb9e와 제품 blob이 같은 98fc391) FAIL 0. V04(맵 이탈)·V08(3건)·V10(사람 타이밍·화면 이펙트)은 일부 NOT_RUN이다. 판정별 근거는 [WorkRecord QA 기록](https://github.com/kkachi123/MapleWorldProject/blob/44f53e61ed80bf0515b3154982c3dca607dab750/Docs/ProjectSkill/Engineering/WorkRecords/BattleResultWorkRecord.md#회차-1-qa-2026-11-28-tester-독립-실행).

### 사용자 직접 확인 (V11, PC Maker, 회차 1)

**결과: 2026-11-28 사용자 "모두 좋음"으로 1~5 수락**(결정 내용은 [회차 1 결과](#회차-1-결과-2026-11-28-종료)). 모두 게임 안 실제 경로가 있다.

1. 머쉬맘을 처치하면 die 끝 모습에서 멈춘 뒤 승리 팝업이 뜨고, 획득 EXP 120과 Level·EXP 전→후(처음이면 Lv1 → Lv2), 레벨업 토스트가 보인다.
2. 일부러 맞아 HP가 0이 되면 쓰러진 채 패배 팝업이 뜬다. 5초가 지나도 일어나지 않고, 플레이어 HP 문자는 0이며, 머쉬맘은 처음 자리에서 서 있다.
3. "다시 전투"를 누르면 새 머쉬맘과 새 전투가 시작되고, 플레이어는 가운데 칸에 HP 가득으로 선다. Level·EXP는 이전 값 그대로다. 처치를 반복해 두 번째 레벨업을 본다(승리 1회 120 EXP: 두 번째 승리 뒤 Lv2·EXP 140, 세 번째 승리에 누적 360으로 Lv3·EXP 110. 패배한 전투는 EXP 0이라 세지 않는다. 2026-11-28 tester·reviewer 지적으로 "누적 270" 오기 수정).
4. 결과 팝업이 떠 있는 동안 방향키·WASD·화면 버튼이 전투 동작을 하지 않는다.
5. (FU-27 일부) 결과 팝업과 레벨업 토스트의 모양, "다시 전투" 버튼 동작에 이상이 없다.

**프로브 시연**(경로 없음, 사용자가 원할 때만): 동시 전투 불능. tester가 Play 중 `maker_execute_script`로 같은 서버 처리 순간에 플레이어·머쉬맘 HP를 0으로 만들고, 사용자는 패배 팝업 하나만 뜨고 EXP 0인지 본다. 프로브로 수락하면 실제 경로 확인은 V03 행으로 계속 추적한다. 최고 레벨(Lv5)은 실제 경로가 있으나(여섯 번 승리) 길어서 V11 필수 항목에서 뺐다. 원하면 직접 해 본다.

**NOT_RUN 예정(통과로 세지 않음):** 모바일·실기기 터치, 실제 맵 이탈 중 종료, 재접속 뒤 Level(세션 메모리라 범위 밖), 다중 접속, 판 단위 EXP 회수·Run 결과의 "다시 열기"(4단계).

## 4단계로 넘기는 것

- **실패 시 그 판 EXP 전부 회수(레벨 되돌림 포함)**: R08a 기록의 같은 `runId` 첫 정산 `levelBefore`·`expBefore`로 되돌리는 방식을 기본안으로 4단계 Plan에서 정한다. 회수 뒤 표시·결과 화면의 획득 내역(`grantedExp` 합)·회수 문구도 그때 정한다.
- `runId` 발급과 전투 id 접두(Q13 (가)의 확장).
- `BattleResult-T01`(다시 전투) 대체·삭제, 방 진입 때 상대 키 입력(Q11). 그때 `BattleResult-T02`(restarting 플래그 해제 보장)도 함께 본다.
- `BattleResult-T04`: Run 사망 흐름에서 부활·복귀를 정할 때 자동 부활 억제 값(`RespawnDuration`)·`RespawnPosition`을 함께 정한다.
- `BattleResult-T06` 중 Run 결과 화면의 세밀한 UI 구조(2026-11-28 사용자 "나중에")와 레벨업 토스트·결과 팝업이 위쪽 몬스터 HP 막대에 겹치는 것(Q21). HUD·테마는 회차 2에서 끝났고, 전체 다듬기는 7단계다.
- `BattleResult-T08` (가) `CurrentMonster`를 비우는 새 경로를 만들면 행 id도 함께 비운다. 다른 몬스터를 넣을 때(4·6단계) (나) 행별 초상 보정 열 검토와 (다) Mask 자르기 화면 확인.
- GameDesign §7.4 위쪽 가운데의 "마을명 · Stage n/10" 자리를 보스형 몬스터 HP 막대와 겹치지 않게 다시 정한다(Q24 (가)).
- 맵 이탈 중 종료(V04 NOT_RUN), CombatFoundation-F03·CombatPause-F01.

## 위험·주의

- **자동 부활 억제:** 엔진 기본 5초 부활이 남으면 패배 뒤 전투가 저절로 이어진다. 막는 방법이 서버·클라이언트에서 같게 보이는지, 부활을 막아도 `DEAD` 모습이 유지되는지 확인한다(위 coder 절차 2).
- **UIPopup 정지 거부:** 사망 상태에서는 정지 요청이 거부된다. 결과 팝업은 정지 없이 여는 별도 경로로 열고, 전투 중 정지 팝업 경로는 그대로 둔다. 두 경로가 `_UIPopup.isOpen`을 같이 쓰면 입력 차단 해제 순서를 확인한다.
- **같은 처리 순간 경쟁:** 서로 다른 틱이면 먼저 확정된 쪽의 사망 처리가 상대의 대기 공격을 취소한다는 가정을 coder가 소스로 확인한다. 다르면 R04 적용 지점을 다시 정한다.
- **@Sync 중간값:** Level·EXP를 따로 동기화하면 잠깐 맞지 않는 조합이 보일 수 있다. 결과 팝업은 정산 기록 값을 쓴다.
- **세션 메모리:** Stop·Play 다시 시작이면 Lv1로 돌아간다. 저장 실패로 기록하지 않는다.
- **재스폰 잔존:** 기존 `DoSpawn`은 새 몬스터를 만든 뒤 이전 것을 지운다. die로 멈춘 이전 몬스터·정지 저장 목록·칸 표시·이펙트 추적이 남지 않는지 본다.
- **Home 미기록:** `OrangeMushroomAttack.Home`은 첫 공격 때 잡힌다(`HomeCaptured`). 첫 공격 전에 패배하는 경우 Home이 없으면 지금 위치에서 stand로 둔다(제안, V02에서 확인).
- **MSW 공통:** 새 `.mlua`는 Refresh로 `.codeblock`이 생겨야 등록된다. `.model`·`.ui`는 빌더 전용. UI 컴포넌트는 서버에서 nil. Play 중 편집·refresh 금지.

## 이전 단계 후속 항목 분류

| ID | 분류 | 처리 |
| --- | --- | --- |
| CombatCore-FU-18 | 3단계 적용 | 위 "스크린샷 상한". 다음 Plan에서도 계속 적용 |
| CombatCore-FU-22 | 3단계 포함 | R13, V09. **회차 1 완료**(V09 PASS, V11 2번 HP 문자 0 수락) |
| CombatCore-FU-27 | 일부 포함·일부 이월 | 결과 팝업·레벨업 토스트가 실제 경로가 되어 V11 5번에 모양·버튼 확인을 넣었다(**회차 1 V11 수락**). **전투 중 팝업 정지와 정지 중 이펙트 화면**은 3단계에도 경로가 없어 이월한다(Q12). CombatPause-F02의 팝업·토스트 화면도 같은 범위만 볼 수 있다. 그 경로를 만들 때 [BattleResult-T03](#추적)도 함께 본다 |
| CombatCore-FU-28 | 일부 포함 | 패배 때 몬스터 공격 취소 → Home → stand(R03, O-1 경로)와 O-3 재현 기록(V02). **회차 1 결과:** 패배 경로는 V02 PASS·V11 2번 수락, 정지 팝업 중 Stop은 V04 PASS. 실제 맵 이탈은 NOT_RUN으로 CombatFoundation-F03·CombatPause-F01에 남는다(시점: 5단계 회차 2, 2026-12-05 씬 분리). 취소 뒤 이펙트 끝까지 재생(FQ-3 (가))은 바꾸지 않았다 |

[2단계 후속 계획](CombatCore.md)의 해당 행 상태는 회차 결과에 맞춰 메인 지시로 갱신한다.

## 남은 질문

### 회차 1 결정 (2026-11-20 사용자 확정, "모두 기본값" = 모두 (가))

| ID | 확정 (가) | 고르지 않은 대안 |
| --- | --- | --- |
| Q10 | (가) 전투 시작 문구·준비 시간 없이 지금처럼 바로 시작(상태 경계만). 시작 연출은 4단계 암전과 함께 정함 | (나) "전투 시작" 문구와 준비 시간(값 필요, R14 추가) |
| Q11 | (가) 3단계는 "전투 시작 입력 = 상대 몬스터 키 1개"만. 전투 방의 일반 몬스터 선택 규칙은 4단계 Plan. 이미 정한 것: 5번 중간보스·10번 최종보스(머쉬맘) | (나) 지금 선택 규칙을 정해 GameDesign에 넣음 |
| Q12 | (가) 전투 중 팝업을 여는 새 경로는 만들지 않음. FU-27 정지 화면은 계속 추적 | (나) 전투 중 일시정지 버튼을 새 요구로 추가 |
| Q13 | (가) 전투 id = 서버 발급(플레이어 userId + 세션 안 순번). 4단계에서 runId를 앞에 붙임 | (나) 몬스터 엔티티 id 기준(재스폰마다 바뀌어 Run 연결이 어려움) |
| Q14 | (가) HP 문자·바만 0 하한, 피해 숫자는 실제 피해값 | (나) 피해 숫자도 남은 HP까지만 |
| Q15 | (가) 패배 때 몬스터는 기존 복귀 동작(Home으로 jump 포물선)으로 돌아가 stand. 이미 Home이면 바로 stand | (나) 이동 연출 없이 Home으로 즉시 옮기고 stand |
| Q16 | (가) 결과 팝업 버튼은 "다시 전투" 하나. 누르면 팝업이 닫히고 새 전투 시작(닫기만 하는 버튼 없음) | (나) "닫기" 버튼도 둠(닫은 뒤 다시 여는 경로가 필요) |

### 회차 2-3 질문 (2026-11-28 사용자 확정: 모두 (가))

Q25(Lv 라벨 크기)·Q26(초상 위치·크기)·Q27(초상 그림 출처)·Q28(이름·초상 묶는 방법)과 2-3 스크린샷 상한은 [회차 2-3 범위](#q25q28-사용자-결정-필요)에 추천안과 함께 있다.

### 회차 2-2 질문 (2026-11-28 사용자 확정: 모두 (가))

Q19(보스형 HP 막대 모양)·Q20(몬스터 이름)·Q21(결과 표시 때 겹침)·Q22(EXP 노랑 색)·Q23(Lv 표시 방식)·Q24(GameDesign §7.4 반영)는 [회차 2-2 범위](#q19q24-사용자-결정-필요)에 추천안과 함께 있다.

### 회차 2 전에 정할 질문 (2026-11-28 사용자 확정: 모두 (가))

| ID | 질문 | 추천안 | 대안 |
| --- | --- | --- | --- |
| Q8 | 하단 Level·EXP 막대 모양·에셋 | (가) simplefantasy `Slider_HP_01`(지금 버튼과 같은 테마). 후보 표는 [회차 2 범위 > Q8 후보](#q8-후보--levelexp-막대-모양) | (가2) simplefantasy 초록 EXP 마스크, (나) casualrpg `EXP_Bar_1`(테마 섞임), (다) cutecasual(테마 섞임), (라) 임시 막대+숫자(HP 바와 같은 방식) |
| Q9 | 레벨업 연출·소리 | 이펙트 (가) `LevelUp_Fast` 빛기둥 + 소리 (가) `AchievmentComplete`. 후보 표는 [회차 2 범위 > Q9 후보](#q9-후보--레벨업-이펙트소리) | 이펙트 (나) 금색 별·(다) 금색 고리, 소리 (나)·(다), (라) 문구만(토스트만 유지) |
| Q17 | HUD 값 변경·레벨업 연출 시점 | (가) 정산 순간(머쉬맘 HP 0, die 재생 중). HUD는 `@Sync` 값이 바뀔 때 바로 바꾸고, 연출도 그때 재생한다. 팝업 덮개에 가리지 않는다. 토스트는 지금처럼 팝업이 열릴 때 | (나) 결과 팝업이 열릴 때 HUD 변경·연출·토스트를 함께(연출이 검은 60% 덮개 아래라 어둡다) |
| Q18 | 숫자 모양·최고 레벨·채움 | (가) "Lv.N"과 "EXP a / b", 최고 레벨은 "MAX"와 가득 찬 막대, 채움은 바로 바뀜(채움 애니메이션은 7단계) | (나) 메이플식 비율 함께 "EXP a / b (p%)"(소수 자리는 사용자가 정함), (다) 채움 애니메이션도 이번 회차에 넣음 |
