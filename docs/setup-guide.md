# 다른 프로젝트에서 harness-workflow 사용하기

## 1. 파일 복사

harness-workflow 레포에서 아래 파일을 프로젝트 루트에 복사하세요:

```
복사 대상:
.claude/
├── agents/
│   ├── planner.md
│   ├── generator.md
│   └── evaluator.md
└── skills/
    ├── spec/SKILL.md
    ├── build/SKILL.md
    └── verify/SKILL.md

docs/
└── hook-guide.md

CLAUDE.md
```

`docs/specs/`, `docs/plans/`, `docs/design/` 폴더는 자동 생성됩니다.

## 2. CLAUDE.md 작성

복사한 `CLAUDE.md`를 열어 `TODO` 항목을 채우세요.

**필수 항목** (없으면 `/spec` 실행 불가):
```markdown
## Tech Stack
TypeScript + React + Vite   ← 프로젝트에 맞게 작성

## Development Commands
- lint: `npm run lint`
- test: `npm test`
```

**선택 항목** (없으면 해당 단계 스킵):
```markdown
- typecheck: `npx tsc --noEmit`
- test:e2e: `npx playwright test`
- coverage-threshold: `80`
- audit: `npm audit --audit-level=high`
```

**프로젝트 특화 규칙** (generator가 따름):
```markdown
## Code Conventions
- any 타입 사용 금지
- 함수 20줄 이내
- ...

## Behavior Rules
- DB 마이그레이션 없이 스키마 변경 금지
- ...
```

## 3. 훅 설정 (선택)

generator가 파일을 생성할 때 린트를 자동 실행하려면 `.claude/settings.json`을 추가하세요.
스택별 예시는 `docs/hook-guide.md` 참고.

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Write|Edit",
        "hooks": [
          {
            "type": "command",
            "command": "FILE=$(echo $CLAUDE_TOOL_INPUT | jq -r '.file_path // empty'); case \"$FILE\" in *.ts|*.tsx) npx eslint \"$FILE\" --fix ;; esac"
          }
        ]
      }
    ]
  }
}
```

## 4. 개발 시작

```
/spec 만들 기능 설명
```

스킬이 CLAUDE.md 확인 → 기획 인터뷰 → planner 호출 → 스펙 문서 생성까지 진행합니다.

이후 순서:
```
/spec   →   /build   →   /verify   →   archive 이동   →   /build (다음 슬라이스)
```

## 5. 디자인 파일 연동 (선택)

Figma, Stitch 등 외부 디자인 도구를 사용하는 경우:

```
docs/design/
├── shared/        ← 공용 토큰/컴포넌트 (형식 무관)
└── {슬라이스명}/  ← 슬라이스별 화면 디자인
```

파일을 넣어두면 planner가 `/spec` 실행 시 자동으로 읽어 design.md에 반영합니다.
슬라이스명은 planner 완료 보고에서 확인할 수 있습니다.

## 6. 슬라이스 완료 처리

`/verify` 통과 후:

```bash
mkdir -p docs/specs/archive
mv docs/specs/active/{슬라이스명} docs/specs/archive/{슬라이스명}
```

다음 슬라이스가 있으면 `/build` 재실행.

## 변경 분류 기준

| 레벨 | 기준 | 처리 |
|------|------|------|
| Trivial | 단일 파일, 동작 변경 없음 | 직접 수정 |
| Minor | 단일 기능, 동작 변경 있음 | `/spec` → `/build` → `/verify` |
| Major | 신규 기능, 여러 관심사 | `/spec` → 슬라이스 분리 → 순서대로 진행 |
