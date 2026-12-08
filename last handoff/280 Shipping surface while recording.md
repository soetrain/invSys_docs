# 280 Shipping surface while recording

## Goal and release outcome

Restore Start Recording → Operations → Shipping in slice 4be.4, under D12, D13 and D18. The five-add-in package passed unattended qualification and is loaded on the reporting station.

## Current verified state

Last verified December 8, 2026. Code branch `work/d18-picker-save-repro` is at `4222add2`. Docs branch `work/perplexity-handoff218` started at `0362e5b`. Station startup uses `deploy/validation-shipping-surface-03` from the feature checkout. All five loaded paths, build identities, startup settings and four inter-add-in references matched. Excel is visible with a blank workbook. Close Excel before another build. Pre-existing unrelated working-tree changes are outside the release commits.

## Decisions and constraints

The Shipping ribbon action must stay bound to its captured workbook and session. Check the two named tables on ShippingBackend first. Preserve the lookup fallback for legacy sheet aliases. An unavailable cached form can be recreated. Required data still has to be readable. The owner authorized discarding the previous two workbooks’ unsaved changes and the in-session recording draft.

## Evidence and traceability

The reported 80010007 occurred during Shipping launch. After the notice closed the live workbook passed the required-table check. On the predecessor, injected optional code-name and cached-form failures reproduced the reported error with healthy tables (9 pass, 2 fail). The intermediate fix still failed during a cross-sheet table search (13 pass, 1 fail). The final packaged callback and surface suite passed 16/16, manual recording regression passed 53/53 and static launcher contracts passed 24/24. All five add-ins compiled. Static dynamic-call counts held at 10 literal and 45 unresolved. Duplicate body candidates decreased by one. The oversized Shipping module held at 22,379 lines.

## Do Not Repeat

A title-bar close and reopen alone already passed on the predecessor. Exercise optional lookup faults and a persistent required-read failure as separate controls. Keep the callback and workbook-binding assertions.

## Assumptions to Re-verify

Package qualification used disposable warehouse fixtures. The warehouse’s tracked-action policy still governs whether a successful Shipping navigation is captured.

## Open questions and blockers

The exact COM getter that failed in the reported click could not be observed afterward. Operator confirmation on the newly installed build is pending.

## Immediate next action

Verify Start Recording → Shipping on the reporting station and retain the stage and lookup text if a notice recurs.

## Critical references

`modTS_Shipments.BtnOpenShipmentsForm`, `HasLauncherTables`, `modShippingSurfaceRead`, `modShippingFormContext`, `tests/tooling/Slice4beShippingRecordingLauncher.ps1` and `tests/integration/plan022_slice4be_shipping_recording_results.md`. Ignored evidence is under `reports/runtime/shipping-surface-20261208/` and `reports/runtime/shipping-recording-launch-20261207/shipping-surface-release.log`.
