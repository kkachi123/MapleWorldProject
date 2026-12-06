# Maker MCP 도구가 목록에서 사라짐 (2026-12-06)

- 상태: 해결 대기
- 멈춘 작업: run 20261206-stage5-r2 · coder · 5단계 회차 2(R23~R32) 구현 도중
- Maker 마지막 상태: 마지막 호출 기준 편집 모드(Play 아님). 열린 맵은 `title`이다. coder가 R24 시험 때 `set_map title`을 했고 map01로 되돌리지 못했다. Play 2회는 모두 Stop으로 끝났다.
- 남은 변경: 커밋하지 않은 미완성 제품 변경이 있다.
  - 끝난 것: VillageData·VillageCatalog·VillageEntry 새 파일, map/title.map 새 파일, RunManager·RunCatalog·RunScreenController·GrowthSaveConfig 수정
  - 남은 것: StartScreenController 재작성, StartGroup 재구성, title 맵 컴포넌트, HP바·입력 재탐색, 검증
  - `ui/` 5개 파일은 Maker 재저장(displayOrder 한 칸씩 이동)이다.
  - map01은 바뀌지 않았다(SHA-256 7c573c0e…f278).

## 증상
- Maker MCP 도구(`maker_run_command`·`maker_get_current_map`·`maker_refresh_workspace`·`maker_execute_script`·`maker_console_logs` 등)가 메인과 coder 양쪽 도구 목록에서 사라졌다.
- coder가 ToolSearch로 한 번 다시 찾았지만 "No matching deferred tools found"였다.
- 직전에 사용량 한도로 작업이 한 번 끊겼다(알려진 사례 G).

## 원인
- 확인된 사실: 도구 목록에서 msw-maker-mcp 서버 도구가 빠졌다. 오류 응답 문구는 받지 못했다.
- 추정: Maker가 종료됐거나, Maker MCP 연결이 끊겼다(알려진 사례 B).

## 직접 해결 방법
1. MapleStory Worlds Maker가 켜져 있는지 확인하고, 꺼져 있으면 실행해 이 프로젝트 월드를 연다.
2. Maker가 Play 중이면 Stop을 누른다. 열린 맵은 `title`이어도 괜찮고, AI가 확인 후 맞춘다.
3. 그래도 도구가 돌아오지 않으면 Claude 앱의 커넥터 화면에서 msw-maker-mcp를 다시 연결하거나 새 세션을 시작한다.

## 해결 확인
- 사용자 확인: Maker 창에 이 프로젝트 월드가 열려 있고 편집 모드다.
- 재개 시 AI 확인:
  - `maker_get_world_info` → worldId `970621b29ba945369d3dc8e90c301186`
  - `maker_get_current_map` → mode `edit`, 맵은 `title` 또는 `map01`
  - 그다음 coder가 `maker_refresh_workspace`를 호출하고 남은 구현을 이어 간다.

## 재개 요청 문장
"Maker 다시 켰어. 확인하고 회차 2 이어서 진행해줘."
