# PROJECT_STATE — Night Focus Android

**Last checked:** 2026-12-22
**Repository:** https://github.com/yigityvz/night-focus-android
**Visibility:** PUBLIC
**Default branch:** main
**Working agreement:** v2.0 — APPROVED
**Roadmap:** v2.0 — APPROVED
**Current stage:** Preparation documentation
**Development status:** DEFERRED — iOS first
**Development entry point:** A00.1 — NOT STARTED

## Evidence register

| Area | Status |
|---|---|
| Product concept | DECIDED |
| Kotlin + Jetpack Compose | DECIDED |
| Separate native repositories | DECIDED |
| Educational development workflow | APPROVED |
| Working agreement v2.0 | APPROVED |
| Android roadmap v2.0 | APPROVED |
| GitHub repository | CREATED / PUBLIC |
| Initial repository commit | VERIFIED |
| Previous setup PR #2 | MERGED |
| Previous setup issue #1 | CLOSED |
| Native Android project | NOT STARTED |
| Codex UI/UX designs | REPORTED CREATED / NOT REVIEWED |
| Restriction feasibility | NOT TESTED |
| Automated tests | NOT STARTED |
| Play Store distribution | NOT STARTED |

## Git/GitHub evidence

- Initial commit: a610e22
- Last verified pre-preparation commit: dc09dd4
- Verification date: 2026-12-22
- Preparation branch: docs/preparation-v2
- Previous issue: #1 — CLOSED
- Previous PR: #2 — MERGED
- Development branch: not created
- Build and test evidence: none

## Accepted decisions

- iOS development first; Android development later.
- Native Kotlin and Jetpack Compose application.
- Local-first MVP.
- Strict and Flexible modes.
- Emergency access and safe device-owner exit.
- ChatGPT provides educational coding guidance.
- User writes and executes application code.
- Codex is reserved for UI/UX design.
- Push, PR and merge only at main phase completion.
- Local checkpoints are allowed during subphases.

## Pending validation

- Android Studio environment and physical test device.
- Minimum supported Android version.
- UsageStatsManager feasibility.
- Google Play policy-compliant restriction mechanisms.
- AccessibilityService eligibility if considered.
- Existing UI/UX design review.
- Early-exit and streak rules.
- Play Store distribution requirements.

## Next single action

After preparation is merged, defer Android development
until the agreed iOS-first workflow permits Android work.

Start Android development at A00.1.

## Handoff rules

Follow WORKING_AGREEMENT.md and ROADMAP.md.
Record active phase, branch, issue, commit, local changes,
tests, learning outcomes, blockers and next action.

Never mark an unverified task as completed.
Append session history to SESSION_LOG.md.
