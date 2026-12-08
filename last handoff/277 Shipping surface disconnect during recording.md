# 277 Shipping surface disconnect during recording

## Goal and release outcome

Restore reliable Operations → Shipping entry during a 4be Action Path recording under Plan 022 and D18. The reporting station received the isolated candidate `validation-b1-shipping-open-01`. Visible acceptance remains open.

## Current verified state

Last verified December 7, 2026 Pacific. Source `6b98d4033771de7697bd75a3cef74fe49cb669d6` on `work/d18-picker-save-repro`; the preceding documentation head was `98f81c8030fd6e408053ee7b73b60edcab461d66` on `work/perplexity-handoff218`. Build source was the catalog 48 tree from handoff 276 (`6240e2146d2412ba45e79d2e3def676c422fd316`) plus exactly the two changed Shipping modules. All five add-ins were rebuilt together. The original candidate remains available. Excel is open for Justin; close it before another build. Earlier unrelated local changes remain in the main checkout, tooling reports and docs working tree.

## Decisions and constraints

Justin authorized discarding the unsaved changes in the affected Shipping operator workbook and closing Excel. The launcher may repeat only its read of the two required support tables after HRESULT `80010007`. It checks that the originally captured workbook object and signed-in context are still current. A second disconnect, another error or a changed owner returns a failure. Provisioning, repair and Shipping commands keep their existing execution boundaries.

## Evidence and traceability

- The live Excel dialog matched the screenshot at stage `resolve Shipping surface` with error `-2147418105`. The ordinary ribbon click while recording succeeded in a fresh packaged fixture. A read through the pristine resolver also succeeded on disposable copies of both station-local Shipping surfaces. The source of the native disconnection remains undetermined.
- D13 RED on the predecessor passed 13 checks and failed one. Delivering the reported HRESULT once at the real read boundary prevented the ribbon from opening Shipments. The ordinary no-fault entry and Stop control worked. The corrected package passed **18/18**. The test invokes the generated Operations ribbon callback, uses actual Viewer Start/Stop, switches focus to another workbook during the disconnect, and checks the visible form's exact workbook. The persistent case consumed two failed reads and preserved the recording. Signing out at the first failure prevented the second read.
- First exploratory cohort ran the focused ordinary case and then an unrelated recording lifecycle suite on the same fixture (83 pass, one failed empty-history premise). The focused gate now runs independently. This exploratory run is excluded.
- Cold Operations startup and all five pristine VBA compiles passed. Launcher contract checks passed 24/24 and Shipping status-anchor checks passed 4/4. The static scan reports 396 components, 6,837 procedures, 147,720 lines, 193 duplicate groups, 10 literal Application.Run calls and 45 unresolved calls. The existing large Shipping module shrank by four lines.
- Test Excel exited, settings were restored, and the controller verified the five input package hashes. For this station's interactive session the five startup entries were then set to the candidate in dependency order. All five loaded paths and on-disk hashes matched, the references resolved within that set, and Excel was left ready on Book1.
- Local evidence is in the active source worktree under `reports/runtime/shipping-recording-launch-20261207`. See `disconnect-red.log`, `green.log`, `compile.log`, `static`, `installed-candidate.json` and `interactive-verified.txt`. The package receipt contains every new build ID and hash. Handoff 276 retains the earlier Production qualification on its own package set.

## Do Not Repeat

Keep read recovery inside surface resolution. Retrying the whole ribbon command could repeat provisioning or repair. A passing instrumented click alone does not establish why the original native call disconnected.

## Assumptions to re-verify

Confirm the active package set, session, warehouse and station before attributing a later report to this build.

## Open questions and blockers

Justin's visible retest remains pending. If the dialog recurs, identify the failing worksheet or table read and whether both attempts fail. The separate workbook-flashing reservation and the Production Check In replay gap remain open.

## Immediate next action

In the reporting Training warehouse, click **Viewer → Events → Start Recording**, then **Operations → Shipping**, and confirm Shipments opens and the recording can be stopped.

## Critical references

`modTS_Shipments.BtnOpenShipmentsForm`, `modShippingFormContext.LauncherSurfaceReady`, `Slice4beShippingRecordingLauncher.ps1`, `Test-Slice4beConfigCommands.ps1 -ShippingRecordingLauncherOnly -CheckViewerPublishedRead -CompileEvaluationProbesForTest -ViewerStartupPackageStateForTest SavedCopies`, Controls v1 and handoff 276.
