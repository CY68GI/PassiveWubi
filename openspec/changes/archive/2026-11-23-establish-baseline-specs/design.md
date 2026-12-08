# Design

## Context

PassiveWubi has working Flutter/Dart implementation across desktop lifecycle, keyboard, practice, local storage, and release automation. Detailed product and handoff documents already exist, but OpenSpec has no durable specs. See `proposal.md` for motivation. The baseline must describe stable user-visible behavior without turning known defects or implementation choices into requirements.

## Goals / Non-Goals

**Goals:**

- Establish cohesive capability boundaries that future changes can modify independently.
- Capture accepted current behavior in testable requirement/scenario form.
- Preserve cross-platform Windows and Ubuntu constraints where they are user-visible.
- Distinguish durable behavior specs from implementation-oriented documentation.

**Non-Goals:**

- Change application code, behavior, tests, packaging, CI, or releases.
- Encode internal class names, window channel names, library choices, or file-level implementation.
- Treat known defects such as stale settings fields, dead timers, weak DEB permissions, or release-runner instability as desired requirements.
- Replace README, migration guidance, design notes, or implementation documentation.

## Decisions

### Use six capability boundaries

The baseline is split into `wubi-content`, `learning-keyboard`, `practice`, `desktop-shell`, `storage-diagnostics`, and `distribution-updates`.

Rationale: content is shared by keyboard and practice; keyboard presentation and practice behavior change independently; desktop lifecycle owns window/tray integration; storage/diagnostics owns local data and privacy; distribution owns platform artifacts and release discovery. This avoids a single catch-all specification while keeping each capability durable.

Alternative considered: one monolithic application spec. Rejected because it would force unrelated changes into one delta and make future review and validation harder.

### Write additive baseline deltas

Every capability is new to OpenSpec, so each delta uses `ADDED Requirements`. No existing main specs are modified. After review and archive, these requirements become the durable baseline.

Alternative considered: edit `openspec/specs/` directly. Rejected because the selected workflow requires a reviewable change proposal and delta specs.

### Specify observable behavior, not implementation

Requirements focus on user-visible outcomes, supported platforms, data boundaries, error behavior, and acceptance scenarios. Architecture and implementation constraints remain in existing handoff documents or future designs.

Alternative considered: mirror every source file and algorithm in specs. Rejected because implementation can evolve while user-visible behavior remains unchanged.

### Exclude known defects from the baseline

Observed defects and technical debt are not codified as requirements. Corrective work should be proposed separately so the baseline represents intended stable behavior rather than preserving accidental behavior.

Alternative considered: document current behavior exactly, including defects. Rejected because it would make later fixes appear to violate accepted specifications.

## Risks / Trade-offs

- Baseline content thresholds can become stale as content grows → Treat them as minimum coverage, not exact targets; future content changes can add requirements without reducing coverage.
- Boundaries may overlap at the keyboard/desktop interface → Assign presentation behavior to `learning-keyboard` and lifecycle/control ownership to `desktop-shell`; reference rather than duplicate.
- Documentation and specs may diverge → Use specs as the behavioral contract and handoff documents as explanatory material; update both only when the gap matters.
- Some requirements lack full automated coverage → Record manual Windows and Ubuntu verification scenarios and add tests in follow-up implementation changes.
- Strict validation may expose formatting or scenario issues → Validate all deltas with `openspec validate --strict` before considering planning complete.

## Migration Plan

1. Review the six capability boundaries and requirements against current intended behavior.
2. Correct any disputed requirement before implementation planning proceeds.
3. Validate the change in strict OpenSpec mode.
4. Archive the change only after review, which promotes the baseline requirements into durable main specs.
5. Create separate changes for defects or new features that intentionally modify the baseline.

Rollback consists of closing the unarchived change without modifying application code or runtime data. Archiving is the point at which baseline requirements become durable main specs.

## Open Questions

None required for baseline planning. Any disputed behavior should be resolved during artifact review before archive.
