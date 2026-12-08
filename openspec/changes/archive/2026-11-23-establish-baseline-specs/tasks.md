# Tasks

## 1. Capability Boundary Review

- [x] 1.1 Compare all six capability paths in `proposal.md` with the files under `specs/` and verify exactly one `spec.md` exists for each path
- [x] 1.2 Review overlapping keyboard requirements in `learning-keyboard` and `desktop-shell` and verify presentation behavior is owned by the former while lifecycle and control ownership remain in the latter
- [x] 1.3 Review `MIGRATION_GUIDE.md` and `AI_PROJECT_CONTEXT.md` and verify the baseline specs do not encode known defects, stale fields, or incidental implementation details as requirements

## 2. Content And Keyboard Baseline

- [x] 2.1 Review `specs/wubi-content/spec.md` against `assets/data/practice-data.json` and verify every category and minimum coverage statement matches inspectable content
- [x] 2.2 Review `specs/learning-keyboard/spec.md` against the keyboard UI and window behavior and verify every scenario is externally observable and independently testable

## 3. Practice Baseline

- [x] 3.1 Review `specs/practice/spec.md` against the practice UI and data model and verify speed-test, category, normalization, scoring, and session-loop scenarios match intended behavior
- [x] 3.2 Verify unsupported or known-incomplete behavior, including non-rendered practice highlighting and absent score persistence, is not presented as an accepted requirement

## 4. Desktop And Storage Baseline

- [x] 4.1 Review `specs/desktop-shell/spec.md` against main-window, tray, dual-window, single-instance, and autostart behavior and verify each requirement has a clear trigger and outcome
- [x] 4.2 Review `specs/storage-diagnostics/spec.md` against the program-local data path, logging, About surface, and privacy behavior and verify the startup-registration exception is explicit

## 5. Distribution Baseline

- [x] 5.1 Review `specs/distribution-updates/spec.md` against Windows ZIP, Ubuntu DEB, GitHub Release, checksum, and update-check behavior and verify version-synchronization requirements are unambiguous
- [x] 5.2 Verify platform-support wording does not claim official support for non-Ubuntu Linux distributions or unsupported update installation behavior

## 6. Validation

- [x] 6.1 Run `openspec validate establish-baseline-specs --strict` and verify zero errors and zero warnings
- [x] 6.2 Run `openspec status --change establish-baseline-specs` and verify every required planning artifact is complete
- [x] 6.3 Inspect `git diff --stat` and `git status --short` and verify only OpenSpec planning artifacts are added, with no application source, build, runtime, or release changes

## Workflow follow-up

- Archive `establish-baseline-specs` only after the baseline requirements have been reviewed and accepted.
- Verify the six capabilities appear under `openspec/specs/` after archive.
