# CLAUDE.md

## Project Overview

<!-- TODO: 프로젝트 목적을 한두 줄로 작성하세요 -->

## Tech Stack

<!-- TODO: 사용하는 언어, 프레임워크, 런타임을 작성하세요 -->
<!-- 예: TypeScript + React + Vite / Python + FastAPI / Rust + Axum / Electron + Vue -->

## Directory Structure

<!-- TODO: 핵심 폴더와 역할을 작성하세요 -->
<!-- 예:
src/
├── components/   UI 컴포넌트
├── hooks/        커스텀 훅
└── utils/        유틸 함수
-->

---

## Development Commands

<!-- TODO: 아래 명령어를 프로젝트에 맞게 채우세요. 없는 항목은 줄을 지우세요. -->

- lint: `TODO`
- typecheck: `TODO`
- test: `TODO`
- test:e2e: `TODO`
- coverage-threshold: `80`
- audit: `TODO`
- build: `TODO`
- dev: `TODO`

---

## Code Conventions

<!-- TODO: 네이밍, 포맷팅, 임포트 순서 등 프로젝트 규칙을 작성하세요 -->

## Commit Message Style

<!-- TODO: 커밋 메시지 규칙을 작성하세요 -->
<!-- 예: conventional commits (feat:, fix:, chore:) / 한글 커밋 -->

---

## Behavior Rules

아래 규칙은 모든 프로젝트에 공통 적용됩니다.

- 스펙 없이 구현 금지 — Minor/Major 변경은 반드시 `docs/specs/active/` 스펙 먼저
- 레이어 순서 준수 — tasks.md에 정의된 순서 기준 (planner가 도메인에 맞게 결정)
- 생성과 평가 분리 — generator는 코드 생성만, evaluator는 검증만
- 스펙에 없는 기능 추가 금지
- 함수는 20줄 이내
- 디버그 로그 코드에 남기지 말 것

<!-- TODO: 프로젝트 특화 규칙을 추가하세요 -->
<!-- 예:
- any 타입 사용 금지 (TypeScript)
- 하드코딩된 스타일 금지 — 디자인 토큰 사용
- DB 마이그레이션 없이 스키마 변경 금지
-->

## Design Assets

외부 디자인 도구(Figma, Stitch 등) 산출물은 아래 구조로 저장하세요.
planner가 `/spec` 실행 시 자동으로 읽어 design.md에 반영합니다.

```
docs/
└── design/
    ├── shared/           ← 전체 공용 (디자인 토큰, 공통 컴포넌트 명세)
    └── {슬라이스명}/     ← 슬라이스별 화면 디자인
        ├── *.png / *.jpg
        ├── *.json / *.css
        └── *.md
```

- 파일 형식 무관 (PNG, JSON, CSS, 마크다운 등)
- 가져오는 방법 무관 (직접 복붙, MCP, 프롬프트 작성 등)
- 파일이 없으면 planner가 기획 기반으로 직접 추론

## Out of Scope

<!-- TODO: 수정하면 안 되는 파일/디렉토리를 작성하세요 -->
<!-- 예: dist/, generated/, vendor/, *.lock -->

---

## Test Strategy

<!-- TODO: 프로젝트에 해당하는 항목만 남기고 나머지는 지우세요 -->

### Unit Test
- 대상: 순수 함수, 유틸, 훅
- 도구: `TODO` (예: Vitest, pytest, cargo test)
- 커버리지 기준: `Development Commands`의 `coverage-threshold` 참조

### Integration Test
- 대상: API 엔드포인트, DB 연동, 모듈 간 상호작용
- 도구: `TODO` (예: Supertest, httpx, testcontainers)

### E2E Test
- 대상: 주요 사용자 시나리오
- 도구: `TODO` (예: Playwright, Cypress, Selenium)
- 실행 명령어: `Development Commands`의 `test:e2e` 참조

### 테스트 작성 규칙
- Layer 5(Test)는 건너뛸 수 없음 — evaluator가 반드시 검증
- E2E는 슬라이스 완료 후 핵심 플로우 최소 1개 이상 작성
- 테스트 없는 코드는 검증 실패 처리
