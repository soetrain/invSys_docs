# 282 Missing Shipping Close button in a published guide

## Goal and release outcome

Exercise D18 first-divergence reporting through the actual Run How-To controls. A published guide that needs a removed button must fail at the affected step and pass after the button is restored.

## Current verified state

Last verified December 8, 2026. Code `work/d18-picker-save-repro` is at `a24b0062`. Documentation branch `work/perplexity-handoff218` continues from `b5d3ca8`. The isolated candidate is `deploy/validation-manual-guide-route-missingbutton01`. All five add-ins compiled. All packaged workers closed cleanly and preserved settings and hashes. Normal Excel was reopened on the prior export receipt build. All five build identities, startup paths and four inter-add-in references matched. Close Excel before another build or packaged test. Pre-existing local reports and unrelated documentation edits are outside this change.

## Decisions and constraints

Remove the live Close button from a disposable Training copy after publication. Run the same published version after restoring the form. Preserve completed steps. The Shipping adapter may report a missing button only after enumerating the bound form. A disconnect, policy omission or missing observation alone does not establish a missing button. Keep the broader recorder in the test build pending the coverage work in handoff 281.

## Evidence and traceability

The prior package stopped without identifying the removed control. RED passed 44 and failed three checks for the immediate message, Verify and the saved reason. GREEN passed all 47, including removal, both explanations, the saved evaluation bound to that guide and step, and a successful run after restoration. The displayed message was “Failed at step 8. The Close button is missing from Shipping Shipments / Shell.” The packaged Receiving replay passed 104/104, including close-during-dispatch coverage. Static launcher contracts passed 24/24. Static evidence retained 192 duplicate body candidates and 10 literal and 45 unresolved dynamic calls. None of the 27 oversized modules grew.

## Do Not Repeat

Editing the in-memory evidence vector tests the comparator only. Remove the real form button to exercise dispatch, the runner status and the saved evaluation together.

## Assumptions to Re-verify

Coverage here is for the Shipping Close button on the automatically replayable guide. Capture and dispatch coverage for other controls remains as described in handoff 281.

## Open questions and blockers

The endpoint-button test is qualified. The separate decision on binding Shipping multi-row selections and broader R1 coverage remain open.

## Immediate next action

Resume the multi-row Shipping selection test described in handoff 281 once the owner decides the selection rule.

## Critical references

`tests/tooling/Slice4beManualHowTo.ps1`, `tests/tooling/Slice4beShippingRecordingLauncher.ps1`, `modShippingExecution.Dispatch`, `modExecutionRun.FinishStep`, `modAutomaticGuideProof.Compare`, `modRouteEvaluation` and `tests/integration/plan022_slice4be_shipping_recording_results.md`. Ignored evidence is under `reports/runtime/manual-guide-route-20261208/missing-button*`.
