---
name: build
description: 현재 활성 슬라이스의 스펙 문서를 기반으로 engineer 에이전트를 호출하여 레이어 순서대로 코드를 생성하는 스킬
---

generator 에이전트를 사용하여 아래 작업을 수행하세요.

## 역할

`docs/specs/active/` 아래의 스펙 문서를 generator 에이전트에게 전달하여 코드를 생성합니다.

## 실행 방법

1. `docs/specs/active/` 디렉토리를 확인하세요.
2. 체크되지 않은 태스크가 있는 슬라이스를 찾아 engineer 에이전트에 전달하세요.
3. 활성 슬라이스가 없으면 "구현할 스펙이 없습니다. 먼저 /spec으로 스펙을 생성해 주세요."라고 알려주세요.

## engineer 에이전트 호출

다음과 같이 engineer 에이전트를 호출하세요:

```
<use_agent>
  <agent_name>generator</agent_name>
  <input>docs/specs/active/ 아래의 스펙을 읽고 tasks.md의 레이어 순서대로 코드를 생성하세요.</input>
</use_agent>
```

generator 에이전트가 생성한 결과를 그대로 사용자에게 전달하세요.
