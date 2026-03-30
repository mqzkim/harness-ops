# harness-ops

AI 에이전트 운영 부서 데이터 저장소.

## 구조

```
harness-ops/
├── .claude/           # harness-infra 기반 라우팅·스킬
├── data/
│   ├── meta.json      # 부서 메타 (동기화 시간, 버전)
│   ├── agents.json    # 에이전트 목록 및 상태
│   ├── pipelines.json # 파이프라인 목록
│   ├── tasks.json     # 작업 현황
│   ├── dispatch.json  # 활성 dispatch & circuit breaker
│   └── leaderboard.json # 에이전트 순위
└── config/
    └── department.json # 부서 설정 (색상, 스코프, 페르소나)
```

## 연계

```
Supabase DB → ops-sync skill → harness-ops/data/ → helix-co /api/ops → Dashboard
```

## helix-co 대시보드 페이지

| 페이지 | 경로 | 데이터 파일 |
|--------|------|-----------|
| Agent Office | /office | agents.json |
| Pipelines | /pipelines | pipelines.json |
| Tasks | /tasks | tasks.json |
| Monitor (dispatch) | /monitor | dispatch.json |
| Leaderboard | /leaderboard | leaderboard.json |
