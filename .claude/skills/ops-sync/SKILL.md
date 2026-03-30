---
name: ops-sync
description: Supabase DB에서 에이전트·파이프라인·작업·dispatch·리더보드 데이터를 추출하여 data/ 하위 JSON으로 동기화하고 harness-ops 레포에 커밋한다. agent, pipeline, task, leaderboard, dispatch 요청 시 사용한다.
user-invocable: true
argument-hint: "[agents|pipelines|tasks|dispatch|leaderboard|all]"
allowed-tools: Read, Write, Edit, Bash, Glob, Grep
---

# Ops Sync

helix-co Supabase DB → harness-ops/data/ JSON 동기화.

## 실행 절차

### Step 1: 대상 파악

`$ARGUMENTS`에서 동기화 대상을 파악한다.
인수 없으면 → `all` 로 처리한다.

### Step 2: 데이터 추출

helix-co의 Supabase에서 해당 테이블 데이터를 조회한다.

| 대상 | Supabase 테이블 | 출력 파일 |
|------|----------------|----------|
| agents | agents, departments | data/agents.json |
| pipelines | pipelines, pipelineRuns | data/pipelines.json |
| tasks | tasks | data/tasks.json |
| dispatch | dispatchStatus, pipelineRuns | data/dispatch.json |
| leaderboard | agents (XP, level, tier 정렬) | data/leaderboard.json |

### Step 3: JSON 생성

각 출력 파일의 `summary` 섹션을 집계하고 상세 목록을 채운다.
`data/meta.json`의 `last_sync`를 현재 시간으로 갱신한다.

### Step 4: 커밋·푸시

```bash
git add data/
git commit -m "sync: <대상> 동기화 (<날짜>)"
git push origin main
```
