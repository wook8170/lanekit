# Enforcing the ship final verification order with lanekeeper

When the e2e run that hunts defects and the last check run at the same time right before a ship, fixes merged in between make the last check's results stale. `lanekeeper-final-verify` in lanekeeper 0.3.0 fixes the order: 1 precheck report only, 2 full e2e, 3 repair, 4 code freeze, 5 the gate once on the freeze commit, 6 docs and version bump. While the lock exists, other lanes cannot run heavy commands or start and stop test stacks.

Add the values below to `.lanekeeper/config.json`. The commands are examples; replace them with the project's own. The step 5 gate is the lanekit `full` profile. When `product_paths` is empty, every file except docs and version files (`docs/`, `*.md`, `CHANGELOG*`, `VERSION`) counts as product code, and `start` warns.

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

Run it like this.

```
lanekeeper-final-verify start --label <version>
lanekeeper-final-verify done 1
lanekeeper-final-verify run 2
lanekeeper-final-verify done 3
lanekeeper-final-verify freeze
lanekeeper-final-verify run 5
lanekeeper-final-verify done 6
lanekeeper-final-verify end
```

When the step 1 command is empty, go through `docs/release-checklist.md` and record it with `lanekeeper-final-verify done 1`. When the step 1 command is set, use `run 1` instead of `done 1`. Only the owner session that created the lock runs `freeze`, `allow` and `end`.
