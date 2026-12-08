# 279 Manual recording review and Shipping navigation

## Goal and release outcome

The 4be.4 D18 manual-recording amendment is implemented and qualified on the isolated five-add-in candidate `deploy/validation-manual-review-5` in invSys_edit_receipts. Station startup still points to the Shipping-launcher package qualified in handoff 277. The candidate was built from the current feature branch, which also contains catalog 49 work outside this change.

## Current verified state

Last verified December 7, 2026 Pacific. Code branch work/d18-picker-save-repro, implementation 9ff53dd9 and evidence 917f3a3e. Documentation branch work/perplexity-handoff218 began at 60c83d5. Excel was closed and the controllers restored settings. Preexisting unrelated documentation edits and untracked tooling reports remain outside these commits.

## Decisions and constraints

Manual schema v3 extends the existing append-only journal. V1 and v2 remain readable. Existing v1 files were retained. Manual Stop freezes the same live sequence. Save commits Name and optional Instructions as purpose. Confirmed Discard appends cancellation. The frozen draft survives a storage error in this Excel session. Restart ends the live draft. Replay-owned capture retains its automatic lifecycle and its existing Viewer Stop interrupt. Per-action annotations remain a separate follow-up.

## Evidence and traceability

The reporting Admin journal closed successfully. Filesystem ordering and repeated names hid it in the list. Two completed empty journals identify no role. The real Shipping launcher emitted no open observation on the predecessor. Shipping navigation now records under catalog 50 when enabled. An older saved policy leaves the recording active and explains the required policy update.

Focused predecessor 18 PASS / 2 FAIL; Stop during an owner return 50 PASS / 1 FAIL; final recording suite 53/53 PASS, including blocked-write and lost-ack retries, four roles, two legacy schemas, confirmed cancellation, and old policy. Replay exposed a Viewer Stop regression (84 PASS / 1 FAIL); corrected guide creation, viewing, profile, business verification and replay suite 104/104 PASS. All five pristine compiles and cold Operations startup passed. Static maintenance counted 193 duplicate-body groups, 10 literal and 45 unresolved dynamic-call sites, as before. See the versioned integration result for the test boundaries.

## Do Not Repeat

Do not attribute an empty journal to a role. Do not use v2 for new manual metadata, because v2 already carries expected conclusions. Preserve the stable Close body across a failed acknowledgment. Clear the retained search before asserting unfiltered order on reopening Action Paths.

## Assumptions to Re-verify

An upgraded station needs an explicitly saved tracking policy that includes Shipping navigation. Confirm station startup paths before an installation. Use the five XLAMs from a single candidate.

## Open questions and blockers

Automated gates passed. Station rollout and visible acceptance of this candidate are pending. No historical journal was rewritten. The operator's exact actions in the earlier empty recordings remain unknown.

## Immediate next action

For station acceptance, use the qualified candidate and verify one titled Shipping recording with the current station's tracking policy.

## Critical references

Architecture v4.11 section 4be.4, Plan 022, Controls v1, tests/integration/plan022_slice4be_action_recording_results.md, tests/tooling/Slice4beManualRecordingReview.ps1, Test-Slice4beReceivingReplay.ps1 and modRecordingSession.ExecuteCommand.
