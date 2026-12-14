# 출처 (craft-anything)

- 원본: https://github.com/midasmatterhorn/artcraft-skills → `craft-anything/`
- 복사 시점 커밋: `ae901b85e9` (2026-12-11, "Improve all 20 skills with the writing-skills pass … v3.1.0")
- 라이선스: MIT (Copyright (c) 2026 midasmatterhorn)
- 설치 명령: `npx skills add https://github.com/midasmatterhorn/artcraft-skills --skill craft-anything`
- 기준 버전: Craft Anything 0.7.0 (`storytold/craft-anything`, MIT OR Apache-2.0)
- SKILL.md sha256: `a6737524f31842d2b12204a86d1422a051417bc9ce0e6c66a5c75b439d426b89`

## 왜 이 폴더를 골랐나

| 후보 | 내용 | 판단 |
|---|---|---|
| `midasmatterhorn/artcraft-skills`의 `craft-anything` | ArtCraft 앱 20종의 SKILL.md 모음 중 하나. 32KB, `SKILL.md` 표준(name·description 프론트매터) + `agents/openai.yaml` 사이드카, 313개 엔진 도구·MCP/CLI 표면·Clean room/Deep·승인 정책·검증 절차까지 정리 | **채택**. 단독 폴더로 완결되고 `npx skills add`로 바로 설치되는 정식 배포본 |
| `saintedKyle/craft-anything-skill` | `anywhere/SKILL.md`, 이름이 `craft-anything-anywhere`인 설치·연결 래퍼(Apache-2.0). 엔진을 직접 설명하지 않고 CLI/MCP 부트스트랩만 담당 | 제외. 같은 스킬이 아니라 설치 래퍼이고 이름도 다름 |
| 원본 저장소 `storytold/craft-anything`의 `crates/setup/src/skill.md` | 앱 `setup`이 각 호스트에 설치하는 내장 스킬(version 2). 증거 우선 조사 절차 중심 | 참고. SKILL.md 표준 폴더가 아니라 앱 저장소 내부 경로여서 그대로는 저장소에 담기 어려움 |

## 쓰는 법

Craft Anything는 macOS 앱 + `craft-anything-cli`가 있는 환경에서만 실제로 동작한다(웹사이트·앱·게임을 조사해 AI 코딩 에이전트로 재구축·비교). 앱이 없으면 문서 참고용이다.
