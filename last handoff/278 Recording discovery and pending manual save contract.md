# 278 Recording discovery and pending manual save contract

## Goal and release outcome

Slice 4be, Action Paths. Make a stopped manual recording identifiable and recoverable across Refresh and reopen. The owner requested a title, optional purpose, and a review with Save, Resume, and confirmed Discard.

## Current verified state

Last verified December 7, 2026 Pacific. Code branch work/d18-picker-save-repro at 6b98d403. Documentation branch work/perplexity-handoff218 started at 207f5b4. This investigation changed only this handoff and CURRENT.md. See handoff 277 for the deployed Shipping fix and existing unrelated work. Close Excel before another build or deployment.

## Decisions and constraints

Design v4.11, section 4be.4, requires the v1 name Recorded sequence and a Close entry on Stop. Owner approval of a D18 amendment is pending. Proposed behavior freezes the live capture at Stop, commits a required title and optional purpose on Save, resumes the same live capture on Resume, and records confirmed cancellation. A failed Save retains the live draft for retry. Existing v1 journals stay immutable. Preserve replay and guide inputs. Optional notes require a separate safe point after a logical action completes.

## Evidence and traceability

Read-only inspection of five recent starts verified every content digest, version sequence and predecessor link. Receiving closed with two actions, Production with five and Admin with four. Two other recordings closed with zero. No observation identifies their intended role. Of 35 paths in the current list enumeration Admin was eighth, Receiving 34th and Production 35th. ListPaths reads the Start header, uses filesystem enumeration order and assigns every row the same title. The Shipping launcher and form Close handler emit no cataloged action. A recording limited to those clicks can therefore close empty. CloseRun also deactivates the live recorder after a failed append. No append failure was observed in these five journals.

## Do Not Repeat

Do not infer a role for an empty journal, rewrite historical journals, or treat the previous Shipping launcher crash test as proof that opening Shipping records an action.

## Assumptions to Re-verify

The specific controls exercised in the reported Shipping attempt are unknown. Prior Shipping launcher qualification covered opening the form while recording. The four-role save/reopen workflow and optional notes have no new packaged qualification.

## Open questions and blockers

The normative amendment requires an owner decision before implementing the new lifecycle and journal contract. Optional notes may need a deferred UI handoff, because the Activity writer runs within the action handler.

## Immediate next action

After the owner decision, run a packaged manual Stop/Save failure test through the operator handler that proves capture and typed metadata survive a retry, before implementing the amended contract.

## Critical references

Design v4.11 section 4be.4 recorded-run journal and saved-run read surface refinements, modRecordingSession.CloseRun, modRecordingReader.Versions, modActionPathRead.ListPaths, modTS_Shipments.BtnOpenShipmentsForm, frmShipmentsTally.mBtnClose_Click, and tests/tooling/Slice4beShippingRecordingLauncher.ps1.
