# Operations Department

에이전트 운영·파이프라인 실행·작업 추적·게이미피케이션 데이터 관리.

## 데이터 흐름

```
harness-ops/data/ → GitHub Raw API → helix-co /api/ops → Dashboard Pages
```

## 라우팅

→ `routing.md`

## 출력 규칙

- 모든 출력은 `data/` 하위 JSON 파일로 저장
- `meta.json`의 `last_sync` 필드를 항상 갱신
- helix-co의 `/api/ops` 라우트가 1시간 ISR 캐싱으로 서빙
