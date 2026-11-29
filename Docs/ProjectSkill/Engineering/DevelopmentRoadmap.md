# Project StayCool — 개발 단계 로드맵

> 기준일: 2026-10-20(현황 갱신 2026-11-29, 단계 구조 갱신 2026-11-03). 상위 기획은 [GameDesign](GameDesign.md)이며, 이 문서는 개발 순서·단계별 목표·완료 기준을 정의한다. 문서 작성은 신규 기능 구현이나 검증 완료를 의미하지 않는다.

## 1. 개발 기준

- 기존 전투 프로토타입 안정화는 종결됐다. 기존 전투 기반을 유지하며 기획 기능을 순서대로 개발하며, 전면 리팩토링을 다시 시작하지 않는다.
- 첫 목표는 **몬스터 1종·기본 스킬 1개로 기획에 맞는 전투 한 방을 완성하는 것**이다. 이후 Run·성장·콘텐츠를 연결한다.
- 1인 전용이며 각 전투는 플레이어 1명과 현재 상대 몬스터 1개체의 1:1 대결이다. PC·모바일 가로 화면 공통이며 현재 MapleTile(`TileMapMode=0`) 기반을 유지한다.
- 입력 정책은 확정됐다. 먼저 수락한 한 동작만 실행하고, 다른 동작은 무시한다. 입력 예약·동작 취소를 추가하지 않는다. 동일 홀드는 출처별로 합산하고 마지막 해제 때 종료한다.
- 공격은 ↑/W·기존 공격 버튼으로만 실행한다. 저스트 회피·패링 성공은 자동 공격이 아니라 후속 공격의 피해 증가 기회를 제공한다. 별도 반격 버튼·동작은 만들지 않는다.
- 저스트 회피는 몬스터 슬로우, 패링은 그로기로 연결한다. 판정 수치는 DataSet에서 조절하고 이후 스킬·스탯 보정을 적용할 수 있게 한다.
- 단계 구조(2026-11-03 사용자 확정): 1~7단계는 기초 확립이다. 시스템을 구현하고, 시스템별 DataSet 표 구조(열)를 확정하고, 1번 마을(헤네시스)을 표준 견본으로 완성·검증한다. 8단계는 확정된 표 구조에 콘텐츠 행을 채우고, 9단계에서 출시를 검증한다.
- 확장 원칙(2026-11-03 사용자 확정): 마을은 지속적으로 출시할 수 있는 것을 목표로 한다. 마을 수에 상한이 없는 누적 구조이며, 마을 수·해금 조건·표 구성은 나중에 계속 추가할 수 있게 유지한다. "첫 출시 범위"는 최종 마을 수가 아니라 8단계를 몇 번 마을까지 채운 뒤 9단계로 갈지 정하는 컷라인이다. 첫 출시 뒤에도 8단계 제작 → 9단계 필수 확인을 반복해 마을을 이어 붙인다(§3의 9). 아래 세 방향은 이 요청을 구조로 옮긴 것이며 열 이름·조건 값은 미정이다.
  - 마을: 마을 목록·순서·해금 조건을 DataSet 행으로 둔다. 새 마을은 행 하나를 추가해 반영한다. 해금 조건도 유형을 늘릴 수 있는 형태(예: 조건 유형 열 + 값 열)로 둔다. 표 구조는 6단계 헤네시스 견본에서 마련하고, 조건 값은 [8단계 시작 전 결정 사항](#8-콘텐츠-데이터-제작)에서 정한다.
  - 표 구성: 1~6단계에서 확정한 표 구조(열)는 고정이 아니며 이후에도 열을 추가할 수 있다. 추가한 열은 기존 행이 깨지지 않게 기본값을 둔다(빈 칸이면 기본값으로 처리). 기존 열의 의미 변경·이름 변경·삭제는 기존 마을 영향과 함께 사용자 판단을 받는다.
  - 코드·저장 요건(2026-11-04 사용자 확정, 메인 제안에서 승격): 마을 수·목록을 코드에 하드코딩하지 않고, 마을 선택 화면은 마을이 N개로 늘어도 동작한다(6단계 완료 기준). DataStorage는 마을·Stage를 순번이나 개수가 아닌 고유 id 기준으로 기록해, 마을이나 열을 추가해도 기존 저장이 깨지지 않게 한다(5단계 완료 기준).
- 데이터 원칙: DataSet은 모든 플레이어가 함께 쓰는 정적 데이터다(예: 강화 비용·몬스터 능력치·드롭 확률). 플레이어별 성장 결과(예: 강화 단계·보유 메소)는 DataStorage에 두며 5단계에서 연결한다. 두 저장소를 "DB"라는 한 말로 섞지 않는다. 최종 능력치 = DataSet 기본값 + 강화 보정이다.
- 에셋 원칙(2026-11-03 사용자 확인): 몬스터 외 에셋(배경·맵, NPC, 장비·아이템 아이콘, UI 이미지, 이펙트·사운드 등)은 1~7단계에서 각 시스템을 만들 때 헤네시스 기준으로 MSW 리소스(msw-search)에서 찾는다. 8단계에서는 마을마다 같은 종류를 찾는다. 적합한 리소스가 없으면 사용자 제공 또는 msw-painter 직접 제작 중 무엇으로 할지 사용자에게 묻고, 임의로 대체하지 않는다.
- 에셋 목록: 임시·대체 에셋을 추적하는 목록을 둔다. 위치는 `Engineering/AssetList.md`를 제안한다(planner 제안, 2026-11-05 회차 C Plan에서 [잠정 작성](AssetList.md)). 첫 에셋 작업 회차([Plan §18](https://github.com/kkachi123/MapleWorldProject/blob/5efe005d4bd5bf45453e52f6ff692780b3b63135/Docs/ProjectSkill/Engineering/Plans/2_CombatCore.md) 머쉬맘 전환)에서 이 위치에 잠정으로 만들고, 최종 위치는 [8단계 시작 전 결정 사항](#8-콘텐츠-데이터-제작)에서 확정하며 필요하면 그때 옮긴다. 각 항목에 용도·현재 RUID·임시 여부·확정 조건을 적는다. 현재 머쉬맘이 쓰는 주황버섯 리소스처럼 이미 알려진 임시 에셋도 이 목록에 올린다.
- 프로토타입 자동 반격은 2단계에서 제거하고 수동 공격 보너스로 바꿨다. 2026-11-19 사용자 결정으로 2단계를 완료했다. 현재 결과는 [2단계 Feature](Features/2_CombatCore.md), 구현·독립 QA·리뷰 근거는 [CombatCore Plan](https://github.com/kkachi123/MapleWorldProject/blob/5efe005d4bd5bf45453e52f6ff692780b3b63135/Docs/ProjectSkill/Engineering/Plans/2_CombatCore.md), 남은 확인은 [2단계 후속 계획](Plans/CombatCore.md)이다. 1단계 이동·입력은 기존 AI 확인과 2026-10-20 사용자 V08 확인 완료 보고로 종료했다. 2026-11-29 사용자 판정으로 3단계(전투 한 방 완성)를 완료했다. 현재 결과는 [3단계 Feature](Features/3_BattleResult.md), 남은 추적은 [3단계 Plan](Plans/3_BattleResult.md#추적)이다.

## 2. 개발 순서

이전에 정한 1~6단계 순서를 유지하고, 승인된 전투 일시정지를 0단계 선행 작업으로 둔다. 2026-11-03 사용자 확정으로 7단계를 헤네시스 기준 기초 완성도 검증으로 좁히고, 8단계 콘텐츠 데이터 제작과 9단계 출시 검증을 추가했다. 기존 7단계의 출시 관련 완료 기준은 9단계로 옮겼다. UI는 각 기능과 함께 개발하며, 7·9단계에서 통합 완성도를 확인한다.

| 단계 | 목표·개발 범위 | 완료 기준 |
| --- | --- | --- |
| 0. 전투 일시정지 기반 | 팝업 승인·입력 차단, 서버 전투 시계·예약·AI·이동·판정 정지, 클라이언트 전투 연출 정지·재개. 팝업·토스트·오디오는 계속 동작 | 정지 중 피해·진행이 없고 닫으면 남은 공격만 재개한다. 홀드는 해제하고 회피는 중앙 복귀한다. 사망·이탈·종료가 재개보다 우선한다 |
| 1. 이동·입력 | 앞뒤 회피의 걷기 애니메이션·위치 보간, 홀드 해제 시 중앙 복귀, 키보드·UI 상태 동기화 | 이동 중 마지막 홀드 해제 시 현재 위치에서 복귀한다. 복귀 완료까지 다른 입력을 무시하며, 혼합 입력·팝업 중단에서도 위치와 표시가 일치한다 |
| 2. 전투 핵심 | 공격 예고·방향별 대응, 가드·저스트 회피·패링, 슬로우·그로기, 반격 가능 시간의 공격 피해 증가, 판정 수치 DataSet 연동 | 예고→대응→성공 피드백→직접 공격이 성립한다. 성공만으로 공격하지 않으며, 최종 HP·피해 숫자·피격 연출과 시간 경계가 일치한다 |
| 3. 전투 한 방 완성 — **완료(2026-11-29 사용자 판정)** | 전투 준비·시작·승패·종료, 처치 경험치 합산·전투 종료 정산, Level·EXP와 전투 피드백 | 승리·사망·정산이 한 번만 실행된다. 전투 중 경험치는 미반영이며 종료 후 갱신한다. 결과 표시를 다시 열어도 중복 지급하지 않는다. 결과는 [3단계 Feature](Features/3_BattleResult.md), 남은 추적은 [3단계 Plan](Plans/3_BattleResult.md#추적) |
| 4. 10 Stage Run | 방 카드 3장, 전투·보물·안식처, 고정 상점·보스, 암전 전환·결과 화면·재도전, 1인 진행 격리, 실패 시 그 판 경험치 회수(레벨 되돌림 포함, 2026-11-20 사용자 결정) | 정해진 10개 Stage가 연결되고 도중 사망·최종보스 처치로 실패·성공을 구분한다. 이전 방 예약이 남지 않으며 다른 플레이어가 진행에 관여하지 않는다 |
| 5. 성장·저장 | 영구/임시 재화·장비·아이템 분리, 대장간·스킬 강화·프로필, 액티브 1개·패시브 3개, 저장·불러오기. 강화 DataSet 표 구조(열) 확정: 장비 정의, 대장간 제작·강화 비용·성공 규칙·능력치 증가량, 스킬 강화·스킬 포인트. 검증에 필요한 헤네시스 견본 행. 플레이어별 성장 결과는 DataStorage에 저장 | 확정한 영구 성장과 메소가 재접속 후 유지되고 임시 요소는 Run 종료·사망 때 제거된다. 제작·강화·구매·정산의 중복 처리를 방지한다. 강화 표 구조가 확정돼 행 추가만으로 장비·강화 단계를 늘릴 수 있고, 최종 능력치가 DataSet 기본값 + 강화 보정(§3의 5)대로 적용된다. 저장은 마을·Stage를 고유 id 기준으로 기록한다(§1 확장 원칙) |
| 6. 콘텐츠 확장(1번 마을 견본) | 1번 마을(헤네시스)을 표준 견본으로 완성: 일반 몬스터 최소 2종·중간보스·최종보스, 드롭·NPC·난이도·마을 해금 연결. 몬스터·드롭·마을(목록·순서·해금 조건) DataSet 표 구조(열) 확정. 몬스터 동작 공통 유형 일반화 검토(§3의 6) | 첫 마을을 기획한 구성으로 반복 플레이할 수 있고, 데이터 변경이 모션·판정·보상에 일관되게 적용된다. 몬스터·드롭·마을 표 구조가 확정돼 다른 마을을 행 추가로 구성할 수 있다. 마을 수·목록이 코드에 없고 마을 선택 화면이 마을 행 수만큼 동작한다(§1 확장 원칙) |
| 7. 기초 완성도 검증 | 헤네시스 기준 PC·모바일 가로 화면, 연출·사운드·밸런스·성능, 저장 오류·반복 플레이 | 헤네시스 기준 실제 기기에서 성공·실패·재도전·재접속·저장을 확인하고 성능 기준값을 측정한다. 기초 필수 결함을 해소한다. 출시 판단은 하지 않는다. 미측정 성능·미실시 환경은 통과로 처리하지 않는다 |
| 8. 콘텐츠 데이터 제작 | 2번 마을부터 마을 단위로 몬스터·중간/최종보스·드롭과 강화 단계·수치표를 확정된 표 구조에 행으로 채운다. 마을마다 몬스터·보스 에셋을 MSW 리소스에서 찾아 사용자 선택을 받은 뒤 머쉬맘처럼 .model을 만들고, 배경·NPC·아이콘·이펙트·사운드 등 나머지 에셋도 찾는다. 마을별 테마·NPC·난이도·해금과 밸런스 확인 포함. 원칙적으로 코드 변경 없음, 필요한 새 동작 유형만 예외. 첫 출시 컷라인까지 반복하고, 출시 뒤에도 같은 방식으로 마을을 이어 붙인다(§1 확장 원칙) | 추가한 마을마다 기획한 구성으로 반복 플레이할 수 있고, 정한 해금 조건에서만 열리며 이전 마을보다 난이도가 높다. 새 동작 유형 외에는 코드 변경 없이 반영된다. 기존 마을의 전투·보상·해금·저장이 회귀하지 않는다. 밸런스는 실제 반복 플레이 결과로 확인하고 미측정은 통과로 처리하지 않는다. 출시 범위의 모든 에셋이 확정되고 에셋 목록의 임시 에셋이 0이다 |
| 9. 출시 검증 | 선행: 첫 출시 범위 콘텐츠 완성(컷라인까지 8단계 완료). 출시 대상 전체 콘텐츠 기준 PC·모바일 가로 화면, 연출·사운드·밸런스·성능, 저장 오류·배포 환경·장시간 반복 플레이 | 출시 대상 전체 콘텐츠로 실제 기기·배포 환경에서 성공·실패·재도전·재접속을 확인하고, 장시간 반복 플레이와 공개 전 필수 결함을 해소한다. 미측정 성능·미실시 환경은 통과로 처리하지 않는다. 출시 결정은 사용자가 한다 |

## 3. 단계별 선행 조건과 결정 시점

### 0 → 1: 정지·재개 계약을 먼저 고정

- 현재 맵의 전투 일시정지 구현·Maker 자동 검증은 [CombatPause 완료 기록](Features/0_CombatPause.md)에 정리했다. 사용자 승인으로 실제 맵 전환·PC/모바일 화면·음향은 [후속 검증 계획](Plans/CombatPause.md)에 남겼다. 이를 모든 환경의 검증 완료로 보지 않는다.
- 일시정지는 동작 취소가 아니다. 다음 단계의 보간 이동·슬로우·그로기도 같은 전투 시간과 종료 우선순위를 따라야 한다.
- 이 문서에서는 기존 계획의 검증 ID·세부 진행 상태를 복제하거나 완료로 변경하지 않는다.

### 1: 이동 수치와 복귀 표현

- 확정된 입력 정책을 다시 설계하지 않는다. 현재 보간 이동·중앙 복귀 속도와 걷기/대기 전환은 [MovementInput 완료 기록](Features/1_MovementInput.md)을 따른다. 사용자 V08 수락 당시 이동·복귀 속도는 각각 6이며 개별 기기·수치별 평가를 추정하지 않는다.
- 방 진입의 암전 중 `BattlePos2` 즉시 배치와 전투 중 보간 이동을 구분한다.

### 2: 전투 판정·데이터 계약

- 현재 상세 계획은 [CombatCore](https://github.com/kkachi123/MapleWorldProject/blob/5efe005d4bd5bf45453e52f6ff692780b3b63135/Docs/ProjectSkill/Engineering/Plans/2_CombatCore.md)다. 2026-10-20 사용자가 D01~D04를 결정했다. P01a 규칙 확정·문서 동기화는 완료했다. P01b~P06은 구현·coder 기본 검증·독립 QA·독립 리뷰·회차별 사용자 V11을 거쳐 2026-11-19 사용자 2단계 완료 결정으로 ✅다. 사용자는 모바일·다중 환경 시험을 하지 않기로 했으므로 V11 모바일·실기기 터치와 V12 실제 외부 환경은 NOT_RUN이며 통과로 세지 않는다. 결과는 [2단계 Feature](Features/2_CombatCore.md), 진행 근거는 Plan과 [WorkRecord](https://github.com/kkachi123/MapleWorldProject/blob/5efe005d4bd5bf45453e52f6ff692780b3b63135/Docs/ProjectSkill/Engineering/WorkRecords/CombatCoreWorkRecord.md), 남은 확인·부채는 [2단계 후속 계획](Plans/CombatCore.md)이다.
- 일반은 가드/방향 회피, 특수는 가드·패링 불가, 패링 속성은 유효 저스트/패링 성공과 실패 가드 경감을 구분한다. 저스트/패링 창 0.20초, 가드 잔여 피해 40%, 성공 피해 0을 확정했다.
- 2026-11-03 사용자 결정(V11-F06): 주황버섯은 2칸(뒤·앞 회피형)과 1칸(방향 무관 회피형) 공격만 쓰고, 3칸 가드형은 보스용으로 유지한다. 출현 비율은 패턴 DataSet 가중치로 정한다. 몬스터 수치 DataSet화(V11-F07)는 V11 종료 뒤 별도 승인 회차에서 다룬다.
- 2026-11-03 사용자 V11 결과 뒤 결정(V11-F10·F11·REV-F02): 주황버섯은 보라 2칸 좌·우, 보라 1칸 최근접, 특수 1칸 무작위 칸(비중 약 1/7)만 쓴다. 특수 가드 결과는 "가드 불가"로 표시하며 규칙은 유지한다. 몬스터 사망 시 die 모습을 2단계에서 고정한다. 그 뒤의 암전·다음 Stage 전환은 4단계에서 연결한다.
- 2026-11-03 사용자 V11 결과 뒤 확정(회차 A, [Plan §19](https://github.com/kkachi123/MapleWorldProject/blob/5efe005d4bd5bf45453e52f6ff692780b3b63135/Docs/ProjectSkill/Engineering/Plans/2_CombatCore.md), 2026-11-04 구현 지시): die는 한 번만 재생하고 끝 모습에서 멈춘다(V11-F12). 저스트 회피·패링은 입력 시작 위치가 2번 칸이고 공격 범위가 2번 칸을 포함할 때만 성공한다(V11-F13). 끝 칸 1칸 공격에는 저스트·패링 보상이 없다. 수치는 바꾸지 않는다.
- 2026-11-03 사용자 설명·결정: 현재 전투 상대는 1번 마을(헤네시스) Stage 10 최종보스 머쉬맘이다. 위 결정의 "주황버섯"은 머쉬맘을 뜻하며, 현재 구현은 주황버섯 리소스를 쓴다. 실제 머쉬맘 리소스 교체와 이름 변경은 [Plan §18](https://github.com/kkachi123/MapleWorldProject/blob/5efe005d4bd5bf45453e52f6ff692780b3b63135/Docs/ProjectSkill/Engineering/Plans/2_CombatCore.md)의 다음 회차 후보로, §17 회차와 분리한다.
- 모든 유효 저스트/패링 성공 후 2.0초 동안 다음 직접 공격 1회 전체 타격 ×2.2. 유효 시전 시작에 소비하고 빗나가도 소비한다. 슬로우 2.0초×0.5와 그로기 1.5초는 유일한 현재 대결 상대에게만 적용한다. 그로기는 패링 뒤 처음 위치로 복귀한 다음 시작한다(2026-11-02 사용자 변경). 상세 시간·소비·중단 경계는 원본 Plan을 따른다.
- 기존 현재 상대 참조의 단일 소유권을 사용하고 범용 몬스터 집합·다중 대상 전투 체계를 앞당겨 만들지 않는다.
- DataSet 기본값과 스킬·스탯 보정의 책임을 분리한다. 이후 성장을 연결할 경계만 마련하고 성장 시스템 전체를 앞당겨 구현하지 않는다.
- 2단계 회차 B([Plan §20](https://github.com/kkachi123/MapleWorldProject/blob/5efe005d4bd5bf45453e52f6ff692780b3b63135/Docs/ProjectSkill/Engineering/Plans/2_CombatCore.md), 2026-11-04 사용자 "기본안으로 시작"으로 구현 승인): 플레이어 기본 능력치(최대 HP·이동 속도·복귀 속도, 이동 속도 초기값 6)를 DataSet으로 옮기고(CombatCore-V11-F14), V11-F07 몬스터 수치(HP·공격력·공격 간격, 몬스터마다 고유 id 한 행, 빈 칸은 기본값)를 DataSet으로 옮긴다. 현재 값을 그대로 옮기며 수치는 바꾸지 않는다. 기본 공격 피해는 기존 AttackSkillData에 둔다. 몬스터 점프 시간·높이는 6단계, Pos2 경계·앵커 간격 이동은 이후로 미룬다. 이 표는 최종 능력치 = DataSet 기본값 + 강화 보정 중 기본값만 담으며, 5단계 강화 표와 6단계 몬스터 표 구조의 기반이 된다.
- 네이티브 공격·피격 파이프라인과 HP 단일 적용 경계는 유지한다. 새 전투 규칙에 필요한 변경만 수행한다.

### 3: 전투 결과·정산 경계

- 현재 상대 1개체를 전제로 방별 상대 종류·보스 배정, 플레이어/상대 동시 전투 불능의 우선순위와 사망 시 처치 경험치 지급 범위를 정한다. 이 승패·정산 구현은 2단계에 포함하지 않는다.
- 전투 종료 정산과 Run 결과를 구분한다. Run 결과에서는 이미 정산한 경험치를 다시 지급하지 않는다.
- Level·EXP·보상 데이터의 소유권과 정산 식별자를 정해 4~5단계가 같은 결과를 사용하게 한다. 영구 저장 전체는 5단계에서 연결한다.
- 2026-11-20 사용자 결정([3단계 Plan](Plans/3_BattleResult.md) Q1~Q7): 동시 전투 불능은 패배 우선(처치 불인정, EXP 0). 사망(실패) 시 그 판 경험치는 전부 회수(레벨 되돌림 포함)하되 구현은 4단계이고, 3단계는 사망한 전투의 EXP만 0이며 회수에 쓸 정산 기록(전투별 지급량·Level·EXP 전후)을 남긴다. Level·EXP는 Play 세션 서버 메모리(영구 저장은 5단계). 처치 EXP·레벨 표는 DataSet. 패배 시 플레이어는 쓰러진 채 유지하고 결과 팝업의 "다시 전투"(4단계 방 흐름이 대체할 임시 경로)로 반복한다.

### 4: 최소 Run을 끝까지 연결

- Stage는 `탐험×3 → 상점 → 중간보스 → 탐험×3 → 상점 → 최종보스`다. 탐험 카드 후보는 전투·보물·안식처이며, 같은 종류는 카드 3장 안에서 최대 2장까지다.
- `암전 → 방 준비·중앙 배치 → 화면 밝힘 → 방 UI` 순서와 중복 선택·입장 차단을 연결한다.
- 전투 공간 참조와 1인 Run 격리 방식을 상세 계획에서 결정한다. 1인 게임이라는 이유로 서버 월드에 접속자가 항상 한 명이라고 가정하지 않는다.
- 실패(도중 사망) 시 그 판에서 얻은 경험치를 전부 회수하고 레벨을 되돌린다(2026-11-20 사용자 결정). 3단계 정산 기록의 판 첫 정산 전 Level·EXP로 되돌리는 방식을 기본안으로 4단계 상세 계획에서 정한다. 3단계 임시 "다시 전투" 경로(BattleResult-T01)를 방 흐름으로 대체한다.
- 대표 콘텐츠와 최소 보상·구매·회복 흐름으로 한 판을 먼저 완성한다. 전체 상품·장비·강화·영구 저장과 연동하는 작업은 5단계, 종류·수량 확대는 6단계(헤네시스 견본)와 8단계(2번 마을부터 데이터 행)가 담당한다.

### 5: 유지·소멸 규칙을 저장에 반영

- 일반 드롭·제작 장비의 유지 범위, 실패 보상, 제작·강화 비용·성공 규칙, 스킬 포인트 지급, 전투 중 장비·스킬 교체 허용 여부를 확정한다.
- 4단계의 최소 정산·구매 흐름을 실제 재화·소유권·장비 효과와 연결한다. 임시 데이터가 영구 저장에 섞이지 않게 한다.
- 저장 실패·재접속·중복 요청을 포함해 확인한다. 상점·인벤토리·저장 등 표준 시스템은 구현 전에 MSWPackages 적용 가능성을 검토한다.
- 플레이어 강화 데이터(2026-11-03 사용자 요청)는 §1 데이터 원칙대로 나눈다. DataSet(정적 정의): 장비 정의, 대장간 제작 재료·메소, 강화(스타포스·잠재능력) 비용·성공 규칙·단계별 능력치 증가량, 스킬 강화 효과·필요 스킬 포인트, 레벨별 스킬 포인트 지급. DataStorage(플레이어별 결과): 보유 메소, 보유 장비와 강화 단계, 스킬 레벨, 보유·사용 스킬 포인트, 장착·스킬 슬롯 설정. 한 판 한정 강화는 Run 메모리에만 두고 저장하지 않는다.
- 5단계는 강화 표 구조(열)를 확정하고 헤네시스 검증에 필요한 견본 행만 넣는다. 전체 강화 단계·수치 행은 8단계에서 채운다.
- 합산 경계: 최종 능력치 = 2단계 회차 B의 DataSet 기본값 + 강화 보정이다. 강화 보정은 영구 보정(DataSet 정의를 DataStorage 보유 상태로 조회)과 한 판 한정 보정을 합한 것이다. 기본값 표에는 성장 결과를 쓰지 않는다. DataStorage에는 증가량 자체를 복사하지 않고 보유 상태만 둔다(planner 제안, 5단계 계획에서 확인). 합산은 서버에서 하고 기존 HP 단일 적용·판정 경계를 유지한다.
- 5단계 상세 계획에서 정할 미결정: 표 구성과 열, 견본 수치, 보정 결합 방식(더하기/곱하기·적용 순서·상한), 보정 대상 수치 범위(판정 창·피해 배율 포함 여부), 강화 실패 처리, 저장 키 구성(마을·Stage는 고유 id 기준, §1 확장 원칙).

### 6: 1번 마을 견본과 몬스터·드롭 표 구조

- 일반 몬스터 최소 2종은 마을의 콘텐츠 종류 수다. 각 전투의 현재 상대는 1개체로 고정한다. 보스 선정·드롭 목록과 확률·이벤트 수치를 정한다. 해금은 표 구조와 연결만 마련하고, 조건 값은 8단계 시작 전 결정 사항이다.
- 1번 마을(헤네시스) 최종보스는 머쉬맘으로 정했다(2026-11-03). 일반 몬스터 주황버섯·초록버섯과 중간보스는 이 단계에서 추가하며, 추가할 때 planner 질문 절차로 공격 구성을 확인한다. 아래 "주황버섯 점프"는 현재 상대(머쉬맘)의 점프를 뜻한다.
- 주황버섯 MonsterData·MonsterStatData·패턴 행은 6단계 일반 몬스터 추가 때(2026-11-06 사용자). 모델(키 orangemushroom)은 2단계 회차 C·C2에서 1배 정리·영어 이름 정리만 한다.
- 헤네시스를 8단계의 표준 견본으로 완성한다. 몬스터·드롭과 마을(목록·순서·해금 조건) DataSet 표 구조(열)를 이 단계에서 확정해, 다른 마을은 행 추가로 구성할 수 있게 한다(§1 확장 원칙).
- 몬스터 동작 일반화 검토: 몬스터 동작을 공통 유형(예: 점프형·돌진형·원거리형, 예시이며 확정 아님)으로 일반화하고, DataSet에서 유형을 선택하며 새 유형만 코드를 추가하는 방식을 검토한다. 주황버섯 점프의 시간/속도 정책과 접근·복귀·높이 데이터화 범위는 [MonsterCombat 검토 계획](Plans/MonsterCombat.md)에 따라 이 검토 안에서 결정한다. 지금 속도를 변경하지 않는다.
- 기존 주황버섯 설정·진단 주의사항은 [몬스터 검토 계획](Plans/MonsterCombat.md)에 통합했다. 속도 조절만으로 공격 예고·판정 가독성까지 완료했다고 판단하지 않는다.

### 7: 기초 완성도 검증

- 헤네시스 견본 하나로 1~6단계 기초가 실제 기기·저장·반복 플레이에서 성립하는지 확인하고, 9단계 비교용 성능 기준값을 남긴다.
- 출시 여부는 판단하지 않는다. 배포 환경·장시간 반복 플레이·공개 전 필수 결함 해소는 9단계 완료 기준이다.

### 8: 콘텐츠 데이터 제작

- 선행 조건: 7단계 기초 검증, 5·6단계에서 확정한 강화·몬스터·드롭·마을 표 구조, 아래 결정 사항.
- 8단계 시작 전 결정 사항(모두 사용자 결정 미정, 2026-11-03 사용자 지시로 이곳에 모음, [GameDesign §8](GameDesign.md#8-추가-확정할-규칙)과 연결). 결정 전에는 임의로 정하지 않는다.
  1. 첫 출시에 포함할 마을 수: 첫 출시 컷라인이다. 8단계를 몇 번 마을까지 채운 뒤 9단계로 갈지만 정하며, 마을을 계속 추가하는 구조를 막는 결정이 아니다(§1 확장 원칙).
  2. 마을 해금 조건 값: 6단계에서 마련한 해금 표 구조에 넣을 실제 조건 유형·값.
  3. 에셋 목록(AssetList.md) 위치: 첫 에셋 작업 회차가 제안 위치에 잠정으로 만든 목록의 최종 위치(§1 에셋 목록). 바뀌면 그때 옮긴다.
- 2번 마을부터 마을 하나를 작업 단위로 상세 계획을 하나씩 작성한다. 2번 마을 이후의 이름·테마·몬스터 구성은 그 계획에서 정하며 지금 확정하지 않는다.
- 확정된 표 구조에 행을 채우는 것이 원칙이며 코드를 바꾸지 않는다. 6단계 공통 유형으로 표현할 수 없는 새 동작 유형만 예외로 코드를 추가하고, 그 범위를 마을 계획에 따로 적는다. 표에 열을 추가하는 것은 허용하며(기본값 원칙은 §1 확장 원칙), 추가 범위를 그 마을 계획에 적는다. 기존 열의 의미 변경·이름 변경·삭제는 기존 마을 영향과 함께 사용자 판단을 받는다.
- 몬스터·보스를 추가할 때마다 planner 질문 절차(난이도 위치, 공격 동작과 기존 애니메이션 선택, 공격별 속성·대응 유형·범위 칸 수·출현 비중)를 마을마다 적용하고 사용자 확인을 받는다. 기존 패턴 표를 복사하지 않는다.
- 몬스터·보스 에셋 절차(2026-11-03 사용자 확인): 마을마다 MSW 리소스(msw-search)에서 후보를 찾고, 후보와 사용 가능한 애니메이션 목록을 사용자에게 보여 선택받는다. 선택 뒤 머쉬맘처럼 ModelBuilder로 .model을 만들고 DataSet 행을 채운다. 절차 견본은 [Plan §18](https://github.com/kkachi123/MapleWorldProject/blob/5efe005d4bd5bf45453e52f6ff692780b3b63135/Docs/ProjectSkill/Engineering/Plans/2_CombatCore.md)(머쉬맘 리소스 교체·이름 변경)이다.
- 몬스터 외 에셋(배경·맵, NPC, 장비·아이템 아이콘, UI 이미지, 이펙트·사운드 등)도 마을마다 찾는다. 적합한 리소스가 없으면 사용자 제공 또는 msw-painter 직접 제작을 사용자에게 묻는다. 사용한 에셋은 에셋 목록에 기록하고, 임시·대체 에셋은 확정 전까지 목록에 남긴다.
- 강화 단계·수치 행도 이 단계에서 채운다. 플레이어별 결과의 DataStorage 구조는 5단계 것을 그대로 쓴다.
- 1:1 현재 상대 고정과 단일 소유권을 유지한다. 마을 수가 늘어도 범용 다중 대상 전투 체계를 만들지 않는다.

### 9: 출시 검증과 첫 출시 범위

- 선행 조건: 첫 출시 범위 콘텐츠 완성(컷라인까지 8단계 완료). 출시 범위의 에셋이 모두 확정되고 임시 에셋이 0이어야 한다. 9단계 전에 게임은 완성돼 있어야 한다(2026-11-03 사용자 확인). 이 "완성"은 첫 출시 컷라인까지의 마을 콘텐츠 완성을 뜻하며 마을 추가가 끝났다는 뜻이 아니다(§1 확장 원칙).
- 기존 7단계의 출시 관련 완료 기준(실제 기기·배포 환경·장시간 반복 플레이·공개 전 필수 결함)을 출시 대상 전체 콘텐츠에 적용한다.
- 첫 출시에 포함할 마을 수(컷라인)는 [8단계 시작 전 결정 사항](#8-콘텐츠-데이터-제작)이다.
- 출시 뒤에 추가하는 마을은 8단계로 만들고, 공개 전에 9단계 필수 확인을 변경 범위에 다시 적용한다. 이 반복이 마을을 지속적으로 출시하는 방식이다(§1 확장 원칙).

## 4. 기존 후속 검증의 실행 시점

상세 항목·상태는 [CombatFoundation 후속 검증 계획](Plans/CombatFoundation.md)에서만 관리한다. 아래는 개발 단계와의 연결이며 신규 검증 결과가 아니다.

| 기존 추적 ID | 연결할 작업 |
| --- | --- |
| CombatFoundation-F01 | 다음 사용자 Maker 재시작·Refresh 시 중복 경고 재발 확인 |
| CombatFoundation-F02 | 9단계 배포 환경의 개발 도구 차단 확인 |
| CombatFoundation-F03 | 4단계 실제 방·맵 전환 흐름 마련 후 수명·참조 재연결 확인 |
| CombatFoundation-F04 | 각 단계 UI 확인, 7단계 헤네시스 기준 실제 PC·모바일 통합 검증, 9단계 전체 콘텐츠 기준 재검증 |
| CombatFoundation-F05 | 성능 변경 작업 전 기준값 확보, 7단계 헤네시스 기준 동일 조건 비교, 9단계 전체 콘텐츠 기준 재비교 |
| CombatFoundation-F06 | 1단계 입력 전환 실패 조건·복구 경로 확인 |
| CombatFoundation-F07 | 2단계 최종 피해·표시 일치 확인(2026-11-19 완료: AI 수치 일치 PASS(QA2·QA3)와 사용자 "기존 수락으로 닫기"(회차 C V11 8번·D·E PC 수락). PC Maker 기준이며 모바일·실기기는 CombatCore-V11 NOT_RUN으로 추적), 콘텐츠 확장(6·8단계) 시 관련 방어 정책 회귀 |

CombatPause의 미검증 항목은 해당 계획에 유지한다. 실제 맵 전환·기기·배포 조건이 없다는 이유로 임의 종결하거나 추적 없이 뒤 단계로 옮기지 않는다.

## 5. 문서 운영과 단계 전환

팀의 역할·승인·공유 파일/Maker 사용·인계는 [ChatRoles 팀 운영 규칙](../ChatRoles/README.md)을 따른다. 현재 단계와 미완료 추적은 Engineering 문서에서 관리한다.

- 이 로드맵은 전체 순서·의존성·완료 기준의 상위 문서로 유지한다. [GameDesign](GameDesign.md)의 상세 기획이나 요소별 진행·검증 결과를 복제하지 않는다.
- 요소 개발 전에는 [Plans 지침](Plans/README.md)에 따라 계획을 하나씩 작성한다. 단계별 계획 파일명은 `{단계번호}_{FeatureKey}.md`로 작성한다. 미래 단계의 상세 설계·수치·파일명을 지금 모두 확정하지 않는다.
- 제작 중 상태·다음 할 일은 계획, AI 상세 실행·실패·검증은 Engineering/WorkRecords/{FeatureKey}WorkRecord.md에 임시 기록한다. 제작·필수 확인 후 [Features 지침](Features/README.md)에 따라 현재 기능·본인 결정/직접 평가·짧은 결과·역할을 정리한다. 필요한 정보·링크 정리 후 완료 계획·작업 기록을 삭제한다. 미완료 기록은 유지한다.
- 수정·리팩토링 단기 계획은 `Engineering/{TaskName}Plan.md`에 두고 완료 후 정리한다. 이 로드맵은 단기 실행 계획이 아니므로 개별 작업 종료 때 삭제하지 않는다.
- 단계 전환은 필수 완료 기준과 남은 확인을 검토한 뒤 결정한다. 미검증 범위를 넘겨 진행하려면 사용자 승인과 추적 위치를 남긴다. 문서 생성·소스 존재만으로 기능을 완료 처리하지 않는다.

**다음 재개 지점 (2026-11-29, 3단계 완료, 4단계 시작은 사용자 지시 대기):** 2026-11-29 사용자가 3단계(전투 한 방 완성, FeatureKey BattleResult)를 완료로 판정했다. 결과는 [3단계 Feature](Features/3_BattleResult.md), 남은 추적 BattleResult-T01~T09와 NOT_RUN은 [3단계 Plan](Plans/3_BattleResult.md#추적)에 그대로 남고, 4단계로 넘길 것은 Plan "4단계로 넘기는 것"이다. 사용자 결정 "삭제·고정 링크"로 WorkRecord와 run을 삭제했고, 원문은 기준 커밋 44f53e6의 [BattleResultWorkRecord](https://github.com/kkachi123/MapleWorldProject/blob/44f53e61ed80bf0515b3154982c3dca607dab750/Docs/ProjectSkill/Engineering/WorkRecords/BattleResultWorkRecord.md)·[run](https://github.com/kkachi123/MapleWorldProject/blob/44f53e61ed80bf0515b3154982c3dca607dab750/.pipeline/20261120-stage3-battle-result/run.md)이다. **4단계(10 Stage Run)는 사용자 시작 지시 대기**이며, 지시가 오면 planner가 4단계 Plan(`Plans/4_{FeatureKey}.md`)을 먼저 쓴다. 현재 AI 담당 작업은 없다.

**이전 재개 지점 (2026-11-29, 3단계 회차 2 종료, 3단계 완료 판정 사용자 결정 대기):** 회차 2(Level·EXP HUD·레벨업 연출과 수정 2-2·2-3·2-3a·2-3b: EXP 노랑, Lv 라벨 3배, 플레이어 HP 왼쪽 아래, 몬스터 HP 위 가운데·이름·정사각형 초상)를 READY(사용자 V11(2-3b) "모두 괜찮음")로 닫았다. `[code]` 3dd0cb6 → 487b5e7 → a592baf → fff90a2 → 778871c(로컬), 차수마다 같은 버전 tester PASS(결함 0)·reviewer WAITING(결함 0)·사용자 V11 수락이다. 이로써 [3단계 Plan](Plans/3_BattleResult.md) 요구 R01~R13·R08a·R15가 모두 완료됐고(R14 미사용), 위 단계 표 3번 완료 기준(승리·사망·정산 한 번만, 전투 중 EXP 미반영·종료 후 갱신, 결과를 다시 열어도 중복 지급 없음)은 회차 1 V01·V02·V05·V07과 회차 2 V12~V17로 확인했다. 결과·NOT_RUN은 [3단계 Feature](Features/3_BattleResult.md), 남은 위험·미룬 결정은 Plan 추적 BattleResult-T01~T09, 4단계로 넘길 것은 Plan "4단계로 넘기는 것"이다. GameDesign §7.4에 HP 막대 위치·적 초상을 반영했다. 3단계 완료 판정과 WorkRecord·run 정리는 사용자 결정 대기였다(같은 날 완료·삭제로 결정, 위 재개 지점).

**이전 재개 지점 (2026-11-28, 3단계 회차 2-2 V11 수락·수정 회차 2-3 사용자 선택 대기):** 수정 회차 2-2(EXP 막대 노랑, Lv 라벨 그림 + 외곽선 숫자, 플레이어 HP 왼쪽 아래, 몬스터 HP 위 가운데 보스형·이름)는 `[code]` 487b5e7(로컬) → tester V18~V21 PASS → reviewer WAITING(결함 0) → 사용자 V11(2-2) 1~5 수락까지 왔다. 사용자가 함께 요청한 2가지(Lv 라벨 그림 더 크게, 위쪽 HP 막대에 작은 정사각형 몬스터 초상)를 [3단계 Plan](Plans/3_BattleResult.md) "회차 2-3 범위"(R10 보완 ③, R15 보완 ③④, V22~V25)로 정리했고, Q25~Q28과 스크린샷 상한이 사용자 선택 대기다. **2-3 구현 승인 아님.** 회차 2는 2-3이 끝난 뒤 함께 닫는다. GameDesign §7.4 전투 화면 초안에 HP 막대 위치를 반영했다(Q24 (가)). 몬스터 이름 출처 위험은 Plan 추적 BattleResult-T08에 넣었다.

**이전 재개 지점 (2026-11-28, 3단계 회차 2 V11 수락·HUD 배치 수정 회차 2-2 사용자 선택 대기):** 회차 2(R10 Level·EXP HUD, R11 레벨업 연출)는 `[code]` 3dd0cb6(로컬) → tester V12~V17 PASS → reviewer WAITING(결함 0) → 사용자 V11 1~5 수락까지 왔다. 사용자가 함께 요청한 HUD 배치 변경 4가지(EXP 막대 노랑, 플레이어 HP 왼쪽 아래, 몬스터 HP 위 가운데 보스형, Lv 글자 잘 보이게)를 [3단계 Plan](Plans/3_BattleResult.md) "회차 2-2 범위"(R10 보완, 새 R15, V18~V21)로 정리했고, Q19~Q24와 스크린샷 상한이 사용자 선택 대기였다(같은 날 모두 (가)로 확정, 2-2 구현). 동기화 가드 엣지는 Plan 추적 BattleResult-T07에 넣었다.

**이전 재개 지점 (2026-11-28, 3단계 회차 2 범위 확인·Q8·Q9 사용자 선택 대기):** 2026-11-28 사용자 "회차 2 시작" 뒤 planner가 [3단계 Plan](Plans/3_BattleResult.md) "회차 2 범위"에 요구(R10 Level·EXP HUD, R11 레벨업 연출)·제외·T06 중 HUD 구조 기준·Q8(막대 테마 후보)·Q9(레벨업 이펙트·소리 후보)·새 질문 Q17(HUD·연출 시점)·Q18(숫자 모양)·확인 기준 V12~V17·스크린샷 상한 제안을 썼다. **구현 승인 아님.** 사용자가 Q8·Q9·Q17·Q18과 스크린샷 상한을 고르면 회차 2 coder를 시작한다. 3단계 완료는 회차 2 뒤 사용자가 결정한다.

**이전 재개 지점 (2026-11-28, 3단계 회차 1 종료, 회차 2 시작 지시와 Q8·Q9 답 대기):** [3단계 Plan](Plans/3_BattleResult.md) 회차 1(R01~R09·R08a·R11·R12·R13: 전투 수명·승패·1회 정산·정산 기록·결과 팝업과 레벨업 토스트·다시 전투·HP 0 하한)을 끝냈다. 근거 흐름은 coder → `[code]` 98fc391(사용자 승인으로 문서 경로 2줄만 고쳐 ee9cb9e, 제품 동일) → 같은 버전 tester(FAIL 0) → reviewer WAITING(결함 0) → 사용자 V11 "모두 좋음"이며 READY(사용자 V11 수락)로 닫았다. 사용자는 엔진 기본 DEAD 모습, 결과 팝업 위로 230px(Plan 밖 조정), 토스트 겹침을 수락했고, 세밀한 UI 구조는 회차 2(HUD·테마 Q8)·4단계(Run 결과 화면)·7단계(전체 다듬기)로 미뤘다. 결과는 [3단계 Feature](Features/3_BattleResult.md), 남은 위험·임시 경로는 Plan 추적 BattleResult-T01~T06이다. 규칙·수치 변경이 없어 GameDesign은 고치지 않았다.
- 다음: 회차 2. 시작 지시는 2026-11-28 충족했고, 현재 상태는 위 "다음 재개 지점"이다.
- 남은 일: 없음(회차 종료 커밋 `[BattleResult][review]` 49d80cd push 완료). WorkRecord·run은 회차 2가 남아 유지한다.

**이전 재개 지점 (2026-11-20, 3단계 Plan Q1~Q16·스크린샷 상한 확정, 구현 지시 대기):** 사용자 "3단계 진행하자"(2026-11-20)로 3단계를 시작했다. [3단계 Plan](Plans/3_BattleResult.md)(FeatureKey BattleResult)은 2026-11-20 사용자 답으로 Q1~Q16(Q10~Q16 모두 (가))과 스크린샷 상한(coder 4장·회차 1 tester 5장)을 확정했다. 사용자 "Plan만 커밋"으로 **구현 승인 아님.** 회차 1 coder 시작 조건 중 남은 것은 사용자 구현 지시뿐이며, 지시가 오면 회차 1 coder(Plan "회차 1 coder 절차")를 시작한다. 회차 2(Level·EXP HUD·레벨업 연출)는 Q8·Q9 답 뒤다. CombatCore-FU-18·22·27·28의 분류는 그 Plan의 "이전 단계 후속 항목 분류" 절이다.

**이전 재개 지점 (2026-11-20, 2단계 후속 회차 2 종료 뒤):** 2026-11-19 사용자 지시로 3단계보다 먼저 한 2단계 후속 처리가 모두 끝났다. 후속 회차 2(FU-17 쓰기 전용 필드 삭제·FU-19 가드 상태 기록 순서·FU-12 이펙트 정지·슬로우 추종 (가))는 d8c61db와 O-1 수정 eaeb032이며, 같은 버전 tester(FAIL 0)·reviewer(READY)·사용자 V11 수락(자연 플레이 + FU-12 프로브 시연 "모두 괜찮음")을 거쳤다. 결과는 [2단계 Feature](Features/2_CombatCore.md), 남은 (B)·(C)·(D) 추적(FU-16·FU-27·FU-28·FU-29·FU-30 등)과 회차 2 남은 미실시는 [2단계 후속 계획](Plans/CombatCore.md)이다. 규칙·수치 변경이 없어 GameDesign은 고치지 않았다.
- 남은 일: 없음(완료). 회차 종료 커밋 a9863ca(`[CombatCore][review]`)를 push했고, planner 마감 B(사용자 결정 "링크 정리 후 삭제")로 WorkRecord·run 링크를 기준 커밋 a9863ca 고정 링크로 바꾼 뒤 둘을 삭제했다. 메인 `[CombatCore][plan]` 커밋·push로 마무리한다.
- 다음: 3단계(전투 한 방 완성). 2026-11-20 사용자 시작 지시로 [3단계 Plan](Plans/3_BattleResult.md)을 썼고, 현재 상태는 위 "다음 재개 지점"이다.
- 3단계 Plan을 쓸 때 CombatCore-FU-18(스크린샷 허용 범위)·FU-22(플레이어 HP 음수 표시 후보)·FU-27(팝업·토스트 호출 경로, 팝업 정지 중 이펙트 화면 포함)·FU-28(전투 중단 뒤 몬스터 표시 정리)을 함께 검토한다.

**이전 재개 지점 (2026-11-20, 2단계 후속 회차 1 종료 뒤):** 후속 회차 1은 끝났다. 기존 파일 22개 이동(FU-24)·필수 열 누락 경고 줄 실행(FU-03)·원장 castleenemy 문구 정리(FU-23)는 c6422cd, 머쉬맘 2·3칸 점프 초반 끊김 결함(FU-26)은 사용자 승인 방안 1-A(도약 구간 jump 자세·높이 0.8 포물선)로 a18b251이다. 둘 다 같은 버전 tester(FAIL 0)·reviewer(결함 0)·사용자 V11 수락을 거쳤다. 결과는 [2단계 Feature](Features/2_CombatCore.md), 상세·남은 추적(FU-16·FU-28·FU-29 등)은 [2단계 후속 계획](Plans/CombatCore.md)이다.
- 남은 일: 메인의 회차 종료 커밋(`[CombatCore][review]`)·push. 사용자가 승인한 버전 지문 개선은 메인이 `[ops]`로 따로 반영한다.
- 다음: 후속 회차 2(FU-17·FU-19·FU-12 (가), 플레이어 공격·가드 코드 정리와 이펙트 정지·슬로우 추종). 시작 조건은 [후속 계획 회차 2 절](Plans/CombatCore.md#후속-회차-2--플레이어-공격가드-코드-정리--fu-12-이펙트-정지슬로우-추종가-방식)이다. 3단계는 후속 처리(FU-04~22 부채 포함)가 끝난 뒤 사용자 시작 지시로 시작한다.
- 3단계 Plan을 쓸 때 CombatCore-FU-18(스크린샷 허용 범위)·FU-22(플레이어 HP 음수 표시 후보)·FU-27(팝업·토스트 호출 경로)·FU-28(전투 중단 뒤 몬스터 표시 정리)을 함께 검토한다.

**이전 재개 지점 (2026-11-19, 2단계 완료 결정·CF-F07 닫기 뒤):** 사용자가 "모바일연결이나 멀티환경 테스트는 하지는 않음. 그래도 2단계 완료는 해도 될것 같음."으로 2단계(CombatCore)를 완료했다. 결과는 [2단계 Feature](Features/2_CombatCore.md)로 이관했다. **3단계(전투 한 방 완성)는 사용자 시작 지시 대기**이며, 시작 지시가 오면 planner가 3단계 Plan(`Plans/3_{FeatureKey}.md`)을 먼저 쓴다. 현재 AI 담당 작업은 없다.
- 3단계 전에 2단계 후속 처리(사용자 지시 2026-11-19): FU-23 원장 문구·FU-24 DataSet 6종 이관·FU-04~22 부채를 먼저 처리한 뒤 3단계를 진행한다. 분류·회차·사용자 질문과 답은 [2단계 후속 계획 "후속 처리 계획(2026-11-19)"](Plans/CombatCore.md#후속-처리-계획2026-11-19)이다. 2026-11-19 사용자 답으로 후속 회차 1(기존 파일 이동·FU-03·FU-23)이 구현 승인됐고, 후속 회차 2(FU-17·19·FU-12 (가))는 회차 1 뒤 시작한다.
- 남은 확인·부채·사용자 결정: [2단계 후속 계획](Plans/CombatCore.md). 내용은 V11 모바일·실기기 터치와 V12 실제 외부 환경(NOT_RUN, 사용자가 하지 않기로 함), 원장 castleenemy 문구 정리 시점, 기존 DataSet 6종 이동 회차, 부채 처리 시점이다. 3단계 Plan을 쓸 때 CombatCore-FU-18(스크린샷 허용 범위 명시)과 FU-22(플레이어 HP 음수 표시 후보)를 함께 검토한다.
- CombatFoundation-F07은 2026-11-19 사용자 "기존 수락으로 닫기"로 완료했다(PC Maker 기준, 모바일·실기기는 CombatCore-V11 NOT_RUN). 그래서 2단계 Plan·WorkRecord·run을 남길 사용자 확인은 없다. 삭제 여부는 2026-11-19 사용자가 "링크 정리 후 삭제"로 정했다.
- 2단계 Plan·WorkRecord·run 정리 완료(2026-11-19): 링크를 기준 커밋 5efe005로 바꾸고 삭제했다. 원문은 [2단계 Plan](https://github.com/kkachi123/MapleWorldProject/blob/5efe005d4bd5bf45453e52f6ff692780b3b63135/Docs/ProjectSkill/Engineering/Plans/2_CombatCore.md)·[CombatCore WorkRecord](https://github.com/kkachi123/MapleWorldProject/blob/5efe005d4bd5bf45453e52f6ff692780b3b63135/Docs/ProjectSkill/Engineering/WorkRecords/CombatCoreWorkRecord.md)·[run](https://github.com/kkachi123/MapleWorldProject/blob/5efe005d4bd5bf45453e52f6ff692780b3b63135/.pipeline/20261020-combat-core/run.md)에서 볼 수 있다.

**이전 재개 지점 (2026-11-19, 회차 E 사용자 V11 수락 뒤):** 회차 E([Plan §24](https://github.com/kkachi123/MapleWorldProject/blob/5efe005d4bd5bf45453e52f6ff692780b3b63135/Docs/ProjectSkill/Engineering/Plans/2_CombatCore.md), CombatCore-UX-01·UX-02)는 사용자 V11 수락으로 완료했다("다른 건 다 좋음", Maker 26.11에서 확인, 바꿀 점 없음). 전투 조작 버튼 4개는 메이플 테마(simplefantasy) 원형 배경과 칼·화살표 아이콘을 쓰고, 가드 모션은 alert이며, 가드 시작 때 로얄 가드 이펙트·효과음을 한 번씩 낸다(데이터 PlayerActionFxData). 근거 흐름은 coder 3e29a35 → QA15 → 리뷰 WAITING(a81afcf) → 사용자 V11이다. 회차 종료 커밋은 메인이 만든다. 현재 AI 담당 작업은 없고, 다음 회차는 정해지지 않았다.
- 사용자 결정 대기: 2단계 완료 판정(P01b~P06 🟡)과 3단계 시작, V12 실제 외부 환경과 CombatFoundation-F07 실제 연출 평가, Features 이관 시점, 원장 castleenemy 문구 정리 시점, 기존 DataSet 6종 폴더 이동 회차([파일 구조 기준](FileStructure.md) §5), Plan §22.13 부채와 §24.12 남은 과제를 다룰 시점. 목록은 Plan §24.9 아래 "사용자 결정 대기"다.

범위 밖 남은 사항: 회차 E NOT_RUN(모바일·실기기 터치, 정상 0.20초 창 사람 손 JUST, 열 누락 경고 줄 직접 실행, PASS로 세지 않음)과 회차 D NOT_RUN(Plan §22.14). 일시정지 중 [ops] d0d095b(CoreVersion 26.11.0.0 등)는 회차 밖이다. P01b~P06 🟡 유지. 2단계 완료와 3단계 시작은 사용자가 결정하며 이 갱신이 승인하지 않는다.

**이전 재개 지점 (2026-11-16, 회차 D·D2 사용자 V11 수락 뒤):** 회차 D([Plan §22](https://github.com/kkachi123/MapleWorldProject/blob/5efe005d4bd5bf45453e52f6ff692780b3b63135/Docs/ProjectSkill/Engineering/Plans/2_CombatCore.md), CombatCore-MM-07~11)와 V11 후속 D2(Plan §22.17, MM-13~15)는 사용자 V11 수락으로 완료했다("다른 건 다 좋은 데 1칸 점프음을 player가 사용하는 점프음으로 바꿔줘." → 마지막 제품 커밋 5ce65d6 → "점프음 확인 완료"). 머쉬맘은 다섯 패턴(2칸 좌·우, 보라 1칸, 특수 1칸, 3칸 가드형)을 패턴별 모션·이펙트·효과음으로 쓰고, 2·3칸은 제자리 기 모으기(약 1.143초) 뒤 도약해 반응 시간 약 1.571초다. 최종 값은 Plan §22.16.9, 남은 부채·관찰은 Plan §22.13이다. 회차 종료 커밋은 메인이 만든다. 현재 AI 담당 작업은 없다.
- 다음 후보: 회차 E([Plan §24](https://github.com/kkachi123/MapleWorldProject/blob/5efe005d4bd5bf45453e52f6ff692780b3b63135/Docs/ProjectSkill/Engineering/Plans/2_CombatCore.md)): 조작 버튼 메이플 테마·가드 모션/이펙트. 사용자 시작 지시가 있어야 시작한다. E-Q1 답(2026-11-06, 새 표 PlayerActionFxData)은 회차 E를 시작할 때 planner가 Plan §24.10에 반영한다. → 2026-11-16 시작, 2026-11-19 완료(위 재개 지점).

범위 밖 남은 사항: `.maplestory-skill-maker-ledger.md`의 낡은 castleenemy 문구(정리 시점은 사용자 결정, Plan §23.6). 회차 D NOT_RUN(실접속 위치 동기화·모바일·실기기·사람 손 JUST 등, PASS로 세지 않음, Plan §22.14). P01b~P06 🟡 유지. 2단계 완료와 3단계 시작은 사용자가 결정하며 이 갱신이 승인하지 않는다.

**이전 재개 지점 (2026-11-08, 회차 C2 사용자 V11 수락 뒤):** 회차 C2([Plan §23](https://github.com/kkachi123/MapleWorldProject/blob/5efe005d4bd5bf45453e52f6ff692780b3b63135/Docs/ProjectSkill/Engineering/Plans/2_CombatCore.md), CombatCore-MM-12)는 사용자 V11 수락으로 완료했다(회차 종료 커밋 7a796aa). 주황버섯 모델 파일·Name을 OrangeMushroom으로 바꿨고(사용자가 Maker에서 변경, 키 orangemushroom 유지), 플레이 화면은 회차 C와 같다. 현재 AI 담당 작업은 없다. 다음 순서는 아래와 같고, 각 회차는 사용자 시작 지시 뒤에 시작한다.
- 회차 D([Plan §22](https://github.com/kkachi123/MapleWorldProject/blob/5efe005d4bd5bf45453e52f6ff692780b3b63135/Docs/ProjectSkill/Engineering/Plans/2_CombatCore.md), CombatCore-MM-07~11): 머쉬맘 패턴별 모션·3칸 공격·이펙트·사운드. 기준 버전 7a796aa. 남은 시작 조건은 사용자 시작 지시뿐이다.
- 회차 E([Plan §24](https://github.com/kkachi123/MapleWorldProject/blob/5efe005d4bd5bf45453e52f6ff692780b3b63135/Docs/ProjectSkill/Engineering/Plans/2_CombatCore.md)): 조작 버튼 메이플 테마·가드 모션/이펙트. 선택은 2026-11-06 확정, 회차 시작은 회차 D 뒤 사용자 지시.

범위 밖 남은 사항: `.maplestory-skill-maker-ledger.md`의 낡은 castleenemy 문구(정리 시점은 사용자 결정, Plan §23.6). P01b~P06 🟡 유지. 2단계 완료와 3단계 시작은 사용자가 결정하며 이 갱신이 승인하지 않는다.

**이전 재개 지점 (2026-11-06, 회차 C 사용자 V11 수락 뒤):** 회차 C([Plan §21](https://github.com/kkachi123/MapleWorldProject/blob/5efe005d4bd5bf45453e52f6ff692780b3b63135/Docs/ProjectSkill/Engineering/Plans/2_CombatCore.md), CombatCore-MM-01~06·V11-F15)는 사용자 V11 수락으로 완료했다(회차 종료 커밋 b93e2ac). 사용자는 1~6을 확인했고 8(모바일·터치·사운드·CF-F07)은 이상 없다고 답했다(사운드 실청취는 회차 D). 7(키 이름)은 영어 이름 정리로 답했다. 주황버섯 MonsterData·MonsterStatData·패턴 행은 6단계로 미뤘다(사용자 "6단계로 미루기", §3 "6:"). GameDesign의 회차 C 예정형 문구는 완료형으로 고쳤다. 현재 AI 담당 작업은 없다. 다음 순서는 아래와 같고, 각 회차는 사용자 시작 지시 뒤에 시작한다.
- 회차 C2([Plan §23](https://github.com/kkachi123/MapleWorldProject/blob/5efe005d4bd5bf45453e52f6ff692780b3b63135/Docs/ProjectSkill/Engineering/Plans/2_CombatCore.md)): 주황버섯 파일·모델 Name을 OrangeMushroom으로 바꾼다(키 orangemushroom 유지). → 2026-11-08 완료(7a796aa).
- 회차 D([Plan §22](https://github.com/kkachi123/MapleWorldProject/blob/5efe005d4bd5bf45453e52f6ff692780b3b63135/Docs/ProjectSkill/Engineering/Plans/2_CombatCore.md), CombatCore-MM-07~11): 머쉬맘 패턴별 모션·3칸 공격·이펙트·사운드.
- 회차 E([Plan §24](https://github.com/kkachi123/MapleWorldProject/blob/5efe005d4bd5bf45453e52f6ff692780b3b63135/Docs/ProjectSkill/Engineering/Plans/2_CombatCore.md)): 조작 버튼 메이플 테마·가드 모션/이펙트. 지금은 설계·후보만 있고, 사용자 선택 뒤 구현 범위가 정해진다.
  - 2026-11-06 회차 E 선택 확정: §24.6 질문 6개 모두 추천안(simplefantasy·칼/화살표 아이콘·ColorTint·가드 alert·로얄 가드 이펙트와 소리 가드 시작 1회). 남은 사용자 확인은 §24.10 E-Q1(RUID 저장 위치) 1건, 회차 시작은 사용자 지시.

P01b~P06 🟡 유지. 2단계 완료와 3단계 시작은 사용자가 결정하며 이 갱신이 승인하지 않는다.

**이전 재개 지점 (2026-11-06, 회차 C 리뷰 뒤):** 회차 C([Plan §21](https://github.com/kkachi123/MapleWorldProject/blob/5efe005d4bd5bf45453e52f6ff692780b3b63135/Docs/ProjectSkill/Engineering/Plans/2_CombatCore.md), CombatCore-MM-01~06·V11-F15)는 coder 구현(5a605ba, 중단 조건 3은 사용자 월드 재로드로 해소, Maker 재저장분 [ops] b4adbdd) → 같은 버전 독립 QA10(대상 b4adbdd, 실행 기준 전부 PASS) → 독립 리뷰 WAITING(결함 없음)까지 마쳤다. 현재 AI 담당 작업은 없고 다음은 회차 C 사용자 V11이다. 회차 D([Plan §22](https://github.com/kkachi123/MapleWorldProject/blob/5efe005d4bd5bf45453e52f6ff692780b3b63135/Docs/ProjectSkill/Engineering/Plans/2_CombatCore.md), CombatCore-MM-07~11)는 회차 C 사용자 V11 수락과 사용자 시작 지시 뒤에 시작하며, 리뷰가 넘긴 재스폰 개체 여러 프레임 클립 재생 확인은 Plan §22.15에 있다. GameDesign의 회차 C 예정형 문구는 V11 수락 뒤 완료형으로 고친다. P01b~P06 🟡 유지. 2단계 완료와 3단계 시작은 사용자가 결정하며 이 갱신이 승인하지 않는다.

**이전 재개 지점 (2026-11-05, 머쉬맘 모션·사운드 지시 뒤):** 회차 C([Plan §21](https://github.com/kkachi123/MapleWorldProject/blob/5efe005d4bd5bf45453e52f6ff692780b3b63135/Docs/ProjectSkill/Engineering/Plans/2_CombatCore.md))의 coder 전 남은 확인이던 머쉬맘 애니메이션 연결을 사용자가 확인했다(stand·move·jump·hit1·die1, move는 기본값 유지). 회차 C에서는 모든 공격이 jump 모습이고 기준 커밋은 eca1903(제품 파일은 8f16a81과 같음)이다. 이제 coder 시작 조건은 사용자 재개 지시뿐이며, 그 전까지 정리 단계만 한다. 같은 날 사용자 지시로 회차 D([Plan §22](https://github.com/kkachi123/MapleWorldProject/blob/5efe005d4bd5bf45453e52f6ff692780b3b63135/Docs/ProjectSkill/Engineering/Plans/2_CombatCore.md), CombatCore-MM-07~11)를 구현 승인 범위로 정리했다: 패턴별 모션(1칸 jump·2칸 attack1·3칸 skill1), 3칸 가드형 공격 `parry.guard`(2026-11-03 "머쉬맘은 3칸 가드형 안 씀" 결정 대체, Pos2 착지), 비중 4/4/5/3/4, 사용자가 Weight 칸으로 비율을 직접 세팅(로드 로그에 % 표시), 3칸 이펙트, 효과음(공격음 종류는 확정, 시점·피격음·사망음·음량은 기본안으로 사용자 V11 확인). 모션 키·효과음은 데이터에 둔다. 회차 D는 회차 C 사용자 V11 수락과 시작 지시 뒤에 시작한다. 순서: 회차 C coder → tester → reviewer → 사용자 V11 → 회차 D 같은 순서. P01b~P06 🟡 유지. 2단계 완료와 3단계 시작은 사용자가 결정하며 이 갱신이 승인하지 않는다.

**이전 재개 지점 (2026-11-05, 회차 C Plan 뒤):** 사용자 회차 C 답변·결정으로 [Plan §21](https://github.com/kkachi123/MapleWorldProject/blob/5efe005d4bd5bf45453e52f6ff692780b3b63135/Docs/ProjectSkill/Engineering/Plans/2_CombatCore.md)을 작성했다. 실제 머쉬맘 리소스(1배, 키 mushmom)로 새 모델을 만들어 기존 패턴 4행을 적용하고, 플레이어 공격은 규칙 목록을 만족할 때 맞으며 몬스터는 공격 점프 중 맞지 않는다(몬스터 동작이 구간별로 선언). 공격 범위 표시·조정 도구와 범위 열을 지우고, 기존 모델은 1배 주황버섯 모델로 정리한다(패턴·스폰 없음, 6단계에서 사용자가 정함). 플레이어 기본 수치는 사용자가 직접 바꾼 100·12·12를 쓴다. 머쉬맘 리소스는 [에셋 목록](AssetList.md)(잠정 위치)에 임시로 올렸다. 사용자 승인 추천안으로 [파일 구조 기준](FileStructure.md)을 만들었고, 회차 C의 새 파일은 그 기준 위치에 두며 기존 파일 이동은 회차 C 뒤 별도 회차다. 사용자 재개 지시 전까지 정리 단계만 하고, coder 전에 머쉬맘 애니메이션 연결 기본안 확인 1건이 남았다. 그다음 coder → tester → reviewer → 사용자 V11이다. P01b~P06 🟡 유지. 2단계 완료와 3단계 시작은 사용자가 결정하며 이 갱신이 승인하지 않는다.

**이전 재개 지점 (2026-11-05, 회차 B 사용자 V11 수락 뒤):** [Plan §20](https://github.com/kkachi123/MapleWorldProject/blob/5efe005d4bd5bf45453e52f6ff692780b3b63135/Docs/ProjectSkill/Engineering/Plans/2_CombatCore.md) 회차 B(CombatCore-V11-F14 플레이어 최대 HP·이동·복귀 속도 DataSet, V11-F07 몬스터 HP·공격력·공격 간격 DataSet)는 coder(로컬 커밋 1b4f4ee)·독립 QA9·독립 리뷰 WAITING에 이어 사용자 V11 "전부 ok"(2026-11-05)로 완료했다. 이동·복귀 체감은 회차 A와 같고, 몬스터 공격 간격 3.0(공격이 끝난 뒤 다음 공격까지의 대기, 시작~다음 시작 약 4.0초)은 사용자가 생각한 의미와 같으며, 플레이어 HP 바 숫자도 바르게 보인다. CSV 직접 수정은 사용자가 실제로 해 봤는지 확정되지 않았다(AI 측 반영 확인은 있음). 새 요구·재현 결함은 없다. 현재 AI 담당 작업은 없고 다음은 회차 C([Plan §18](https://github.com/kkachi123/MapleWorldProject/blob/5efe005d4bd5bf45453e52f6ff692780b3b63135/Docs/ProjectSkill/Engineering/Plans/2_CombatCore.md) 머쉬맘 전환) 시작 여부 사용자 결정이다. 시작하면 애니메이션 선택·크기·modelId·공격 구성·수치 행 등 §18 질문의 답을 먼저 받는다. 남은 것: 맵 이동 뒤 복귀·재접속 때 플레이어 최대 HP(맵이 늘어나는 단계), 실기기·다중 접속, V12, 기존 V11 미확인(모바일·터치·음향·반격 체감·CF-F07). 암전·Stage 전환은 4단계다. P01b~P06 🟡 유지. 2단계 완료와 3단계 시작은 사용자가 결정하며 이 갱신이 승인하지 않는다.

**이전 재개 지점 (2026-11-05, 회차 B 리뷰 뒤):** [Plan §20](https://github.com/kkachi123/MapleWorldProject/blob/5efe005d4bd5bf45453e52f6ff692780b3b63135/Docs/ProjectSkill/Engineering/Plans/2_CombatCore.md) 회차 B(CombatCore-V11-F14 플레이어 최대 HP·이동·복귀 속도 DataSet, V11-F07 몬스터 HP·공격력·공격 간격 DataSet)는 coder(로컬 커밋 1b4f4ee)·같은 버전 독립 QA9(실행 기준 PASS, 보충 시험으로 플레이어 최대 HP의 DataSet 적용까지 확인)·독립 리뷰 **WAITING**(결함 0)까지 마쳤다. 현재 AI 담당 작업은 없고 다음은 사용자 V11이다(확인 항목은 Plan §20 "사용자 V11 직접 확인", 남은 미실시는 같은 절 상태 표 아래). 몬스터 공격 간격 3.0은 공격이 끝난 뒤 다음 공격까지의 대기이고 공격 시작~다음 시작은 약 4.0초다. 회차 B 전과 같은 동작이며 문서 표현만 바로잡았다. 이것이 사용자가 생각한 "공격 간격"과 같은지도 V11에서 확인하고, 다르면 새 요구로 정한다. 그 결과에 따라 회차 C([Plan §18](https://github.com/kkachi123/MapleWorldProject/blob/5efe005d4bd5bf45453e52f6ff692780b3b63135/Docs/ProjectSkill/Engineering/Plans/2_CombatCore.md) 머쉬맘 전환, 시작 전 애니메이션 선택 등 사용자 질문 필요)로 간다. 암전·Stage 전환은 4단계다. P01b~P06 🟡 유지. 2단계 완료와 3단계 시작은 사용자가 결정하며 이 갱신이 승인하지 않는다.

**이전 재개 지점 (2026-11-04, 회차 B Plan 뒤):** 사용자 "기본안으로 시작"으로 [Plan §20](https://github.com/kkachi123/MapleWorldProject/blob/5efe005d4bd5bf45453e52f6ff692780b3b63135/Docs/ProjectSkill/Engineering/Plans/2_CombatCore.md) 회차 B(CombatCore-V11-F14 플레이어 최대 HP·이동·복귀 속도 DataSet, V11-F07 몬스터 HP·공격력·공격 간격 DataSet)를 구현 승인 범위로 정리했다. 현재 값(1000·6·6, 100·12·3.0)을 그대로 옮기고 결과가 이전과 같아야 한다. Maker 재저장 3파일은 [ops] 9eed765로 정리돼 coder 시작 전 조건이 해소됐다. 다음은 coder 한 회차(기준 9eed765) → 같은 버전 tester(예고 없는 ↓ 홀드 가드 시작 기록 관찰 재현, HP 0 실제 플레이어 사망 뒤 기록 삭제 포함) → reviewer → 사용자 V11이다. 그 뒤 회차 C([Plan §18](https://github.com/kkachi123/MapleWorldProject/blob/5efe005d4bd5bf45453e52f6ff692780b3b63135/Docs/ProjectSkill/Engineering/Plans/2_CombatCore.md) 머쉬맘 전환) 순서는 그대로다. 암전·Stage 전환은 4단계다. P01b~P06 🟡 유지. 2단계 완료와 3단계 시작은 사용자가 결정하며 이 갱신이 승인하지 않는다.

**이전 재개 지점 (2026-11-04, 회차 A 사용자 V11 수락 뒤):** [Plan §19](https://github.com/kkachi123/MapleWorldProject/blob/5efe005d4bd5bf45453e52f6ff692780b3b63135/Docs/ProjectSkill/Engineering/Plans/2_CombatCore.md) 회차 A(CombatCore-V11-F12 die 1회 재생 후 정지, V11-F13 저스트·패링 Pos2 조건)는 coder(로컬 커밋 7f2d0b4)·독립 QA8·독립 리뷰 WAITING에 이어 사용자 V11 "전부 ok"(2026-11-04)로 완료했다. 새 요구·재현 결함은 없다. 현재 AI 담당 작업은 없고 다음은 회차 B(플레이어 기본 능력치 DataSet·V11-F07, 이동 속도 체감 포함, Plan 미작성) 시작 여부 사용자 결정이다. 그 뒤 회차 C([Plan §18](https://github.com/kkachi123/MapleWorldProject/blob/5efe005d4bd5bf45453e52f6ff692780b3b63135/Docs/ProjectSkill/Engineering/Plans/2_CombatCore.md) 머쉬맘 전환) 순서는 그대로다. 남은 것: 기존 V11 미확인(모바일·터치·음향·반격 체감·CF-F07), 회차 B tester의 비차단 후속 2건(예고 없는 ↓ 홀드 가드 시작 기록 관찰 재현, HP 0 실제 플레이어 사망 뒤 기록 삭제). 암전·Stage 전환은 4단계다. P01b~P06 🟡 유지. 2단계 완료와 3단계 시작은 사용자가 결정하며 이 갱신이 승인하지 않는다.

**이전 재개 지점 (2026-11-04, 회차 A 리뷰 뒤):** [Plan §19](https://github.com/kkachi123/MapleWorldProject/blob/5efe005d4bd5bf45453e52f6ff692780b3b63135/Docs/ProjectSkill/Engineering/Plans/2_CombatCore.md) 회차 A(CombatCore-V11-F12 die 1회 재생 후 정지, V11-F13 저스트·패링 Pos2 조건)는 coder(로컬 커밋 7f2d0b4)·같은 버전 독립 QA8(중단 뒤 재개까지, 실행 기준 PASS·FAIL 없음)·독립 리뷰 **WAITING**(고칠 결함 없음)까지 마쳤다. 현재 AI 담당 작업은 없고 다음은 사용자 V11 확인이다(확인 항목과 남은 NOT_RUN은 Plan §19 "사용자 V11 직접 확인"·상태 표와 [WorkRecord 리뷰 기록](https://github.com/kkachi123/MapleWorldProject/blob/5efe005d4bd5bf45453e52f6ff692780b3b63135/Docs/ProjectSkill/Engineering/WorkRecords/CombatCoreWorkRecord.md#리뷰-기록) 첫 절). V11 결과에 따라 회차 B(플레이어 기본 능력치 DataSet·V11-F07, 이동 속도 체감 포함) → 회차 C([Plan §18](https://github.com/kkachi123/MapleWorldProject/blob/5efe005d4bd5bf45453e52f6ff692780b3b63135/Docs/ProjectSkill/Engineering/Plans/2_CombatCore.md) 머쉬맘 전환) 순서로, 사용자 재개 지시를 받은 다음 계획한다. 예고 없는 ↓ 홀드 가드 시작 기록 관찰 재현과 HP 0 실제 플레이어 사망 뒤 기록 삭제 1건은 회차 B tester의 비차단 후속이다. 암전·Stage 전환은 4단계다. 2단계 완료와 3단계 시작은 사용자가 결정한다.

**이전 재개 지점 (2026-11-04, 회차 A Plan 뒤):** 2026-11-03 사용자 V11에서 §17의 4패턴과 "가드 불가" 문구는 통과했고, die 반복 재생과 범위 밖 저스트("너무 쉬움")가 나왔다. 2026-11-04 사용자 "A 회차 시작" 지시로 [Plan §19](https://github.com/kkachi123/MapleWorldProject/blob/5efe005d4bd5bf45453e52f6ff692780b3b63135/Docs/ProjectSkill/Engineering/Plans/2_CombatCore.md)(CombatCore-V11-F12 die 1회 재생 후 정지, V11-F13 저스트·패링 Pos2 조건)를 구현 승인 범위로 정리했다. 다음은 coder 한 회차(기준 5c4eda3) → 같은 버전 tester → reviewer → 사용자 V11이다. 그 뒤 회차 B(플레이어 기본 능력치 DataSet·V11-F07, 이동 속도 체감 포함)와 회차 C([Plan §18](https://github.com/kkachi123/MapleWorldProject/blob/5efe005d4bd5bf45453e52f6ff692780b3b63135/Docs/ProjectSkill/Engineering/Plans/2_CombatCore.md) 머쉬맘 전환)는 사용자 재개 지시를 받은 다음 계획한다. 암전·Stage 전환은 4단계다. 2단계 완료와 3단계 시작은 사용자가 결정한다.

**이전 재개 지점 (2026-11-03, §17 리뷰 뒤):** [Plan §17](https://github.com/kkachi123/MapleWorldProject/blob/5efe005d4bd5bf45453e52f6ff692780b3b63135/Docs/ProjectSkill/Engineering/Plans/2_CombatCore.md)(REV-F02·V11-F10·V11-F11)은 coder(로컬 커밋 5c4eda3)·같은 버전 독립 QA7 PASS·독립 리뷰 **WAITING**(결함 없음, 커밋 트리 Bundle 9208e0aa…da79 / 작업 트리 fdca556d…ee80)까지 마쳤다. 현재 AI 담당 작업은 없고 다음은 사용자 V11 확인이다(확인 항목 5개는 Plan §17 끝 "사용자 V11 확인 항목"과 [WorkRecord 리뷰 기록](https://github.com/kkachi123/MapleWorldProject/blob/5efe005d4bd5bf45453e52f6ff692780b3b63135/Docs/ProjectSkill/Engineering/WorkRecords/CombatCoreWorkRecord.md#리뷰-기록) 첫 절). 그 뒤 [Plan §18](https://github.com/kkachi123/MapleWorldProject/blob/5efe005d4bd5bf45453e52f6ff692780b3b63135/Docs/ProjectSkill/Engineering/Plans/2_CombatCore.md)의 머쉬맘 전환(MM-01·MM-02)은 사용자 재개 지시와 §18 질문 답을 받은 다음 시작한다. 암전·Stage 전환은 4단계, V11-F07은 V11 종료 뒤 별도 승인 대상이다. 2단계 완료와 3단계 시작은 사용자가 결정한다.

**이전 재개 지점 (2026-11-03, 머쉬맘 결정 뒤):** 현재 회차는 그대로 [Plan §17](https://github.com/kkachi123/MapleWorldProject/blob/5efe005d4bd5bf45453e52f6ff692780b3b63135/Docs/ProjectSkill/Engineering/Plans/2_CombatCore.md)(REV-F02·V11-F10·V11-F11)이다. 재개하면 coder 한 회차(기준 a921c76) → 같은 버전 tester(H1 포함) → reviewer 순서로 간다. 그 뒤의 다음 회차 후보는 [Plan §18](https://github.com/kkachi123/MapleWorldProject/blob/5efe005d4bd5bf45453e52f6ff692780b3b63135/Docs/ProjectSkill/Engineering/Plans/2_CombatCore.md)의 머쉬맘 전환(CombatCore-MM-01 리소스 교체, MM-02 이름 변경)이다. 사용자 재개 지시와 §18 질문(애니메이션 선택·크기·modelId·공격 구성 승계·V11 재확인 순서)의 답을 받은 뒤 시작한다. 암전·Stage 전환은 4단계, V11-F07은 V11 종료 뒤 별도 승인 대상이다. 2단계 완료와 3단계 시작은 사용자가 결정한다.

**이전 재개 지점 (2026-11-03, 사용자 V11 결과 뒤):** V11-F08·F09는 coder(a921c76)·독립 QA 6회차·reviewer WAITING(43c5c63)·사용자 V11 통과까지 마쳤다. 사용자가 V11에서 낸 결정은 [Plan §17](https://github.com/kkachi123/MapleWorldProject/blob/5efe005d4bd5bf45453e52f6ff692780b3b63135/Docs/ProjectSkill/Engineering/Plans/2_CombatCore.md)에 정리했다. CombatCore-REV-F02(일반 사망 die 고정), V11-F10(주황버섯 패턴 4행·무작위 대상 칸), V11-F11(특수 가드 "가드 불가" 문구)이다. 다음은 그 범위의 coder 한 회차 → 같은 버전 tester(끝 칸 홀드 1칸 특수 가설 H1 포함) → reviewer → 사용자 V11 재확인이다. 암전·Stage 전환은 4단계 범위다. V11-F07은 V11 종료 뒤 별도 승인 대상이다. 2단계 완료와 3단계 시작은 V11 결과와 남은 확인을 검토한 뒤 사용자가 결정한다.

**이전 재개 지점 (2026-11-03, 리뷰 뒤):** V11-F01~F06은 coder 구현(b89de46)·같은 버전 독립 QA5·reviewer 일괄 리뷰 **WAITING**(리뷰 커밋 2dbaa07, 새 결함 없음)까지 마쳤다. 현재 AI 담당 작업은 없고 다음은 사용자 V11 재확인이다. 확인 항목과 리뷰가 남긴 비차단 재확인 공백은 [Plan §15](https://github.com/kkachi123/MapleWorldProject/blob/5efe005d4bd5bf45453e52f6ff692780b3b63135/Docs/ProjectSkill/Engineering/Plans/2_CombatCore.md) 끝 "사용자 V11 확인 항목"과 [WorkRecord 리뷰 기록](https://github.com/kkachi123/MapleWorldProject/blob/5efe005d4bd5bf45453e52f6ff692780b3b63135/Docs/ProjectSkill/Engineering/WorkRecords/CombatCoreWorkRecord.md#리뷰-기록)을 따른다. 몬스터 수치 DataSet화(V11-F07)는 V11 종료 뒤 별도 승인 대상이다. 2단계 완료와 3단계 시작은 V11 결과와 남은 확인을 검토한 뒤 사용자가 결정한다.

**이전 재개 지점 (2026-11-03, 리뷰 전):** V11-F01~F05는 coder 구현(1447ff8)·독립 QA4 PASS 뒤 reviewer가 기록 없이 중단됐다. 사용자가 V11-F06(주황버섯 공격 범위·1칸 방향 무관 회피형·가중치, [Plan §15](https://github.com/kkachi123/MapleWorldProject/blob/5efe005d4bd5bf45453e52f6ff692780b3b63135/Docs/ProjectSkill/Engineering/Plans/2_CombatCore.md))을 2단계 V11 회차에 추가했다. 다음은 F06 coder 회차 → F01~F06 같은 버전 tester QA5 → reviewer 일괄 리뷰 → 사용자 V11 재확인이다. 몬스터 수치 DataSet화(V11-F07)는 V11 종료 뒤 별도 승인 대상이다.

**이전 재개 지점 (2026-11-02):** [1단계 이동·입력](Features/1_MovementInput.md)은 P01~P05와 사용자 V08 확인을 마쳐 종료했다. [2단계 전투 핵심](https://github.com/kkachi123/MapleWorldProject/blob/5efe005d4bd5bf45453e52f6ff692780b3b63135/Docs/ProjectSkill/Engineering/Plans/2_CombatCore.md)은 D01~D04·1:1 상대 고정 확정(P01a) 뒤 P01b~P06 구현·독립 QA·독립 리뷰를 마쳤고 최신 리뷰는 2026-11-02 WAITING이다([WorkRecord](https://github.com/kkachi123/MapleWorldProject/blob/5efe005d4bd5bf45453e52f6ff692780b3b63135/Docs/ProjectSkill/Engineering/WorkRecords/CombatCoreWorkRecord.md)). 사용자 V11 부분 피드백(Plan §14)에 대한 Q1~Q3 결정과 패링 뒤 복귀 후 그로기로 바뀐 순서를 반영했다. 2026-11-02 사용자가 Q5·Q6에 답해 V11-F05 원인 확인과 F01~F04(F04는 기존 hit 애니메이션 재사용, F03 강조는 접촉 지점 파티클)를 2단계 안에서 구현하도록 승인했다. 다음은 그 범위의 coder→tester→reviewer 회차와 사용자 V11 재확인이다. CombatFoundation-F07의 실제 연출, V12 외부 환경, 실제 맵 전환·기기·음향의 기존 후속 ID는 미완료로 유지한다. 2단계 완료와 3단계 시작은 V11 결과와 남은 확인을 검토한 뒤 사용자가 결정한다.
