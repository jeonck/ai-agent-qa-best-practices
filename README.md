# AI 에이전트 시대의 QA — 테스트 모범사례 2026

QA 관점에서 조사한 AI 에이전트 환경 테스트 모범사례와 최신 동향을 가시성 있는 단일 페이지 문서로 정리한 레포입니다.

- 라이브 문서: https://jeonck.github.io/ai-agent-qa-best-practices/
- 조사 기준일: 2026-12-18
- 참조: [@choi.openai Threads](https://www.threads.com/@choi.openai/post/DhGGQ3mI-eT) — Addy Osmani "Testing for coding agents" 정리

## 내용

1. 최신 동향 — 도입은 넓고 검증은 얕다 (World Quality Report 2025-26, LangChain State of Agent Engineering)
2. 패러다임 전환 — 출력 검사에서 결과·궤적 검사로
3. 코드 검증 피라미드 6단계 — Types/Lint/Build부터 TLA+까지 (클릭 가능한 인터랙티브 다이어그램)
4. 에이전트 Eval 설계 — 실제 실패 20~50개, 채점기 순서, pass@k vs pass^k 계산기, CI 게이트
5. 도구·MCP 계약과 카오스 테스트
6. 보안 QA — OWASP Agentic Top 10 기반 레드팀
7. 운영 QA — OpenTelemetry GenAI 관측성, 온라인 평가, 감사
8. 실전 구축 — E2E 7단계와 훅
9. QA 체크리스트와 30·60·90 로드맵

## 구조

- `index.html` — 단일 파일 정적 페이지 (외부 의존성은 Google Fonts뿐). 영어 기본, 상단 한국어/English 토글 지원 (`?lang=ko`로 한국어 직접 열기 가능)
