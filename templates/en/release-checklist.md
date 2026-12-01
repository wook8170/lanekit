# Release checklist

Go through this from the top for every release. When a box is skipped, give the reason in the release notes.

## 1. Defect hunt and code freeze

Do not hunt defects and run the last check at the same time. With lanekeeper, `lanekeeper-final-verify` enforces this order (`.lanekit/init-suggestions/final-verify.md`).

- [ ] The results the last check needs and the staleness rule were checked first (report only, no test run)
- [ ] The full e2e ran to find defects, and the defects found were fixed and merged
- [ ] Product code changes stopped, and the freeze commit is written in the handoff
- [ ] While the last check runs, no other lane starts or stops a test stack

## 2. Full gate

- [ ] The working tree is clean (`git status` shows no changes)
- [ ] `node scripts/lanekit/gate.mjs --profile full` passes
- [ ] No check was skipped with `--skip`
- [ ] It ran on the freeze commit. When product code changed after the freeze, freeze again and repeat this section

## 3. Evidence

- [ ] `dirty` is `false` in `.lanekit/evidence/<commit>-full.json`
- [ ] The provenance document (`<commit>-provenance.json`) and the SBOM exist for the same commit
- [ ] No accepted dependency-audit entry has passed its expiry date

## 4. Tag

- [ ] The version file and the changelog are updated (docs and version commits after the freeze commit)
- [ ] The tag is on the version bump commit. From the commit named in the evidence file (the freeze commit) to the tag, only docs and version files changed (`git diff --name-only <freeze commit> <tag>`)

## 5. Release notes

- [ ] Changes visible to users are listed
- [ ] Known problems and skipped verification are listed

## 6. Upgrade notes

- [ ] If config or data formats changed, the migration steps are written down
- [ ] The way to roll back is written down

The provenance document this gate produces is unsigned (SLSA Build L1 level). Signing and hosted builds, when needed, are the project's to set up.
