# 에셋 목록 (AssetList, 잠정)

> 작성: 2026-11-05(planner, 회차 C [Plan §21](https://github.com/kkachi123/MapleWorldProject/blob/5efe005d4bd5bf45453e52f6ff692780b3b63135/Docs/ProjectSkill/Engineering/Plans/2_CombatCore.md)). [로드맵 §1 에셋 목록](DevelopmentRoadmap.md#1-개발-기준)의 제안 위치에 잠정으로 만들었다. 최종 위치는 [8단계 시작 전 결정 사항](DevelopmentRoadmap.md#8-콘텐츠-데이터-제작)에서 정한다.
> 목적: 임시·대체 에셋을 추적한다. 9단계(출시 검증) 전에 출시 범위의 임시 에셋은 0이어야 한다. RUID는 msw-search 래퍼 응답에서 옮겼고 추측한 값이 없다.
> 아직 목록에 올리지 않은 기존 에셋(플레이어 기본 공격 이펙트, UI 이미지, 그로기 별 파티클 등)은 해당 시스템을 다룰 때 추가한다.

## 사용 중

| 용도 | 출처 | 키 → RUID | 임시 여부 | 확정 조건 |
| --- | --- | --- | --- | --- |
| 1번 마을 최종보스 머쉬맘 모델(model://mushmom, 회차 C) | 리소스 팩 mob/6130101.img(머쉬맘, Mushmom) | stand → 86015373d23b4b05bb8fcc6086354652, move → c745828d831b42739b9a58c07f334864, jump → 5ecbcc4002a5491aafd7e1d3191c6ddc, hit(팩 hit1) → 90fee9416184420a9796a679751d1ec5, die(팩 die1) → ec90f0b64a814c4980de89f496d360ec | **임시**(2026-11-05 사용자 지시, 연결은 2026-11-05 사용자 확인) | 회차 C 사용자 V11 수락과 6단계 헤네시스 견본 아트 확정 때 사용자가 확정 |

연결(stand·move·jump·hit1·die1, move는 기본값 유지)은 2026-11-05 사용자가 확인했다(Plan §21).

### 회차 D 에셋 ([Plan §22](https://github.com/kkachi123/MapleWorldProject/blob/5efe005d4bd5bf45453e52f6ff692780b3b63135/Docs/ProjectSkill/Engineering/Plans/2_CombatCore.md), 2026-11-16 사용자 V11 수락으로 "사용 예정"에서 옮김)

회차 D·D2 사용자 V11 수락(2026-11-16, 위치·크기·시점·음량 기본안 포함)으로 "사용 중"이 됐다. 그래도 아래는 모두 **임시**이며, 6단계 헤네시스 견본 아트·사운드 확정 때 사용자가 확정한다. 패턴 표는 `RootDesk/MyDesk/DataSet/MonsterAttackPatternData.csv`, 소리 표는 `RootDesk/MyDesk/DataSet/MonsterSoundData.csv`다.

| 용도 | 출처 | 키 → RUID | 임시 여부 | 확정 조건 |
| --- | --- | --- | --- | --- |
| 머쉬맘 2칸 공격 모션 | mob/6130101.img | attack1 → 90c5456e2a8a45478df02500797a9afd(ActionSheet 키 `attack1`, 재생 0.7배) | 임시. 회차 D V11 수락(2026-11-16) | 6단계 견본 아트 확정 |
| 머쉬맘 3칸 공격 모션 | mob/6130101.img | skill1 → b9345875a8134c7c9a1b6aed8551d808(ActionSheet 키 `skill1`, 재생 0.7배) | 임시. 회차 D V11 수락 | 위와 같음 |
| 머쉬맘 3칸 공격 이펙트 | mob/6130101.img attack1/info/effect | 05113e9dc86448cb8581731824106d75(패턴 표 EffectClip). 두 단계 분할: 눈빛 프레임 0~6은 머쉬맘 위치·예고 시작 때, 먼지 프레임 8~끝은 착지 지점(Pos2)·판정 때, 1배 | 임시. 위치·크기는 회차 D V11 수락 | 위와 같음 |
| 2칸 공격 효과음 | mob/6130101.img _audio/Attack1 | f135fc39ffe94be18ef9c0f82d3669c5(패턴 표 AttackSound) | 임시. 회차 D V11 수락 | 위와 같음 |
| 3칸 공격 효과음 | mob/6130101.img _audio/Skill1 | 5da7bb48092947f395e9f76f601323ca(패턴 표 AttackSound) | 임시. 회차 D V11 수락 | 위와 같음 |
| 머쉬맘 피격음 | mob/6130101.img _audio/Damage | c611ae50c5d84814a6d2ccfad8a472c5(MonsterSoundData DamagedSound) | 임시. 시점 기본안 회차 D V11 수락 | 위와 같음 |
| 플레이어 피격음(머쉬맘 공격) | mob/6130101.img _audio/CharDam1 | 7c8e5f1ef0b549c59aec820909458d4f(MonsterSoundData HitPlayerSound) | 임시. 시점 기본안 회차 D V11 수락 | 위와 같음 |
| 머쉬맘 사망음 | mob/6130101.img _audio/Die | d48ec1cc57a247028f390041fc89c97f(MonsterSoundData DieSound) | 임시. 시점 기본안 회차 D V11 수락 | 위와 같음 |
| 1칸 공격 효과음(player 점프음, 2026-11-16 사용자 D-Q13, [Plan §22.17.4](https://github.com/kkachi123/MapleWorldProject/blob/5efe005d4bd5bf45453e52f6ff692780b3b63135/Docs/ProjectSkill/Engineering/Plans/2_CombatCore.md)) | **엔진 `MaplePreferencesLogic.JumpSound` 기본값**(`Environment/NativeScripts/Logic/MaplePreferencesLogic.d.mlua`). 프로젝트에서 덮어쓴 곳 없음(coder Grep), Play 중 서버·클라이언트 값 같음. 머쉬맘 팩 밖 | a49c4b3963e148f09b2eb9de98d42ef4(effect, 0.13초) → 패턴 표 parry.any·special.random AttackSound(5ce65d6) | 임시. 사용자 청취 확인(2026-11-16 "점프음 확인 완료") | 6단계 견본 아트·사운드 확정 때 다시 본다 |

~~회차 D 구현이 끝나면 이 표의 행을 "사용 중"으로 옮긴다.~~ → 2026-11-16 옮겼다. 고르지 않은 1칸 점프음 후보 3개는 아래 "후보"에 있다.

### 회차 E 에셋 ([Plan §24](https://github.com/kkachi123/MapleWorldProject/blob/5efe005d4bd5bf45453e52f6ff692780b3b63135/Docs/ProjectSkill/Engineering/Plans/2_CombatCore.md), 2026-11-19 사용자 V11 수락으로 "사용 예정"에서 옮김)

2026-11-06 사용자 선택, 2026-11-16 구현(coder 3e29a35), 2026-11-19 사용자 V11 수락("다른 건 다 좋음", Maker 26.11, 바꿀 점 없음)으로 "사용 중"이 됐다. 버튼은 `ui/CombatScreen.ui`, 가드 연출 표는 `RootDesk/MyDesk/DataSet/PlayerActionFxData.csv`다. 출시용 확정 여부(임시인지)는 정하지 않았다. UI 아트 스타일이 미정(GameDesign §8 "UI 상세")이므로 그때 사용자가 정한다.

| 용도 | 출처 | 키 → RUID | 임시 여부 | 확정 조건 |
| --- | --- | --- | --- | --- |
| 조작 버튼 4개 배경(BtnAttack·BtnGuard·BtnBack·BtnForward) | simplefantasy(메이플슬래시, msw-ui-kit) Slot_03/Btn_Attack | e314c09b9b39486bb1c68d018b2abded(기록 120×120 Sliced, 140×140으로 키움, 색 #FFFFFF). 눌림은 ColorTint 0.78 유지 | 회차 E V11 수락(2026-11-19). 출시용 확정은 미정 | UI 아트 스타일 결정 때 사용자(9단계 전 임시 0 기준) |
| ↑ 공격 버튼 아이콘(자식 `BtnAttack/Icon`) | simplefantasy Icon_Sword(틴트) | 3119d2807ea7466e8e9056d0590a35cc(기록 20×25, 60×60 상자·비율 유지, 색 #FFFFFF) | 위와 같음. GameDesign §7.4의 액티브 스킬 아이콘 연결은 Plan §24.12 | 위와 같음 |
| ↓ 가드 버튼 아이콘(`BtnGuard/Icon`) | simplefantasy Icon_Arrow_Down(틴트, core 팔레트 전용) | a714a1eaa4aa46098c0c265110ee91c0(기록 60×60, 색 #FFFFFF) | 위와 같음 | 위와 같음 |
| ← 뒤 버튼 아이콘(`BtnBack/Icon`) | simplefantasy Icon_Arrow_L(틴트) | 002ca90cd5794836b1e44da160de287a(기록 24×36, 색 #FFFFFF) | 위와 같음 | 위와 같음 |
| → 앞 버튼 아이콘(`BtnForward/Icon`) | simplefantasy Icon_Arrow_R(틴트) | 740aba24726c4c6580cf054b0e1e1fd5(기록 24×36, 색 #FFFFFF) | 위와 같음 | 위와 같음 |
| 버튼 입력 Highlight(BtnBack·BtnGuard·BtnForward, 회차 E 전부터 사용, 바꾸지 않음) | 출처 문서 없음(테마 밖) | 2860136c06ab075439721c027de365af(Sliced, 노란색) | V11에서 새 버튼과 함께 수락. 출시용 확정은 미정 | 위와 같음 |
| 가드 시작 이펙트(1회) | 로얄 가드 skill/5100.img/skill/51001006 effect | 318a46627eca4ae5b9c5d1fb16244e3c(animationclip, skill, 124×147, 13프레임) → PlayerActionFxData `guard` 행 EffectClip(E-Q1 답, Plan §24.10) | 회차 E V11 수락(크기·위치·방향, 첫 프레임 흰 세로선 O-3 포함). 출시용 확정은 미정 | 9단계 전 사용자 확정(임시 0 기준) |
| 가드 시작 효과음(1회) | 로얄 가드 skill/5100.img/skill/51001006 _audio/Use | 605da1fc42f34ef4a1468387004a6223(effect=소리, skill, 1.152초) → 같은 행 EffectSound | 회차 E V11 수락(소리 크기). 출시용 확정은 미정 | 위와 같음 |

### 3단계 회차 2 에셋 ([3단계 Plan](Plans/3_BattleResult.md), 2026-11-28 사용자 Q8 (가)·Q9 선택, 2026-11-29 회차 2 사용자 V11 수락으로 종료. 모두 임시이고 확정은 아래 조건)

| 용도 | 출처 | 키 → RUID | 임시 여부 | 확정 조건 |
| --- | --- | --- | --- | --- |
| Level·EXP 막대 배경(`CombatScreen/LevelExpHud/Bar`) | simplefantasy(메이플슬래시, msw-ui-kit) Slider_HP_01 Img_BG | 43cdc2e197284fb0bf38df527fc2b07b(기록 408×32, Sliced로 560×32, 색 #FFFFFF) | **임시**(2026-11-28 사용자 Q8 (가)). 썸네일 없음, coder 스크린샷에서 처음 확인 | 7단계 UI 아트 스타일 확정 때 사용자 |
| Level·EXP 막대 채움(`LevelExpHud/Bar/Fill`) | simplefantasy Slider_HP_01 Img_Bar | abb4776c564b4afea134319bb2dd65f2(기록 392×16, Sliced로 너비를 비율로 바꿈, 최대 544×16, 색 #FFFFFF. 원래 빨강 계열) | 위와 같음 | 위와 같음 |
| ↑ EXP 채움 교체(2026-11-28 회차 2-2, 사용자 Q22 (가)) | simplefantasy Slider_06 마스크 | a40db267d5044076954c1ffa2f4ca862(기록 434×19(문서 표기 440×25), 색 입힘 마스크, Sliced로 너비를 비율로 바꿈, 높이 16, 색 #F7DA6F = 테마 원본 `Tint_RoundRect_H54` 글자색 노랑). 위 `abb4776c…` 행을 대체 | **임시**. coder 스크린샷에서 노랑 채움 확인 | 7단계 UI 아트 스타일 확정 때 사용자 |
| "Lv" 라벨 이미지(`LevelExpHud/LevelLabel`, 2026-11-28 회차 2-2, 사용자 Q23 (가)) | msw-search 결과 `ui/uiwindowevent.img` TacticalRelay/lvIcon(simplefantasy 부품 아님) | 176b2949864c4c609b6d31a2924845b1(sprite, 28×12 → 84×36 Simple(2-2는 56×24), 색 #FFFFFF). msw-search `get`으로 type=sprite 확인 | **임시**. 작은 픽셀 그림을 2배로 키움(2-2, 사용자 V11(2-2) 수락). 2026-11-28 회차 2-3(Q25 (가))에서 3배 84×36으로 더 키움(같은 RUID·Simple·#FFFFFF). coder 스크린샷에서 "LV." 글자가 읽히는 것을 확인, 2026-11-28 사용자 V11(2-3) 수락 | 7단계 |
| 몬스터 초상 그림(`MonsterHpBar/Portrait/Image`, 2026-11-28 회차 2-3, 사용자 Q26·Q27 (가)) | 머쉬맘 stand 클립(`mob/6130101.img stand`)의 유일한 프레임 스프라이트(AssetList 머쉬맘 세팅 stand 클립 86015373…의 프레임, msw-search 확인) | 00763612e00a41ec8574262fbe220f96(sprite 120×112, 40×40 안에 비율 유지). `MonsterData.csv` 새 열 `portrait`의 머쉬맘 행 값. 클립 RUID가 아니라 스프라이트라 `thumbnail://` 없음 | **임시**. 머쉬맘 전용 초상·아이콘 그림은 검색에서 찾지 못해 stand 프레임을 씀 | 7단계 또는 전용 초상 확보 때 사용자 |
| 몬스터 초상 틀 바깥(`MonsterHpBar/Portrait`, 2026-11-29 회차 2-3b, 사용자 "정사각형 틀+그림 맞춤"). 이전 틀 부품(바닥 `1e5e576f…` Btn_Thumbnail 계열, 테두리 `30dbddd9…` Slot_01)을 모두 대체 | simplefantasy(msw-ui-kit) Tint_Square_R10(색 입힘 마스크, 모서리 반지름 10) | 9eee37f21d974889947d021f08bcda62(msw-ui-kit 기록 크기 40×40, 테마 문서 표기 100×100. Sliced로 48×48, 색 #FFFFFF = 테두리 역할, `MaskComponent` Shape Rect로 자식을 48×48 사각형 안에 자름). 같은 RUID를 안쪽 바닥(`Portrait/Base`, 44×44, 색 #1B223D)에도 씀 | **임시**. coder·tester 스크린샷에서 정사각형(모서리 살짝 둥긂) 확인, 2026-11-29 사용자 V11(2-3b) 수락. 그림 위치 보정 y -18(머쉬맘 기준) | 7단계 UI 아트 스타일 확정 때 사용자 |
| 몬스터 초상 틀 안쪽 바닥(`Portrait/Base`, 예전 이름 `Portrait/Line`, 같은 회차) | 위와 같음 | 9eee37f21d974889947d021f08bcda62(44×44 Sliced, 색 #1B223D) | 위와 같음 | 위와 같음 |
| 레벨업 이펙트(정산 1회, 플레이어에 붙여 재생) | basiceff.img `LevelUp_Fast` | d92f2ec742d94285af771d33086773d3(animationclip, 596×649, 20프레임) → PlayerActionFxData `levelup` 행 EffectClip(Q9 이펙트 (가)) | **임시**. 크기(배율 1)·소리는 2026-11-28 사용자 V11(회차 2) "그대로" | 7단계 다듬기 때 사용자 |
| 레벨업 효과음(정산 1회) | sound/achievementeff.img `AchievmentComplete` | dbb38b4f04044499906bd7a2ca9c4d7c(effect=소리, 2.38초) → 같은 행 EffectSound(Q9 소리 (가)) | 위와 같음. coder는 소리를 직접 듣지 못해 재생 호출 로그만 확인 | 위와 같음 |

글자(Lv.N·EXP a / b·MAX)는 회차 2에서 테마 문서의 `Text_Level`·`Text_Value` 짝 #FFFFFF@24(외곽선 없음)를 그대로 썼다. 회차 2-2(사용자 Q22·Q23)에서 EXP 숫자·MAX는 `#FFFFFF@24B+o#2D2D2D`(굵게, 외곽선 #2D2D2D 두께 0.2), Lv 숫자는 `#FFFFFF@36B+o#2D2D2D`로 바꿨고 "Lv." 글자는 라벨 이미지로 분리했다. HP 막대(직접 만든 단색 막대, 테마 부품 아님)의 글자는 몬스터 `#FFFFFF@26B+o#2D2D2D`(숫자·이름), 플레이어는 기존 #FFFFFF@20 그대로다.

UI RUID 5개(배경·아이콘 4종)는 msw-search 래퍼 색인에 없다(2026-11-16 get 404). msw-ui-kit simplefantasy 데이터로 골랐고, 2026-11-16 coder·QA15 Play와 2026-11-19 사용자 V11에서 화면에 보이는 것을 확인했다.

~~회차 E 구현이 끝나면 이 표의 행을 "사용 중"으로 옮기고, 아래 후보의 "회차 E가 바꿀 현재 조작 버튼 이미지" 행은 교체 기록으로 정리한다.~~ → 2026-11-19 옮겼고, 교체된 버튼 이미지 4개는 아래 "교체됨"에 적었다.

### 4단계 회차 2 에셋

방 카드와 보물·안식처 NPC다. 2026-11-30 사용자가 골랐고([4단계 Plan "회차 2 에셋"](Plans/4_StageRun.md#회차-2-에셋-2026-11-30-사용자-선택)), 2026-12-02 회차 2 V11 수락으로 "사용 예정"에서 옮겼다. V11 수락은 출시용 확정이 아니다.

- 카드 아이콘 RUID는 `RoomCardData` IconRuid, NPC 클립은 `RoomNpcData` StandClipRuid에 있다. 카드 틀은 `ui/RunGroup`에 있다.
- 아이콘 색은 `RunScreenController`의 상수다.
- NPC 썸네일은 `https://mod-resource-search-images.dn.nexoncdn.co.kr/maplestory_world/{RUID}.gif`다. simplefantasy 부품은 리소스 API에 없어 썸네일이 없다.

| 용도 | 출처 | 키 → RUID | 임시 여부 | 확정 조건 |
| --- | --- | --- | --- | --- |
| 방 카드 틀 | simplefantasy Base_Card_01(Sliced, 글자 #757474, 196×264) | 552a11490267476daec41dac4e8fd920 | **임시**. 회차 2 V11 수락(2026-12-02) | 7단계 UI 아트 스타일 확정 때 사용자 |
| 전투 카드 아이콘 | simplefantasy Icon_Sword(틴트 60×60, 색 #EF7C59). 공격 버튼과 같은 그림이라 색을 달리했다 | 3119d2807ea7466e8e9056d0590a35cc | 위와 같음 | 위와 같음 |
| 보물 카드 아이콘 | simplefantasy Icon_Chest(60×60, 색 #DF9649) | 50baeda901af47d78bd8264f5b903d5b | 위와 같음 | 위와 같음 |
| 안식처 카드 아이콘 | simplefantasy Icon_Potion(틴트 60×60, 색 #0A4AA7) | 1d302b29bdce4e0ebf1ec903e363550c | 위와 같음 | 위와 같음 |
| 보물·안식처 NPC(방마다 무작위 1명, Weight 1) | 리나 npc/1010100.img | stand → b8c2435f7932499cb9e78cbc402e4399(animationclip 52×68) | 위와 같음 | 6단계 헤네시스 견본 아트 확정 때 사용자 |
| 보물·안식처 NPC(방마다 무작위 1명, Weight 1) | 마야 npc/1012101.img | stand → 166c21f165a442f9ad2eb6df8a75d435(animationclip 44×72) | 위와 같음 | 위와 같음 |
| 보물·안식처 NPC(방마다 무작위 1명, Weight 1) | 밍밍부인 npc/1012106.img | stand → c35aa5c9cee94ff48fbd3f2b001de5e5(animationclip 48×72) | 위와 같음 | 위와 같음 |

### 4단계 회차 3 에셋

상점 상품 그림·구매 소리와 전투 HUD 레드 메소 아이콘이다. 상품 그림(Q21)과 소리(Q22)는 2026-12-02, RED 코인(Q30)은 2026-12-04 사용자가 골랐고([4단계 Plan "회차 3 에셋"](Plans/4_StageRun.md#회차-3-에셋), ["회차 3-2 범위"](Plans/4_StageRun.md#회차-3-2-범위-2026-12-04-planner)), 2026-12-05 회차 3 V11 수락으로 "사용 예정"에서 옮겼다. 상점 NPC는 새 에셋 없이 [회차 2의 세 명](#4단계-회차-2-에셋)을 쓴다(Q20). V11 수락은 출시용 확정이 아니다.

- tester는 RED 코인을 확대하면 붉은 보석처럼 보인다고 관찰했다. 사용자는 V11에서 그대로 두었다.
- 소리 주소는 `https://mod-resource-search-images.dn.nexoncdn.co.kr/maplestory_world/{RUID}.ogg`다. 듣는 방법은 Plan에 있다.

| 용도 | 출처 | 키 → RUID | 임시 여부 | 확정 조건 |
| --- | --- | --- | --- | --- |
| 상점 빨간 포션 아이콘 | item/consume 02000000 iconRaw(sprite 28×28) | 234aca1a4ce946119b68e3717991e775 → `ShopItemData` IconRuid | **임시**. 회차 3 V11 수락(2026-12-05) | 7단계 UI 아트 확정 때 사용자 |
| 상점 검 아이콘 | 낡은 철검(sprite 28×28) | d0ff3ba326c74df4b81f37108d3cd2ce → 위와 같음 | 위와 같음 | 위와 같음 |
| 상점 방패 아이콘 | 멀쩡한 나무 방패(sprite 32×32) | 0f878cbbe2f9429293e6bcaa0f7428c7 → 위와 같음 | 위와 같음 | 위와 같음 |
| 전투 HUD 레드 메소 아이콘(회차 3-2, Q30) | RED 코인 item/etc/0431.img 04310088(sprite 28×28, 화면 32×32) | 4f659e2797414aa280b54187fccd1e5a → `ui/CombatScreen` `RunStatus/MesoRow/Icon` | 위와 같음 | 위와 같음 |
| 포션 구매 회복음(Q22) | `sound/item.img 02000000/Use`(빨간 포션 사용음, effect 0.52초) | 8206315ffeb7418fa4a70e927dcb2e5c → `ShopItemData` BuySound | **임시**. 회차 3 V11 수락(2026-12-05) | 출시용은 9단계 전 사용자 |
| 장비 구매 강화음(Q22) | `sound/game.img EnchantSuccess`(강화 성공음, effect 1.93초) | c638b287d5de4200aa9d2aca9593d76d → `ShopItemData` BuySound(검·방패) | 위와 같음 | 위와 같음 |
| 보물 방 강화 획득음 | 장비 구매 강화음과 같은 소리 | c638b287d5de4200aa9d2aca9593d76d → `TreasureRewardData` RewardSound(강화 두 행) | 위와 같음 | 위와 같음 |

## 교체됨 (쓰지 않음, 기록만)

| 용도(교체 전) | 교체 | 이전 RUID | 비고 |
| --- | --- | --- | --- |
| 조작 버튼 4개 이미지(ui/CombatScreen.ui, 회차 E 전) | 회차 E coder 3e29a35(2026-11-16)에서 위 simplefantasy 배경 e314c09b…와 Icon 자식으로 바꿈. 2026-11-19 사용자 V11 수락 | BtnAttack fa75318d112040f9a941da89ad5d2e53, BtnBack b5c63f01645645c095611f64b34078df, BtnGuard 9eff8b12dcde45ca989e9cd5a95e441c, BtnForward 83feab30f7744c629ecc1344e1c4e49b | 원본이 Docs/UIimg의 free-icon 이미지(sword·defence·left/right arrow)라는 것은 추정이다(RUID와 파일 대응 문서 없음). 버튼 엔티티 UUID·크기·위치·ButtonComponent는 바꾸지 않았다 |
| 가드 모션 sit(PlayerStateControl GUARD 시트) | 회차 E에서 alert로 바꿈(사용자 Q4 a, V11 수락) | 아바타 기본 동작이라 RUID 없음 | 기록만 |

## 보관 (지금 스폰하지 않음)

| 용도 | 출처 | 키 → RUID | 임시 여부 | 확정 조건 |
| --- | --- | --- | --- | --- |
| 일반 몬스터 주황버섯 모델(model://orangemushroom, 파일 `RootDesk/MyDesk/Models/Monsters/OrangeMushroom.model`·Name OrangeMushroom, 회차 C2 2026-11-08 수락. 회차 C 전에는 model://castleenemy로 머쉬맘 대신 쓰임) | 주황버섯 클립(팩은 미확인. "주황버섯" 팩 검색 결과 mob/9010026.img·mob/1210102.img·mob/2300102.img의 RUID와 다름) | stand → 96e955c1bf27415e84f96deea200a8f1(64×58), move → 6ad988b3ef6d4ceab3a504d300755a5b, jump → 94bbe2a7eb9c4f9caa10dd9de44ee860, hit → aec9504d5dc24aceb5646b79d30abad4, die → 65a2bfb039614f2e9e4ccc354340153d | 임시(일반 몬스터용 보관) | 6단계에서 주황버섯 공격 구성을 사용자가 정할 때 자원도 확정 |

## 사용 예정

### 5단계 회차 1 에셋

시작 화면과 영구 메소 아이콘, "준비 중" 잠금 표시다. 2026-12-05 사용자가 골랐다([5단계 Plan "에셋 후보"](Plans/5_GrowthSave.md#에셋-후보-2026-12-05-planner-사용자-선택-전), A1·B1·C1). 회차 1 V11 수락 뒤 "사용 중"으로 옮긴다. simplefantasy 부품은 리소스 API에 없어 썸네일이 없고, 회차 1 coder 스크린샷에서 처음 확인한다.

| 용도 | 출처 | 키 → RUID | 임시 여부 | 확정 조건 |
| --- | --- | --- | --- | --- |
| 시작 화면 패널(5단계 회차 1, A1) | simplefantasy Panel_04(500×360 Sliced, 색 #171F2D/90% 필수, 글자 #FFFFFF@25·#EEEDE8@30). 4단계 결과 화면과 같은 부품(4단계 WorkRecord 기록 + 현재 `ui/RunGroup`에서 메인 확인) | 6e8e561a4582462eaad762cb11d1f835 → 시작 화면 새 UI | **임시**. 2026-12-05 사용자 선택 | 7단계 UI 아트 스타일 확정 때 사용자 |
| 시작 화면 버튼 4개("던전 시작"·대장간·스킬 강화·프로필, A1) | simplefantasy Btn_W190_01(190×88 Sliced, 색 #FFFFFF, 글자 #FFFFFF@26, "던전 시작"은 크게 늘림). 결과 화면 버튼과 같은 부품(위와 같은 근거) | c2660e96661c4a6e8dc8eaa17eb0655c(눌림 3f1488d7416a4d62b3c4a6dc4042ad22) → 위와 같음 | 위와 같음 | 위와 같음 |
| 시작 화면 메소·레벨 칸(A1) | simplefantasy Tint_RoundRect_H54(100×54 Sliced, 색 입힘 마스크라 색 #000000/30% 필수, 글자 #FFFFFF@26 굵게. 원작 로비 골드 칸과 같은 부품) | b84c111b20d6446488c7cc75bd87c2b7 → 위와 같음 | 위와 같음 | 위와 같음 |
| 영구 메소 아이콘(B1). 레드 메소 RED 코인과 구분 | 금색 메소(sprite 28×24, item). 썸네일 https://mod-resource-search-images.dn.nexoncdn.co.kr/maplestory_world/02a489cccff24a139a6c3582a5871f58.png | 02a489cccff24a139a6c3582a5871f58 → 시작 화면 메소 칸·결과 화면 "이번 판 메소" | 위와 같음 | 7단계 UI 아트 확정 때 사용자 |
| "준비 중" 잠금 표시(C1). 대장간·스킬 강화·프로필 버튼 | 버튼 색 #757575로 어둡게(원작 로비 잠금 방식) + simplefantasy Icon_Lock(틴트 40×40, 문서 60×60, 색 지정 필요 #FFFFFF 또는 #EEEDE8) + "준비 중" 글자 | c506125bbc8b4de693fb15de56eb559f → 시작 화면 잠금 버튼 | **임시**. 회차 2·3에서 해당 버튼을 열면 그 버튼의 잠금은 뺀다 | 위와 같음 |

## 후보 (쓰지 않음, 기록만)

| 출처 | 내용 |
| --- | --- |
| mob/6130101.img(머쉬맘) 나머지 | attack1·skill1·attack1 이펙트·효과음 5종은 2026-11-05 사용자 지시로 "사용 예정"(회차 D)으로 옮겼고, 2026-11-16 회차 D V11 수락으로 "사용 중"(회차 D 에셋)이 됐다 |
| 1칸 공격 점프음 후보(2026-11-10 D-Q10, 2026-11-16 D-Q13으로 쓰지 않음, [Plan §22.17.4](https://github.com/kkachi123/MapleWorldProject/blob/5efe005d4bd5bf45453e52f6ff692780b3b63135/Docs/ProjectSkill/Engineering/Plans/2_CombatCore.md)) | 머쉬맘 팩 밖, 원본 이름 없음(2026-11-10 msw-search 래퍼 `getResourcesBatch` 확인). 35ee15e50b17410093e768c33f7f76d6(effect, mob, 0.287초, 1b41f29~f78bab5 동안 기본값으로 들어 있었음), 64c83d144b5d46ffa6d460ca61a66f1d(effect, etc, 0.862초), 09df85566b984d72b97c7aa9860c4b18(effect, etc, 1.254초). 사용자가 player 점프음(a49c4b39…)을 골라 셋 모두 쓰지 않는다 |
| 좀비 머쉬맘 mob/6300005.img·mob/2400572.img, 블루 머쉬맘 mob/8645261.img·mob/8220007.img | 다른 보스 후보로만 기록 |
| 주황버섯 팩 mob/1210102.img | stand a95cfed2c8fe4d2cb64cbb62db051f92, move 8257566e41aa4234929e81c6c2dab2e4, jump 6df12df0c9ce4caea61385606a4d40d3, hit1 5ebbdaf503964f3e87de155d16650805, die1 dddbe2f162184ec89add7440da56eb75 |
| 회차 E 조작 버튼 테마 simplefantasy(메이플슬래시, msw-ui-kit)에서 고르지 않은 부품, [Plan §24](https://github.com/kkachi123/MapleWorldProject/blob/5efe005d4bd5bf45453e52f6ff692780b3b63135/Docs/ProjectSkill/Engineering/Plans/2_CombatCore.md) | 2026-11-06 사용자 선택으로 배경 e314c09b…·Icon_Sword·Icon_Arrow_Down·Icon_Arrow_L·Icon_Arrow_R는 위 "회차 E 에셋"(사용 중, 2026-11-19 V11 수락)으로 옮겼다. 남은 후보: 눌림 스프라이트 4eed2985436c4007890c3314c4d42dc0(SpriteSwap 안, 고르지 않음), Icon_Arrow_Up 21a4739b4d654e51810c638f273d9c54(아이콘 안 1, 고르지 않음), ↓ 대안 Icon_Triangle_Down 0c2db2ad2c694210ba492d0ab060b5e7(틴트, 기록 20×20). 사용자가 V11에서 ↓ Icon_Arrow_Down을 수락해 ↓ 대안은 묻지 않았다. 화면 적합성 미확인 |
| ~~회차 E가 바꿀 현재 조작 버튼 이미지~~ | → 2026-11-19 위 "교체됨"으로 옮겼다 |
| 회차 E 가드 이펙트·소리 후보(스킬 팩, 2026-11-06 msw-search 재확인) | 로얄 가드 skill/5100.img/skill/51001006의 effect 318a4662…·소리 605da1fc…는 2026-11-06 사용자 선택으로 "사용 예정 (회차 E)"로 옮겼고 2026-11-19 V11 수락으로 위 "회차 E 에셋"(사용 중)이 됐다. 남은 후보(고르지 않음): 로얄 가드 강화 skill/40000.img/skill/400004230: effect a6c32468ecc14665baf9c056cfabae0c(138×156, 8프레임), effect_ple pre 0f93a8d6560547ddab87b8a0eb387e19·loop 12c03f6ac9374b5a91d993f09384c113·end f75c5a210fd24430b9e4a1122b6f82c8, 소리 6416b7d7c92148bfa05835e6b7aee9b0. 파워 가드 skill/800033.img/skill/80003317: effect af4e6abe766e4970a0e90aca58c6cc1c(64×85, 12프레임), effect0 a15d331295524094a9b1096df300022c, affected 1838b57cb0314900bc00b690580f8f36. 모습·크기 미확인 |
| 4단계 회차 2 카드 아이콘 미선택 후보(2026-11-30 msw-search, 사용자가 A 묶음 선택) | 전투 B1 영웅의 글라디우스 8dc53a706b0f4d16947870f96153ddb8·B2 화려한 검 ca56486c7c394341b8e845653fb8ed73·B3 낡은 철검 d0ff3ba326c74df4b81f37108d3cd2ce, 보물 B4 보물상자(매직박스) 20724aa0526d4f6cba6a9695a07e1126·B5 해적왕의 보물상자 c57ec2e68acf4c3ab6213052d1a78bbc·B6 이름 없는 상자류 a35c8fabe25e462f8750acadb2ffbf02, 안식처 B7 빨간 포션 234aca1a4ce946119b68e3717991e775·B8 두근두근 하트 68c0d452563e464d9ac306f3bd938166. 모두 sprite(item) 28~80px. 모습 미확인. B3·B7은 2026-12-02 회차 3 상점 아이콘으로 골라 위 "사용 예정"에 있다 |
| 4단계 회차 3 상점 미선택 후보(2026-12-02 msw-search, 사용자 Q15·Q20·Q21) | NPC 칼 npc/1011000.img stand f0c72788df4844c794e04cc9d1b19732(52×68), 도로 npc/1012122.img stand aa930f7022d7419fab0dc3d040ef5beb(92×84). 강인함의 목걸이 d3189fd747394a7586f582edae00c3eb(32×28). simplefantasy Icon_Equip 1fb08f89a470402bad82e82323082d5f. 모습 미확인 |
| 4단계 회차 3-2 레드 메소 아이콘 미선택 후보(2026-12-04 msw-search·simplefantasy, 사용자 Q30에서 RED 코인 선택) | 금색 메소 02a489cccff24a139a6c3582a5871f58(28×24), 은색 메소 9a8432ee58654e75b5c6e3c984ca9efd(24×24), 브론즈 메소주머니 94b7d89e2f514e269e04250dd4b7d989(32×32), simplefantasy Icon_Cash 5f8c0b0183924ce9bdf49eb24c19d410(단색, 물들임 필요)·Icon_Gold 9b8936f08455493ab28cf7333b33fcbc. 모습 미확인 |
| 4단계 회차 3 소리 미선택 후보(2026-12-02 msw-search, 사용자 Q22에서 P1·E1 선택) | 모두 effect. 포션 P2 힐 적중음 4b30c20fe39447409fd6a13d5a792669(0.52초), P3 "회복" 스킬 11a23310ff6341c08fb1d379be6d61de(1.80초). 장비 E2 `05069000/resultGood` dc5dfd9b011f46cf81c9eff86b1bd320(1.20초), E3 "장신구 강화" c7ca19d16086461cbe4714da72bd873c(2.82초). 실패음 F2 `sound/farmse.img 17` 174d501eccd04eadbd6c6411d4ade7e7(0.89초, 실패음은 넣지 않음). planner는 듣지 못했다 |
