---
tags: [cheonahn, server, statemachine]
---

# 서버 상태 머신 (`src/server/store.ts`)
---

← [[00-개요]]  |  관련 코드: `src/server/store.ts`(1462줄), `store.test.ts`


> 이 문서는 개발자 대상 문서다. `tournamentStore`는 대회 전체 상태를 관리하는 서버 프로그램의 심장부이며, 이 파일을 수정하기 전에는 반드시 이 문서를 먼저 읽어야 한다. 기획자·운영자는 이 문서를 전부 이해할 필요는 없지만, "왜 버튼을 눌러도 딱 1.5초 정도 텀이 있는지" 같은 현장 체감을 코드 레벨에서 확인하고 싶다면 3절을 참고하면 된다.



## 1. 보유 상태

`tournamentStore`는 서버 프로세스 안에 **딱 하나만 존재하는 싱글턴**이며, 대회 전체 상태를 담고 있는 유일한 기준점(single source of truth)이다.

| 필드 | 내용 |
| --- | --- |
| `athleteRoster` / `judgeRoster` / `athleteSource` | 현재 선수·심사위원 명단, 명단 출처(`seed` 또는 `pocketbase`) |
| `snapshot: TournamentSnapshot` | 대회 전체 상태(`TournamentSnapshotData`) + `history`(되돌리기 깊이) + `serverNowMs` |
| `io: SocketServer \| null` | `attach()`로 `server.ts`에서 1회 주입 |
| `repository: TournamentStateRepository \| null` | 영속화 백엔드 ([[10-PocketBase 데이터베이스]]) |
| `mutationQueue: Promise<void>` | **직렬 큐** — 모든 변경 핸들러가 이 큐를 거쳐야 함(`enqueueMutation`). 동시에 여러 소켓 이벤트가 와도 단일 쓰기자(single-writer)를 보장 |
| `pendingRoundClose: PendingRoundClose \| null` | 진행 중인 "라운드 종료" 디바운스 작업 (3절 참고) |
| `judgeStageSelections` | 심사위원의 **아직 확정 안 된** 실시간 선택값. `Map<stageSurfaceKey, Map<judgeId, JudgeStageRoundScore[]>>`. **서버 메모리에만 존재 — PocketBase에 저장되지 않고, 스냅샷 브로드캐스트에도 포함되지 않는다.** |



## 2. `handleControlCommand` 처리 흐름

대부분의 명령은 공통 래퍼 `applyForwardMutation`을 통과한다: 변경 전/후 스냅샷을 찍고 → `repository.commitMutation()`으로 이력 기록 + 현재 상태 저장 → `publish()`로 전체 소켓에 브로드캐스트.

예외적으로 다르게 처리되는 3그룹:

1. **`ADVANCE_ROUND`** — 디바운스 없이 라운드 포인터를 즉시 이동.
2. **`REVEAL_RESULT` / `FORCE_LOCK_ROUND` / `REVEAL_ROUND`** — 셋 다 `requestRoundClose('reveal')`로 매핑되는 별칭. 3절 "라운드 종료 디바운스" 참고.
3. **`UNDO_LAST_ACTION` / `REDO_LAST_ACTION`** — 레포지토리의 undo/redo 스택을 직접 조작.

`RELOAD_ROSTER`는 `store.ts`의 switch 안에 없다 — `server.ts`의 소켓 핸들러가 먼저 가로채서 선수 소스를 다시 읽어온 뒤 `tournamentStore.handleRosterReload()`를 호출하고, 그 내부에서 `applyForwardMutation('RELOAD_ROSTER', ...)`을 탄다.

### 명령별 상세 (요약, 전체 목록은 [[03-실시간 통신 프로토콜]])

- **`START_ROUND`** → `startRound()`: 라운드가 `READY`여야 함. 첫 무브 전이면 `seedPairCheckPassed`가 필요. 라운드를 `JUDGING`으로, `openCycle` 1 증가.
- **타이머 명령들** → `RoundState.timerStartedAtMs`/`timerRemainingSeconds`/`activeTimerSide` 변경. 남은 시간은 저장이 아니라 **읽을 때마다 계산**(`captureActiveTimer`): `max(0, remaining - elapsed)`. ([[03-실시간 통신 프로토콜]]의 "서버-권위 타이머" 참고)
- **`REOPEN_ROUND`** → `reopenRound()`: 가장 복잡한 로직 중 하나. 현재 라운드가 CLOSED/LOCKED면 그 라운드를, 아니면(현재가 아직 손 안 댄 후속 라운드라면) 이전 라운드를 다시 연다. 이후의 정규 라운드는 리셋하고, 자동 생성됐지만 아직 손 안 댄 타이브레이크 라운드는 폐기한다.
- **`NEXT_MATCH`** → `nextMatch()`: 현재 스테이지에서 다음 미완료 매치로 `activeMatchId` 이동.
- **`ADVANCE_PHASE`** → `advancePhase()`: 현재 스테이지의 모든 매치가 `COMPLETE`여야 함. `domain.buildNextPhaseMatches`로 다음 스테이지 매치 생성. `FINAL`→`COMPLETED`로 대회 종료.
- **오버레이/미러 토글류** → 단순 불리언 플래그 변경 후 전체 브로드캐스트.
- **사전설정류**(`SET_BATTLE_MODE`/`SET_SIGNAGE_ASPECT`/`SET_INCLUDE_BRONZE_MATCH`/`VALIDATE_SEED_PAIRS`) → `canChangeTournamentSetup()`(모든 매치 READY & openCycle=0)로 게이팅. `SET_BATTLE_MODE`는 `createInitialSnapshot(...)`으로 스냅샷 전체를 재생성.
- **`RESET_TOURNAMENT`** → 배틀모드/3·4위전 여부/화면비는 유지한 채 스냅샷 전체 재생성.
- **`DEV_GOTO_*`** → `ensureDevelopmentMode()`로 보호(운영 환경이면 예외). 이전 스테이지를 자동 완료(항상 RED 승리 처리)시켜 특정 단계로 즉시 점프하는 테스트용 단축 명령.



## 3. 라운드 종료 디바운스 (비직관적이라 특히 중요)

`requestRoundClose` / `maybeFinalizePendingRoundClose` (store.ts:795-947):

- `REVEAL_RESULT`/`FORCE_LOCK_ROUND`/`REVEAL_ROUND` 중 하나가 오면, 즉시 확정하지 않고 `deadlineMs = 지금 + 1500ms`로 `pendingRoundClose`를 세팅하고 타이머를 건다.
- 모든 심사위원의 판정 소스가 이미 도착했다면(`hasRoundDecisionSource` — 정식 제출 또는 `judgeStageSelections`의 실시간 값 중 하나라도 있으면 인정) 1.5초를 기다리지 않고 즉시 확정된다.
- 확정 시점에 `finalizeRoundForReveal`(store.ts:1037-1069)이 각 심사위원의 마지막 sync 값을 `round.submissions`/`submissionSideScores`로 정식 반영한다. 한 번도 응답하지 않은 심사위원은 50/50(무승부) 값으로 합성된다.
- 서버는 `judge:battle-flush` 이벤트를 이 시점에 내보내지만(`emitRoundFlush`), **현재 어떤 클라이언트도 구독하지 않는다** → [[13-알려진 이슈 및 기획 문서와의 괴리]].

**왜 이 1.5초가 존재하는가**: 단순히 이론적인 네트워크 지연 대비용이 아니라, 2026년 6월 19일 실제 행사에서 벌어진 문제를 고치기 위해 도입된 안전장치다. 관제 화면과 심사위원 화면, 전광판 화면이 전부 같은 상태를 실시간으로 공유하는 구조([[01-시스템 아키텍처]] 참고)이다 보니, 운영자가 "결과 공개"를 누르는 순간과 심사위원이 마지막 선택을 누르는 순간이 아슬아슬하게 겹치면 그 선택이 반영되지 못하는 문제가 있었다. 이 1.5초 유예는 그 문제를 완화하기 위해 `cheonahn_0620` 버전에서 추가된 것이다. 자세한 경위는 [[13-알려진 이슈 및 기획 문서와의 괴리]] 참고.



## 4. 채점 처리 — 실제로 살아있는 경로 vs 죽은 경로

- **살아있는 경로**: `handleJudgeStageSelectionSync` (store.ts:214-246) — 심사위원 클릭마다 `judgeStageSelections`(휘발성 맵)에 값만 저장. `RoundState`를 직접 건드리지 않고, 이력(history)에도 남지 않는다.
- **죽은 경로(레거시, 여전히 구현·테스트는 존재)**: `handleBattleSubmit`, `handleStageBattleSubmit` — 심사 패드 UI가 더 이상 호출하지 않음.
- 이 죽은 경로는 6월 19일 행사에서 발견된 문제를 고치기 위해 6월 20일에 채점 흐름 전체를 다시 설계하면서 남겨진 것이다. 자세한 배경은 [[13-알려진 이슈 및 기획 문서와의 괴리]] 참고.



## 5. 영속화 & 브로드캐스트

- `applyForwardMutation`은 변경마다 `repository.commitMutation()`을 **동기적으로**(fire-and-forget 아님) 호출한다 — `tournament_history`에 감사 로그 1행(변경 타입, 요약, 전/후 스냅샷, 버전) + `tournament_state`(현재 스냅샷 + undo/redo 이력ID 스택) 갱신.
- Undo/Redo는 이 스택을 따라 스냅샷을 되돌리며, 이 자체도 새 이력 행(`mutationType: 'UNDO'|'REDO'`)을 남긴다.
- 성공한 모든 변경 후 `publish()` → `io?.emit('snapshot', this.getSnapshot())` — **룸 분리 없이 전체 브로드캐스트** ([[03-실시간 통신 프로토콜]]).



## 6. 관련 문서

- [[03-실시간 통신 프로토콜]]
- [[04-대회 도메인 규칙]]
- [[06-심사위원 패드]]
- [[10-PocketBase 데이터베이스]]
- [[13-알려진 이슈 및 기획 문서와의 괴리]]
