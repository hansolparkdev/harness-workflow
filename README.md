# harness-workflow

Claude Code에서 스펙 기반 개발을 강제하는 에이전트 워크플로우입니다.

`Agent = Model + Harness` 개념을 기반으로, AI가 기획 → 설계 → 구현 → 검증 순서를 지키도록 시스템이 강제합니다.

## 개념

```
컨텍스트 엔지니어링  →  AI한테 설명 (CLAUDE.md, 에이전트 프롬프트)
하네스 엔지니어링    →  시스템이 강제 (스킬, 훅, 레이어 순서)
```

## 워크플로우

```
/spec   →   /build   →   /verify   →   archive
(planner)  (generator)  (evaluator)
```

1. `/spec` — 기획서를 받아 슬라이스 분리 + 스펙 문서 생성
2. `/build` — 스펙 기반으로 레이어 순서대로 코드 생성
3. `/verify` — 린트, 타입, 테스트, 커버리지, 스펙 준수 검증
4. 통과 시 `docs/specs/active/` → `docs/specs/archive/` 이동 후 다음 슬라이스

## 에이전트 구성

| 에이전트 | 역할 |
|----------|------|
| planner | 기획서 분석, 슬라이스 분리, specs/design/tasks.md 생성 |
| generator | tasks.md 기반 레이어 순서대로 코드 생성 |
| evaluator | 구현 코드 검증 (린트/타입/테스트/스펙 준수) — 직접 수정 안 함 |

## 스킬

| 스킬 | 설명 |
|------|------|
| `/spec [기획 내용]` | planner 호출. CLAUDE.md 확인 + 기획 인터뷰 후 스펙 문서 생성 |
| `/build` | generator 호출. 현재 활성 슬라이스를 레이어 순서대로 구현 |
| `/verify` | evaluator 호출. 구현 코드 검증 후 합격/불합격 보고 |

## 폴더 구조

```
.claude/
├── agents/
│   ├── planner.md       ← 설계자 에이전트
│   ├── generator.md     ← 개발자 에이전트
│   └── evaluator.md     ← 평가자 에이전트
└── skills/
    ├── spec/SKILL.md    ← /spec 스킬
    ├── build/SKILL.md   ← /build 스킬
    └── verify/SKILL.md  ← /verify 스킬

docs/
├── plans/               ← 원본 기획서
├── design/
│   ├── shared/          ← 공용 디자인 토큰/컴포넌트
│   └── {슬라이스명}/    ← 슬라이스별 디자인 파일
├── specs/
│   ├── active/          ← 현재 작업 중 (AI가 읽음)
│   │   └── {슬라이스명}/
│   │       ├── specs.md
│   │       ├── design.md
│   │       └── tasks.md
│   └── archive/         ← 완료 (AI 안 읽음, 토큰 절약)
└── hook-guide.md        ← 린트 훅 설정 가이드

CLAUDE.md                ← 프로젝트 설정 (스택, 명령어, 컨벤션)
```

## 다른 프로젝트에서 사용하기

→ [setup-guide.md](docs/setup-guide.md)

## 시작하기

### 1. 이 레포를 프로젝트에 복사

`.claude/` 폴더와 `docs/`, `CLAUDE.md`를 프로젝트 루트에 복사하세요.

### 2. CLAUDE.md 작성

`CLAUDE.md`의 `TODO` 항목을 채우세요. 필수 항목:

- **Tech Stack** — 사용할 언어와 프레임워크
- **Development Commands** — `lint`, `test` 명령어

선택 항목: `test:e2e`, `audit`, `Out of Scope`

### 3. 훅 설정 (선택)

generator가 코드를 생성할 때 린트를 자동 실행하려면 `.claude/settings.json`에 훅을 추가하세요.
스택별 예시는 `docs/hook-guide.md`를 참고하세요.

### 4. 개발 시작

```
/spec 만들고 싶은 기능 설명
```

## 레이어 원칙

레이어 이름과 개수는 planner가 도메인에 맞게 결정합니다.
두 가지 원칙만 고정입니다:

- **의존성 방향** — 하위 레이어가 완성된 후에야 상위 레이어 구현 가능
- **Test는 항상 마지막** — 구현 완료 후 테스트 작성

```
# 프론트엔드 예시
Foundation → Layout → Components → Feature → Test

# 백엔드/에이전트 예시
Foundation → Infra → Domain → Feature → Test
```

## 디자인 파일 연동

Figma, Stitch 등 외부 디자인 도구 산출물을 `docs/design/`에 넣으면 planner가 자동으로 읽어 design.md에 반영합니다.

- 형식 무관 (PNG, JSON, CSS, 마크다운)
- 가져오는 방법 무관 (파일 복붙, MCP, 프롬프트 작성)
- `shared/` — 공용 토큰/컴포넌트, `{슬라이스명}/` — 슬라이스별 화면

## Build for Deletion

모델이 좋아질수록 에이전트를 줄이세요.
지금은 planner + generator + evaluator 3개가 최소 단위입니다.
