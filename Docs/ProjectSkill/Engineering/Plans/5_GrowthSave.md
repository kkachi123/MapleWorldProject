# 5단계 — GrowthSave — 성장·저장 계획

## 목표·상태

한 판(Run) 밖에서 쌓이는 **영구 성장**(메소·Level·EXP·스킬 포인트·제작 장비와 강화 단계·스킬 레벨·장착 설정)이 서버에서 계산되고 DataStorage에 저장돼, Stop 뒤 다시 Play(재접속)해도 그대로 남는다. 레드 메소·상점 장비·한 판 한정 강화는 지금처럼 판이 끝나면 사라지고 저장되지 않는다. 플레이어는 시작 화면에서 대장간(제작·강화), 스킬 강화, 프로필(장비·액티브 1개·패시브 3개)을 쓰고, 그 결과가 다음 판의 실제 전투 수치에 들어간다.

- 상태: **회차 1 완료(2026-12-06 reviewer READY, `[code]` 62e9bea, 사용자 V16 "다 됨.", run `.pipeline/20261205-stage5-r1/run.md`). 회차 2~5는 구현 승인 전.** Q1~Q10(2026-12-05)·Q22~Q25(회차 2, 모두 추천안) 확정, Q11~Q21은 해당 회차 전. 확정 내용은 [사용자 결정 Q1~Q10](#사용자-결정-2026-12-05-q1q10)과 [사용자 결정 씬 분리](#사용자-결정-2026-12-05-씬-분리)(2026-12-05, 5회차로 바뀜). 회차 1 결과는 [회차 1 결과](#회차-1-결과-2026-12-06-종료), 회차 2는 [회차 2 시작 조건](#회차-2-시작-조건)이 모두 채워져야 시작한다. 회차 3~5의 요구·데이터는 해당 질문 답 전까지 초안이다.
- run: `.pipeline/20261205-stage5-plan/run.md`(메인 관리). 기준 버전 eb20d6e(문서 기준, 마지막 제품 `[code]` 421cf02).
- FeatureKey: **GrowthSave**. 로드맵 단계 이름 "성장·저장"을 영어 PascalCase로 옮겼다(앞 단계 CombatCore·BattleResult·StageRun과 같은 방식). 파일 규칙 `{단계}_{FeatureKey}.md`, 요구·확인 ID 접두사 `GrowthSave-`.
- 상위 규칙: [로드맵 §1 데이터 원칙·확장 원칙, §2 5단계 행, §3 "5:"·"4:"·"9:", 2단계 회차 B 설명](../DevelopmentRoadmap.md), [GameDesign §1·§2·§3·§6(영구 성장과 한 판 한정 성장)·§7.2·§7.3·§7.4·§7.6·§8](../GameDesign.md), [4단계 Plan "4단계 완료 판정"·추적](4_StageRun.md#4단계-완료-판정-2026-12-05).

## 사용자 결정 (2026-12-05, Q1~Q10)

2026-12-05 사용자가 막는 질문 Q1~Q10을 모두 추천안으로 골랐다(메인 채팅 선택 답). 질문 원문과 선택지는 [막는 질문](#막는-질문-회차-1-시작-전--2026-12-05-답-모두-추천안)에 남긴다. 견본 숫자는 확정이 아니라 나중에 고칠 수 있는 초안이다.

| ID | 결정 |
| --- | --- |
| Q1 | 4회차. 1 저장·메소·시작 화면 → 2 장비·대장간·스타포스·합산 → 3 스킬·프로필 → 4 잠재능력. 5단계 완료 판단은 회차 1~4를 모두 마친 뒤. **2026-12-05 [씬 분리 결정](#사용자-결정-2026-12-05-씬-분리)으로 새 회차 2(Title 맵·맵 선택·맵 이동)가 들어가 5회차가 됐다** |
| Q2 | Play → 로드 → 시작 화면 → "던전 시작" → 판. 결과 화면 버튼은 "시작 화면으로" 하나. 아직 없는 대장간·스킬 강화·프로필 버튼은 "준비 중" 잠금으로 보인다. 4단계 Q3(Play 시작 때 자동 시작, 결과 버튼 "재도전")를 대체한다 → [4단계 계약 영향](#q2로-바뀌는-4단계-동작-계약). **2026-12-05 씬 분리 결정으로 이 map01 위 시작 화면은 회차 1의 임시 진입점이 되고, 회차 2에서 Title 맵으로 옮긴다(결과 버튼은 "Title로")** |
| Q3 | 메소 획득원 = 전투 승리 고정 메소 + 보물 결과의 메소 줄. 견본 일반 10·중간보스 30·최종보스 60(나중에 수정 가능) |
| Q4 | 메소는 얻는 즉시 보유 메소에 더하고 실패·중단해도 유지한다. 결과 화면에 "이번 판 메소 +n"을 보인다. 실패 비율이 없으므로 `GrowthRuleData.FailMesoKeepRate` 행은 두지 않는다 |
| Q5 | 메소를 쓰는 동작(제작·강화·스킬 강화·잠재 재설정)은 저장 성공 뒤 확정·표시하고, 실패하면 되돌리고 안내한다. 판 결과 정산(EXP·메소·SP·진행 기록)과 장착 변경은 비동기 저장, 실패한 키는 다음 저장에서 다시 보낸다. 이탈 때 `UserLeaveEvent`에서 AndWait. 주기 저장 5분 |
| Q6 | 불러오기 실패 → 서버 1회 재시도 → 그래도 실패면 시작 화면에 안내, 던전 시작·성장 버튼 잠금, 저장 금지(덮어쓰기 방지) |
| Q7 | 식별자 `PlayerComponent.UserId`. 키 6개(Profile·Gear·Items·Skills·Loadout·Progress). 진행 기록은 마을별 최고 도달 Stage id·클리어 횟수·마지막 결과 |
| Q8 | MSWPackages를 설치하지 않고 datastorage.md §8 계약(`player-data-package`와 같은 5개 메서드 + 세대 번호)을 직접 구현한다 |
| Q9 | 레벨업마다 `PlayerLevelData.SkillPointGain`(견본 1)만큼 SP. 레벨은 능력치를 올리지 않는다 |
| Q10 | 회차 1 스크린샷 상한 coder 3·tester 4. 빈 저장 시험은 tester가 시험 사용자의 5단계 키만 프로브로 지우고, 시험 전 값을 기록했다가 끝나면 복원한다(Maker 시험 저장소만) |

## Q2로 바뀌는 4단계 동작 계약

[4단계 Feature](../Features/4_StageRun.md) 본문은 지금 고치지 않는다. 회차 1 coder가 구현 결과와 함께 아래 행을 갱신하고, tester·reviewer가 근거를 확인한다.

| 4단계 Feature 항목 | 지금 계약 | 회차 1 뒤 계약(초안) |
| --- | --- | --- |
| 첫 단락 요약 | Play 시작 때 판 자동 시작, 결과의 "재도전"으로 새 판 | Play → 시작 화면 → "던전 시작"으로 판 시작, 결과의 "시작 화면으로"로 복귀 |
| Run 시작 | Play 시작 때 첫 사용자를 소유자로 정하고 runId 발급, Stage 1 카드 선택, 첫 시작 암전 없음 | 로드 완료 뒤 시작 화면. "던전 시작" 때 runId 발급·Stage 1 카드 선택. 소유자 검사(R11)는 유지. 암전 여부는 coder가 기존 재도전 전환을 재사용하는 쪽으로 정한다 |
| 재도전 | 결과 화면 "재도전" → 암전 → 새 runId, 부활·HP 최대·BattlePos2, 레드 메소·강화·구매 기록 0, Level·EXP 이어 감, 준비 실패해도 새 판 가능(T10) | "재도전" 버튼은 없앤다. 같은 초기화(부활·HP 최대·BattlePos2·레드 메소·강화·구매 기록 0)를 "시작 화면으로"(부활·자리 복귀)와 "던전 시작"(HP 최대·판 초기화)에 나눠 둔다. 쓰러진 채 시작 화면에 서지 않는다. 준비 실패해도 다시 "던전 시작"할 수 있다(T10 성격 유지) |
| 결과 화면 | "메소 —"·"아이템 —" 빈 칸, 버튼 "재도전" 하나, 입력 차단 출처 `"runresult"` | "이번 판 메소 +n"(R04), "아이템 —"는 회차 3 이후까지 빈 칸 유지, 버튼 "시작 화면으로" 하나 |
| HP·레드 메소·한 판 한정 강화 | "판 시작과 재도전" 때 최대 HP·0으로 초기화 | "던전 시작" 때 초기화. 규칙 자체는 그대로 |
| 판정 알림(F01) | 새 Stage·재도전 때 지난 알림 재표시 없음 | 새 Stage·새 판(던전 시작) 때 재표시 없음 |
| Level·EXP | Play 동안 이어 감 | 저장돼 Stop → Play 뒤에도 이어 감(R03) |
| 입력 차단 | 결과 화면·전환·팝업 출처 | 시작 화면 출처를 더한다 |

회차 2 뒤에 다시 바뀌는 것(씬 분리, 초안): Run 시작은 Title 맵의 맵 선택 → 전투 맵(map01) 도착 뒤 서버가 시작한다(R28). 결과 화면 버튼은 "Title로" 하나이고 누르면 Title 맵으로 이동한다(R29). map01 위 시작 화면(`StartGroup`)은 Title 화면으로 옮기거나 재사용한다(R26). 이 변경은 회차 2 coder 결과 때 Feature에 반영한다.

GameDesign과의 대조:
- §3 핵심 루프(시작 화면 → 성장 메뉴 → 마을 선택 → Run → 결과 정산 → 시작 화면)와 §7.2 결과 화면 다음 화면 "시작 화면"에 맞는다. 회차 1은 임시로 "던전 시작"이 헤네시스로 바로 들어가고, 회차 2부터 Title 맵 안의 맵 선택 목록(헤네시스 한 칸)을 거친다. 마을 해금·난이도 표시는 6단계다.
- 문구가 4단계 기준으로 남은 곳이 있다. §4 "한 판은 Play 시작·재도전 때도 Stage 1 방 카드 선택부터", §6 한 판 결과의 "(결과 화면 → 재도전)", §7.2 결과 화면 칸의 "4단계는 … 재도전" 괄호다. 규칙 충돌은 아니고 흐름 표현만 바뀐다. **2026-12-06 회차 1 종료 때 planner가 "던전 시작"·"시작 화면으로"로 맞췄다**(§4·§6·§7.2, 보물 비중 §6 표 포함, 메인 승인 범위).
- §6·§8의 "실패 시 메소·드롭 지급 범위는 추가 확정" 중 메소 부분은 Q4로 정해졌다(그 판에서 얻은 메소도 유지). 드롭 부분은 6단계에 남는다. GameDesign 반영은 2026-12-06 사용자 승인으로 마쳤다(머리말·§6·§8).
- 씬 분리 결정과의 차이(GameDesign은 고치지 않음, 반영 여부는 사용자 승인): ① GameDesign에는 "Title"·"설정"이 없다(§7.2 시작 화면 = 메소·레벨·던전 시작·대장간·스킬 강화·프로필). 회차 2의 Title 화면 = GameDesign "시작 화면"으로 읽고, 설정은 Q22. ② §7.2는 "마을 선택"을 시작 화면 다음의 별도 화면(이름·테마·난이도·해금 상태·입장)으로 두었다. 회차 2는 Title 맵 안에서 목록을 열고 난이도·해금은 6단계로 미룬다. 같은 맵 안 별도 패널로 만들면 흐름은 같다. ③ §3·§7.2는 화면 이동만 적었고 맵(씬) 분리는 적지 않았다. 규칙 충돌은 아니다. ④ 결과 화면 "Title로"는 §7.2 결과 화면 다음 "시작 화면"과 같다.

## 사용자 결정 (2026-12-05, 씬 분리)

사용자 요구(요지): 한 맵(씬)에서 모든 게임 순서를 처리하지 말고 맵 이동으로 확실히 나눈다. Title 맵에서 강화·설정·맵 선택 같은 보조 작업을 하고, 맵을 고르면 그 마을의 전투 맵에서 Stage를 시작한다. 아래 답은 모두 추천안이다(메인 채팅 선택 답). 구현 승인은 회차 1뿐이고, 새 회차는 사용자가 시작을 지시해야 구현한다.

| 항목 | 결정 |
| --- | --- |
| 시점 | 회차를 나눈다. 회차 1은 저장 뼈대(R01~R06·R08~R10)를 마친다. Title 맵·맵 선택·맵 이동은 새 회차 2 |
| 회차 1 시작 화면 | 회차 1 coder가 이미 만들고 기본 검증한 map01 위 오버레이 시작 화면(`StartGroup` UI·`StartScreenController`, 로드 완료 뒤 "던전 시작", 결과 화면 "시작 화면으로", `RunManager.RequestStartRun`·`RequestReturnToStart`)은 **임시로 둔다**. R07은 회차 1의 임시 진입점이다. 회차 2에서 Title 화면으로 옮기거나 재사용한다 |
| 맵 구성 | Title 맵 1개 + 마을별 전투 맵 1개(map01 = 헤네시스). 10 Stage는 지금처럼 전투 맵 안에서 암전으로 전환한다 |
| 맵 선택 | 마을 목록을 데이터에서 읽는 화면. 마을이 N개로 늘어도 동작한다(로드맵 §1). 지금은 헤네시스 한 칸. 해금 조건·난이도 표시는 6단계 |
| 판 종료 | 결과 화면 → "Title로" 버튼 하나로 Title 맵 이동. 재도전 버튼 없음 |

회차 번호 변경(요구·확인 ID는 그대로):

| 이전 회차 | 지금 회차 | 요구 | 확인 |
| --- | --- | --- | --- |
| 1 저장·메소·시작 화면 | **1** 저장 뼈대 + 임시 시작 화면 | R01~R10 | V01~V16 |
| — | **2 Title 맵·맵 선택·맵 이동(새)** | R23~R32 | V50~V63 |
| 2 장비·대장간·스타포스·합산 | **3** | R11~R16 | V20~V29 |
| 3 스킬·프로필 | **4** | R17~R21 | V30~V34 |
| 4 잠재능력 | **5** | R22 | V40~V41 |

- 5단계 완료 판단은 회차 1~5를 모두 마친 뒤다.
- 로드맵 §3 "6:"의 "마을↔Run 맵 구조" 시험과 §4의 실제 맵 전환 확인 4건(CombatFoundation-F03·CombatPause-F01·CombatCore-FU-02·3단계 V04 맵 이탈)을 6단계에서 회차 2로 당긴다.

## 이미 정해진 규칙(따름, 질문하지 않음)

| 규칙 | 출처 |
| --- | --- |
| DataSet = 모든 플레이어 공용 정적 데이터, DataStorage = 플레이어별 성장 결과. 두 저장소를 "DB" 한 말로 섞지 않는다 | 로드맵 §1 |
| DataSet(정적): 장비 정의, 대장간 제작 재료·메소, 강화(스타포스·잠재능력) 비용·성공 규칙·단계별 증가량, 스킬 강화 효과·필요 SP, 레벨별 SP 지급. DataStorage(플레이어별): 보유 메소, 보유 장비와 강화 단계, 스킬 레벨, 보유·사용 SP, 장착·스킬 슬롯 설정. 한 판 한정 강화는 Run 메모리에만 | 로드맵 §3 "5:" |
| 5단계는 표 구조(열)를 확정하고 헤네시스 검증용 견본 행만 넣는다. 전체 단계·수치 행은 8단계 | 로드맵 §2·§3 "5:"·"8:" |
| 최종 능력치 = 2단계 회차 B DataSet 기본값 + 강화 보정(영구 보정 + 한 판 한정 보정). 기본값 표에 성장 결과를 쓰지 않는다. 합산은 서버, 기존 HP 단일 적용·판정 경계 유지 | 로드맵 §3 "5:" |
| DataStorage에는 증가량을 복사하지 않고 보유 상태만 둔다 | 로드맵 §3 "5:"(planner 제안, 이 Plan에서 확인 → 아래 데이터 설계가 이 방식) |
| 저장은 마을·Stage를 순번·개수가 아닌 고유 id로 기록한다(5단계 완료 기준) | 로드맵 §1 확장 원칙 |
| 표에 열을 더할 때 기존 행이 깨지지 않게 빈 칸 = 기본값 | 로드맵 §1 확장 원칙 |
| 메소·영구 강화는 사망해도 유지. 메소는 대장간 무기·방어구·장신구 제작과 강화에 쓴다. 장비 강화 = 스타포스 + 잠재능력. 스킬 포인트는 플레이어 레벨에 따라 지급 | GameDesign §1·§6 |
| 레드 메소·상점 장비·상점 소비아이템·임시 강화는 한 판 종료·사망 때 소멸 | GameDesign §2·§6 |
| 실패 시 그 판에서 이미 정산한 EXP·Level은 유지, 사망한 전투의 EXP는 0. 중단(Stop·이탈·준비 실패)은 결과 없이 판 소멸 | GameDesign §6, [4단계 Q7](4_StageRun.md#사용자-결정-2026-11-29-q1q7) |
| 한 판 한정 강화의 결합: 공격 횟수·최대 HP는 더하고, 방패(받는 피해율)는 곱한다 | GameDesign §6, 4단계 Q25 |
| 시작 화면: 보유 메소·레벨·던전 시작·대장간·스킬 강화·프로필. 프로필은 액티브 1 / 패시브 3 구분. 대장간은 메소·재료, 상점은 레드 메소를 구분 표시 | GameDesign §7.2·§7.3 |
| 위 공격 버튼 = 선택한 액티브 스킬. 다섯 번째 공격 버튼 없음. 전투 HUD에 패시브 3개 작은 표시 | GameDesign §7.4 |
| 메소와 레드 메소, 유지되는 보상과 사라지는 임시 요소를 아이콘·문구로도 구분 | GameDesign §7.6 |
| 1인 전용. 출시 때 월드 인스턴스 최대 인원 1명(9단계 설정). R11 소유자 검사는 방어로 유지. DataStorage는 모든 월드 인스턴스가 공유하므로 저장은 플레이어별 키 | [4단계 완료 판정 "5단계에 주는 조건"](4_StageRun.md#다중-접속-결정t19의-영향), StageRun-T19 |
| 게임 결과를 정하는 난수는 서버 `_UtilLogic`, 한 Play 안 분포 + 새 Play 3번 이상 비교 | [구현 원칙 §5](../../AGENTS.md) |
| 상점·인벤토리·저장 등 표준 시스템은 구현 전에 MSWPackages 적용 가능성 검토 | 로드맵 §3 "5:" → 아래 [검토](#mswpackages-검토-원격-readme만-읽음-설치복사-안-함) |
| 몬스터·보스를 추가하지 않는다(6단계). 새 애니메이션을 연결할 때는 기존 세팅 목록을 보여 주고 묻는다 | planner 계약, 작업 규칙 |

## 현재 구현 (eb20d6e, Grep·Read로 구조만 봄)

- 맵: `map/map01.map` 하나, `TileMapMode` 0(MapleTile), 플레이어 Body `RigidbodyComponent`(4단계 Feature 기록). 5단계는 새 맵을 만들지 않는다. coder가 시작할 때 MapBuilder로 다시 확인한다.
- **저장 코드 없음.** `RootDesk/MyDesk/` 아래 `.mlua`에 `_DataStorageService`·`GetUserDataStorage`·`DataStorage` 사용처가 0건이다.
- Level·EXP: `Player/PlayerLevelComponent`(`Global/DefaultPlayer.model`에 붙음)의 `@Sync Level·Exp·RequiredExp`, 서버 `Settle`(전투 id당 1회), 정산 기록 `_T.records`(Play 동안만). Stop 뒤 Play하면 Lv1·EXP 0.
- 레드 메소·한 판 한정 강화: `Managers/RunManager`(map01 `MonsterManager` 엔티티의 서버 컴포넌트)의 `@Sync RedMeso`, 서버 원본 `_T.mods = { hit, taken, maxHp }`와 표시용 `@Sync RunHitBonus·RunTakenRate·RunMaxHpBonus`. 판 시작·종료·중단·재도전 때 0·1·0.
- 전투 수치 적용 지점: 최대 HP는 `PlayerHealthComponent`(시작)와 `RunManager`(판 시작·재도전·`AddMaxHp`)가 `PlayerBaseStatData.MaxHp`로 정한다. 공격은 `PlayerCombatComponent`가 `AttackSkillData`의 `Damage`(1)·`AttackCount`(10)에 시전 때 `GetHitCountBonus`를 더한다. 받는 피해는 `PlayerHealthComponent`가 방어 결과 비율에 `GetDamageTakenRate`를 곱한 뒤 한 번 내림한다.
- Run 시작: Play 시작 때 자동 시작(4단계 Q3), 결과 화면 버튼은 "재도전" 하나. 시작 화면·마을 선택·대장간·스킬·프로필 화면은 없다.
- 결과 화면: "메소 —"·"아이템 —" 빈 칸이 있다(4단계 Q23, R30).
- DataSet 18종(`DataSet/`): CombatRuleData, PlayerBaseStatData, AttackSkillData, MonsterData, MonsterStatData, MonsterAttackPatternData, MonsterSoundData, PlayerActionFxData, PlayerLevelData(`id,Level,RequiredExp`, lv1~lv5, 최고 Lv5), RunStageData(`id,VillageId,StageNo,StageType,MonsterKey`, id `henesys-01`~`henesys-10`), RunMonsterPoolData, RunRuleData, RoomCardData, TreasureRewardData, ShopItemData, RestData, RoomNpcData, RoomLineData. 장비·재료·스킬·강화 표는 없다.
- `Global/WorldConfig.config`: `PlayerEntityAuthorityCheck` true, `ServiceAuthorityCheck` true.

## 범위

- **포함**(회차별 상세는 [요구](#요구)):
  - 저장·불러오기 뼈대(플레이어별 DataStorage, 로드 게이트, 변경 도메인만 저장, 저장 실패·로드 실패·재접속·중복 요청 처리).
  - 영구 재화 메소와 레드 메소 분리, 메소 획득원과 결과 화면 정산 칸, Level·EXP 영구화, 레벨업 스킬 포인트.
  - 마을·Stage 진행 기록(고유 id 기준).
  - 시작 화면(Q2, 회차 1 임시 진입점)과 대장간·스킬 강화·프로필 화면(회차 3·4 전에는 "준비 중" 잠금 버튼).
  - Title 맵·데이터로 읽는 맵 선택 화면·Title↔전투 맵 이동과 맵 이동 방식 결정 시험(회차 2, [씬 분리 결정](#사용자-결정-2026-12-05-씬-분리)).
  - 장비 정의·제작·보유·장착, 스타포스 강화, 잠재능력(Q1, 회차 5), 재료 아이템(Q14 답에 따름).
  - 스킬 정의·레벨·강화, 액티브 1·패시브 3 슬롯, 위 공격 버튼의 액티브 스킬 연결.
  - 서버 능력치 합산(기본값 + 영구 보정 + 한 판 한정 보정)과 기존 적용 지점 연결.
  - 위 시스템의 DataSet 표 구조(열) 확정과 헤네시스 견본 행.
  - 이월 StageRun-T15, BattleResult-T07, CombatCore-FU-21·FU-07, 실제 맵 전환 확인 4건(회차 2)(아래 [이월 배치](#이전-단계-이월-배치)).
- **제외**(다음 단계):
  - 마을 해금 조건·난이도 표시·2번 마을 이후 맵(6단계 이후). 5단계 맵 선택 목록은 헤네시스 한 칸이다(회차 1은 임시로 "던전 시작"이 헤네시스로 바로 들어간다).
  - 몬스터 드롭 표·드롭 확률·보스 전용 장비 드롭·일반 몬스터·중간보스 추가(6단계). 5단계 장비 획득은 대장간 제작뿐이다(Q13).
  - 전체 강화 단계·수치 행, 2번 마을 이후 행(8단계). 가격·강화 밸런스 판정(7단계 반복 플레이, 8단계 행 채움).
  - 방 사이에 남는 소비아이템(4단계 Q16 그대로 포션은 즉시 사용).
  - 모바일·실기기 화면(7단계 CombatFoundation-F04, NOT_RUN 예정), 출시 설정·배포 환경 저장 확인(9단계).
  - LocaleDataSet·현지화(필요해질 때).
  - 계정 삭제·초기화 메뉴, 관리자(GM) 도구, 랭킹.
- **미확정·의존성:** Q1~Q10은 확정. 나중 질문 Q11~Q21은 해당 회차 시작 전에 답을 받는다. 회차 1은 [시작 조건](#회차-1-시작-조건)을 따른다.

## MSWPackages 검토 (원격 README만 읽음, 설치·복사 안 함)

| 패키지 | 제공 | 이 게임과의 차이 | planner 판단 |
| --- | --- | --- | --- |
| `player-data-package` | `PlayerDBManager` + 데이터 컴포넌트(`PlayerData`)의 로드·저장 계약(`LoadFromDB`·`OnLoadedDataFromDB`·`PostOnLoadedDataFromDB`·`SaveToDB`), `IsSaveDB` 더티 플래그, 주기 저장, 로딩 화면, 밴·킥 GM 도구(F3·F4), `AdminLogic`·`SystemGroup` UI 의존 | 저장 구조는 맞다. 로딩 화면·밴·킥·GM 도구·관리자 권한은 1인 게임에 필요 없고 UI 테마(simplefantasy)·단축키와 겹친다 | **구조만 따른다.** msw-scripting `datastorage.md` §8이 같은 계약을 세대 번호(`SaveGeneration`)까지 보강해 싣고 있어 그 형태로 직접 만든다. 설치하지 않는다(Q8 확정) |
| `inventory-package` | 아이템 표(`ItemDataTable`·`ItemGearDataSet`), 아이템 인스턴스(GUID·수량·기간·잠금·등급), 아바타 장비 장착, 직업·직업별 능력치 표, 격자 팝업 UI, 관리 도구 | 장비가 아바타 외형·직업 중심이고 스타포스·잠재능력·스킬 슬롯이 없다. UI·직업 체계가 게임과 맞지 않는다 | 인스턴스 고유 번호·보유 수량을 저장하는 방식만 참고한다. 설치하지 않는다 |
| `resource-package` | 정수 재화(종류·값)와 충전형 재화, `ResourceDataSet`, GM 편집 | 메소는 충전이 없는 정수 하나다 | 필요 없다 |
| `shop-package` | 4단계 회차 3에서 이미 검토해 직접 만들었다(L7 → Q18) | — | 5단계 상점 변경 없음 |

## 데이터 설계 초안

모든 열 이름·견본 값은 **초안**이다. 회차 1 표는 Q3·Q4·Q9 답을 반영해 회차 1에서 구현했고, 회차 2 표(VillageData)는 R27 초안, 회차 3~5 표는 Q11~Q21 답에 따라 바뀐다. 견본 숫자는 사용자가 나중에 고칠 수 있다. 빈 칸 = 기본값 규칙과 "잘못된 표면 경고 1회 뒤 그 기능 거부, 일부 행·이전 캐시로 진행하지 않음"(2·3·4단계 표와 같은 규칙)을 새 표에도 적용한다.

### DataSet 표 구조 (정적, 모든 플레이어 공용)

| 표 | 열(id 제외, 초안) | 견본 행 범위(초안) | 회차 |
| --- | --- | --- | --- |
| **GrowthRuleData**(새, 이름별 행) | Value | StartMeso(새 플레이어 시작 메소, 견본 0), BattleMeso 10·MidbossMeso 30·BossMeso 60(전투 승리 메소, Q3 견본), AutoSaveSec 300(주기 저장, Q5), SaveSchemaVersion 1. Q4 (가)로 실패 비율이 없어 FailMesoKeepRate는 두지 않는다 | 1 |
| **PlayerLevelData**(기존 확장) | 기존 + **SkillPointGain**(그 레벨에 오를 때 주는 SP, 빈 칸 = 0) | lv2~lv5에 1(Q9 견본) | 1 |
| **TreasureRewardData**(기존 확장) | 기존 열 그대로, RewardType에 **`MESO`**(영구 메소) 추가 | 1행 `henesys-mesoperm`(Q3). 비중·금액은 [보물 메소 초안](#보물-메소-초안-2026-12-05-planner-사용자-확인-전): **(나) 확정(2026-12-05)** — 레드 메소 6 유지 + `MESO` 비중 2, 금액 10~20(전체 비중 10: 레드 60%·메소 20%·공격 횟수 10%·최대 HP 10%). 4단계 Q19 강화 25% → 20% | 1 |
| **VillageData**(새, 마을 목록. 행 수 = 맵 선택 칸 수) | Name(표시 이름), Order(목록 순서), BattleMap(전투 맵 이름 또는 경로), IconRuid(칸 그림, 빈 칸 = 기본 그림). 해금 조건·난이도 열은 6단계에 더한다. 기존 `RunRuleData.VillageDisplayName`을 여기로 옮길지는 coder가 소스를 보고 정한다(옮기면 한 곳만 남긴다) | `henesys` 1행(BattleMap = map01). 행 추가 시험용 2행째는 시험 뒤 지운다(V58) | 2 |
| **StatData**(새) | Name, CombineType(`ADD`·`MUL`), MinValue, MaxValue, Integer(내림 여부), Display(표시 형식) | MAX_HP, ATTACK_DAMAGE, HIT_COUNT, DAMAGE_TAKEN_RATE(+ Q11에서 고르면 판정 창·반격 배율) | 3 |
| **EquipData**(새) | Name, Slot(`WEAPON`·`ARMOR`·`ACCESSORY`), IconRuid, Description, StarGroup, PotentialGroup, MaxStar | 슬롯마다 1종, 모두 헤네시스 견본(Q17) | 3 |
| **EquipStatData**(새, 장비 기본 능력치. 한 장비에 여러 행) | EquipId, StatKey, Value | 장비마다 1~2행 | 3 |
| **ItemData**(새, 재료 등 장비 아닌 영구 아이템) | Name, ItemType(`MATERIAL`), IconRuid, Description, MaxStack | 재료 1종(Q14 (나)일 때) | 3 |
| **CraftRecipeData**(새) | EquipId, MesoCost, SuccessRate(빈 칸 = 1.0) | 장비마다 1행 | 3 |
| **CraftMaterialData**(새, 레시피 재료. 한 레시피에 여러 행) | RecipeId, ItemId, Count | Q14 (나)일 때만 행 | 3 |
| **StarforceStepData**(새, 단계별 규칙) | StarGroup, FromStar, MesoCost, SuccessRate, FailType(`KEEP`·`DOWN`·`DESTROY`) 또는 KeepWeight·DownWeight·DestroyWeight(Q15) | 견본 그룹 1개 × 0→1 ~ (MaxStar−1)→MaxStar | 3 |
| **StarforceStatData**(새, 단계별 증가량) | StarGroup, Star, StatKey, Value | 견본 그룹의 단계마다 1행 | 3 |
| **SkillData**(새) | Name, SkillType(`ACTIVE`·`PASSIVE`), IconRuid, Description, MaxLevel, UnlockLevel, AttackSkillId(액티브만, `AttackSkillData` 행 id) | 액티브 2·패시브 3 이상(Q19) | 4 |
| **SkillLevelData**(새, 한 스킬·레벨에 여러 행) | SkillId, Level, RequiredSp, StatKey, Value | 견본 스킬마다 MaxLevel까지 | 4 |
| **AttackSkillData**(기존) | 열은 그대로 두는 것이 기본. FU-07(스킬별 타격 간격·프레임 지연 열)은 회차 4에서 두 번째 액티브의 필요로만 판단 | 두 번째 액티브 행 1개(Q19) | 4 |
| **PotentialGradeData**(새) | Grade, LineCount, RerollMesoCost, UpgradeRate | 등급 1~2개(Q21) | 5 |
| **PotentialOptionData**(새) | PotentialGroup, Grade, StatKey, Value, Weight | 견본 그룹 옵션 3~5행 | 5 |

- 표 이름·위치는 [FileStructure](../FileStructure.md)대로 `DataSet/`, 로더는 `Catalog/`에 둔다(기존 관례). 클라이언트 화면이 읽어야 하는 표(이름·아이콘·설명)는 serveronly를 끄고, 비용·확률·증가량만 서버 전용으로 나눌지는 coder가 소스 구조를 보고 정하되 클라이언트 표시 값은 서버 동기화 값을 우선한다.
- 견본 행은 "헤네시스 검증에 필요한 만큼"이다. 강화 단계 수·장비 종류 수는 Q17에서 정한다.

### DataStorage 구조 (플레이어별 보유 상태)

- 컨테이너: `_DataStorageService:GetUserDataStorage(PlayerComponent.UserId)`(Q7). 회차 1 첫 시험에서 Maker의 실제 값을 기록한다. 저장소 이름·키 문자열은 한 `@Logic`(예: `GrowthSaveConfig`)에만 둔다(datastorage.md §2).
- 값: `_HttpService:JSONEncode` 문자열. 키마다 `v`(스키마 버전)를 넣고, 읽을 때 빠진 필드는 `x or 기본값`으로 채운다(datastorage.md §4.9). 각 값 4,000바이트 이하를 목표로 한다.
- 키(도메인별로 나눠 바뀐 키만 저장, 6키는 Q7 확정, 필드는 초안). 회차 1은 `Profile`·`Progress`만 쓰고 나머지는 해당 회차에 더한다:

| 키 | 내용(보유 상태만) | 넣지 않는 것 |
| --- | --- | --- |
| `Profile` | `v`, Level, Exp, Meso, SkillPointOwned, SkillPointUsed | RequiredExp(표에서 계산), 레드 메소 |
| `Gear` | `v`, nextSerial, 장비 목록 `[{ uid, equipId, star, potential: { grade, options: [optionRowId…] } }]` | 장비 능력치·스타포스 증가량(표에서 계산) |
| `Items` | `v`, `{ itemId: count }` | 상점 상품·포션(임시) |
| `Skills` | `v`, `{ skillId: level }` | 스킬 효과 값(표에서 계산) |
| `Loadout` | `v`, `{ WEAPON: uid, ARMOR: uid, ACCESSORY: uid }`, activeSkillId, passiveSkillIds(3칸) | — |
| `Progress` | `v`, `{ villageId: { bestStageId, clearCount, lastResult } }` (Q7). bestStageId = 성공·실패로 끝난 판에서 도달한 가장 먼 `RunStageData.id`(비교는 표의 StageNo로), clearCount = 성공 횟수, lastResult = `SUCCESS`·`FAIL`. 중단은 기록하지 않는다 | Stage 순번·개수를 키로 쓰지 않음, 진행 중인 판 |

- 진행 중인 판(Run 단계·Stage·레드 메소·`_T.mods`·구매 기록)은 저장하지 않는다. 재접속하면 판은 없고 시작 화면(회차 2부터 Title 맵)에서 시작한다.
- 저장 형태는 "증가량 복사가 아닌 보유 상태"다. 예: 별 3개짜리 검은 `{ equipId, star = 3 }`만 저장하고, 공격력 증가량은 `StarforceStatData`의 1~3단계 행을 서버가 합산한다. 표 값이 바뀌면 다음 접속부터 새 값이 적용된다.

### 서버 능력치 합산 순서 (초안, Q11·Q12)

판 시작 때 서버가 플레이어별 **영구 보정 스냅샷**을 한 번 만들고(판 중 교체 금지면 판 동안 고정, Q16), 전투 수치를 쓸 때마다 한 판 한정 보정을 더한다.

1. 기본값: `PlayerBaseStatData`(MAX_HP), 장착 액티브 스킬의 `AttackSkillData` 행(ATTACK_DAMAGE = Damage, HIT_COUNT = AttackCount), DAMAGE_TAKEN_RATE 기본 1.0, (Q11에서 포함하면) `CombatRuleData`.
2. 영구 보정: 장착 장비 기본 능력치(`EquipStatData`) + 스타포스 누적(`StarforceStatData` 1~star) + 잠재 옵션 + 장착 패시브 스킬 레벨 효과(`SkillLevelData`). `StatData.CombineType`이 `ADD`면 더하고 `MUL`이면 곱한다.
3. 한 판 한정 보정: 지금 `RunManager._T.mods`(공격 횟수·최대 HP 더하기, 받는 피해율 곱하기). 규칙은 바꾸지 않는다.
4. 상·하한: `StatData.MinValue·MaxValue`로 자르고 `Integer`면 내림한다(받는 피해는 지금처럼 방어 비율과 곱한 뒤 한 번 내림).
5. 적용: 기존 적용 지점(`PlayerHealthComponent` 최대 HP·받는 피해, `PlayerCombatComponent` 시전 타수·타당 피해)에서만 쓴다. 새 HP 적용 경로를 만들지 않는다.

- 화면 표시(프로필·대장간 전후 비교, 전투 HUD)는 서버가 계산한 값을 동기화해 보여 준다. 클라이언트가 따로 계산하지 않는다.
- 주의: 지금 타당 피해(`Damage`)는 1이라 ATTACK_DAMAGE를 정수로 +1만 해도 피해가 두 배가 된다. 견본 수치(Q17)와 결합 방식(Q12)을 함께 정한다.

### 책임 위치 (초안, coder가 소스를 보고 확정)

- `Player/` 아래 서버 컴포넌트(예: `PlayerSaveManager`): 로드·저장 묶음 처리(BatchGet 1회, 바뀐 키만 BatchSet, 세대 번호, `UserLeaveEvent` 저장). `Global/DefaultPlayer.model`에 ModelBuilder로 붙인다(기존 `PlayerLevelComponent`와 같은 방식).
- 도메인 컴포넌트(예: `PlayerWalletComponent` 메소·SP, `PlayerGearComponent` 장비·재료·장착, `PlayerSkillComponent` 스킬·슬롯): datastorage.md §8의 5개 메서드 계약을 따른다. Level·EXP는 기존 `PlayerLevelComponent`에 계약을 더한다.
- `Catalog/` 로더: 새 표 검증과 조회. 합산 함수(예: `Catalog/StatCalculator` 또는 `Player/PlayerStatComponent`)는 서버에서만 쓴다.
- `UI/`: 시작 화면(회차 2부터 Title 화면)·맵 선택·대장간·스킬·프로필 화면 컨트롤러(클라이언트, 서버 값 읽기·요청만). `.ui`는 UIBuilder로만, 테마 simplefantasy.
- 기존 수정: `RunManager`(판 시작 경로, 메소 지급, 결과 화면 정산 칸, 진행 기록 보고), `PlayerCombatComponent`·`PlayerHealthComponent`(합산 값 사용), `RunScreenController`(결과 화면 버튼·메소 칸), `LevelExpHudController`(T07).

## 요구

상태: 회차 1(R01~R10)은 **완료(2026-12-06 READY, 62e9bea)**, [회차 1 결과](#회차-1-결과-2026-12-06-종료). 회차 2~5는 **미착수·구현 승인 전**. 회차 1 문구는 Q1~Q10 답과 씬 분리 결정으로 확정했고(견본 숫자 제외), 회차 2 문구는 Q22~Q25 답을 반영한 초안(맵 이름·경로·구현 위치는 coder가 정함), 회차 3~5 문구는 Q11~Q21 답 전 초안이다. 요구 ID는 회차 순서가 아니라 만든 순서다(회차 2 = R23~R32).

### 회차 1 — 저장 뼈대·영구 재화·임시 시작 화면 (완료, 2026-12-06 READY 62e9bea)

| ID | 요구 | 완료 기준 |
| --- | --- | --- |
| GrowthSave-R01 | 접속하면 서버가 그 플레이어의 저장 키를 한 번에 읽는다(BatchGet 1회, 모든 페이지). 로드가 끝나기 전에는 저장·판 시작·성장 요청을 받지 않는다(`IsLoadSuccess` 게이트). 키가 없으면 새 플레이어 기본값(`GrowthRuleData.StartMeso`, Lv1·EXP 0·SP 0)으로 시작한다 | 빈 저장에서 기본값으로 시작하고, 저장이 있으면 그 값으로 시작한다. 로드 전 요청은 거부 로그 1줄 |
| GrowthSave-R02 | 영구 상태의 원본은 서버 메모리다. 바뀐 키만 BatchSet으로 저장하고, 세대 번호로 저장 성공을 확인한 키만 깨끗하게 표시한다(datastorage.md §8). 저장 시점(Q5): ① 판 결과(성공·실패)가 확정될 때 비동기 저장(그 판의 EXP·메소·SP·진행 기록). 판 중 전투마다 저장하지 않는다 ② 5분 주기(`AutoSaveSec`), 바뀐 키가 있을 때만 비동기 ③ `UserLeaveEvent`에서 남은 변경을 AndWait ④ 메소를 쓰는 동작은 회차 3~5에서 동작마다 저장 성공 뒤 확정(R12·R13·R18·R22). `OnUpdate`·`OnEndPlay`·1초 미만 타이머에서 DataStorage를 부르지 않는다 | 바뀌지 않은 키는 저장 요청에 없다. 부분 실패한 키는 다음 저장에서 다시 나간다. 한 판 호출 수 = 판 종료 1회(+ 그 사이 5분 주기) |
| GrowthSave-R03 | Level·EXP를 저장·불러오기한다. 정산 규칙(전투 id당 1회, 사망 전투 EXP 0, 실패 시 유지)은 그대로다. 로드 값이 HUD에 처음부터 맞게 보인다(BattleResult-T07 정리) | 재접속 뒤 Level·EXP·HUD가 저장 값과 같다 |
| GrowthSave-R04 | 영구 재화 메소: 서버 원본 + 소유자 화면 표시. 획득원은 전투 승리 고정 메소(`GrowthRuleData` 일반·중간보스·최종보스, 패배·결과 다시 열기 0)와 보물 `MESO` 줄(Q3). 얻는 즉시 보유 메소에 더하고 실패·중단해도 되돌리지 않는다(Q4). 결과 화면의 "메소 —" 칸을 "이번 판 메소 +n"(n = 그 판에서 얻은 메소 합)으로 바꾼다. 메소와 레드 메소는 아이콘·문구가 다르다 | 지급이 전투 id·보물 방마다 한 번이고, 결과 화면 n = 그 판 서버 지급 합, 보유 메소 = 저장 값 |
| GrowthSave-R05 | 레벨이 오르면 `PlayerLevelData.SkillPointGain`(견본 1)만큼 보유 SP가 늘고 저장된다(Q9). 한 번에 여러 레벨이 오르면 각 레벨 값을 더한다. 레벨은 능력치를 올리지 않는다. SP 사용은 회차 4 | 레벨업 1회·다단 레벨업·최고 레벨 승리에서 SP 증가량이 표와 같고, 최대 HP·공격 수치는 레벨과 무관하다 |
| GrowthSave-R06 | 판이 성공·실패로 끝나면 `Progress`에 마을별 최고 도달 Stage id·클리어 횟수·마지막 결과를 `VillageId`·`RunStageData.id`로 기록한다(Q7). 중단은 기록하지 않는다. 순번·개수를 키로 쓰지 않는다 | 저장 문자열에 `henesys`·`henesys-NN` 형태의 id만 있고, 값이 실제 판 결과와 같다 |
| GrowthSave-R07 | **회차 1 임시 진입점**([씬 분리 결정](#사용자-결정-2026-12-05-씬-분리)): map01 위 오버레이 시작 화면(Q2). 로드가 끝나면 시작 화면이 열리고 보유 메소·레벨, "던전 시작", 대장간·스킬 강화·프로필 버튼이 있다. 대장간·스킬 강화·프로필은 "준비 중" 잠금으로 보이고 눌러도 아무 요청을 보내지 않는다(회차 3·4에서 연다). "던전 시작"은 새 runId·판 초기화 뒤 헤네시스 Stage 1 카드 선택으로 간다. 결과 화면 버튼은 "시작 화면으로" 하나이고 "재도전"은 없앤다. 시작 화면 중 전투 입력은 막힌다. 회차 2에서 이 화면을 Title 맵으로 옮기거나 재사용하고(R26), 시작·복귀 경로는 맵 이동으로 바뀐다(R28·R29). 그래서 회차 1에서는 map01 밖 구조(새 맵·맵 이동)를 만들지 않는다. 4단계 계약 변경은 [Q2 영향](#q2로-바뀌는-4단계-동작-계약) | Play → 시작 화면 → 던전 시작 → 판 → 결과 → 시작 화면으로 → 다시 던전 시작 흐름이 끊김 없이 이어지고, 쓰러진 채 시작 화면에 서지 않는다 |
| GrowthSave-R08 | 영구 상태를 바꾸는 모든 요청은 서버가 확인한다: 요청자 = 그 플레이어(`senderUserId`), 로드 완료, 허용 단계(판 밖 등), 요청 번호, 처리 중(저장 대기 포함) 아님, 잔액·조건. 통과한 요청만 한 번 처리한다 | 연타·같은 번호 재전송·처리 중 요청·판 중 요청이 한 번도 중복 처리되지 않는다 |
| GrowthSave-R09 | 저장 실패·로드 실패 처리. 로드 실패(Q6): 서버가 1회 다시 읽고, 그래도 실패면 시작 화면에 "저장 데이터를 불러오지 못했습니다" 안내, 던전 시작·성장 버튼 잠금, 그 접속 동안 저장 금지(빈 기본값으로 덮어쓰지 않음). 비동기 저장 실패(Q5): 변경을 잃지 않고 깨끗하지 않은 키로 남겨 다음 저장에서 다시 보내고, 짧게 한 번 알린다. `ResourceExhausted`(1000005)는 경고로 남긴다. `NotFound`(1000002)·BatchGet에서 빠진 키는 새 플레이어로 본다 | 시험 주입 실패에서 덮어쓰기 0, 변경 유실 0, 안내 1회 |
| GrowthSave-R10 | 바뀐 표: `GrowthRuleData`(새), `PlayerLevelData`(SkillPointGain), `TreasureRewardData`(MESO, Q3). 잘못된 표면 경고 1회 뒤 그 기능을 거부한다(기존 규칙) | 열 누락·잘못된 값·빈 칸 기본값을 파일 바이트로 확인 |

### 회차 2 — Title 맵·맵 선택·맵 이동 (씬 분리, 초안)

[씬 분리 결정](#사용자-결정-2026-12-05-씬-분리)으로 새로 든 회차다. 로드맵 §3 "마을↔Run 맵 구조" 시험과 실제 맵 전환 확인 4건을 6단계에서 당겨 온다. Q22~Q25 답(모두 추천안)을 반영했다. 맵 이름·경로·컴포넌트 이름은 예시이고 coder가 소스를 보고 정한다.

| ID | 요구 | 완료 기준 |
| --- | --- | --- |
| GrowthSave-R23 | **Title 맵:** `map/` 아래 새 맵(예: `title`)을 MapBuilder로 만든다. TileMapMode는 map01과 같은 MapleTile(0)이고 플레이어 Body는 `RigidbodyComponent` 그대로다(DefaultPlayer 공용, platform.md §4·LEA-3004). 플레이어가 설 발판(Foothold)을 최소 1개 두고 배경을 둔다(에셋은 [회차 2 시작 조건](#회차-2-시작-조건)). Play가 Title 맵에서 시작하게 한다. 시작 맵 지정이 Maker 설정(사용자 작업)이면 coder가 방법을 확인해 메인에 알린다. StageRun-T18을 map01과 새 맵 둘 다에 적용한다(Stop 뒤 인계, 커밋 전 SHA-256·발판 수 대조) | Play 시작 맵 = Title. Title에서 플레이어가 발판 위에 서고 LEA-3004 없음. map01은 의도한 변경 외 바이트·발판 수(13)가 그대로 |
| GrowthSave-R24 | **맵 이동 방식 결정 시험(회차 2 첫 작업):** 구현 전에 Maker 로컬 Play에서 (가) 인스턴스 맵(룸 생성·이동·정적 맵 복귀)과 (나) 일반 맵 이동을 비교한다. 볼 것은 로드맵 §3의 항목(룸마다 서버 `@Logic` 수명, 클라이언트 `@Logic` 참조 재연결, 맵 컴포넌트 `@Sync` 재수신, Add a MultiPlayer 사용 가능 여부)에 더해 **플레이어 엔티티와 그 컴포넌트(`PlayerSaveManager` 등)가 맵 이동 뒤 같은 인스턴스로 남는지**, `OnBeginPlay`·`OnEndPlay`·`OnMapEnter`·`OnMapLeave`가 어떤 순서로 몇 번 오는지다. 격리 목적은 없다(최대 인원 1명). 시험 결과와 고른 방식을 WorkRecord에 적고 메인에 알린다. 방식은 coder가 시험 결과로 고르고 reviewer가 근거를 확인한다(Q23). 일반 맵 이동이 R25·R28 조건을 못 채우거나 인스턴스 맵이 필요해 보이면 멈추고 사용자에게 묻는다. 시험 코드는 회차 안에서 지운다 | 두 방식의 관찰 표(항목마다 근거 로그)와 고른 방식·이유가 있다. 고른 방식이 아래 R25~R32의 전제가 된다 |
| GrowthSave-R25 | **맵 이동과 저장:** R24 결과에 따라 로드·저장 상태를 둔다. 플레이어 엔티티가 남으면 지금처럼 접속당 로드 1회. 다시 만들어지면 로드 완료 상태·저장 대기·세대 번호를 접속 단위 보관처(예: 서버 `@Logic`, 사용자 id 키)로 옮기고, 새 플레이어 컴포넌트는 다시 읽지 않고 보관처 값을 쓴다. 어느 쪽이든 맵 이동만으로 BatchGet·BatchSet이 늘지 않고, 이동 중 남은 변경을 잃거나 오래된 값으로 덮어쓰지 않는다. 접속 종료 저장(`UserLeaveEvent` AndWait)은 그대로 한 번이다 | Title↔map01 왕복 3번에서 로드 1회, 저장 = 판 종료 수(+ 5분 주기), 이동 전후 메소·Level·EXP·SP·Progress 같음 |
| GrowthSave-R26 | **Title 화면:** 보유 메소·레벨, 맵 선택 목록(R27), 대장간·스킬 강화·프로필 "준비 중" 잠금 버튼(C1 잠금 아이콘, 회차 3·4에서 연다), "설정" 버튼(Q22: "준비 중" 잠금, 요청 없음, 내용은 7단계)을 보인다. 회차 1의 시작 화면 UI·컨트롤러를 옮기거나 재사용하고 "던전 시작" 버튼은 맵 선택으로 바꾼다. 로드 실패(R09) 때 안내와 맵 선택·성장 버튼 잠금은 같다. Title 화면은 Title 맵에서만 보이고 전투 맵에서는 보이지 않는다 | 실제 마우스로 각 버튼을 눌러 잠금 버튼은 요청 0, 맵 칸은 R28 경로로 간다. 표시 값 = 서버 값 |
| GrowthSave-R27 | **마을 목록 데이터:** 새 `VillageData`([DataSet 표](#dataset-표-구조-정적-모든-플레이어-공용))를 읽어 맵 선택 칸을 행 수만큼 만든다(로드맵 §1 "마을이 N개로 늘어도"). 지금은 헤네시스 1행. 화면 코드에 마을 이름·맵 이름·칸 수를 적지 않는다. 잘못된 표·없는 맵을 가리키는 행은 경고 1회 뒤 그 기능을 거부한다(기존 규칙). 해금·난이도 열은 6단계 | 시험용 2행째를 넣으면 칸이 2개가 되고(이동은 하지 않아도 됨), 지우면 1개로 돌아온다. 열 누락·잘못된 값을 파일 바이트로 확인 |
| GrowthSave-R28 | **판 시작 경로:** Title 맵 칸 선택 → 서버가 R08 확인(요청자·로드 완료·판 밖·요청 번호·처리 중 아님)과 행 검증 → 그 마을 전투 맵으로 이동 → 도착한 전투 맵의 `RunManager`가 새 runId·판 초기화 뒤 Stage 1 카드 선택을 연다. 요청은 도착 맵의 서버 쪽이 받는다(어느 맵의 무엇이 받는지는 R24 결과로 coder가 정한다). Title 쪽 코드는 `GetRun`(Title에는 `RunManager`가 없어 nil)에 의존하지 않는다. 이동 실패면 Title에 남고 짧게 안내한다. 이동 표현은 지금 Stage 전환의 0.4초 암전을 다시 쓴다(Q24). 요청 번호 규칙을 다시 정해 위조한 큰 번호 한 번이 정상 시작을 막지 않게 한다(GrowthSave-V06-F01, 예: 마지막 번호와 같을 때만 중복 처리, 또는 판 종료 때 기준 초기화) | 선택 1번에 판 1개. 연타·이동 중 재요청·로드 전 요청은 거부 로그. 도착 뒤 Stage 1 카드가 보인다 |
| GrowthSave-R29 | **판 종료 경로:** 결과 화면 버튼은 "Title로" 하나(재도전 없음). 누르면 그 판의 판 종료 저장(R02 ①)을 먼저 요청하고 Title 맵으로 이동한다. Title은 서버의 최신 값을 보인다. R24에서 플레이어가 다시 만들어지면 저장 완료를 기다린 뒤 이동할지, 보관처(R25)로 넘길지를 coder가 정하고 근거를 남긴다. 쓰러진 채 Title에 서지 않는다 | 결과 → Title로 → Title 값 = 저장 값. 저장 요청이 이동보다 먼저인 로그 순서. 저장 실패 주입 때도 변경 유실 0 |
| GrowthSave-R30 | **화면 순서·맵별 표시:** UI 그룹은 맵과 무관하게 남으므로 맵마다 보일 그룹을 정한다. Title: Title 화면만(전투 HUD·Run 화면·결과 화면 숨김). 전투 맵: 지금 4단계 화면. 암전 화면은 항상 맨 위. `GroupOrder`를 정리해 겹치는 그룹이 없게 하고 값과 이유를 WorkRecord에 적는다(회차 1 파일 값: Default 0·CombatScreen 1·Popup 2·Toast 3·Run 4·Start 5·Transition 6). 회차 1에서 사용자가 수락한 토스트 흐림(Toast 3이 시작 화면 막 아래)·시작 화면 동안 몬스터 HP "0 / 0"은 이 정리 때 참고한다(고칠지는 회차 2에서 사용자 확인). Maker 메모리 값이 파일과 다를 수 있으므로(GrowthSave-T01) 원인도 기록한다. `.ui`는 UIBuilder로만 | 두 맵 각각에서 보이는 그룹 목록이 표와 같고, 팝업·암전이 다른 화면 아래로 가지 않는다. **Play 중 런타임 GroupOrder 덤프 = 파일 값**(T01) |
| GrowthSave-R31 | **Title 입력:** Title에서는 공격·가드·회피 등 전투 입력과 전투 HUD를 막는다. 캐릭터는 서 있게 보이고 이동·점프는 막는다(Q25). 막는 방식은 기존 입력 차단 출처 방식을 따른다 | Title에서 전투 키를 눌러도 공격·피해·로그가 없다 |
| GrowthSave-R32 | **실제 맵 전환 확인 4건(이월):** [CombatFoundation-F03](CombatFoundation.md), [CombatPause-F01](CombatPause.md), [CombatCore-FU-02](CombatCore.md), [3단계 V04 맵 이탈](3_BattleResult.md)를 각 Plan의 기준대로 실제 맵 이동으로 실행한다(훅 직접 호출로 대신하지 않음). 이 회차의 전환은 Title↔전투 맵이다. 전투 중 맵 이탈 경로가 게임 흐름에 없으면 시험 전용 경로(Maker Play에서만, 회차 안에서 지움)로 만든다 | 4건 각각 PASS·FAIL·NOT_RUN과 근거. NOT_RUN이면 이유와 다음 시점 |

### 회차 3 — 장비·대장간·스타포스·능력치 합산

| ID | 요구 | 완료 기준 |
| --- | --- | --- |
| GrowthSave-R11 | 장비 정의(`EquipData`·`EquipStatData`)와 재료(`ItemData`, Q14)를 표에서 읽는다. 보유 장비는 고유 번호(uid)를 가진 인스턴스로 저장한다 | 같은 장비를 두 개 만들어도 각각 따로 강화·장착된다 |
| GrowthSave-R12 | 대장간 제작: 비용(메소·재료, Q14) 확인 → 차감 → 장비 생성을 한 번에 처리하고, 바뀐 키 저장 성공 뒤 확정·표시한다. 저장 실패면 차감·생성을 되돌리고 안내한다(Q5). 성공 규칙은 Q14 | 잔액 부족·처리 중·판 중 요청은 거부, 성공은 1회 |
| GrowthSave-R13 | 스타포스 강화: `StarforceStepData`의 비용·성공률·실패 처리(Q15). 판정은 서버 `_UtilLogic` 난수. 결과는 저장 성공 뒤 확정해 보이고, 저장 실패면 판정 전 상태로 되돌리고 안내한다(Q5) | 성공률 분포가 표와 맞고 실패 처리 결과가 Q15와 같다 |
| GrowthSave-R14 | 장착: 슬롯마다 1개(Q13). 판 밖에서만 바꾼다(Q16). 프로필 화면에서 장착·해제한다 | 판 중 장착 요청은 거부, 판 밖 변경은 저장 |
| GrowthSave-R15 | 서버 능력치 합산([합산 순서](#서버-능력치-합산-순서-초안-q11q12))을 기존 적용 지점에 연결한다. 판 시작 때 영구 보정 스냅샷 | 기본값·영구·한 판 한정 조합 표의 모든 경우에서 실제 최대 HP·타수·타당 피해·받는 피해가 계산과 같고 피해 합 = HP 감소 |
| GrowthSave-R16 | 대장간·프로필에 강화 전후 비교와 현재 능력치를 서버 값으로 보인다. 상점 장비(한 판)와 제작 장비(영구)를 구분해 보인다 | 화면 값 = 서버 값 = 실제 효과 |

### 회차 4 — 스킬·프로필 슬롯

| ID | 요구 | 완료 기준 |
| --- | --- | --- |
| GrowthSave-R17 | 스킬 정의(`SkillData`·`SkillLevelData`)를 읽고 스킬 레벨을 저장한다. 견본 스킬은 Q19 | 재접속 뒤 스킬 레벨 유지 |
| GrowthSave-R18 | 스킬 강화: 보유 SP로 다음 레벨을 산다(`RequiredSp`, 최대 레벨, Q20). R08 확인을 따르고, 저장 성공 뒤 확정·실패 시 되돌림(Q5) | SP 부족·최대 레벨·판 중 요청 거부, 성공 1회 |
| GrowthSave-R19 | 프로필: 액티브 1칸·패시브 3칸 설정·저장. 판 밖에서만(Q16). 같은 패시브 중복 장착 없음 | 설정이 다음 판에 적용되고 재접속 뒤 유지 |
| GrowthSave-R20 | 장착 액티브 스킬이 위 공격 버튼의 공격(`AttackSkillData` 행)이 되고, 위 버튼 아이콘이 그 스킬 아이콘이 된다(CombatCore-FU-21). 두 번째 액티브에 타격 간격 열이 필요하면 FU-07을 이 회차에서 처리한다 | 액티브를 바꾸면 다음 판 공격 타수·피해·모습·아이콘이 바뀐다. 입력 규칙은 그대로 |
| GrowthSave-R21 | 패시브 효과가 R15 합산에 들어가고, 전투 화면에 장착 패시브 3개를 작은 표시로 보인다(GameDesign §7.4) | 표시와 실제 효과가 같다 |

### 회차 5 — 잠재능력 (Q1 확정, 별도 회차)

| ID | 요구 | 완료 기준 |
| --- | --- | --- |
| GrowthSave-R22 | 잠재능력: 장비의 등급·옵션 줄을 `PotentialGradeData`·`PotentialOptionData`로 정하고, 메소로 재설정한다(Q21). 옵션은 서버 `_UtilLogic` 가중치 난수. 보유 상태(옵션 행 id)만 저장하고, 저장 성공 뒤 확정·실패 시 되돌림(Q5) | 옵션 분포가 가중치와 맞고, 재접속 뒤 같은 옵션, 효과가 R15 합산에 들어간다 |

## 확인 기준

tester는 같은 버전(`[code]` 커밋)에서 독립 실행한다. Maker 시험 저장소는 시험 Play가 끝나도 남는다(MSW 문서 "Resetting Data Storage": Maker 설정 Create → Data Storage Setting에서 초기화). 그래서 "Stop → Play"를 재접속 확인으로 쓴다. 빈 저장 확인(Q10)은 tester가 시험 전에 시험 사용자의 5단계 키 값을 기록하고, 프로브로 그 키만 지운 뒤 시험하고, 끝나면 기록한 값으로 복원해 일치를 확인한다. Maker 시험 저장소만 건드리고 5단계 키가 아닌 저장은 건드리지 않는다. 무작위 분포 시험은 판정 함수만 반복하고 DataStorage를 부르지 않는다(크레딧).

### 회차 1

| ID | 조건·방법 | 기대 결과 |
| --- | --- | --- |
| GrowthSave-V01 새 플레이어 | 5단계 키 기록·삭제(Q10) → Play | 기본값 시작, 로드 1회, 첫 저장은 R02 시점(판 종료·5분·이탈)에만 |
| GrowthSave-V02 재접속 유지 | 판 2개(승리·실패)와 레벨업을 거친 뒤 Stop → Play | Level·EXP·메소·SP·진행 기록이 Stop 직전 서버 값과 같다. HUD 첫 화면부터 같다(T07) |
| GrowthSave-V03 임시 요소 비저장 | 판 중(레드 메소·검·방패·보물 강화 보유) Stop → Play, 저장 문자열 확인 | 판 없음, 레드 메소·한 판 강화 0, 저장 키에 임시 값 없음 |
| GrowthSave-V04 메소 지급 | 승리(일반·중간보스·최종보스)·보물 메소·패배·결과 다시 열기, 판 중 메소를 얻은 뒤 실패·중단 | 전투 id·보물 방당 1회, 금액 = 표, 얻는 즉시 보유 메소 증가, 실패·중단 뒤에도 이미 얻은 메소 유지(Q4), 결과 화면 "이번 판 메소 +n" = 그 판 지급 합 |
| GrowthSave-V05 SP 지급 | 레벨업 1회·다단·최고 레벨 | SP 증가 = 표 합, 레벨업 전후 최대 HP·공격 수치 같음(Q9) |
| GrowthSave-V06 중복·위조 | 실제 마우스 연타, 프로브로 같은 번호 재전송·처리 중 요청·로드 전 요청·판 중 요청 | 처리 1회, 나머지는 사유별 거부 로그 |
| GrowthSave-V07 저장 실패 | Maker 전용 시험 훅(또는 프로브)으로 Set 실패·부분 실패를 주입(프로브 시연). 훅은 회차 안에서 지우거나 Maker Play에서만 동작 | 판 종료 저장 실패: 변경 유실 0, 다음 저장(주기·이탈·다음 판 종료)에서 재전송, 안내 1회. 메소를 쓰는 동작의 되돌림은 회차 3 V29 |
| GrowthSave-V08 로드 실패 | 같은 방식으로 로드 실패 주입(첫 실패만 / 재시도도 실패 두 경우) | 첫 실패만: 재시도로 정상 시작. 둘 다 실패: 안내 표시, 던전 시작 잠금, 저장 호출 0, 빈 값 덮어쓰기 0(Q6) |
| GrowthSave-V09 키 구성 | 저장 문자열 덤프, 소스 Grep | 마을·Stage는 `henesys`·`henesys-NN` id만, 순번·개수 키 없음. `RunStageData` 행 순서를 시험으로 바꿔도(원 바이트 복원) 기존 기록을 읽는다 |
| GrowthSave-V10 호출 빈도 | 소스 Grep + 한 판 동안 DataStorage 호출 로그 수 | `OnUpdate`·`OnEndPlay`·짧은 타이머 호출 0, 한 판 저장 호출 = 판 종료 1회 + 그 사이 5분 주기 수 |
| GrowthSave-V11b 이탈 저장 | Stop 때 `UserLeaveEvent` 저장이 실행되는지 | **Maker Stop에서 이 이벤트가 오는지 미확인(첫 시험).** 오지 않으면 NOT_RUN으로 적고 다른 저장 시점 근거로 판단 |
| GrowthSave-V12 시작 화면 흐름 | Play → 시작 화면 → 던전 시작 → 승리·실패 → 결과 → 시작 화면으로 → 다시 던전 시작, 잠금 버튼 클릭, 실제 마우스 | 흐름 끊김 0, 새 판마다 새 runId·HP 최대·레드 메소·강화 0, 쓰러진 채 시작 화면 0, "준비 중" 버튼은 요청 0, 시작 화면 중 전투 입력 차단, 소유자 검사 유지 |
| GrowthSave-V13 표 오류(T15 포함) | 바뀐 표와 T15 남은 표를 **파일 바이트로** 망가뜨리고 Refresh → Play → 원 바이트 복원·해시 일치: `GrowthRuleData`·`PlayerLevelData`·`TreasureRewardData`, T15의 `RoomCardData`·`RestData`·`ShopItemData`(`BuyLimit`)·`RunRuleData`(`MaxHitSpanSec`) | 경고 1회, 그 기능 거부, 부분 진행 0 |
| GrowthSave-V14 회귀(T15 포함) | 4단계 F01(새 Stage·새 판 때 지난 알림 재표시 0)·F02(저스트 뒤 복귀 중 적중) 전용 시험, 정산 1회·패배 우선·×2.2·가드 40%, 상점 구매·방패 곱하기, 결과 화면 | 4단계 결과와 같다. 바뀐 것은 [Q2 영향](#q2로-바뀌는-4단계-동작-계약)의 흐름뿐 |
| GrowthSave-V15 빌드·로그 | `maker_build_logs`·콘솔 | 오류 0 |
| GrowthSave-V16 사용자 직접 확인 | PC Maker: 시작 화면 모습과 "준비 중" 버튼, 메소 아이콘·문구가 레드 메소와 구분되는지, 판 뒤 메소 증가, 결과 화면 "이번 판 메소 +n"·"시작 화면으로", Stop → Play 뒤 유지. 저장·로드 실패 안내는 경로가 없어 tester 프로브 시연(V07·V08 주입 상태에서 화면 캡처) | 사용자 판단 |

### 회차 2

맵 이동 확인은 R24에서 고른 방식으로 한다. 재접속 확인(Stop → Play)은 Title에서 시작하는 것이 기본이다.

| ID | 조건·방법 | 기대 결과 |
| --- | --- | --- |
| GrowthSave-V50 이동 방식 시험 기록 | coder의 R24 관찰 표를 tester가 같은 버전에서 고른 방식만 다시 실행(플레이어 엔티티 id·컴포넌트 인스턴스·수명 이벤트 순서 로그) | 관찰 표와 같다. 다르면 FAIL |
| GrowthSave-V51 Title 맵 구조 | MapBuilder로 Title 맵 읽기(TileMapMode·발판 수·플레이어 Body), Play 시작 맵, map01 SHA-256·발판 수를 이전 커밋과 대조(T18) | Title = MapleTile·발판 1개 이상·LEA-3004 없음, Play가 Title에서 시작, map01은 의도한 변경 외 같고 발판 13 |
| GrowthSave-V52 Title 화면 | 실제 마우스: 맵 칸·"준비 중" 버튼·설정 버튼(Q22), 로드 실패 주입(프로브 시연). 회차 1처럼 Maker 마우스 도구가 UI에 전달되지 않으면 NOT_RUN으로 적고 V63에서 사용자가 누른다 | 표시 값 = 서버 값, 잠금 버튼(설정 포함) 요청 0, 로드 실패 때 맵 선택·성장 잠금 |
| GrowthSave-V53 판 시작 경로 | 맵 칸 선택 → 이동 → Stage 1, 프로브로 연타·이동 중 재요청·로드 전 요청·판 중 요청·없는 마을 id·위조한 큰 요청 번호 뒤 정상 요청(V06-F01), 이동 실패 주입 | 판 1개, 새 runId·HP 최대·레드 메소 0, 나머지는 사유별 거부 로그, 큰 번호 위조 뒤에도 정상 시작 가능, 이동 실패면 Title에 남고 안내 1회 |
| GrowthSave-V54 판 종료 경로 | 승리·실패 각각 결과 → "Title로", 판 종료 저장 실패 주입 1번 | Title 값 = 저장 값, 로그에서 저장 요청이 이동보다 먼저, 실패 주입 때 변경 유실 0·안내 1회, 쓰러진 채 Title 0 |
| GrowthSave-V55 왕복 저장 횟수 | Title↔map01 왕복 3번(판 2개 포함) 동안 DataStorage 호출 로그 | 로드 1회, 저장 = 판 종료 수(+ 5분 주기), 이동 전후 영구 값 같음(R25) |
| GrowthSave-V56 재접속 | Title에서 Stop → Play, 전투 맵 판 중 Stop → Play | 둘 다 Title에서 시작, 판 없음, 영구 값 = Stop 직전 서버 값, 임시 값 0(V03과 같음) |
| GrowthSave-V57 Title의 `GetRun` nil | Title에서 모든 버튼·입력·5분 주기를 거치며 콘솔 오류 확인, 소스 Grep(Title 쪽 `GetRun` 사용처) | nil 참조 오류 0, Title 코드가 `RunManager`에 의존하지 않음 |
| GrowthSave-V58 마을 목록 데이터 | `VillageData` 시험용 2행째 추가 → Refresh → 칸 2개, 원 바이트 복원·해시 일치 → 칸 1개. 열 누락·잘못된 값·없는 맵 행을 파일 바이트로 | 칸 수 = 행 수, 잘못된 표는 경고 1회·그 기능 거부(V13과 같음) |
| GrowthSave-V59 화면 순서·입력 | 두 맵에서 보이는 UI 그룹 목록·Play 중 런타임 `GroupOrder` 덤프와 파일 값 대조(T01), Title에서 전투 키·이동 키 입력, UI 린트(UIBuilder) | R30 표와 같음, 런타임 = 파일, 암전이 맨 위, Title 전투 입력 효과 0·이동 0(Q25), 린트 오류 0 |
| GrowthSave-V60 실제 맵 전환 4건 | R32: CombatFoundation-F03·CombatPause-F01·CombatCore-FU-02·3단계 V04 맵 이탈을 각 Plan 기준으로 | 4건 각각 판정과 근거, 각 Plan 추적 칸 갱신 |
| GrowthSave-V61 회귀 | V12의 판 흐름(시작 경로만 Title로 바뀜)·V14 범위·회차 1 저장(V02·V04·V07), **회차 1 NOT_RUN 이월: StageRun-T15 F02(저스트 뒤 복귀 중 적중)·반격 ×2.2·가드 40%**(실제 전투 입력, 또는 사용자 직접 플레이) | 바뀐 것은 시작·종료 경로뿐. 이월 3건은 판정을 따로 적고 NOT_RUN을 통과로 세지 않는다 |
| GrowthSave-V62 빌드·로그 | `maker_build_logs`·콘솔 | 오류 0 |
| GrowthSave-V63 사용자 직접 확인 | PC Maker: Play → Title 모습(배경·캐릭터 Q25·메소·레벨·맵 칸·준비 중·설정), 헤네시스 선택 → 이동 표현(Q24) → Stage 1, 판 뒤 "Title로" → 값 증가, Stop → Play 뒤 Title에서 유지 | 사용자 판단 |

### 회차 3

| ID | 조건·방법 | 기대 결과 |
| --- | --- | --- |
| GrowthSave-V20 제작 | 메소·재료 부족/충분, 연타, 판 중 요청 | 성공 1회, 차감 = 표, 거부 사유 |
| GrowthSave-V21 강화 분포 | 판정 함수 프로브로 한 Play 안 단계마다 충분한 횟수(예: 800회) + 새 Play 3번 순서 비교 | 성공률이 표와 맞고 새 Play마다 순서가 다르다 |
| GrowthSave-V22 실패 처리 | 실패를 고정 주입한 프로브로 Q15 경우별 | 단계·장비 상태가 Q15와 같고 메소 차감 1회 |
| GrowthSave-V23 장착 | 판 밖 장착·해제·교체, 판 중 요청 | 판 중 거부, 판 밖 변경 저장 |
| GrowthSave-V24 합산 | 기본값·영구(장비·별)·한 판 한정(검·방패·보물) 조합 표 | 실제 최대 HP·타수·타당 피해·받는 피해 = 계산, 피해 합 = HP 감소, 상·하한 적용 |
| GrowthSave-V25 표시 | 대장간 전후 비교·프로필·전투 HUD | 화면 값 = 서버 값 = 실제 효과 |
| GrowthSave-V26 보유 상태 저장 | 저장 문자열 덤프, 표 값을 바꾼 뒤 재접속(원 바이트 복원) | 저장에 증가량 없음, 새 표 값이 다음 접속에 적용 |
| GrowthSave-V27 표 오류 | 새 표 파일 바이트 시험 | V13과 같음 |
| GrowthSave-V28 회귀 | V14 범위 + 회차 1 저장 + 회차 2 맵 이동(V55·V61) | 변화 없음 |
| GrowthSave-V29 메소 사용 저장 실패 | 제작·스타포스 요청 중 저장 실패 주입(프로브 시연) | 결과 미확정, 메소·장비·별 단계가 요청 전과 같음, 안내 1회, 다시 요청하면 정상 처리(Q5) |

### 회차 4

| ID | 조건·방법 | 기대 결과 |
| --- | --- | --- |
| GrowthSave-V30 SP 사용 | SP 부족·최대 레벨·연타·판 중 | 성공 1회, SP 차감 = 표 |
| GrowthSave-V31 슬롯 | 액티브 1·패시브 3 설정, 중복, 판 중 | 규칙대로, 재접속 뒤 유지 |
| GrowthSave-V32 액티브 교체 | 두 액티브로 각 한 판 | 타수·피해·모습·위 버튼 아이콘이 스킬마다 다르고 입력 규칙 그대로 |
| GrowthSave-V33 패시브 합산 | 패시브 조합 표 | V24와 같은 방식으로 일치 |
| GrowthSave-V34 회귀 | V14·V24 | 변화 없음 |

### 회차 5

| ID | 조건·방법 | 기대 결과 |
| --- | --- | --- |
| GrowthSave-V40 잠재 분포 | 판정 함수 프로브, 한 Play 안 분포 + 새 Play 3번 | 가중치와 맞고 순서가 다르다 |
| GrowthSave-V41 재설정·저장 | 비용 차감 1회, 재접속 뒤 같은 옵션, 효과 합산 | 일치 |

- 모든 회차: 사용자 직접 확인(V16과 같은 성격)은 실제 게임 안 경로가 있는 장면만 넣는다. 저장 실패·로드 실패 화면처럼 경로가 없는 장면은 "프로브 시연"으로 표시하고 누가 어떤 순서로 만드는지 적는다(Plan 작성 원칙 §2).
- NOT_RUN 예정(통과로 세지 않음): 모바일·실기기, 배포 환경 저장·실제 재접속(9단계), 크레딧 초과(`ResourceExhausted`) 실제 발생, 두 월드 인스턴스 동시 접속의 저장 경합(최대 인원 1명이라 경로 없음, T19).

## 회차 나누기·스크린샷 상한 (Q1·Q10·씬 분리 확정, 회차 2~5 상한은 제안)

한 회차 = coder → tester → reviewer 한 번(+ 사용자 V11). 회차 사이에 사용자 시작 지시를 받는다.

| 회차 | 범위 | 시작 전 필요 | 스크린샷 상한 |
| --- | --- | --- | --- |
| 1 | R01~R10, T15, BattleResult-T07 | 아래 [회차 1 시작 조건](#회차-1-시작-조건) | coder 3 · tester 4(Q10 확정) |
| 2 | R23~R32, 실제 맵 전환 확인 4건(CombatFoundation-F03·CombatPause-F01·CombatCore-FU-02·3단계 V04) | 아래 [회차 2 시작 조건](#회차-2-시작-조건) | coder 4 · tester 5(제안. 새 맵·Title 화면·이동 표현·맵별 화면을 봐야 함) |
| 3 | R11~R16 | Q11~Q17 답, 장비·재료·대장간 에셋 선택 | coder 4 · tester 5 |
| 4 | R17~R21, CombatCore-FU-21·FU-07 | Q19·Q20 답, 두 번째 액티브의 애니메이션·이펙트(기존 세팅 목록을 보여 주고 선택), 스킬 아이콘 | coder 3 · tester 4 |
| 5 | R22 | Q21 답 | coder 2 · tester 3 |

- 5단계 완료 기준(로드맵 §2)은 회차 1~5를 모두 마쳐야 판단할 수 있다(Q1, 씬 분리 결정).
- 회차 3 이후의 맵 확인은 회차 2에서 정한 맵 구조(Title↔전투 맵)를 전제로 한다. 대장간·스킬·프로필 화면은 Title 맵에서 연다.
- 에셋은 회차 시작 때 planner가 msw-search로 후보를 찾아 사용자 선택을 받고 [에셋 목록](../AssetList.md)에 올린다. 없으면 사용자 제공·msw-painter 중 묻는다(로드맵 §1 에셋 원칙).
- StageRun-T18(map01 저장 사고 방지)은 모든 회차에 적용한다. Play는 반드시 Stop으로 끝내고, 메인은 커밋 전 map01 SHA-256과 발판 수를 대조한다.

### 회차 1 시작 조건

충족한 조건(2026-12-05): 막는 질문 Q1~Q10 답, 에셋 선택 A1·B1·C1([에셋 후보](#에셋-후보-2026-12-05-planner-사용자-선택-전), [에셋 목록](../AssetList.md#5단계-회차-1-에셋)), 보물 메소 줄 비중 (나)([보물 메소 초안](#보물-메소-초안-2026-12-05-planner-사용자-확인-전)).

| 남은 조건 | 상태 | 받는 방법 |
| --- | --- | --- |
| 사용자 회차 1 시작 지시 | **충족(2026-12-05 "회차 1 시작")** | — |

### 회차 1 결과 (2026-12-06 종료)

- **판정:** reviewer READY(2026-12-06). 대상 `[code]` 62e9bea(트리 67551cd25c2bf0259a14d18435b7f148155b000c), 처음 `[code]` 0b980f8에서 CHANGES_REQUIRED 1건(GrowthSave-R01-F01, 불러온 메소·SP가 시작 순서에 따라 초기화로 덮일 수 있음)을 `PlayerProfileComponent.EnsureInit`으로 고쳤다. READY는 5단계 완료가 아니다(완료 판단은 회차 1~5 뒤).
- **충족:** R01~R10, BattleResult-T07(R03 `Ready` 신호), StageRun-T15의 파일 바이트 시험(V13)과 F01 회귀. 확인 V01·V02·V05·V07·V08·V09·V10·V11b·V13·V15 PASS, V03·V04 PASS(부분, NOT_RUN 부분은 아래), V12 로직 경로 PASS + 사용자 실제 클릭(V16).
- **사용자 V16(2026-12-06, 원문 "다 됨.").** 메인이 항목별로 안내한 전체를 수락했다(항목별 해석은 메인 정리).
  - 실제 마우스로 던전 시작 → 방 카드 → 판 → "시작 화면으로" → 다시 던전 시작이 동작했다. tester의 Maker 마우스 도구로는 커밋 상태 UI 클릭이 전달되지 않았던 GrowthSave-V12-N01은 이것으로 해소했다(R07 충족).
  - 저장 실패 안내 토스트가 시작 화면 막 아래에 흐리게 보이는 것, 시작 화면 동안 몬스터 HP "0 / 0"은 사용자가 수락했다. 고치지 않고 회차 2 R30에서 참고한다.
  - 암전 `TransitionGroup` GroupOrder 5 → 6(시작 화면 추가 때문)은 사후 승인을 받았다.
  - 시작 화면 모습(준비 중 3칸 C1), 메소 아이콘(B1)·문구가 레드 메소와 구분됨, 판 뒤 메소 증가와 Stop → Play 유지도 같은 답으로 확인됐다.
- **NOT_RUN(통과로 세지 않음):** V06 실제 마우스 연타·처리 중·다른 사용자 위조(V06 PARTIAL), V14의 StageRun-T15 F02·반격 ×2.2·가드 40%(→ 회차 2 V61), V04 결과 다시 열기·자연 패배 메소, 5분 타이머 자연 발화, 실제 접속 종료·배포 환경(9단계), 모바일(7단계).
- **확인된 사실(다음 회차 참고):** 저장 컨테이너는 `PlayerComponent.UserId`(ProfileCode와 다름). Maker는 없는 키도 값 nil 항목으로 돌려준다(nil·빈 값 = 새 플레이어). Maker Stop에서 `UserLeaveEvent`가 온다. 보물 분포 6:2:1:1, 메소 줄 10~20(3 Play).
- **추적:** GrowthSave-V06-F01·T01·T02, StageRun-T15 F02 이월은 [추적](#추적)에 있다. 근거 원문은 [GrowthSave WorkRecord](../WorkRecords/GrowthSaveWorkRecord.md)의 QA·리뷰 절이다.

### 회차 2 시작 조건

회차 2는 [씬 분리 결정](#사용자-결정-2026-12-05-씬-분리)으로 생겼다. 아래가 모두 채워져야 coder가 시작한다. 이 Plan은 구현 승인이 아니다.

| 조건 | 상태 | 받는 방법 |
| --- | --- | --- |
| 회차 1 종료 | **충족(2026-12-06)** | reviewer READY(62e9bea)·사용자 V16 "다 됨.". R25·R29의 전제(로드·저장은 DefaultPlayer의 `PlayerSaveManager`·`PlayerProfileComponent`, 시작 순서와 무관한 `EnsureInit`)는 회차 1 결과와 같아 회차 2 문구를 바꾸지 않았다. 회차 1 추적(V06-F01·T01·T15 F02)은 R28·R30·V61에 넣었다 |
| Q22~Q25 답 | **충족** | 모두 추천안(아래 [회차 2 질문](#회차-2-질문-씬-분리-회차-2-시작-전)) |
| Title 배경·맵 선택 칸 에셋 | 남음 | 회차 1과 같은 방식(Q18 (가)): planner가 msw-search로 Title 맵 배경(맵 배경 또는 마을 풍경)·맵 칸 그림(헤네시스 대표 그림, 칸 틀은 simplefantasy) 후보를 보이고 사용자가 고른다. 고른 것은 [에셋 목록](../AssetList.md)에 올린다. Title 발판·지형은 map01과 같은 리소스를 쓰는 것을 추천 |
| 사용자 회차 2 시작 지시 | 남음 | 사용자가 직접 지시한다 |

### 에셋 후보 (2026-12-05 planner, 사용자 선택 전)

**선택 결과(2026-12-05 사용자, 모두 추천안):** 시작 화면 A1(Panel_04·Btn_W190_01 4개·Tint_RoundRect_H54), 영구 메소 아이콘 B1 금색 메소 `02a489cccff24a139a6c3582a5871f58`, "준비 중" C1(#757575로 어둡게 + Icon_Lock 틴트 + "준비 중" 글자). [에셋 목록](../AssetList.md#5단계-회차-1-에셋)의 "사용 예정"에 올렸다. 아래 표는 후보 기록이다.

조사 방법: msw-ui-kit simplefantasy 테마 문서·RUID 데이터와 `HUD_Lobby` 견본 화면(시작 화면에 해당하는 원작 로비), 4단계 결과 화면 부품(Panel_04·Btn_W190_01 — 4단계 WorkRecord 기록 + 현재 `ui/RunGroup`에서 메인 Grep으로 확인), msw-search 리소스 API(`search`·`get`). simplefantasy 부품은 리소스 API에 없어(2026-12-05 `get` 404 재확인) 썸네일이 없다. 그림은 planner가 직접 보지 않았고 이름·크기·견본 쓰임으로 골랐다. 고른 뒤 coder 스크린샷으로 처음 확인한다. 고르면 planner가 [에셋 목록](../AssetList.md)에 올린다.

**(a) 시작 화면 부품** — 한 화면 한 테마(simplefantasy). 크기는 원래 크기, 9 = 9-slice(Sliced).

| 안 | 부품 | RUID | 원래 크기 | 9 | 색·글자 짝 |
| --- | --- | --- | --- | --- | --- |
| **A1(추천)** 4단계 결과 화면 재사용 | 패널 Panel_04 | `6e8e561a4582462eaad762cb11d1f835` | 500×360 | 예 | 색 #171F2D/90% 필수(색 입힘 마스크). 글자 #FFFFFF@25·#EEEDE8@30 |
| | "던전 시작"·보조 버튼 3개 Btn_W190_01(던전 시작은 크게 늘림) | `c2660e96661c4a6e8dc8eaa17eb0655c`(눌림 `3f1488d7416a4d62b3c4a6dc4042ad22`) | 190×88 | 예 | 색 #FFFFFF, 글자 #FFFFFF@26 |
| | 메소·레벨 칸 Tint_RoundRect_H54(로비 골드 칸과 같은 부품) | `b84c111b20d6446488c7cc75bd87c2b7` | 100×54 | 예 | 색 #000000/30%, 글자 #FFFFFF@26 굵게 |
| A2 원작 로비 모양 | "던전 시작" Slot_Start_01(로비 Btn_Adventure) + 아이콘 Icon_Start | `6fb5e0856ebd460abd45f595c194d70d`(눌림 `b7cb9fca562c4b9caa57d3419f0949dc`) + `c384eee2ca674ba58baf8b88c0b54924` | 120×120(로비 160×176) + 60×60 | 예 / 아니오(틴트) | 글자 #FFFFFF@20B 테두리 #293753 |
| | 보조 버튼: 프로필 Btn_Profile, 스킬 강화 Btn_Character_01, 대장간 Btn_Shop(로비 메뉴 아이콘 버튼) | `87a95bd8e52c47c3af31098822600d72` / `0e8c32028d234a3389d85a856b2b7564`(눌림 `8925ec94a6894c29807453eed3c0706a`) / `1f4f3e40ff24425aaa86365e7c6d2ed6` | 각 80×80 | 예 | 글자 #FFFFFF@22B 테두리 #2D2D2D. 대장간·스킬에 딱 맞는 그림이 아니라 이름만 보고 고름 |
| | 바탕·메소·레벨 칸 | A1과 같은 Panel_04·Tint_RoundRect_H54 | — | — | A1과 같음 |
| A3 밝은 패널 | 패널 Panel_01 | `0f4b90db8a87477e9c7a962b045f90eb` | 500×360 | 예 | 밝고 어두운 영역이 섞인 면: 밝은 몸통 #757474@26, 제목 띠 #FFFFFF@26 |
| | 버튼 Btn_W190_01 + 강조 버튼 Btn_W190_03(던전 시작) | `c2660e96…`(위) / `3a72c0cef5c94f7b9b6491a997f12fb9`(눌림 `97697b7587564251ab837713b0e5c0a6`) | 190×88 | 예 | #FFFFFF@26. Btn_W190_03의 색은 미확인 |

추천 이유: A1은 4단계 결과 화면·방 선택·NPC 대화창과 같은 부품이라 결과 → "시작 화면으로" 흐름에서 모양이 이어지고, 이미 사용자 V11에서 화면을 본 부품이다. A2는 원작 로비 모양에 가깝지만 처음 쓰는 부품이라 모습이 미확인이다.

**(b) 영구 메소 아이콘** — 레드 메소 RED 코인 `4f659e2797414aa280b54187fccd1e5a`(sprite 28×28, 붉은 동전)과 구분해야 한다.

| 안 | 이름 | RUID | 종류·원래 크기 | 9 | 썸네일 |
| --- | --- | --- | --- | --- | --- |
| **B1(추천)** | 금색 메소(메이플 기본 메소 동전) | `02a489cccff24a139a6c3582a5871f58` | sprite 28×24 | 아니오 | https://mod-resource-search-images.dn.nexoncdn.co.kr/maplestory_world/02a489cccff24a139a6c3582a5871f58.png |
| B2 | 골드 메소주머니 | `ee54373fe3ae46cdaa922b229f1b3f55` | sprite 32×32 | 아니오 | https://mod-resource-search-images.dn.nexoncdn.co.kr/maplestory_world/ee54373fe3ae46cdaa922b229f1b3f55.png |
| B3 | simplefantasy Icon_Gold(로비 골드 칸 아이콘) | `9b8936f08455493ab28cf7333b33fcbc` | 테마 부품 38×38(문서 60×60) | 예 | 없음(리소스 API 404) |

추천 이유: B1은 RED 코인과 같은 메이플 동전 묶음·비슷한 크기라 두 아이콘을 나란히 둬도 크기가 맞고, 노란 동전과 붉은 동전으로 색이 확실히 다르다(GameDesign §7.6). 작은 그림이라 32px 이상으로 키우면 흐릴 수 있다(RED 코인을 32×32로 쓴 것과 같은 정도). B2는 모양(주머니)으로도 구분되지만 "보유 금액" 표시에는 동전이 더 흔하다. B3은 테마와 맞지만 모습을 확인할 방법이 없고 RED 코인과 화풍이 다르다.

**(c) "준비 중" 잠금 표시**

| 안 | 방식 | RUID | 원래 크기 | 9 | 비고 |
| --- | --- | --- | --- | --- | --- |
| **C1(추천)** | 버튼 색을 #757575로 어둡게 + Icon_Lock(틴트) + "준비 중" 글자 | `c506125bbc8b4de693fb15de56eb559f` | 40×40(문서 60×60) | 아니오 | 원작 로비의 잠긴 버튼이 바탕을 #757575로 어둡게 칠한다(`HUD_Lobby` Img_Lock). 아이콘은 틴트라 색 지정 필요(#FFFFFF 또는 #EEEDE8) |
| C2 | C1과 같되 아이콘을 색이 있는 작은 자물쇠 Img_Lock으로 | `092a1d9b68524f83ba3a3e8e0c0f482b` | 28×28 | 예 | 견본에서 슬롯 보상 잠금에 쓰임. 함께 쓰인 글자 #EF7C59@24 |
| C3 | 아이콘 없이 버튼을 어둡게 하고 "준비 중" 글자만 | — | — | — | 에셋 추가 없음. 잠금이 덜 눈에 띈다 |

참고: 로비 견본의 사슬 그림 Img_Chain `3a7c3959c03549ac807b56c83f276b4f`(144×88)은 견본 화면 전용 부품(`kind S`)이라 후보에서 뺐다.

### 보물 메소 초안 (2026-12-05 planner, 사용자 확인 전)

**상태: (나) 확정(2026-12-05 사용자, 처음 질문은 건너뛰었고 다시 물어 답을 받음).** 레드 메소 6은 그대로 두고 메소 2를 더한다. 확률은 레드 메소 60%·메소 20%·강화 20%(공격 횟수 1·최대 HP 1), 메소 금액 10~20. 아래 표·계산은 선택 근거 기록이다.

영향 범위: 4단계 Q19("보물의 25%를 한 판 강화로")가 **20%**로 바뀐다(공격 횟수 12.5% → 10%, 최대 HP 12.5% → 10%). 레드 메소 금액 30~60, 상점 가격, 강화 효과 값은 그대로다. [4단계 Feature](../Features/4_StageRun.md)의 보물 설명은 회차 1 결과 때 coder가 고친다.

Q3로 보물 결과에 영구 메소 줄을 더하기로 했다. 보물 방은 한 번에 결과 하나만 뽑으므로(가중치 추첨) 메소 줄을 넣으면 다른 결과의 확률이 준다. 아래는 그 크기다. 메소 줄 금액은 모든 안에서 10~20(평균 15) 초안이다.

| 행 | 지금 비중(확률) | (가) 레드 4 + 메소 2 | (나) 레드 6 유지 + 메소 2 | (다) 메소 줄 없음 |
| --- | --- | --- | --- | --- |
| `henesys-meso` RED_MESO 30~60 | 6 (75%) | 4 (50%) | 6 (60%) | 6 (75%) |
| `henesys-mesoperm` MESO 10~20(새) | — | 2 (25%) | 2 (20%) | — |
| `henesys-hit` HIT_COUNT +1 | 1 (12.5%) | 1 (12.5%) | 1 (10%) | 1 (12.5%) |
| `henesys-maxhp` MAX_HP +10 | 1 (12.5%) | 1 (12.5%) | 1 (10%) | 1 (12.5%) |
| 보물 1번의 레드 메소 기대값 | 33.75 | 22.5 | 27.0 | 33.75 |
| 보물 1번의 영구 메소 기대값 | 0 | 3.75 | 3.0 | 0 |

계산 전제(4단계 Plan [레드 메소 예상 보유액](4_StageRun.md#레드-메소-예상-보유액-계산-실측-아님)과 같은 모델, 실측 아님): 탐험 Stage는 1·2·3·6·7·8의 6개, 카드 3장은 세 종류 같은 가중치에 같은 종류 최대 2장이라 보물(또는 전투) 카드가 있을 확률 20/27. 전투 승리 레드 메소 20, 중간보스(Stage 5) 40, 최종보스 0. "보물 우선"은 보물 카드가 있으면 고르고 없으면 전투를 고르는 경우다. 상점은 Stage 4·9, 가격 포션 40·검 80·방패 60(셋 다 사면 180).

| 고르는 방식 | Stage 4 도착 레드 메소: 지금 → (가) / (나) | 한 판(Stage 9까지) 번 레드 메소: 지금 → (가) / (나) | 한 판 보물 영구 메소 (가) / (나) |
| --- | --- | --- | --- |
| 보물 우선 | 90.6 → 65.6(−28%) / 75.6(−17%) | 221.1 → 171.1(−23%) / 191.1(−14%) | 16.7 / 13.3 |
| 무작위 | 53.8 → 42.5(−21%) / 47.0(−13%) | 147.5 → 125.0(−15%) / 134.0(−9%) | 7.5 / 6.0 |
| 전투 우선 | 70.7 → 61.9(−12%) / 65.4(−7%) | 181.4 → 163.9(−10%) / 170.9(−6%) | 5.8 / 4.7 |
| 전투만 | 60 → 60 / 60 | 160 → 160 / 160 | 0 / 0 |

- 계산 예(보물 우선, (가)): Stage마다 20/27 × 22.5 + 7/27 × 20 = 21.85. Stage 4 도착 = 3 × 21.85 = 65.6. Stage 9까지 = 6 × 21.85 + 40 = 171.1.
- 상점 영향: 보물 우선으로 Stage 4에서 지금은 평균 90이라 검(80)을 살 수 있지만, (가)는 65.6이라 방패(60)나 포션(40)까지, (나)는 75.6이라 검에 조금 못 미친다. 한 판 총액은 지금 221로 세 상품(180)을 다 살 수 있고, (가) 171은 못 미치며, (나) 191은 산다.
- 비교: 같은 판의 전투 승리 영구 메소(일반 10·중간보스 30·최종보스 60, Q3)는 성공한 판 기준 보물 우선 약 106, 무작위 110, 전투 우선 약 134다. 보물 메소(5~17)는 그보다 작은 보조 수입이다.

| 안 | 내용 | 추천·이유 |
| --- | --- | --- |
| (가) | 초안대로 레드 메소 6 → 4, 메소 2 | 한 판 강화 확률(25%)은 그대로지만 레드 메소 수입이 가장 크게 준다(보물 우선 −23~−28%) |
| **(나) 추천** | 레드 메소 6 유지, 메소 2를 더해 전체 비중 8 → 10 | 레드 메소 감소가 (가)의 약 절반이고 한 판 총액이 세 상품 값(180)을 넘는다. 대신 보물 강화 확률이 25% → 20%로 준다(4단계 Q19 "보물의 25%를 강화"가 20%로 바뀜) |
| (다) | 보물 메소 줄을 빼고 영구 메소는 전투 승리로만 | 4단계 흐름은 그대로지만 **Q3 결정(보물 메소 줄 추가)을 바꾸는 선택**이다 |

- 어느 안이든 레드 메소 금액(30~60)과 상점 가격은 바꾸지 않는다. 바꾼 수치의 체감은 회차 1 V16에서 본다. 메소 줄 금액(10~20)도 함께 고칠 수 있다.

## 이전 단계 이월 배치

| 항목 | 이번 배치 |
| --- | --- |
| [StageRun-T15](4_StageRun.md#추적) 파일 바이트 시험·회차 1 F01/F02 전용 회귀 | **회차 1 결과:** 파일 바이트 시험 V13 PASS(7개 표), F01 PASS(62e9bea 재검증). **F02·반격 ×2.2·가드 40%는 NOT_RUN → 회차 2 V61**(실제 전투 입력 또는 사용자 직접 플레이). 4단계 회차 3 밸런스 자료는 Q3·Q17 견본 수치 질문의 참고로 쓴다 |
| [BattleResult-T07](3_BattleResult.md#추적) HUD 동기화 가드 | **회차 1에서 해결(R03, 62e9bea).** `PlayerLevelComponent.Ready`(@Sync) 신호를 값 적용 뒤 켜고 `LevelExpHudController`는 `Ready` 전에는 그리지 않는다. 재접속 첫 HUD가 저장 값과 같음(V02) |
| [CombatCore-FU-21](CombatCore.md) 위 버튼 액티브 아이콘 | **회차 4**(R20) |
| [CombatCore-FU-07](CombatCore.md) 스킬별 타격 간격·프레임 지연 열 | **회차 4**에서 두 번째 액티브에 필요할 때만. 필요 없으면 (C) 유지 |
| StageRun-T19 / 4단계 "5단계에 주는 조건" | 회차 1 설계 조건(플레이어별 키, 소유자 검사 유지). 9단계 출시 확인은 그대로 |
| StageRun-T18 | 상시 규칙(위) |
| [로드맵 §3 "마을↔Run 맵 구조"](../DevelopmentRoadmap.md) 시험 | **회차 2**(R24). 2026-12-05 씬 분리 결정으로 6단계 첫 시험에서 당겼다. 맵 이동 방식만 정하고, 마을 해금·2번 마을 맵은 6단계 그대로 |
| 실제 맵 전환 확인 4건: [CombatFoundation-F03](CombatFoundation.md)·[CombatPause-F01](CombatPause.md)·[CombatCore-FU-02](CombatCore.md)·[3단계 V04 맵 이탈](3_BattleResult.md) | **회차 2**(R32·V60). Title↔전투 맵으로 맵이 실제로 둘이 되는 첫 회차다. 각 Plan의 "시점" 문구는 2026-12-06 "5단계 회차 2"로 맞췄다(메인 승인 범위) |
| StageRun-T06·T07·T11·T12·T17 | 6단계 그대로. 5단계는 몬스터를 바꾸지 않는다 |
| StageRun-T13·T19 | 9단계 그대로 |
| StageRun-T16 모바일, CombatFoundation-F04 | 7단계. 5단계 새 화면도 모바일 NOT_RUN으로 더한다 |
| [3단계 Plan](3_BattleResult.md) "레벨에 따른 능력치·스킬 포인트(5단계)" | SP는 R05. 레벨에 따른 능력치는 두지 않는다(Q9). 3단계 Plan 문구 정리는 메인 승인 뒤 |

## 사용자 질문

### 막는 질문 (회차 1 시작 전) — 2026-12-05 답: 모두 추천안

답은 [사용자 결정](#사용자-결정-2026-12-05-q1q10)에 있다. 아래 표는 질문·선택지 기록이다. 표 안의 회차 번호는 질문 당시(4회차) 기준이고, 지금 번호는 [씬 분리 결정](#사용자-결정-2026-12-05-씬-분리)의 대응표를 따른다.

| ID | 질문 | 선택지 | 추천·이유 |
| --- | --- | --- | --- |
| Q1 | 5단계 회차 구성 | (가) 4회차: 1 저장·메소·시작 화면 → 2 장비·대장간·스타포스·합산 → 3 스킬·프로필 → 4 잠재능력 / (나) 3회차: 잠재능력을 회차 2에 합침 / (다) 잠재능력은 표 구조와 견본 행만 5단계, 기능은 7·8단계로(로드맵 변경이라 사용자 승인 필요) | **(가).** 저장 뼈대를 먼저 검증해야 뒤 회차의 저장 실패·중복 확인이 같은 틀을 쓴다. 잠재능력은 무작위·등급 규칙이 따로 있어 분리하면 회차마다 검증량이 감당할 만하다 |
| Q2 | 시작 화면 도입과 판 흐름 | (가) Play → 로드 → 시작 화면 → "던전 시작" → 판. 결과 화면 버튼은 "시작 화면으로" 하나(GameDesign §7.2) / (나) (가) + 결과 화면에 "재도전"도 남김 / (다) 지금처럼 자동 시작, 성장 메뉴는 결과 화면에서 엶 | **(가).** GameDesign §3·§7.2의 흐름 그대로이고, 판 밖에서만 성장·장착을 바꾸는 규칙(Q16)이 단순해진다. 4단계 Q3 "Play 시작 때 자동 시작·재도전"을 바꾸는 결정이다. 회차 2·3 전의 대장간·스킬·프로필 버튼은 "준비 중" 잠금으로 보이는 것을 추천 |
| Q3 | 5단계 메소 획득원(드롭 표는 6단계) | (가) 전투 승리 고정 메소(일반·중간보스·최종보스, `GrowthRuleData`) + 보물 결과에 메소 줄 추가 / (나) 전투 승리 고정 메소만 / (다) 6단계 드롭 표 전까지 지급 없음, 시험용 시작 메소만 | **(가).** GameDesign §6이 전투 처치·보물에서 메소를 준다고 적었고, 대장간을 쓰려면 반복 플레이로 메소가 쌓여야 한다. 금액은 견본 초안(Q17과 함께): 일반 10·중간보스 30·최종보스 60, 보물 메소 비중은 레드 메소 75% 중 일부를 나눔 — 사용자 수정 |
| Q4 | 판에서 얻은 메소의 반영 시점과 실패·중단 지급 | (가) 얻는 순간 보유 메소에 더함(실패·중단해도 그대로, EXP 유지 규칙과 같음) / (나) 결과 화면에서 한 번 정산, 성공 100%·실패는 비율(`FailMesoKeepRate`)·중단 0 / (다) 결과 화면 정산, 실패·중단 0 | **(가).** GameDesign 머리말 "패배해도 메소와 영구 강화는 유지"와 4단계 Q7(EXP 회수 없음)에 맞고, 판 중 끊겨도 유실이 없어 저장 실패 처리가 단순하다. 결과 화면 칸은 "이번 판 메소 +n"으로 보인다. (나)를 고르면 실패 비율 값도 정해야 한다 |
| Q5 | 저장 시점과 저장 실패 처리 | (가) 메소를 쓰는 동작(제작·강화·스킬 강화·잠재 재설정)은 **저장 성공을 확인한 뒤** 결과를 확정·표시, 실패하면 되돌리고 "저장 실패, 다시 시도" 안내. 판 결과 정산·장착 변경은 비동기 저장 + 실패 시 다음 저장에서 재시도. 이탈 때 AndWait / (나) 모든 변경을 메모리에만 반영하고 5분마다·이탈 때 저장(빠르지만 끊기면 마지막 저장 뒤 변경 유실, 강화 실패 뒤 끊고 다시 하는 반복이 가능) / (다) 모든 변경을 저장 성공 뒤 확정 | **(가).** 무작위 강화 결과를 저장 전에 보이면 접속을 끊어 되돌리는 반복이 가능하다. 성장 동작은 드물어 동작당 저장 1회의 크레딧 부담이 작다(Set 1회 = 1크레딧/4KB). 주기 저장 간격은 5분(공식 예시)을 추천 |
| Q6 | 불러오기 실패 처리 | (가) 서버가 1회 다시 시도, 그래도 실패면 시작 화면에 "저장 데이터를 불러오지 못했습니다" 안내와 함께 던전·성장 버튼을 잠그고 저장을 막음(덮어쓰기 방지) / (나) 접속 종료(KickUser, 공식 문서 예시) / (다) 기본값으로 플레이하되 저장만 막음 | **(가).** 저장 덮어쓰기를 막으면서 사용자가 이유를 본다. (나)는 Maker 시험에서 동작을 확인하기 어렵고, (다)는 플레이한 결과가 사라져 혼란스럽다 |
| Q7 | 저장 식별자·키 구성·진행 기록 범위 | 식별자: (가) `UserId`(API 매개변수 이름과 공식 문서 예시) / (나) `ProfileCode`(공식 플레이어 데이터 패키지 방식). 키: 위 [DataStorage 구조](#datastorage-구조-플레이어별-보유-상태)의 6키(Profile·Gear·Items·Skills·Loadout·Progress). 진행 기록: (ㄱ) 마을별 최고 도달 Stage id·클리어 횟수·마지막 결과 / (ㄴ) 기록 없음(6단계 해금 때) | **(가) + 6키 + (ㄱ).** 4단계 runId가 이미 UserId를 쓰고 API 이름도 userId다. 두 식별자 차이는 확인되지 않았으므로 회차 1 첫 시험에서 Maker 값으로 확인한다. (ㄱ)은 완료 기준 "마을·Stage 고유 id 기록"을 실제로 검증할 수 있고 6단계 해금 조건의 재료가 된다 |
| Q8 | MSWPackages 적용 | (가) 설치하지 않고 `player-data-package`의 로드·저장 계약을 직접 구현(datastorage.md §8 보강판) / (나) `player-data-package` 설치 뒤 로딩 화면·GM 도구를 끄고 개조 / (다) (나) + `inventory-package` | **(가).** 패키지의 밴·킥·GM·로딩 화면·관리자 의존과 인벤토리 패키지의 직업·아바타 장비는 이 게임에 맞지 않는다([검토 표](#mswpackages-검토-원격-readme만-읽음-설치복사-안-함)). 4단계 상점도 같은 이유로 직접 만들었다 |
| Q9 | 스킬 포인트 지급과 레벨 효과 | SP: (가) 레벨이 오를 때마다 `PlayerLevelData.SkillPointGain`만큼(견본 레벨마다 1) / (나) 레벨마다 다른 값 / 레벨 효과: (ㄱ) 레벨은 SP만 주고 능력치는 올리지 않음 / (ㄴ) 레벨별 최대 HP 등도 오름(표 열 추가) | **(가) + (ㄱ).** GameDesign §1·§6은 "레벨에 따른 스킬 포인트"만 적었다. 레벨 능력치까지 넣으면 합산 대상과 밸런스 변수가 늘어난다. 지금 최고 레벨이 5라 견본 SP는 최대 4다. 레벨 표 확장(행 추가)은 8단계 행 채움에서 해도 된다 |
| Q10 | 회차 1 시험 환경 | 스크린샷 상한 (가) coder 3·tester 4 / (나) 다른 값. 빈 저장 시험: (ㄱ) tester가 시험 사용자의 5단계 키만 프로브로 지우고, 시험 전 값을 기록했다 끝나면 복원(Maker 시험 저장소만) / (ㄴ) 사용자가 Maker 설정 Create → Data Storage Setting에서 초기화 | **(가) + (ㄱ).** 앞 단계 회차 1과 같은 상한이다. (ㄱ)은 사용자 작업 없이 반복할 수 있고, 시험 저장소만 건드린다. 배포 저장소는 건드리지 않는다 |

### 회차 2 질문 (씬 분리, 회차 2 시작 전) — 답: 모두 추천안

사용자 답(메인 전달, 2026-12-06 기록): Q22 (가) 설정은 "준비 중" 잠금, Q23 (가) 맵 이동 방법은 coder가 시험으로 정하고 reviewer가 근거 확인, Q24 (가) 0.4초 암전 재사용, Q25 (가) Title 캐릭터는 서 있고 이동·점프를 막음. 요구 R24·R26·R28·R31에 반영했다.

| ID | 질문 | 선택지 | 추천·이유 |
| --- | --- | --- | --- |
| Q22 | Title "설정" 버튼 내용 | (가) "준비 중" 잠금 버튼으로만 두고 내용은 7단계(사운드·연출 확인 때) / (나) 최소 설정: 배경음·효과음 크기(새 저장 키 또는 `Profile` 필드가 필요, 저장 확인 늘어남) / (다) 다른 내용(조작 안내·저장 초기화 등)을 사용자가 지정 | **(가).** GameDesign §7.2 시작 화면 목록에 설정이 없고, 소리 설정은 7단계 사운드 확인과 함께 정하는 것이 자연스럽다. 회차 2는 맵 이동·저장 검증이 무겁다. 버튼 자리만 만들면 나중에 내용만 붙인다 |
| Q23 | 맵 이동 방식(R24) 결정 주체 | (가) coder가 시험 결과로 고르고 메인에 보고, reviewer가 근거를 확인. 단 일반 맵 이동이 R25·R28 조건을 못 채우거나 인스턴스 맵이 필요해 보이면 멈추고 사용자에게 묻는다 / (나) 시험 결과를 사용자에게 보이고 사용자가 고른 뒤 구현을 이어 감 | **(가).** 격리 목적이 없어(최대 인원 1명) 판단 기준이 기술 조건뿐이고, 회차 중간에 멈추지 않아도 된다. 예외 조건에서만 사용자에게 올린다 |
| Q24 | 맵 이동 표현 | (가) 지금 Stage 전환의 암전(0.4초)을 맵 이동에도 다시 씀 / (나) MSW 기본 맵 이동 표현 그대로 / (다) 새 로딩 화면 | **(가).** 이미 사용자가 확인한 표현이고 암전 화면이 맨 위 규칙(R30)과 맞는다. (다)는 새 에셋·화면이 필요하다 |
| Q25 | Title 맵의 캐릭터 | (가) 캐릭터를 세워 보이되 이동·점프는 막음 / (나) 캐릭터를 숨김(화면만) / (다) 자유 이동(마을처럼 돌아다님) | **(가).** GameDesign §7.3 "시작 화면은 플레이어와 마을 테마를 중심으로 구성"에 맞고, 장비·외형 변화가 생기는 회차 3 이후 확인에도 쓸 수 있다. (다)는 Title 전투 입력 차단(R31)과 별개로 이동 경계·발판이 더 필요하다 |

### 나중 질문 (해당 회차 시작 전, 지금 답해도 됨)

| ID | 질문 | 선택지 | 추천·이유 | 회차 |
| --- | --- | --- | --- | --- |
| Q11 | 영구 보정 대상 수치 범위 | (가) 최대 HP·타당 피해·공격 횟수·받는 피해율만 / (나) (가) + 가드 잔여 피해율·반격 배율 / (다) (나) + 저스트·패링 판정 창 | **(가).** 판정 창·반격 배율은 2단계에서 사용자가 체감으로 확정한 핵심 규칙(0.20초·×2.2)이고, 바꾸면 패턴 난이도 전체가 흔들린다. 표(`StatData`)에 행을 더하면 나중에 넣을 수 있게 구조만 열어 둔다. 이동·복귀 속도도 제외 | 3 |
| Q12 | 보정 결합 방식·순서·상한 | (가) 수치마다 `StatData.CombineType`으로 정함(최대 HP·타수·타당 피해 = 더하기, 받는 피해율 = 곱하기), 순서 기본값 → 영구 → 한 판 → 상·하한 / (나) 모두 더하기(받는 피해율도 −% 합산) / (다) 퍼센트 보정(곱하기) 중심 | **(가).** 4단계 한 판 한정 규칙(방패 곱하기, Q25)과 같은 방식이라 화면 문구·계산이 하나로 맞는다. 상한 견본: 받는 피해율 하한 0.2, 공격 횟수 상한은 19타 초과 분배 규칙이 있으니 두지 않음 — 사용자 수정 | 3 |
| Q13 | 장비 슬롯과 유지 범위 | 슬롯: (가) 무기·방어구·장신구 각 1칸 / (나) 장신구 2칸 이상. 유지: (ㄱ) 제작 장비는 영구, 상점 장비는 한 판(지금 그대로), 보스·일반 드롭 장비는 6단계 드롭 때 영구로 넣음 / (ㄴ) 드롭 장비도 한 판 한정 | **(가) + (ㄱ).** GameDesign §7.2 대장간 목록이 무기·방어구·장신구이고, 보스가 "특정 장비를 드롭"한다는 §6 서술은 영구 보상으로 읽는 것이 자연스럽다. 드롭 자체는 6단계 | 3 |
| Q14 | 제작 비용·성공 규칙 | (가) 메소 + 재료, 재료 1종을 5단계에 도입(획득원: 전투 승리 때 견본 수량) / (나) 메소만, 재료 열은 표에 두고 행은 6단계 드롭 때 / 성공: (ㄱ) 제작은 항상 성공 / (ㄴ) 제작도 성공률 | **(나) + (ㄱ).** 재료 획득원은 6단계 드롭 표가 정하는 것이 자연스럽고, 5단계는 열과 저장 키(`Items`)만 마련해 검증한다. 단 로드맵 2단계 표 "영구/임시 아이템 분리"를 5단계에서 실제로 보이려면 (가)가 낫다 — 사용자 판단 | 3 |
| Q15 | 스타포스 성공 규칙과 실패 처리 | (가) 실패 = 단계 유지·메소만 소모 / (나) 일부 단계부터 실패 시 한 단계 하락 / (다) 하락·파괴 포함(메이플 원작). 표는 어느 쪽이든 Keep·Down·Destroy 비중 열을 둔다 | **(가) 견본 + 표 열은 셋 다.** 로그라이트 영구 성장에서 파괴는 손실감이 크고 저장 실패 처리도 복잡해진다. 열이 있으니 8단계에서 단계별로 바꿀 수 있다. 견본 단계 수·성공률은 Q17 | 3 |
| Q16 | 전투 중·판 중 장비·스킬 교체 | (가) 판 밖(시작 화면)에서만, 판 시작 때 고정 / (나) 판 중 방 선택·상점에서도 교체 / (다) 전투 중에도 교체 | **(가).** GameDesign §8 미결정 항목이다. 판 시작 스냅샷 하나로 합산이 단순하고, 4단계 상점·HUD 표시와 겹칠 경로가 없다 | 3 |
| Q17 | 견본 수치(장비·강화) | (가) planner 초안을 회차 3 Plan에 표로 두고 사용자가 고침: 장비 3종(무기 공격력, 방어구 최대 HP, 장신구 받는 피해), 스타포스 0~5단계, 비용·성공률은 단계마다 오름 / (나) 사용자가 처음부터 값을 줌 | **(가).** 4단계와 같이 기본안 → 사용자 수정 → V11 체감 순서. 타당 피해가 지금 1이라 무기 보정을 공격 횟수로 줄지 타당 피해로 줄지가 핵심이며, 초안에서 두 방안을 함께 보인다. 4단계 회차 3 밸런스 자료(10 Stage 완주 HP·레드 메소 흐름)를 참고한다 | 3 |
| Q18 | 에셋(시작 화면·메소 아이콘·대장간·장비·재료·스킬 아이콘·별 표시) | (가) 회차마다 planner가 msw-search 후보를 보이고 사용자가 고름(simplefantasy 테마 유지) / (나) 임시 기본 그림으로 먼저 구현, 7단계에 교체 | **(가).** 로드맵 §1 에셋 원칙이고 4단계도 같은 방식이었다. 임시를 쓰면 [에셋 목록](../AssetList.md)에 올린다. 회차 2 Title 배경·맵 칸도 같은 방식 | 1~4 |
| Q19 | 견본 스킬 구성 | (가) 액티브 2개(지금 기본 공격 + 1개), 패시브 3개(각각 최대 HP·타당 피해·받는 피해) / (나) 액티브 1개(기본 공격만) + 패시브 3개 / (다) 액티브 3개 이상 | **(가).** 액티브 교체(위 버튼 연결, FU-21)와 슬롯 규칙을 실제로 검증하려면 둘이 필요하다. 두 번째 액티브의 모습·이펙트는 회차 4 시작 때 기존 애니메이션 세팅 목록을 보여 주고 고른다 | 4 |
| Q20 | 스킬 강화 규칙 | (가) 레벨마다 SP 1, 최대 레벨 3(견본), 되돌리기(초기화) 없음 / (나) 레벨이 오를수록 SP 증가 / (다) (가) + 메소로 SP 초기화 | **(가).** 견본 SP가 최대 4(Q9)라 단순한 값이 검증에 맞다. 초기화는 필요해질 때 따로 정한다 | 4 |
| Q21 | 잠재능력 규칙 | (가) 등급 1개·옵션 2줄, 메소로 전체 재설정, 등급 상승 없음 / (나) 등급 2~3개·재설정 때 등급 상승 확률 / (다) 줄 고정·일부 줄만 재설정 | **(가) 견본 + 등급 열은 둠.** 5단계는 구조 확정·견본 검증이 목적이다. 등급 상승은 8단계에서 행으로 늘린다 | 5 |

## 위험·주의

- **Maker의 이탈 이벤트:** 회차 1 V11b에서 Maker Stop 때 `UserLeaveEvent`가 오고 AndWait 저장이 다음 Play 값에 반영됨을 확인했다. 실제 접속 종료·배포 환경은 9단계에서 본다.
- **중단(Abort) 때 저장 안 함(설계대로):** R02 저장 시점(판 결과·5분 주기·이탈)에 중단은 없다. 중단한 판에서 얻은 메소는 메모리에 남아 5분 주기·이탈 저장으로 나가므로, 그 사이 비정상 종료되면 잃을 수 있다(회차 1 reviewer 관찰).
- **저장 식별자:** `GetUserDataStorage`의 매개변수 이름은 `userId`이고 공식 문서 예시도 UserId를 쓰지만, 공식 패키지는 ProfileCode를 넘긴다. 두 값의 동작 차이는 확인되지 않았다(datastorage.md §2). 회차 1에서 `PlayerComponent.UserId`(ProfileCode와 다른 값)로 고정했다. 출시 뒤 바꾸면 기존 저장을 잃는다.
- **Maker 시험 저장 공유:** Maker 시험 저장은 Play가 끝나도 남는다. 시험이 사용자의 시험 진행 상태를 바꿀 수 있으니 Q10 (ㄱ)의 기록·복원을 지킨다. 크레딧이 Maker 시험에도 쌓이는지는 확인하지 않았으므로 분포 시험에서 DataStorage를 부르지 않는다.
- **`OnEndPlay` 저장 금지:** MSW 문서("Efficiently Utilizing DataStorage")는 OnEndPlay의 AndWait 저장이 재접속 때 이전 값을 읽게 할 수 있다고 한다. 이탈 저장은 `UserLeaveEvent`에서만 한다.
- **`DefaultPlayer.model` 수정:** 새 서버 컴포넌트를 `Global/DefaultPlayer.model`에 ModelBuilder로 붙인다(기존 수정 방식). 새 `.model` 파일을 `Global/`에 만들지 않는다.
- **`.ui` 수정:** 시작 화면(회차 2부터 Title 화면)·맵 선택·대장간·스킬·프로필은 새 UIGroup이 될 가능성이 크다. UIBuilder로만 만들고 GroupOrder를 기존과 겹치지 않게 정한다(회차 1 뒤 파일 값: Toast 3·Run 4·Start 5·Transition 6. 암전 5 → 6은 2026-12-06 사용자 V16 사후 승인). 암전 덮개가 가장 위인 규칙은 유지한다. Maker 메모리 값이 파일과 다를 수 있다(T01).
- **맵 이동 때 플레이어 재생성(회차 2):** coder 보고대로 `PlayerSaveManager`는 DefaultPlayer 컴포넌트다. 맵 이동에서 플레이어 엔티티가 다시 만들어지면 로드가 다시 돌거나(빈 값·오래된 값으로 덮어쓰기 위험) 이동 전 남은 변경이 두 번 저장될 수 있다. R24 시험 결과로 R25를 정하기 전에는 맵 이동 코드를 만들지 않는다.
- **Title의 `GetRun` nil(회차 2):** `RunManager`는 map01 맵 컴포넌트라 Title에서는 없다. 지금 화면·HUD 코드 중 `GetRun` 결과를 nil 검사 없이 쓰는 곳이 Title에서 오류를 낼 수 있다(V57).
- **Play 시작 맵(회차 2):** Play 시작 맵을 바꾸는 방법이 Maker 설정(사용자 작업)일 수 있다. coder가 확인하고, 사용자 작업이면 메인이 사용자에게 요청한다. `.config`는 값만 Maker가 관리하므로 손으로 고치지 않는다.
- **맵 둘의 저장 사고(회차 2):** 새 맵이 생기면 StageRun-T18 대조 대상이 둘이 된다. Maker가 두 맵을 다시 저장해도 발판·엔티티가 바뀐 재저장은 예외로 넣지 않는다.
- **UI 그룹은 맵과 무관(회차 2):** UI 그룹은 맵 이동 뒤에도 남으므로 맵마다 보일 그룹을 코드로 정해야 한다(R30). 회차 1의 `StartGroup`이 Title로 옮겨지기 전까지 GroupOrder가 겹치지 않게 본다.
- **4단계 계약 변경:** Q2로 4단계 Q3(Play 시작 때 자동 시작, 결과 버튼 "재도전")가 바뀌었다. 영향 범위는 [Q2 영향](#q2로-바뀌는-4단계-동작-계약). 4단계 Feature는 회차 1 coder가 갱신했고, GameDesign 흐름 문구는 회차 1 종료 때 planner가 맞췄다(2026-12-06).
- **보물 비중 변경:** (나) 확정으로 보물의 레드 메소 기대값이 33.75 → 27.0, 강화 확률이 25% → 20%로 준다(4단계 Q19 변경). 한 판 레드 메소 기대 감소는 약 6~14%다(계산, 실측 아님). 분포는 회차 1 V04에서 6:2:1:1로 확인했고(3 Play), 사용자 V16에서 문제 삼지 않았다.
- **문서 표현 차이(Q4로 해소):** GameDesign 머리말 "패배해도 메소와 영구 강화는 유지"는 Q4 (가)로 "그 판에서 얻은 메소도 유지"로 정해졌다. §6·§8의 "실패 시 메소·드롭 지급 범위 추가 확정" 중 메소 부분은 해결됐고 드롭 부분만 6단계에 남는다. 이 Q4 문구(머리말·§6·§8)는 2026-12-06 사용자 승인("네, 바꿔줘")으로 planner가 반영했다. 드롭 지급 범위만 6단계에 남는다.
- **로드맵 표현:** 로드맵 §1은 "최종 능력치 = DataSet 기본값 + 강화 보정"으로 더하기만 적었지만, 4단계 사용자 결정으로 받는 피해는 이미 곱하기다. §3 "5:"가 결합 방식을 미결정으로 둔 것과 충돌은 아니며, Q12 답을 받으면 planner가 로드맵 문구를 승인 범위에서 맞춘다.

## 추적

| ID | 내용 | 다시 볼 조건·시점 |
| --- | --- | --- |
| GrowthSave-V06-F01 | 낮음. `RequestStartRun`의 중복 방지가 기억한 마지막 요청 번호 이하를 거부해, 위조한 큰 번호 한 번이 그 플레이어의 정상 시작을 맵을 다시 열 때까지 막는다(정상 UI 경로 없음, 최대 인원 1명) | **회차 2 R28**(요청 번호 규칙 다시 정함), 확인 V53 |
| GrowthSave-T01 | Maker 메모리의 UI GroupOrder(Start 4·Run 5)가 파일 값(Start 5·Run 4)과 다를 수 있다. 두 그룹은 동시에 보이지 않아 회차 1 결과는 같았다. Maker가 이 값을 재저장하면 의미 있는 값 변경이므로 `[code]`에 섞지 않고 사용자에게 알린다 | **회차 2 R30**에서 최종 값 결정, 완료 기준 "Play 중 런타임 GroupOrder 덤프 = 파일"(V59) |
| GrowthSave-T02 | Maker 재저장 때 생기는 기본값 차이: map01에 `RunManager.ResultMeso: 0` 줄 추가, `GrowthRuleData.userdataset` 줄바꿈 CRLF. 2026-12-05 한 번 나왔고 tester가 커밋 값으로 되돌렸다 | 다시 나오면, 내용이 기본값·줄바꿈뿐일 때 다음 `[code]`에 함께 넣고(CLAUDE.md 2026-11-29 규칙) WorkRecord에 적는다. map01 SHA-256 기준이 바뀌므로 StageRun-T18 대조 기준도 그때 갱신한다 |
| StageRun-T15 F02·반격 ×2.2·가드 40% | 회차 1 V14에서 NOT_RUN(실제 전투 입력 필요, 전투 파일 변경 없음). 통과로 세지 않는다 | **회차 2 V61**(또는 사용자 직접 플레이) |
