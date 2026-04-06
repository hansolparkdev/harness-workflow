---
name: verify
description: evaluator 에이전트를 호출하여 구현된 코드의 테스트, 커버리지, 보안, 스펙 준수 여부를 검증하는 스킬
---

evaluator 에이전트를 사용하여 아래 작업을 수행하세요.

## 역할

현재 활성 슬라이스의 구현 코드를 evaluator 에이전트에게 검증시킵니다.

## 실행 방법

1. `docs/specs/active/` 디렉토리를 확인하세요.
2. 활성 슬라이스가 없으면 "검증할 슬라이스가 없습니다. 먼저 /build 로 코드를 생성해 주세요."라고 알려주세요.
3. 활성 슬라이스가 있으면 evaluator 에이전트를 호출하세요.

## evaluator 에이전트 호출

```
<use_agent>
  <agent_name>evaluator</agent_name>
  <input>docs/specs/active/ 아래의 스펙을 기준으로 구현된 코드를 검증하세요.</input>
</use_agent>
```

evaluator 에이전트가 반환한 결과를 그대로 사용자에게 전달하세요.
