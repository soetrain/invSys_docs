# 281 Portable manual How-To recording and automatic Shipping proof

## Goal and release outcome

Slice 4be Action Path R1 should let an author record a workflow, add optional instructions and prove that a fresh automatic Training run reaches the endpoint. The Shipping pilot exercises this under amended D18 and D13.

## Current verified state

Last verified December 8, 2026. Code `work/d18-picker-save-repro` is at `edb05b0c`. Docs `work/perplexity-handoff218` continues from `a26a784`. The export receipt is built from `56a80786`. Normal Excel is open on `deploy/validation-manual-guide-route-receipt`. The five loaded paths, package identities, startup entries and four inter-add-in references matched. Close this Excel session before a new package build or test. The manual recording candidate is `deploy/validation-manual-guide-route-replay05`. Unrelated reports and pre-existing documentation edits remain outside these commits.

## Decisions and constraints

Only automatic Training replay can earn a passing guide verification. Ref and Carrier require the same field and interaction kind. Authors can name the intended example in a note. Destination inputs belong in the local execution profile. Recording drafts last for the current Excel session. Capture permissions and sensitive-field exclusions apply. Expected Conclusion is optional for recorded-route proof. An imported guide needs fresh local evidence.

## Evidence and traceability

The former Export receipt omitted the destination. The regression reproduced this and passed 89/89 after the fix. Keyboard arrivals and reopening an unattached note initially failed (25 pass, three fail), then passed 28/28. Saving successful and failed route results passed 22/22. An old policy omitting Shipping initially appeared complete (53 pass, one fail), then passed 54/54 after recording the omission. Local Ref and Carrier binding initially failed (37 pass, two fail). The final candidate passed 42/42, including a changed caption on the actual form, transfer of notes and route, persistence of the first difference, and use of the edited destination example. The existing packaged Receiving replay passed 104/104 with the schema 4 reader. All five add-ins compiled. Static launcher contracts passed 24/24. The maintenance scan found 192 duplicate bodies, 10 literal and 45 unresolved dynamic calls, unchanged from the preceding release. None of the 27 oversized modules grew.

## Do Not Repeat

The old test reader rejected a valid schema 4 guide. It now validates the additional fields while retaining the earlier formats and seal check. Replay of captured steps cannot establish that every user interaction was captured.

## Assumptions to Re-verify

Warehouse policies vary. The screenshot reported omission of Shipping navigation. The earlier export destination is unknown. The updated receipt applies to a new successful export.

## Open questions and blockers

The Shipping shipment and hold lists permit multiple selected rows. Add and Update depend on the number selected. Owner decision requested on requiring the recorded count and binding local Training rows before Start. Uninstrumented visits can still be absent from the reference. Wider control coverage and R1 operator acceptance remain open.

## Immediate next action

Once the selection rule is settled, reproduce one-row and multi-row selection through the real Shipping list and protect against a guide passing when the selection was omitted.

## Critical references

D18 in `invSys-Design-v4.11.md`, plan 022, the control catalog, `modAutomaticGuideProof`, `modRouteEvaluation`, `modShippingFieldBindings`, `modExecutionInputs`, `frmRecordingNote`, `Slice4beManualHowTo.ps1` and `tests/integration/plan022_slice4be_shipping_recording_results.md`. Ignored qualification evidence is under `reports/runtime/manual-guide-route-20261208/`.
