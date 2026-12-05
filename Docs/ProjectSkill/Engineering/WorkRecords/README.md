# WorkRecords — 이 프로젝트의 임시 작업 기록

개발·QA·리뷰의 실행 내역과 이어하기 정보를 보관한다. 팀의 인계·권한·공유 파일/Maker 사용 규칙은 [ChatRoles 운영 규칙](../../ChatRoles/README.md)을 따른다. 계획서 작성 원칙과 작업 기록 양식은 분리한다.

## 위치·편집

- 파일명: {FeatureKey}WorkRecord.md. 같은 작업의 개발·QA 기록은 한 파일을 순차 사용한다.
- coder는 개발 절, tester는 QA 절, reviewer는 리뷰 절, 메인 조율 채팅은 감독·인계 절을 갱신한다. 다른 역할의 진행 중 편집을 덮어쓰지 않는다.
- 목표·승인 범위·완료 기준은 [Plans](../Plans/README.md), 현재 결과는 [Features](../Features/README.md)에 둔다.
- 기록은 재개에 필요한 상세 정보만 남긴다. 전체 채팅·콘솔·해시의 자동 보관소나 사용자 포트폴리오 원고가 아니다.

실행별 [.pipeline run](../../../../.pipeline/README.md)은 이 기록의 각 절을 링크하고 상태만 관리한다. 개발·QA·리뷰 전문을 run에 중복 작성하지 않는다. 기존 기록은 그대로 유지하고 새 실행의 독립 검사와 구분한다.

## 작성 틀

```markdown
# {FeatureKey} — 임시 작업 기록

- 연결 Plan:
- 상태·갱신일:
- 삭제 조건: {해당 범위 완료·필요 결과/미완료 추적 이관·링크 정리}

## 현재 재개 지점
{마지막 상태·다음 행동·남은 차단 조건}

## 역할 간 인계
- 인계일·다음 담당·사용자가 승인한 범위:
- 대상 Plan/요구 ID·변경 파일/버전:
- 이미 확인한 조건·미확인:
- 다음 행동:
- Maker 최종 관찰 모드·담당·사용 종료 여부:

## 감독·인계 기록
{확인 시점·담당 채팅/역할·사용자 승인 범위·전달 여부·최근 결과·다음 담당}

## 개발 기록
{날짜·실제 변경·실패·폐기한 시도·기본 검증·남은 문제}

## QA 기록
{ID·주체·버전·맵/공간·초기 조건·순서/횟수·기대/실제·근거·판정·영향·재검증}

## 리뷰 기록
{검토 버전·요구/결함 ID·READY/CHANGES_REQUIRED/WAITING/STOP·근거·다음 담당·사용자 판단}

## 완료 시 이관할 내용
{Features의 짧은 결과, Plans의 미완료 추적, 실제 사용자 피드백}
```

Maker 담당 기록은 자동 잠금 장치가 아니다. 과거 모드를 현재 사용권/접속 상태로 간주하지 않는다. PASS / FAIL / 미실시 / 기획 확인 필요를 구분하고 기존 실패를 덮어쓰지 않는다.

## 수명

작업 중 필요한 실패·검증·버전·다음 행동은 유지한다. 사용자 확인 등 전체 작업 범위가 남으면 삭제하지 않는다. 완료 후 현재 동작·사용자 피드백·짧은 결과만 Features에 반영하고, 미완료 항목은 유지할 Plans에 연결한다. 링크를 정리한 뒤 임시 파일을 삭제한다. 상세 원장을 Features에 복사해 영구 보존하지 않는다. README는 운영 지침으로 유지하며 공개용 시연 자료는 별도로 보관한다.

## 현재 기록

- MovementInput: 2026-10-20 V08 수락으로 완료·이관해 임시 기록을 정리했다. 현재 결과는 [1단계 Feature](../Features/1_MovementInput.md).
- CombatCore(2단계 원본): 2026-11-19 사용자 결정으로 2단계 완료, "링크 정리 후 삭제"로 임시 기록을 정리했다(정리됨). 원문은 기준 커밋 5efe005의 [CombatCoreWorkRecord](https://github.com/kkachi123/MapleWorldProject/blob/5efe005d4bd5bf45453e52f6ff692780b3b63135/Docs/ProjectSkill/Engineering/WorkRecords/CombatCoreWorkRecord.md)·[2단계 Plan](https://github.com/kkachi123/MapleWorldProject/blob/5efe005d4bd5bf45453e52f6ff692780b3b63135/Docs/ProjectSkill/Engineering/Plans/2_CombatCore.md). 현재 결과는 [2단계 Feature](../Features/2_CombatCore.md), 남은 추적은 [2단계 후속 계획](../Plans/CombatCore.md).
- CombatCore 후속 처리: 2026-11-19 시작한 2단계 후속 처리(FU) 회차 기록. 후속 회차 1·2 모두 종료(2026-11-20, 회차 2 reviewer READY·사용자 V11 수락) 뒤 사용자 결정 "링크 정리 후 삭제"로 임시 기록과 run(20261119-combatcore-followup)을 정리했다(정리됨). 원문은 기준 커밋 a9863ca의 [CombatCoreWorkRecord](https://github.com/kkachi123/MapleWorldProject/blob/a9863cae5d93ff1abc467775d2a7ec36ca2588c5/Docs/ProjectSkill/Engineering/WorkRecords/CombatCoreWorkRecord.md)·[run](https://github.com/kkachi123/MapleWorldProject/blob/a9863cae5d93ff1abc467775d2a7ec36ca2588c5/.pipeline/20261119-combatcore-followup/run.md). 파일 이름은 같지만 위 2단계 원본(5efe005)과 다른 기록이다. 현재 결과는 [2단계 Feature](../Features/2_CombatCore.md), 남은 추적은 [2단계 후속 계획](../Plans/CombatCore.md).
- [CombatFoundation](CombatFoundationWorkRecord.md): [기존 후속 확인 Plan](../Plans/CombatFoundation.md) 재개 근거.
- BattleResult(3단계): 회차 1(2026-11-28)·회차 2(2026-11-29) 모두 READY — 사용자 V11 수락. 2026-11-29 사용자가 3단계를 완료로 판정하고 "삭제·고정 링크"로 정해 임시 기록과 run(20261120-stage3-battle-result)을 정리했다(정리됨). 원문은 기준 커밋 44f53e6의 [BattleResultWorkRecord](https://github.com/kkachi123/MapleWorldProject/blob/44f53e61ed80bf0515b3154982c3dca607dab750/Docs/ProjectSkill/Engineering/WorkRecords/BattleResultWorkRecord.md)·[run](https://github.com/kkachi123/MapleWorldProject/blob/44f53e61ed80bf0515b3154982c3dca607dab750/.pipeline/20261120-stage3-battle-result/run.md). 현재 결과는 [3단계 Feature](../Features/3_BattleResult.md), 남은 추적은 [3단계 Plan](../Plans/3_BattleResult.md#추적).

- [StageRun](https://github.com/kkachi123/MapleWorldProject/blob/54d4bfd7abe661daef6a152f3c910dbd3f5241bb/Docs/ProjectSkill/Engineering/WorkRecords/StageRunWorkRecord.md)(4단계): 회차 1(2026-11-30)·회차 2(2026-12-02)·회차 3(2026-12-05) 모두 READY — 사용자 V11 수락이다. 2026-12-05 사용자가 4단계를 완료로 판정했다(조건부 회차 4는 열지 않음). 필요한 결과·근거는 [4단계 Feature](../Features/4_StageRun.md)와 [4단계 Plan](../Plans/4_StageRun.md)으로 옮겼다. 기록과 run은 2026-12-05 사용자 결정("정리하기")으로 삭제했다(정리됨). 위 링크와 [run](https://github.com/kkachi123/MapleWorldProject/blob/54d4bfd7abe661daef6a152f3c910dbd3f5241bb/.pipeline/20261129-stage4-run/run.md)은 기준 커밋 54d4bfd의 원문이다.

최신 상태는 각각의 Plan/WorkRecord를 확인한다. 파일 삭제·단계 전환 시 이 목록과 ChatRoles의 연결도 정리한다.
