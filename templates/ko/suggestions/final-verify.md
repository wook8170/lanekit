# 출하 최종 검증 순서를 레인키퍼로 강제하기

출하 직전에 결함을 찾는 e2e 와 마지막 확인을 같은 시간에 돌리면, 그 사이에 머지된 수리 때문에 마지막 확인의 결과가 낡는다. 레인키퍼 0.3.0 의 `lanekeeper-final-verify` 는 순서를 고정한다: 1 점검 보고만 → 2 전체 e2e → 3 수리 → 4 코드 동결 → 5 동결 커밋에서 게이트 1회 → 6 문서 · 버전 올림. 잠금이 있는 동안 다른 레인은 무거운 실행과 시험 스택 기동 · 정지를 하지 못한다.

`.lanekeeper/config.json` 에 아래 값을 더한다. 명령은 예시이므로 프로젝트의 명령으로 바꿔 쓴다. 5단계의 게이트는 lanekit 의 `full` 프로필이다. `product_paths` 를 비워 두면 문서 · 버전 파일(`docs/` · `*.md` · `CHANGELOG*` · `VERSION`)을 뺀 모든 파일을 제품 코드로 보고, `start` 가 경고한다.

```json
{
  "final_verify": {
    "product_paths": ["src/"],
    "server_paths": [],
    "stack_patterns": [],
    "rerun": { "unit": "npm test -- {package}", "server": "" },
    "steps": {
      "precheck": "",
      "e2e": "npx playwright test",
      "verify": "node scripts/lanekit/gate.mjs --profile full",
      "docs": "node scripts/lanekit/gate.mjs --profile light"
    }
  }
}
```

진행은 이렇게 한다.

```
lanekeeper-final-verify start --label <버전>
lanekeeper-final-verify done 1
lanekeeper-final-verify run 2
lanekeeper-final-verify done 3
lanekeeper-final-verify freeze
lanekeeper-final-verify run 5
lanekeeper-final-verify done 6
lanekeeper-final-verify end
```

1단계 명령이 비어 있으면 `docs/release-checklist.md` 를 훑은 뒤 `lanekeeper-final-verify done 1` 로 기록한다. 1단계 명령을 적었으면 `done 1` 대신 `run 1` 을 쓴다. `freeze` · `allow` · `end` 는 잠금을 만든 담당 세션만 실행한다.
