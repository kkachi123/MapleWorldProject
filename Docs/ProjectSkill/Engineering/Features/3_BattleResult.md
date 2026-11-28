# 3단계 — BattleResult — 전투 한 방 완성 (회차 1)

## 현재 결과

2026-11-28 회차 1을 끝냈다(READY — 사용자 V11 수락, 대상 `[code]` ee9cb9e). map01(MapleTile, `TileMapMode=0`)에서 머쉬맘 1개체와의 전투가 **준비 → 진행 → 승리 또는 패배 → 정산 → 결과 팝업**으로 한 번씩만 진행된다. 승리하면 처치 경험치를 전투가 끝난 뒤 한 번만 Level·EXP에 반영한다. 결과 팝업의 "다시 전투"로 새 전투를 반복할 수 있다.

한계:

- **3단계 완료가 아니다.** 회차 2(화면 하단 Level·EXP HUD R10, 레벨업 연출 Q9)가 남았다. 지금 Level·EXP는 결과 팝업과 레벨업 토스트에서만 보인다.
- Level·EXP는 Play 동안만 서버 메모리에 있다. Stop 뒤 다시 Play하면 Lv1·EXP 0이다(영구 저장은 5단계).
- 사망한 판의 EXP 회수·레벨 되돌림은 4단계다. 3단계는 패배한 전투의 EXP만 0이고, 회수에 쓸 정산 기록만 남긴다.
- "다시 전투"는 검증용 임시 경로다. 4단계 방 흐름이 대체한다([BattleResult-T01](../Plans/3_BattleResult.md#추적)).
- 남은 위험·미룬 결정은 [3단계 Plan 추적](../Plans/3_BattleResult.md#추적)(T01~T06)에 있다.

## 사용·조절 방법

### 동작 계약

| 상황 | 동작 |
| --- | --- |
| 전투 시작 | 시작 문구·준비 시간 없이 지금처럼 바로 시작한다. 진행으로 들어갈 때 서버가 전투 id(`userId-순번`, Play마다 1부터)를 발급한다. 진행 중에만 플레이어 공격·몬스터 공격 시작을 받는다 |
| 승리 | 머쉬맘 HP 0 순간 한 번. 기존 die 1회 재생·끝 프레임 정지·사망음을 그대로 쓰고, die 끝 프레임 고정 직후 결과 팝업이 열린다 |
| 패배 | 플레이어 HP ≤ 0 또는 사망 상태가 된 순간 한 번. 자동 부활이 없고 엔진 기본 `DEAD` 모습(흰 유령처럼 서 있는 모습)으로 남는다. 머쉬맘은 대기 공격을 취소하고 기존 복귀 점프로 Home에 가서 stand로 선다(이미 Home이면 바로 stand, Home을 못 잡았으면 제자리). 결과 팝업은 바로 열리고, 그동안 머쉬맘은 공격하지 않는다 |
| 동시 전투 불능 | 같은 서버 판정 순간 양쪽이 불능이면 패배 우선, EXP 0 |
| 중단 | 대결 상대가 사라지거나 Stop하면 승패·정산·결과 없이 끝난다 |
| 결과 팝업 | 기존 PopupGroup·UIPopup 모양을 정지 요청 없이 연다. 내용: 승리·패배, 상대 이름, 획득 EXP(패배 0), `Lv.전 (EXP 전) → Lv.후 (EXP 후)`, 레벨업이면 "레벨 업!". 버튼은 "다시 전투" 하나다. 결과 팝업만 위로 230 UI px 올라가 플레이어·몬스터가 보인다 |
| 레벨업 토스트 | 레벨이 오르면 처음 열 때 한 번 "레벨 업! Lv.N"(약 2초). 올린 팝업 위쪽 가장자리와 겹치지만 글자는 읽힌다 |
| 입력 차단 | 결과 팝업이 떠 있는 동안 방향키·WASD·화면 버튼 4개가 전투 동작을 하지 않는다(입력 차단 출처 "result") |
| 다시 전투 | 버튼은 서버 요청만 보낸다. 서버가 요청자 = 현재 대결 플레이어, 전투 종료됨, 결과 표시됨, 전투 id 일치, 처리 중 아님을 확인한다. 새 머쉬맘을 먼저 스폰(실패하면 결과 유지)하고, 이전 머쉬맘을 지우고, 플레이어를 BattlePos2·최대 HP로 세운다(패배였으면 부활). Level·EXP·정산 기록은 유지한다. 같은 요청이 겹치면 두 번째는 거부한다(`busy`) |
| HP 표시 | 플레이어·몬스터 HP 문자는 0 아래로 보이지 않는다(바는 원래 0~1). 피해 숫자는 실제 피해값 그대로다 |

전투 중 정지 팝업 경로와 2단계 전투 계약([2단계 Feature](2_CombatCore.md))은 바꾸지 않았다. 결과 팝업이 열려 있으면 정지 팝업 요청만 거부한다.

### 데이터

CSV를 고친 뒤 Maker Refresh → Play로 반영한다. 경로는 `RootDesk/MyDesk/` 기준이다. 이 값은 규칙이 아니라 데이터다.

| 표 | 위치 | 열(id 제외) | 현재 행 |
| --- | --- | --- | --- |
| MonsterStatData | `DataSet/` | MaxHp, AttackDamage, AttackInterval, **KillExp**(회차 1 추가) | default 100·12·3.0·**0**, mushmom 100·12·3.0·**120** |
| PlayerLevelData(새) | `DataSet/`(`serveronly`) | Level, RequiredExp(그 레벨에서 다음 레벨까지 필요한 EXP) | lv1 1·100, lv2 2·150, lv3 3·200, lv4 4·250, lv5 5·빈 칸 |

- **KillExp**: 0 이상의 정수. 빈 칸은 default 행 값(0)이다.
- **PlayerLevelData**: default 행이 없다. 마지막 행의 빈 `RequiredExp`가 최고 레벨(지금 Lv5)이다. Level은 1부터 빈틈없이 이어져야 하고, 다른 행의 RequiredExp는 양의 정수여야 한다.
- **잘못된 표**: 열 누락·잘못된 값·Level 빈틈이면 경고 1회 뒤 몬스터 스폰을 거부한다(전투 시작 안 함, 로그 `spawn refused reason=stats` 또는 `reason=levelTable`). 일부 행이나 이전 캐시로 진행하지 않는다.
- **계산**: 시작 Lv1·EXP 0. 남는 EXP는 이월하고 한 번에 여러 레벨이 오를 수 있다. 최고 레벨에 닿으면 EXP 0을 유지하고 넘친 양은 버린다. 지금 값이면 첫 승리에 Lv2·EXP 20, 두 번째 승리 뒤 Lv2·EXP 140, 세 번째 승리에 Lv3·EXP 110, 여섯 번째 승리에 Lv5다.

### 정산 기록 (4단계 회수용)

- 서버가 전투 id당 한 번만 정산한다. 패배·동시 전투 불능은 EXP 0으로 기록만 남긴다. 같은 id로 다시 정산하면 아무것도 하지 않는다. 클라이언트는 정산을 부를 수 없다.
- 플레이어 서버 메모리에 전투마다 한 줄을 남긴다(Play 세션 동안): `battleId`, `runId`(3단계는 비움), `result`(VICTORY·DEFEAT), `monsterKey`, `killExp`(표 값, 패배에도 남음), `grantedExp`(실제 반영량, 최고 레벨이면 줄어듦), `levelBefore`·`expBefore`·`levelAfter`·`expAfter`.
- 결과 팝업은 이 기록 값만 읽는다. 다시 보내도 팝업이 새로 열리지 않고 지급도 없다.

### 조절 항목·파일

- `UI/UIPopup`의 `ResultPanelOffsetY`(기본 230 UI px): 결과 팝업만 올리는 양. 0이면 화면 가운데(이전 위치).
- `Player/PlayerHealthComponent`의 `RespawnDuration` = 100000000: 엔진 자동 부활을 막는 값이다. 부활은 "다시 전투"의 서버 처리에서만 한다.
- 책임 위치: 전투 수명·결과 확정·다시 전투는 `Managers/MonsterManager`(map01 맵 컴포넌트), Level·EXP·정산 기록·결과 전송은 `Player/PlayerLevelComponent`(`Global/DefaultPlayer.model`에 추가), 레벨 표 로더는 `Catalog/PlayerLevelCatalog`, KillExp 로더는 `Catalog/CombatRuleCatalog`다. 파일 위치 기준은 [FileStructure](../FileStructure.md)다.
- 새 에셋은 없다. 결과 팝업·토스트는 기존 PopupGroup·ToastGroup 모양이다.

## 본인 결정·플레이 피드백

**규칙·범위 (2026-11-20)**

- Q1~Q7: 동시 전투 불능은 패배 우선. 사망 시 그 판 EXP 전부 회수(레벨 되돌림 포함)하되 회수는 4단계에서. Level·EXP는 Play 동안만. 처치 EXP·레벨 표는 기본안(KillExp 열, PlayerLevelData, 머쉬맘 120, 100·150·200·250, 최고 Lv5). 결과 팝업의 "다시 전투" 버튼. 패배 때 플레이어는 쓰러진 채 유지, 몬스터는 Home에서 stand. 결과 팝업 + 레벨업 토스트.
- Q10~Q16 "모두 기본값"(시작 문구 없음, 전투 id 서버 발급, HP 문자·바만 0 하한, 기존 복귀 점프, 버튼 하나 등). 스크린샷 상한 coder 4장·tester 5장. GameDesign 반영 "둘 다 반영".
- 2026-11-20 "Plan만 커밋", 2026-11-28 "회차 1 시작".

**회차 1 V11 (2026-11-28)**

- "모두 좋음": V11 1~5(승리 팝업·EXP 120·레벨업 토스트, 패배 팝업·자동 부활 없음·HP 0·머쉬맘 stand, 다시 전투와 Level·EXP 유지·세 번째 승리 Lv3, 결과 팝업 중 입력 차단, 팝업·토스트 모양과 버튼)를 수락했다.
- 쓰러진 모습은 엔진 기본 `DEAD` 모습 그대로 둔다. 결과 팝업 230px 위치를 유지한다(Plan 밖 표시 조정을 수락). 레벨업 토스트와 팝업 겹침은 괜찮다.
- 세밀한 UI 구조는 "나중에 (회차 1 종료)": 회차 2(HUD·테마 Q8), 4단계(Run 결과 화면), 7단계(전체 다듬기)에서 한다.
- 2026-11-28 미push 로컬 커밋의 로컬 경로 2줄 수정을 승인했다(98fc391 → ee9cb9e).

**이 문서에 없는 평가**: 사용자 평가는 위 답변에 있는 것만 적는다. 동시 전투 불능 프로브 시연(선택)과 최고 레벨(Lv5) 직접 도달은 사용자 확인 기록이 없다. 모바일·실기기 관찰은 없다.

## 반영 결과·확인 범위

AI / 2026-11-28 / map01·MapleTile / Maker PC server_main·client. coder 기본 검증 → 메인 `[code]` 98fc391 → 같은 버전 tester(독립 실행, FAIL 0) → reviewer WAITING(독립 실행, 제품 결함 0) → 사용자 V11 수락. 98fc391과 ee9cb9e는 WorkRecord 2줄만 다르고 제품 blob이 같다. 승패·정산·재시작 판정은 대부분 서버·클라이언트 프로브와 입력 수락 지점 호출이고, 실제 입력은 W 탭, 결과 팝업 중 키 8개·화면 버튼 4개, "다시 전투" 마우스 클릭으로 봤다. 상세는 [WorkRecord](../WorkRecords/BattleResultWorkRecord.md) 개발·QA·리뷰 기록, 기준은 [3단계 Plan "확인 기준"](../Plans/3_BattleResult.md#확인-기준)이다.

| 검증 ID | 결과 |
| --- | --- |
| V01 승리 1회 | PASS. 정산·결과 1회, granted 120(Lv1/0 → Lv2/20), 치명타 전 Level·EXP 불변, 팝업은 die 고정 뒤 |
| V02 패배 1회 | PASS(자연 사망). DEFEAT 1회·EXP 0 기록, 15초 뒤에도 자동 부활 없음, 머쉬맘 Home x에서 stand, 결과 표시 동안 공격 0 |
| V03 동시 전투 불능 | PASS(프로브, "HP ≤ 0" 분기). 사망 상태와 함께인 동시 불능은 NOT_RUN |
| V04 중단 | PASS(전투 중 Stop, 정지 팝업 중 Stop, 결과 팝업 중 Stop). 실제 맵 이탈은 NOT_RUN |
| V05 중복 지급 방지 | PASS. 같은 id 정산 2회·팝업 2회·클라이언트 정산 호출·잘못된 id·연속 다시 전투 요청 |
| V06 다시 전투 반복 | PASS(한 Play 9회). 매번 새 id·몬스터 1개·HP 100, 플레이어 BattlePos2·HP 100·부활, Level·EXP·기록 유지 |
| V07 Level 계산 | PASS(프로브). 정확히 필요량·이월·다단·Lv4→Lv5·Lv5 승리 granted 0 |
| V08 데이터 오류 | PASS. tester 2건(Level 빈틈, KillExp 빈 칸) + coder 3건(열 누락, `abc`, KillExp `1.5`). 모두 원 바이트 복원·해시 일치 |
| V09 HP 표시 하한 | PASS. 서버 HP -8에서 화면 `0 / 100` |
| V10 2단계 회귀 | PASS(일부, 봇 입력). 패링·그로기·×2.2 반격·저스트 슬로우·가드·특수·die 1회 정지·사망 우선 |
| V11a 빌드·로그 | PASS. 빌드 Error·Warn 0, 런타임 `LEA-`·`LWA-`·`attempt to` 0 |
| V11 사용자 직접 확인 | 사용자 / PC Maker / 2026-11-28 "모두 좋음"으로 1~5 수락 |

- **NOT_RUN**(통과로 세지 않음): 실제 맵 이탈 중 종료([CombatFoundation-F03](../Plans/CombatFoundation.md), 4단계), 모바일·실기기 터치, 재접속(세션 메모리라 범위 밖), 다중 접속, 사망 상태와 함께인 동시 불능, 화면의 예고 칸·이펙트 잔존과 슬로우·정지 중 이펙트, 레벨업 토스트 기본 지속 시간 화면(촬영은 12초로 늘려 함), 사람 손의 저스트·패링 타이밍(V10 봇 입력), `Global/DefaultPlayer.model` 줄 단위 diff(reviewer가 git blob 의미 비교로 `script.PlayerLevelComponent` 추가만 확인), 판 단위 EXP 회수·Run 결과 "다시 열기"(4단계).
- **추적**: 남은 위험 T02(restarting 고착)·T03(정지 팝업 중 결과 수신)·T04(전투 밖 사망 부활 경로)·T05(Play 직후 첫 W 무반응), 임시 경로 T01, 세밀한 UI 구조 T06은 [3단계 Plan 추적](../Plans/3_BattleResult.md#추적)에 있다.
- **과정 메모**: coder는 사망 모습 사전 확인에서 서 있는 흰 모습을 보고도 멈추지 않아 질문이 V11로 늦어졌다(reviewer 기록). 새 애니메이션은 연결하지 않았고, 사용자가 그 모습을 수락했다.
- 이 결과는 Run 흐름·영구 저장·다중 상대·다른 Body 모드를 입증하지 않는다.

## 역할

- 본인: Q1~Q16 결정(동시 불능 패배 우선, 사망 시 EXP 회수 시점, Level·EXP 수명·표 값, 다시 전투·패배 모습·결과 표시 방식), 스크린샷 상한, 회차 1 시작 지시, V11 직접 플레이·수락(DEAD 모습·팝업 230px·토스트 겹침 수락), 세밀한 UI 구조 시점 결정, 로컬 커밋 경로 수정 승인.
- AI: 계획·구현·Maker 자동 검증·독립 QA·독립 리뷰·문서 이관. 결과 팝업 230px 이동은 coder가 Plan 밖에서 제안한 표시 조정이며 사용자 수락으로 남았다.
- 엔진·외부 자료: 네이티브 플레이어 HP·사망·부활(`PlayerComponent`), 엔진 기본 `DEAD` 아바타 모습, 기존 PopupGroup·ToastGroup UI, MSW DataSet·동기화.
