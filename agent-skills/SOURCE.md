# 출처 (agent-skills)

- 원본: https://github.com/addyosmani/agent-skills → `agent-skills/`
- 복사 시점 커밋: `57d90c8b288b6d87787e6451f24af6e095ef4488` (2026-12-02, "chore(release): bump plugin manifests to 0.6.19")
- 기준 버전: plugin.json `0.6.19`
- 라이선스: MIT (Copyright (c) 2025 Addy Osmani)
- 홈페이지: https://skills.addy.ie
- 설치 명령(원본 그대로): `npx skills add addyosmani/agent-skills` (전체 26개), 개별은 `--skill <이름>`
- Claude Code 플러그인으로 설치: `/plugin marketplace add addyosmani/agent-skills` → `/plugin install agent-skills@addy-agent-skills`
- 복사 범위: `.git`만 제외하고 원본 저장소 전체(`README.md`, `skills/`, `agents/`, `commands/`, `references/`, `docs/`, `hooks/`, `scripts/`, `evals/`, `plugin.json`과 각 호스트 설정 폴더 포함)

## 담긴 스킬 26개 (`skills/<이름>/SKILL.md`)

| 스킬 | 하는 일 |
|---|---|
| `using-agent-skills` | 어떤 스킬을 언제 쓸지 고르는 진입점 |
| `interview-me` | 원하는 것을 한 번에 한 질문씩 캐내는 요구사항 심문 |
| `idea-refine` | 거친 아이디어를 발산·수렴으로 다듬기 |
| `spec-driven-development` | 코드 전에 스펙 작성 |
| `planning-and-task-breakdown` | 스펙을 순서 있는 작업으로 분해 |
| `incremental-implementation` | 얇고 검증 가능한 단위로 조금씩 구현 |
| `constraint-driven-development` | 품질 기준을 문서로 못 박고 조용한 하향을 차단 |
| `doubt-driven-development` | 비자명한 결정마다 새 컨텍스트의 적대적 검토 |
| `source-driven-development` | 모든 구현 판단을 공식 문서에 근거시키기 |
| `test-driven-development` | red-green-refactor 루프 강제 |
| `debugging-and-error-recovery` | 체계적 근본원인 디버깅 |
| `code-review-and-quality` | 다축(multi-axis) 코드 리뷰 |
| `code-simplification` | 동작 유지하며 단순화 |
| `context-engineering` | 세션 시작 시 에이전트 컨텍스트 최적화 |
| `api-and-interface-design` | API·모듈 경계 설계 |
| `frontend-ui-engineering` | 접근성·반응형 프로덕션 UI 구축 |
| `accessibility-engineering` | WCAG 2.2 AA 감사·수정 |
| `browser-testing-with-devtools` | Chrome DevTools MCP로 실제 브라우저 테스트 |
| `performance-optimization` | 프론트·백엔드·쿼리·DB 성능 최적화 |
| `security-and-hardening` | 취약점 감사·하드닝 |
| `observability-and-instrumentation` | 로그·메트릭·트레이스 계측 |
| `ci-cd-and-automation` | CI/CD 파이프라인 구성 |
| `git-workflow-and-versioning` | 커밋·브랜치·릴리스 규칙 |
| `documentation-and-adrs` | 문서·ADR 기록, 문서 드리프트 감지 |
| `deprecation-and-migration` | 구 시스템·API 폐기와 이전 |
| `shipping-and-launch` | 프로덕션 배포·런치 준비 |

## 쓰는 법

원본은 Claude Code·Codex·Gemini CLI·OpenCode 등 여러 호스트용 설정(`.claude/`, `.codex-plugin/`, `.gemini/`, `.opencode/`, `.agents/`)을 함께 담은 플러그인 배포본이다. 이 저장소는 보관용 사본이므로, 실제로 설치해 쓰려면 위 `npx skills add` 또는 `/plugin marketplace` 명령으로 원본에서 설치하는 편이 최신 버전을 유지한다. 문서로만 참고할 때는 `README.md`가 26개 스킬 전체 설명을 담고 있다.
