# Proposal

## Why

PassiveWubi already has a substantial Flutter implementation and detailed handoff documentation, but OpenSpec currently has no durable capability specifications or active changes. Establish a reviewable baseline now so future feature work can change explicit behavior instead of relying on scattered documentation or treating current defects as requirements.

## What Changes

- Add baseline specifications for six cohesive product capabilities.
- Capture the currently intended, user-observable behavior for content, keyboard learning, practice, desktop lifecycle, local persistence/diagnostics, and distribution/update behavior.
- Keep implementation details and known defects out of the baseline requirements; those remain candidates for separate corrective changes.
- Do not change application runtime behavior, source code, packaging logic, CI, or release assets in this change.

## Capabilities

### New Capabilities

- `wubi-content`: Three-edition Wubi content model, keyboard root data, practice categories, version selection, and content integrity expectations.
- `learning-keyboard`: Independent always-on-top root-table keyboard, 26-key layout, passive highlighting, display controls, transparency, scaling, and position persistence.
- `practice`: Speed testing and active mnemonic, root, character-splitting, and phrase practice with version-following content, scoring, and session behavior.
- `desktop-shell`: Main-window lifecycle, non-topmost behavior, tray operation, dual-window coordination, single-instance activation, and login autostart integration.
- `storage-diagnostics`: Program-local settings and logs, deterministic data layout, About/log access, and local-only privacy behavior.
- `distribution-updates`: Windows ZIP and Ubuntu DEB packaging, GitHub release delivery, version synchronization, and release update checking.

### Modified Capabilities

None. No durable capability specification exists yet.

## Impact

- Planning artifacts only: six delta specifications, a design, and implementation tasks.
- No application source, tests, assets, build scripts, workflows, release artifacts, or runtime data are modified.
- Future changes should use these capability boundaries and preserve their explicit requirements unless a later delta intentionally modifies them.
