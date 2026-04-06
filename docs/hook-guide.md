# 훅 설정 가이드

generator가 코드를 생성할 때 린트를 자동으로 실행하려면
프로젝트별로 `.claude/settings.json`에 훅을 직접 추가하세요.

## 원칙

- 훅은 프로젝트마다 스택이 다르므로 직접 설정
- CLAUDE.md에 `lint` 명령어를 명시해두면 훅 스크립트가 이를 읽어 실행
- lint 명령어가 없는 프로젝트는 훅 없이 `/verify`로만 검증

## settings.json 위치

```
{프로젝트 루트}/
└── .claude/
    └── settings.json
```

## 기본 구조

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Write|Edit",
        "hooks": [
          {
            "type": "command",
            "command": "<lint 명령어>"
          }
        ]
      }
    ]
  }
}
```

## 스택별 예시

### TypeScript / JavaScript (ESLint)

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Write|Edit",
        "hooks": [
          {
            "type": "command",
            "command": "FILE=$(echo $CLAUDE_TOOL_INPUT | jq -r '.file_path // empty'); case \"$FILE\" in *.ts|*.tsx|*.js|*.jsx) npx eslint \"$FILE\" --fix && npx tsc --noEmit ;; esac"
          }
        ]
      }
    ]
  }
}
```

### Python (ruff)

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Write|Edit",
        "hooks": [
          {
            "type": "command",
            "command": "FILE=$(echo $CLAUDE_TOOL_INPUT | jq -r '.file_path // empty'); case \"$FILE\" in *.py) ruff check \"$FILE\" --fix ;; esac"
          }
        ]
      }
    ]
  }
}
```

### Rust (clippy)

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Write|Edit",
        "hooks": [
          {
            "type": "command",
            "command": "FILE=$(echo $CLAUDE_TOOL_INPUT | jq -r '.file_path // empty'); case \"$FILE\" in *.rs) cargo clippy --fix 2>&1 ;; esac"
          }
        ]
      }
    ]
  }
}
```

### Go (golangci-lint)

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Write|Edit",
        "hooks": [
          {
            "type": "command",
            "command": "FILE=$(echo $CLAUDE_TOOL_INPUT | jq -r '.file_path // empty'); case \"$FILE\" in *.go) golangci-lint run \"$FILE\" ;; esac"
          }
        ]
      }
    ]
  }
}
```

### CLAUDE.md 기반 범용 (lint 명령어가 CLAUDE.md에 명시된 경우)

CLAUDE.md에 아래 형식으로 lint 명령어를 명시하세요:

```markdown
## Development Commands
- lint: `npm run lint`
```

그 후 훅:

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Write|Edit",
        "hooks": [
          {
            "type": "command",
            "command": "cmd=$(grep -E '^- lint:' CLAUDE.md | sed 's/.*`\\(.*\\)`.*/\\1/'); [ -n \"$cmd\" ] && eval $cmd"
          }
        ]
      }
    ]
  }
}
```

## 주의사항

- 훅은 `.md`, `.json`, `.yaml` 등 비코드 파일에도 실행됨
- 확장자 필터(`case "$FILE" in *.ts)`)로 불필요한 실행을 막을 것
- 훅 실패 시 generator가 오류를 받아 재작업함 → 의도된 동작
