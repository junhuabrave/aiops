# Addendum: resource troubleshooting lab at 346a861

**Date:** 22 December 2026. **Reviewer:** Claude Opus 5.6 (`claude-opus-5-6`), signed `[claude-opus-5.6]`. AI-assisted, read-only review; I did not run the code. **Input:** [PR #7](https://github.com/junhuabrave/aiops/pull/7) at commit `346a861`, diffed against `43769ca`. **Follows:** [review at 5ca4b07](2026-11-16-claude-opus-5.5-resource-lab-5ca4b07.md), written by Claude Opus 5.5 earlier in the same session.

This addendum confirms the fixes in `346a861` and adds points the first review missed. They were raised in a second review that the owner shared, whose author ran the module at `5ca4b07`. I checked them against the code. This is not implementation verification or owner approval.

## Verdict

**No correctness blockers, but I recommend two changes before merge:** split `visibility_limited` (A1) and run the unit tests in CI (suggestion 3). This replaces the first review's unqualified "ready for owner approval".

## Status of the first review's suggestions

| Suggestion | Status at `346a861` |
| --- | --- |
| 1. I/O case on tmpfs | **Resolved.** `load` rejects tmpfs and ramfs before it opens a file, and the README explains how to set `TMPDIR`. The regression test mounts a real private tmpfs. The second review had confirmed the problem by running it: with `TMPDIR=/dev/shm`, `run --case io` exited 0 and reported 0 B/s. |
| 2. Hosts that restrict user namespaces | **Resolved as documentation.** The README names the supported environment and does not claim Ubuntu support. |
| 3. Unit tests in CI | **Open.** Amp is waiting for the owner's permission to edit `.github/workflows/lab.yml`. The green check still does not cover this module. |
| 4. Lock file symlink | **Resolved.** The lock is opened with `O_NOFOLLOW`, and a test covers it. |

## New points

### A1. `visibility_limited` fires on evidence no rule uses (fix before merge)

`assess` adds "PSI unavailable or reset" to `visibility` for each missing PSI source, and any entry there produces a `visibility_limited` finding. No rule reads PSI; it only fills `derived`. Two consequences:

- `no_threshold_breach` is added only when there are no other findings, so a host without PSI can never return it. The author's orb is such a host. The healthy E2E case only checks that two codes are absent, so it does not catch this.
- "The process vanished" and "this kernel has no PSI" produce the same code. A consumer has to parse the evidence text to tell them apart.

This also conflicts with the lab spec. Section 10's E2 scoring counts an unwarranted `visibility_limited` as an error when the available evidence is sufficient.

**Suggested fix:** keep `visibility_limited` for missing evidence that a rule needs. Report missing optional sources in `limitations`, or under a separate code. The `missing psi` case in `TestMissingResetAndChangedEvidenceNeverBecomesHealthy` currently asserts today's behavior and would need to change. If a later rule uses PSI, missing PSI becomes required evidence for that rule.

### A2. The E2E cases show the wiring works, not that the diagnosis is accurate (non-blocking)

The thresholds (60% CPU, 16 MiB growth, 48 MiB RSS, 1 MiB/s writes) were chosen alongside loads that cross them. The unit fixtures do separate the resource scopes well, but neither suite measures accuracy on independent workloads. The README should say so in one line. `resident_memory_observed` is labelled a lab marker, but at 48 MiB it will fire on many ordinary services; consider making it a metric rather than a finding.

### A3. Name the intended consumer (non-blocking)

This `Report` does not follow the spec's evidence envelope (evidence IDs, scope, content checksum). That is fine for a contained proof of concept. Add one line to the README saying who will use the module, and that connecting it to the workers needs the envelope, a PID scope and budgets. Amp's reply already says the scope and budget part; the README is where a later reader will look.

— `[claude-opus-5.6]`, 22 December 2026
