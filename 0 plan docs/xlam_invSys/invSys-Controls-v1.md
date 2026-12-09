# invSys Form Controls v1

**December 8, 2026. Removed Shipping button during Run How-To.** When the published guide reaches a missing Shipping Close button, the runner names the failed step, button and recorded location immediately after Start. Verify shows the same explanation and saves the failed guide check. The packaged eight-step example displayed “Failed at step 8. The Close button is missing from Shipping Shipments / Shell.” This result applies to the Training candidate.

**December 8, 2026. Manual guide authoring and verification.** The owner approved control visits and committed edits by mouse, Tab or Enter, optional per-action notes from a floating recorder, and a default recorded-route and endpoint check. Expected Conclusion is an optional advanced check under the amendment. The packaged Shipping pilot passed 42 checks, including replay with a destination-specific example entered through Configure execution. An author opened Shipping, added a note, edited Ref, tabbed to Box, pressed Enter to visit Alternative, selected a Carrier and closed Shipping. The published guide retained the note and route across warehouse transfer. The runner reproduced the route automatically and saved the result. Renaming Ref failed at the changed step. Read-only fields retain the control visit without copying their displayed values. The broader control inventory, shipment and hold list handling, and operator acceptance remain open. The candidate can verify the instrumented Shipping route. An uninstrumented control visit can still be absent from the reference route. **Run How-To** opens Training execution setup. **Evaluate** checks the saved recording against the selected expectation. **View guide and run** opens a read-only comparison. Hover text explains these actions, and the recording-derived guide editor labels Expected Conclusion as optional. **Published Guides → Export** writes a JSON file to the location selected in Save As. The receipt build is loaded in normal Excel and shows the absolute path of a successful export. The field-recording and automatic verification changes described above are in the separate pilot build. The earlier package displayed only “Guide exported.” When Excel reports that Shipping navigation was omitted, open Admin Settings → Event Tracking, enable sequence capture for Shipping and Close Shipping, then save the tracking policy. That change applies to the next recording.

**December 8, 2026. Shipping launcher follow-up.** Start Recording followed by Shipping produced another surface lookup error on the reporting station. The launcher now checks the named tables on ShippingBackend first and can replace a disconnected cached form after verifying the captured workbook and session. A genuine read failure identifies the lookup that failed. Packaged checks cover native close/reopen, a pre-existing operator workbook, optional COM failures and continuous recording. The installed build passed 16/16 focused checks and 53/53 recording regression checks. Visible acceptance on the reporting station is pending.

**December 7, 2026. Shipping during an Action Path recording.** With recording active in Viewer → Events, the Operations ribbon's **Shipping** button opens Shipments for the captured operator workbook. If Excel disconnects during the read that checks the Shipping support tables, the launcher revalidates the session and the exact open workbook before making a second read. A persistent disconnect reports the failure. In the packaged test the viewer kept recording through that failure and **Stop Recording** still worked. Visible acceptance on the reporting station remains open. [Handoff 277](<../../last handoff/277 Shipping surface disconnect during recording.md>)

**November 27, 2026, Production Complete Run candidate.** An explicit worksheet output takes precedence over its Process filter. The ordinary button produced the selected second output and its SKU in the 55/55 packaged owner test. A guide author can save a local execution profile for a required Complete Run step. After Start, the runner waits while the operator selects a checked-in Process output or prepared worksheet output in Production. **Bind selected Production output** captures that selection. The operator clicks **Complete Run** in Production, refreshes Events in Viewer, then clicks **Check completion evidence** in Run How-To. **Next Step** becomes available for a later step after the check verifies this activity's Inventory events. These candidate controls still need visible operator acceptance.

**November 27, 2026, Published Guides with a required Production Complete Run step.**

On the new candidate, `frmActionPathRun.btnBindProduction` and `btnCheckProduction` share a row below the verification text. They appear while a Production step is pending. Binding displays the selected local artifact and disables further binding for that step. Checking an older publication keeps the step pending and directs the operator to refresh Events. After proof, both controls hide. A later required step has its own eligibility and binding.

**Predecessor classification.**
On the catalog 48 candidate, Configure execution reports “Execution is not configured for one or more guide controls. No actions were skipped or run.” Run How-To reports “Execution not configured for this exact guide version.” The first message addresses the guide author. The second applies to a signed-in Production operator opening that guide. A reader can still evaluate an observed completion against its exact published Inventory events. Operator acceptance for the proposed operator-required workflow remains open.

Both packaged cases passed, reusable Process 101/101 and worksheet output 107/107. Refusal preserved the two ordinary owner calls in each fixture and the saved inventory, publication and training records. [Handoff 275](../../last%20handoff/275%20B1%20Production%20Complete%20Run%20replay%20classification.md)

**November 27, 2026, Run all, Verify run and historical evaluation.**
For a Seed → Open Receiving guide, Start enabled after selection of an exact
destination bootstrap entity. Ordinary return opened the Receiving workbook
and Verify concluded. When the fixture dropped Seed's successful reply,
the runner stopped before Open Receiving. Verify matched Seed APPLIED and
its 21 destination keys, reported the missing required Receiving step
(`REQUIRED_STEP_MISSING`) and saved Failed. A fresh setup again required an
entity selection. Selecting the original closed recording, applying its guide
and evaluating again reproduced the failed result without executing either
action. These are packaged control checks on the handoff 270 candidate.

| Scope | Current evidence | Outstanding |
|---|---|---|
| B1 Run / Verify | Two-step Seed progression and interruption have packaged evidence. Operator-required Production Complete Run passed 125/125 for reusable Process and 129/129 for worksheet output on the isolated operator-04 candidate. Both tests used the ordinary button, exact event attribution and independent saved Inventory reads. | Visible acceptance of Bind, Refresh Events, Check and Next remains open. Production Check In is the next unregistered Production prerequisite. |
| B2 / B3 | Saved local evaluations and the accepted ordinary Seed walkthrough have scoped evidence. | Executable transfer, local revalidation and Admin result coverage, formal A and combined B3 technical and visible acceptance remain open. See the Plan 022 milestone matrix. |
| Operator acceptance | Justin accepted ordinary fresh and repeat Seed with a workbook-flashing reservation. | The packaged interruption tests collected no foreground-focus evidence. The separate flashing investigation remains open. |

**November 26, 2026, Start Run and Run How-To while Seed is returning.**
Two packaged control tests on the handoff 270 candidate each passed 25/25.
Start Run was disabled while the original Seed was returning. A separate
delivery to its Click handler reached the busy guard and returned. The
Published guides Run How-To button accepted the click, revalidated the guide
and returned with the same runner still visible. Each original run completed
once, enabled Verify and reopened in Ready after Close. These checks exercise
MSForms controls and handlers in disposable packages. The attended verdict
for ordinary fresh and repeat Seed and the open workbook-flashing finding
below retain their original scope.

**November 25, 2026, Start Run, Verify run and reopen after a lost Seed
acknowledgment.** On the handoff 270 builds, the packaged Start handler
stopped with a Failed run when the test dropped an already-applied owner's
return. Verify concluded from that run's applied Inventory event. The saved
dispatch still showed Failed. Reopening Run How-To enabled Start for a new
attempt and preserved the original recording, inventory and evaluation.
This is technical coverage. Justin's visible acceptance covers the ordinary
fresh and repeat Seed walkthrough, with the workbook-flashing reservation below.

**November 25, 2026, built-in Seed visible review — accepted.** Justin
accepted the destination Run How-To workflow on the five R1-5 builds
identified in handoff 271: “i think its fine for now, accepted”. From
Published guides, one Start ran Seed against the separate Training destination
without selecting a Receiving item. Direct Verify showed Awaiting. After
Justin refreshed Viewer Events and selected Verify again, it showed Concluded
for the applied event and 21 lines. A second explicit Start on the same
destination returned UNCHANGED. Verify displayed Failed and “Outcome
mismatch. Expected APPLIED.” It credited zero fresh sources. The displayed
explanation omitted the actual UNCHANGED outcome. Justin accepted it as
shown. Fresh and repeat run revisions spanned 113.35 and 26.47 seconds on
the review share. This acceptance covers the built-in Seed walkthrough only.

**Open usability finding from the same review.** Justin reported that workbook
windows repeatedly flashed in front of the form and made it harder to use.
During guide selection, a window capture showed the destination’s read-only
Config workbook visible alongside Viewer. The snapshots did not establish
which clicks caused the other flashes. On a focused retest, record native
window-show and foreground changes from each operator click through its
return. Background workbook reads should leave the active form visible and
usable throughout the action.

**November 25, 2026, Run How-To > Start Run and Verify.** On the isolated B1
bridge candidate, a guide configured for the built-in R1 Workflow Kit shows
the kit at setup. Start Run is available without selecting a Receiving item.
Receiving guides still require their item. On a fresh Training destination,
the Seed step completed and Verify credited the new Admin Seed event after
publication. On a destination already seeded, the step completed with the
owner outcome UNCHANGED and earned no fresh-effect credit. A separate run
stopped before Seed failed verification even with the earlier event loaded.
These are packaged test results. The installed review build and the visible
operator walkthrough have separate acceptance records.

**November 25, 2026, Published Guides > Configure execution.** The B1 test
candidate can save the built-in R1 Workflow Kit as the DataSet input of an
Admin Seed step. A separate Training warehouse imports the source guide and
saves its own execution profile. Its inventory stays intact during Configure.
Run How-To opens that exact profile. On this candidate Start Run still asks
for a Receiving entity, and the Seed step ends Unknown without an owner event.
Packaged profile binding passed. Visible acceptance and Seed replay remain open.

**November 24 Admin > Add/Edit Inventory > Delete Item.** D18 catalog 49
identifies the confirmed retirement command as ADMIN_INVENTORY_DELETE.
The test on catalog 48 retired two exact entities and preserved the extra
columns, but the original click and its event were missing from Action
Paths. Focused RED was 29 passes and five failures. The control's guide
conclusion must distinguish a verified new retirement event and catalog
save from a confirmed catalog save without a new event.

**November 24 Published Guides title-bar X.** With Excel's callback held
until after a reopen, the old reader blocked the replacement's X. Two
checks failed. On the reader-reopen build each window keeps its own close
request. Both readers closed, and the reopened picker could still be
cancelled. The packaged timing suite passed 19/19.

The installed reader-reopen build subsequently passed all 99 signed-in NAS
curation checks without intervention, including both repeated Close buttons,
the picker X, native search, single-click Create Guide, revocation and source
integrity. One click showed Create Guide feedback in 176 ms and the editor in
2.58 s. A regular Excel launch loaded all five verified VBA projects.

**November 24 NAS form retest.** On the live-close build, Published Guides
opened in 2.50–3.16 seconds and closed in 1.27–1.51 seconds across two
one-click cycles. Choose tracked actions opened in 5.17–5.32 seconds and
closed in 1.30–1.32 seconds. Its title-bar X unloaded the reopened form.
An immediate replacement stayed usable and closed with Cancel. Native
Search filtered the displayed actions and retained the selected identity
without per-key Core reads. Create Guide from selected actions acknowledged
one click in 184 ms. The broader curation trial stopped at a later
automation refusal during the permission test. The workstation's ordinary
Excel startup loaded all five live-close projects from the checked paths.

**November 24 Admin > Inventory > Add Item.** D18 catalog 48 assigns
`ADMIN_INVENTORY_ADD` to the actual Add Item command. Its completed result
requires the creation owner's exact saved event. Choosing Add Item Mode has
its own navigation ID. On catalog 47 the enabled-policy fixture saved the
new entity and event but produced no Add Item activity. Tracking off still
allowed the same business action. Focused RED was 27 passes and six failures.

The catalog 48 Add Item build passed 96/96 through the real control and the
creation owner. This included saved, pending, partial and pre-write refusal
outcomes, the original actor signing out, tracking disabled and an optional
recording write failing at entry or completion. In both recording failures
the ordinary inventory action saved and the operator received one warning.

**November 24 Create Guide feedback.** Action Paths and Choose tracked actions
temporarily append “ - Opening guide...” to their title when Create Guide is
clicked. The ordinary title returns when opening finishes. On the new build,
the NAS recorded-run entry showed the feedback in 196 ms, the editor in
3.11 seconds and one loaded form at 5.52 seconds. The first display uses
the validated draft source and activation rechecks the binding. The prior
build first responded at 5.43 seconds and reported the loaded form at 7.81.
The new draft's status reads “Draft only. Authored instructions do not prove
that a task ran.”

**November 24 populated NAS guide library.** Two published versions appeared
in the signed-in Training fixture. Native typing updated the list in 23–26 ms,
the no-match query cleared it in 76 ms, and clearing restored both rows in
26 ms. The Close button and title-bar X each unloaded the reader. One native
Create Guide click on the selected recording opened one editor. It took
5.40 seconds to appear and 7.88 seconds before Excel answered the form-count
read. First-click feedback and initial load time need improvement.

**November 24 picker close correction.** On the deferred-close build, X
hides the picker and Excel unloads that exact instance after the native
event returns. In the 31-action NAS fixture the reopened picker disappeared
from both Windows and the VBA forms collection in 3.18 seconds. The
replacement picker stayed open on immediate reentry and its Cancel button
disposed it. The full 34-check NAS trial passed. Open took 4.97 seconds,
single-key Search updates took 33–47 ms and clearing restored all rows
in 31 ms.

**November 24 NAS picker review.** In a fresh Training warehouse on the UAT
share, a 31-action picker opened in 3.98 seconds. The first typed character
appeared in 36 ms, the next two in 27 ms each and Backspace in 28 ms.
A no-match query cleared the list in 59 ms. Clearing the query restored all
31 rows in 28 ms. Caption filtering returned exactly the expected actions,
including restoration of the previously selected action, with zero per-key
Core library or policy reads. Cancel disposed the picker. After reopening,
the title-bar X destroyed the visible window but left one VBA picker loaded
ten seconds later. This is a failed close check on the November 23 packages.

**2026-11-24 Choose tracked actions Search.** Native Search on a disposable
31-action publication updated single-key results in 28–43 ms. A no-match
query showed zero rows in 84 ms. Clearing restored all 31 rows in 30 ms.
The selected action survived a filter that hid it. Opening the picker took
1.80 seconds. These measurements are from the local validation host.

**2026-11-23 Choose tracked actions title-bar X.** The November 22 picker
survived a native close request after reopening. Its QueryClose handler
cancelled the close and called back into the parent to unload the same form.
The corrected Operations picker lets Excel complete the close and releases its
selection and its exact owner reference. The focused curation suite passed
77/77, including native X, subsequent reopen, Cancel, parent/Viewer closure,
source integrity and immutable guide saves. Search, labels and control IDs
retain their existing contracts.

**2026-11-23 repeat-click verification.** The November 22 packages passed
92/92 in the disposable action-picker fixture. Published guides and Choose
tracked actions each opened and closed twice with one native click per action.
Both the child window and loaded form were gone after each close. One click
on Create guide in the picker displayed the editor. After reopening, Search
found the exact actions for a displayed caption, retained selected ActivityIds,
cleared the list on no match and restored all three rows on clearing the text.
The separate populated guide suite passed 195/195. One click on Create guide
for a selected recording displayed the editor. Published guides Search
restored both saved versions after clearing a no-match query, and its Close
button and native X disposed the reader. The reported automation error did
not occur in either run. A separate picker native X trial stopped during
cursor restoration, before sending the close message. Larger-list NAS and
operator acceptance remain open.

**2026-11-23 single-click check.** On disposable copies of the November 22
candidate, one native click opened the empty Published guides reader and one
click closed it. Both its window and loaded form were gone. Cursor restoration
failed during the second opening, before the second Close could be evaluated.
One-click Create guide, picker Search after reopen, both repeated Close actions,
and visible NAS acceptance remain open. See handoff 262 for the focused run.

**2026-11-23 visible review provenance:** The reported Choose tracked actions
unfiltered Search, slow Published guides Search and nonclosing forms were
observed in an Excel process whose running VBA projects all pointed to the
older `validation-action-search-final-20261120` packages. The Add-ins list
pointed to `validation-search-extension-20261122`, but it did not replace the
already loaded projects. The older Published guides **Search name, tags or ID**
label was visible. This is not candidate acceptance or candidate RED. Excel
closed normally with zero open workbooks. Fresh-process candidate review of
both Search controls and Close/X remains open.

**D18-SEARCH-INPUT-02 candidate checkpoint, 2026-11-22:** Choose tracked
actions Search actions and Published guides Search Subject, Title, Tags or ID
now filter their Core-authorized loaded headers locally in the isolated
`validation-search-extension-20261122` candidate. Actual packaged handler
gates passed 75/75 and 182/182; native keyboard-to-painted-list gates passed
81/81 and 194/194 on three action rows and two guide versions, with natural
Excel exits. Search makes zero per-key Core library/policy reads; explicit
selection, Create and Refresh retain current Core checks. The retained Close
button and native X regression passed; transfer passed 21/21. Search labels,
ControlIds, guide schema, recording semantics and release deployment did not
change. Larger-list NAS
operator acceptance and final 4be-A gates remain open.

**Published guides Close checkpoint, 2026-11-21:** The actual packaged Close
button, title-bar X and originating Viewer closure now dispose the reader.
Focused RED was 176 PASS / two Close failures; the isolated deferred-cleanup
build passed 178/178, including retained layout, current-policy, exact-guide
and source-byte checks, with natural Excel exit. The form's existing Close
contract and ControlIds are unchanged. A scheduling failure leaves the reader
visible with **Unable to close Published guides. Use Close or try again.**
Visible NAS confirmation remains open.

**Approved D18-SEARCH-INPUT-02, 2026-11-22 (Justin, this conversation):** The
Choose tracked actions Search actions and Published guides Search
Subject/Title/Tags/ID were slow in visible NAS review. Architecture v4.11
requires local per-character filtering of previously authorized metadata with
full current Core checks on selection, creation and Refresh. This explicitly
supersedes D18-COURSE-01's per-search-action Core check for local filtering
only. Approval authorizes test-first implementation, not acceptance.
The Close/X correction has packaged evidence above. Protect both search
controls with actual packaged handlers and visible operator evidence before
marking them accepted.

**Version:** 1.798 -- visible review provenance corrected; candidate NAS review open;
Published guides Close packaged GREEN;
D18-COURSE-01 packaged guide evidence in progress;
D18-RECORDING-LIST-01 proposed, not approved; final 4be-A acceptance pending.

**D18-COURSE-01 packaged checkpoint, 2026-11-21:** Subject is separate from
Title (`Name`) and raw recording rows. The packaged editor, Save, Published
guides and expectation route passed 177/177 with exact Subject/Title storage,
four labelled list columns, Subject search, current-policy reads and layout
checks. The guide transfer route passed 69/69, including Subject/Title export
and import and imported-origin wording. The real picker/editor route passed
61/61, including per-character Subject responsiveness, buffered flush, stale
Cancel/X refusal and sorting two subjects opposite creation order.
Published-guide Edit passed 60/60:
Subject and Title reopen, append together in schema 3 with exact predecessor
binding, and leave earlier version/source bytes unchanged. The same five
instrumented XLAMs compiled in each route. The static scan has 391 components,
6767 procedures, 193 duplicate candidates, 7 same-project late bindings,
290 unresolved candidates and 30 warnings; those four counts match the
2026-11-20 scan. This is packaged evidence, not visible NAS
course acceptance or 4be-A acceptance. Legacy schema 1/2 read/edit, broader
release regressions and operator review remain open.

**Approved D18-COURSE-01, 2026-11-21:** The Action Path guide editor changes
the **Guide name** label to **Title** and adds a separate **Subject** field.
Subject groups authored learning guides; the title can convey author-chosen
lesson progression. Tags stay independent. New and revised Save guide actions
require both fields; buffered typing and Cancel/X behavior retain the approved
D18-GUIDE-INPUT-01 safeguards. Published guides will show labelled Subject,
Title, Version and Tags columns, sort/group by Subject then Title, and search
those fields and exact ID through the existing current-policy Core read.
The fast local filter remains specific to Saved recordings. Older guides show
Unassigned without rewriting them; exact version, visibility, transfer and
provenance protections remain. Recordings receive no course label. The current
validation candidate implements these controls and has the focused packaged
evidence above. Legacy compatibility, broader regression and visible NAS
review are still required before acceptance. See Architecture v4.11
D18-COURSE-01 and Plan 022.

**Manual recording review, December 7, 2026.** In Viewer → Events, Stop Recording pauses collection and opens Review recording. Enter a title and an optional purpose. Resume recording keeps the same sequence. Save recording publishes the reviewed actions. A storage failure leaves the draft available for retry in the same Excel session. Discard requires a second click on Confirm discard. Keep draft returns to review. Closing the review window keeps the draft paused. Stop Recording reopens it. Restarting Excel ends the draft.

Saved recordings appear newest first. Search recordings filters the loaded titles, purposes, timestamps, areas and IDs. The list shows a fallback name for an older recording and omits confirmed cancellations. Shipping and Close Shipping are sequence-eligible navigation controls in catalog 50. An earlier saved policy must be updated by an authorized administrator to include those controls. The candidate passed 53/53 packaged recording checks and 104/104 Receiving guide/replay checks. Visible acceptance on the reporting warehouse is pending.

**Action Paths Search visible NAS review, 2026-11-21:** Justin reports that
Search recordings works in the disposable WHT7025AE library with 29 saved
recordings. The screenshot shows a query filtering the list; this is qualitative
operator evidence, without measured key latency. The two visible fields remain
the repeated **Recorded sequence** title and a UTC timestamp, so the rows do
not identify a recording's content or distinguish similarly named runs well.
**Choose tracked actions** and guide naming do not change these saved-recording
rows. List usability remains open; this review does not accept 4be-A or change
the approved search behavior.

**Proposed Saved recordings columns, D18-RECORDING-LIST-01 (approval
pending):** Replace the repeated visible title/timestamp presentation with
labelled Started (UTC), Recorded by, Actions and Capture state metadata,
newest first. Keep exact ActionPathId hidden for selection. Authorized
Open/Refresh obtains validated, policy-permitted metadata; per-character
Search stays local and current-policy selection still gates evidence. No
observations or control captions become cached search text. The fixed journal
Name and guide authoring remain separate. This is a proposed UI contract,
not an accepted behavior or change to a deployed XLAM. Protect it with a
packaged form-handler RED/GREEN, layout/read regressions and visible NAS
review after Architecture approval.

**Action Paths Search larger-library setup, 2026-11-21:** On disposable NAS
warehouse WHT7025AE, the actual Viewer Start/Stop controls created 28
additional empty recordings, bringing the saved library from one to 29.
All 29 have a Stopped Close entry; no capture remains active. The first 27
new runs closed in the guarded sequence. One later Stop click did not take
effect during the sequence; a separately observed guarded Stop closed that
run. The existing files were preserved. This prepares a live Search usability
check; no operator responsiveness result has yet been recorded. No product
source, XLAM, ControlId, wording or D18-SEARCH-INPUT-01 rule changed.

**Action Paths Search native keyboard checkpoint, 2026-11-20:** The test-only
visible fixture now saves disposable instrumented XLAM copies before Viewer
entry, keeps a saved operator host open, and clicks the owned Search textbox
once before a continuous native typing sequence. The packaged fixture passed
**152/152**, including six exact-text, list, selection and latency steps with
seven disposable recordings; measured key-to-result times were 4.5–49.7 ms.
All five XLAMs compiled, Excel exited naturally, the operator-host bytes and
identity were preserved, and the five candidate XLAM hashes were unchanged.
This is focused native diagnostic evidence, not a pinned release qualification
or larger-library NAS operator acceptance. No product source, ControlId,
wording or D18-SEARCH-INPUT-01 contract changed. See report 026.

**Viewer startup diagnostic, 2026-11-20:** The visible native Search fixture
stops before Search at `frmInventoryViewer.SetWarehouse`, specifically its
caption assignment, when test probes are compiled but unsaved in memory.
The existing stage probe reproduced `80010007` with original read-only XLAMs
with and without a saved operator workbook, and with writable unsaved copies.
Saved disposable probe copies completed Viewer startup in both host states.
This isolates a test-fixture package-state problem; it is not a product RED
or native Search result. Candidate XLAM hashes and warehouse bytes were
preserved, and Excel exited naturally. See report 026 and handoff 256.

**Action Paths Search package-identity retest, 2026-11-20:** Excel's startup
Admin and Operations entries still named the November 16 review copies;
Core and Domain entries named the November 20 candidate. The old Operations
source calls `RefreshPaths` on every search edit. After the two startup entries
were temporarily changed, live Excel reported all five November 20 add-ins
installed from the candidate folder. On disposable WHT7025AE with one saved
recording, Justin reports normal, prompt typing, matching/no-match filtering,
Backspace/clear restoration, and evidence/action clearing after selection,
without an error. The exact Operations file loaded in the earlier slow session
was not captured. Native latency at scale remains unmeasured, and the visible
automation fixture still stops before Search at Viewer open with `80010007`
until its unsaved-probe setup is corrected.
No ControlId, wording or product source changed; `deploy/current` remains
untouched. See report 026 and handoff 256.

**Initial native Action Paths Search review, 2026-11-20:** Justin reported
extremely slow typing while Viewer Events Search and the picker were
responsive. The exact loaded Operations path was not captured in that session;
the mixed startup registration above is a strong explanation, not proof of
historical loaded identity. The 130/130 packaged result below remains valid
within its tested scope and does not close automated native timing or 4be-A.

**Action Paths Search implementation checkpoint, 2026-11-20:** The
approved local-header filter is implemented in the Operations form. A focused
packaged actual-handler RED on the prior five XLAMs was **123 PASS / 4
behavioral FAIL**; the final candidate was **130/130 GREEN** with natural Excel
exit. The new checks cover no per-key policy read, selected-evidence clearing,
live filtering, filtering after journal removal, authorized Refresh, current
policy on reselection, cached headers after a policy change, and sign-out and
warehouse-switch clearing. All five candidate XLAMs built and compiled;
local layout and reader integrity checks passed. This changes
no control, ControlId or displayed wording. Native keyboard responsiveness
on the disposable NAS warehouse remains an operator acceptance gate; the
validation build has not replaced `deploy/current`.

**Approved Action Paths Search input, 2026-11-20:** Like
the existing Viewer Search, `txtPathSearch` filters the previously loaded
recording headers immediately as the operator types. It does not open Config
or the NAS per character. Each edit checks the captured session locally,
clears selected evidence and disables dependent guide/evaluation actions.
Selecting a row rechecks current policy before showing evidence or enabling
actions; the existing `btnPathRefresh` reloads headers under current policy
and reapplies the text filter. Already loaded headers may remain filterable
after an external policy change until Refresh, but cannot authorize access to
observations. This is the explicit exception approved in Architecture v4.11;
no new control, ControlId or displayed wording is added. The earlier 122/1
RED proved per-character NAS rereads; the experimental 128/128 builds do not
qualify. Visible NAS usability and 4be-A acceptance remain open.

**Guide transfer policy checkpoint, 2026-11-20:** Test tooling now authors a
catalog-29-only guide through the actual Settings, publication, action picker,
guide Save and Export handlers. The unchanged five-XLAM candidate passed the
separate packaged policy/activity gate **426/426** across control-off, user-off,
older-policy, unavailable-store and recovery cases. Excel closed naturally;
settings and all five package bytes were preserved. This closes the historical
fixture gap below, not human acceptance. No ControlId or wording changed.

**Viewer published-read/recording checkpoint, 2026-11-20:** The unchanged
five-XLAM candidate passed the separate packaged gate **80/80**, including
five compiles, actual Events read/filter/detail handlers, policy visibility,
Start/Stop/Cancel recording, repeated actions, interrupted runs and an ordinary
Viewer user's own run. Excel exited naturally; local layout and detail captures
exist. This remains technical evidence, not the required operator comparison.
No ControlId or displayed wording changed.

**Viewer groups/publication checkpoint, 2026-11-20:** The unchanged
five-XLAM candidate passed the separate packaged Events group and Admin
publication regression **86/86**. It covered pagination/search, complete
exact-key groups, 5,000-group retention, owner source coverage, replacement
failure, and empty/dirty Shipping sources without invented state. Excel closed
naturally; a local visible capture exists. Human acceptance remains separate.
No ControlId or displayed wording changed.

**Settings checkpoint, 2026-11-20:** The unchanged five-XLAM candidate passed
the separate visible packaged Admin/Operations Event Tracking Settings route
**202/202**, including policy, user options, detail profile, personal Action
Path preference, saved-copy restart and close/reopen context binding. Both
Excel processes exited naturally; captures and the restart receipt are local.
This does not replace visible operator acceptance. No ControlId or wording changed.

**Event Detail checkpoint, 2026-11-20:** The unchanged five-XLAM candidate
passed the separate packaged Event Detail regression **81/81**, including five
instrumented compiles, multiline Operations/Admin text, saved profile refresh,
read-only geometry, and invalidation after sign-out or target change. Excel
closed naturally. This run did not repeat the prior native cursor scrolling or
screenshot gate and is not human 4be-A acceptance. No ControlId or wording changed.

**Older-policy transfer checkpoint, 2026-11-20:** The packaged policy gate
passed 211 checks before a fixture prerequisite stopped it. The fixture
initially labelled a catalog-47 policy as catalog 29 while removing only two
catalog-30 controls. After test-only correction to retain catalog-29 controls,
the full run passed 412 checks and failed 14 expectations that assumed the
current guide remained exportable/importable. That guide contains newer
controls, so the valid older policy hides its content. Test tooling now refuses
this invalid guide prerequisite; a catalog-29-only guide was still needed at
that point. No product behavior, ControlId or
displayed wording changed; that historical attempt was not GREEN.

**Guide transfer and comparison checkpoint, 2026-11-20:** The unchanged
candidate passed packaged Export/Import round trip **68/68** and a separate
recorded-transfer/diagnostic comparison **496/496**. Both Excel runs closed
naturally, though the latter native exit was slow; no visible modal or Excel
Application fault was found. This is technical evidence, not human
How-To/Diagnostic/Compare both acceptance. No ControlId or displayed wording
changed.

**Guide preference restart checkpoint, 2026-11-20:** The unchanged candidate
passed the packaged saved-copy restart **28/28**. A new Excel process restored
the saved view choice, did not auto-pair a guide/run or infer an evaluation,
and retained exact evidence after explicit pairing. Training, Config and
probe packages were preserved; both Excel processes exited naturally. Human
NAS list usability and How-To/Diagnostic/Compare acceptance remain open. No
ControlId or displayed wording changed.

**Current-candidate chain and live-role checkpoint, 2026-11-20:** The
unchanged guide-input five-XLAM candidate passed the isolated ordered Release
1 technical chain **33/33**, including packaged D14 protection, settings
restoration and the reviewed static warning ratchet. A separate live-role
regression passed **48/48**. Excel exited naturally after each run, with no
Excel Application Error/Hang events in the checked window. These technical
results do not establish human B0, visible NAS guide-list usability or final
4be-A/Release 1 operator acceptance. No ControlId or displayed wording
changed.

**Receiving B0 current-candidate checkpoint, 2026-11-20:** The unchanged
guide-input candidate passed the full saved-copy, visible-capture replay
**121/121** in the exact retained B0 check order. All four required scope
flags are true, with six source steps; `B0Accepted=false` remains explicit.
Excel exited naturally and the checked Application fault window was clear.
This is technical replay evidence, not human B0, 4be-A or Release 1
acceptance. No ControlId or displayed wording changed.

**D18 stale-authority input-order checkpoint, 2026-11-20:** The packaged
guide-handler run passed **56/56** on unchanged candidate XLAMs. Dirty Save
refused under stale session, policy and `ACTION_PATH_MAINT` authority; native
Cancel and window X discarded dirty text without Core `WriteText` or guide
publication for each of those conditions. Five instrumented compiles passed;
Excel exited naturally. This closes the focused D18 input-order matrix, not
visible NAS list usability, live-role, full-chain or 4be-A acceptance. No
ControlId or displayed wording changed.

**D18 guide-input static checkpoint, 2026-11-20:** The current scan retained
9 literal and 45 unresolved dynamic calls and 43 split-module candidates.
Three duplicate-body groups above the 2026-11-14 candidate are the required
four-field `Exit`, `KeyDown` and `MouseDown` MSForms handlers in
`frmActionPathGuide`; Plan 022 records the explicit reviewed exception. No
ControlId, form wording or acceptance status changed. Final static and
Release 1 gates remain open.

**D18 guide-input and paired-view checkpoint, 2026-11-20:** The unchanged
isolated five-XLAM candidate passed five instrumented compiles, focused
actual-handler input **50/50**, saved-copy Viewer/guide **171/171**, and
guide evaluation/How-To/Diagnostic/Compare **247/247** in separate natural-exit
Excel runs. Dirty reorder/removal preserved the prior StepId and exact saved
text; expectation entry and draft rebind flushed once, same-source reuse kept
the local buffer, and stale dirty Save refused while Cancel/X discarded without
a Core write. Earlier compound preservation failures were fixture assertions:
two Admin policy saves and an intentional Start/Close pair added bounded records;
four personal preference saves added four matched activity pairs. All earlier
guide, source and activity bytes, Config and business publication remained
unchanged. No product package, ControlId, displayed wording or architectural
rule changed in this correction. Dirty stale policy/capability ordering,
static, live-role, B0, full-chain, restart, visible NAS list usability and
operator acceptance remain open; 4be-A is not accepted.

**D18 guide-input candidate, 2026-11-19:** The approved four-field local
buffer and previous-StepId contract is present in draft Operations source.
The isolated five-XLAM packaged handler run passed **43/43**: typing caused
no per-character Core write, Tab and mouse transitions flushed once, Save
persisted exact text on the intended step, and dirty Cancel/X discarded
without a Core write or publication under stale authority. Five instrumented
package compiles passed. The retained Viewer/guide run passed **169/171**;
guide-library and guide-expectation source/activity preservation assertions
remain failed pending exact pin diagnosis. No new ControlId, displayed wording
or architectural rule was introduced. These results do not qualify the
broader candidate, visible NAS usability or 4be-A acceptance.

**D18 guide-input D13 stop, 2026-11-17:** An expanded unchanged-package
fixture passed 28 checks and failed 12 behavioral checks: four incremental
input timing checks, four per-character Core-write checks, three ordinary-blur
flush checks and the dirty step-switch flush check. Exact text, prior StepId
content, both Save routes and source bytes passed. The next native Cancel/X
test could not qualify: its first variant did not find an automation button,
the second could not foreground the form, and the third stopped when native
cursor restoration failed (`SetCursorPos=False`, Win32 error 0). The last
run therefore reported 28 PASS / 13 FAIL, including one harness exception.
Excel later exited naturally. No guide form or package change was made.
Testing stopped under the local verified-input-failure rule; the actual
Cancel/X zero-write proof, packaged GREEN and operator acceptance remain open.

**D18 guide-input approval, 2026-11-17:** Justin approved the Architecture
v4.11 buffer and event-ordering contract. `txtGuideName`, `txtGuideTags`,
`txtGuideInstructions` and `txtGuideStepInstruction` may buffer keystrokes
locally; dirty text must flush through guarded Core before dependent actions
and Save. The previous editing StepId owns dirty step text; Cancel and window
X discard before focus-exit flushing, including stale authority. D13 must
cover actual event sequences and exact persisted text before product changes.
No handler change, packaged GREEN or operator acceptance is claimed yet.

**D18 guide-input preapproval checkpoint, 2026-11-16:** The final packaged candidate
returned 24 PASS / 3 FAIL through actual guide form handlers. Name,
instructions and selected-step instruction retained exact text but took
19.89/26.36/23.95 seconds for 20/25/22 characters. Both guide Save routes,
Cancel and source preservation passed. Action/step selection passed its local
timing thresholds, but Justin reported poor NAS list usability. Architecture
v4.11 then proposed `D18-GUIDE-INPUT-01`: local, unsaved keystroke buffering with
guarded Core flush before dependent actions and Save, with refusal on stale
context. At that checkpoint it was **not approved or implemented**; existing control
wording/IDs are unchanged. Packaged GREEN, operator usability and 4be-A
acceptance remain open.

**Guide-input event-ordering refinement, 2026-11-16:** Dirty step instruction is
bound to its previous editing StepId, independently of the selected list row;
step change, reorder, removal or reload must flush that exact step before
loading another. Cancel and window X discard dirty text before any ordinary
focus-exit flush, even if focus events fire first; stale authority cannot
cause a `WriteText` call or publication on those paths. D13 must exercise
these actual form event sequences, plus tags, focus exit, expectation
entry/return, refresh/rebind, Save while focused, and exact persisted text
and step assignment. This was proposed before the 2026-11-17 approval above;
the refinement did not change a product control or visible acceptance result.

**4be-A guide-editor operator finding, 2026-11-16:** Justin's disposable
Training review visibly published guide version 1; read-only storage inspection
confirmed one guide file and no pending save. He reported very slow action/step
lists and title/instruction typing. Current text Change handlers call Core's
source/policy/session/capability guard per character; this remains a suspected
cause because the timed test confirms the symptom without isolating the guard.
This Save is not the required How-To/Diagnostic comparison or 4be-A
acceptance. No ControlId, displayed wording, product handler or Architecture
v4.11 contract changed.

**4be-A disposable Inventory source diagnosis, 2026-11-16:** Read-only ACE
inspection of WHT7025AE's `InventoryLog$` worksheet found 227 rows, one with
nonblank EventID and EventType but blank `System_Key`; required publication
headers were present, `ROW` was absent, and the workbook hash was unchanged.
Core rejects such a row in its exact-identity publication reader. The query
did not establish whether this row is inside the source ListObject, so the
cause of the visible Inventory warning remains unconfirmed. No data was
repaired or mapped; the disposable operator review remains open. No
ControlId, displayed wording or Architecture v4.11 contract changed.

**4be-A empty Shipping Holds source, 2026-11-16:** The owner legitimately
persists a zero-byte local Holds file when no rows remain. The Operations
publication reader classified it as unavailable. Actual-handler packaged RED
was 69 PASS / 1 FAIL on the unchanged XLAMs; an incomplete first correction
was 85/1. PR17's final reader guard passed the full publication gate 86/86:
the existing empty store was Available with zero groups/lines and no invented
current-state entry; the test-owned source was restored byte for byte and
the nonempty owner rows remained available. All five packages cold-compiled.
A fresh native-audited Release 1 chain passed 33/33 with natural Excel exit,
restored settings, five unchanged package hashes and zero Excel Error/Hang
events. This current candidate has not been republished in disposable NAS
warehouse WHT7025AE, so its prior Events artifact still reports the earlier
Shipping Holds status. Inventory source validation remains a separate gap.
No ControlId, displayed wording or Architecture v4.11 contract changed;
human 4be-A acceptance remains open.
The 121/121 technical B0 replay predates this Shipping-reader rebuild; final
candidate B0 qualification is still required.

**4be-A picker and reviewed candidate, 2026-11-16:** The first Training
preview's **Choose tracked actions** selection was protected with a focused
packaged test using five actual stopped-recording actions and 23 published
candidates. On the prior XLAM, 16 checks passed and the first-selection
response check failed at 10.39 seconds. PR17's Operations form change sends
only changed visible rows to the existing Core guard. On the rebuilt five
XLAMs, the same real-handler gate passed 17/17; first selection took 0.84
seconds, both guide Save routes persisted their separate immutable versions,
Cancel closed the owned draft, and source activity bytes were retained.
Direct curation remained 70/70; early Receiving B0 replay was 121/121
technically, with human `B0Accepted=false`.

The packaged D14 regression passed its six exact checks. Static warning
review passed 6/6 and retained changed-source refusal. One 32/32 internal
Release 1 chain run had an independent Excel Error 1000 and is not clean
qualification; after the controller gained a native fault check, a fresh
33/33 run passed with zero Excel Error/Hang events, natural closure, restored
settings and preserved XLAM hashes. A matching review copy is open for a
second disposable Training preview, whose human result is pending. The
earlier `VBE7.DLL` crash remains unassigned. Inventory and Shipping Holds
Events source availability, ordinary `ACTION_PATH_MAINT` onboarding, human
B0, 4be-A and Release 1 acceptance remain open. No ControlId, displayed
wording or Architecture v4.11 contract changed.

**4be-A human preview, 2026-11-15:** In approved disposable NAS warehouse
WHT7025AE, a test-only `ACTION_PATH_MAINT` grant and saved tracking policy
version 1 enabled recorded-control capture. Core published and read the current
Events artifact; the visible Viewer showed 23/23 available groups and 26 lines.
Inventory and Shipping Holds sources remained unavailable, so this is not
complete source coverage. A stopped Receiving recording retained five distinct
controls and ten requested/result observations, with no expected conclusion.
The visible Viewer showed four controls because its publication preceded the
last result and Close; a later publication/Refresh was not completed.

The operator reported an unresponsive **Choose tracked actions** form, then an
attempted guide Save. No guide version was written. Excel 16.0.20527.20196
crashed in `VBE7.DLL` (`0xc0000005`); causation and the editor entry route are
unproved. AutoRecovered review/Receiving workbooks were left untouched for
inspection. Justin later confirmed no open Excel files were saved; the original
review host remained unchanged, while residual AutoRecover status is unknown.
Existing packaged Cancel/guide tests do not qualify this human path.
This is a visible acceptance blocker, not 4be-A, B0 or Release 1 acceptance.
No contract, ControlId, caption or XLAM changed. D13 implementation waits for
a focused packaged behavioral RED after safe Excel recovery.

**4be-A operator-review setup, 2026-11-15:** A disposable Training warehouse
review and exact guide/run comparison were prepared; no human result had yet been recorded.
Current Create Warehouse bootstrap provisions the initial user with `ADMIN_MAINT`
and `RECEIVE_POST`, but leaves `PinHash` empty and grants no `ACTION_PATH_MAINT`.
Normal sign-in rejects that account. Admin Users & Roles exposes six role choices
and its Core save command cannot grant `ACTION_PATH_MAINT`.
Consequently **Create guide**, published-guide edit and transfer are unavailable
to that newly created user until credential and guide-right setup exists. Existing
test fixtures insert the guide right into disposable Auth data; such setup does
not prove ordinary user-side onboarding. This records observed reachability only;
no new control, permission rule, wording or acceptance is approved here. An
explicit contract decision and D13 coverage are needed before implementation.

November 24 proposal, awaiting owner decision. Create Warehouse would show
masked PIN and confirmation fields for the initial destination Admin. Users
& Roles would expose a separate **Maintain Action Paths** choice for a
selected user in the current warehouse and station. The packaged acceptance
path would use ordinary first sign-in and explicit grant, authoring and
revocation. These proposed controls are not available in the current build.

Later November 24, Justin approved both controls from docs `52184a4`.
Create requires matching private entries before creation and clears them on
completion or cancel. Users & Roles changes guide rights only on explicit
authorized Save for the captured scope. An omitted legacy choice preserves
the grant. Verify masking, tab order, feedback, Close/Cancel, immediate
open-editor revocation, cold restart and absence of credential traces.
On the catalog 48 baseline the real Create button accepted blank input and
created a Training destination. In an existing directory, an account-write
fault left a publish-eligible partial hub that blocked ordinary Create retry.
Handoff 266 records the recovery failure. Justin subsequently approved cleanup
of proven attempt-owned files and empty directories.

**November 24 implementation.** Create Warehouse has two masked fields, **Initial
Admin PIN** and **Confirm PIN**. An authorized creator enters them for the
initial destination account. After successful creation, the creator remains
signed in to the source. Users & Roles has a **Maintain Action Paths** checkbox.
Select the account, clear **Roaming** and select the signed-in warehouse and
exact station to inspect its saved choice. Changing that choice and clicking
**Create / Update** grants or revokes it. Saving other roles preserves the guide choice.
Changing the user or scope with a pending guide choice displays the existing
reselection message immediately. The final candidate passed 59/59 focused
Create and scope checks, 39/39 ordinary guide onboarding checks, 110/110
Create regressions, 259/259 Auth and Users & Roles checks, and 175/175 Create
recording checks. Justin's visible review of both controls is pending.

**November 25 operator feedback.** Justin reported that the search tools
worked as expected and the controls he tried worked. The exact build and
controls exercised in that session were unspecified. The full private
Create → Sign In → Grant → Author → Revoke walkthrough and formal 4be-A
acceptance remain open. Justin moved development priority to 4be-B for
the next branched chat. The picker’s missing no-match explanation remains
an open 4be-A finding.

**D13 current-package early B0 replay checkpoint, 2026-11-14:** V20's five
XLAM bytes differ from the current validation candidate, so standalone v82
rechecked Receiving replay. It passed 121/121 exact ordered identities; all
four required scope flags were true and all 10 proof-critical checks passed.
Natural Excel closure, settings restoration, five package hashes, desktop
monitor and delayed native audit passed. Representative setup, completed,
stopped and resize captures were reviewed. `B0Accepted=false` is the
harness's deliberate status marker: human B0 and 4be-A acceptance remain
open. No product, ControlId, wording or contract changed.

**D13 current-package UOM guide identity checkpoint, 2026-11-14:**
Standalone v81 re-pins the test controller's exact list to the historical
74 identities in order plus six `InventoryPartialChoices` identities.
The unchanged packaged Inventory UOM guide passed 80/80 unique ordered checks,
closed Excel naturally, restored settings and recorded zero desktop or
delayed Excel faults. V72 run 08's prior 74-name mismatch was test-list
drift, not product RED. No XLAM, ControlId, wording or contract changed;
broad Inventory and 4be-A acceptance remain open.

**D13 packaged D14 chain checkpoint, 2026-11-14:** Draft code PR16
protects six exact D14 assertions through packaged Admin Create/Seed and Core
snapshot/refresh paths. Focused v76 and exact-case v79 each passed 6/6 with
natural Excel exit, restored settings and unchanged XLAM hashes. The static
warning classifier passed 5/5 and chain contract checks passed 13/13. Six
reviewed `ROW` warnings concern reserved-name rejection or local staging;
new paths and changed source remain unreviewed failures.

Isolated v77 passed 31/32 and exposed the warning-ratchet prerequisite. V78
passed 32/32 internal checks, but delayed Windows audit found one Excel
Application Error 1000 (`combase.dll`, `0xc0000005`, PID 24652); faulting
stage attribution remains unresolved. A fresh isolated v80 passed 32/32
with exact-case D14 protection, natural Excel closure, restored settings,
matching package hashes, no modal and zero delayed Excel faults. The
technical chain regression is qualified on this candidate; 4be-A and
Release 1 remain open. No product XLAM, ControlId, displayed wording or
architectural contract changed. Handoff 242 carries the next gate.

**D13 current-package Inventory continuation checkpoint, 2026-11-14:**
Unchanged five validation XLAMs: standalone v68 WorksheetResults 67/67
unique PASS, with the 64 historical identities in order plus three new
tracking-notice checks; v69 OwnResults 50/50 exact PASS; v70
HeadlessWorksheet 56/56 exact PASS; v71 recording/navigation 151/151
exact PASS. The v72 follow-up passed exact run 05 Selections 65/65,
run 06 Selections.Guide 75/75, and run 07 UOM recording 68/68. Run 08
UOM.Guide produced 80/80 unique PASS but failed its old 74-name exact
identity gate due solely to six new InventoryPartialChoices checks; the
original 74 remain in order. Run 09 did not start in v72; a separate
v73 passed run 09 Recording.Guide 73/73 exact. Every run had natural Excel closure, restored settings and zero desktop or
Excel fault events. The identity mismatch is not product RED or an exact
GREEN gate. No package, ControlId, displayed wording or contract changed.
Broad Inventory and 4be-A/Release 1 acceptance remain open.

**D13 current-package Admin/live-role checkpoint, 2026-11-14:**
Unchanged five validation XLAMs: v58 Reconcile 360/360, v59 Root
370/370, v62 Create Warehouse 381/381 ordered, and v63 Tester Setup
444/444. v63 contains the 299 historical Tester names plus 145 further
checks; it is standalone broader evidence. v60 Users & Roles was
126 PASS / 3 FAIL because new-record fixture assertions expected Core
catalog 39 instead of the loaded 47. Test-only PR15 `0e988b2c` reads
the loaded catalog, and separate PR4-BASE-18 re-pins only those two
fixture files. v61 passed 129/129 exact checks. Every packaged run closed
Excel naturally, restored settings, preserved pins and found zero Excel
faults. No product package, ControlId, wording or contract changed.

Standalone current-package live-role v67 passed 48/48 unique checks,
closed naturally and preserved settings/package hashes. Static scan v66
matches the Nov 12 candidate counts exactly. The v64 ordered full-chain
attempt stopped at an obsolete source integration harness's missing
`modConfigPaths` compile error; focused v65 reached missing
`modInventoryCommands` after importing the first dependency. Both
attended failures are fixture prerequisites, not behavioral RED or
full-chain GREEN. The incomplete edit was discarded. Packaged Create
v62 does not replace the source harness's D14 key/no-ROW/Condition/custom-column
checks; retain those assertions in the chain repair. Human Receiving B0,
broad Inventory, layout, visible operator comparison, ordered chain and
4be-A/Release 1 acceptance remain open.

**D13 current-package Admin Aggregation checkpoint, 2026-11-13:**
On unchanged validation XLAMs, v56 completed 131 PASS / 4 FAIL across
135 exact identities. Four recording context assertions expected catalog
version 43; packaged Core reports 47. PR15 commit `415450fb` changes
only two test fixtures to read the loaded Core version for new records,
while historical 43/42 definition checks remain. Separate PR4-BASE-17
re-pins those two files only. v57 passed **135/135 exact packaged Admin
Aggregation owner and guide identities**, exited naturally, restored
settings, preserved all 541 pins and recorded zero delayed Excel faults.
No product package, ControlId, displayed wording or architectural
contract changed. This standalone technical GREEN does not complete
4be-A, human Receiving B0, live-role, full-chain or Release 1 acceptance.

**D13 current-package guide and Admin checkpoint, 2026-11-13:**
PR4-BASE-14 v48 passed 499/499 exact guide-transfer identities.
PR4-BASE-15 v50 passed 188/188 exact Admin Console callback, recording
and guide identities after v49's five catalog-version fixture failures.
Both independent GREEN runs used the same five unchanged XLAMs, closed
naturally, restored settings, preserved their 541 pins and had zero
delayed Excel faults. PR15 changes test assertions only; no ControlId,
displayed wording, product behavior or contract changed.

Admin Seed v51 produced 286 PASS / 5 FAIL, with all 283 historical
identities and eight additional native-feedback checks present exactly
once. Five catalog-version/count fixture assertions failed; the worker
and Excel closed naturally, settings/pins were preserved and delayed
audit found zero Excel faults. Separate PR4-BASE-16 re-pins only two
Seed fixture files. v52 passed 291/291 exact names, including the eight
native-feedback checks, with natural Excel exit, settings/pin
preservation and zero delayed faults. v51 is fixture RED, not product
RED; v52 is standalone Admin Seed technical GREEN, not all Demo
Inventory controls or 4be-A acceptance. On the same BASE-16 pins,
v53 separately passed 202/202 exact Admin Verify callback, recording
and guide identities with natural exit, restored settings/pins and
zero delayed faults. v54 separately passed 219/219 exact Admin
Directory callback, recording and guide identities under the same
BASE-16 pins, with natural exit, restored settings/pins and zero delayed
faults. Broader Admin acceptance remains open.

**D13 PR4-BASE-13 observed guide ordinals, 2026-11-13:**
The approved v46 packaged run on BASE-12 stopped at the restart fixture
after 11 PASS, one fixture exception and 488 unrun expected identities.
Its sanitized receipt confirmed 14 journal versions, six actions,
12 observations and Save Value action ordinals 3/6. The fixture had
inferred 2/5. Both processes exited naturally; settings and pins were
preserved and the delayed Excel audit found zero faults. This is a
fixture prerequisite failure, not product RED or packaged GREEN. Draft
PR15 now uses the observed ordinals: focused RED 4/1, GREEN 5/5;
the recording-filter test remains 4/4. Separate PR4-BASE-13 re-pins
those two test files and keeps the five XLAMs unchanged. v47 checks-only
passed 541 pins and 499 expected identities without Excel; its one-run
approval is pending. No product contract, ControlId or displayed wording
changed. Guide transfer and 4be-A acceptance remain open.

**D13 PR4-BASE-12 guide restart fixture checkpoint, 2026-11-13:**
The one approved PR4-BASE-11 v45 run passed the v44 Save Value fixture,
then stopped at the restart journal fixture: 11 PASS, one fixture
exception and 488 expected identities unrun. Both processes exited
naturally; settings and pins were preserved and the delayed Excel audit
found zero faults. This is a fixture prerequisite failure, not product RED
or packaged GREEN. Draft PR15 now also changes the test-only restart
fixture and adds a file-only test: focused RED 4/1 and GREEN 5/5. Its
selection-inclusive journal shape is inferred pending packaged proof;
sanitized structural counts are written if the shape differs. Separate
PR4-BASE-12 pins 541 inputs, changing that fixture and adding one test;
earlier manifests and the five XLAMs remain unchanged. v46 checks-only
passed 541 pins and 499 exact expected identities without Excel. Its
one-run owner approval is pending. No product contract, ControlId or
displayed wording changed; guide transfer and 4be-A acceptance remain open.

**D13 PR4-BASE-10 Viewer and guide fixture checkpoint, 2026-11-13:**
On the same unchanged five XLAMs and 539 pinned inputs, hidden-start v41
passed 80/80 published-read/recording identities; v42 passed 82/82 groups
and publication; v43 passed 16/16 refresh-failure identities. Each had
exact check names, worker exit 0, natural native Excel exit, restored test
settings, preserved pins, no intervention and zero delayed Excel faults.
These are separate current-package technical gates; v40's visible-start
break remains a diagnostic and the exact Excel cause is unproved.

The v44 recorded guide-transfer worker stopped with 11 PASS and one fixture
exception before its 499-check gate. Its sanitized activity count showed
one `ADMIN_SETTINGS_SAVE_VALUE` request/completion pair plus two approved
`ADMIN_SETTINGS_SELECT_CONFIG` request/selection pairs. The shared fixture
wrongly required exactly two new files. Draft code PR15 changes only that
test fixture and adds a file-only check (RED 3/1, GREEN 4/4). The distinct
PR4-BASE-11 manifest pins 540 inputs, changing that fixture and adding its
test; five XLAMs and earlier manifests are unchanged. v45 checks-only passed
540 pins and 499 expected identities; new manifest and runtime approval are
pending. No product contract, ControlId or displayed wording changed.
Guide-transfer, human B0, broad 4be-A and Release 1 acceptance remain open.

**D13 PR4-BASE-10 v40 Viewer published-read/recording diagnostic, 2026-11-13:**
Checks-only verified 539 pinned inputs and 80 exact historical identities on
the unchanged five XLAMs. The approved visible packaged worker passed five
instrumented compiles, recording-probe installation, and two real publication
checks, then entered VBA break mode at the actual Viewer open handler's
`SetWarehouse` call. The owned-window capture found no modal and stable
GDI/USER counts near 2,100; the cause is unresolved. The worker ended with
8 PASS, one packaged-call exception and 72 missing checks. The controller
failed the exact-identity gate, but verified both native exits, test-settings
restoration and 539 preserved pins; delayed audit found zero Excel faults.
Operator interaction with the VBA window is being confirmed. This is
diagnostic evidence, not product RED or qualified GREEN. A separate
historical-timing comparator passed checks-only and awaits authorization.
No product contract, control identity or displayed wording changed;
Viewer and 4be-A acceptance remain open.

**D13 PR4-BASE-10 v39 Event Detail gate, 2026-11-12:** On the unchanged
five validation XLAMs, one approved visible packaged run passed 90/90
exact checks, including five fixture-owned compiles, selected-event detail,
long/multiline text, native scroll/typing and layout. Worker exit 0 and
controller `StopReason=null`; Excel exited naturally 2.52 seconds after
stdout went quiet. Settings and all 539 frozen inputs were preserved;
there was no modal intervention, process termination or delayed Excel
fault. Reviewed captures show the default, maximized and restored forms,
readable multiline content, the last line and its right-hand `END` marker,
and reachable Close. v37 stopped before Excel on an unsupported controller
compile switch; v38 worker passed 90/90 but its controller pinned only
85 names. Neither is counted as a qualified gate or product RED. v39 is
standalone Event Detail evidence; Viewer publication/groups/refresh,
broader 4be-A and Release 1 acceptance remain open. No product contract,
ControlId or displayed wording changed.

**D13 PR4-BASE-10 v36 Settings gate, 2026-11-12:** v35 was never
dispatched: its approval arrived after its fixed start cutoff. A distinct
approved v36 visible packaged run passed 202/202 exact Settings, policy,
detail and preference identities with worker exit 0. The pinned Preference
restart proof passed, both Excel native exits were verified, and no extra
Excel remained. Settings and all 539 frozen inputs were preserved; there
was no process termination, modal intervention or delayed Excel fault.
Controller `StopReason=null`; the run took 6.49 minutes. Its negative
stdout-quiet-to-first-Excel-exit value is inapplicable because the first
Excel closes before the later Preference and Operations checks. This
standalone Settings gate is qualified on the current five unchanged XLAMs;
it does not complete 4be-A or Release 1 acceptance. No product contract,
ControlId or displayed wording changed.

**D13 PR4-BASE-10 v34 Settings checkpoint, 2026-11-12:** One approved
visible packaged Settings run passed 202/202 exact identities, including
`Preference.NewExcelProcessRestoresSavedChoice`, with worker exit 0,
settings restored and 539 pinned inputs preserved. The Preference fixture
intentionally closed its first Excel naturally and opened one replacement.
The v34 controller rejected that replacement as an extra process, so its
gate failed despite worker GREEN. Both Excel processes subsequently exited;
the delayed audit found zero Excel faults. No v34 retry or acceptance claim
is made. A separate v35 controller is prepared to require the pinned
restart proof and both native Excel exits; checks-only passed 539 pins and
202 identities without Excel. One fresh approval and run are required.
Product packages, Architecture v4.11, ControlIds and displayed wording are
unchanged. Broad 4be-A and Release 1 acceptance remain open.

**D13 PR4-BASE-08 A-family checkpoint, 2026-11-12:** The current five
validation XLAMs and 539 frozen inputs were unchanged. v28 Recording
passed 151/151 exact checks. v29 run 05 passed 65/65; its run 06
observer hit a timeline file-sharing error after 75 worker PASS checks,
so it did not qualify. Corrected v29.1 independently passed runs 06-09
at 75, 68, 80 and 73 exact checks (296/296). v30 passed visible Admin
Tester/Create recording at 163/163 and 170/170. All these qualified
runs closed naturally, restored settings, preserved pins and had zero
delayed Excel faults. v31 checks-only failed before dispatch; corrected
v31.1 passed 121/121 early Receiving replay checks, ten proof-critical
identities and four fresh scope flags. `B0Accepted=false` remains the
harness result, so human B0 acceptance is open.

Two separately authorized Settings/policy/detail/preference runs, v32 and
v32.1, each stopped after 134 PASS with one fixture-target exception and 68
unrun checks. Both were attended after a captured Excel insufficient-memory
dialog, and both closed naturally with settings and pins preserved. v32 also
had system commit pressure from Perplexity models. v32.1 reached the 10,000
GDI-object quota with about 40 GiB free virtual memory, and its delayed audit
recorded nine `GDIObjectLeak` reports naming Excel; v32 reached the 10,000
USER-object quota. Captures show about 288 Excel main windows. Plain `.xlsx`
and `.xlsb` 40-cycle controls stayed near baseline with two Excel main
windows. A test-only packaged Core probe with no saved workbook grew from
1,036 to 3,606 GDI and 20 to 100 Excel main windows over 80 successful
Config loads, then reached its 5,000-object safety stop during Settings
form cycles. The same 80 loads with one saved `.xlsb` reopened under the
five XLAMs held at 927-929 GDI and 16 main windows; 20 Settings cycles
ended at 935 GDI and zero loaded forms with natural Excel closure. This
matches Architecture v4.11's existing saved-workbook operator path. The
diagnostic does not qualify the full Settings gate. A pinned harness run
with the saved host is required. No Settings GREEN, product RED,
Architecture change, package change, ControlId or displayed-wording
change is claimed. Broad 4be-A and Release 1 acceptance remain open.
Draft code PR14 (`d94768c7`) changes only test tooling to establish the
saved operator host before Settings fixtures. PR4-BASE-09 (`6F867D13...`)
re-pins that one worker file; v33 checks-only verified 539 exact inputs and
202 retained identities. The approved run stopped after six compiled-probe
PASS checks and one combined host-retention assertion failure after fixture
creation, leaving 196 checks unrun. The path, saved flag and workbook count
were not recorded separately, so the cause is unresolved. Excel closed
naturally, settings/inputs were preserved and the delayed audit found zero
faults. The separately approved copied fact probe then recorded that the
host object, exact path and file remained available and exactly one workbook
was open; only its in-memory `Saved` flag became false. The worker returned
0, Excel closed naturally and the delayed audit found no faults. Draft PR14
commit `b8f94241` removes only that after-fixture dirty-flag test assertion;
the path, file and sole-workbook checks remain. PR4-BASE-10 (`68338D11...`)
re-pins this one worker file. v34 checks-only passed 539 pins/202 names
without Excel; a separately approved full run is still required. This is
not Settings GREEN or product RED; the acceptance limit is unchanged.

**D13 worksheet result/notice checkpoint, 2026-11-11/12:** On the
PR4-BASE-06 validation packages, v25 passed 170/170 exact identities
across WorksheetResults, OwnResults and HeadlessWorksheet. The 64/64
WorksheetResults run required three recorded OK clicks for the exact
stale-context tracking notice, so it is attended diagnostic evidence;
the 50/50 and 56/56 runs were unattended. A test-only fixture change
observes that same packaged notice path and asserts it in the three
deliberate sign-out cases without showing a native MsgBox. Its first
v26 run stopped at a fixture seam error before behavioral checks; it
was not product RED. The corrected fixture commit `f9016668` is pinned
separately by PR4-BASE-08 (`B5FE3624...`); all five XLAMs are unchanged.
v27 passed 67/67 exact packaged WorksheetResults identities, including
three notice assertions, without a modal. Excel and worker exited
naturally, settings and 539 inputs were preserved, and the delayed
audit found zero Excel faults. Product wording, ControlIds and the
Architecture v4.11 contract are unchanged. v25 and v27 stand alone;
neither establishes broad Inventory, 4be-A or Release 1 acceptance.

**D13 worksheet Upload PARTIAL checkpoint, 2026-11-11/12:** The
packaged worksheet Upload handler must return an exact PARTIAL outcome
and owner event references when inventory application succeeded but
the worksheet result save was unconfirmed. v23 on PR4-BASE-05 passed
76/78 exact identities and failed only the two `UploadSaveThrows`
outcome/event-reference checks. Admin source commit `c4444f58`
(draft PR12) changes the error-path outcome to PARTIAL. The visible
report text and ControlIds do not change. Separate PR4-BASE-06 manifest
`98AFB384...` pins 539 unchanged tooling inputs and the five rebuilt
XLAMs. v24 passed 78/78 exact packaged identities, five package
compiles and source extraction; Excel and worker exited naturally,
settings/inputs were preserved, and the delayed audit found zero Excel
faults. Static maintenance metrics did not grow. Focused GREEN does
not establish broad Inventory, 4be-A or Release 1 acceptance.

**D13 PARTIAL guide expectation checkpoint, 2026-11-11:** Architecture
v4.11 already defines PARTIAL for Inventory Create/Upload. The packaged
expectation editor omitted it from those choices. v21 on PR4-BASE-04
established exact behavioral RED: 76 PASS and only the four named
Create/Upload PARTIAL choice checks FAIL; both UOM checks and 74 retained
guide checks passed. Code commit 0e014dc8 adds PARTIAL to the Core
expectation choices without changing catalog filtering, ControlIds,
displayed wording or the architectural contract. Five rebuilt XLAMs
matched that source. Justin approved PR4-BASE-05 manifest 2280127D...
and one v22 run; visible packaged run 08 passed all 80 exact identities,
including the four prior failures. Excel and worker exited naturally,
settings and 539 pinned file inputs were preserved, and the delayed
audit found zero Excel faults. v21 and v22 stand alone, with no broad
Inventory GREEN or 4be-A acceptance. Earlier PR4-BASE-03 v19 passed
Recording.Uom 68/68, and v20 passed technical Receiving replay 121/121;
the v20 proof explicitly has B0Accepted=false. Current live-role,
full-chain, restart, static, layout and visible operator gates remain open.

**D13 PR4-BASE-03 recording/guide checkpoint, 2026-11-10:** v17 on
PR4-BASE-02 passed WorksheetResults, OwnResults, HeadlessWorksheet,
Recording and Recording.Selections exactly (64, 50, 56, 151 and 65; run 01 was attended after three native tracking notices) and
stopped at Recording.Selections.Guide with 9 PASS, 1 FAIL, 66 missing;
Recording.Uom, Recording.Uom.Guide and Recording.Guide did not run.
v17.1 to v17.4 isolated a test-tooling fault: the pinned guide
re-asserted Application.Visible = True on visible Excel, moving the
window handle and emptying Workbook.Windows. A guarded form that sets
each visible-host statement only when needed passed the same 75 checks.
Product packages, contract, ControlIds and displayed wording are
unchanged.

Justin approved separate PR4-BASE-03 manifest SHA256 B03E9264... with
exactly three test-tooling files re-pinned at code commit 55f46fcc
(PR10, merged into the PR4 working branch as 550d9ff0); PR4-BASE-02 F2DE6B82..., PR4-BASE-01 6FDE11C2..., the
worker and the XLAM pins are untouched. v18, run independently on
PR4-BASE-03, passed visible packaged Recording **151/151**,
Recording.Selections **65/65**, Recording.Selections.Guide **75/75**,
Recording.Uom.Guide **74/74**, Recording.Guide **73/73**, focused
Tester.Recording **163/163** and focused Create.Recording **170/170**.
All 771 check names matched exactly; seven worker/Excel pairs exited
naturally, settings and frozen inputs were preserved, and the delayed
audit found zero Excel faults. These passes stand alone and are not
combined with v17, v16 or v13.1.

At this 2026-11-10 checkpoint, Recording.Uom (run 07, 68 checks) had
not run on either baseline; later v19 completed it on PR4-BASE-03.
Other Inventory selectors, early Receiving B0, live-role, restart,
full-chain, final compile/layout/static and visible operator evidence
remain open. Broad Inventory GREEN, 4be-A and Release 1 acceptance are
not established.

**D13 PR4-BASE-02 Inventory checkpoint, 2026-11-08:** v14 ran
both catalog-save failure cases separately and repeated v13.1's same
2 failed checks in each case; the combined session was not the cause.
v15 located the test-setup fault: a source-tree check put the save
probe on the old Admin path although the loaded Domain XLAM owned the
save. A Domain-owned probe passed the cases 28/28 and 33/33. PR 4
commit e2c8a06f changes only the test probe owner selection and stops
clearly if the Domain package cannot be inspected. Product packages,
contract, ControlIds and displayed wording are unchanged.

Justin approved separate PR4-BASE-02 manifest SHA256 F2DE6B82...
with only that tooling file re-pinned to SHA256 E0428CB0...;
PR4-BASE-01 manifest SHA256 6FDE11C2... and the XLAM pins are
untouched. v16, run independently on PR4-BASE-02, passed visible
packaged EditCreation.All **545/545** (including 140 QuantityPhase
checks) and ConfigPreservation.All, MissingDefault and RetainedShared
**50/50**, **54/54** and **123/123**. All 772 check names matched
exactly; four worker/Excel pairs exited naturally, settings and
frozen inputs were preserved, and the delayed audit found zero Excel
faults. These passes are not combined with v13.1's failed run.

RetainedShared does not complete all retained-formatting caller tests.
Other Inventory selectors, recording and guides, early Receiving B0,
live-role, restart, full-chain, final compile/layout/static and visible
operator evidence remain open. Broad Inventory GREEN, 4be-A and
Release 1 acceptance are not established.

**D13 CREATE queue-failure checkpoint, 2026-11-05:** actual packaged Upload
and reopened retry passed **34/34**. The failed queue preserved the saved
catalog/CREATE receipt and operator reference, created no entity and did not
mark the row imported. Retry kept the command, event and exact entity key,
created once and did not reapply the catalog edit. Config/Auth/presentation,
unknown columns and read-only inspection were preserved. Five instrumented
packages compiled; Excel closed unassisted, settings/package pins held, and
desktop/delayed fault audits were clear. Finalization took about 3 minutes 44
seconds, so no general shutdown fix is claimed. This is a focused regression,
not 4be-A acceptance; no control ID or displayed wording changed.

**D13 broader CREATE success checkpoint, 2026-11-05:** the actual packaged
Upload `Success` case passed **88/88** with saved command/event/key identities,
one exact creation, imported operator result, reopened retry without duplicate
application, and six identity-loss refusals without replacement identities.
Config/Auth bytes and presentation, custom columns, and read-only inspection
were preserved. All five instrumented XLAMs compiled; Excel closed unassisted
with settings/package hashes preserved and clear desktop/delayed fault audits.
The single case does not establish complete Inventory or 4be-A acceptance;
no control ID or displayed wording changed.

**D13 retained EDIT receipt checkpoint, 2026-11-05:** packaged candidate
`validation-inventory-config-03` passed **81/81** through actual Add/Upload
handlers: catalog-only, no-op quantity, applied quantity change, and queue
failure with reopened retry. Exact saved command/receipt and planned event-ID
proof, single catalog application, no premature imported status, and retry
without duplicate catalog or quantity application all passed. Config, Auth,
custom columns, and read-only inspection bytes were preserved. All five
instrumented packages compiled; Excel closed unassisted, settings and package
hashes were preserved, and desktop/delayed native audits were clear. The
earlier 20/1 lock-stop remains excluded. This is focused receipt GREEN, not
broader Inventory, visible operator, or 4be-A acceptance; no control ID or
operator wording changed.

**D13 checkpoint, 2026-11-05:** candidate `validation-inventory-config-03`
passed the actual Upload/headless CREATE quantity matrix in five isolated packaged
runs. Its 140 unique checks retain 131 earlier passes and correct all 9 qualified
RED failures. When catalog changes and the private EDIT receipt are saved but
quantity completion is unconfirmed, Upload now displays “Catalog changes and the
EDIT receipt were saved; quantity completion is unconfirmed.” with the existing
reference. This wording is shown only for the matching saved receipt and bound
operator row. The shared, automation and packed Core inbox entries passed the
retained formatting regression 123/123 across all three roles. The missing-default
Config matrix passed 54/54 through the four packaged Add/Edit handlers, saving
only the missing default while preserving custom columns and presentation.
All seven runs
cold compiled five XLAMs, closed Excel unassisted, preserved settings/package
pins, and had clean delayed Excel fault audits. The earlier combined run and
test-only probe/blank-sheet measurement failures remain excluded. Broader
4be-A/release gates remain open; no
new control ID or acceptance is claimed.

**Retained receipt follow-up, interrupted:** after test-only cleanup of an
open, dirty disposable Seed fixture, the catalog-only receipt path reached
actual Add and Upload and printed 20 passes. The desktop monitor then recorded
one input-desktop mismatch; the worker stopped before the other receipt cases.
Excel closed unassisted with settings/package pins restored. The 20/1 controller
is not broader receipt GREEN or user acceptance. Resume requires an unlocked
desktop; no product contract or control changed for this fixture correction.

**D13 checkpoint,2026-11-03:** candidate validation-inventory-config-02 builds and
cold compiles all five packages with preserved, unassisted closure and clean
delayed native audits. Following baseline98/17, focused RED34/1,56/4 and53/4 expose
catalog reapplication and changed pending quantity plans through actual Upload
and headless processing. Sourcef38d0370 corrects Core payload/preflight and Domain's
exact saved CREATE receipt path; ordinary CREATE callers retain their existing
behavior. Domain refusal says “The saved worksheet EDIT creation plan could not
be verified.” All focused RED controllers close unassisted with preservation and
clean delayed native audits. Candidate02 also preserves source/package pins.
The combined run prints158 PASS through creation, identity-loss and reopened failure
retries, then is intentionally cancelled for the original work deadline. It is
not full GREEN. Quit/release return, but Excel remains after assisted worker
termination; exact-process termination returns error5 while a separate cursor
check passes. User-approved restart recovery completes23:05Z: original settings
are restored/read back, all five package pins match, Excel is closed and the
native audit finds zero faults. This is assisted recovery, not release closure.
No product tests run after restart. The authority-loss warning exposed a harness
acknowledgement gap, now covered by a test-only observer. Focused quantity-phase
GREEN and broader gates remain open; retained source guards pass36/36,
with no dynamic-call or oversized-module growth. No new control ID or acceptance.

**Approved D8-INV-EDIT-02,2026-11-03:** the actual Upload test reaches worksheet catalog-only
EDIT but returns RED16/3: no exact entity completion or IMPORTED result. The
earlier D8-INV-CONFIG-01 description incorrectly routed this action through
Admin CompleteCatalogItem; interactive worksheet EDIT uses Core's durable receipt
planner, which previously required an existing entity. The approved resolution extends the
private EDIT receipt with CREATE, preserves Admin key generation and exact bound
event/key retry proof, and names Core's authorized CREATE phase as a no-formatting
inbox caller. Modal Edit, retained formatting callers, rights and existing receipt
exclusions remain. No new control ID, replay adapter or acceptance. Architecture
v4.11 holds the full contract and D13 gates. Expand actual Upload RED for applied
retry, identity loss, pending/applied partial outcomes and retained receipt types
before implementation. The expanded baseline and unbuilt implementation checkpoint above supersede the earlier partial-draft status.

**Approved: D8-INV-CONFIG-01.** Interactive modal Add/worksheet ADD and catalog-only
quantity completion through modal Edit/worksheet EDIT, including retries, switch
to a separate Core nonformatting entry point. Save
Config only for actual permitted configuration changes; otherwise require zero
saves and identical bytes. Architecture4.11 names the exact callers. Shared and
automation APIs, headless Add/completion, Seed/repair, retirement,
Tester, Bootstrap and migration retain formatting/save behavior. Authority and
ownership checks remain. No control ID changes. Packaged Add/Edit/Upload presentation
and no-op-save RED/GREEN, permitted-change persistence and retained-caller runtime
formatting/output regressions are required. Diagnostic suppression is not GREEN.

D18's catalog47/201 refinement adds `ADMIN_INVENTORY_CREATE_TABLE` and
`ADMIN_INVENTORY_UPLOAD_TABLE`, Command/ADMIN_INVENTORY/ADMIN_MAINT, at the existing
`frmAddInventoryItem` Create/Upload handlers and their worksheet owners. Create
SAVED proves a saved local table, not inventory application. Upload CONFIRMED
requires exact owning completion plus saved operator results; retries prevent
inferring a fresh canonical change. EMPTY/REJECTED/initial REFUSED remain distinct
from PARTIAL/FAILED. Exact contributing source references come from owners;
catalog-only edits need none. Policy/context/redaction/receipt rules are unchanged.
Actual-handler RED/GREEN, partial/retry and independent guide qualification are
pending. Catalog46 qualification below remains scoped to its existing candidate.

Worksheet implementation is draft and uncompiled. Create RED prefix65/8 and
separate Upload69/17 are recorded; three Upload Config-byte comparisons still need
the scoped diagnostic. Cleanup/settings/package preservation eventually completed
at2026-10-21 08:02:23Z after the termination intervention; the delayed audit is clear.
The shutdown cause remains unresolved. No packaged GREEN, normal-closure or
worksheet acceptance is claimed. See the code worksheet recording
results record for exclusions and exact evidence.

D18's Inventory UOM prompt refinement adds catalog46 control
`ADMIN_INVENTORY_UOM_ADD`, owner ADMIN_INVENTORY/capability ADMIN_MAINT.
The actual Add UOM prompt reports local STAGED, CANCELLED or owner REFUSED,
without entered values or a canonical-save claim. A changed recording context
may leave only REQUESTED. Programmatic combo changes are not extra selections;
the next deliberate existing-UOM choice remains observable. Actual-handler
RED56/12 -> GREEN68/68 qualifies recording; guide-editor RED73/1 ->74/74 makes
REFUSED selectable and distinguishes complete seven-step/incomplete three-step
observations. All198 prior definitions are preserved. Retained selections65,
smoke86 and Settings202 preserve exact prior checks;16 guide/Settings captures
reviewed. Build/static/source guards and normal preserved closure/audits pass.
See the code Inventory UOM results record for exact candidate scopes. Catalog45
evidence below remains valid for its separate candidate; owning worksheet and
mutation recording, wider D18 and release acceptance remain open.

D18's selection/local-field refinement defines the following catalog45/198
observations. Actual-handler RED40/25 -> packaged GREEN65/65 now qualifies the
focused scope; all190 prior definitions remain unchanged. Retained navigation/
boundaries151/151, five compiles/cold start,36 source guards and static limits
pass. Independent selection guides75/75 qualify a complete15-step run and an
interrupted run with its final two steps missing; six captures were reviewed.
Retained Catalog/Edit50 and smoke86 preserve exact prior ordered checks, normal
closure and delayed audits. Settings202 retains exact prior checks, with ten
reviewed captures and normal preserved closure/audit; see the code
Inventory selection results record for exact candidate scope and exclusions.

| ControlId suffix (ADMIN_INVENTORY_) | Operator boundary | Result |
|---|---|---|
| SELECT_ITEM | Inventory item dropdown or search-result choice | SELECTED |
| SELECT_UOM | Existing UOM choice | SELECTED |
| SELECT_QUANTITY_MODE | Quantity dropdown choice | SELECTED |
| SELECT_LOCATION | Default location choice | SELECTED |
| SELECT_CATEGORY | Category choice | SELECTED |
| SELECT_CUSTOM_FIELD | Additional-field row choice | SELECTED |
| CUSTOM_FIELD_ADD | Additional-field Add | STAGED or REJECTED |
| CUSTOM_FIELD_REMOVE | Additional-field Remove | STAGED or UNCHANGED |

The first six are Navigation; Add/Remove are Command. All retain owner
ADMIN_INVENTORY and ADMIN_MAINT. Terminal facts assert no canonical change;
REQUESTED/FAILED remain Unknown. Typing, programmatic loading/defaults and duplicate
MSForms events are excluded, while repeated deliberate choices remain distinct.
No entered/selected values or canonical source references are recorded. UOM
creation, worksheet and owning mutation outcomes remain pending.

The D18 navigation conclusion clarification permits only exact observed positive
Inventory outcomes to satisfy CommandCompleted. The independent guide test now
passes73/73 after two semantic RED failures: a separate successful run concludes,
while an interrupted run lists Close as missing and cannot borrow guide-source
success. All six captures were reviewed, including multiline instructions,
provenance and all three views. No new control, authority, Domain-application
claim or replay capability is introduced. Core context capture before optional
observation preserves the existing captured-workbook rule: closed/replaced-owner
refusal qualifies RED33/4 -> GREEN37/37. Expanded navigation/boundaries151/151
retain all63 original checks, covering session/warehouse changes and both storage
failure phases. On `validation-inventory-guide-01`, retained Catalog/Edit50 and
smoke86 preserve exact prior ordered checks; five compiles/cold start, static
limits and36 source guards pass. Normal closure, declared preservation and delayed
native audits qualify through2026-10-21 05:26Z. Exact scope and exclusions are in
the code recording record. No package promotion or comprehensive acceptance.

**Inventory recording, 2026-10-21:** governed by the D18 Inventory coverage
refinement. Catalog44 appends four controls to catalog43/186; no prior definition
changes. All four have actual Ribbon/form RED32/31 -> packaged GREEN63/63, normal
preserved closure/audit, compile and static evidence. Smoke86 and Settings202
retain exact prior checks with ten reviewed Settings captures. Inventory guide,
visible and remaining release acceptance stay open; see the code recording record.

| ControlId | Operator handler / completion source | Observation |
|---|---|---|
| ADMIN_INVENTORY_OPEN | Add_InventoryItem / visible frmAddInventoryItem | OPENED |
| ADMIN_INVENTORY_ADD_MODE | mBtnAddMode_Click / mode selected | SELECTED |
| ADMIN_INVENTORY_EDIT_MODE | mBtnEditMode_Click / mode selected | SELECTED |
| ADMIN_INVENTORY_CLOSE | mBtnCancel_Click or window QueryClose / dismissal | CLOSED |

Owner ADMIN_INVENTORY, Admin/Navigation, ADMIN_MAINT. Results above are Unchanged
for canonical data; REQUESTED/FAILED are Unknown. Repeated activation and
programmatic Configure/Hide/Unload are excluded. Pending coverage: item, UOM,
quantity mode, location, category and custom-field selection; custom Add/Remove;
Create Table; Upload; modal Add/Edit and Delete owner outcomes. The qualified
independent guide covers these four navigation controls only. No replay adapter
or comprehensive Inventory acceptance.

**2026-10-21 01:53Z:** unchanged candidate passes121/121 Receiving replay checks
with15 reviewed captures. Successful and stopped conclusions, fresh exact applied
source proof, Training-only dispatch, authority/tracking guards and busy close pass.
Normal preserved closure/fixture removal and delayed audit qualify. See the code
Receiving record for exact scope/limits. Inventory observation/guide and remaining
coverage/release acceptance remain open; no control/contract change or promotion.

**2026-10-21 01:43Z:** unchanged candidate passes80/80 shared recording/lifecycle
and published-read checks, with two reviewed captures, normal preserved closure
and clear delayed native audit. No new Inventory control ID or replay adapter.
See the code recording record for exact scope and historical evidence limits.

**2026-10-21 01:38Z:** current Inventory candidate passes202/202 distinct Settings
checks with ten reviewed captures, including Operations maximize/restore. Normal
preserved closure and delayed native audit qualify. Product/control wording is
unchanged. See the code Settings record for exact references and historical
raw-receipt availability; this does not establish4be-A acceptance.

**2026-10-21 01:30Z:** unchanged candidate passes18 Production geometry checks
and five native-window checks. Six Run List/Settings captures reviewed; minimum
requests retain the established1110x800-point floor. Normal preserved closure and
delayed native audit qualify. No wording, control, contract or package change.
Inventory recording/guide and current B0/shared/conformant live/full-chain/visible
release acceptance remain; exact references are in the code Inventory record.

**2026-10-21 01:26Z:** all86 prior packaged smoke checks pass in the same order.
The corrected Inventory fixture uses Admin generation/seed and live captured
authority, with unchanged product handlers/guards. Both Excel exits are normal;
Config/Auth/Inventory bytes, settings/reports and five packages are preserved;
the delayed native audit is clear. No visible contract change or package promotion.
Layout, recording/guide/B0/live/full-chain and visible release acceptance remain.

**2026-10-21 01:06Z:** the complete smoke sequence retains all86 prior IDs/order,
result82 PASS/4 FAIL, and closes both Excel hosts normally after the harness action
scope correction. Settings/reports/packages are preserved and the delayed audit is
clear. The four old Inventory fixture checks still need a valid live captured Admin
context. No control/contract change, package promotion or4be-A acceptance.

**2026-10-21 diagnosis:** the old Add, Delete and Worksheet smoke helpers supply
empty captured authority handles; the packaged handlers correctly refuse them.
Focused diagnostic9/9 confirms the cause without changing authorization. Correct
fixture setup remains required. Harness guard19/19 adds bounded, honestly recorded
recovery and restores existing close-event delivery; full smoke still stalls.
See the Inventory integration record for exact cohorts and a separate unqualified
settings-restoration race. No visible control/contract change or acceptance.

**2026-10-20 Pacific recovery:** user-authorized Excel termination ended the
two-hour native-exit wait at 00:40:32.664Z on October 21. The controller/observer
are stopped; settings/reports are restored and five packages preserved. Delayed
recovery audit finds no Excel process or native events. Partial smoke is 70 PASS /
4 FAIL; restart did not run. Add/dropdowns, zero quantity, Delete and worksheet
helper failures require diagnosis; fixed test identities without a matching live
session are a suspected fixture cause. No product/control/contract change or
acceptance. Candidate build/compile remains qualified; later gates remain open.

**2026-10-20 candidate build:** `validation-inventory-receipts-01`, built from
draft `47d2ac5c` / product `a9faab9c`, compiles all five packaged projects and
passes Operations cold start. Normal closure at 22:32:12.874Z preserves settings,
frozen packages and source; audit at 22:32:32.898Z records zero native Excel events.
The Inventory integration record names the exact evidence. Packaged smoke is
pending normal teardown; layout, recording/guide/B0, conformant live/full-chain
and visible acceptance remain open. No product/control/contract change or promotion.

**2026-10-20 retained Inventory gates:** worksheet 64/64, Catalog 50/50, headless
56/56 and imported ADD 56/56 qualify on draft `8af28d99` / product `a9faab9c`.
All retain earlier GREEN IDs/order, five instrumented compiles, preserved settings
and pins, normal closure and zero native events. Imported ADD's final audit is
22:29:50.778Z; its six Config/Auth observations and exact run references are in
the integration record. Five source guards pass 36 checks after two stale-owner
test corrections. Static metrics and ratchets are unchanged; three JSON contracts
pass. No product/control/contract change or package promotion. Final candidate,
recording/guide/B0, conformant live/full-chain and visible acceptance remain open.


**2026-10-20 retained Catalog/headless regressions:** draft `8af28d99` /
product `a9faab9c` qualifies Catalog/Edit completion 50/50 and headless authority
56/56. Exact identity/quantity, unrelated pending events, modal continuation,
honest partials and separately provisioned headless access are preserved. Each
run compiles five instrumented packages, restores settings, preserves all pins,
closes normally without intervention and records zero native events. The
integration record carries exact provenance and ten same-cohort Config/Auth
observations. Worksheet 64/64 is also qualified. No product/control/contract
change; imported-ADD preflight, final packages and 4be-A acceptance remain open.


**2026-10-20 retained worksheet regression:** draft `8af28d99` / product
`a9faab9c` passes 64/64 actual-Upload checks, retaining zero-quantity creation,
custom columns, authority/input refusal, honest partials and exact-event retry
without duplicate creation. Five instrumented compiles pass. Settings and all
pins are preserved; normal closure at 21:26:31.975Z and the zero-event native
audit at 21:26:51.989Z qualify the run without intervention. Six Config/Auth
observations retain their same-worker diagnosis in the integration record.
No product, control, wording or contract changed. Catalog/headless, remaining
retained regressions and final packaged/visible/4be-A acceptance remain open.


**2026-10-20 canonical-save regression:** draft3fd268cf/product a9faab9c passes
all four default cases separately:40/40,41/41,41/41,43/43 (147 distinct checks).
Before-save failures preserve the unsaved source; authority loss prevents writes.
After-save failures retain the joint catalog/receipt/event-plan save. Authorized
retry completes only unfinished work under the same command and saved event plan.
All36 Config/Auth/read checks and five instrumented compiles per run pass.
Every run restores settings, preserves all pins, closes normally and records zero
native events. The integration matrix retains exact references.
Binding/mutation263/263, phases81/81 and result-save100 distinct checks are also
qualified. No product/control/wording/contract change or package promotion.
Retained regressions, older RED Config diagnosis gaps and final4be-A acceptance
remain open; these are source-overlay actual-handler results.

**2026-10-20 result-save regression:** draft89a70936/product a9faab9c passes all
three default cases separately:36/36,40/40,36/36 (100 distinct checks).
Failed operator saves and authority loss after application report partial
completion honestly; authorized retry preserves the original event and any later
quantity change without repeating catalog or quantity effects. All30 Config/Auth/
read checks pass. All five instrumented compiles pass in each run, with settings
restored, all pins preserved, normal closure and zero native events.
Exact case/run references are in the integration record. No product, control,
wording or contract changes. Four canonical-save cases, retained regressions and
final4be-A acceptance remain open; this is source-overlay evidence.

**2026-10-20 receipt phases:** draftd16b809a/product a9faab9c passes81 checks
through actual Upload: catalog-only/no-op receipt completion, exact quantity
application, saved-before-queue proof and fresh-session quantity-only retry.
Five instrumented compiles and27 Config/Auth/read checks pass at nine boundaries.
Normal closure19:28:29.015Z confirms settings restored, Excel closed and all pins
preserved; audit19:28:49.022Z records zero Excel events. No intervention occurred.
This remains source-overlay evidence. No product, wording, control
or contract changed. Binding/mutation GREEN remains qualified263/263; result-save/
canonical-save, retained regressions and final4be-A gates remain open.

**2026-10-20 binding/mutation regression:** draft5524cf7f (product a9faab9c)
passes263 actual-Upload checks, including all five instrumented compiles, all nine
canonical receipt mutations,45 privacy checks and72 Config/Auth/read checks.
Identical-payload edits retain separate commands/events; changed operator or
receipt bindings refuse the whole selection. The duplicate-receipt fixture now
uses Range.Copy; the preceding186-pass harness-error run is not GREEN.
Normal closure18:16:29.314Z confirms settings restoration and all pins;
audit18:16:49.326Z records zero Excel events. No intervention occurred.
No product behavior,
wording, control or contract changed. Broader receipt phases/results/save,
retained regressions and final4be-A acceptance remain open; no approval is pending.

**2026-10-20 ownership diagnostic:** draft204d9be9 compiles all five instrumented
XLAMs and completes60 PASS/6 FAIL through actual Upload. Five failures expose
mixed-selection and pending-quantity borrowed-source writes; the sixth expects
a new queue observation after the defective prior step already applied the event.
Final exact event/log proof passes. Closed-source mixed retry, saved receipt/
planned-event ordering, completed-row inspection and all eight observed Config/
Auth/read boundaries pass. Normal closure15:39:44.535Z confirms settings and all
pins restored/preserved; native audit15:40:04.553Z records zero Excel events.
No intervention occurred.

Draft fixfe4b5fb4 enforces the approved ownership rule during pending EDIT
preparation and before writes, retaining completed-row read-only confirmation.
Refusal says "Close the Inventory workbook before uploading pending EDIT changes."
If the source cannot be verified, it says "The pending EDIT source could not be
confirmed." This fallback-only clarification in a9faab9c follows the qualified
fe4b5fb4 run; exact source comparison verifies no other change. The unchanged
66-check cohort completes66 PASS/0 FAIL with all five instrumented compiles
passing. Normal closure16:17:42.215Z confirms restoration and all pins;
native audit16:18:02.230Z records zero Excel events. No intervention occurred.
Both refusal cases preserve the source and its
owner; closed-source retries use the original event and completed-row inspection
remains available.
No new runtime contract, control or final acceptance is claimed; no approval is
pending. The clarified fallback was not separately runtime-tested. This remains
source-overlay evidence; broader receipt/regression and final4be-A gates are open.

**2026-10-20 combined-run limitation:** product fc2fba93/teste2eb0e0d's
`EditReceiptAll` run has an Excel Event1001 `RADAR_PRE_LEAK_64` in its audit
interval. Cause and exact process attribution are unestablished; the existing
native gate counts it. Cleanup finished, but this run cannot qualify
the older Config comparison gaps. Preserve the separate qualified REDs below.
Approved D8-INV-EDIT-01 implementation is drafted on
`work/d8-inv-edit-receipts`, not promoted. Static call/duplicate
metrics do not regress. Focused ownership/quantity-retry findings are above;
broader receipt GREEN, regressions and final4be-A acceptance remain open. No new
ControlId, replay adapter or contract is introduced.
The already-excluded run required termination of its test-owned Excel process at
09:07:42.137Z after a blocked normal-Quit attempt, using the user's standing Excel
closure authorization. Package hashes were preserved beforehand.
The blocked worker was also stopped at09:32:37.268Z. Its parent retained the
original settings snapshot until closure10:21:01.698Z confirmed restoration and
all pins preserved. Audit10:21:21.713Z records one Excel event. The intervention
and failed audit remain excluded from acceptance.

**2026-10-20 EDIT binding coverage:** product fc2fba93/teste2a7b246 qualifies
147 PASS/32 FAIL through actual Upload, with a passing unchanged imported-row
control. Exact lookup observation confirms completed-event reuse; invalid imported
EDIT bindings fail whole-selection refusal. All43 supplemental privacy checks and
42 Config/Auth/read-preservation checks pass. All five instrumented compiles,
normal closure/restoration/pin preservation and zero-fault native audit pass.
Nine receipt-side mutations remain explicitly unexercised until the actual command
produces a receipt. Older phase/result/save Config comparisons remain open; the new
combined observer gate addresses those next. No control, wording or runtime contract
changed. Packaged/native-input and final4be-A acceptance remain open.

**2026-10-19 EDIT binding evidence correction:** test212a3547's83 PASS/29 FAIL
does not qualify imported-row binding RED: its cases reused a failed EDIT row.
Normal process closure, settings/pin preservation and zero-fault native audit pass.
Corrected teste2a7b246 retains the independently successful first row and observes
lookup event identity; its qualified result is above. Privacy checks now include embedded
canaries. Receipt-side mutation cases are explicitly unexercised until an actual
EDIT produces the required receipt. No control, wording or runtime contract changed.
The earlier phase/result/canonical-save REDs lack cohort-specific Config/Auth
comparisons; their diagnoses remain explicitly unresolved in code Inventory
evidence. No previous comparison is substituted.4be-A acceptance remains open.

**2026-10-19 EDIT canonical-save coverage:** actual Upload on unchanged product
fc2fba93/testc7a2599c completes83 PASS/28 FAIL. Before/after-save failure and sign-out
retain correct write boundaries and intended quantity effects, but durable command
references are missing and both post-save retries repeat catalog history.
All five instrumented compiles, normal Excel closure/restoration, pin preservation
and the delayed zero-fault native audit pass. This qualifies source-overlay RED,
not packaged/native-input acceptance.
No control, wording, receipt store or architecture changed. Remaining D13 coverage,
implementation and final4be-A acceptance remain open.

**2026-10-19 EDIT result-boundary coverage:** actual Upload on unchanged product
fc2fba93/test5e76fcd4 qualifies50 PASS/20 FAIL. Failed result saves and post-apply
sign-out preserve operator files and report honest partials; retries repeat catalog
history and lack durable command/event proof. Following a later authorized quantity
change, retry reaches the adjustment queue again and fails the no-extra-effect check.
All five instrumented compiles, normal closure/restoration/pin preservation and
zero-fault native audit pass. No control, wording, receipt store or runtime contract
changed. Remaining D13 coverage, implementation and final4be-A acceptance stay open.

**2026-10-19 EDIT phase coverage:** actual Upload on unchanged product fc2fba93/
testf2d26e8f qualifies41 PASS/12 FAIL, with all five instrumented compiles, normal
closure/restoration/pin preservation and zero delayed Excel faults. Catalog-only,
no-op and changed-quantity edits lack durable command receipts/planned event IDs;
failed-queue retry repeats catalog history. Intended quantity and custom-column
checks pass. This adds evidence only: no control, wording, receipt store or runtime
contract changed. Remaining D13 coverage, implementation, packaged/native and
Release1 acceptance stay open; Architecture4.11 D8-INV-EDIT-01 remains approved.

**2026-10-19 worksheet EDIT approval:** Architecture4.11 D8-INV-EDIT-01 requires
one confirmed Inventory save of catalog/receipt/planned event ID before queueing;
queue failure resumes only quantity under that ID. Applied proof uses the exact
event ID in tblAppliedEvents/tblInventoryLog, not payload matching. Row and receipt
must mutually match command ID/source/inputs. The receipt table is Inventory-only,
excluded from snapshots, role workbooks and D8-AGG-01/D17 aggregation; it creates no
schema/repair obligations in other stores. Modal Edit/live confirmation is unchanged.
Actual-handler RED28 PASS /4 FAIL now has preserved normal closure and zero delayed
native faults. Expanded D13 and implementation remain open. No receipt store, new
control or ControlId has been implemented; approval is not4be-A acceptance.

**2026-10-19 Config diagnosis:** unchanged product fc2fba93/test9c9548a2 passes18/18
through the actual Upload handler, with normal closure and zero delayed faults.
Three inbox-setup saves account for the observed revision-pointer document ID and
modification-time changes; Config cells/shapes, Auth bytes and inspected inputs
are preserved. This is cohort-specific read-only evidence, not a new control,
contract, blanket semantic proof or built-package acceptance. Earlier cohort
artifacts retain their limits. Redaction/classification checks pass43/43. Next:
EDIT imported-row confirmation and receipt/retry, then final acceptance gates.

**2026-10-19 Create continuation:** approved D8-INV-01 now has qualified
97-check RED (76 PASS /21 FAIL) on unchanged product d0119c82 and a focused rename
RED (24 PASS /3 FAIL). Implementation through fc2fba93 checks the captured command
before writes, retains the original selected table and the new table's exact name,
and confirms its saved copy. Partials distinguish saved-but-unconfirmed and
uncertain saves, label the captured table reference and require reopening.
Combined108/108 GREEN retains all prior checks with preserved normal closure and
zero native faults. Static metrics pass without oversized-module growth; the form
shrinks1529 to1526 lines. The retained64-check Upload/save/retry regression also
qualifies with preserved normal closure and zero native faults. Config diagnosis
and EDIT receipt/retry remain open before final acceptance gates.
The implementation changes no control ID, warehouse permission or inventory
identity contract. No built-package or 4be-A acceptance is claimed.

**2026-10-19 creation boundary continuation:** productd0119c82 corrects the three
recorded Admin-to-Core creation crossings under D8-INV-01 item3. Architecture4/4,
exact payload compatibility9/9 and operator Edit/catalog-completion50/50 pass;
both Excel gates have preserved normal closure and zero-fault delayed audits.
Headless56/56, saved-result/retry64/64 and imported ADD receipts56/56 also qualify
with preserved normal closure and zero-fault delayed audits. Next: Create handler
authority/write-phase RED; EDIT retry, Config diagnosis and final gates remain open.
No control, wording, recording ID, business contract or approval changes.
Built-package and comprehensive4be-A acceptance remain open.

**2026-10-19 receipt continuation:** prior cleanup eventually restored settings,
preserved every pin and closed Excel; its intervention caveat remains. Approved
D8-INV-01 now checks a signed-in IMPORTED ADD against its saved event, exact
System_Key and payload before skipping it. Source/tooling5914b4f8 passes the
unchanged56 assertions after preserving the refusal explanation across a successful
staging save. Five instrumented compiles, normal preserved closure and the delayed
native audit pass. Saved-result/retry regression also qualifies64/64 on the same
source, including failed saves and duplicate-free retry. No new control ID,
contract or approval. Source overlays are not built-package acceptance.
Imported EDIT, separate headless proof and broader acceptance remain open.
See the code Inventory receipt's local fix continuation for exact scope/evidence.

**2026-10-19 integration checkpoint:** the user authorized reviewed code PR3/docs
PR2 integration into main. RED195 completed on unchanged producte6b2809b with
46 PASS/10 FAIL: five invalid IMPORTED cases each fail whole-selection refusal
and honest receipt reporting. The confirmed prior-ADD control passes. Next fix is
Upload receipt preflight under approved D8-INV-01; no new approval is pending.
Retain scoped Edit50/50 and headless56/56. Admin-to-Core primitive contracts,
EDIT retry, Create authority/yields, Config diagnosis and final regression/static/
packaged/recording/B0 gates remain open. No current Inventory build or deployment.
Code `plan022_slice4be_pr_merge_review.md` records review scope and limits.

**Version1.674 checkpoint — modal catalog-only GREEN50:**

**Modal catalog-only completion GREEN193 qualified:** sourcee6b2809b retains
all50 RED192 assertion IDs/order and passes50/50 (originaltesta5d7f222; owning
boundary probe follows the internal module extraction ine6b2809b). The new entity
and quantity independently persist once; unrelated pending work and existing
entities remain unchanged. Authorized continuation and honest saved-partial
reporting after sign-out pass. Controller008dc57d21f74bd9aaf0cae28d5ab44a /
workere37602e4e0484dbdb87c33394d4086c2; normal preserved native audit
23:07:45.1463559Z, five package/496 tooling/thirteen source/four harness pins,
zero desktop/native failures. Existing private entry now delegates to a small
internal Admin module; modAdmin shrinks to2247 lines. The seven maintained4ak
source checks pass. No XLAM build/deploy or comprehensive acceptance; imported-row
proof, EDIT retry, Create phases and final current-source gates remain open.

**Modal catalog-only completion RED192 qualified:** unchangedproductb8efb0fc/
testa5d7f222 completes44 PASS/6 FAIL over50 checks; all23 retained Edit checks pass.
The positive completion consumes an unrelated pending adjustment and fails form
continuation. Both completion cases change an unrelated entity/event count;
post-processor sign-out lacks honest saved-partial reporting. The owning new key,
submitted quantity and ACTIVE state independently persist. Controller
74d153e223344669924d93791a114358 / workeree8590c61df44c19884cd3975a9544ff;
normal preserved native audit22:53:07.2982199Z, five package/496 tooling/twelve
source/four harness pins, zero desktop/native failures. The compatibility fixture
uses the Domain catalog routine in an Admin-generated disposable warehouse and
proves no entity/event/key was fabricated; it imports no business inventory.
Apply the existing Core plan/save/confirmation checks and exact-event processing
within D8-INV-01; no change to retired-entity or allocation policy. GREEN pending.

**Provisioned catalog/no-op GREEN191 qualified:** sourceb8efb0fc/testa29daaff
(with the explicit-authorized boundary fixture caller updated inb8efb0fc) retains
all56 RED190 IDs/order and passes56/56. Headless catalog edits require an explicit
provisioned actor/station; denied and missing actors preserve the persisted file.
Quantity no-ops check that same authority before returning success. Signed-out
provisioned Admin creation/edit/no-op controls pass. Controller
83496307d251469191b784bb0ccf9f49 / workerec492b5db2a24418bf4cd85daf1ab9cb;
normal preserved native audit22:41:44.4515244Z, five package/495 tooling/twelve
source/four harness pins, zero desktop/native failures. Source/direct service
scope; current integrated and packaged/recording gates remain open. No build/deploy.

**Provisioned catalog/no-op RED190 qualified:** unchangedsourcec693ada6/testa29daaff
completes50 PASS/6 FAIL over56 checks, retaining189's20 identities in order.
Denied Reader EDIT and the no-actor catalog helper both report success and persist
changed catalog content. Denied Reader/no-actor quantity no-ops report success
without event/quantity mutation. Authorized Admin controls pass. Controller
f671771284ba4d5fa603b45a139f5b78 / worker6c2c85dd517e4e959a0e55f6d50b6b7a;
normal preserved native audit22:36:52.2742456Z, five package/495 tooling/twelve
source/four harness pins, zero desktop/native failures. Direct service source
scope only. Require explicit provisioned catalog actor/station and check quantity
authority before no-op return under D8-INV-01; focused GREEN remains pending.

**Provisioned-headless GREEN189 qualified:** sourcec693ada6/test05970ae5
retains all20 RED188 IDs/order and passes20/20. Signed-out provisioned Admin
creation completes without the interactive worksheet receipt callback; denied
Reader refuses before Config setup saves. Controller358662faec6d4b3195e74c16eb22f421 /
worker450c69e4142a4f1cb42f13056cd04e9f; normal preserved native audit
22:29:49.5814477Z, five package/495 tooling/twelve source/four harness pins,
zero desktop/native failures. This is a direct provisioned-service source probe,
not built-package acceptance. Catalog EDIT/no-op, remaining worksheet/Create and
current-source regression/static gates remain open; no build/deploy.

**Readonly-owner GREEN187 qualified:** sourcee499afaa/test1452c0cf retains all31
RED186 IDs/order and passes31/31. Readonly operators refuse before buffer changes;
writable Create remains an actual-handler positive control. Controller
2b784a5d22d7452d96e8631d3fa89db4 / worker2c9b896abc244eb0b625ce5a25c3834b;
normal preserved native audit22:19:41.1189450Z, five packages/494 tooling/twelve
source/four harness pins, zero desktop/native failures. These remain source
probes, with the owned readonly-save seam; no build or comprehensive acceptance.

**Provisioned-headless RED188 qualified:** unchangede499afaa/test05970ae5
completes17 PASS/3 FAIL over20 direct service checks. A provisioned Admin with no
interactive session fails to apply its create because the worksheet receipt
callback is reached without a context; the denied Reader reaches three Config
setup saves before queue authorization refuses. Controller
0e52a7ee8e694585b7bd0ba9baba2fcf / workere96a3a28a62847bbb63d898144debcdc;
normal preserved native audit22:21:59.2574580Z, five packages/495 tooling/twelve
source/four harness pins, zero desktop/native failures. Correct these within the
approved separate headless path; no interactive authority may come from a hint.


**Worksheet exact-ID retry GREEN185 qualified,2026-10-16 Pacific:** source
1b316e4b/test58a1c69d passes64/64 with corrected182 IDs/order retained. The actual
Upload handler independently saves exact zero active entities and staging results,
stops later writes after authority/input loss, reports known saved partials, and
reconciles a failed-result-save fresh retry by the original Event ID/System_Key
without another create. Controller82f8bf37e03144e0bb0b786bab1a33a5;
worker0f226933241b400b9edc7e8539b402f8; five package/493 tooling/twelve source/four
harness pins/settings/fixtures and normal native audit22:10:38.7535964Z qualify,
zero desktop/native failures. Current-source regressions/static and remaining
D13/Create/headless/EDIT/imported-row proof remain open; no build or acceptance.

**Readonly-owner RED186 qualified:** unchanged1b316e4b/test1452c0cf records
27/4 across31 checks. Core accepts readonly operator owners and both Create/Upload
change their buffers before save refusal. No readonly OS save is attempted by the
owned-fixture seam; operator files and canonical inventory remain unchanged.
Controller1bcfa4dbd7cd4cad98f1e65ba697081f;
workerce086f8319f64442887f64b966de0d0c; all five package/494 tooling/twelve source/
four harness pins/settings/fixtures and normal audit22:14:10.8049648Z pass.
This is in-memory refusal coverage, not unauthorized persisted-output proof.


**Corrected worksheet comparison183 qualified:** productc486cfc4/testc03741c7
retains182's64 IDs/order and narrows54/10 to62 PASS/2 FAIL. All tested authority,
changed-row and actual partial-notice assertions pass. Only failed-save fresh
retry duplication and retention of the original exact event/entity still fail.
Controllerb9106d2bb2814d29991aa32a693acfb7; worker275160656d6a4826a44b897309e0dba8;
normal preserved native audit21:52:43.9458665Z, five packages/493 tooling/eleven
source/four harness pins and zero desktop/native failures. No whole-gate GREEN.

Source1b316e4b implements durable event IDs and exact queue/canonical lookup in
the existing Upload Result boundary, with independent staging-save confirmation.
It introduces no new general store, object bridge, identity mapping or allocation
policy. Comparison185 is pending;184 is a payload-observer setup failure before
any behavioral checks, not RED. No XLAM build/deploy or4be-A acceptance.

**Worksheet result behavior under test:** READY rows retain a prepared Event ID
before queueing; QUEUED records retain that exact Event ID and owning System_Key
before canonical application. These remain values in Upload Result, with no new
managed identity headers or controls. Fresh authorization must verify the exact
existing event before resubmission or marking a saved result. No durable receipt
or rollback is claimed when its confirmation is unavailable.


**Corrected worksheet RED182 qualified:** source8d486927 exported directly from
Git/testc03741c7 retains all64 original IDs/order and reproduces54 PASS/10 FAIL,
now observing the exact worksheet form MsgBox prompt. Thus all ten failures are
reproduced with the corrected sensor. Controller0939af0217ca4f81ba7b2566e0541cca;
worker815b9917d7bc4acaa4726df6cc5c73b5; five package/493 tooling/eleven immutable
exported-source/four harness pins/settings/fixtures and normal native closure
qualify through21:45:35.9201880Z, zero desktop/native failures. The working
implementation was not reset. Currentc486cfc4 comparison183 is pending;181's
three notice flags remain observation-limited. No build or overall GREEN.


**Worksheet notice-observation correction:**180's54/10 and181's observed59/5
include three partial-notice assertions that read modAdmin's notice buffer rather
than the actual worksheet form's message. Do not treat those three flags as proven
presentation failures or fixes. The independent source/operator write and exact
retry assertions remain valid. Correct the worksheet MsgBox observer and replay
unchanged original source8d486927, then currentc486cfc4, retaining all64 IDs/order.
An explicit11-component Git export is prepared for the original-source replay;
no product-source reset or mixed-source comparison is intended. Add/Delete's own
modAdmin notice probes and their existing qualified scopes are unaffected.


**Worksheet Upload RED180 qualified,2026-10-16 Pacific:** unchanged product
8d486927/test2dcd0f9c completes54 PASS/10 FAIL over64 actual-handler checks with
no harness exception. Signed-out preflight still creates/saves output; changed
pending rows are accepted; post-apply sign-out permits the operator save; result
save failures and post-save authority loss lack honest partial reporting. A fresh
retry after failed result save creates a duplicate and does not retain the original
exact event/entity identifiers. Authorized exact zero creation, active state and
unknown staging-column controls pass. Controller6bac7d243c034ec291e6ebcf5d20ec1f;
worker140aab41dc3b47dfa49d3598feb4e459; five package/493 tooling/eleven source/four
harness pins/settings/fixtures and normal native closure qualify through
21:32:34.0680181Z. Source changes remain within D8-INV-01; no build/deployment or
new general receipt store is authorized.4be-A remains incomplete.


**Delete continuation GREEN176 qualified,2026-10-16 Pacific:** source8d486927
passes29/29, retaining RED174's exact names/order. Core coordinates and independently
verifies the all-active System_Key retirement result; Admin checks authority/inputs
before the later catalog batch/save/confirmation. Authorized deletion reopens,
post-processor sign-out prevents catalog retirement and reports the exact saved
partial, and unknown catalog/entity columns survive. Controller
ed0124d1601f4c838223dbd3529e5e85; workerb1d6d98b6a8c4132a090d193b20967bb;
five package/492 tooling/eleven source/four harness pins, settings/fixtures and
normal native closure qualify through21:22:02.9568052Z, zero desktop/native errors.
17529/29 qualifies the behavior before consistent phase constants in8d486927.
Add17719/19, Edit17823/23 and catalog17927/27 all qualify on this source.
Maintenance07 validates six reports/three schemas:375 components/6634 procedures/
143534 lines,194 duplicate groups,9/45 dynamic calls, no oversized growth and
passing new-size ratchets versusb936503e. No XLAM build/deploy or comprehensive4be-A acceptance. Worksheet
joint writes/result-save retry, remaining Core/headless/D13, packaged/regression/
recording/guidance and Release1 gates remain open. Config causality is unresolved.


**Delete processor-return RED,2026-10-16 Pacific:** product47b50ef7/test0fbdfb99
qualifies17326 PASS/3 FAIL over29 actual Delete checks; diagnostic174/testd1ef4360
retains all names/order and26/3. Both generated same-SKU entities retire exactly
and unknown columns survive, but authorized continuation fails and post-processor
sign-out still permits the catalog retirement save without an honest partial notice.
174's five package/492 tooling/nine source/four harness pins, settings/fixtures and
normal native closure qualify through21:12:26.6508251Z. Source28d4306e now moves
exact retirement coordination into Core and guards the later catalog batch;
focused comparison175 is pending. No build/deploy or comprehensive acceptance.


**Add continuation GREEN169 qualified,2026-10-16 Pacific:** source47b50ef7
passes19/19, retaining RED167's exact names/order. Core plans the owning create's
catalog/entity fields before queueing and independently verifies exact saved
receipt/log/catalog/entities before adopting its own result. The authorized Add
reopens; post-processor sign-out reports saved partial and stops continuation.
Controllerbbe148228055406bb49e8e5cc081c07c; worker9f83528556b145efa0e9f478c4aa1ba4;
five packages/491 tooling/nine source/four harness pins/settings/fixtures and
normal native closure qualify through20:59:40.5041125Z, zero desktop/native errors.
The incomplete168 comparison identifies a missing-key Dictionary lookup corrected
by47b50ef7; it is not an additional RED or GREEN. Edit17023/23 and catalog17127/27 now qualify with
retained names/order and normal native audits21:02:38.6318834Z and
21:04:50.5011782Z. Static06 qualifies all six reports/three schemas with373 components/6624
procedures/143367 lines,194 duplicate groups and9/45 dynamic calls. There is no
oversized growth; three new components max282 lines and59 new procedures max63
pass the size ratchets versusb936503e. These are unsaved real-handler source overlays,
not built packages. Delete/worksheet/result-save retry and broader4be-A remain open.
Config/Auth are unmeasured in169;166's unresolved diagnosis retains its own3d66ac92
source scope. No build/deployment or new control IDs.


**Full comparison166 qualified,2026-10-16 Pacific:** product3d66ac92/testeeec095c
completes299 PASS/1 FAIL across300 unique checks, retaining135 names/order with no
harness exception. Only InventoryEntry.SourceAuthAndConfigPreserved fails. All
five package/490 tooling/eight source/four harness pins, settings and fixtures
restore; normal native closure qualifies through20:42:43.7367441Z with zero Excel
events. Controller050b2f01fc01419e81dbeed4b59010d7;
worker6ba01fdf595f430f9e11359f71806572. Long normal shutdown finishes without force.
This qualifies the comparison's observation, not whole-suite GREEN or built-package
acceptance. Exact quantity, managed fields and bounded retry controls pass.

**Add continuation RED167 qualified:** unchanged product3d66ac92/test9770b233
reproduces17 PASS/2 FAIL across19 actual-handler checks. Authorized Add saves the
owning generated zero-quantity entity but does not reopen; post-processor sign-out
saves that entity without an honest saved-partial notice. Controller
59b2f023689f4c2d82cebe60a73b26c0; worker0910ffdacbd34942b0592cbf1a88df8f.
Five package/491 tooling/eight source/four harness pins, settings and fixtures
restore with normal native audit20:45:45.3429007Z, zero Excel events. D8-INV-01
requires exact own-result acknowledgement and refusal after authority loss.
No XLAM build/deployment or comprehensive4be-A acceptance.


**Managed-field regression GREEN,2026-10-16 Pacific:**16533/33 on unchanged
product3d66ac92/testeeec095c retains all original names/order.164 locates a dirty
owned seed fixture; closing only its verified persisted copy without saving
restores admission and preserves bytes. No guard or business policy changes.
Normal native/pin/settings/fixture closure passes through20:09:55.6993159Z. Full166
is running; no new control IDs, build/deploy or comprehensive acceptance.

**Cleanup resolved,2026-10-16 Pacific:**163 exits without force; all pins,
settings and fixtures restore, with zero native failures through19:58:45.3089330Z.
Its257/3 over260 remains an incomplete comparison with an unreached managed-field
handler. Diagnose admission in the focused gate before any guard edit; no new
control IDs, build, force approval or full acceptance is implied.

**Full comparison163 incomplete,2026-10-16 Pacific:** source3d66ac92 observes
257/3 over260 emitted checks including one harness exception. The first managed
field handler is unreached; its setup/entry cause is unresolved, not product RED.
Known Config byte failure remains. Headless owned Excel cleanup is blocked; no
force termination, final preservation/audit or full300 qualification is claimed.
No new Excel cohort/build until cleanup. Existing23/27 source GREEN scopes stand;
no control ID or comprehensive acceptance change.

**Regression checkpoint,2026-10-16 Pacific:** source3d66ac92 qualifies catalog
GREEN16227/27 with preserved normal native closure through19:35:28.8443616Z.
Final-source maintenance validates all three schemas with194 duplicate groups,
9/45 dynamic calls and no oversized-module growth. Full Inventory comparison163
is running; source overlays are not built-package or comprehensive acceptance.

**Exact Edit continuation GREEN,2026-10-16 Pacific:** source3d66ac92/testb7be62d7
qualifies16123/23 with exact RED153 names/order retained, clean pins/settings/
fixtures and normal native closure through19:32:53.5398853Z. Successful exact
quantity saves reopen the form; sign-out after processing reports saved partial
and refuses continuation. No control IDs change. This is unsaved source-handler
coverage; catalog/full Inventory regressions, Add/Delete own results, worksheet
write/result-save retry, built packages and comprehensive4be-A remain open.

**Full-Edit continuation,2026-10-16 Pacific:** b84093c5/test21556a44 qualifies
RED15314/9 over23 actual Edit-handler checks. No-op continuation fails, and the
changed-quantity cases do not reach the processor. Diagnose the earlier catalog
refusal before correcting quantity acknowledgement. Native/owned/pin preservation
passes through19:06:04.0365010Z. No control IDs or acceptance gates are closed.

**Catalog phase progress,2026-10-16 Pacific:** sourceb84093c5 qualifies the
real Core saved-byte confirmation27/27 and retained component32/32 gates, exact
assertion retention and clean normal native/owned closure through18:48:12.8617567Z.
Memory-only Saved flags refuse; verified saves can continue; post-save authority
loss reports partial. These are unsaved source probes, not rebuilt XLAMs or
packaged callback acceptance. No control ID or comprehensive acceptance change;
the retained108-handler input matrix now qualifies GREEN151 on this source,
exact RED138 names/order and preserved normal native closure through19:00:06.4994974Z.
Own-write acknowledgement, worksheet write/result integration and broader gates
stay open. The108 result uses unsaved overlays and does not qualify built packages.

**Catalog phase contract,2026-10-16 Pacific:** the user approved applying the
D8-INV-01 catalog phase after restructuring: plan all fields, one joint check,
write the batch, recheck, save, confirm. Refuse already-open unsaved workbooks;
report saved-but-unconfirmed as partial. Focused GREEN must precede build/deploy.
The old interleaved patch remains unapplied. A component gate is prepared without
building/saving an XLAM; the scoped RED/GREEN results above apply. Excel was closed with user authorization.
Packaged callbacks and the remaining4be-A gates still apply; no XLAM was built.

**Config diagnostic boundary,2026-10-16 Pacific:** product68949ab0/testfb59319c
retains49/1 over the exact50 baseline checks. The Config byte difference in authorized controls
is isolated to core.xml and Excel runtime-metadata record3073 in workbook.bin;
other payloads, record headers/order, table cells/shapes and observed properties/
bindings are unchanged. Denied actions make no Config saves/part changes. The
required written cohort diagnosis is in the code Inventory receipt; comprehensive
semantics remain unproved and the raw byte-preservation assertion remains FAIL.
Five packages/all486 tooling/settings/fixtures and normal native/owned closure
qualify through07:52:35.9468342Z. No control ID, wording, catalog, runtime contract,
deployment or acceptance changes; the blocked catalog edit/prototype remain unbuilt.

**Current Inventory boundary,2026-10-16 Pacific:** source68949ab0 passes all seven
ROW assertions within baseline137's49 PASS/1 FAIL; Config remains unresolved.
Focused input138 is88/20 with preserved packages/all486 tooling/settings/fixtures
and normal native/owned closure through07:03:14.2959637Z. An incomplete, unbuilt
Core input prototype is staged. Automatic approval review rejected the guarded
live catalog mutation/save patch twice; its exact diff and review note are saved
under code tests/proposals. The user has now authorized the batch restructuring
above under D8-INV-01. No deployment or complete acceptance; remaining result/write phases,
Config semantics, headless/Core/refusal/retry and broader4be-A gates stay open.

**Inventory full comparison135,2026-10-15 Pacific:** productb936503e/testad7b7056
records272 PASS/28 FAIL over300 checks, exact257-name/order prefix and no harness
exception. Field/quantity/bounded-retry protections pass; seven ROW and20 changed-
input checks plus unresolved Config preservation fail. Preserved five packages/
all486 tooling/settings/fixtures and normal unforced native/owned closure qualify
through2026-10-16T06:43:57.8070488Z. Static370/6568/142598 retains194/9/45 and all
size limits. Config changes are located during three save-helper calls per writing
control and affect standard core.xml/workbook.bin parts; semantic significance
remains unresolved. Source68949ab0 removes ROW from form/display/payload/signatures;
its packaged identity proof is pending. No promotion, new control ID or acceptance.

**Inventory quantity and bounded-retry checkpoints,2026-10-15 Pacific:** actual
Edit/reason target test moves11/1 to12/12 on306fa2da. A confirmed queued-event fault
and fresh-form retry then establish17/3; adding an unrelated pending event yields
17/5 over22 checks. The bounded correction onb936503e passes22/22, reuses the
original event once, reaches the exact target and preserves the unrelated event/
quantity. Five packages/all486 tooling/settings/fixtures and normal owned/native
closure qualify through2026-10-16T06:24:09.0656757Z. Candidate remains unpromoted.
Full300 comparison and safe Config part/save-phase instrumentation are prepared;
cause, remaining ROW/input revalidation, create/result-save retry and broader
acceptance stay open. Existing control IDs and catalog43/186 remain unchanged.

**Managed-field guard GREEN,2026-10-15 Pacific:** actual modal Additional Field
and worksheet Upload tests move28 PASS/5 FAIL on08d0e3f1 to33/33 on73e883b0,
unchanged test9367159b and identical assertion names/order. System_Key/Condition
cannot enter through custom fields; ordinary custom fields remain accepted.
Five packages/all486 tooling/settings/fixtures and normal owned/native closure
qualify through2026-10-16T06:00:02.9654160Z, without desktop stops/Excel failures.
No control ID, catalog or promotion change. Remaining Inventory gates and unresolved
Config diagnosis stay open; exact Edit quantity correction is prepared, not GREEN.

**Inventory authority comparison,2026-10-15 Pacific:** source/test08d0e3f1 records
229 PASS/28 FAIL over257 checks,42 actual handler/yield cases and no harness
exception. Tested stale authority/session/capability/root refusals and authorized
zero-quantity controls pass. ROW display/payload, selected-input replacement,
exact Edit quantity and Config diagnosis remain open. Five packages/all486 tooling/
settings/fixtures and normal owned/native closure qualify through
2026-10-16T05:40:51.8753855Z. Build121/cold122 qualify the unpromoted candidate;
static duplicate/dynamic counts remain194/9/45. Existing control IDs/catalog43/186
remain. Reserved-field modal/Upload tests are prepared, not yet run; complete
Core coordination, identity, retry, visible proof and broader acceptance stay open.

**Current Inventory implementation checkpoint,2026-10-15 Pacific:** focused
source1c9bff87/testc60fad9f passes11/fails1 at exact saved Edit target quantity,
with owning identity/other quantities preserved, five compiles and clean preserved
closure through2026-10-16T05:01:20.9278151Z. Config is unmeasured in this focus and
remains unresolved. The first source increment binds the original operator before
inspection and uses Core live-source/session/capability checks at the form actions
and prompts. Refusal is displayed in the existing status label with fixed sign-in,
changed-source/session or missing-ADMIN_MAINT wording. Pure search helpers move
unchanged to avoid form growth. No candidate/native visible GREEN; complete Core
coordination, selected-input revalidation, identity/quantity, retry and broader
gates remain open. Existing control IDs, catalog43/186 and deployment are unchanged.

**Current Inventory replacement evidence,2026-10-15 Pacific:** unchanged source
1c9bff87/testf379ae51 completes183 PASS/68 FAIL,251 unique checks without a harness
exception. All190 prior checks/outcomes and42 actual handler/yield cases are retained/
reached. Replacement/prompt continuation and source-root foreign-file/operator-save
defects are proved; foreign contents/quantity redirection remain unproved. Normal
unforced owned/native closure and package/all486 tooling/settings/fixture preservation
qualify through2026-10-16T04:54:07.6935062Z, without desktop stop or Excel failure.
Config cause remains unresolved. Exact-entity Edit target-quantity and partial/
retry/remaining gates stay open. No product wording, recording catalog or package
change. See the code Inventory receipt for exact scope and the next protecting test.

**Latest Inventory diagnostic,2026-10-15 Pacific:** source1c9bff87/testd9aab17a
retains all185 prior checks/outcomes and adds five passing read-only Config
extraction checks:142 PASS/48 FAIL, no harness exception. Config table cells/shapes
remain unchanged; metadata and unidentified Other package-part changes leave
causality unresolved in the required artifact. Five-package/all486 tooling/settings/
fixture preservation and normal owned/native closure qualify through
2026-10-16T04:36:26.4217803Z, with no desktop stop or Excel failure. Replacements,
remaining prompts and partial/retry gates stay open. Product controls/wording,
catalog43/186 and packages remain unchanged;4be-A is incomplete.

**Current Inventory expanded RED,2026-10-15 Pacific:** unchanged source1c9bff87/
testc8321d65 completes137 PASS/48 FAIL,185 unique checks with no harness exception.
All45 prior names/order/outcomes remain;30 actual Add/Edit/Delete/Create/Upload
handler/yield cases reach their intended boundaries. Authorized modal Add and
worksheet Upload persist exact zero-quantity entities. Stale authority and changed
catalog continuation fail; worksheet Create/Upload save after another-warehouse
authority switch. Preserved packages/all486 tooling/settings/fixtures and normal
unforced closure qualify through2026-10-16T04:22:45.9302285Z, with zero desktop stops
or Excel failures. Config cause remains unresolved in the required cohort-bound
artifact. Additional replacement/yield/partial-result/Core/headless tests and
diagnosis remain before implementation/qualification; no product or catalog change.

**Current Add/Edit Inventory checkpoint,2026-10-15 Pacific:** unchanged recording02/
source1c9bff87 trial115 completes35 PASS/10 FAIL, retaining all45 assertion names/
order without a harness exception. The actual Ribbon/modal OK action persists a
new exact entity after sign-out, proved by read-only reopen without a diagnostic
save. Authorized controls persist exact quantities. ROW remains in payload/display;
one replacement-session case captures another workbook. Other-warehouse Admin does
not mutate inventory. Auth bytes are preserved; Config byte-change cause is
unresolved. Five packages/all485 tooling/settings/fixture preservation and normal
owned/native closure qualify through2026-10-16T00:02:59.4379339Z, without an Excel
failure or desktop stop. Exact evidence: code Inventory entry receipt.

Normative **D8-INV-01 is approved,2026-10-15 Pacific**, including the three
tightenings in docs98f63d7. Product controls/wording, catalog43/186 and packages
are unchanged at approval. The approved contract captures the source
operator before inspection, requires Core live-session/source authorization and
joint input checks after every declared yield and before writes, removes ROW under
D14 and preserves honest partial results/retry. Existing catalog selection,
zero/non-counted creation, exact-key retirement and worksheet staging semantics
remain. D13 explicitly protects zero-quantity creation through modal Add and
worksheet ADD; this decision authorizes no change to D14's locked quantity wording.
Modal catalog/source/selection and affected-entity replacement after a yield must
refuse without silently using the replacement, including Add before entity creation.
The Inventory receipt's written `Config diagnosis` section is a required D13
deliverable tied to each RED's exact product/test commits and controller/worker IDs;
it records cause or unresolved status, evidence and next diagnostic. Focused GREEN
cannot silently close the unresolved finding. No new ControlId, replay adapter,
historical import or full form acceptance. Expanded Edit/Delete/worksheet D13 RED
is required before implementation. Tester127/Settings202/recording80/Receiving121
stand; Release1 fixture conformance and remaining controls keep4be-A open. Earlier
dated checkpoints below retain their scopes.

**Current shared lifecycle regression,2026-10-15 Pacific:** source1c9bff87/
recording02 passes80/80 with two original-size reviewed captures. Package/all484
tooling/settings/fixture preservation and normal owned closure pass through
23:44:34.0908423Z, with zero delayed Excel failures or desktop stops. Initial99's
option refusal is before Excel, not product RED; fresh112 explicitly supplies the
already implied published-read flag. Tester127/Settings202/Receiving121 stand.
The Add/Edit Inventory Ribbon/modal diagnostic is prepared against unchanged
product source; its ROW/context source findings are not native persistence proof.
No new recording ID, product correction, architecture approval or deployment.
Release1 fixture conformance and remaining coverage keep4be-A open.

**Current Settings regression,2026-10-15 Pacific:** unchanged recording02/source
1c9bff87 passes202/202 with ten captures reviewed at original size, including
Operations maximize/restore. The test retains41/172 and42/179 and adds the approved
43/186 catalog expectation. Earlier27/2 catalog mismatch and190/1 obscured capture
remain partial; their assertion prefixes are retained. All five packages/all484
tooling, settings/fixture cleanup, original taskbar restoration and normal owned
closure pass through23:34:52.4228054Z, with zero delayed Excel failures or desktop
stops. No product, callback or capture-guard change. Receiving121/Tester127 stand;
recording lifecycle is running. Release1 fixture conformance and uncovered controls
keep4be-A open. Code receipts provide exact scoped evidence.

**Current Receiving technical gate,2026-10-15 Pacific:** unchanged recording02/
source1c9bff87 trial108 passes121/121, retaining all prior behavior-check names/order.
All15 published captures are reviewed at original size. The owning parent removes
its exact fixture after unforced worker/Excel exit; settings/package/template/all484
tooling preservation, original taskbar restoration and original owned closure
receipts pass. Zero delayed Excel failures qualify through23:15:41.5845891Z, with
no desktop stop. Older107 remains121/1. This qualifies the current packaged/early-B0
technical gate; comprehensive B0/4be-A and human acceptance remain open. Tester127
stands, Settings is running and lifecycle is prepared. Release1 fixture conformance
and uncovered controls remain required; exact evidence is in the code receipts.

**Current Tester regression,2026-10-15 Pacific:** unchanged recording02/source
1c9bff87 passes127/127 with eight reviewed captures. Independent completed,
interrupted and unconfirmed conclusions remain honest across all three views.
Package/all484 tooling pins, settings and owned cleanup pass; normal closure and
zero delayed Excel failures qualify through22:57:36.4777226Z. No desktop stop.
The separately launched runner completes with original orchestration exit codes0
despite launcher observation143. B0 parent-owned cleanup has four passing entry
refusal guards; full121 rerun is prepared, not qualified. No product behavior,
catalog or authorization change. Current B0/4be-A remain open; see code receipts.

**Current B0 result,2026-10-15 Pacific:** unchanged recording02/source1c9bff87
trial107 completes121 passing checks and one disposable-cleanup harness failure.
All15 published images are reviewed, including original-size native states,
applied-source proof and honest stopped-run failure. No product assertion fails.
Packages/template/all484 tooling pins and settings are preserved. Delayed worker/
Excel exit is unforced; native audit through22:39:30.7159407Z finds zero failure
events. Outer observation143 lacks its original orchestration receipt; recovered
monitor closure and original-taskbar restoration are recorded separately. Proposed
worker termination was rejected by automatic review and never executed; natural
exit removes that need. No approval is pending. Child-cleanup failure remains in
the result; parent-owned post-worker cleanup is required for full qualification.
Current B0 and comprehensive4be-A remain open; see the code Receiving receipt.

**Current B0 tooling checkpoint,2026-10-15 Pacific:** diagnostics103/104 end44/2
and41/2, with harness exceptions only, preserved normal closure and restored
taskbar preference. Dedicated blank-fixture RED->GREEN retains all six cases,
preserves exact window size/topmost state and continues to refuse covered images.
B0-only test placement now moves an owned restored fixture inside its existing
work area; native maximize, required sizes, product callbacks and capture guards
are unchanged. Full107 runs with all assertions and original taskbar restoration
required. No product RED or current B0/4be-A acceptance is claimed. Exact scoped
evidence is in the code Receiving receipt; Aggregation273 and prior gates stand.

**Current Receiving B0 checkpoint,2026-10-15 Pacific:** recording02/source1c9bff87
trial96 ends44 PASS/2 harness exceptions: obscured native capture and child cleanup.
No product assertion fails. Normal preserved closure passes through21:58:55.9692400Z
without a desktop stop; five residual startup-probe copies are verified and removed
after process exit. Failure-only metadata now preserves refusal, single attempt,
no image and caption redaction in five isolated checks; native capture code and
product remain unchanged. Full trial103 continues with every check/guard. Current
B0/4be-A acceptance remains open; the code Receiving receipt gives exact evidence.

**Current six-group Aggregation qualification,2026-10-15 Pacific:** fresh unchanged
NamedReturns57/FeedReopen29 join path88/Ownership60/Completion60/Restart14, proving
273 distinct checks with identical five-package/all484 tooling pins. The57 retains
interrupted94's40 passing checks;94 remains40/1 stop evidence. Normal preserved
closure and zero delayed native events pass through21:55:07.4471793Z, without a new
desktop stop. Recording125, independent guide135/eight reviewed captures and cold/
static gates stand on source1c9bff87. Source/feed restoration requires reopening;
result returns preserve truthful known-output/receipt state. Catalog43/186 and
authority are unchanged. Current Receiving B0 is running on byte-identical pinned
copies/template. Shared regressions, Release1 fixture conformance and remaining
coverage keep4be-A open; exact provenance is in the code Aggregation receipt.

**Current Aggregation regression checkpoint,2026-10-15 Pacific:** recording02/
source1c9bff87 qualifies path88/Ownership60/Completion60/Restart14 (199 distinct),
with identical five-package/all484 tooling pins and preserved normal closure through
21:31:00.3298002Z. NamedReturns94 stops40/1 on actual error5 at21:37:15.1398023Z;
its40 passing checks retain the earlier57-check prefix. Clean preserved closure
passes through21:37:43.2865463Z. No whole GREEN or product RED is claimed. The user
resumes; passive inspection is clear at21:39:25.8217256Z and pins match. Fresh
unchanged NamedReturns100/FeedReopen101 run without repeating completed groups.
Catalog43/186, wording and authority are unchanged. Current B0/shared regressions,
Release1 fixture conformance and remaining coverage keep4be-A open. Exact evidence
is in the code Aggregation receipt; no security change or new approval is implied.

**Current Aggregation guide acceptance,2026-10-15 Pacific:** unchanged recording02/
source1c9bff87 passes135 unique checks with eight reviewed captures. Independent
successful actions match both authored steps; interrupted recording stays Incomplete
and a refused second action stays Failed/unmatched. Source success is not borrowed.
Reader authoring refuses. Diagnostic, How-To and Compare both preserve the same
evidence and show readable instructions/results. Exact saved output and unchanged
sources pass. Pins/settings/cleanup and normal native/owned closure qualify through
20:51:56.8313608Z. Cold Operations start/all five compiles and exact seven-component
source delta pass through20:53:08.0573248Z. Catalog43/186 and authority are unchanged.
The code Aggregation receipt names exact controller/worker evidence. Six-group
current D8 regressions are running; shared-store/Release1, remaining coverage and
current Receiving B0 keep4be-A open. Earlier stopped trials retain their limits.

**Current stop,2026-10-15 Pacific:** corrected guide trial87 on recording02/
source1c9bff87 ends7 PASS/1 desktop-stop harness failure after actual error5 at
20:23:20.1669715Z (13:23:20 Pacific). Only compiles, fixture and actual Start pass;
no guide/output/conclusion or images qualify. Pins/settings/owned cleanup and
normal native/owned closure pass through20:24:09.5596802Z; Excel is closed. No
bypass or new runtime dispatch follows. Qualified recording104/outcome27 retain125
distinct checks; full static194 duplicates/9/45 calls and caps stand. Cold/source
comparison, current relevant regressions/guidance/control coverage and4be-A/B0
remain open. Handoff186 records the unchanged-candidate guide continuation.

**Final-candidate recording qualification,2026-10-15 Pacific:** recording02/
source1c9bff87 passes104/104, retaining every RED assertion/order. Exact same-package/
484-tooling retention with outcome27 proves125 distinct checks. All controls,
redaction/context, exact persisted output, suppression/store faults and preserved
normal native/owned closure pass through20:15:46.4874456Z. Guide7/1 is an explicit
short-path reader harness failure, with clean closure through20:18:13.7730381Z;
no product RED or guide GREEN. Test549c1d79 fixes the full-path read and adapts the
new optional notice in non-recording regressions, preserving product/assertions.
Corrected independent guidance, cold/source comparison, relevant regressions and
4be-A/B0 remain open. No desktop stop or promotion.

**Static qualification,2026-10-15 Pacific:** complete maintenance generation and
ratchet verification pass for source1c9bff87:366 components/6559 procedures/142380
lines,194 duplicate groups and9/45 dynamic calls; no old oversized growth and new
maxima213/83 within1000/200 caps. One redundant wrapper/procedure and three lines
are removed; no exception is needed. Source-only evidence is distinct from the
running final104/guide tests. Cold/source comparison, current relevant regressions
and4be-A/B0 remain required.

**Outcome wording GREEN,2026-10-15 Pacific:** candidate02/source1c9bff87 passes
27/27, clearing both message failures with exact RED names/order and484 tooling
pins unchanged. Actual connection/audit outcomes preserve independently verified
output/receipt facts without an unproved retained-attempt claim. Five compiles,
source preservation, pins/settings/cleanup and normal native/owned closure pass
through19:59:19.4545410Z; build closure passes through19:53:38.6669835Z. No desktop
stop. Catalog43/186, positive outcomes and authority are unchanged. Candidate02's
full104 and independent guide tests now run serially; full static generation and
relevant regressions/4be-A/B0 remain open.

**Outcome wording correction,2026-10-15 Pacific:** actual-handler RED25/2 has
only two failed claims: failed connection and post-save audit failure refer to a
retained attempt where independent receipt checks find none. Exact saved output,
owner truth, context/redaction/conclusion, compiles and preserved normal closure
pass through19:51:00.1405429Z. Source1c9bff87 removes those message claims and the
redundant seven-ID wrapper; catalog43/186 and positive outcomes are unchanged.
Candidate02 build, unchanged27/104 GREEN, full static and relevant regressions/
guidance remain pending. No output/authority/receipt or replay behavior changes.

**Recording qualification,2026-10-15 Pacific:** unchanged candidate01/source857d250a
passes104/104, retaining all RED names/order, clearing52 failures and all483 tooling
pins. Seven actual controls record redacted source-bound pairs with no loading noise;
exact persisted output/source preservation, tracking suppression and reached store
faults pass. Five compiles, settings/pins/cleanup and normal native/owned closure
pass through19:46:00.2957033Z without a desktop stop. Earlier71/1 retains its partial
status. Focused failed-connection/post-save-audit message honesty is now under RED
verification; static duplicate closure, independent guides/relevant regressions and
4be-A/B0 remain open. Catalog43/186 has scoped recording qualification only.

**Current stop,2026-10-15 Pacific:** recording candidate01/source857d250a ends
71 PASS/1 stop-related harness failure after actual error5 at19:24:50.1946379Z
(12:24:50 Pacific). All71 retain the exact RED prefix. Five compiles, pins/settings/
cleanup and clean native/owned closure pass through19:25:18.2119683Z; Excel is closed.
This is not GREEN104 or catalog43 acceptance. Build closure also passes through
19:21:21.2063645Z. Source-only static9/45 calls and size caps hold, but duplicates
increase194->195 (`modAggregationActivityCodes.ControlIds` / Tester ControlIds);
full maintenance generation is incomplete. No exception, bypass or further runtime
dispatch occurs. Recording/guides/regressions/static and4be-A/B0 remain open.
Handoff185 records the unchanged-candidate rerun after user resume.

**Aggregation recording contract,2026-10-15 Pacific:** actual Ribbon/form RED
on unchanged owner-09 completes52 PASS/52 expected FAIL, with authorized exact
persisted output and all preservation/compile/native closure gates passing through
19:15:22.0736922Z. Catalog43/186 is implemented but unqualified: source-bound
redacted pairs use the existing observer, programmatic loading/smoke stays excluded,
and optional recording cannot block authorized aggregation. Complete/stopped and
indeterminate persistence remain explicit; no rollback or inventory application is
inferred. Form geometry and button captions are unchanged. Pending controls:

| ControlId suffix (`ADMIN_AGGREGATION_`) | Actual control/action | Positive owner fact |
| --- | --- | --- |
| OPEN | `btnAdminHqAggregator` / actual callback presentation | OPENED |
| REFRESH | `btnDiscover` | DISCOVERED; review READY/rejected sources |
| ADD_SERVER | `btnAddServer` | STAGED; connection entry focused |
| CONNECT | `btnConnect` | CONNECTED; Windows result only, operator-required for R1 replay |
| SELECT_SOURCE | deliberate `lstSources` click | SELECTED; session-only selection |
| AGGREGATE | `btnAggregate` | COMPLETED; explicit owner-confirmed saved advisory output |
| CLOSE | Close button or window close | CLOSED |

AGGREGATE also supports REJECTED/DENIED/FAILED/CANCELLED/INDETERMINATE/
COMPLETED_STOPPED without a positive completion conclusion. User feedback retains
known persistence and reopening; connection failure uses fixed wording and clears
transient credentials. Prior catalog42/179 definitions remain supported. GREEN,
guides, relevant regression/static and4be-A/B0 acceptance remain required.

**Current matrix qualification,2026-10-15 Pacific:** all ten owner-09 return/phase
groups pass with447 distinct assertions on identical packages/all481 tooling pins.
Connections45 each, confirmed review72, cancelled review62, failed result57, both
completed-result variants37 each, before/after save47 each and after promotion52
cover all five source/feed/authority faults. Compiles, source preservation, pins/
settings/cleanup and clean native/owned closure pass through19:04:46.7368156Z;
no desktop stop. Known complete output and retained review state stay honest.
Relevant regressions, aggregation recording/guidance and4be-A/B0 remain open.
Catalog42/179 and product source45336d88 are unchanged at this qualification.

**Focused workflow acceptance,2026-10-15 Pacific:** owner-09 source45336d88 passes
29/29 with exact RED21/8 name/order retention and all481 tooling pins unchanged.
Old captures remain refused after setting restoration in the same session; fresh
captures persist exact selected output. Compiles, preservation, settings/pins/cleanup
and normal native/owned closure pass through17:39:54.1534626Z. Static05 also passes
all caps/duplicate/dynamic-call ratchets. An
observed untrusted feed now consumes that Core aggregation capture. Restoring saved
settings keeps the old form refused; reopening creates current authorized context.
Only `modAggregationAuthority.Check` changes after21/8 RED. Global sessions, shared
store, receipt ownership, source inventory and separate headless authorization stay
unchanged. Cold-start Operations/five compiles and clean preserved closure pass through
17:41:36.1395087Z; compiled comparison changes only Core Authority among358 components.
Current full matrices and relevant regressions remain required;
earlier owner-08 qualification retains its scope. Catalog42/179 is unchanged.

**Current reopened-feed RED,2026-10-15 Pacific:** both actual connection-return
branches first require reopening after a feed change, but restoring saved Config
bytes in the same session revives the old capture. Owner-08 gives21 PASS/8 expected
FAIL: old-capture writer refusal, no completion, preserved feed and reopening fail
per branch. Fresh-capture exact-output controls and all compiles/preservation/native
closure pass through17:26:55.9302623Z. The existing approved requirement mandates a
fresh capture after the observed change; Core correction/GREEN are pending. This is
not a new authority grant or proposal. Earlier owner-08 gates keep their exact scope;
Catalog42/179 and incomplete4be-A/B0 remain unchanged.

**Current confirmed-review qualification,2026-10-15 Pacific:** owner-08 passes72/72
for changed/missing source, changed feed, sign-out and saved-rights loss at the actual
confirmation return. Handler/direct Core require reopening without false cancellation;
feed bytes/exact retry receipts survive, with no writer and successful fresh review.
Compiles, preservation and clean native/owned closure pass through17:19:41.4146381Z.
Three full groups retain150 distinct checks on identical packages/tooling. Restored-
feed capture follow-up, cancelled-review/result/phase variants and broader4be-A/B0
remain open. Catalog42/179 and source12b39790 are unchanged.

**Current connection qualification,2026-10-15 Pacific:** owner-08 passes45/45 each
for actual failed/successful connection returns. Ordinary controls stay usable;
changed/missing sources, changed feed, sign-out and saved-rights loss all require
reopening before further work, with no writer/redirection and preserved feed/source
bytes. Compiles, settings/pins/cleanup and clean native/owned closure pass through
17:10:53.3785318Z. Windows connection results are deterministic test adapters, with
real form/Core guards. Full review/result/phase variants and broader4be-A/B0 remain
required. Catalog42/179, source12b39790 and permissions are unchanged.

**Current phase qualification,2026-10-15 Pacific:** real owner-08 checks pass32/32,
retaining all29 equivalent-RED business assertions in order, clearing eight failures
and adding three fresh-review checks. Identical packages/all480 tooling pins,
compiles, source preservation and clean native/owned closure pass. Pre/post-save
sign-out preserves feed bytes and bound retry evidence. Post-promotion complete
output stays verified/acknowledged and retry evidence survives until fresh review.
Three RED-only seam assertions remain identified separately. Full joint-check
variants, relevant regressions, recording/guidance and4be-A/B0 remain open.

**Phase verification,2026-10-15 Pacific:** D13's equivalent isolated missing-check
seam gives24 PASS/8 expected FAIL through actual handlers in disposable owner-08
copies. Before/after-save feed preservation and retry retention/binding at all
three phases fail as expected; after-promotion exact persistence and truthful known
effects pass. All prerequisites, compiles, preservation and clean native/owned
closure pass through16:56:25.0524654Z. Product source12b39790 remains unchanged.
The seam is RED-only and rejected in GREEN mode. Restored phase GREEN/full variants
remain required; focused57, cold/static gates and incomplete4be-A/B0 keep their scope.

**Supporting qualification,2026-10-15 Pacific:** owner-08 cold-start Operations
dependency resolution and five project compiles pass, with358 source-hash component
records and clean preserved closure through16:49:11.1102615Z. Static04 preserves
duplicate/dynamic-call metrics, size caps and existing oversized modules; only the
two intended product components differ from38dea294. Full return/phase variants,
relevant regressions and recording/guidance remain required. Catalog42/179 is unchanged.

**Focused wording/workflow acceptance,2026-10-15 Pacific:** source12b39790 in
unpromoted owner-08 passes57/57, retaining all RED50/7 assertion names/order and
identical tooling pins. Five compiles, source preservation, settings/pins/cleanup,
normal owned/Excel closure and delayed zero native events pass through16:47:06.1086058Z.
connection failure and success now both reach the joint post-return check. Aggregate
retains its original selected paths through confirmations/results; either review
answer rechecks before further work. Changed context shows the fixed reopening
requirement. A failed result retains the owner's verified persistence report and
adds reopening when necessary; complete saved output remains acknowledged. Confirmed
Core review distinguishes busy/context refusal from genuine cancellation. The50/7
RED protects this two-component correction. Full variants/phases and
relevant regressions remain pending;07's retained218 does not
automatically qualify08. Catalog42/179 and permissions are unchanged. No comprehensive
D8/4be-A/B0 acceptance or package promotion is claimed.

**Protecting return-boundary RED,2026-10-15 Pacific:** owner-07 completes50 PASS/7
expected FAIL through actual form handlers, with no harness exception. Failed
connection, confirmed/cancelled review and failed-result returns omit required
reopening feedback; confirmed review falsely reports cancellation, including through
direct Core. Clearing selection during a completed result makes the return check
miss a changed source from the original set. Known complete output remains verified;
refused feed writes, exact retry receipts and source bytes are preserved. Compiles,
pins/settings/cleanup and clean native/owned closure pass through16:34:05.8110120Z.
The existing approved D8 contract governs correction; no new permission, recording
ID, replay adapter or architecture decision is added. GREEN, remaining variants/
phases, recording/guidance and comprehensive4be-A/B0 remain open.

**Current retained-matrix acceptance,2026-10-15 Pacific:** frozen owner-07 passes
Ownership60 and authority/path88 with preserved settings/pins/cleanup, normal owned
and Excel closure and delayed zero native events through16:24:56.4940782Z.
Reproducible same-package retention proves218 distinct passing checks covering
all215 prior names. The interrupted56/1 remains partial; this is a qualified
composite of passing assertions, not a single whole-run GREEN. Closed-yield/phase
verification, relevant regressions, Aggregation recording/guidance and4be-A/B0
remain required. Catalog42/179, product source38dea294 and static03 are unchanged;
no package promotion, replay eligibility or security setting change is claimed.

**Current verified increment,2026-10-15 Pacific:** owner-07's existing unknown-
column action and final Write-group preservation assertion pass in a focused16/16
run. Five compiles, settings/package/tooling pins, owned cleanup and normal Excel/
controller/monitor closure pass; delayed Excel events are zero through16:08:15.3132193Z.
The selector changes test scope only. The interrupted56/1 remains partial; composite
retention, remaining ownership/authority/path and additional yield/phase tests stay
open. Catalog42/179 and product source/static03 are unchanged. No promotion, replay
eligibility, security setting change or comprehensive4be-A/B0 acceptance is claimed.

**Previous stop,2026-10-14 21:50:25 Pacific:** actual error5 stops the monitor;
write-group56 PASS/1 stop-related harness failure remains incomplete. Seven cases
pass; unknown-column and final whole-group preservation assertions are absent.
Pins/settings/owned cleanup, normal Excel/wrapper closure and delayed zero native
events pass through2026-10-15T04:52:29.5788230Z. No bypass or OLED setting change.
This continuation qualifies Tester444, retry restart14 and inspection42, retaining
integrity60/static03. Full retained-matrix proof, extra actual-yield/phase-return
tests, Aggregation observations/guidance and comprehensive4be-A/B0 stay open.
Handoff184 records continuation after user resume. Catalog42/179 and source remain
unchanged; no package promotion, new replay eligibility or new approval is claimed.

**Current retry acceptance,2026-10-14 Pacific:** owner-07 passes14/14 after actual
disposable add-in unload/reload. Durable pending evidence survives fresh Core state;
reopened form auto-promotion refuses, feed/source bytes remain preserved and native
closure/preservation pass through2026-10-15T04:31:27.6552742Z. This is add-in restart,
not machine/Excel-crash proof. All19 broader boundary cases retain their assertions
and default order under grouped selection; full composite name-level retention is
pending. Catalog42/179, product source, GREEN60/static03 and qualified Tester444
remain unchanged. Aggregation recording/guidance and4be-A/B0 remain open.

**Current scoped acceptance,2026-10-14 Pacific:** focused Tester guide127/127
passes on owner-07, with eight readable reviewed captures and clean preserved
native closure through2026-10-15T04:25:31.7165189Z. Retention proves444 distinct
owner/recording/guide checks on identical five-package hashes, including all88
earlier passing guide checks. Both interrupted runs keep their original partial
status. This qualifies the shared-store Tester regression. Catalog42/179 and
product source are unchanged; Aggregation GREEN60/static03 stand. Broader owner-07
boundary/path/retry/regression gates, Aggregation recording/guidance and4be-A/B0
remain open. No package promotion or replay eligibility is claimed.

**Continuation,2026-10-14 21:04 Pacific:** passive desktop access succeeds
with no screensaver or Excel process. Existing GuideOnly verification runs on
unchanged owner-07, retaining earlier passing owner/recording boundaries as scoped
evidence. The selector changes test scope only, not a product control contract;
no new acceptance result is claimed yet. Actual error5, lockscreen and mouse-lock
stop guards remain; no security/OLED setting was changed.

**Previous stop,2026-10-14 19:58:24 Pacific:** the passive monitor observes actual
Win32 error5 after informational inactive input, with Other desktop and screensaver
running. Tester continuation ends251 PASS/1 stop-related harness failure. All four
recordings/publication and successful guide views pass; interrupted/unconfirmed
view tails remain open. Settings/pins/owned cleanup, normal Excel closure and zero
delayed native events pass through2026-10-15T02:59:32.8303505Z; no matching test
process remains. No bypass or OLED setting change was attempted. Stop under the
user's actual error5 rule; inactive input alone remains permitted. Handoff183 and
the Tester receipt record exact scope. Catalog42/179, owner-07 GREEN60/static03,
D8-AGG-01 approval and incomplete4be-A status remain unchanged.

**Execution-policy clarification,2026-10-14 Pacific:** the user permits work to
continue while input is inactive or the screensaver runs, if it still functions.
Actual error5 and mouse lock require stopping without bypassing security; OLED
protection remains unchanged. The prior inactive-input stop was the agent's
conservative interpretation, not an explicit user instruction or proof of Windows
lock. The isolated continuation used unchanged owner-07 and stopped on actual error5.
This corrects the session policy record and changes no product control contract;
D13 RED does not apply. No new acceptance result is claimed by the clarification.

**Historical stop,2026-10-14 18:50:59 Pacific:** inactive input is observed
with Other desktop and screensaver running, zero error5/mouse-lock counts. This is
not proof of Windows lock or exact cause. Owner-07 GREEN60 and static ratchets stand;
Tester355 PASS/1 stop-related harness failure retains a passing164 owner prefix
but does not complete its recording/guide tail. Cleanup/preservation and delayed
native audit pass. The user has now resumed under the conditions above. No new catalog ID,
package promotion, D8-AGG-01 completion or4be-A acceptance is claimed. Handoff182
contains exact remaining actions; approval of D8-AGG-01 is unchanged.

**Latest scoped acceptance,2026-10-14 Pacific:** actual-form integrity/manual/
completion60/60 passes on owner-07 after45/14 RED, with clean preserved native
closure. Exact source sets/text/formulas, whole-set refusal, output availability/
overlap, saved metadata/provenance and retained unknown-output review are verified.
Static03 holds194 duplicate groups,9/45 dynamic calls and size caps. Tester
regression is incomplete; candidate07 broader boundary/path/restart, remaining
regressions and Aggregation recording/guidance remain open. No catalog increment,
new recording ID, package promotion or4be-A completion is claimed.

**Current checkpoint,2026-10-14 Pacific:** the213/2 broader owner-06 gate has clean
preserved closure; exact-instance follow-up resolves its two closed-workbook
assertions without product entry-binding changes. Integrity/completion RED45/14
adds multi-source exactness and confirms eight integrity/feedback gaps documented
in the code receipt. Candidate07 fixes them and preserves194 duplicate groups,
9/45 dynamic calls and size limits at the pre-integrity source checkpoint; final
static and runtime verification remain required. No catalog increment or recording
ID is added. Existing76/76 authority acceptance remains scoped to owner-06;
full owner, recording/guidance and4be-A acceptance remain open.

**Scoped authority acceptance,2026-10-14 Pacific:** actual Aggregation Ribbon/form
passes76/76 on unpromoted owner-06. Normal Admin and switched active workbook save
exact selected output through the captured original workbook. Stale sign-out/hint,
Reader, other-warehouse Admin and replacement sessions refuse before the writer;
sources and unrelated workbook are preserved. Five compiles, settings/pins/owned
cleanup, normal closure and zero delayed Excel errors pass. Broader phase/source/
feed/output/retry/path GREEN and recording/guidance remain open; catalog42/179 is
unchanged. Retry review requires a fresh capture and explicit confirmation; unknown
output retains bytes and evidence. Those retry behaviors are implemented in the
candidate and still require their focused GREEN. See the code Aggregation receipt.

**Current Aggregation state,2026-10-14 Pacific:** actual disposable XLAM restart
RED completes10 PASS/4 FAIL; manual-entry/incomplete-persistence RED completes
10 PASS/6 FAIL. Source preservation, five compiles, settings/pins, owned cleanup,
normal closure and zero delayed Excel events pass. The approved implementation
now captures the original workbook/live Core context, stages output with joint
checks and retains durable retry evidence. Candidate compile/control defects are
being corrected; this is source work in progress, with no accepted product behavior,
package promotion, catalog increment, recording ID or4be-A completion. Run identities
and evidence limits are in the code Aggregation receipt. Earlier pending statements
below are historical checkpoints. D8-AGG-01 remains approved.

**Resumed later2026-10-14 Pacific:** current native input/movement/restoration
checks pass and Windows reports an enabled nonsecure screensaver. The old guard
established inactive input, not a confirmed cause; OLED causality is unverified.
Protection settings are unchanged. Focused actual-handler write RED completes
36 PASS/36 FAIL without a harness exception, with five compiles, preserved
settings/package/tooling pins, normal closure and zero delayed native events through
21:51:27.4179880Z. Malformed/duplicate sources, unknown output-column loss and
destination overlaps now reach protecting assertions. Restart/reopened retry is
next before product implementation. D8-AGG-01 remains approved; catalog42/179 and
product controls are unchanged. The following stop checkpoint is historical.

**Session stop,2026-10-14 at14:32:12 Pacific:** the owned monitor reports one
desktop lock condition, zero error5/mouse-lock observations and stops. The macro
guard halts the focused write gate with19 PASS/11 FAIL including that stop;
this is partial evidence, not completed RED or changed control acceptance.
Completed104/46 remains the latest full Aggregation gate. Entered-path feedback
and same-form retry gaps have reached protecting assertions; post-save, pre-save,
source schema/duplicate, unknown-column and overlap probes are added, with later
cases and restarted retry still unverified. Package/tooling pins and settings are
preserved, Excel closes normally, and delayed native events are zero through
21:32:41.5673421Z. Goal is paused under the user's stop instruction;4be-A remains
incomplete and product VBA is unchanged. D8-AGG-01 remains approved. Handoff181
is the continuation pointer; no new approval, catalog entry or package promotion.

**Local Aggregation RED,2026-10-14 Pacific:** the unchanged product baseline
retains the preceding65/7 matrix and adds actual-handler drive/UNC path comparisons
for74 PASS/10 FAIL; expanded post-inspection, borrowed-output and write/retry
boundaries give88 PASS/35 FAIL without a harness exception. Normalized drive
dispatch fixes its SaveAs failure; original UNC dispatch persists but is
noncanonical. Source comparison/closure/pin evidence is scoped in the code receipt.
Remaining refusal and retry cases continue; no changed control behavior, new
recording ID, package promotion or4be-A acceptance is claimed. D8-AGG-01 is approved.
Broader refusal coverage subsequently gives104 PASS/46 FAIL, with no harness
exception and clean preserved closure. It adds saved revocation, dirty/unreadable
authority, read-only output and closed-original-workbook boundaries. A test-order
decoy preparation issue is explicitly recorded; the next run restores an independent
decoy and adds same-form retry/redaction checks. No pending run is claimed verified.

**D8-AGG-01 approved2026-10-14 Pacific:** Aggregate Global Snapshot must retain
the original workbook/live source session through its form, with headless Core
rechecking source ADMIN_MAINT before output mutation and after yields. The trusted
captured Config selects the output feed; stale contexts, changed output Config and
borrowed/read-only/conflicting output refuse. Source selection remains session-only
and advisory under D17. Fixed feedback/logging excludes entered values and paths;
the source UI retains required descriptors/rejection reasons. See v4.11 D8-AGG-01
for the complete contract. **Approved; no changed product behavior or
acceptance.** Packaged diagnostic65 PASS/7 FAIL proves workbook redirection and
stale-authority dispatch, while SaveAs1004 prevents callback output. A normalized
direct Core control succeeds; no unauthorized persisted output is claimed.
Code `plan022_slice4be_admin_aggregation_results.md` records evidence and limits.
Catalog42/179 is unchanged; no Aggregation recording ID or replay adapter is added.

**D8-AGG-01 tightening,approved2026-10-14 Pacific:** selected-source and
trusted saved-feed validation use the same authority boundaries: before work,
after inspection, immediately after each named reachable yield and before output
mutation. Source fingerprints must still match the candidate's inputs; changed
sources refuse the attempt, while changed trusted feed configuration requires
reopening. A complete result is staged under Core ownership before promotion.
Pre-promotion refusal preserves feed bytes; failed/indeterminate persistence retains
staging and durable internal retry evidence until verified resolution, with fixed
feedback and no unproved rollback/completion claim. Retry requires fresh context
and full revalidation. Protect these boundaries with expanded packaged/direct-Core
RED before implementation. The path-only baseline comparison must use the actual packaged
handler, canonical drive/UNC destinations and otherwise identical inputs; the one
direct Core success is supplemental, not causality or packaged-action proof.
See the complete v4.11 contract. The user approved all four tightenings and cleared
Handoff180's blocker; no control behavior, acceptance or new runtime test result is
claimed by this approval record. Do not request the same approval again.

**Version1.580 checkpoint — Tester recording and guide conclusions scoped-qualified.**

D18's discovered-control refinement specifies catalog42 with seven
`ADMIN_TESTER_` controls: OPEN, SETUP, DELETE, OPEN_WORKBOOK, BROWSE_HUB,
FIND_SHAREPOINT and CLOSE. Existing callback/form handlers supply fixed paired
observations without entered values, paths, credentials or destination identities.
Setup/Delete COMPLETED requires the corresponding Core owner's positive result;
only OPENED, COMPLETED, STAGED and CLOSED conclude their respective commands.
Typing/defaults/rendering remain excluded. See v4.11 **Tester recording** for exact
failure/cancellation, source binding, policy, redaction and D13 gates. Catalog42/179
has RED20/46 -> GREEN92 -> expanded GREEN299 on unpromoted tester-recording-01,
retaining164 owner checks. Candidate02 adds fresh299 recording/guide checks and ten
reviewed captures. Create381, Settings202, recording80, smoke86, chain32/live48/Create15,
cold compile/Operations startup and static limits pass, with preserved native closure.
Compiled comparison and fresh layout/recording checks qualify reuse of unchanged
owner evidence. See code `plan022_slice4be_admin_tester_recording_results.md` for
exact gates and visual limitations. Overall4be-A and early B0 remain open.
No new Training designation, replay adapter or owner permission is introduced.

**D8-TESTER-01 approved2026-10-13 Pacific:** Setup and Delete Generated use headless Core
commands bound to the live source Admin session, including a check after cleanup
confirmation. Setup creates/resumes only a verified disposable environment;
cleanup requires a generated-ownership receipt instead of a name heuristic,
preserve unknown files, refuse open/foreign artifacts and support reopened partial
cleanup under a fresh authorized session. Unmarked existing runtimes must refuse
automatic adoption. Fixed outcomes exclude entered values from activity/logs.
Receipt provenance explicitly binds the provisioning Core user/session generation;
reopened or different-Admin access needs fresh authorization through the recorded
source warehouse. Confirmation, folder/container resolution, prompts/popups,
event-pumping and asynchronous/external waits are yield points requiring rechecks.
Rename, seed, post-cleanup verification and receipt finalization are included.
Setup refuses externally open Config/containers and unmarked conflicting/already-published
destinations. Container-combination, nested and stale-path results receive the same
fixed-outcome/redaction treatment. No new dialog or combination action is introduced.
The approved owner is now implemented in a candidate: the form retains its captured
workbook/session; Core owns reservation, provisioning and cleanup. Feedback is fixed,
the default Find button fits, and both Close controls remain usable after success.
Expanded packaged RED33/30 became an initial scoped GREEN67 and then combined
GREEN164 after ownership, redaction, layout and saved-heading fixes. Candidate08
also preserves normalized headless return values and all five passing baseline
headless checks; one legacy offline-publication expectation fails unchanged on
both packages. Candidate08 passes focused164, Create381, Settings202, recording80,
smoke86, chain32/live48/Create15, five cold compiles/Operations cold start, two reviewed
layout captures and static ratchets, with preserved pins/settings and clean native closure.
See v4.11 D8-TESTER-01 and code
`plan022_slice4be_admin_tester_owner_results.md`. **Scoped qualification, not full
Release1 acceptance or package promotion.**
Catalog41/172 and the qualified Create checkpoint below remain unchanged.

**Version1.574 checkpoint — Create recording and guide conclusions scoped-qualified.**

D18 catalog41 specifies ten `ADMIN_CREATE_` observations: OPEN, SUBMIT,
RETRY_PUBLISH, PUBLISH_EXISTING, OPEN_WORKBOOK, BROWSE_HUB, FIND_SHAREPOINT,
PURPOSE, PUBLISH_OPTION and CLOSE. They cover the existing callback and form
handlers without entered values, paths or destination identities. Initialization,
programmatic changes, typing and window mechanics are excluded. Picker dialogs
remain operator-required for replay. Unpromoted create-recording-02 has catalog41/172,
preserving all162 prior definitions. Focused381 retains all110 owner checks;
four independent recordings save truthful Concluded/Incomplete/Failed results.
Purpose/layout36,13 reviewed captures, Settings202, recording80, smoke86,
chain32/live48/Create15 and compile/static/preservation gates pass with normal
native closure. Overall4be-A remains open. See code
`plan022_slice4be_admin_create_recording_results.md` for exact evidence and exclusions.
See v4.11 **Create Warehouse recording** for exact owner facts and outcome meanings.

**Create New Warehouse:** approved **D8-CREATE-01** is scoped-qualified on unpromoted
create-authority-03. Expanded RED63/23 and diagnostic-sink RED106/4 become focused
GREEN110; all45 original passes remain. Purpose/layout36, five reviewed captures,
recording80, smoke86, chain32/live48/Create15 and compile/static/preservation gates
pass with normal native closure. Core checks ADMIN_MAINT against the
captured live **source** session/warehouse/station before creation and each publish.
It rejects stale context, lost rights and identity hints. Bootstrap preserves the
source session; headless follow-up work binds its own generated runtime explicitly.

A reopened form exposes **Publish Existing Warehouse**, using the selected
runtime's saved identity under the new session. It never bootstraps or rewrites
local Config/Auth/inventory. Missing/invalid runtime refuses; ordinary Create still
rejects duplicates. Local creation and publication remain separate results.
Typed calls and fixed safe diagnostics preserve the approved redaction contract.
Controls1.572 was the approved contract checkpoint;1.573 recorded the owner
implementation and layout at catalog40/162. Version1.574 adds the qualified
recording coverage above. See code
`plan022_slice4be_admin_create_owner_results.md`.

D18 discovered-control refinement specifies catalog40 `ADMIN_WAREHOUSE_ROOT_ADD`
for **Add Warehouse Root**. Record REQUESTED, CANCELLED, the four confirmed or
unconfirmed persistence/successful or failed refresh combinations, or unexpected
FAILED. Only REMEMBERED_REFRESHED concludes CommandCompleted. Preserve the
qualified owner behavior and original workbook/discovery; apply recording policy,
per-user and captured-context gates, with no path payloads or replay capability.
Recording RED168/29, setup RED200/3, active-capture RED207/2 and guide-form RED279/1
lead to focused370 on unpromoted root-recording-04. Failed optional setup preserves
owner work and closes only its captured recording as Incomplete/TRACKING_UNAVAILABLE;
normal Viewer closure retains VIEWER_CLOSED. Four root outcome choices and separate
Concluded/Incomplete/Failed guide results pass, with11 reviewed captures.
Directory219, Settings202, recording80, smoke86, chain32/live48/Create15 and
compile/static/preservation gates pass.4be-A remains incomplete; Create New
Warehouse's subsequent owner and recording qualification is recorded above. See code
`plan022_slice4be_admin_root_recording_results.md`.

Approved D18-ROOT-01 (2026-10-13): **Add Warehouse Root** must confirm local preference
persistence before claiming remembered; otherwise combine an explicit warning
with the existing directory-refresh result. Blank cancellation, root ordering,
permissions and authority stay unchanged. Actual-callback RED53/1 proves the
current false success after a refused write; five compiles, all30 prior checks,
preservation and clean native closure pass. Expanded RED96/15 -> GREEN120 qualifies
the owner correction on root-feedback-01: native warnings, directory149, smoke86,
chain32/live48/Create15, compiles/static limits and clean preserved closure pass.
Catalog39/161 is unchanged at that owner checkpoint; recording is qualified above.
See code `plan022_slice4be_admin_root_write_results.md`.

D18 discovered-control refinement specifies `ADMIN_DIRECTORY_OPEN` for the
existing **View Warehouses** button: REQUESTED, owner-confirmed OPENED or FAILED,
Unknown effects and no source references. Only OPENED supports CommandCompleted.
Preserve original workbook/read scope, optional root prompt, custom columns and
existing feedback. Focused RED79/9 qualifies the missing observations. Unpromoted
directory-recording-01 has catalog39/161, focused101, boundary149 and independent
guide219, five cold compiles, static limits and seven reviewed captures. Settings202
and smoke86 retain prior checks, as do chain32/live-role48/Create15 and Console188
with six reviewed captures. Preservation and clean native audits pass. This is
scoped control acceptance;4be-A remains incomplete. Directory/guide219 is also
fresh on the qualified root-recording-04 candidate above.
See code
`plan022_slice4be_admin_directory_recording_results.md`.

D18-LOCAL-01 focused RED210/24 becomes GREEN285 on local-recording-02. All234
focused and195 compatible historical checks remain, with48 added policy/context/
storage checks. Three reviewed saved-guide captures preserve incomplete provenance
and exact Submitted references. Three Core eligibility predicates plus scoped
headless completion authorization/context revalidation change; no new ControlId,
caption, schema or business/replay permission. NAS/native360, Settings202,
per-user104, smoke86 and chain32/live-role48/Create15 pass on the same unpromoted
candidate, with five cold compiles, static checks, preservation and clean native audits.
See code `plan022_slice4be_local_recording_results.md` for exact scope and exclusions.
The receipt preserves the intermediate completion/capture failures. Recording-
policy editing retains its separate NAS gate; local enforcement is covered.

View Warehouses preservation31 is requalified on that candidate, with five
compiles, preserved settings/packages, clean native closure and a reviewed local-
column capture. Recording/native Ribbon coverage remains open; see code
`plan022_slice4be_admin_directory_columns_results.md`.

Create Guide RED118.234s becomes GREEN4.186s on unpromoted policy-projection-02;
all203 checks pass within the unchanged five-second fixture target. D18's ReadEditor
projection supplies one complete guarded synchronous refresh; later selection,
editing, expectation and save actions still revalidate. OpenDraft owns entry
authorization. No caption, layout, ControlId or persisted format changes.
Settings202 and GuideDraft76 retain prior checks. Four-size geometry passes;
four reviewed captures show the required content, while the larger image has a
taskbar overlay. Fresh Seed283 retains the exact prior order, three recordings,
four independent conclusions and eight unobscured reviewed captures. Chain32,
live-role48 and Create Warehouse15 retain prior checks with clean delayed closure.
Per-user104 and smoke86 retain prior checks, preservation and clean delayed closure.
This bounded responsiveness increment is qualified. Exact scoped
evidence: code `plan022_slice4be_seed_guide_timing_results.md`.

User approval,2026-10-12 Pacific: D18-LOCAL-01 permits recording/library use in
the captured signed-in warehouse's own existing RuntimeRoot, local or UNC,
including a valid local fallback context. Preserve permissions, recording policy,
integrity and session binding; never redirect failed NAS storage to another local
root. Business/replay eligibility remains unchanged. The focused implementation
and broader regression status are recorded above; no new control or catalog entry.

Earlier Create Guide profiling retained181 prior checks:202PASS/1FAIL at118.234s
against a five-second engineering fixture budget. Sixteen policy projections
consume104.982s. The qualified responsiveness correction above supersedes this RED; see the
code `plan022_slice4be_seed_guide_timing_results.md` receipt.

Three Seed recordings and exact publication now support four independent guide
evaluations. CommandCompleted makes no Domain claim; an immutable SourceEventsApplied
version verifies the exact published terminal event, lines and System_Key. Missing
observations remain Incomplete even when business success is published. GREEN283
retains 181 prior checks. Eight reviewed captures show readable multiline guidance,
provenance and saved conclusions; compile/static/preservation/native gates pass.
No product, wording or catalog change. About 49-minute suites and a 149-second
dispatch gap leave responsiveness open; focused profiling is recorded above. See the code
Seed guide receipt. Native notices/chooser and remaining Demo/context controls stay open.

Seed boundary GREEN181 retains114 earlier checks. Four real attempt/outcome Open
failures preserve one successful owner call and one fixed notice. Entry/completion
sign-out on no-op Seed avoids stale terminal records; reentrant recording is quiet.
Three fresh read-only entity/receipt checks preserve saved bytes. Five instrumented
compiles, unchanged static metrics/caps, preservation and native audit pass. No
product, wording or catalog change. See the code Seed boundaries receipt; ordinary
native notices, remaining Demo controls and broader context cases remain open.
Continuous recording/publication/independent guides are qualified above.

Three actual Users Save/Deactivate/Delete sequences now prove exact publication
and independently evaluated three-step SAVED guides. Nine fresh Auth results retain
one save per command; a lost final observation leaves honest incomplete evidence.
The guide never supplies missing success. Six reviewed captures show multiline
instructions, provenance and saved successful/incomplete conclusions across How-To,
Diagnostic and Compare. Five instrumented compiles, unchanged static metrics/caps,
preservation and native audit pass. Packages match the qualified493/chain candidate;
no product, wording or catalog change. See the code Users guide receipt. Native
Users warnings/confirmation, existing clipping and other controls remain open.

Context-entry RED254/3 isolates a missing fixed tracking notice for all three Users
writes when sign-out occurs during optional observation. The nine context changes
already preserve write refusal, authorities and attribution. Recheck live context
after observation; wording and permissions remain as specified. GREEN493 retains
all420 prior and257 RED checks. Nine context changes, six storage failures and four
reviewed captures pass. Existing clipping and ordinary native warning presentation
remain open. Fresh chain32/live-role48/Create15, unchanged static metrics/caps,
preservation and native audits pass; see the code Users context receipt.

Users Create/Update, Deactivate and Delete each retain one persisted write and one
fixed tracking notice when the attempt or outcome activity-file Open fails.
GREEN420 retains353 checks, adds six real failures, fresh saved-state reads and
honest partial evidence; fixtures/pins/settings and earlier activity are preserved.
No product or wording change. Native notice presentation, context/continuous
recording and independent guide proof remain open. See the code Users storage receipt.

The shared Expected conclusion editor must offer SAVED for all three Users writes
and APPLIED for Seed, retaining other registered choices and excluding unrelated
outcomes. Actual selection-handler RED35/4 -> GREEN43 retains the39 RED checks
and selects all four outcomes. Reviewed Saved/Applied editor captures are readable.
This follows v4.11 D18; selecting an expectation does not supply proof or change
source-application rules. See the code expected-outcome choices receipt for package,
static and regression qualification; independent Users/Seed guide proof remains open.

Under v4.11 D18, catalog38/160 adds ADMIN_USER_SAVE (Create / Update),
ADMIN_USER_DEACTIVATE (Deactivate), ADMIN_USER_DELETE (Delete), all Admin > Users &
Roles Commands owned by ADMIN_USERS_ROLES with ADMIN_MAINT authority. Actual form
handlers record REQUESTED and owner outcome; only confirmed SAVED concludes the
command. REJECTED/DENIED/FAILED and declined-confirmation CANCELLED do not. No
account/credential payload or source-event reference. D8-USERS-01 and its259 GREEN
checks are retained. Recording RED33/37 -> GREEN353 passes saved/refused/failed/
cancelled outcomes, privacy, catalog compatibility and quiet global/action/user
suppression. Five cold/instrumented compiles, four reviewed captures and restoration/
native audits pass. Smoke86, Settings202, Seed114, Console118 and chain32/live-role48/
Create15 retain prior checks, with unassisted closure and clean delayed audits.
Context/storage/continuous recording, publication, independent guides and native
acceptance remain open. The expected-conclusion SAVED choice is covered above. Existing
Users form clipping remains open. See the code Users recording receipt.
The optional notice is "Tracking unavailable: the Users & Roles action could not
be fully recorded." Unexpected Admin wrapper errors say "Users & Roles could not
finish. Inspect the current Auth state before retrying." Neither claims rollback.

`ADMIN_DEMO_SEED` is implemented for catalog37/157 under v4.11 D18 semantic inheritance;
recording RED37/6 -> focused GREEN114 retains the70 lifecycle checks. Existing Seed Demo Inventory runs built-in or
selected uploaded inventory through its ordinary callback. Owner evidence maps to
APPLIED, UNCHANGED, PENDING, REJECTED or FAILED; only APPLIED/UNCHANGED conclude the
command, and source application remains exact published Domain evidence. No CSV
contents/paths, names, inventory values or entered user text enter observations.
Other Demo Inventory controls, native form paths and complete recording/guide
coverage remain open. All prior156 definitions remain unchanged; action/user
suppression and pending-observation preservation pass. Fresh Console118,
Settings202, smoke86 and chain32/live-role48/Create15 pass, with compile/static,
preservation and clean delayed closure. See the code Seed recording receipt;
this automated checkpoint does not close comprehensive Seed or4be-A acceptance.

Seed Demo Inventory and Delete Demo Inventory: packaged RED27/2 proves false
success when a one-event batch applies an earlier command instead. Under the
v4.11 D14/D18 refinement, applied-success feedback requires the exact saved Domain
receipt. Otherwise show "Demo inventory event was queued; application was not
confirmed." or "Delete event was queued; application was not confirmed." followed
by the existing processor report. Keep the queued event, processing limits and
no-op successes. No new control, tracking ID or recording acceptance.
Focused GREEN35 now retains29 original checks plus six receipt protections on
unpromoted seed-outcome-02; five cold compiles and smoke86 pass. The expanded
native-feedback gate passes43, retaining35 and proving both complete result dialogs
with reviewed captures and in-process font measurements. Selection/confirmation
still use the automation seam; whole-form native interaction is not accepted.
Ordinary full chain32/live-role48/Create Warehouse15 pass with unassisted closure,
restoration and zero delayed Excel failures. Expanded gate70 retains35 and adds
uploaded-data-set/idempotency/cancellation and receipt-schema/ownership protections.
The completion correction is qualified; comprehensive Seed recording and guides
remain open. Core captures
the receipt at persistence before publication can dirty authority; the post-batch
candidate01 approach was rejected. Exact scope: code Seed outcome receipt.

Users & Roles Create/Update, Deactivate and Delete: diagnostic139 retains111
baseline checks but shows all three writes persisting after sign-out, a Reader
switch and a warehouse switch. This is a confirmed write-boundary gap, not
recording or authorization acceptance. D8-USERS-01, approved by the user2026-10-12, requires captured
live Admin authority through headless Core commands, exact trusted Auth target,
and protection of unrelated edits; it replaces the form-owned write/schema-ensure
path under D13. Packaged authority RED139/9 retains all139 prior checks and proves
the nine denied writes still persist. Core-command/form-delegation GREEN148 now
denies those nine writes, retains all139 prior checks and preserves three authorized
commands. Expanded direct Core GREEN250 and visible/data GREEN259 retain all
earlier checks: ownership, stale grants, confirmation-time sign-out, cancelled
saves, custom columns/dates and fresh saved new-user scope pass. Four captures
show the complete refusal with blank credential controls; existing path/account-copy
clipping and ordinary modal launch remain open. Five compiles, smoke86,
chain32/live-role48/Create15, preservation and delayed native audits pass; chain
closure is unassisted. This qualifies the command correction, not Users recording
or comprehensive form acceptance.
New refusals use the existing status
label, including "The invSys session or warehouse changed. Reopen Users & Roles."
and "Users & Roles could not persist the command. Inspect the current Auth state before retrying."
Existing captions, read/provisioning behavior
and separate processor authorization remain. No new ControlId.
D16-VBA-LOAD-01 remains proposed/unapproved. D18-LOCAL-01 is approved above;
implementation and acceptance remain pending.

Event Detail's existing multiline value Labels now retain two points of height
after text measurement, preventing final-glyph clipping observed at96DPI. No new
control, recording ID, editable field or contract. Packaged RED89/1 -> GREEN90
retains88 prior checks;14 principal captures and the restored diagnostic prove
complete text and preservation. Unpromoted glyph-01 also passes Viewer98/three
captures, smoke86, five cold compiles, static limits and delayed native audits.
Only Operations/frmEventDetail changes against directory-01;329 other compiled
components remain identical. The code glyph receipt records scope and exact runs.
Full-chain qualification and broader4be-A acceptance remain open.

Proposed D16-VBA-LOAD-01 requires explicit StationSetup consent for an account-wide
Excel source-loading prerequisite, established with Office closed and checked by
the updater. Refusal preserves the current installation; failed setup restores
only its own option change. No implemented control, catalog ID or acceptance is
claimed. Temporary source loading passes live48 and chain32/live48/Create15;
ordinary frozen-predecessor loading still crashes. Approval, protecting station
handler RED/GREEN and all normal qualification gates remain required.

View Warehouses (`btnAdminWarehouses`, Admin, ADMIN_MAINT): packaged directory
refresh on console-03 loses unknown-column text and a local tail value (initial
19/2 RED, expanded26/4). D14 requires managed-field-only refresh with existing
local cells/formulas/header positions preserved. Discovery order and existing
no-results wording remain; retaining local cells is not warehouse identity or
annotation association. Unpromoted directory-01 passes31 focused checks,
Console118, smoke86, five compiles and static limits. One reviewed generated
capture shows retained local cells. Native chain failures prevent acceptance;
tracing localizes one to the live-role processor call after projection deletion.
The narrower trace matcher is corrected with11 focused/74 existing tooling checks.
Traced and read-only inspection controls each pass35; the uninstrumented control
still crashes. This is diagnostic evidence, not a native repair.
Clean chain qualification and recording remain pending; no native repair claimed.

Verified eligible NAS D18 coverage: catalog36 `ADMIN_CONSOLE_OPEN`, Admin
Console / Admin, Navigation, ADMIN_MAINT. Actual callback REQUESTED then OPENED
only after the existing owner presents its console; otherwise FAILED. All effects
Unknown, references empty; only OPENED supports CommandCompleted. Preserve the
original workbook/read scope, existing result/permission rules and custom columns.
Fixed activity text excludes console values/paths. Packaged Ribbon RED/GREEN,
policy/session/storage boundaries and independent guide/visible proof apply.
This console evidence does not implement D18-LOCAL-01 or complete4be-A acceptance.
Focused55/9 RED leads to69/69 GREEN on unpromoted console-02, including the
correction for optional recording displacing the console's selected surface.
The original64 checks remain; reader/signed-out denial still prevents owner
execution. Console-03 retains118/118 and reuses guide188/six reviewed captures
from02 with324 identical compiled components and fresh recording/boundary proof.
Fresh Verify130, Reconcile258, Settings202, smoke86 and chain32/live-role48/Create15,
compiles, preservation and clean delayed native audits pass. Prior Verify202 and
Reconcile360 guide proofs remain reused baselines, not full03 reruns. Static03
holds28 caps, dynamic9/45 and194 duplicates after shared observation/catalog
consolidation, without a new exception. The code Console receipt records scope.

Accepted eligible NAS recording/guide coverage, within D18 semantic inheritance: catalog35
`ADMIN_VERIFY_ADDINS` observes the existing Verify Add-ins Published callback.
REQUESTED -> VERIFIED means five required files exist and are nonempty; a failed
owner result/error is FAILED. Unknown data effect preserves the callback's local
surface-preparation semantics. Empty references, no paths/raw diagnostics, and
only VERIFIED establishes CommandCompleted; no SourceEventsApplied claim.
Existing callback wording, D16 behavior, permissions and captured workbook/folder remain
binding. Packaged recording RED/GREEN and context-boundary130/130 are verified;
complete recording/guide proof is202/202 with six reviewed captures on verify-03.
The same candidate retains Reconcile360, Settings202, smoke86 and
chain32/live-role48/Create15. Compiles, static06 limits, preservation and delayed
native audits pass. Result-dialog wording is unchanged; focused tests intercept
that presentation, while guide captures exercise the actual views. Candidate03
remains unpromoted; local eligibility and other Admin coverage keep4be-A open.
The shared Expected conclusion picker must offer this control's VERIFIED outcome;
its omission has focused22/1 RED and23/23 GREEN through the actual form.

Local diagnostic199/199 retains172 identity/authority checks. With policy enabled,
actual Reconcile queues once in a genuinely resolved local runtime and in the
valid signed-in fallback fixture, but records nothing and shows no tracking
warning: shared context/activity/journal gates require NAS eligibility. This is
not an accepted recording exclusion. Approved D18-LOCAL-01 in v4.11 permits
recording/library use in the captured valid signed-in runtime, local or UNC,
including valid local fallback; no NAS-to-local redirection or business/replay
permission change. Shared implementation and packaged RED/GREEN remain required. Existing
360-check Reconcile recording/guide acceptance remains intact.

Under v4.11 D18: `ADMIN_RECONCILE_OPEN` observes actual form presentation;
`ADMIN_RECONCILE_INSPECT` observes Inspect and its existing narrative confirmation
through rejection/cancellation/no-correction/queue result; `ADMIN_RECONCILE_CANCEL`
observes Cancel/Escape/window-close. Native narrative responses remain within the
Inspect command. No entered values enter activity. Open/OPENED proves presentation;
Inspect/CONFIRMED proves queuing. Later Domain application is separate.
Unpromoted recording-06 passes248
checks, retaining203 prior checks and151 definitions. Global/action/user suppression,
exact references and business-context capture before optional logging pass.
The unchanged candidate now passes258/258, retaining all248 checks. Actual store
write failures preserve one command execution, one exact tracking warning,
honest missing completion records and inventory. The330/330 gate retains258
and proves independent native recordings, exact publication, two-step versioned
guide authoring and saved Concluded/Incomplete command conclusions. How-To,
Diagnostic and Compare retain the same evidence; six reviewed captures show
multiline instructions, provenance and conclusions. Source journals, activity,
publication and inventory are preserved. No product behavior changed in this
extension. The subsequent360/360 retains330: actual Edit guide/Expected conclusion
controls append version2 requiring SourceEventsApplied. Independent evaluation
saves Awaiting before exact owning application and Concluded after publication,
with exact System_Key/source-line hash and duplicate protection. Original
Submitted observations and the earlier saved result remain immutable. Two further
reviewed captures show readable saved-result/source status; layouts and evidence
preservation pass. This adds no Reconcile replay adapter or product contract.
Local-target recording eligibility remains unresolved; no business permission or
recording exclusion changes are accepted here.

The unchanged `validation-admin-reconcile-selection-02` now passes203/203,
retaining all191 prior checks in order. Native window-close and confirmation
Cancel queue nothing; typed narrative/Submit queues exactly one correction for
the selected event/key. Full identities and quantity preview fit the confirmation;
blank and typed foreground captures were reviewed. Inventory bytes, quantities,
custom values and saved state remain unchanged by queuing. Five instrumented
compiles, preserved normal closure and delayed native audit pass. This adds native
acceptance coverage without changing controls, wording or the recording contract.

`frmShipmentReconcileSelection` implements the approved presentation requirement:
`txtHistory` is locked, wrapped and vertically scrollable, retaining full EventID/
System_Key for all20 offered entries. `txtSelection` retains numbered choice;
`btnInspect` returns the choice to existing callback validation, and `btnCancel`,
Escape or window-close cancels. History expands with the resizable form; actions
stay reachable. Native scroll to entry20, Tab/20/Enter Inspect, Escape cancellation
and minimum/grow/maximize/restore geometry and six reviewed captures pass in
`validation-admin-reconcile-selection-02`:191/191 with all181 prior checks retained.
Default720x480; minimum540x360. Native confirmation and window-close coverage is
accepted above. Five cold/instrumented compiles and86 smoke pass; static caps/dynamic counts
hold with a reviewed one-line anchor event-adapter duplicate exception. No
quantity, authentication, confirmation or recording contract changes are implied.
The same candidate retains32 full-chain/48 live-role/15 Create Warehouse checks,
normal preserved closure and a clean delayed native audit.

Earlier authentication candidate `validation-admin-reconcile-access-02` passes all172 ordered
identity/authority checks after160/12 RED. Core rejects stale or changed live
sessions and unauthorized users, while a signed-in Admin can still submit against
a permitted local target. Headless authorization is unchanged. Native timestamps
now render as `yyyy-mm-dd hh:mm:ss`; actual capture/Cancel and preservation pass.
Combined gate179/2 fails only long-history truncation/clipping. Five cold and
instrumented compiles and normal preserved closure pass. Full4be-A is incomplete.
The same candidate retains86 smoke,32 full-chain,48 live-role and15 Create Warehouse
checks; static caps/dynamic/duplicate counts and delayed native audits pass.

Historical Shipment Reconcile selection RED:20 owner-applied SHIP
entries produce a1023-character InputBox prompt that stops before choice20 and
clips text. Preserve full exact keys and every offered choice. Historical native
RED134/5 also exposed the now-corrected dates and stale-identity authentication.
The retained authority checks cover read-only leases, missing/invalid inventory,
borrowed edits, cancellation, fractional selection and role denial. No new tracking
ID. Exact receipts: code `plan022_slice4be_admin_reconcile_results.md`.

Approved D8-RECON-01 refusal wording: "Current invSys user is not signed in."
or "The invSys session or warehouse changed. Reopen Shipment Reconcile."
The captured context is checked in Core before submission; existing ADMIN_MAINT
denial wording and permitted local warehouse access remain. The packaged
mid-dialog mutation and local-target cases now pass under approved D8-RECON-01.

`btnAdminShipmentReconcile` / `OpenShipmentReconcileTool` now selects an exact
event/System_Key, shows the key in selection and narrative confirmation, previews
the negative entity-only delta, and distinguishes queued correction from applied
inventory. No higher current quantity means no queue. Missing/invalid identity
fails closed; stale quantity says "Inventory quantity changed. Inspect the shipment
again before queuing a correction." Selection requires a whole number; an empty
narrative cancels. Missing target says "Select a warehouse before opening Shipment
Reconcile." Unavailable history says "No valid server shipment deduction entries
are available in the selected warehouse." Invalid association says "The selected
shipment and exact inventory entity could not be validated."

Candidate `validation-admin-reconcile-01` passes all 55 focused checks after
31/24 RED, including actual queued Domain application, current attributes,
custom values after sorting/rebuild and invalid Domain refusals. Five cold and
five instrumented compiles plus all 86 packaged smoke checks pass with normal
preserved shutdown and delayed native audits. Static caps hold without dynamic
or duplicate growth. This supersedes the historical no-fix status below. Native
dialog readability/input, authority edge cases, roles and full processor remain
unproved. No new tracking ID or 4be-A acceptance is claimed. Exact receipt:
code `plan022_slice4be_admin_reconcile_results.md`.
The same candidate also retains32 full-chain/48 live-role/15 Create Warehouse
checks, normal closure, preservation and a clean delayed native audit. Source
harness dependency repair does not change the control contract or close the
remaining native/role/authority/recording gates.

Historical Shipment Reconcile expanded RED31/24 retains all18 prior checks. The actual
callback selects older and multi-entity/multiline shipments; failures cover
entity-only quantity, exact identity in payload/prompts, current attributes and
nonmutating inspection. Actual queued application fails exact quantity/custom
value preservation. Domain accepts wrong-entity/non-SHIP references and positive
corrections; missing narrative and duplicate handling pass. Five compiles,
preservation and clean delayed closure pass. Distinct key-bound canaries/sorted
rows retain the result; static caps/metrics, three schemas and473 scripts pass.
No runtime correction, new tracking
ID, native-dialog or full acceptance claim. Approved D14-RECON-01 governs the
next correction; code `plan022_slice4be_admin_reconcile_results.md` has receipts.

`frmCreateDeleteUser` Refresh/user selection now opens closed Auth read-only and
validates without schema maintenance under approved D8-A. Missing/invalid Auth
fails closed; borrowed edits and unknown columns remain untouched. Invalid schema
shows “Auth workbook has missing required tables or columns.” Explicit Save,
Deactivate and Delete retain their write path. Packaged RED103/8 -> GREEN111/111
retains all82 prior Auth checks. Five cold/instrumented compiles, Operations cold
start, preservation and delayed shutdown pass; static caps/metrics hold. Visible
GREEN retains111; healthy/invalid Auth and Settings Save captures are reviewed.
The new refusal is readable; existing long-path/account-copy clipping remains
open. No new recording ID or write-authorization exception is
introduced. Exact scope: code `plan022_slice4be_admin_auth_read_results.md`.

`btnAdminShipmentReconcile` / `OpenShipmentReconcileTool`: packaged callback RED
15 pass/3 fail on unchanged candidate02: missing selected System_Key, legacy Row
payload and canonical inventory dirtied. The generated fixture, exact single-event
delta, quantities, file bytes and custom column are preserved; five compiles and
normal delayed closure pass. No native-dialog or Domain-application claim.
v4.11 **D14-RECON-01 was approved by the user on2026-10-12**: selected EventID/exact key,
entity-only after-event balance, explicit negative correction with narrative,
current attributes preserved and nonmutating inspection. No new tracking ID or
completed implementation is claimed here. Code `plan022_slice4be_admin_reconcile_results.md`
records the test and pending gates. 4be-A remains incomplete.

Source/package audit2026-10-12 verifies14 Actions buttons in the current Admin
Ribbon, with Settings retaining its scoped evidence below and13 other entry paths
mapped to existing owners. Three shared Session/target entries remain separately
accounted for. No new ControlId, exclusion, outcome or behavior is approved by this
audit. `plan022_slice4be_admin_remaining_coverage.md` in the code repository records
the map, the reachable Shipment Reconcile ROW/SKU conflict with D14, and the Users
and Roles Refresh path into Auth schema maintenance. Reconcile now has the focused
RED above; Auth has the subsequent scoped read proof recorded at the top.
Keep the complete4be-A scope open.

On unchanged candidate02, continuous modal Settings recording/guide proof passes125:
public Open, five native tab selections and Close produce independent seven-action
source/observed runs. Sign-out after Open leaves one action and incomplete evidence.
Actual publication and packaged author/evaluator controls prove exact guide/journal/
publication binding, seven observed matches versus one match/six missing, reader-role
limits and all three views. Six captures show readable multiline guidance, provenance
and saved conclusions, with scrolling to the successful tail. Five compiles, all43
shared checks, preservation and clean delayed closure pass;13 native clicks verify
exact targets/restoration and input-desktop matches. Static caps/prior metrics hold;
three schemas and469 scripts validate. No runtime or architectural contract changed.
Broader coverage/layout/human acceptance remains open. Exact receipts: code
`plan022_slice4be_admin_entry_results.md`.

Shared-helper regressions retain Close guide123 and native tabs177 in exact prior
order on candidate02, with five compiles each, preservation and clean delayed closure.
The extracted native helper is unchanged and verifies all60 input operations.

Launcher98 retains all76 earlier checks and adds signed-out entry, controlled
configuration refusal and caught form-opening failure. Actual owner notices appear
without Settings presentation; exact REJECTED/FAILED pairs cannot conclude and
signed-out entry creates no optional activity. Faults affect unsaved disposable
collaborators only. Five compiles, preservation and clean delayed closure pass;
the runtime contract and candidate are unchanged. Fresh maintenance evidence holds
all28 caps and prior metrics; three schemas and468 scripts validate. Recording125
above supplies the subsequent capture/publication/independent-guide proof. Exact receipts: code
`plan022_slice4be_admin_entry_results.md`.

On unchanged `validation-admin-entry-02`, the expanded native tab gate passes177,
retaining43 prior checks. Policies, context/permission loss, repeated activation,
older policy and storage notices pass with preserved authority and clean closure.
All60 mouse moves/restorations and input-desktop matches are verified; no cursor
mismatch/error5 recurs. Four captures are reviewed, including readable storage notice;
General long values remain clipped. Public launcher24 retains prior order. Earlier
cursor failures remain unexplained; no runtime/contract change or family closure.
Static ratchets hold and466 scripts parse. Exact receipts: code
`plan022_slice4be_admin_entry_results.md`. Family and4be-A acceptance remain open.

Extended launcher76 retains24 prior checks and passes recording exclusions,
older-policy/storage notices and same-session permission denial. The public callback
shows Settings only when eligible, preserves authority and records exact OPENED or
DENIED facts; five compiles and clean delayed closure pass. Launcher98 above closes
the remaining entry refusal/failure cases; recording125 supplies the subsequent guides.
Fresh maintenance evidence retains all28 caps and prior dynamic/duplicate counts;
three schemas and467 scripts validate.

D18's catalog33 refinement names `ADMIN_SETTINGS_OPEN` and
`ADMIN_SETTINGS_PAGE_GENERAL`, `ADMIN_SETTINGS_PAGE_EVENT_TRACKING`,
`ADMIN_SETTINGS_PAGE_TRACKING`, `ADMIN_SETTINGS_PAGE_EVENT_DETAIL`,
`ADMIN_SETTINGS_PAGE_ACTION_PATHS`. The public launcher and existing five tabs
retain their UI/permission behavior; navigation defaults off outside eligible capture.
Only actual visible opening/selection can supply OPENED/SELECTED, without a save or
Domain-application claim. Initialization/programmatic navigation is excluded.
Unpromoted `validation-admin-entry-02` implements catalog33/151: public-launcher
RED17/7 -> GREEN24 and native five-tab RED33/10 -> GREEN43. Five cold/instrumented
compiles, preservation and clean delayed closure pass. Three default-size captures
show intact General, Event Detail and Action Paths with readable tabs. All28 size
caps hold; dynamic9/45 and192 duplicate candidates are unchanged;465 scripts parse.
Public-launcher negative cases, active capture, publication, independent guides, broader
layout and human acceptance remain open. Exact receipts: code
`plan022_slice4be_admin_entry_results.md`. This is agent evidence, not family closure.
The existing Close regression retains70 in exact prior order, with five compiles,
preservation and clean delayed closure. Its historical-policy fixture was corrected
for the expanded catalog; no Close runtime behavior changed.
Packaged smoke retains86 in exact prior order, with both unassisted exits,
preservation and a clean delayed audit. Broader chain acceptance remains open.
Settings202 retains exact prior order, including preference restart and Operations
Settings binding/layout; five compiles and clean preserved closure pass.
See Architecture v4.11 "Admin Settings entry/navigation refinement" and Plan022.

On unchanged `validation-run-scale-success-02`, independent worksheet Scale guide
proof passes197. Exact separate source/observed recordings, publication and Event Detail,
authorized guide authoring and reader evaluation distinguish two successful matches
from an interrupted run with one match/one missing step. All three views preserve
the evidence without claiming Domain application. Six captures were individually
reviewed; multiline guidance, provenance and saved conclusions are readable, with
scrolling exposing the successful comparison's tail. Five compiles, all48 shared
checks, preservation and normal delayed closure pass. Static metrics/all28 size caps
are unchanged;462 scripts parse. This is existing-contract agent evidence, not human
or comprehensive4be-A acceptance. Exact receipts: Production Run local results.
The shared-helper Close regression retains123 in exact prior order on this candidate,
with five compiles, preservation and clean delayed closure; no runtime changed.

Prior unpromoted `validation-run-scale-success-02` enforces existing D14 through
the packaged Apply Scale handler: RED66/3 to GREEN69, extended GREEN86 for repeated
reload with inserted custom columns. Chooser/palette values and formulas, output
formulas and exact input identity survive; repeated scaling does not compound.
Five cold/instrumented compiles, static ratchets and enabled218/missing64/refusal162
pass with preservation and clean delayed closure. The ordinary chain fails at Shipping
Sent with COM0x800706BE/ntdll c0000028 (chain5/1, live40/1, warehouse15/15); recovery
closure was assisted and full-chain acceptance is blocked. Independent smoke86 and
six-page layout pass with clean closure and reviewed capture evidence. Both success
captures are reviewed; long recipe descriptions still clip. Current receipts are in the Production
Run local results. General rebuild coverage and
human/comprehensive4be-A acceptance remain open. This changes no approved wording
or workflow contract; earlier evidence below retains its candidate scope.
Later observation attached at Shipping Sent retains31 executed chain/live48/warehouse15
checks with clean shutdown but skips static; the fault does not reproduce. This
diagnostic does not close the native blocker or change acceptance status.

Unpromoted `validation-admin-close-02` implements Architecture D18 catalog32:
btnClose/native window close record ADMIN_SETTINGS_CLOSE only for deliberate
dismissal. Actual-handler RED34/19 to GREEN53 preserves discard/reopen, internal
cleanup exclusion, stale/signed-out dismissal and disabled tracking; same-session
permission loss still permits Close. Five cold/instrumented compiles, static
ratchets, Production Close232, clean preserved closure and two reviewed intact
forms pass; final02 chain32/live48/warehouse15 passes without a delayed native
fault, and final02 smoke86 passes. Earlier intermittent native failures remain
unresolved. Initial01 Settings202 retains its scope. Extended GREEN70 covers user-off,
older-policy and storage notices. Independent guide proof now passes123 on unchanged
`validation-run-scale-stop-01`: two observed Close matches conclude, while an
interrupted run retains one match/one missing step and stays Incomplete. All three
views, exact provenance, six reviewed captures, five instrumented compiles,
preservation and clean delayed closure pass. Fresh static metrics are unchanged.
Human and broader gates remain open; no full control/4be-A acceptance.
Exact receipts: `plan022_slice4be_admin_close_results.md` in code. Open/page
navigation remain separate coverage; Scale proof below retains its candidate scope.

Approved RUN-SCALE-02 in Architecture v4.11 (user approval 2026-10-11): when worksheet loading returns False,
Apply Scale must stop before further scaling/output preparation/refresh and say
"Recipe could not be loaded. Scale was not applied." FAILED remains; owner effects
are not rolled back. Unpromoted `validation-run-scale-stop-01` implements the
decision: actual-handler RED61/3 to GREEN64 and RED159/3 to GREEN162, with unchanged
prior quantities/key/custom values and no subsequent scale/preparation/refresh.
Both failure captures show the full approved message. Five cold/instrumented
compiles, static ratchets and clean preserved closure pass. Enabled-Designs218
and full-chain32/live48/warehouse15, smoke86 and six-page layout pass with zero delayed faults; earlier native
failures remain unresolved. Human/comprehensive acceptance stays open.

Preceding unpromoted `validation-run-scale-empty-recipe-01` protects custom columns,
values and formulas when the selected worksheet recipe remains unavailable after
refresh. Actual-handler RED54/7 to GREEN61 records FAILED and stops staging rebuild.
Five cold/instrumented compiles, retained disabled160/smoke86, clean preserved
closure and unchanged static ratchets pass. The reviewed image shows the existing
misleading loaded status and subsequent scaling in that older candidate; the
approved RUN-SCALE-02 correction and its scoped evidence are above.
Successful worksheet reload, general D14 rebuild preservation, independent guidance
and native chain acceptance remain open. Exact receipts: Production Run local
results in code. No comprehensive Scale or4be-A acceptance.

Earlier unpromoted `validation-run-scale-disabled-01` adds D18 recording for
Designs-disabled Scale: RED111/49 to GREEN160 across seven refusal/failure cases.
A caught owner exception records FAILED while retaining existing partial effects
and messages; no rollback or completed inventory operation is claimed. Five cold/
instrumented compiles, preservation, clean delayed closure, static ratchets and
enabled-Designs regression218 pass. The complete existing refusal is readable in
the reviewed capture; long recipe descriptions still clip. Successful worksheet
reload, D14 rebuild preservation and independent worksheet guidance remain open.
Loaded-run503, smoke86 and layout with six reviewed images also pass. Ordinary
chain acceptance is blocked by two native failures (chain5/1, live35/1 and32/1).
The separately tested dismissal-owner guard does not repair that failure.
Exact receipts are in
the Production Run local results. No comprehensive Scale or4be-A acceptance.

RUN-SCALE-01's enabled/unloaded refusal and actual released Load/Scale sequence
pass RED134/84 to GREEN218 on unpromoted `validation-run-scale-01`. Five cold/
instrumented compiles, preservation, clean delayed closure and static ratchets
pass. Both status messages are fully visible in reviewed images; long row labels
still clip. Loaded-run/binding503 passes in prior order, retaining445 passes and
resolving58 Scale failures, with normal closure and clean delayed audit.
Fault/nesting245 and read-interruption236 also pass in prior order with preservation
and clean unassisted closure. Ordinary policy218 passes in exact prior order after
correcting the historical-policy fixture, with five compiles and clean preserved
closure. Independent Load/Scale guidance passes RED53/1 to GREEN104: two distinct
recordings, exact two-action conclusion, all three views and six reviewed captures.
Smoke86 and ordinary chain32/live48/warehouse15 pass with clean preserved closure.
Full reusable regression retains171 Boolean observations/two aggregates, including
clean restart/final closure. Layout geometry and six reviewed captures qualify on
an unchanged isolated repeat. Individual reinspection corrects the first run's
apparent black previews: saved PNGs are readable; the review amendment is retained.
The newer Designs-disabled proof above supersedes this earlier recording status;
broader acceptance remains open.
Two pre-case COM interruptions remain unaccepted evidence;
normal assisted closure preserved recovery files. Exact receipts: Production Run
local results in code, checkpoint `6a845ce5`. No comprehensive Scale, human or
4be-A acceptance is claimed.

Approved RUN-UI-01 is implemented in unpromoted `validation-run-ui-01`:
worksheet List/Tree Apply reports the exact approved failure wording when staging
is unavailable, retaining FAILED and existing partial effects. RED272/4→GREEN276
retains272 ordered checks and adds four visible-page checks. Five cold/instrumented
compiles, preservation, clean delayed closure, smoke86 and static ratchets pass.
Four reviewed images show the complete message; existing Tree header/long-row
limitations remain. Exact receipts: Production Run local results in code.
Ordinary chain32/live48/warehouse15 also passes in prior order, with preservation,
unassisted closure and zero delayed Excel errors. This is a clean current run,
not a root-cause claim for prior intermittent failures. The Scale checkpoint above
supersedes the earlier implementation-pending status; broader acceptance is open.

B0 passes121/121 on unchanged General02, retaining117 and adding four bounded
capture-settling checks. Actual native maximize/restore retains exact bounds and
layout; both restored forms are intact in reviewed images. Five compiles,
preservation and clean delayed closure pass. Tooling publishes only repeated
matching frames and retains the initial transition image. No runtime change;
observation accounting, broader gates and human acceptance remain open.
Exact receipts: Receiving replay results in code.

**User approval 2026-10-11:** Architecture v4.11 D18's RUN-SCALE-01 and
RUN-UI-01 are approved. Apply Scale with Designs enabled and no loaded reusable
run must stop before worksheet recipe reads/staging changes, record REJECTED and
show "Load a released recipe before applying scale." Existing loaded-run scaling
retains its rules. List/Tree Apply with missing required local staging tables or
columns must record FAILED and show "Allocation could not finish: the required
local staging table or columns are unavailable." No repair or rollback is implied.
Packaged-handler RED/GREEN and acceptance remain required. Earlier pending or
unapproved references describe historical checkpoints, superseded by this approval.

D18 catalog31 specifies nine discovered General controls: ADMIN_SETTINGS_RELOAD,
ADMIN_SETTINGS_SELECT_CONFIG, ADMIN_CARRIER_ADD/REMOVE/RESET/SELECT,
ADMIN_UOM_SELECT and ADMIN_CONNECTION_SELECT/SAVE. The specification maps exact
handlers, fixed captions, owners, local storage scope and outcomes. These are
implemented in unpromoted catalog31; acceptance remains open. No new control
surface, storage migration, permission or replay authority is introduced.
RED105/86 -> GREEN191/191 retains every ordered check on
`validation-general-settings-02`:16 actions/32 observations and12 held-form cases.
Native Reset Yes/No, cold/instrumented compiles, two reviewed captures,
preservation, normal closure and delayed zero Excel failures pass;447 scripts parse.
Dynamic/oversized limits are unchanged; two duplicate groups have bounded reviewed
exceptions in the General Settings results record. Visible owner wording distinguishes
duplicate/already-matching local settings, cancellation and staged connection choice;
tracking notices remain separate. The unchanged candidate now passes871/871,
retaining all647 ordered policy/permission checks and adding224 recording/guide
checks. Nine controls have independent positive conclusions. A nine-step guide
paired with separate successful/interrupted/denied recordings produces Concluded,
Incomplete and Failed results with exact9/1/4 observed matches. Missing/denied
actions cannot borrow guide-source success. All three views, exact saved-result
text, nine layouts, five instrumented compiles and14 reviewed captures pass.
Captures show matched/missing/mismatched steps; not every scrolled excerpt includes
the state heading. Agent review is not human acceptance. Settings/packages,
training evidence and warehouse authority are preserved; normal closure and
zero delayed Excel failures pass. Static metrics are unchanged;452 scripts parse.
The preceding250/2 diagnostic had two incorrect test expectations, not product RED.
Retain same-candidate UOM228 refreshed2026-10-08 with clean preservation/closure.
Runtime checkpoint: `6f583238`; policy/permission test checkpoint: `48ae1cd4`.
Independent recording/guide test checkpoint: `03efb0ca` (2026-10-11 UTC).
Exact receipts: General Settings results.
KVM input is verified for this run; RDP/tscon behavior is not declared repaired.
Fresh General02 smoke86 is clean. Chain32/live48/warehouse15 retains prior checks,
but one later Excel combase.dll/c0000005 fault fails the native gate. Exact failing
call remains unresolved; passing assertions do not establish a clean chain.
Owned-process/phase tracing now records clean isolated late stages15 and collected
restart12 after correcting only cloned test-configuration paths; source fixtures,
settings and packages are preserved. A traced full chain fails earlier during
live-role projection recovery with ntdll.dll/c0000028 and assisted recovery closure.
These are separate unresolved native failures, not accepted repairs. Tooling56
protects trace behavior and partial-report scope; no control, runtime or contract
changed. The continuation localizes the owned live fault to the processor call
after projection deletion (tooling63/63; chain5/1, live32/1). Fresh copied-fixture
replay has3 PASS/3 FAIL and delayed matching-owner combase/c0000005 after worker
exit. The existing unsaved VBA-traced control passes35/35 with four compiles and
clean closure; neither native fault is repaired. Redacted tooling74 and later
replay6/6 pass; saved-lock evidence supports lease expiry as the earlier business
failure explanation. Releasing only the diagnostic's local references gives6/6,
exit before worker and zero delayed events with full preservation. No runtime or
control change. Deleted-table release passes a traced32/live48/warehouse15 chain.
The regular validator retains143 business calls, but its untraced run fails earlier
at Receiving ConfirmWrites (14 PASS/1 FAIL, HRESULT0x80020009), before cleanup.
Native child closure is assisted; no Application crash event is found. Final
diagnostic6/6, tooling74 and static ratchets pass. Ordinary-chain acceptance remains
open. The untraced BeforeProjection/Setup Chain control passes31/31 with clean
closure and preservation;17 later checks are unreached. Receiving succeeds without
explaining14/1. Independent Settings regressions and coverage continue.
See the native localization record for exact scope and receipts.
Diagnostic checkpoint: `84c9fe04`; unchanged static ratchets, three schemas and
455 PowerShell parses pass. No desktop error5 was observed in these runs.
General02 Settings202/202 and user-policy104/104 retain every prior ordered check,
five compiles each, preservation and zero delayed errors. Four user-policy captures
were reviewed; no new long-value or human acceptance. Only a stale fixture
expectation changed from catalog27/131 to31/144. Settings action-recording548 now
retains535 prior checks plus13 older-policy exclusions, five compiles, eight
reviewed captures, preservation and clean delayed closure. Its509/39 first run
had only a stale catalog27 assertion; correcting it to31 changes no runtime.
Next B0 native maximize/restore, Launcher/Close/page navigation, broader coverage
and human acceptance remain open; 4be-A is incomplete.

B0 General02 retains103 checks and adds14 native maximize/restore checks:117/117,
five compiles, preservation and clean delayed closure. Both forms restore exact
measured bounds and fit controls; two immediate restored captures clip left-edge
content, while a later runner capture is normal. Native visible acceptance remains
open pending same-state capture diagnosis. Runtime is unchanged; static metrics/
28 caps and three schemas remain valid,456 scripts parse. See the Receiving replay
results record; these tests do not accept B0 or4be-A.

Published guides Export/Import now have scoped recording/evaluation proof:
499/499 retains all79 ordered observation checks and adds420 checks covering20
actual recordings/evaluations and independent guide comparisons. Successful,
incomplete and denied observed runs remain distinct across How-To, Diagnostic
and Compare; the authored source cannot supply missing success evidence.
Twelve selected captures were reviewed, including readable owner/tracking faults,
invalid-policy controls and separate guide/run provenance. Five instrumented
compiles,497 saved-host observations, package/settings preservation, normal closure
and delayed zero Excel failures pass. Static ratchets are unchanged;444 scripts parse.
Runtime, controls and authority are unchanged; approved D18 catalog30 governs.
The unpromoted notice candidate retains policy429, transfer71 and native-edit58,
including the activation fix that preserves owner feedback after current access
revalidation. Broader observation coverage and final/human acceptance remain open.
Exact receipts: guide-transfer results record. Test checkpoint: `36b60f88`;
runtime checkpoint: `5061a970`.

Earlier observation checkpoint: eligible Export/Import handlers record fixed, redacted owner outcomes under
catalog30. RED45/34 -> GREEN79/79 retains all79 ordered checks; the same unpromoted
`validation-guide-transfer-activity-01` candidate retains transfer71/71 and native
guide editing58/58. Five
cold/instrumented compiles, saved-host/package/settings preservation, normal closure,
delayed zero Excel failures, static ratchets and440 script parses pass. Two fresh
captures show readable entry status and minimum-size imported multiline content.
Entry policy/storage, visible faults and recorded/evaluated comparisons advance
above; broader acceptance stays open. Exact receipts are in the guide-transfer results.
Implementation checkpoint: `0f419117`.

`btnExportGuide`/`btnImportGuide` map to `VIEWER_GUIDE_EXPORT`/
`VIEWER_GUIDE_IMPORT` under Core owner `CORE_GUIDE_TRANSFER`, catalog30.
Both remain ACTION_PATH_MAINT-gated Viewer commands. Eligible actual clicks record
REQUESTED followed by owner COMPLETED/CANCELLED/DENIED/REJECTED/FAILED; only
COMPLETED proves command completion, never Domain application. Fixed messages
exclude file paths and guide content. Automatic/disabled/loading/nested entry
creates no user action; per-action/per-user policy and interruption rules apply.
Tracking failure cannot block a permitted transfer or replace its result.
This accounts for the controls under approved D18, without an observation exclusion
or new execution right. Observation and recorded/evaluated comparison proof are
GREEN above; broader acceptance gates remain pending.

Transfer RED24/32 -> GREEN69 -> GREEN71 preserves exact versions, original evidence
and long/multiline text through actual handlers and file/rights/context guards.
The final gate retains69 checks and adds two minimum-size scrolling assertions;
native guide editing retains58/58. Candidate `validation-guide-transfer-01` passes
five cold/instrumented compiles, nine reviewed layouts plus one scrolled capture,
saved-host/package/settings preservation, normal closure and delayed zero Excel
failures. Static ratchets are unchanged;439 scripts parse. Observation accounting,
remaining affected regressions and final acceptance are open; the candidate is not promoted.
Implementation/test checkpoint: `fe60f926`; exact receipts are in the guide-transfer
results record referenced by Plan022.

Published guides adds Export/Import beside Search and expands source provenance
to108 points; the guide editor source area grows to96 points. Scrollable content
areas retain the900x650 default and760x600 minimum. Imported readers/editors display
**Imported origin evidence; not locally observed** and exact transfer provenance.
Minimum/default/larger/restored layouts and foreign-origin labels are reviewed.
End-of-text scrolling is now visibly verified at minimum size. Native maximize
and human acceptance remain open.

Architecture D18's transfer refinement specifies Published guides **Export**
(`btnExportGuide`) and **Import** (`btnImportGuide`), both ACTION_PATH_MAINT-gated.
Export uses an exact permitted version and a fresh JSON destination. Import appends
a new local identity with visible foreign provenance; it does not execute or provision.
Cancellation/context loss preserves guide, source and authority files; eligible
attempt/cancel activity follows D18. Native schema1 guides remain readable;
imported schema2 and guide-transfer-v1 require packaged RED/GREEN before acceptance.
Executable transfer remains B work. The controls are implemented in the unaccepted
candidate above; observation accounting remains required.

Earlier packaged entry RED18/6 identifies exactly six absent-control/handler assertions.
Five compiles, saved-host/settings/package preservation, normal exit, delayed zero
Excel failures and one reviewed Published guides capture pass. Runtime is unchanged;
436 scripts parse and existing static/broad gates remain applicable. Prior fixture
and native failures are qualified in the guide-transfer results record. Round-trip,
guard, cancellation and visible transfer GREEN remain required before acceptance.

Receiving replay103/103 retains101 and adds two displayed-result checks. Eleven
reviewed captures cover the profile editor, Training setup, fresh applied result,
stopped verification and minimum/default/larger layouts. Five instrumented compiles,
static ratchets/433 parses, normal exit and delayed zero Excel errors pass on the
unchanged Print candidate. Native maximize/restore and human acceptance remain open.
See `tests/integration/plan022_slice4be_receiving_replay_results.md` for receipts.
The current acceptance index distinguishes133 catalog registrations from actual
coverage: Scale/other deliberate controls and replay observation accounting remain
open. Guide export/import was unimplemented at that earlier checkpoint; the
candidate above implements it. Multiline Detail88/88 and its14 reviewed
images are existing scoped evidence. No new contract, runtime change or acceptance
claim; RUN-SCALE-01/RUN-UI-01 remain pending.

Print guide320/320 retains248 recorded checks and adds24 independent-run/48 guide
checks. Actual author/reader handlers pair one exact guide with successful,
incomplete and failed runs; How-To/Diagnostic/Compare preserve their evidence.
Five reviewed captures show multiline instructions and distinct source/run
provenance. Five compiles, static ratchets/433 parses and clean lifecycle pass.
Runtime/forms/packages remain unchanged, preserving prior broad gates. Earlier
view-session failure remains unexplained; the diagnostic182 is scoped separately.
See the Print results record and current remaining-acceptance audit. Comprehensive
4be-A and the pending RUN-SCALE-01/RUN-UI-01 decisions remain open.

Recorded Print RED216/8 -> GREEN248/248 exposes the registered PREVIEW_RETURNED
choice in the existing expectation editor. Eight actual-handler recordings cover
terminal faults, interrupted context, permission/workbook loss and recovery through
publication and diagnostics. Incomplete/Failed remain distinct from command
completion. Ten reviewed captures, five cold/instrumented compiles and unchanged
static metrics/caps pass;432 PowerShell files parse. Forms remain unchanged.
Same-candidate Print986, Check In631, smoke86 and chain32/live48/warehouse15 retain
prior checks with clean lifecycle, restoration and delayed audits. Independent
guide proof advances above.
This corrects existing D18 behavior; no new control, permission or contract.

The prior policy checkpoint, Print986/986, retains695 ordered checks and adds291 for disabled action/user
recording, older/invalid policy, unavailable storage and recovery. Each state
preserves preview-return/failure and permission-denial behavior. Six operator
captures, five instrumented compiles and clean lifecycle pass; that checkpoint
changed no runtime/forms. Static metrics/caps remain unchanged;431 PowerShell files parse.
Recorded terminal/interruption/publication proof advances above; independent guide
views now have scoped proof above. See the Print results record for exact receipts.

D18 defines catalog29 `PRODUCTION_RUN_PRINT` / `PRODUCTION_RECALL_REPORT` for
`mBtnManagerPrint_Click`. REQUESTED pairs with PREVIEW_RETURNED, REJECTED, DENIED
or FAILED under captured-context rules; preview return never proves printing.
Packaged RED620/75 -> GREEN695/695 retains474 prior checks. Seed setup preservation
RED51/2 -> GREEN53/53 prevents saved policy/history and custom-sheet loss during
schema completion. Five cold/instrumented compiles, two reviewed status captures
and static ratchets pass; forms are unchanged. Activity03 passes Print695, Seed53,
saved-probe Check In631 (retaining629), smoke86 and chain32/live48/warehouse15
with clean lifecycle on the same packages. Earlier assisted/native failures
remain unexplained; no general lifecycle fix is claimed.
Independent guide-view evidence advances above; broader4be-A remains open.

Print lookup RED464/10 becomes GREEN474/474, retaining384 ordered checks. Both
Print and the shared recall-log writer match System_Key exactly and resolve location
by normalized headers within the table row. Near-miss keys retain blank location;
table movement/reordering preserves the correct location. Source/custom values,
canonical authority and saved bytes remain intact. Five cold/instrumented compiles,
two reviewed captures and static ratchets/429 parses pass. Same-candidate Check In629,
smoke86 and chain32/live48/warehouse15 retain every prior ordered check, with normal
closure, restoration and delayed zero Excel errors. No control or report schema is
added; Print observations and broader 4be-A acceptance remain open.

Print native-preview/dismissed-form GREEN384/384 retains all359 ordered checks.
The original native preview renders visibly; only Close Print Preview is invoked,
and the form reports "Print preview closed." Actual Close at the preview seam
leaves the form unloaded without reinitialization. Source keys, saved bytes and
authority workbooks are preserved. Five instrumented compiles, static ratchets/
428 parses, normal closure, restoration and delayed zero Excel errors pass.
Runtime is unchanged: yield01 cold compiles, smoke86, chain32/live48/warehouse15
and identical-form entry01 layout remain applicable. Report identity/provenance,
Print observations and comprehensive 4be-A acceptance remain open. See the Print
Recall results record for receipts and the two retained harness-only failures.

Print entry RED290/19 becomes GREEN309/309, retaining all250 ordered checks.
Loading/busy/nested callbacks preserve active status without extra report work;
Reader entry refuses, while Producer/Admin clicks reach the owner/preview once.
The typed helper checks current PROD_POST/ADMIN_MAINT, preserves captured binding
and restores guards under D18. Six captures, five cold/instrumented compiles,
smoke86, layout18/five native checks and static ratchets pass. Twenty helper lines
add no components/procedures/dynamic calls or oversized growth. Normal closure,
restoration and delayed zero Excel errors pass. Native preview, post-yield
interruption, report identity/provenance and observation acceptance remain open.
Same-candidate chain32/live48/warehouse15 retain every prior ordered check with
normal closure, restoration and delayed zero Excel errors. Receipts:
`tests/integration/plan022_slice4be_production_print_results.md`.

Print Recall feedback RED231/17 becomes GREEN248/248. It displays the original
owner's refusal/error or "Print preview closed." with one report build per click.
The explicit diagnostic API remains covered separately. Prior217 coverage maps to
the new contract; five two-read assertions are replaced and four diagnostic calls
are explicit. Four status captures, five cold/instrumented compiles, layout18/
five native checks, static ratchets and smoke86 pass with restoration and delayed
zero Excel errors. Outcome01 failed three full-chain attempts at different steps;
scoped recovery cleanup preserved fixtures/settings/packages. The preceding-package
control passes. Source-identical rebuilt/compile-saved outcome02 passes
chain32/live48/warehouse15. Its first focused rerun failed at Admin Seed; narrower
diagnostics also failed without Print actions or Production probes. Saving only
disposable test packages before fixtures now yields250/250: exact prior248 plus
two save checks, five instrumented compiles and four reviewed status captures.
Fresh smoke86, normal closure, preservation/restoration and delayed zero Excel
errors pass on the same unchanged outcome02. Source-identical layout evidence
remains applicable; static metrics do not grow. Earlier native failures remain
unresolved. This confirms scoped feedback; no general packaging fix is claimed.
A preview return does not prove printing; observation acceptance remains open.

Print Recall inventory binding RED211/6 becomes GREEN217/217, retaining183 checks.
Both preview-boundary and diagnostic lookups stay in the captured workbook across
sheet aliases and missing sheet/table cases with a decoy active. Missing local
lookup retains blank location. Exact source keys, projections, warehouse files and
saved operator bytes remain intact. Five cold/instrumented compiles, static
ratchets, smoke86 and chain32/live48/warehouse15 pass with exact prior checks,
normal closure/restoration and delayed zero Excel errors. Native printing and
observation acceptance remain open. Only one typed owner call changes.

Successful report rebuild RED138/40 becomes GREEN178/178, retaining106 checks;
five additional metadata checks pass for183/183. Managed-header writes preserve
custom columns/cells/formulas and other tables through reuse, growth and shrink.
Unsafe managed headers or occupied managed growth cells refuse; existing custom
growth cells remain allowed. Five compiles, smoke86 and static ratchets pass.
The packaged test observes the preview boundary; real preview, report identity,
truthful outcomes and recording remain open. Fresh chain32/live48/warehouse15
retain all prior checks; closure, restoration and delayed zero Excel errors pass.

Print Recall refusal RED99/7 becomes GREEN106/106, retaining80 ordered checks.
No recall data means no empty report creation or clearing of existing custom
columns, formulas, other tables or cells. Five compiles, smoke86, static caps and
four reviewed captures pass with preservation and delayed zero Excel errors.
Forms are unchanged; prior layout applies. Fresh chain32/live48/warehouse15 pass
with exact prior checks, normal cleanup, restoration and delayed zero Excel errors.
Earlier Boxing native failure does not reproduce; its cause remains unproved.
The checkpoint above advances rebuild preservation; truthful preview and recording remain open.

Print Recall (`btnManagerPrint`, `mBtnManagerPrint_Click`) RED68/12 becomes
GREEN80/80, retaining all prior passes. Stale warehouse/session, sign-out and a
missing captured Production sheet refuse before either report call. Five compiles,
layout18 plus five native checks, smoke86, static caps, reviewed refusals and
preservation pass. Preview/printing, report preservation and observation integration
remain open. Receipts: `tests/integration/plan022_slice4be_production_print_results.md`.

Next Batch213/213 retains70 ordered binding checks on unchanged next-closed01.
Both branches preserve ordinary work through terminal policy/store faults while
recording incomplete evidence. Real publication and reader evaluation prove all
six interrupted recordings cannot conclude success. Fourteen captures, five compiles,
static caps, unassisted closure, preservation and delayed zero Excel errors pass.
The shared helper retains all629 ordered Check In checks on its original frozen
activity03 packages, with restoration and zero delayed errors. This adds scoped
evidence; comprehensive A1/A2/full-chain acceptance remains open. Receipts:
`tests/integration/plan022_slice4be_production_next_results.md`.

Native Next Batch closure RED123/33 becomes GREEN156/156 on next-closed01. The
handler returns cleanly after form dismissal, records FAILED and makes no later
reads or form reinitializations. Exact loaded-form checks change two modules;
all forms remain identical. Five cold compiles, static caps, smoke86, unassisted
closure and preservation pass. Affected302/302 and231/231 regressions pass on this
candidate with every prior ordered check, reviewed captures, restored settings,
preserved packages and delayed zero Excel errors. Broader acceptance remains open.

Next Batch passes302/302 on unchanged activity04, retaining all167 ordered checks.
Off/older/invalid policy and store/terminal-append faults preserve the ordinary owner
result in both branches; a lost terminal append leaves REQUESTED only. Four warning
captures, five compiles and static checks pass. Delayed unassisted Excel shutdown,
settings/package preservation and delayed zero Excel-error audit pass.
The separate231/231 gate retains all70 binding checks. Sign-out and permission loss
at both owner returns and actual inventory-read returns stop later reads, preserve
partial local work and record REQUESTED-only or FAILED without false success.
Four refusal captures, five compiles/static checks, unassisted closure, preservation
and delayed zero Excel errors pass. The213 gate above adds policy/store interruption
and incomplete-recording evaluation proof. Exact receipts:
`tests/integration/plan022_slice4be_production_next_results.md`.

Next Batch guide gates pass reusable86/86 and worksheet94/94 on unchanged activity04
packages. Separate recordings, exact publication/detail, explicit authoring, reader
pairing and all three views pass with readable captures and local-only conclusions.
Five compiles/static checks, normal closure and preservation pass. Comprehensive
A1/A2 acceptance remains open. Receipts:
`tests/integration/plan022_slice4be_production_next_results.md`.

Catalog28 `PRODUCTION_RUN_COMPLETE` observes the actual Complete Run handler
for both existing owner branches under `PRODUCTION_RUN_COMPLETION`. D18's Complete
Run refinement defines CONFIRMED/PENDING/REJECTED/DENIED/FAILED and exact Inventory
references. Command acknowledgment and independent application proof stay separate.
Activity03 RED190/8 -> GREEN198/198 retains all180 prior checks. A user allowed
through the form by ADMIN_MAINT but refused by the worksheet's PROD_POST check
gets DENIED, with both existing dialogs, no submission and unchanged input/custom
columns; normal completion after permission restoration passes. Rights are unchanged.
Five compiles, smoke86/static caps and preservation pass. Only that owner procedure
changes; retain activity02's closure59/full318 and unchanged guide/layout evidence.
Activity04 RED211/8 -> GREEN219/219 retains198 prior checks and corrects the
worksheet output System_Key display/selection under D14. Existing exact keys,
shared SKU, sorting, blank drafts and missing/ambiguous-key refusal pass without
changing history or inventory; custom columns remain. Five compiles, layout18
plus native-window checks, smoke86/static caps and delayed zero Excel-error audits
pass with preservation. The unchanged package now passes432/432, retaining219
checks: reusable consume/output interruptions and optional logging policy/store faults
pass, with five compiles, static checks and unassisted closure. A separate404/404
gate covers twelve queued/uncertain-submission cases through both handlers, exact
references/partial effects and native acknowledgments, with five compiles, static
checks and normal closure/preservation. Recording-to-guide gates now pass95/95
reusable and101/101 worksheet: publication, independent fresh exact evaluation,
authoring, reader pairing and all three views. Both guide capture sets are readable.
The worksheet101 rerun retains every check after tooling RED/GREEN fixes capture
of covered foreground windows; no application form changes.
Both gates pass five compiles, static checks, preservation and delayed zero Excel
errors. Status scrolling passes129/129 for unavailable tracking and410/410 for
submission faults, retaining404 fault checks. Keyboard Home/End preserves the full
text; reviewed captures show the final warning/diagnostic lines. Application forms
are unchanged; comprehensive A1/A2 acceptance remains open.
Exact receipts and historical failures:
`tests/integration/plan022_slice4be_production_complete_activity_results.md`.

Post-output sign-out/permission loss has packaged RED122/8 -> full GREEN318/318
on `validation-complete-output-return-02`, retaining all289 prior ordered checks.
The existing continuation guard stops later reads and local completion changes;
exact consume/output quantities and audit records remain applied. Both visible
refusal captures are reviewed. Smoke86, five cold/instrumented compiles, static ratchets,
normal closure, settings/package preservation and delayed zero Excel errors pass.
Only two Production modules change; prior layout/guide evidence is retained.
The visible-host transition recovers without intervention. Prior surviving-form
entry-click evidence remains separate from native dismissal. Complete Run
recording, worksheet/later boundaries and broader acceptance remain open;
no permission bypass or package promotion. Exact current and historical receipts:
`tests/integration/plan022_slice4be_production_complete_results.md`.

A1 packaged Settings RED **52/18** becomes **104/0** on `validation-user-policy-02`,
retaining all91 prior checks; storage/history, roster/privacy and removed/new-user
lifecycle guards pass, including exact numeric-looking text identities and Reset.
Disabled users cannot record, while ordinary work/history remain available.
Catalog27 registers the selector/toggle without logging selected values.
Settings202/202, observations535/535, five cold compiles and static ratchets pass;
nineteen scoped captures are reviewed. New control pairs/redaction, older-policy
exclusions and replay101/101 with per-user capture-loss stopping pass. Ordinary
Receiving retains exact required audit with optional recording disabled. Affected
guide58 and native/full Receiving854 retain exact prior ordered checks with normal
closure and preservation; no A1/B0/A acceptance or deployment. See
`tests/integration/plan022_slice4be_user_tracking_policy_results.md`.

## Slice 4be acceptance and approved controls contract

Architecture v4.11 D18-REPLAY-01 owns behavior; Plan 022 owns sequencing.
Both 4be-A and 4be-B are required for R1. Existing acceptance below is retained.
The user approved D18-REPLAY-01 on 2026-10-04. The table distinguishes approved
surfaces from the scoped test results below; approval alone is not runtime acceptance.

| Part | Scope / exit |
|---|---|
| 4be-A | Operations/Admin observations; Viewer/detail; tracking by action/user; How-To authoring and guide-only transfer; How-To/Diagnostic/Compare and preferences. Require usable, permission-correct guidance and visible long/multiline content, applicable D13 gates, replay-contract approval and early B0 GREEN. |
| 4be-B | Training setup; profile/inputs; replay controls; fresh verification; executable-guide transfer; saved results and Admin Needs attention. Require complete approved replay coverage, exact owner proof, interruption/partial outcomes and combined R1 gates. |

B0 exercises Receiving recording -> authored guide/inputs -> real packaged replay
-> fresh verification before A closes. B0 alone does not accept B. Keep historical
4be.x identifiers; registration, implementation and acceptance are distinct.

Current B0 focused gate: `validation-user-policy-02` is **101/0 GREEN**, retaining
all94 previous passes and adding disabled-user ordinary Receiving/audit proof.
Actual Admin handlers protect per-user capture-loss stopping. It covers fresh exact
owner/evaluator proof, target/input/
role/policy guards, nested entry, Next/Stop, immutable attempts and three layouts.
Workbook closure skips disconnected child forms and uses the existing stop/release
boundary: the saved run becomes terminal, preserves partial steps/business bytes,
and cannot dispatch against a replacement workbook. Close-button/QueryClose requests
at the owner-return boundary defer closure, finish the current step and stop before
another dispatch. Five cold compiles and static ratchets pass. Published-guide58
and Receiving/native854/854 retain every prior check in order on candidate02;
actual Core reads and unsupported-version/control rejection pass. Fresh
Receiving/Returns captures are inspected, with normal closure and preservation.
Lifecycle104 and replay101 need no further runtime fix.
Comprehensive observations, Action Path visible proof and broader acceptance
remain open; no deployment or B0/A acceptance.

Preserved progression: profile RED16/13 ->42/1 (Run absent); runner RED45/17 ->72/0;
close-time VBA fault -> unassisted terminal-state RED83/2 ->85/0; supplemental
close coverage93/0 needs no further runtime change. Earlier assisted
diagnostics are not acceptance. Exact receipts and limits:
`tests/integration/plan022_slice4be_receiving_replay_results.md`.
Receiving/native receipts and limits:
`tests/integration/plan022_slice4be_receiving_native_target_results.md`.

| Approved surface contract | Operator wording | Protecting packaged behavior |
|---|---|---|
| Admin Generate Warehouse | Warehouse purpose: Operational / Training | Closed choice `cboWarehousePurpose`, default Operational; actual Create passes purpose to Core's creation-only Config command. Existing runtime cannot be relabelled; cancel creates nothing. Minimum 620 x 610 points keeps summary below inputs and footer below summary; anchors preserve that order when enlarged. Packaged RED15/8 -> GREEN23; layout RED31/4 -> GREEN35 retains prior23. Visible capture and B0 replay remain open. Generated Training target required for replay; designated Admin rights remain local. |
| Admin Settings > Event Tracking | Record action / Record user | V2 policy adds sparse user overrides; absent user defaults enabled. `lstTrackingUsers` selects a captured warehouse Auth identity; `chkUserRecord` stages its flag. IDs `ADMIN_TRACKING_SELECT_USER`/`ADMIN_TRACKING_USER_RECORD` enter catalog27 only. Save Tracking Policy appends a complete version, Reload discards edits, Reset stages all users enabled, Close discards. Required audit, history, visibility, rights, unknown columns and target remain independent. Missing roster is unavailable; unchanged removed-user overrides are retained. Focused behavior passes; comprehensive observation/role/replay acceptance remains open. |
| Action Paths/profile editor | Configure execution / Training inputs / Expected conclusion | `btnConfigureExecution` validates before opening `frmActionPathExecution`; `lblExecutionGuide` identifies the selected exact version/hash and `lblExecutionProfile` identifies the saved profile. `btnSaveExecutionProfile` saves reviewed wire v1 inputs with the guide's authored conclusion. Authoring permission, typed bindings and strict validation apply. Profile-focused checks pass; replay remains open. |
| Execution input editor | Step / Input / Binding / Value / Apply input | `lstExecutionSteps` retains exact guide order/StepIds; `cboExecutionInput` lists the selected adapter's declared inputs. `cboExecutionBinding`, `txtExecutionValue` and `btnApplyExecutionInput` edit the typed binding. `btnCloseExecution` discards unsaved edits. B0 entity selection uses the registered target-local prompt; profile save/reopen retains reviewed dummy inputs without executing. Minimum760x620/default900x620; minimum/default/enlarged geometry passes. |
| Runner setup | Run How-To / Training warehouse | `btnRunHowTo` opens setup only for the exact selected guide/profile; show target/version/rights. Old guides show Execution not configured. `btnStartRun` is the separate execution boundary. Implementation exists; packaged acceptance remains open. |
| B0 run form | Run How-To / Training item / Run all / Step through | `frmActionPathRun` shows `lblRunGuide`, `lblRunProfile`, `lblRunTarget`, and `lblRunWorkbook`; `lstRunSourceEntities` selects an exact local entity without a default, and `cboRunMode` selects the execution mode. Default900x720/minimum760x720 points; minimum/default/enlarged layout checks pass after keeping Stop beside Next. `btnStartRun`, `btnNextRunStep`, `btnStopRun`, `btnVerifyRun`, `btnCloseRun` own explicit actions. `lblRunStatus` names the current guide action; `txtRunVerification` shows read-only evaluation of this run's fresh recording after separate ordinary publication/refresh. Observations and visible acceptance remain open. |
| Runner | Start Run / Run all / Step through / Next Step / Stop | Same owner handlers, fresh evidence, one dispatch guard, preserved context and partial effects; stop prevents later dispatch without rollback. |
| Runner status | Current step / Last result / Run state / Verification result | Distinguish dispatch from business proof; expose failed, partial, unknown and unavailable outcomes. |
| Runner/library | Verify run | Read-only evaluation of all required steps and exact owner evidence; missing conclusion/evidence cannot pass. Admin's Validate uses this same operation. |
| Guide transfer | Include execution profile | Versioned compatibility/local input binding; import never executes/provisions or certifies destination success. |
| Admin Action Paths | All / Working / Broken / Needs attention | Saved/reopened results, reason/time/version; changed/imported guides need local validation; older passes cannot mask later failures/interruption. |
| Admin result actions | View result / Edit How-To / Run / Validate | Ordinary read/author/step permissions; Run executes only after setup/start, Validate only evaluates; protect hidden sources. |

Needs attention includes Broken, Needs validation and Incomplete/blocked.
Notifications stay inside Admin; no email or scheduled execution. Ordinary users
retain permitted guide use/results outside Admin. Count runner controls in coverage
while excluding them from their own replay sequence. No unsupported deliberate
action may disappear from the inventory; unresolved scope exceptions need approval.
Preserve packaged-handler RED/GREEN and actual visible comparison/layout evidence.

## Existing verified acceptance record

Warehouse purpose prerequisite: `validation-warehouse-purpose-02` passes35 focused
checks and five cold compiles. Purpose01 smoke86/source creation15 remain applicable
to unchanged business sources; purpose02 changes only Create Warehouse layout.
Regenerated static caps/dynamic-call/duplicate metrics hold;384 scripts parse.
Visible capture and the prior native full-chain failure remain open; purpose alone
does not prove replay. See `tests/integration/plan022_slice4be_warehouse_purpose_results.md`.

Next Batch catalog26 is integrated under existing D18: actual handler
`mBtnManagerNext_Click`, ID `PRODUCTION_RUN_NEXT_BATCH`, local STAGED only after
positive owner acknowledgment and refresh. Both reusable and worksheet branches,
refusal, suppression, policy and captured binding require packaged evidence.
Packaged RED110/57 -> GREEN167/167 retains binding70; both owners, suppression,
missing-sheet refusal, denial, tracking off and exact redacted records pass.
Five compiles/smoke86/layout18/static caps pass, with two focused and six layout
captures reviewed. Full chain has a native Boxing crash; recovered fixtures,
settings and packages are preserved. Standalone ordered live48 passes with normal
closure/preservation/zero delayed native events. Cause and full-chain/broader
acceptance remain open. See `tests/integration/plan022_slice4be_production_next_results.md`.

Next Batch captured-context guard, 2026-10-04: actual packaged handler RED58/12
becomes GREEN70/70, retaining prior passes and preserving owner/projection on
target/session/sign-out changes. Normal advance, custom columns, saved bytes and
decoy survive. Five compiles, smoke86 and layout geometry18 pass; static metrics
and 28 caps do not grow. Two focused and six layout captures reviewed; empty-list
layout does not prove populated/multiline acceptance. The first chain had a native Shipping crash;
assisted fixture cleanup preserves saved bytes/settings/reports/packages.
Next Batch observations and 4be-A acceptance remain open. Exact receipts and
limitations: `tests/integration/plan022_slice4be_production_next_results.md`.

Source-stage exit correction: actual-prefix tooling RED4/1 -> GREEN5/5. The
existing cleanup wait now prevents ordered live work from starting while setup
Excel is still exiting. Unchanged packages pass chain32/live-role48/warehouse15,
retaining prior ordered checks, normal closure, settings/report/package preservation
and delayed zero native audit. Static metrics/28 caps remain unchanged; three
schemas/382 parses pass. Earlier crash causation remains unproven. No new control
or recording behavior is accepted; continue A1/A2 and B0 after contract approval.

Reusable Complete Run native workbook closure now passes258/258 on unchanged
entry02, retaining206 prior ordered checks. The52 added assertions cover entry,
pending UI yield and both inventory-read returns. Entry retains a visible form
and one actual click refuses stale binding; its capture was reviewed. In-action
closure dismisses the form, without reinitialization or queries of dismissed
controls. Every case preserves owner state, exact inputs, saved operator bytes
and the decoy, with no later reads or redirected activity. Five compiles, package/
settings preservation, natural closure and delayed zero native audit pass. Static
metrics/28 caps remain unchanged; three schemas/381 parses pass. This adds test
evidence only; Complete Run observations, worksheet/partial-submission coverage,
populated/multiline usability and full Slice4be acceptance remain open.

The original chain advances after Admin Quit while that Excel process is still
exiting. The focused actual-prefix test records tooling RED3 PASS/1 expected FAIL;
waiting with the existing cleanup helper before source integration passes4/4 with
identical checks. Settings/packages, natural closure and delayed zero native
audits pass. Separate diagnostic waits around actual setup stages retain Admin3/
source15/all48 live-role checks. No form control, wording, observation, runtime or
architectural contract changes. The earlier native crash cause is unproven and
the changed harness now passes chain32/live-role48/warehouse15 with exact prior
ordered checks, natural unassisted closure, preservation and delayed zero native
audit. This verifies that candidate gate, not full Slice4be acceptance or a native
crash cause. Complete Run's remaining coverage and observation integration stay open.
Static metrics/28 caps remain unchanged; three schemas/380 parses pass.

Two entry02 full chains fail at the same native projection-rebuild boundary.
The established same-session diagnostic passes35/35 with tracing and35/35 without;
its new Full option retains all ordered live-role assertions and passes48/48
untraced. All three controls retain prior ordered checks, close normally, preserve
settings/packages/reports and pass delayed zero native audits. They add no control,
wording, observation or runtime change and do not explain the native crash.
Investigate the preceding Admin/source-creation context before another broad chain;
standalone48 does not establish chain acceptance. Exact receipts are in the
Complete Run integration record.
Static metrics and28 caps remain unchanged, with three schemas/379 parses passing
for the diagnostic-only Full option; no runtime fix or rebuild is claimed.

The typed Complete Run entry guard now suppresses loading/busy entry and retains
the outer action across yields. Unpromoted entry02 passes185/185, preserving all
169 prior passes and fixing16 failures. Three reviewed captures show unchanged
checked-in staging/message for suppressed entry and retained outer success for
the nested case. Shared42/five compiles, preservation, normal closure/delayed zero
audit pass. Cold build adds one helper and changes only the form; static accounts
for one module/procedure and25 lines, with unchanged28 caps/9/45 calls and three
schemas/379 parses passing. No caption, control or observation is added.

Test-only error/recovery expansion passes206/206 on unchanged entry02, retaining
all185 prior ordered passes. The actual handler propagates all five original
error fields and restores guards; boundary state and exact inputs are preserved.
A separate click completes once without reopening/resetting flags. Two new
captures were reviewed: fault retains READY rows and the pending saving message;
recovery shows COMPLETE rows and success. This is not new operator error
presentation. Check In629 also retains every prior ordered pass. Both gates pass
shared42/five compiles, preservation, natural shutdown and delayed zero native
audits. Static metrics/caps remain unchanged, with three schemas/379 parses.
Same-candidate smoke86/layout18 pairs pass; six images are byte-identical to prior
reviewed captures. Chain acceptance fails after a native Excel crash during
canonical projection rebuild: warehouse15 PASS, live-role32 PASS/1 harness failure,
chain5 PASS/1 harness failure. Assisted fixture cleanup preserves saved bytes and
restores settings/reports/packages. This is not product RED or desktop error5;
investigate before a new chain attempt. Closed-book/worksheet interruption and
partial-write evidence remain pending; Complete Run is still untracked.

Architecture's D18 Complete Run clarification requires loading/busy/nested entry
to leave owner staging, inventory and the active action's message untouched. A
normal outer action retains its guard through yielding work, restores prior flags
and reports its own result. Test the actual handler and recursive entry at the
real pending UI yield before a runtime correction. Unchanged continuation01 yields
169 PASS/16 FAIL/185, retaining all150 prior ordered PASS results. Loading/busy
entry consumes inventory; nested entry reaches the owner twice and replaces the
successful result with a Check In refusal, while consuming input once. Three
new captures were reviewed. Shared42/five compiles, preservation, natural closure/
delayed zero audit and unchanged static metrics/28 caps, three schemas/379 parses
pass. Correction/GREEN is recorded above; forced-error/closed-book/partial-write
evidence remains pending. No observation/control/caption/catalog entry or acceptance
was added by the RED expansion.

On unchanged complete-continuation01, Check In629/629 and packaged smoke86/86
retain all prior ordered PASS results. Layout retains18 requested size/page pairs,
six activated/maximized pages, five native transitions and two actual sizes.
All six PNGs exactly match the prior reviewed empty-form captures. Pins/settings/
tracked reports, normal shutdown and delayed zero native audits pass. Check In
captures were regenerated but not additionally reviewed. Same-candidate full-chain32/
live-role48/warehouse creation15 also retain all prior ordered PASS results, with
restored settings/reports, preserved pins, closed Excel and delayed zero native
audit. Populated scrolling/multiline and full acceptance remain open. This is
evidence-only verification, with no new runtime or contract.

Unpromoted complete-continuation01 passes150/150 through the actual Complete Run
handler and true owner-entry probes. Existing captured-context/Core capability
checks now continue after the pending UI yield and through selected-Process Check
In reads. All six sign-out/permission interruptions preserve boundary owner state,
projection and exact input balances; the pending-yield cases never enter the owner.
The existing context/permission refusal messages are legible in six reviewed
captures. Shared42/five compiles, preservation, normal closure/delayed zero audit
pass. Cold build changes three of283 components; static adds one method/nine lines
in the small action class, with28 unchanged oversized caps, unchanged9/45 calls
and three schemas/378 parses passing. No control, wording, catalog entry or
observation is added. Closed-book/reentry/partial-write
evidence and full acceptance remain pending.

On unchanged complete-binding01, the actual handler's six sign-out/capability-loss
interruptions yield126 PASS/24 FAIL/150 with all89 prior ordered checks preserved.
After the real pending UI yield or AvailableQuantity/EntityKind reads, completion
still changes owner staging and its displayed projection before writer refusal.
Exact input balances remain unchanged. Six new captures, shared42/five compiles,
fixture/settings/package preservation, unassisted closure/delayed zero audit and
static three schemas/378 parses pass. D18/D-NAS require the captured context and
existing Core capability checks to continue across those boundaries; no new
control/catalog/permission or rollback contract is introduced. Correction/GREEN is
recorded above;
closed-workbook entry, reentrancy and partial-submission evidence remain pending.
See `tests/integration/plan022_slice4be_production_complete_results.md`.

Complete Run now uses the existing captured-binding guard before staging or owner
entry in either branch. Its actual handler previously reached the owner after
target/session/sign-out changes and consumed input after session replacement:
RED80 PASS/9 FAIL/89 retains all68 prior checks. New unpromoted complete-binding01
passes89/89 with unchanged staging/input balances for those three reusable cases.
The existing message is `Session, warehouse, or captured workbook changed. Reopen
Production before editing the draft.` Three new refusal captures, shared42/five
compiles, preservation, unassisted closure and delayed zero audits pass. Cold
startup/five compiles change only frmProduction among283 components. Static
metrics/28 caps are unchanged; three schemas/377 parses pass. No control or tracking
catalog entry is added. New-hash smoke86 and layout18 requested pairs/six activated
pages/two actual sizes pass; all six PNGs exactly match reviewed empty-form captures.
Preservation/closure/delayed audits pass. New-hash full-chain32/live-role48/warehouse
creation15 also preserve all prior ordered PASS results and pass restoration,
pin preservation, closed Excel and delayed audit. Later yields, closed-workbook
entry, partial submissions, new-hash Check In and full acceptance
remain open. Exact evidence is in
`tests/integration/plan022_slice4be_production_complete_results.md`.

Unchanged complete-selection01 passes smoke86/86, full-chain32/32, live-role48/48
and warehouse creation15/15, retaining prior ordered PASS results. Layout covers
18 requested size/page pairs, six activated/maximized pages and two actual sizes;
all six new captures were individually reviewed with representative geometry
preserved. Settings/packages/tracked reports are preserved or restored, Excel
closed and delayed native audits zero. These empty Run List/Settings views do not
close populated scrolling or multiline acceptance. Exact controllers/times are in
`tests/integration/plan022_slice4be_production_complete_results.md`. No tracking
control or contract changes here; interruption/partial-submission tests, Complete
Run observations and full human/NAS acceptance remain open.

Unchanged complete-selection01 preserves all629 Check In checks and expands the
completion gate to68/68, retaining its59 prior checks. The selected Process alone
completes and creates output while the second remains unallocated and the batch
incomplete. Shared42/five compiles, preservation, normal closure/delayed zero
audits and static three schemas/377 parses pass. Three completion captures were
reviewed; the second output row is only partly visible in the populated capture.
Scrolling/usability and full populated layout remain unverified. This test-only
checkpoint adds no tracking control or new runtime behavior. The broader gates
subsequently passed above; remaining completion observations stay open.

Complete Run's actual packaged handler on activity03 consumed inventory with no
Process selected (55 PASS/4 FAIL). Under existing D15, complete-selection01 now
refuses before note/output staging with `Choose one Process before Complete Run.`
and removes the whole-run fallback. Selected completion and unselected preservation
pass59/59; both captures, shared42/five instrumented compiles, new-candidate pins,
normal closure/delayed zero audit and separate cold startup/five compiles pass.
Only frmProduction changes among283 packaged components. No tracking control is
added. The newer checkpoint adds a multi-Process case and Check In regression;
the broader gates subsequently passed above. Historical activity03 evidence alone does not establish new-candidate acceptance.
Static evidence has one fewer runtime line and unchanged procedure/dynamic-call
counts; three schemas/377 parses and28 non-growing module caps pass.

Unchanged activity03 passes629/629, preserving525 prior ordered checks and adding
104 for four more owner refusals and unreadable-policy recovery in both staging
modes. Actual Viewer Refresh displays policy unavailability; after recovery in
the same live session, actual Stop and ordinary-reader Evaluate retain incomplete
evidence without inventing the missing STAGED result. Existing owner messages,
identity/custom staging, guards and authority are preserved. Ten new captures,
shared42/five compiles, unassisted closure/delayed zero audit and unchanged static
metrics/three schemas/376 parses pass. This is verification only. Remaining Run
controls, multiline/layout and full human/NAS acceptance remain open. Complete
Run's unselected whole-run fallback was subsequently proven and corrected above;
it is not an accepted alternative workflow.

Unchanged activity03 passes525/525, retaining all434 prior checks and adding91.
After actual Check In/REQUESTED, a valid external policy change or blocked terminal
Activity write preserves owner success and shows the exact notice in both staging
modes. Only REQUESTED remains; the recording automatically closes Incomplete.
Actual publication, expectation and Evaluate handlers show incomplete evidence
for all four runs to an ordinary reader, without invented completion or Domain
sources. Eight new captures, shared42/five compiles, preservation, normal cleanup
and delayed zero audit pass. Static metrics stay unchanged; three schemas/376
parses pass. This adds verification under existing D18, with no new runtime
behavior or product RED. The newer checkpoint above adds recovery and refusal
evidence; remaining controls, layout and full release acceptance remain open.

Test-only policy expansion on unchanged activity03 passes434/434, retaining229
earlier checks and adding205. Collection off, valid older catalog24 policy,
malformed policy and an unavailable Activity store preserve permitted owner
results and permission denial in reusable/worksheet staging. Exact notices,
identity/custom columns, no false/fallback/redirected records, policy non-repair,
guards and byte preservation pass. Six new captures were reviewed; shared42/five
compiles, normal cleanup/delayed zero audit, unchanged static runtime metrics and
three schemas/375 parses pass. No new runtime correction or new RED is claimed.
That initial-policy checkpoint did not cover post-REQUESTED interruptions;
the newer bounded verification is recorded above. Wider acceptance stays open.

Unchanged activity03 passes reusable91/91 and worksheet101/101 Check In path checks
after respective missing-pair RED49/1 and54/1 on routed01. Each prepares prerequisites
before recording one actual Check In in separate guide-source and observed runs.
Owner/identity/custom-column checks, Admin publication, exact REQUESTED/STAGED detail,
ordinary-reader evaluation and all three paired views pass. CommandCompleted
concludes; SourceEventsApplied remains incomplete. All RED identities/prior PASS
checks, shared42/five compiles, preservation, normal cleanup and delayed zero audits
pass. Twelve captures were reviewed; long Production values still clip. Static
runtime metrics remain unchanged with three schemas/374 parses. This is bounded
control evidence, not full workflow, multiline/layout, human or NAS acceptance.
Wider policy/store-fault and remaining Run controls remain open.
The shared Load Recipe path regression retains87/87 on activity03 with exact prior
order, five compiles, preservation, unassisted closure and delayed zero audit.

Earlier permission checkpoint: activity03 corrects CHECK-IN-PERMISSION-WORDING-01 through the
actual Check In handler: RED226/3 becomes229/229 GREEN, retaining all193 earlier
checks. Both staging modes preserve the original permission message and record
REQUESTED/DENIED under the captured reader actor. Tracking unavailability retains
denial plus notice with no owner entry or false records. Two RED and three GREEN
captures were reviewed, including the prior successful Check In plus warning.
Cold startup/five compiles, one changed component/282 preserved, static
290/6175/135522 with only three added lines, smoke86 and layout18 pass. The six
layout PNGs match reviewed activity02 images exactly. Full chain32, live-role48,
Create Warehouse15 and owner/interruption404 also pass with exact prior results,
preservation, unassisted shutdown and delayed zero audits. Three further owner
captures were reviewed. Earlier212 native-closure/157 routed evidence below is
activity02; broader policy/store-fault, Action Path and human acceptance stay open.

Current test expansion: native closure212/212 after RED149/63 and owner/interruption
baseline404/404, retaining all140/260 respective prior non-observation checks.
Nine/18 obsolete no-record assertions are explicitly replaced with exact journal
checks. Sign-out retains REQUESTED only; same-context permission/workbook loss
records REQUESTED/FAILED. Five compiles/shared42, preservation, unassisted closure
and delayed zero audits pass. Routed157/157 retains101 prior non-observation checks
while replacing seven obsolete observations. It covers successful routed staging,
both source-read interruptions and two additional native closures. Seven total
captures were reviewed; long-value layout and human acceptance remain open.
The former substring permission assertion missed the changed wording. The newer
exact-message tests above protect its restoration without changing DENIED semantics.

Unpromoted activity02 implements catalog25 `PRODUCTION_RUN_CHECK_IN` and its actual
click-handler observation. The owner returns this attempt's explicit local outcome;
previous checked state and status text do not supply success. Reusable/worksheet
success, refusal after success, missing selection, nesting/loading and missing
columns pass the focused193-check gate after RED127/60 and warning RED192/1. All127 prior catalog
definitions remain identical; only STAGED is a positive terminal, and nonempty
source references are rejected. Button wiring is64/68; this is not release acceptance.
The five changed compiled components preserve278 others. Cold startup/five compiles,
shared42, owner/data preservation and normal cleanup/delayed zero audit pass.
Smoke86 and layout18 requested page/size pairs pass; six empty-surface captures
were individually reviewed. Static290/6175/135519,9/45 calls,190 duplicates and28
non-growing caps pass, with three schemas/374 parses. The new behavior adds five
net runtime lines and removes the superseded single-caller validation-only method.
Remaining policy/fault and recording/publication/reader gates,
populated/long-value and human acceptance remain open. RUN-SCALE-01/RUN-UI-01 remain
pending approval. Expanded owner baselines retain owner/no-redirection protections
while replacing obsolete no-record expectations explicitly.

A real full-chain regression exposed a tracking warning replacing the owner status.
The focused fault test proves the correction preserves both success and warning,
without changing typed outcomes or writing false records. RED/GREEN captures were
reviewed; activity02 layout captures are byte-identical to the six reviewed images.
Activity02 restores full chain32/32, live-role48/48 and Create Warehouse15/15;
fresh smoke86/layout18 and preservation/unassisted cleanup/delayed zero audits pass.
The first candidate's chain failure remains recorded. Broader acceptance is pending.

Pre-implementation RED record:

Architecture v4.11 D18 specifies catalog25 `PRODUCTION_RUN_CHECK_IN`, caption
`Check In`, handler `frmProduction.mBtnManagerCheckIn_Click`, Production Run - List,
owner PRODUCTION_RUN_LOCAL and existing PROD_POST/ADMIN_MAINT permission. STAGED
requires this attempt's owner success and completed local refresh; it is not an
inventory submission or application. REQUESTED, REJECTED, DENIED and FAILED retain
the declared canonical effects and fixed redacted text. Source references are empty.
No runtime wiring or visible acceptance is claimed: runtime remains catalog24,
63/68 buttons; exact-key/custom-column and native-closure baselines remain required.
The new test must exercise actual handlers before implementation. Separate policy,
fault, publication and Action Path reader evidence remains required. This is an
approved-D18 discovered-control refinement, not approval of RUN-SCALE-01/RUN-UI-01.

Focused119-check RED on unchanged routed01 passes77/fails42: only the six missing
attempt/result pairs and their record assertions fail. All35 new independent owner
checks and shared42 pass, including refusal after prior success and exact-key
worksheet/custom-column preservation. Five compiles, package/settings preservation,
normal cleanup and delayed zero native audit pass. No implementation/acceptance is
claimed. The code integration record identifies the final RED and excluded setup run.
Final static metrics/caps remain unchanged; three schemas/374 PowerShell parses pass.

On unchanged runtime `2d49c97b`/frozen routed01, native149/149 retains the earlier59
ordered checks and routed108/108 retains87. Eleven additional real read-return
workbook closures exercise the already-running Check In handler: all eleven
forms survive, reject the captured binding, restore guards and visibly refuse,
with no later reads, form reinitialization, owner/form mutation, redirected
records or saved-byte changes. Five compiles per gate, settings/packages, normal
cleanup and delayed zero audits pass. Three refusal captures and one fresh routed
positive capture were reviewed; long values still clip. The initial144/5 worksheet
comparison incorrectly included the closed worksheet; separating surviving form
controls from saved-byte checks proves149/149 without a runtime correction.
Static metrics are unchanged and373 PowerShell parses pass. Catalog24/63-of68
button wiring and Architecture D18 remain unchanged. Check In observations,
populated-layout, human and broader reusable acceptance remain open.

Unpromoted routed01 turns the protecting87-check RED85/2 into87/87 GREEN with every
ordered check/prior PASS, shared42 and all four real interruptions retained. A typed
helper checks captured context/current permission immediately after each upstream
read, before another read or diagnostics. Original quantity-read order, tolerance,
selected-Process scope and messages are preserved. Five compiles, preservation,
normal cleanup and delayed zero native audit pass. Build changes only two modules
and preserves281/283 components; static caps/call/duplicate metrics pass. A fresh
reviewed positive capture retains long-value clipping. Original278 and native-entry59
retain every ordered PASS, shared42/five compiles, preservation, normal cleanup and
delayed zero audits. Three fresh principal captures were reviewed; two native
receipts again show natural dismissal, with no hidden handler invoked.
Smoke retains all86 ordered checks and
both native unassisted exits. Layout retains18 requested size/page pairs, six
activated/maximized pages and six individually reviewed empty-surface captures;
minimum/default clamp to the same actual size. Both gates preserve settings and
packages and pass delayed zero native audits. The first chain attempt is excluded after an
Excel native crash during projection rebuilding; assisted recovery closure restored
settings/reports and preserved saved fixture/package bytes. It is not desktop
error5 or behavioral RED. A bounded untraced projection diagnostic then passes35/35;
the subsequent unchanged-candidate chain retains32/32, live roles48/48 and Create
Warehouse15/15 with normal cleanup, preservation and delayed zero native audit.
The earlier native crash remains unexplained; no native runtime repair is claimed.
Run-local retains exact503 identities,445 PASS/58 known Scale failures,33 owner
cases/shared42 and seven real native post-close handler invocations. Five compiles,
preservation, unassisted cleanup and delayed zero audit pass. Worksheet retains
257/257 ordered PASS with the same preservation/compile/cleanup/audit gates.
Architecture D18, catalog24 and63/68 button wiring are unchanged; Check In
observations and broader reusable/human acceptance remain open. Native read-closure
coverage is recorded in the current checkpoint above.

On frozen guards02, the new actual-handler routed gate is85 PASS/2 FAIL/87,
retaining shared42 and five compiles. Two real upstream outputs are produced
through saved/released definitions and actual completion handlers. Sign-out or
same-session permission loss after the first upstream read still permits a second
read attempt; interruption after the second read passes. Boundary state, refusal,
guards, activity records, authority/operator/package bytes and settings are
preserved, with normal closure and delayed zero native audit. Architecture D18
already requires an immediate continuation check. Routed01 fixes this loop above;
the existing278 GREEN and catalog24/63-of68 button coverage remain distinct.
One reviewed positive routed capture shows both exact keys, with long values
clipped; it is not refusal-specific or human acceptance. Native closed-workbook
entry separately passes59/59 with shared42/five compiles, preservation, normal
cleanup and delayed zero native audit. Both forms naturally dismiss on captured
workbook closure; the decoy stays open. No post-dismissal handler is invoked or
claimed. Read-return closure and Check In observations remain pending. Exact RED
and excluded fixture diagnostics are in the Check In integration record.

Unpromoted guards02 passes278/278 packaged Check In checks after RED219/59,
retaining every prior ordered check/PASS and shared42. Current Production/Admin
permission is required before owner entry; sign-out and same-session capability
loss at the nine protected read returns stop further reads/changes and visibly
refuse continuation. Guards restore, while earlier completed local changes are
retained. No Check In observation is registered. Five compiles, preserved authority,
operator/package bytes and settings, normal closure and delayed zero native audit
pass. Three reviewed principal captures retain selection guidance and heading
alignment; long values still clip and refusal-specific captures remain pending.
Routed upstream-input and closed-workbook interruptions, observation outcomes,
full populated layout and human acceptance remain open. Architecture D18 is
unchanged; this implements its existing rule for the tested boundaries.
The allocation total is read after live inventory reads, preserving the original
validation order. Guards01 and the corrected guards02 each pass278/278; their
exact build/regression evidence remains distinguished in the integration record.
Guards02 also retains chain32/32, live roles48/48, Create Warehouse15/15,
smoke86/86 and six-page geometry/native transitions with preservation, normal
closure and delayed zero native audits. Six geometry captures were reviewed;
minimum/default are clamped to the same actual size. Populated acceptance remains open.
Guards02 retains all503 ordered Run-local results:445 PASS/58 unchanged known Scale
failures,33 owner cases and seven native closed-workbook handler receipts, with
preservation, normal cleanup and delayed zero audit. The Scale failures remain open.
Its worksheet-owner regression retains257/257 ordered checks with five compiles,
preservation, normal cleanup and delayed zero audit.

Packaged Check In remains unobserved. On unchanged correctness03, the115-check
baseline preserves all103 prior passes but exposes seven permission failures:
the real handler enters its owner and changes reusable/worksheet state for a
current-context user without Production/Admin permission. Nine real read-return
sign-out cases expand this to187 checks,154 PASS/33 FAIL, retaining prior ordered
results. D18 already requires current permission and post-yield context checks;
these tests enforce that contract rather than establish a new capability or
activity catalog entry. The final278-check expansion is219 PASS/59 FAIL: all18
real read-return interruptions (sign-out and capability loss with the same signed-in
context) are proved, with authorization bytes restored and prior passes retained.
The integration above resolves those59 failures; routed-input and closed-workbook
interruption cases and observation acceptance are not established by this fixture.

Unpromoted correctness01 passes94/94 after expanded RED73/21, retaining prior
ordered checks and passes. Existing Check In now requires a selected reusable
Process, refuses stale context, suppresses loading/nested entry, preserves exact
worksheet identity/custom values and rejects missing keys/required Check headers.
The selection guidance is "Choose one Process before Check In." Cold startup,
five compiles, preservation, normal closure and delayed zero audits pass. Three
principal captures exposed worksheet values beneath the wrong headings. Expanded
actual-handler RED101 PASS/2 FAIL becomes103/103 on unpromoted correctness02,
retaining all94 earlier passes and protecting exact identity from both the Domain
read and a local inventory projection. The six managed values now match their
nine-column headings; unavailable Type/Process/source context stays blank. Three
new captures confirm that alignment and Process guidance; long values still clip.
No new catalog registration, observation, full populated-layout, native reusable
or human acceptance is claimed. Correctness01 also retains503 ordered Run results
(445 PASS/58 known Scale failures); that gate is not attributed to correctness02.
Correctness02 retains257/257 shared worksheet checks. Correctness03 changes only
the two-batch test helper to select a real exact key instead of supplying a blank
identity; fresh chain32/32, live roles48/48 and Create Warehouse15/15 pass in prior
order with preservation and delayed zero audit. Full reusable171/replay37 remains
separate and unresolved.
Correctness03 also passes packaged smoke86/86 and six-page layout checks (18
requested size/page pairs and six maximized pages), with six individually reviewed
empty-form captures and delayed zero audits. Populated long-value clipping remains
open; these records do not grant human acceptance.

Check In remains unobserved and unaccepted. Architecture v4.11 D18 now explicitly
applies its existing D14/D15/D18 prerequisites: require one selected reusable
Process, suppress loading/nested entry, retain exact selected System_Key and
preserve Inventory Check unknown values/formulas as well as headers. The catalog24
algorithm-preservation wording grants no conflicting exception. Test the actual
packaged Check In handler before implementation; no new catalog entry, runtime
behavior or visible wording is implemented by this clarification.

Focused packaged baseline:58 PASS/6 FAIL/64 unique, with all42 prior shared checks
retained in exact order. Check In reaches the real worksheet write but fails to
retain the selected exact key, unknown value and formula. Reusable no-selection,
loading and busy cases also fail. Five compiles, canonical inventory/settings/
package/operator preservation, normal closure and delayed zero audit pass. Static
metrics remain unchanged; three schemas and369 tooling parses pass. The code
integration record `plan022_slice4be_production_check_in_results.md` distinguishes
the final RED from earlier fixture failures. No Check In acceptance is claimed.

Independent reusable Apply paths pass104/104 on unchanged allocate01 after
refresh01 RED47 PASS/one missing original pair. Separate guide-source and observed
recordings each use List Apply, explicit List stock reselection, then Tree Apply;
reselection preserves the owner and no hidden restaging occurs between buttons.
Actual owners, publication, selected Event Detail, explicit guide intent and the
independent reader's How-To/Diagnostic/Compare views pass. Two ordered matches
with no extras conclude local commands only; inventory application is incomplete.
All48 RED relative-order identities/47 passes and42 shared GREEN checks survive.
Seven captures reviewed, five compiles, preservation, normal closure, delayed zero
audits and unchanged static metrics pass. Tree is visibly empty for the reusable
fixture and retains overlapping headers; this does not establish populated Tree,
long-scroll or human acceptance. Shared Refresh paths retain167/167 in exact prior
order on this candidate, with five compiles, preservation, normal closure and a
delayed zero audit. Reviewed comparison/scroll captures retain five matches, no
extras and the local-only conclusion. Remaining release acceptance stays open.

Unpromoted allocate01 integrates the two existing Apply handlers under unchanged
D18: eight Run handlers,63/68 constructed buttons. Worksheet checks retain all
prior identities/order/passes and improve112 missing observations:268/268 approved
checks pass. Four proposed RUN-UI-01 message assertions remain failed/unapproved;
the existing wording and partial local effects are preserved. Cold startup,
five compiles, preservation, normal closure and delayed zero audit pass. Stock
passes138/138; read-interruption142/146, policy213/218 and fault232/245 retain only
known Scale failures, with every prior ordered identity/pass preserved. Refill
diagnosis proves the empty palette invokes no allocation owner and correctly
records REQUESTED then REJECTED. Correcting the former STAGED test expectation
yields focused RED54/8 to GREEN62/62; no runtime change or no-local-effect claim.
Static289/6171/135434 retains9/45 dynamic calls,190 duplicate candidates and28
non-growing caps; three schemas and368 parses pass. Run-local503 passes445 with58
known Scale failures, preserving every prior ordered identity/pass and improving
156 Apply checks. All33 owner cases,42 shared checks and seven actual native
workbook-close handlers pass; five compiles, preservation, unassisted closure and
delayed zero audit pass. Independent Apply paths are recorded above; layout and
broader acceptance remain pending. RUN-SCALE-01 is unapproved; this is not full
reusable171/replay37 acceptance.

Expanded conversion/later-inventory interruption coverage moves172 PASS/64 FAIL
to232 PASS/4 known Scale FAIL on unchanged allocate01. All146 original relative-
order results survive the expanded RED; all236 identities/order and prior passes
survive GREEN. All108 Apply checks pass across12 actual-return cases, with real
differing-UOM definitions saved/released through their owners. Five compiles,
preservation, normal closure and delayed zero audit pass. No further runtime edit.

Shared Ingredients Assignment safety retains 789/789 in exact prior order on
refresh01 after a test-fixture correction. The original older-policy fixture left
catalog24 Run rows in a declared catalog22 policy, which the strict reader correctly
rejected. The corrected fixture retains exactly 109 registered controls; every
assertion remains unchanged. Five compiles, preservation, normal closure, delayed
zero audit and static checks pass. The native form dismisses at workbook closure;
no closed-form Save click is claimed. The focused companion retains 349/349 with
exact prior order, five compiles, preservation, normal closure and delayed zero
audit. Broader acceptance remains pending. Runtime behavior, wording, layout and
architecture are unchanged.

Independent Refresh paths pass 167/167 on unchanged refresh01, following frozen
load03 RED of 49 passes and one missing original Refresh pair. Separate recordings
each perform both reusable Refresh commands, Clear Run, then both worksheet
Refresh commands without hidden staging between clicks. Actual owner results,
cumulative captured reads, original records and selected Event Detail pass.
Explicit guide intent and the independent reader's How-To/Diagnostic/Compare views
retain exact provenance and order. Five matches with no extras prove local command
completion only; source application remains incomplete. Six captures reviewed;
five compiles, preservation, normal closure, delayed zero audit and unchanged
static metrics pass. Shared Load and Clear paths retain 87/87 and 102/102 on the
same candidate, including exact prior order, five compiles, preservation, normal
closure and delayed zero audits. Broader acceptance remains required. This
introduces no runtime or architectural change.

Unpromoted `validation-production-run-refresh-01` integrates Loader Refresh and
Manager Refresh under unchanged D18, bringing constructed-button wiring to61/68.
The expanded worksheet-owner gate moves201 PASS/56 FAIL to257/257 GREEN, retaining
all prior identities/order/PASS. Eight new real-return interruption cases cover
the local read-model, recipe lists, inventory picker and default location. Current
messages and the distinct Loader/Manager sequences remain; a false local owner
records FAILED, and a completed local refresh does not assert source freshness.
Cold startup, five compiles, preservation, normal cleanup and delayed zero audits
pass. Static is287/6166/135351 with9/45 calls,190 duplicates,28 non-growing caps,
three schemas and368 tooling parses; the form shrinks34 lines. Reusable read-return
checks are132 PASS/14 known FAIL: all36 Refresh and36 Load checks pass, with prior
ordered identities/PASS preserved and16 Refresh improvements. Five compiles,
preservation, normal cleanup and delayed zero audit pass. Permission218 is203/15
and fault245 is206/39: prior ordered identities/PASS survive, with36 Refresh
improvements and five compiles/preservation/normal cleanup/delayed zero audits.
Reusable503 retains289 PASS/214 known FAIL, with20 Refresh improvements and every
prior ordered identity/PASS preserved. All33 owner cases,42 shared checks and all
seven actual native workbook-close handlers pass. Five compiles, preservation,
normal closure and delayed zero audit pass. The independent Refresh path result is
recorded above; broader acceptance remains pending.

Independent Load Action Paths pass87/87 on unchanged load03. The preserved clear01
negative control passes47 checks and fails only the missing original Load pair.
Separate recordings each perform the actual Load with released selection/scale
and prior local preparation established before recording. Publication, selected
Event Detail, explicit guide expectation, independent reader and all three views
pass. One STAGED match concludes local command completion; source application
remains incomplete. Six reviewed captures show the prerequisite, replacement effect
and local-only conclusion. Five compiles, preservation, normal cleanup and delayed
zero Excel audits pass; static metrics remain unchanged. Populated-layout and
human acceptance remain open. Exact evidence is in the Run integration record.

The shared Clear path regression also passes102/102 on load03 in exact prior
order, including five compiles, preserved evidence/settings/packages, normal
closure and a delayed zero Excel audit. No runtime behavior changes in this checkpoint.

Unpromoted `validation-production-run-load-03` integrates Load Recipe under the
existing D18 contract, bringing constructed-button wiring to59/68. All36 Load
read-return interruption checks pass:146 checks retain116 PASS/30 known FAIL on
the final candidate. The reusable503 gate is269 PASS/234 known FAIL, retaining
all prior identities/order/PASS and adding73 Load/binding checks. All58 Load
checks and all33 owning cases pass. Seven native forms survive workbook closure;
all seven actual handlers refuse the stale binding without owner mutation or
redirected activity. A shared entry guard also protects Scale, both Refresh and
both Apply controls; their observations remain unintegrated. This fixes an exposed
Scale gap previously hidden when Excel dismissed its form, without changing its
algorithm or the pending worksheet Scale decision.

Permission218 is193 PASS/25 known FAIL; fault245 is180 PASS/65 known FAIL. All
previous identities/order/PASS survive; five and14 Load checks become GREEN.
Five compiles, preservation, normal cleanup and delayed zero audits pass for
these accepted gates. One earlier permission fixture attempt is excluded after
a native ntdll c0000028 crash during Admin Seed; settings/packages were preserved
and the owned restart closed. The native cause remains unresolved.

Final load03 regressions retain Clear169 at145 PASS/24 known FAIL, Tree232 at
232/232 GREEN, and stock138 at82 PASS/56 known FAIL. Every prior ordered identity
and result survives, with five compiles, preservation, normal cleanup and delayed
zero Excel audits. These results do not close populated-layout or human acceptance.

The build changes three existing components and adds two typed helpers while274
compiled components remain unchanged. Static is286/6165/135319,9/45 calls,190
duplicates and28 non-growing caps; three schemas and368 tooling parses pass.
The form shrinks five lines and reusable-run module38 lines. Remaining Run
observation integration and broad release/layout/
live-role/full reusable/human acceptance remain open. Scale/UI proposals remain
unapproved; no new normative behavior is introduced.

Clear Action Paths now pass102/102 on the same unpromoted clear01 packages.
The preceding presentation01 negative control passes47 checks and fails only
the missing original Clear observation pair. Independent source and observed
recordings each invoke Clear twice: first the prepared reusable run, then the
already prepared worksheet staging, without setup between clicks. Publication,
selected Event Detail, explicit expectations and an independent reader's How-To,
Diagnostic and Compare both pass. Two matched STAGED actions conclude local
command completion; SourceEventsApplied remains incomplete. These observations
do not distinguish the two branches. Six principal captures were reviewed; the
authored prerequisite and diagnostic limitation are visible. Existing input and
selection retention and long Event Detail coverage viewport limits remain.
Five compiles, preservation, normal cleanup and delayed zero Excel audit pass.
Static/runtime metrics and coverage58/68 are unchanged. This test/evidence
checkpoint changes no D18 contract and does not establish human acceptance.

The modified shared harness also retains94/94 Tree Action Path checks in exact
prior order on clear01, with five compiles, preservation, normal cleanup and
delayed zero Excel audit. RUN-TREE-LAYOUT-01 remains unresolved.

Unpromoted `validation-production-run-clear-01` observes Clear Run through its
actual handler and retains its existing reusable/worksheet owners and messages.
The169-check worksheet-owner gate moves115 PASS/54 FAIL to145 PASS/24 known
Refresh observation FAIL, preserving every prior identity/order/PASS. All73 Clear
checks pass, including33 notification/picker/default-location interruption checks.
Missing surfaces cannot complete or retarget Clear; authorized cleanup retains
its local effects, unknown inventory columns/formulas and exact System_Key.
Five compiles, preservation, normal cleanup and delayed zero Excel audit pass.
Wiring is58/68; remaining Run integration, full reusable acceptance,
remaining Action Paths and broad release/layout/human acceptance remain open.
The build changes only the form and a typed coordinator, preserving275 existing
compiled components. RUN-SCALE-01 and RUN-UI-01 remain unapproved.

Clear also passes denied/optional/unavailable tracking and exception/nested-click
checks: policy218 is188 PASS/30 known FAIL and fault245 is166 PASS/79 known FAIL.
All previous identities/order/PASS survive; all18 improvements are Clear checks.
Five compiles, preservation, normal cleanup and delayed zero Excel audit pass.
Static has no dynamic-call, duplicate or oversized-cap regression; feature growth
is1 component/3 procedures/65 lines, with the form three lines smaller.

Reusable503 retains every prior identity/order/PASS, adding18 Clear GREEN checks:
196 PASS/307 known FAIL. All33 owner cases,42 shared GREEN checks and seven native
close receipts survive, with five compiles, preservation, normal cleanup and a
delayed zero Excel audit. This bounded regression does not close the separate
full reusable native-failure or broad acceptance gates.

Clear01 additionally retains232/232 Tree presentation checks in exact order;
five compiles, preservation, normal cleanup and delayed zero audit pass. This
does not resolve RUN-TREE-LAYOUT-01 or establish new human acceptance.

The preceding presentation01 candidate passes94/94 independent Tree Action Path checks:
two actual-handler recordings, exact publication/Event Detail, authored intent,
reader evaluation and How-To/Diagnostic/Compare both. Both actions match with
zero extras; local completion concludes while source-event application remains
incomplete. Five compiles, preservation, normal cleanup and delayed zero Excel
audit pass. Six reviewed captures show the two steps and local-only conclusion.
RUN-TREE-LAYOUT-01 remains open: System_Key/Inventory Item headings visibly overlap
in the populated experimental Tree, and long synthetic row text truncates. Require
an actual-form geometry test before a repair/acceptance claim. Event Detail's long
coverage text also exceeds its initial viewport. No runtime/layout change or
human acceptance is implied; coverage stays57/68.

The shared path harness also retains90/90 existing Close checks in exact order
on presentation01, including both closing gestures, separate recordings and
reader views. Five compiles, preservation, normal closure and delayed zero audit
pass. Two reviewed Close path captures show both steps/two matches/zero extras;
the last long identity line has a viewport limit. No runtime change is introduced.

Latest unpromoted `validation-production-run-presentation-01` integrates Expand/
Collapse under the approved D18 contract. The focused actual-handler gate moves
100 PASS/132 FAIL to232/232 GREEN with all identities/order and prior PASS retained.
Existing tree shapes/messages, guards, paired redacted events and preservation
pass; five compiles, normal closure and delayed zero Excel audit pass. Constructed
button wiring is57/68; seven other catalog24 Run buttons remain unintegrated.
Policy218 now has183 PASS/35 known FAIL and fault245 has153 PASS/92 known FAIL;
all prior identities/order/PASS survive, with ten and26 Tree checks newly GREEN.
Denied/optional/unavailable tracking and owner exceptions/nesting pass for this
pair, with five compiles, preservation, normal cleanup and delayed zero audits.
Independent Action Paths, broader regression and visible acceptance remain
separate gates. Tree stays experimental under D15. No new
workflow or Scale/message proposal is approved by these tests.

The candidate also preserves all503 reusable baseline results (178 PASS/325 known
FAIL), all33 owner cases and seven native-close receipts. Five compiles, package/
settings preservation, normal cleanup and delayed zero Excel audit pass. Separate
full reusable acceptance and paths for the remaining Run controls remain open.

RUN-SCALE-01, approved2026-10-11: for Apply Scale with Designs enabled and no
loaded reusable run, show "Load a released recipe before applying scale." and
record REJECTED after normal context/capability checks, with no worksheet-owner
read or local staging change. Existing Load Recipe then Apply Scale provides the
released Process/Recipe path. Loaded reusable scaling and Designs-disabled
behavior retain existing rules. Architecture v4.11 D18 contains the exact approved
exception to branch/message preservation and the required packaged-handler tests.
Approval authorizes implementation; it does not establish runtime acceptance.

Preceding unpromoted candidate `validation-production-run-binding-02` guards the
worksheet Apply Scale owner. Nine actual-handler cases move120 PASS/65 FAIL to
122 PASS/63 FAIL across185 identical checks: two retargeting checks become GREEN,
all120 prior PASS checks survive. Admin Settings explicitly enables Designs for
the fixture. Validation, existing partial scaling after an unavailable Design/BOM,
custom columns/formulas/exact identity and canonical-source preservation pass.
Positive Design/BOM rebuild and Designs-disabled behavior remain unverified.
Five compiles, preservation, normal cleanup and delayed zero Excel audits pass.
The63 missing observations keep the overall suite RED; coverage stays55/68.
This enforces existing captured binding/D18; no routing/algorithm change or
RUN-UI-01 approval is inferred. See the Run integration evidence in code.

Binding02 also retains all136 ordered Clear/Refresh results:94 PASS/42 known
observation FAIL, including five prior binding GREEN checks. Five compiles,
preservation, unassisted closure and delayed zero Excel audit pass.

Binding02 also preserves all503 ordered reusable results,178 PASS/325 known FAIL,
all33 owner cases and seven native-close receipts; five compiles, preservation,
normal closure and delayed zero Excel audit pass. Worksheet Scale's Design/BOM
read conflicts with D15's Process/Recipe-only authority when Designs is enabled.
D18 branch preservation is not an exception to D15. Reconcile that authority
explicitly before routing changes; no positive legacy fixture or approval is
inferred from this baseline.

The preceding candidate `validation-production-run-binding-01` prevents
worksheet Clear from entering another workbook/add-in owner when the captured
workbook lacks Production. Seven actual-handler cases expand the owner baseline
to136 checks:89 PASS/47 FAIL before the guard,94 PASS/42 FAIL after. The five binding/
decoy-preservation checks are GREEN and all earlier PASS checks survive;42 missing
observations keep the overall suite RED. Core catalog24/127 definitions and55/68
observed buttons are unchanged. Reusable Clear and ordinary owner cleanup are
unchanged. Five compiles, pins/settings/saved authority, normal closure and delayed
zero Excel audit pass. Broader reusable and release/visible gates remain required.
This enforces existing captured binding/D18; RUN-UI-01 is still unapproved.

The binding candidate preserves the seven-control reusable baseline:178 PASS/
325 FAIL/503 checks, all171 prior PASS checks and exact order retained. Seven
metadata checks now pass due to catalog24; all33 owner cases and seven native-close
receipts pass. Five compiles, preservation, unassisted cleanup and delayed zero
Excel audit pass. The325 existing observation/context failures remain open.

Worksheet owner baseline on catalog24:84 PASS/38 FAIL/122 checks across Loader
Refresh, Manager Refresh and Clear with present/missing local surfaces. Thirty-six
failures are missing observations; two expose Clear resolving an add-in worksheet
when the captured workbook's Production sheet is missing. The ordinary Clear
owner is correctly captured. D18 already requires missing-surface failure and
captured binding; preserve this RED for the guard fix. Both real LOCAL Refresh
results, ordinary cleanup, custom columns/formulas/exact identity and canonical
source preservation pass. Five compiles,42 prior shared GREEN checks, package/
settings preservation, normal closure and delayed zero Excel audit pass. These
are automated owner facts; intercepted notifications do not establish visible
acceptance. No runtime change or new architecture is introduced. Evidence:
`tests/integration/plan022_slice4be_production_run_local_results.md` in code.

The preceding Core-only candidate `validation-production-run-catalog-01` implements
headless Core catalog24 with127 definitions, exact outcomes/defaults, empty-reference
rules and command-completion matching. Core RED492/272 becomes764/764 GREEN with
all prior identities retained; older worksheet catalog regression retains188/188.
The nine Run form handlers are not integrated. Constructed-button observation
coverage remains55/68; worksheet Scale, Run tracking integration, remaining read failures,
paired paths and broader acceptance gates stay open. RUN-UI-01 below is a separate
pending message proposal. The following RED records refer to the frozen catalog23
baseline and do not describe the latest headless Core state.

The new candidate also retains202/202 Settings and349/349 Ingredients Assignment
checks in exact prior order, including five compiles, captured-context guards,
preservation and delayed zero Excel audit. Broader gates and expanded/path evidence
remain open on this candidate; prior catalog23 acceptance is preserved separately.

Architecture D18's Run preparation/allocation refinement specifies catalog24's
nine existing controls, with Core registration but no form integration or layout change yet:

| ControlId suffix (`PRODUCTION_RUN_`) | Caption | Surface | Class | Local positive |
|---|---|---|---|---|
| SCALE | Apply Scale | Production Run - List | Command | STAGED |
| CLEAR | Clear Run | Production Run - List | Command | STAGED |
| LOAD | Load Recipe | Production Run - List | Command | STAGED |
| LOADER_REFRESH | Refresh | Production Run - List | Command | REFRESHED |
| MANAGER_REFRESH | Refresh | Production Run - List | Command | REFRESHED |
| ALLOCATE | Apply | Production Run - List | Command | STAGED |
| TREE_ALLOCATE | Apply | Production Run - Tree | Command | STAGED |
| TREE_EXPAND | Expand | Production Run - Tree | Navigation | PRESENTED |
| TREE_COLLAPSE | Collapse | Production Run - Tree | Navigation | PRESENTED |

Owner is PRODUCTION_RUN_LOCAL; PROD_POST/ADMIN_MAINT and captured-context guards
apply. The two Navigation controls default off. Apply refers to local inventory
allocation. Preserve partial local effects and existing reusable/non-reusable
branches without authorizing legacy fallback or an exception to unknown-column
rules. No source references or inventory-application conclusion are permitted.
Tree remains experimental under D15. Actual-handler RED/GREEN, full owner/policy/
context coverage, paired paths and regressions are pending. Runtime remains
catalog23/118 IDs and55/68 buttons; the unresolved reusable crash remains open.

The Expand/Collapse packaged baseline is now98 PASS/134 expected FAIL in232 unique
checks. Existing tree shapes, palette values and status pass; observations and
loading/context guards remain missing. All42 prior shared checks retain GREEN
order. Five compiles, frozen package pins, preservation, unassisted closure and
delayed zero Excel audit pass. Three fixture attempts are excluded. Runtime/static
metrics remain unchanged; three schemas and356 parses pass. This is the initial
two-handler RED, not nine-control GREEN, visible evidence or human acceptance.
See `tests/integration/plan022_slice4be_production_run_local_results.md` in code.

The seven preparation/read/allocation controls now have packaged reusable RED:
171 PASS/332 expected FAIL/503 unique checks. All33 owner cases and42 prior shared
checks pass; metadata, observations and guards supply RED. Seven measured native
closure boundaries include four surviving actual-handler invocations and three
dismissed surfaces with no invocation. Five compiles, frozen pins, saved/local
preservation, normal closure and delayed zero Excel audit pass. One initial
native-lifetime fixture attempt is excluded; the corrected narrow diagnostic is
separate from this full baseline. Static metrics are unchanged; three schemas and
359 parses pass. Worksheet branches, complete policy/fault/yield coverage, paired
paths and GREEN remain open. No runtime, layout or human-acceptance change.

Supplemental nine-control Core RED is492 PASS/272 expected FAIL/764 checks,
covering catalog/defaults/outcomes/references/terminal rules. Separate packaged
policy RED is173 PASS/45 expected FAIL/218 checks, retaining its initial209
identities/results exactly and adding nine denied owner-entry checks. All29
authorized optional-policy action cases pass. Each gate retains42 shared GREEN
checks, five compiles, frozen pins, preservation, unassisted closure and delayed
zero Excel audit. Runtime/static metrics stay unchanged;361 scripts parse.
Owner faults, yields/nesting, worksheet branches, multi-key allocation and paired
paths remain open. Catalog24 remains specified only; evidence is in the same
Run-local integration record.

The separate owner-exception/nesting gate adds127 PASS/118 expected FAIL/245
checks. All18 actual boundaries, existing exception propagation/local effects and
guard measurements before fixture reset pass. Missing observation facts, repeated
owner entry and nested Load's disturbed result supply RED. Forty-two shared GREEN
checks, five compiles, preservation, normal closure and delayed zero Excel audit
pass. Runtime/static metrics remain unchanged;362 scripts parse. Real-read
failures/yields, worksheet branches, multi-key expansion and paired paths remain.

Real-read sign-out RED adds97 PASS/49 expected FAIL/146 checks, with all11 available
read-return boundaries reached. Continued observed reads/local projection changes,
five additional owner-state changes and absent refusal/original-context tracking
supply RED. Earlier partial effects are not rolled back. Forty-two shared GREEN
checks, five compiles, preservation, unassisted closure and delayed zero Excel
audit pass. One wrong-package probe setup is excluded. Runtime/static metrics
remain unchanged;363 scripts parse. Worksheet/multi-key/remaining read-failure
and paired-path gates remain; no runtime registration or user acceptance changes.

Multi-key stock allocation RED adds82 PASS/56 expected FAIL/138 checks. All eight
List/Tree Apply cases preserve exact keys and quantities: quantity precedence,
percentage expansion, clearing both allocations and over-stock refusal. Only
tracking facts are missing. Forty-two shared GREEN checks, five compiles, pins,
preservation, unassisted closure and delayed zero Excel audit pass. Two fixture
quantity-assumption attempts are excluded. Runtime/static metrics remain unchanged;
365 repository scripts parse. Worksheet branches, remaining read-failure and
paired-path gates stay open; catalog24 remains unimplemented. Exact evidence is
in the Run-local integration record above.

Worksheet allocation RED adds156 PASS/116 expected FAIL/272 checks. Twelve
ordinary List/Tree cases preserve input-source precedence, mirroring, partial
refusal effects, header-based writes, synchronization and overrides. All16 cases
preserve unknown columns/formulas and exact identity. Four missing-table/QUANTITY
cases falsely display success; the other112 failures are missing tracking facts.
Forty-two shared GREEN checks, five compiles, preservation, normal closure and
delayed zero Excel audit pass. Runtime/static metrics stay unchanged;366 repository
scripts parse. Worksheet load/clear/refresh and remaining read/path gates stay open.

RUN-UI-01, approved2026-10-11: the four worksheet unavailable-surface message
checks protect the approved exception to "keep existing operator messages";
the112 tracking failures retain their original approved RED scope.
Required List/Tree Apply text when a required local staging table/column is missing:
"Allocation could not finish: the required local staging table or columns are
unavailable." Keep FAILED observation semantics, no repair and no rollback claim.
Architecture D18 records the exact exception. UI01 now has packaged GREEN276;
broader acceptance remains open (see current evidence above).

Architecture v4.11 D18's Ingredients Assignment refinement is implemented in
unpromoted `validation-production-assignment-01`: catalog23 adds seven buttons
and two deliberate list selections, preserving all earlier definitions and the
existing algorithms. Runtime has118 IDs,55/68 observed constructed Production
buttons, and two newly observed nonbutton handlers. Thirteen buttons and28
nonbutton handlers remain. Exact mappings and unchanged placement are in8.3.

Packaged actual-handler baseline349 and companion789 are GREEN, retaining exact
RED order. The companion's RED was546 PASS/243 FAIL; Core outcomes/references,
actual owning Save boundaries, denied/optional policy, nested entry, partial local
effects and post-read/post-append sign-out now pass. The349 baseline preserves all
nine existing owner behaviors, refusals, binding and saved/local state. Five
instrumented compiles, normal cleanup, package/settings preservation and delayed
Excel audit pass in both runs. Invalid fixture and assisted-cleanup attempts remain
explicitly excluded; VBA automation80010007 is not desktop error5.
Independent Operations cold start and five-package compile also pass with normal
closure, both candidate sets preserved and a clean delayed Excel audit.
Existing worksheet Core188 and full workflow595 pass with exact prior order,
five compiles, unassisted cleanup, preservation and delayed Excel audits.
The full gate's initial582 PASS/13 FAIL identified obsolete catalog22 expectations
and a malformed catalog21 fixture. Test-only correction requires catalog23 and
exact historical controls; all595 then pass on the unchanged candidate. Fourteen
current-catalog expectations are aligned to23/118 IDs; unrun gates remain pending.

Static:280 components,6150 procedures,135006 lines, unchanged9/45 dynamic calls,
190 duplicate bodies and28 non-growing caps; the form shrinks35 lines. Three schemas
validate;354 scripts parse in the refreshed path baseline. Separate twelve-action
guide/observed recordings pass219/219, with exact publication/Event Detail, authored
intent, an independent reader and all three views. Both command completion and
exact Designs application are tested separately; local controls cannot assert
application. Five compiles, preservation, unassisted closure and delayed audit pass.
An exited Excel entry delayed shutdown, then disappeared without intervention;
no repair is claimed. Six reviewed captures show usable viewports, with long text
and the full conclusion heading outside the captured areas; human acceptance is
not implied. Separate Save source-failure paths pass150/150 with actual editor/
Evaluate handlers: incomplete before/after append uncertainty, awaiting confirmed
submission, and concluded exact applied Designs evidence. REQUESTED alone fails
completion. Five compiles, preservation, unassisted closure and delayed audit pass.
Existing worksheet paths139 retain exact prior order with five compiles,
preservation, unassisted closure, delayed audit and six reviewed captures,
including the visible four-step command conclusion. Remaining shared-observation/
reusable regressions and human acceptance remain required. Earlier
worksheet-candidate passes are historical, not proof for this candidate.
Evidence: `tests/integration/plan022_slice4be_production_assignment_results.md`.

Settings202 retains all prior ordered checks on the Assignment candidate,
including the118-control editor, policy validation/authorization, cancelled saves,
Event Detail, Action Path preferences and Admin/Operations Settings reachability.
Five compiles, unassisted closure, preservation and delayed Excel audit pass.
Settings activity also passes506/506, retaining497 prior checks in relative order
and adding exactly nine Assignment older-policy exclusions. Five compiles,
preservation, unassisted closure and delayed audit pass. Seven reviewed Settings
captures show controls/status and staged versus effective preferences; full lists
and preview text extend beyond their viewports. An exited Excel entry cleared
without intervention; no repair or new human acceptance is claimed.

Existing packaged layout, smoke86, full chain32, live roles48 and warehouse
creation15 now retain exact prior checks/geometry on this candidate, with normal
closure, preservation and clean delayed Excel audits. Initial layout activates pages0-4 at
1110x800 and1350x980; the900x700 request clamps to the default. Three empty Run List
captures do not establish populated workflow or show Settings page5. The geometry
helper already aggregates bounds across all pages; activation/capture was the gap.

The extended validator now passes18 requested-size/page pairs and all six maximized
pages, retaining prior representative geometry and native transitions. It verifies
page identity and captures Run List plus Settings. Six captures (four distinct)
show readable Settings regulation/UOM controls and guidance in empty forms.
Minimum remains clamped; populated workflow, interaction and human acceptance are
not implied. Normal closure, preservation and delayed audit pass. Static metrics
remain280/6150/135006,9/45 calls,190 duplicates,28 caps; three schemas and354 parses pass.

Process/Recipe lifecycle615 retains all prior ordered checks, including five
compiles, actual Save/Release/Obsolete actions, exact owning references, faults,
optional tracking and captured-context guards. Unassisted closure, settings/package
preservation and delayed Excel audit pass. No new screenshot or human acceptance
is claimed; remaining shared gates are still open.

Draft designer/Action Path390 retains exact prior order with five compiles,
unassisted closure, preservation and delayed audit. New/Clear/Validate, guards,
optional tracking, the eight-action recording, publication, Event Detail and
authored diagnostic expectations pass. Local completion and Domain application
remain distinct; REQUESTED alone does not conclude. No new screenshots or human
acceptance are supplied by that gate. Exact records are in Assignment evidence.

Native lifecycle cancellation94 retains exact prior order and five compiles.
Actual Process/Recipe Release/Obsolete questions default to No; declining preserves
captured context, drafts/source authority and unknown columns with exact cancelled
facts. Unassisted closure, preservation and delayed audit pass. Four native-dialog
captures are readable; the additional Settings viewport has a partly obscured
lower-right edge/Close area. No full-layout or human acceptance is implied.

Output regulation696 and its separate Action Paths102 retain exact prior ordered
checks and five compiles each. Actual Apply/Clear behavior, owner facts, refusals,
optional tracking and captured-context guards pass. Independent four-command
guide/observed recordings retain publication, Event Detail, authored expectations
and all three views. Local completion does not assert Domain application.
Both gates close without intervention, preserve settings/packages and pass delayed
Excel audits. Three regulation and seven path captures are reviewed; the scrolled
conclusion shows four matches and zero additional actions. Long Event Detail text
extends beyond its viewport. No all-size or human acceptance is claimed; runtime,
static metrics and coverage counts remain unchanged. Exact Assignment evidence
records the limits and controller/result paths.

Design-reading621 and its separate Action Paths114 retain exact prior ordered
checks and five compiles each. Process/Recipe Refresh/Load and Process Reuse retain
owner behavior, faults, guards and optional tracking. Independent five-command
recordings retain publication, Event Detail, authored expectations and all three
views without implying validation, source availability or version reservation.
Normal unassisted closure, preservation and delayed Excel audits pass; path cleanup
takes additional time after the functional result. Seven reviewed path captures
show all five authored steps and the scrolled five-match conclusion with no extra
actions. Initial observed views and long Event Detail text have viewport limits.
No runtime change, new control coverage or human acceptance is claimed.

Recipe structure786, released-data55 and Action Paths109 retain exact prior
ordered checks and five compiles each. The approved seven-field connection-write
behavior, repeated unchanged Update, guards, optional tracking and saved authority
pass. Separate five-action recordings retain publication, Event Detail, authored
expectations and all three views. Each gate closes unassisted, preserves settings/
packages and passes delayed Excel audits; path cleanup takes additional time.
Three synthetic, two released-data and seven path captures were reviewed. The
scrolled conclusion shows five matches and zero extras. Recipe Remove retains the
preceding Add status; Event Detail records its exact STAGED fact. Viewport/default
editor limits do not establish every stored field, full layout or human acceptance.
Runtime, static metrics and control coverage are unchanged; exact evidence is in
the Assignment record.

Recipe ordering463 and separate Action Paths93 retain exact prior ordered checks
and five compiles each, with unassisted closure, preservation and delayed Excel
audits. Movement/normalization, rejected-graph effects, guards and independent
three-action recordings/publication/views pass. Three focused and seven path
captures are reviewed; the scrolled conclusion shows three matches and zero extras.
Successful Up/Down retain prior status text, so the focused Down capture retains
an earlier injected failure message. Viewport and synthetic-graph limits remain;
no runtime change, added control coverage or human acceptance is claimed.

Requirements/Outputs retain795 component checks and142 separate Action Path
checks in exact prior order, with five compiles per gate. The ten existing local
handlers preserve editing/normalization/rejection effects, guards and optional
tracking. Independent ten-action recordings, publication, Event Detail, authored
expectations and all three views pass with ten matches and zero extras. Both
gates close unassisted, preserve settings/packages and pass delayed Excel audits.
Three focused and seven path captures are reviewed. All ten authored steps fit;
the bottom observed viewport shows matches4-10 and all ten identity pairs, with
the conclusion heading and matches1-3 above it. Long names/coverage text truncate.
Exact evidence and limits are in the Assignment record; runtime/static metrics,
control coverage and human acceptance are unchanged.

Process Instructions retain411 focused and105 separate Action Path checks in
exact prior order, with five compiles per gate. Existing edit/rejection/guard
semantics, optional tracking, independent five-action recordings, publication,
Event Detail and authored expectations pass. Both gates close unassisted,
preserve settings/packages and pass delayed Excel audits. Seven path captures
are reviewed: all five authored steps fit, and the scrolled diagnostic shows
five STAGED matches, zero extras and local completion without Domain application.
Event Detail selects REQUESTED, with STAGED also listed; its long coverage text
exceeds the viewport. Synthetic instruction-only editor evidence is not full
Process workflow/layout or human acceptance. Exact records are in Assignment
evidence; runtime/static metrics and control coverage are unchanged.

UOM staging/activity264, public close/reopen61 and separate Action Paths84 retain
exact prior ordered checks and five compiles each. Approved draft/custom-column/
formula/extent preservation, captured-owner disposal/reuse, optional tracking and
original OPENED/REUSED facts pass. Independent recordings, publication, Event
Detail, authored expectations and all three views retain two matches/zero extras
without asserting catalog publication or Domain application. Each gate closes
unassisted, preserves settings/packages and passes delayed Excel audits. Three
staging, four closure and seven path captures are reviewed. Fixed viewports and
truncated worksheet/detail text do not establish complete cell/formula evidence,
all-size layout or human acceptance. Exact records are in Assignment evidence;
runtime/static metrics and control coverage are unchanged.

Worksheet headers107 and picker115 retain exact prior ordered checks, five
compiles each, unassisted closure, settings/package preservation and delayed
Excel audits. D14 managed-header/custom-column preservation and exact normalized
numbered item/SKU commits remain protected. A test-only capture correction uses
the verified owning workbook window: the initial blank normalized worksheet
image is excluded, as is an intermediate79 PASS/1 harness FAIL capture attempt.
The final107 rerun provides five reviewed captures; the picker provides two.
Long text/off-screen columns and a pre-commit picker image limit visual proof.
No runtime/contract change or new product RED is claimed. Static remains
280/6150/135006,9/45 calls,190 duplicates and28 non-growing caps; three schemas
validate and354 scripts parse. Exact roots, times and exclusions are in the
Assignment evidence record. Coverage counts and human acceptance are unchanged.

Production dismissal/inventory-query312 and separate Close Action Paths90 retain
exact prior ordered checks and five compiles each, with unassisted closure,
settings/package preservation and delayed Excel audits. The312 gate protects
public owner reuse, UOM/custom-column preservation, workbook shutdown and80
read-only inventory-query checks. Independent two-dismissal recordings,
publication, Event Detail, authored expectations and all three path views pass
with two matches/zero extras. The conclusion proves dismissal, not the gesture,
saved work or Domain application. Four focused and seven path captures are
reviewed with viewport/empty-form limits recorded in Assignment evidence.
Runtime/static metrics, control coverage and human acceptance are unchanged.

Bounded reusable timing comparisons now pass with a 10-second pause either after
package loading or immediately before output regulation, without injected VBA,
explicit compilation or a native observer. Both preserve packages/settings/the
validator, close normally and pass delayed audits. A no-delay control and an
Excel.Ready-before-dispatch probe instead crash at output regulation with the
same ntdll/c0000028 signature. All 14 readiness reads report Ready immediately;
polling does not expose or fix the observed failure. These are diagnostic
comparisons, not full reusable acceptance, product RED or a justified runtime
delay/compile requirement. Exact evidence is in the Assignment record.
No runtime or normative change, package promotion or human acceptance is claimed.

Later observer attachment before output regulation is not reached because batch
scale crashes first with the same c0000028 signature. Attachment before batch
scale, after both original launcher calls, takes about258 ms and passes the
bounded prefix with normal closure, preservation and delayed audit. It records
one first-chance000006BA and produces no terminating-fault stack; this is still
observed diagnostic evidence, not repair or full reusable acceptance. Read-only
Windows tracing checks have not established a suitable exception-only capture;
no trace or system-setting change is made. Exact roots/times/exclusions are in
Assignment evidence. The remaining Run-control contract audit can proceed
independently while the reusable defect stays open.

The Production coverage audit now records the nine remaining preparation/read/
allocation controls' distinct branches and partial local effects. Recipe loading
can clear prior state before validation; scale resets allocations/notes, and a
rejected worksheet allocation can clear staging. These source facts constrain
future D18 mappings and focused tests; they approve no new contract or behavior.

Full reusable171/replay37 remain open after native Excel failures. The original
edit/export callback fails with RPC800706BE/ntdll c00000ff and requires explicit
Quit of an empty recovery instance. A narrower diagnostic passes; a bounded full
prefix passes with a native observer but fails unobserved at batch scale with
c0000028, previously seen on the worksheet candidate. These are excluded or
diagnostic evidence, not product RED, desktop error5, repaired behavior or full
reusable acceptance. No control contract or runtime package changes in this
checkpoint. Exact records and limitations are in the Assignment evidence file.

Further bounded prefixes pass with unsaved fixed-label VBA tracing and with
explicit loaded-project compilation alone, without a native observer. All26 traced
stages return; the compilation-only run injects no VBA. Normal cleanup, preserved
settings/packages and delayed audits pass. These do not establish a repair, cold
uninstrumented acceptance or a compile-before-use operator requirement. The
existing control contract and unresolved full reusable status remain unchanged.

Pending Run-control source review is clarified in Production coverage audit item5:
Check In validates/stages locally, Complete Run owns inventory submissions, and
Print Recall now builds once and reports the original preview/refusal/error result;
its diagnostic API remains explicit-only. D18 permits
zero source references; local staging/handler return must not prove Domain writes
or printing. This introduces no new control ID, outcome or runtime contract.

Architecture v4.11 D18's catalog22 controls PRODUCTION_PROCESS_WORKSHEET_SEND,
PRODUCTION_PROCESS_WORKSHEET_ADD_ITEM and PRODUCTION_PROCESS_WORKSHEET_RETRIEVE
are implemented through their actual Operations form handlers. Owner is
PRODUCTION_PROCESS_WORKSHEET; captions and Process Designer placement are unchanged.
Send/Add record STAGED after local workbook saves. Retrieve records CONFIRMED
only after every selected import and removal/save finishes. FAILED retains exact
Submitted/Unknown Designs references and never asserts application, rollback or
restoration after a local removal/save failure. Initial and post-yield context/
permission guards preserve the captured workbook and prohibit retargeting.
Optional disabled/older/unavailable tracking allows authorized work, with visible
unavailable notices. Source fields and messages remain fixed and redacted.

Focused packaged GREEN is595/595 on `validation-process-worksheet-activity-03`,
after broadRED442/149/591 and Core wire-contract RED147/38/185 toGREEN188.
All574 non-closure identities from591 remain ordered, and17 branch-dependent
closure assertions map to18 stable checks with truthful handler/dismissal facts.
The latest run dismisses Send's closed-book surface while Add/Retrieve remain
reachable and enter their handlers; both branches protect saves/submissions/data.
Build/five compiles, cold start, preservation, normal focused closure, delayed
Excel audit and populated-form capture review pass. Form lines shrink to11599,
worksheet service to1325. Static keeps190 duplicate bodies,9/45 dynamic calls,
28 non-growing caps and three valid schemas. Earlier compile/payload failures
remain failed evidence, not acceptance or a native-crash repair.

At the prior worksheet checkpoint, catalog22 had109 IDs and48/68 observed Production buttons. Twenty
buttons and30 nonbutton handlers retain coverage review. Worksheet107 and picker115
pass their exact prior checks, five compiles, preservation, normal cleanup and
delayed audits. Separate paths139 pass original four-action recordings, publication,
Event Detail, two exact applied Designs references and independent guide/run pairing
through How-To/Diagnostic/Compare. Five compiles, normal cleanup, preservation,
delayed audit and six reviewed worksheet captures pass. The shared harness retains
Close paths90 in exact prior order with clean closure/preservation/audit. Smoke86,
three-size/five-page layout and chain32/live48/Create15 also pass, preserving prior
checks, packages/settings, normal cleanup and delayed audits. Three reviewed layout
captures are empty Run Lists, not populated acceptance. Full reusable retains both
aggregates and171 prior Boolean observations; independent replay retains37 checks.
Both are uninstrumented with normal cleanup, preservation and clean delayed audits.
An initial full attempt hit the previously seen native Excel batch-scale failure
and remains excluded. Bounded observed/unobserved callbacks preceded the successful
full validation; no crash repair is claimed. Close/query now retains312 ordered
checks, five compiles, preservation, normal cleanup, clean delayed audit and four
reviewed captures. The first307/5 result remains excluded for stale catalog21
expectations and an invalid historical-policy fixture. Test-only alignment uses
approved catalog22 and109 current controls while preserving historical assertions.
Settings now retains202 ordered checks, saved-preference restart and Operations
without Admin. Settings activity passes497: all494 prior checks remain ordered,
with exactly three worksheet older-policy exclusions. Both gates pass five
compiles, normal cleanup, preservation and delayed audits; eight Settings captures
are reviewed. Production lifecycle615, draft/paths390 and native cancellation94
retain every prior check in order. Each passes five compiles, normal cleanup,
preservation and delayed audit; five native captures are reviewed. Native-input
and state checks prove the cancelled result. Regulation696/paths102 and design
reads621/paths114 retain all prior ordered checks, five compiles, preservation,
normal cleanup and delayed audits. Two focused Regulation and six captures for
each paired family are reviewed. Four/five matched steps retain local-only
conclusions with zero extras. Recipe structure786, released-data55 and paths109
retain exact prior ordered checks, five compiles, preservation, normal cleanup and
clean delayed audits. Three focused/released and six paired-path captures are
reviewed. Update retains all seven validated fields; the five-step comparison
concludes locally with zero extras and no Domain application. Recipe ordering463
and paths93 retain exact prior ordered checks, five compiles, normal cleanup,
preservation and delayed audits. Two focused and six path captures are reviewed;
Move Down's focused image retains an earlier injected-failure notice and proves
row layout only. Its separate three-step comparison matches all actions with zero
extras and a local-only conclusion. Component editing795/paths142 retain prior
ordered checks, five compiles, preservation, normal cleanup and delayed audits.
Two focused and six path captures are reviewed; the lower comparison viewport
shows matches4-10 and zero extras, while assertions establish all ten matches and
local-only completion. Assignment source boundaries are clarified in the coverage
audit without new IDs or contract changes. Instruction editing411/paths105 retain
all prior ordered checks, five compiles, preservation, normal cleanup and delayed
audits. The first standalone How-To image is blank and excluded despite behavioral
GREEN. One bounded recheck retains105 and supplies six reviewed usable captures,
including How-To and all five matches with zero extras and a local-only conclusion.
The original blank's cause remains undetermined; no repair is claimed. UOM staging264,
public Close61 and paths84 now retain all prior ordered checks, five compiles,
preservation, normal cleanup and clean delayed audits. Two staging, three public-Close
and six path captures are reviewed. Public reopening retains the saved owner and
custom draft; the two-step comparison matches OPENED/REUSED with zero extras and
an explicit local-only conclusion. An incompatible initial path invocation stopped
before behavioral testing and remains excluded.
Regenerated static evidence retains all metrics and347 valid PowerShell parses.
The enumerated shared-observation regressions on this frozen candidate are complete.
That worksheet checkpoint preceded the Ingredients Assignment implementation above.
Comprehensive coverage and human acceptance remain
outstanding. No deployment
promotion or human acceptance is claimed. Code evidence:
`tests/integration/plan022_slice4be_process_worksheet_activity_results.md`.

Prerequisite history follows; its older counts describe those frozen candidates.

Before worksheet tracking, source review found positional
managed-field access that can target inserted user columns before Retrieve
rejects an invalid draft. D14/D15 require normalized managed headers and preserved
custom headers/values/formulas/positions in retained tables. A packaged actual
Retrieve-handler test established RED before runtime changes:97 PASS/10 expected
failures across107 checks on the frozen Close baseline. Ordinary import and
preservation checks pass. The isolated correction now passes107/107 exact checks,
five compiles, static limits and normal cleanup/preservation. Three operator
captures were reviewed; one blank worksheet capture is excluded. Full reusable171,
smoke86, chain32/live48/Create15, three-size/five-page layout and Close/query312 now
pass with exact prior checks, normal cleanup/preservation and delayed Excel audits.
The layout's three captures and Close's four captures were also reviewed.
Exact evidence is in code:
`tests/integration/plan022_slice4be_process_worksheet_headers_results.md`. Send Process to
Sheet and Add Acceptable Item save local worksheet edits; Retrieve may submit
multiple Designs DRAFT-save events. Their observation contract must preserve
those distinct owners and partial results. No new tracking IDs or acceptance.

Next prerequisite: Core's actual picker commit must preserve the selected numbered
item/SKU pair under normalized headers. Source audit finds untrimmed/case-sensitive
pair-prefix matching may change the visible item but leave its paired SKU unchanged.
No pair1 fallback exists in this path. D4/D14/D15 already govern this behavior;
the normative clarification adds no ownership/allocation/save change. Packaged
behavioral RED before Core correction records110 PASS/5 FAIL/115
through the actual picker commit: five normalized INPUT cases leave the selected
SKU unchanged. Canonical/OUTPUT cases, other cells and captured-book/authority
preservation pass; all42 shared prior GREEN checks and five compiles pass.
Exact code evidence: `tests/integration/plan022_slice4be_process_worksheet_picker_results.md`.
The isolated Core correction passes115/115 exact checks, build/five compiles,
unchanged static ratchets, smoke86, layout, chain32/live48/Create15, worksheet107
and Close/query312, with exact prior checks, preservation, normal cleanup and
delayed Excel audits. Three layout, three worksheet and four Close/Settings
captures are reviewed; the blank worksheet image is excluded. A directly
reviewed picker capture shows the actual pre-commit selection; assertions prove
the selected-pair result. The first full reusable regression suffered a native
Excel crash during batch-scale setup and is excluded. The unchanged rerun retains
162 prior observations but fails before nine restart checks; verified disposable
fixture recovery requires assisted cleanup. No matching delayed Application crash
event was found; the second failure's cause remains unproven. The earlier
fresh-process diagnostic with tracing/native observation passes exact171 observations, four
loaded-project compiles, both Retrieve returns, native exit0 and normal cleanup.
Calibration10/10, preservation and delayed audits pass. This is an observed run,
not cold acceptance or a repair. The final-state disposable fixture is retained;
its random credential is not retained after the creator exits. Two rejected
sign-in setup attempts are excluded, with no product RED. A fresh creator now
passes its credential to replay only in memory: full uninstrumented171 and
targeted public-workbench/fresh-restart37 pass. All four sessions close normally;
settings/package/helper pins and delayed Excel audits pass. This completes the
picker correction's scoped gates without debugger/VBE tracing. No desktop error5,
promotion, crash-repair or human-acceptance claim. Next specify/test the worksheet
observations under D18, distinguishing local saves, Designs submissions and
partial results before registration.

Close's scoped automated gate set is complete on the isolated catalog21 candidate:
focused312, independent paths90, shared regulation paths102, smoke86, chain32/
live48/Create15, three-size/five-page layout, full reusable171 observations,
Settings202, activity494, lifecycle615, Draft/Paths390 and native cancellation94.
Build/compile, static limits, preservation, unassisted cleanup, delayed Excel
audits and reviewed captures pass. At that checkpoint registration was106 global IDs and45/68
Production buttons;23 buttons and30 nonbutton handlers retain coverage work.
No package promotion, complete Slice4be coverage or human acceptance is claimed.

Close's candidate retains Settings202/202 and passes Settings activity494/494.
All493 earlier activity checks retain relative order; the sole new check verifies
that older policies exclude PRODUCTION_CLOSE. Both gates compile five packages,
preserve settings/packages and finish with zero delayed Excel failures. Preference
restart and final cleanup are unassisted. Eight activity captures were directly
reviewed; the longer activity exit required no intervention. Lifecycle, Draft/
Paths and native cancellation now pass; broader Slice4be acceptance remains open.

Close's frozen catalog21 candidate retains smoke86/86, chain32/32, live-role48/48
and warehouse creation15/15 in exact prior order. Layout preserves three-size/
five-page geometry, with three reviewed captures and reachable Close. Cleanup,
preservation and delayed Excel audits pass. Full reusable Production retains both
aggregates and all171 observations in exact prior order, with unassisted restart/
final shutdown, preserved settings/packages and zero delayed Excel failures.
Current Settings/activity, lifecycle, Draft/Paths and native cancellation now pass above;
comprehensive Slice4be coverage and human acceptance remain open.

Close Action Paths pass90/90 after frozen pre-Close RED45/1, preserving all46 RED
identities in relative order and42 prior checks. Separate source/observed
recordings, publication, guide authoring, Event Detail, How-To, Diagnostic and
Compare retain dismissal-only meaning. Instructions teach button/window X;
shared Close observations prove two dismissals without identifying gestures.
Five compiles, normal closure/preservation, zero delayed Excel failures and seven
directly reviewed captures pass. Shared regulation paths retain102/102 exact
ordered checks, five compiles, normal cleanup/preservation and zero delayed Excel
failures. Runtime remains unchanged. Scoped post-change
gates now pass; human acceptance remains open.

Catalog21 `PRODUCTION_CLOSE` passes312/312 exact ordered packaged checks after
175/137 RED, retaining80 query checks and42 prior checks. Button and native close
record dismissal only; stale context/permission loss still allow closing and
optional unavailable tracking is visible. Public reopening, workbook-shutdown
exclusion and saved-authority preservation pass. Five builds/compiles, static
limits, normal closure/preservation, zero delayed Excel failures and four reviewed
images pass. A first assisted run exposed a missing older-policy notice observer
in the fixture; the clean repeat uses unchanged packages. That checkpoint's registration
was106 global IDs and45/68 Production buttons, with23 buttons unregistered and30
nonbutton handlers pending coverage review. Close-specific paths now pass above;
scoped regressions now pass above. See `tests/integration/plan022_slice4be_production_close_results.md` in code.

Production Close retains the approved dismissal-only contract and protecting
packaged RED. `PRODUCTION-CLOSE-NATIVE-HOOK-01` permits only four form lines for
its native event delegate (11,681 to11,685); the button delegates in place and
all observation logic stays in a bounded Operations helper. Core retains catalog
and evaluator ownership. No new visible behavior, general size exception or
acceptance is granted by this implementation constraint.

The preceding isolated D3 query candidate passes all80 supplemental cases and preserves
authority bytes through the real Production launch/close/reopen route. Its312
checks yield175 PASS/137 expected missing-Close failures, retaining all42 prior
GREEN checks and exact earlier identities. Five builds/compiles, static limits, smoke86,
normal closure, package/settings preservation and four reviewed images pass;
the delayed Excel audit is zero. Chain32/live-role48/Create15 also retain exact
prior checks with normal closure/preservation. Production layout retains exact
three-size/five-page geometry and three reviewed captures. Full reusable Production
retains both aggregate checks and all171 observations in exact prior order, with
unassisted restart/final shutdown, preserved settings/packages and zero delayed
Excel failures. Lifecycle retains615/615 ordered checks and five compiles, with
normal cleanup/preservation and zero delayed Excel failures. Draft/Action Paths
retain390/390 ordered checks and five compiles with the same guarantees.
Only Core's Inventory bridge changes. Its relevant regression set is complete;
the evidence record maps consumer coverage and identifies unchanged suites retained
as frozen evidence rather than rerun. No control registration, catalog increment, promotion
or full acceptance is claimed. Evidence and excluded harness/native failures:
`tests/integration/plan022_slice4be_inventory_query_results.md` in code.

Production launcher/Inventory picker acceptance now explicitly applies D3's
read-only resolver and workbook-lifetime clarification: existing exact sources,
no create/ensure/unprotect/save, caller-owned state preserved, temporary sources
read-only and closed without saving. Existing query results, immutable keys and
custom columns remain protected. The launch-byte preservation failure now passes
the focused gate and its relevant regression set documented above.

Production Close baseline,2026-09-30 UTC:232 packaged checks initially produce93 PASS /
139 FAIL, including137 expected missing-contract failures and two extra failures.
Five compiles and all42 prior command/activity checks pass. A traced repeat
identifies disabled harness events as the workbook-disposal cause. Enabling and
restoring those events yields94 PASS/138 FAIL, one real workbook-close owner entry
and zero loaded forms, with runtime unchanged at that point. The extra failure was
an authoritative Inventory file write during the first public Production launch;
six file-container parts changed before any Close action. D3 governs the focused
correction above. Normal closure, settings/package preservation and
zero delayed Excel Application failures hold for all three baseline runs. The
focused implementation now passes as recorded above; broader acceptance remains open.
See the code repository's `tests/integration/plan022_slice4be_production_close_results.md`.

Production Close discovery,2026-09-30 UTC: Architecture v4.11's new 4be.1
refinement reserves catalog21 `PRODUCTION_CLOSE` for `btnProductionClose` /
`mBtnClose_Click` and native window close. Owner PRODUCTION_WORKFLOW, class
Command, role Production, caption Close, surface Operations > Production;
PROD_POST describes existing workflow eligibility and cannot block dismissal.
REQUESTED/Info/Unknown precedes CLOSED/Info/Unchanged for committed dismissal
only; FAILED/Error/Unknown retains uncertainty. No business application, form-draft
retention or source events are implied. Internal unload, termination and workbook
shutdown add no user Close records. Stale context and lost permission still allow
dismissal; unavailable optional tracking remains visible without blocking it.
Existing public reopen, captured workbook and unknown-column behavior are preserved.
This is an approved-D18 discovered-control clarification. Its original catalog20
baseline had105 global IDs and44/68 constructed Production buttons; catalog21's
focused implementation is recorded above. Independent path evidence and broader
regressions remain pending. Exact normative requirements are in Architecture
v4.11; Plan022 names the remaining gates.

Slice4be Admin Event Detail heading alignment has all planned automated gates GREEN,2026-09-30 UTC.
The unchanged baseline gives222 PASS/18 expected alignment failures; the isolated
validation-detail-columns candidate passes the same240 checks, retaining all202
prior Settings checks. Both the packaged form and real Admin launcher pass at
default/enlarged/restored sizes. cAdminEventDetail replaces the space-padded
lblDetailColumns caption with lblDetailColumn1-4 positioned from the existing
list widths. Hidden identity and all editor/configuration/tracking behavior stay
unchanged. Five compiles, preservation, normal exits and zero delayed Excel
failures pass; three corrected images are reviewed. Static limits pass with
one helper/+12 lines and unchanged dynamic-call, duplicate and oversized metrics.
Packaged smoke retains86/86 exact prior checks, normal Initial/Final exits,
preservation and zero delayed Excel failures. The full Release1 chain also retains
32/32 chain,48/48 live-role and15/15 Create Warehouse exact prior checks, with
normal closure, preservation and zero delayed Excel failures. Settings activity
also retains493/493 exact ordered prior checks and five compiles, with preserved
settings/packages, unassisted closure and zero delayed Excel failures. Eight
images are directly reviewed; preferences, denials and unavailable-tracking notices
retain their meanings with corrected Detail headings. This completes the bounded
Admin layout matrix; no promotion or human acceptance. Exact evidence is in the code repository's
`tests/integration/plan022_slice4be_detail_columns_results.md`.

Catalog20 output-regulation focused GREEN,2026-09-30 UTC: the isolated
`validation-production-regulation-final` candidate registers105 global controls
and44/68 constructed Production controls;24 remain unregistered. Apply Regulation
and Clear Override preserve existing Process-default/Recipe-override editing,
conversion, clear and status semantics. Only local STAGED concludes; Save/Release
and Domain authority remain separate. The documented168 PASS/528 FAIL RED is now
696/696 GREEN with all ordered identities, five instrumented compiles, preserved
saved authority/workbook bytes/custom columns/prior records, settings/package pins,
unassisted Excel closure and zero delayed Application failures. Two principal
Production Settings images are directly reviewed; this is not human acceptance.
The initial695/one-redaction-check failure is retained. Deterministic test-only
calibration6/4 ->10/10 corrects short-ID substring collisions and escaped-text
checking; the exact initial matching field was not retained by normal cleanup.
Static metrics:269 components,6107 procedures,134347 lines, unchanged9/45 dynamic
calls and190 duplicate groups,28 non-growing oversized caps, three schemas and330
PowerShell parses. The Production form shrinks by four lines. Paired paths now
pass102/102 with exact prior identities, five instrumented compiles, preservation,
normal closure and zero delayed Excel failures. Six principal images are directly
reviewed. Two separate recordings contain Apply/Clear in both scopes; the explicit
four-step expectation matches all four actions with zero extras. How-To,
Diagnostic and Compare both retain the same evidence and local-only conclusion.
The initial100/two-test-assertion failures are retained: a single repeated Clear
expectation correctly matches the first occurrence; the test now authors all
four steps explicitly. No evaluator contract or runtime package changed for this
correction. Final-candidate regressions are recorded below; no promotion is
authorized by these results. Catalog19 remains frozen and its native full reusable failure
stays unresolved. Exact evidence is in the code repository's
`tests/integration/plan022_slice4be_production_regulation_results.md`.

Current catalog20 regression checkpoint,2026-09-30 UTC: ordinary full reusable
Production passes both aggregates and all171 prior ordered observations, with
unassisted restart/final exits, zero release failures/termination requests and
completed workbook/package closure. This is the ordinary gate, not the native
observer diagnostic; it establishes this candidate's pass without diagnosing or
repairing the earlier intermittent native crash. Packaged smoke retains86/86
prior checks and normal Initial/Final exits. Production layout retains exact
prior geometry at three sizes/five pages, with three directly reviewed captures.
Settings/packages/tracked reports are preserved and all three delayed Application
audits find zero Excel failures. The ordinary full Release1 chain now also passes
all32 chain/48 live-role/15 Create Warehouse checks with exact prior identities,
normal closure, preservation and zero delayed Application failures. Subsequent
focused/run-only results appear below; human/NAS acceptance remains open. Exact roots and
UTC intervals are in the regulation result record.

Designer read regressions on catalog20 retain 621/621 focused checks and 114/114
paired-path checks, all exact prior ordered identities, five instrumented
compiles each, preservation, normal closure and zero delayed Excel Application
failures. Six principal path captures are directly reviewed: all five instructions
and matched steps remain visible, with zero extras and a local-only conclusion.
This is agent review, not human acceptance. No runtime or package change was needed.

Recipe structure regressions on catalog20 retain 786/786 focused, 55/55
released-data and 109/109 paired-path checks, with exact prior ordered identities,
five compiles each, preservation, normal closure and zero delayed Excel failures.
Six principal captures show five authored instructions and five matching STAGED
actions from a separate recording, with zero extras and no Domain application
claim. This is agent review; remaining gates and human acceptance stay open.

Recipe ordering on catalog20 retains 463/463 focused and 93/93 paired-path checks,
with exact prior identities, five compiles each, preservation, normal closure and
zero delayed Excel failures. Six reviewed captures show three readable instructions,
three matches from the separate observed run, zero extras and the local-only
conclusion. Runtime and frozen packages remain unchanged; human acceptance is open.

Component regressions on catalog20 retain 795/795 focused and 142/142 paired-path
checks with exact prior identities, five compiles each, preservation, normal
closure and zero delayed Excel failures. Six captures are reviewed: all ten
instructions are readable; the final diagnostic viewport shows matches4-10,
zero extras and all ten matched identity pairs. The full local-only conclusion
is protected by text assertions; its heading is above that viewport. Human
acceptance and the remaining candidate gates remain open.

Instruction regressions on catalog20 retain 411/411 focused and 105/105 paired-path
checks, with exact prior identities, five compiles each, preservation, normal
closure and zero delayed Excel failures. Six captures are reviewed: the selected
REQUESTED line shows Info/Unknown, all five instructions are readable, and five
STAGED matches conclude locally with zero extras. Runtime/packages remain unchanged;
agent review does not establish human acceptance.

UOM regressions on catalog20 retain 264/264 staging/activity, 61/61 public Close
and 84/84 paired-path checks, exact prior identities, five compiles each,
preservation, normal closure and zero delayed Excel failures. Reviewed captures
show preserved draft/custom columns, public Close/reopen, and OPENED/REUSED
matches with zero extras and no Domain-application claim. The first path attempt
remains recorded as incomplete77/one harness failure: Compare both capture lost
foreground to another form in the same Excel process; seven trailing checks did
not run. Desktop probes found no error5. The unchanged repeat passes all84 with
six reviewed captures, but establishes no repair for that unresolved capture
failure. Runtime, tests and packages remain unchanged; human acceptance is open.

Draft/designer regression on catalog20 retains 390/390 exact prior ordered checks,
including Action Path diagnostics, with five compiles, preservation, normal
closure and zero delayed Excel failures. No new screenshots are requested by
this gate; it establishes no new visual or human acceptance. Lifecycle now retains
615/615 and native cancellation 94/94 exact prior checks, each with five compiles,
preservation, normal closure and zero delayed Excel failures. Five native-gate
images are reviewed: all four confirmation questions focus No, and Settings
explicitly reports saved configuration with unavailable tracking. Settings now
retains 202/202 exact prior checks, five compiles, unassisted preference restart
with ten references released and zero failures, preservation, normal final exit
and zero delayed Excel failures. Settings activity now passes 493/493, retaining
all491 prior checks in order plus the two new older-policy exclusions. Five
compiles, preservation, unassisted closure and zero delayed Excel failures pass;
eight images are reviewed. The discovered Event Detail heading offset is now
corrected on the separate Detail candidate with its complete bounded matrix;
the frozen regulation images and packages remain unchanged. Run-only now retains
the prior aggregate and all67 exact ordered
observations, complete closure of three workbooks and four reverse-order packages,
zero release failures or termination requests, preservation and zero delayed
Excel failures. The planned regulation regression matrix is complete on unchanged
packages. Comprehensive control coverage and human/NAS acceptance remain open;
no promotion or historical native-crash repair is claimed.
Exact evidence is in the regulation result record.

The isolated `validation-production-design-reads-final` catalog19 candidate passes
621/621 focused checks and114/114 paired-path checks. The focused gate retains the
exact621 RED/GREEN identities; paths retain all92 editor-RED identities. Five
instrumented compiles, preservation, unassisted closure and zero Excel Application
failures pass. Six principal captures are directly reviewed. Two original recordings
supply a guide and a distinct observed run; all five steps match, with no extra
actions. How-To, Diagnostic and Compare both preserve the same evidence and a
local-only conclusion. Core's expectation-choice list now offers PRESENTED after
clean90 PASS/two expected failures. The earlier VBA380/assisted attempt remains
separate incomplete evidence. Static metrics and all size/dynamic-call limits pass.

This candidate registers103 global IDs and42/68 constructed Production controls,
26 unregistered. Registration is not acceptance. The listed packaged regressions
now pass except the ordinary full reusable gate, whose native failure remains
unresolved. Catalog17,18 and the first19 candidate are frozen.
Exact evidence is in the code repository's
`tests/integration/plan022_slice4be_production_design_read_results.md`.

The first final-candidate full chain fails during inventory projection rebuild:
chain5 PASS/one failure, live32 PASS/one interruption, Create Warehouse15/15.
Excel/ntdll c0000028/offset12d2f accompanies RPC800706BE at the processor batch
boundary. Settings/packages/reports restore after closing an identity-verified
automatic `/restore` instance; closure is assisted. Desktop probes have no error5.
The native cause remains unresolved. Frozen catalog18 comparison passes32/48/15
with exact prior checks, normal closure, preservation and zero Excel failures.
The unchanged catalog19 repeat also passes the exact32/48/15 checks, normal
closure, preservation and zero Excel failures. Both executions remain recorded;
the passing repeat does not establish a native repair. Packaged smoke also retains
86/86 prior checks, Initial/Final unassisted exit, preservation and zero Excel
Application failures. Layout retains the exact prior geometry at three sizes/five
pages, with three directly reviewed captures, preservation and zero Application
failures. The ordinary full reusable gate then fails before its first aggregate:
zero PASS/two failures (HARNESS and HARNESS_CLEANUP), RPC800706BE at the initial
batch-scale adapter and the same ntdll/c0000028/offset12d2f signature. Settings,
packages and reports restore; no termination is requested, but crashed-process
absence is not normal closure. Its171 prior observations remain unestablished.
Desktop probes remain healthy. A test-first diagnostic extension now permits
native observation of this full flow:19 PASS/two expected failures becomes21/21
in offline calibration. It changes no runtime contract and proves no native repair.
The observed full flow passes both aggregates and restart with unassisted closure,
preservation and zero Application failures; no failing stack is captured. This
redacted diagnostic does not independently compare the171 Boolean observations
or explain the ordinary failure. Refreshed static metrics/caps, three schemas and
325 script parses pass. See the code repository's batch-boundary result record
for exact evidence and limitations.

Recipe structure regression retains786/786, released data55/55 and structure
paths109/109, all with exact prior ordered identities, five compiles, preservation,
unassisted closure and zero Application failures. Six structure-path captures
are directly reviewed: five authored steps match a separate observed run, with
zero additional actions and an explicitly local conclusion. This is agent review,
not human acceptance. Exact roots are in the designer read result record.
Recipe ordering also retains463/463 and ordering paths93/93 exact prior checks,
with five compiles, preservation, normal closure and zero Application failures.
Six ordering-path captures are directly reviewed; all three steps match the
separate observed run with no extra actions and a local-only conclusion.
Component editing retains795/795 and component paths142/142 exact prior checks,
with five compiles, preservation, unassisted closure and zero Application failures.
Six captures are directly reviewed; How-To shows all ten instructions and the
scrolled diagnostic tail shows the later matches with zero extra actions. Automated
checks retain all ten matches and the local-only conclusion; human acceptance
remains open.
Instruction editing retains411/411 and instruction paths105/105 exact prior
checks, five compiles, preservation, unassisted closure and zero Application
failures. Six captures are directly reviewed: the selected REQUESTED detail is
separate from STAGED, while the scrolled diagnostic shows all five expected
STAGED matches, zero extra actions and no Domain-application claim.
UOM activity retains264/264, public Close/reopen61/61 and UOM paths84/84 exact
prior checks, five compiles, preservation, unassisted closure and zero Application
failures. Eleven principal captures across these gates are directly reviewed:
draft edits/custom columns and the unrelated workbook survive; the saved catalog
is not reloaded. The separate observed run matches OPENED then REUSED with zero
extra actions and a command-only conclusion. Human acceptance remains open.
Designer drafts/diagnostic paths390/390 and lifecycle615/615 retain exact prior
ordered checks, five compiles, preservation, unassisted closure and zero delayed
Application failures. Request/rejection/completion distinctions, fault outcomes,
optional tracking and captured-context guards remain protected. No new captures
or human acceptance are claimed for these two regressions.
Native cancellation also retains94/94 exact prior checks, five compiles,
preservation, unassisted closure and zero delayed Application failures. Four
actual Release/Obsolete dialog captures are directly reviewed with No selected.
Settings retains202/202, with unassisted preference restart/final exit and ten
completed-host references released without failure. Settings activity passes491/491,
retaining all486 prior checks plus exactly five catalog19 older-policy exclusions.
Both retain five compiles, preservation and zero delayed Application failures;
activity also has eight reviewed captures and delayed unassisted exit. No native
repair or human acceptance is established.
Ordinary run-only retains its aggregate and all67 prior Boolean observations,
completed workbook/package closure, unassisted exit, preservation and zero delayed
Application failures. The ordinary full reusable gate remains unresolved after
its native failure; passing focused/paired/regression evidence does not establish
complete acceptance or a native repair.

Architecture v4.11 D18 specifies these five discovered controls for catalog19:

| ControlId | Existing caption / actual handler | Positive local fact |
|---|---|---|
| `PRODUCTION_PROCESS_REFRESH` | Refresh / `mBtnProcessRefresh_Click` | REFRESHED |
| `PRODUCTION_PROCESS_LOAD` | View Process / `mBtnProcessLoad_Click` | PRESENTED |
| `PRODUCTION_PROCESS_REUSE` | Edit as New Version / `mBtnProcessReuse_Click` | STAGED |
| `PRODUCTION_RECIPE_REFRESH` | Refresh / `mBtnRecipeRefresh_Click` | REFRESHED |
| `PRODUCTION_RECIPE_LOAD` | Load / `mBtnRecipeLoad_Click` | PRESENTED |

These are registered in the isolated catalog19 candidate and remain unaccepted. Owner PRODUCTION_DESIGNER, role
Production, class Command, existing PROD_POST/ADMIN_MAINT boundary. Only the
listed outcome per control can establish local CommandCompleted, with saved
definitions unchanged and no Domain application claim. Refresh does not establish
source availability; PRESENTED does not validate a complete design. Preserve
Empty-on-read-failure, valid empty arrays, existing replacement/normalization and
next-version fallback. Missing selection is REJECTED; false loader results or
exceptions are FAILED/Unknown. Guard the original workbook/session/warehouse and
current permission before work; preserve loading/nested suppression, optional
tracking and fixed redaction with no definition values or source references.
No existing caption, sizing or load algorithm is changed by this refinement.
Focused packaged actual-handler RED is recorded before runtime implementation;
Plan022 names the test and complete remaining evidence.

After the failed-host cleanup harness correction, standard unobserved run-only
retains its aggregate and all67 exact prior Boolean observations, unassisted exit,
preservation and zero Excel Application failures. Every listed automated gate now
has a passing catalog18 execution. The earlier intermittent native crash remains
unresolved; catalog17 stays frozen for comparison. No operational promotion or
complete Slice4be/user acceptance is claimed. Exact evidence and21/21 failed-host
calibration are in the code repository's
`tests/integration/plan022_slice4be_automation_cleanup_results.md`.

A late-attached native diagnostic passes its aggregate with unassisted closure,
preservation and zero Excel Application failures, but captures no fatal exception
or stack. It does not replace the unobserved run-only failure or independently
compare the67 prior Boolean values. No native cause or repair is established;
catalog17 remains the validated baseline. Exact diagnostic evidence is in the
code repository's `tests/integration/plan022_slice4be_production_batch_boundary_results.md`.

The unpromoted `validation-production-recipe-structure` candidate now implements
the approved connection write and five catalog18 observations:37/68 constructed
Production controls registered,31 still unregistered. Registration is not acceptance. The released-data
changed-value gate passes55/55 with exact RED identities, five compiles,
preservation, normal closure and zero Excel Application failures. Its reviewed
capture retains quantity4 and percentage75 with intact routing/UOM. The full
structure retry passes786/786 with exact RED identities, five compiles, preservation,
unassisted closure and zero Excel Application failures; the earlier incomplete run
remains unexplained. Paired Action Paths passes109/109 with five compiles,
preservation, unassisted closure, zero Excel Application failures and six reviewed
captures of original publication/detail and How-To/Diagnostic/Compare both.
The later checkpoint above completes the listed automated regression executions;
native stability and user acceptance remain open.
On the new candidate, ordering463/463 and chain32/32/live48/48/Create Warehouse15/15
retain exact prior checks, unassisted closure, preservation and zero Excel failures.
Full reusable retains2 aggregates/171 exact prior Boolean observations; smoke86/86
also retains unassisted closure, preservation and zero Excel failures.
Components795/795 and Settings202/202 retain exact prior checks and five compiles,
unassisted closure/restart, preservation and zero Excel failures.
Settings activity486/486 retains481 prior identities plus the five catalog18
older-policy exclusions, five compiles, eight reviewed captures, delayed unassisted
closure, preservation and zero Excel failures.
Recipe-order Action Paths retains93/93 exact prior checks, five compiles,
six reviewed principal captures, unassisted closure, preservation and zero Excel
Application failures. All three guide steps match the distinct observed run.
Component Action Paths retains142/142 exact prior checks, five compiles,
six reviewed principal captures, unassisted closure, preservation and zero Excel
Application failures, including the ten-step guide and separate observed recording.
Instruction edits retain411/411 exact prior checks, five compiles, unassisted
closure, settings/package preservation and zero Excel Application failures.
Instruction Action Paths retains105/105 exact prior checks, five compiles,
six reviewed principal captures, delayed unassisted closure, preservation and zero
Excel Application failures; all five guide steps match with no extra actions.
Combined visible UOM staging/activity retains264/264 exact prior checks, five
compiles, both reviewed principal captures, unassisted closure, preservation and
zero Excel Application failures, including existing-draft reuse and custom columns.
UOM public Close/reopen retains61/61 exact prior checks, five compiles, three reviewed
principal captures, unassisted closure, preservation and zero Excel failures.
UOM Action Paths retains84/84 exact prior checks, five compiles, six reviewed
principal captures, unassisted closure, preservation and zero Excel failures.
The Open/Reopen guide matches the distinct run's OPENED/REUSED outcomes.
Draft/diagnostic paths retain390/390 exact prior checks after correcting a disposable
setup click that consumed an extra recording ordinal. All actual tested handlers
and assertions remain unchanged. Five compiles, preservation, unassisted closure
and zero Excel Application failures pass; the runtime candidate is unchanged.
Lifecycle retains615/615 exact prior checks, five compiles, unassisted closure,
preservation and zero Excel Application failures across the full controller interval.
Native cancellation retains94/94 exact prior checks, five compiles, four reviewed
dialog captures, unassisted closure, preservation and zero Excel failures.
Layout matches the prior three-size/five-page report exactly, with zero bounds/
overlap violations, all native window checks, three reviewed captures, normal
closure, preservation and zero Excel Application failures.
The separate run-only attempt fails at
`mProduction.RunReusableProductionRunActionContractTest` with RPC0x800706BE and
Excel/ntdll c0000028/offset12d2f. Its67 prior observations are not re-established;
the earlier full reusable171-observation GREEN retains its own scope. Preservation
passes, but crash exit is not normal shutdown; post-crash cleanup also loses its
`IsAddin` property. No desktop error5 is observed. See the structure evidence for
the exact controller and timestamps; bounded acceptance remains incomplete.

The packaged baseline exposes five Update-behavior assertion failures in addition
to missing tracking/guards. Architecture v4.11 records the user's explicit
2026-09-30 UTC approval to
write one snapshot of the seven validated connection-editor fields, preventing
selection callbacks from substituting older/cleared values. Existing validation,
selection/refresh, local-only staging and separate Save authority remain required.
The diagnostic confirms correct pre-action fields and a selection callback during
Update, followed by three cleared routing fields and old quantity/percentage.
This is an approved explicit exception to preserving the existing connection-edit
algorithm; the candidate implementation followed the focused RED evidence.
Only the focused and released-data GREEN above are claimed at this checkpoint.
Final baseline182/604 has786 unique checks:599 missing tracking/guard facts and
five assertions protecting the approved Update correction. Five instrumented compiles, preservation, normal
closure and zero Excel Application failures pass. See code evidence
`tests/integration/plan022_slice4be_production_recipe_structure_results.md`.

Architecture v4.11 D18 specifies catalog18 observations for existing Recipe
Designer Add Process, Remove Process, Connect, Update and Disconnect commands:
`PRODUCTION_RECIPE_ADD_PROCESS`, `PRODUCTION_RECIPE_REMOVE_PROCESS`,
`PRODUCTION_RECIPE_CONNECT`, `PRODUCTION_RECIPE_UPDATE_CONNECTION` and
`PRODUCTION_RECIPE_DISCONNECT`. Owner PRODUCTION_DESIGNER; existing PROD_POST
with ADMIN_MAINT alternative. Preserve existing local edit/validation/selection
semantics, including Update append fallback and incident-edge removal. Outcomes
REQUESTED/STAGED/REJECTED/DENIED/FAILED are fixed and redacted; only STAGED can
conclude local CommandCompleted, never Domain application. Require captured live
workbook/context, current capability, loading/nested guards, non-blocking optional
tracking and truthful failure uncertainty. Packaged actual-handler RED precedes
implementation. The validated baseline remains catalog17 with32/68 constructed
Production controls registered,36 pending, until the candidate completes its gates.
See the exact normative refinement and active group in Plan022.

Architecture v4.11 D18 specifies catalog17 for the existing Recipe Designer Move
Up, Move Down and Auto Order controls: `PRODUCTION_RECIPE_MOVE_UP`,
`PRODUCTION_RECIPE_MOVE_DOWN`, `PRODUCTION_RECIPE_AUTO_ORDER`, owner
PRODUCTION_DESIGNER. Outcomes REQUESTED/STAGED/REJECTED/DENIED/FAILED preserve
local ordering semantics; only STAGED can conclude CommandCompleted, with no
Domain application or saved-definition claim. Rejection may retain existing local
renumbering/partial ordering. Captured-context/capability and loading/nested guards,
optional tracking, fixed redacted detail and packaged actual-handler RED/GREEN are
required. Unpromoted `validation-production-recipe-order-final` implements catalog17:
32/68 constructed Production controls registered,36 pending. Actual-handler
RED146/317 becomes463/463 with exact identities, five compiles, preservation,
normal closure and two reviewed principal captures. Five builds/compiles/cold load
and static limits pass; the form shrinks16 lines and dynamic9/45/duplicates191
remain unchanged. Final paired paths93/93 and component regression795/795 retain
exact prior identities, five compiles, preservation and normal closure; six paired
captures are reviewed. Layout passes with three reviewed captures; full chain32/32,
live roles48/48 and Create Warehouse15/15 retain exact prior checks, normal closure
and preservation. Smoke86/86 also retains normal closure after its test-only exit
deadline advances from1 to30 seconds; two observed natural exits exceed2.3 seconds.
Earlier assisted evidence remains qualified. Full reusable Production retains both
aggregate checks and all 171 prior Boolean observations; run-only retains its
aggregate and all 67 observations. All restart/final exits are unassisted, with
preservation and no Excel Application failures. Settings retains202/202 with exact
prior checks, five compiles, unassisted restart/final exit and preservation.
Settings activity481/481 retains all478 prior checks plus three catalog17
older-policy exclusions, five compiles, eight reviewed captures, preservation and
delayed unassisted exit with zero Excel Application failures. Component paths
retain142/142, exact prior checks, five compiles, six reviewed captures, normal
closure and preservation. Instruction editing retains411/411, exact prior checks,
five compiles, normal closure and preservation, with zero Excel Application
failures. Instruction paths retain105/105 with the same gates and six reviewed
captures. Combined UOM264/264, public Close/reopen61/61 and UOM paths84/84 retain
exact prior checks, five compiles per gate, normal closure, preservation and zero
Excel Application failures; two/three/six principal captures are reviewed
respectively. Draft diagnostics390/390, lifecycle615/615 and native cancellation
94/94 retain exact prior checks, five compiles per gate, unassisted closure,
preservation and zero Excel Application failures; four native-dialog captures are
reviewed. Bounded automated gates are GREEN; comprehensive coverage, guide transfer
and human/NAS acceptance remain open. Earlier native crashes and desktop locking
are not explained by these passes.
Move Up/Down retain the existing status text;
their capture does not establish a new success notice. See Plan022 and code
`tests/integration/plan022_slice4be_production_recipe_order_results.md`.
Earlier catalog16 evidence below remains scoped to its original candidate.

The ordinary full reusable workbench/export/restart gate retains2 aggregate
assertions and all171 Boolean observations in their exact order, including all67
run-only values. Restart and final exit are unassisted, with measured waits541ms
and2465ms. The test harness closes owned fixtures and packages before releasing
references and waiting up to30 seconds for exit. Ownership calibration7/7 passes;
settings/five packages are preserved with zero Excel Application failures. Runtime
VBA, forms, captions and permissions are unchanged. Current Production registration
remains29/68,39 pending; broader coverage and human/NAS acceptance remain open.
Ordinary run-only also retains its aggregate and exact67 Boolean observations with
unassisted exit after2657ms, preservation and zero Excel Application failures.
See code `tests/integration/plan022_slice4be_automation_cleanup_results.md`.

Smoke86/86 now retains unassisted Initial/Final exit after completed-host reference
release. The repaired test helper passes original8/8 and nested-expired9/9
calibrations; Settings retains202/202 and both unassisted exits. Preservation and
zero Excel Application events hold. No form, caption, permission or runtime
contract changes; the later full reusable result above supersedes its shutdown
status, while broader acceptance remains open.
See code `tests/integration/plan022_slice4be_automation_cleanup_results.md`.
Earlier assisted/failed records below remain historical evidence.

User-authorized work resumes2026-09-29 with successful desktop checks. Component
RED180/615 becomes GREEN795/795 with exact identities, five compiles, normal
closure, preserved settings/packages and two reviewed principal images. Catalog16
in `validation-production-components` registers ten more buttons:29/68,39 pending.
Typed context/permission/loading guards, truthful local outcomes and seven/ten-field
movement preserve the approved contract. Five builds/compiles/cold load and static
limits pass; the form shrinks one line and dynamic/duplicate metrics do not grow.
Publication/paired paths pass142/142 with all140 preceding checks, two calibrated
selected-field checks, normal closure, preservation and six reviewed captures.
Ten original actions match a distinct observed run in How-To/Diagnostic/Compare;
local CommandCompleted does not assert Domain application. Current layout passes
with three reviewed captures; Settings retains202/202, Instructions411/411,
instruction paths105/105 and UOM paths84/84. Both path routes have six reviewed
principal captures. Final closure is unassisted and settings/packages are preserved.
Combined visible UOM264/264 and actual public UOM61/61 retain exact checks, five
compiles, normal closure/preservation and two/three reviewed principal captures.
Draft/diagnostic paths390/390 retains exact identities, five compiles and delayed
normal closure/preservation; its earlier visible evidence keeps its original scope.
The Settings baseline retains202/202 with forced internal-restart cleanup. An
opt-in comparison and the corrected ordinary route each retain202/202, release10
owned completed-host COM references without errors and complete internal restart
unassisted within the unchanged wait. Final-host exit is also unassisted
(verified2026-09-30 UTC). Earlier assisted/unobserved
records retain their qualifications; this test harness correction does not repair
or explain the separate native chain/reusable failures.
Lifecycle615/615 and native cancellation94/94 retain exact prior identities, five
compiles, unassisted closure and settings/package preservation (2026-09-30 UTC).
Four native-dialog captures are reviewed; both gates record zero Excel Application
failure events. Settings observations pass478/478 with all468 preceding identities
and ten catalog16 older-policy exclusions. Five compiles, eight reviewed captures,
delayed unassisted closure, preservation and zero Excel Application events hold.
Smoke retains86/86 and preservation, with both shutdowns now observed as forced.
An unsuccessful reference-release trial stops74/1 at a harness cleanup error;
it is safely restored and removed, not product RED. Current-candidate full chain
32/32, live roles48/48 and Create Warehouse15/15 retain exact identities, unassisted
closure, preservation and zero Excel Application events. Earlier native failures
remain unexplained. Reusable run-only retains its aggregate PASS and all67 Boolean
observations with preservation and no Excel Application event, but final cleanup
requests termination. The full reusable workbench/export/restart gate passes2
aggregate assertions and171 Boolean observations (166 distinct pairs), retaining
all67 run-only values. Preservation and zero Excel Application events hold; restart
and final cleanup both request termination. Normal shutdown and broader acceptance
remain open. Candidate is not promoted. Stop
again on actual desktop error5.

**Discovered Process component controls,2026-09-29:** Architecture D18 catalog16
specifies `PRODUCTION_PROCESS_REQUIREMENT_{ADD,UPDATE,REMOVE,UP,DOWN}` and
`PRODUCTION_PROCESS_OUTPUT_{ADD,UPDATE,REMOVE,UP,DOWN}` for the existing
`mBtnProcessRequirement*` / `mBtnProcessOutput*` Click handlers in frmProduction.
Brace notation here abbreviates ten exact IDs; it is not a runtime identifier.
Captions Add/Update/Remove/Up/Down remain on Process Designer > Requirements/Outputs.
Owner PRODUCTION_DESIGNER, Production/Command, existing PROD_POST or ADMIN_MAINT.
REQUESTED Info/Unknown; STAGED Info/Unchanged for saved definitions; REJECTED
Warning/Unchanged; DENIED Blocked/Unchanged; FAILED Error/Unknown. Only STAGED is
CommandCompleted; no source references or saved/Domain effects are asserted.
Preserve the existing Update append/fallback, validation-time editor normalization,
no-selection Remove reset, generated component identity, quantity/UOM validation,
output regulation and move behavior. Stale/closed/session guards precede all local
changes; optional tracking cannot block authorized editing. No entered values or
identities enter activity records. These ten have focused packaged RED/GREEN;
runtime coverage is29/68,39 unregistered. Broader acceptance remains pending.

**Current UOM visible closure checkpoint,2026-09-29:** combined visible264/264
retains every prior assertion, five instrumented compiles, normal unassisted
closure and settings/package preservation on the unchanged extent candidate.
Only the closed-workbook fixture construction context changes: keep its separate
decoy active when constructing the retained form, then explicitly bind and close
the target as before. The original refusal and no-redirection checks pass without
diagnostic instrumentation. This supports fixture lifetime as the dispatch issue;
it does not explain the separate native crashes. The actual public-launcher UOM
close/reopen gate also passes61/61 with normal closure: owner closure disposes the
form; reopen retains the saved draft and custom column; Edit records REUSED with
saved authority Unchanged and no implicit save. Two combined-gate and three public-
launcher principal images are reviewed; neither run records an Excel Application
event. Earlier failed diagnostics below remain historical evidence. No caption,
permission, handler or normative contract changes. Settings observations now pass
468/468, retaining all467 prior identities plus the existing catalog-driven UOM
exclusion check, five compiles and eight reviewed captures. Settings/packages are
preserved with no Excel Application event. Hidden Excel exits unassisted about118
seconds after its report; the controller only waits. This does not explain delayed
exit or erase earlier assisted runs. Full-chain/native blockers and release
acceptance remain open; Production coverage stays19/68, with49 controls pending.

**UOM extent preservation,2026-09-29:** Actual Retrieve followed by Edit
must restore the complete draft table, including blank internal rows and all
unknown columns, also after an operator save/reopen. The initial expanded gate on
the observation candidate passes84 checks but fails full extent. Architecture specifies owned local
extent metadata and refusal of ambiguous markers before mutation/publication;
no caption, authority, catalog refresh or implicit-save behavior changes.
Expanded RED96/14 becomes separate visible110/110 with normal closure on
`validation-production-uom-extent`. Five compiles/static gates pass and all prior78
GREEN checks remain. Acceptance of the combined visible suite remains open:255/1
at the closed-workbook test adapter,80010007 dialog, then oleaut32/c0000005 after
diagnostic Reset; recovery cleanup needed assistance. This is not desktop error5.
The same candidate's capture-disabled comparison passes264/264 with all earlier232
identities and normal closure; it does not close the failed visible guard gate.

On this extent candidate, UOM paths now pass84/84 unassisted with exact prior
identities and a reviewed terminal REUSED detail capture. Settings202/202 and
Instructions411/411 retain exact prior identities; packaged layout and reviewed
images pass. Settings/packages are preserved. The actual Production public-launcher
captured-workbook close/reopen check passes1/1 but uses forced cleanup, so normal
shutdown is not established. Remaining regressions and the visible guard stay open.
Instruction paths105/105 subsequently retain exact prior identities, six reviewed
principal images, normal unassisted closure and settings/package preservation.
Draft/Action Paths390/390 also retain exact prior identities, normal unassisted
closure and preservation on the extent candidate; no Excel Application event occurs.
Lifecycle615/615 also retains exact identities, normal closure and preservation.
The visible closed-workbook adapter diagnosis reproduces262/1 without Debug/Reset;
original Excel is still listed at failure, then exits during cleanup; its child
requires termination. This does not prove a native crash or establish form entry.
Settings/packages are restored. Durable markers then complete271/2 with normal
closure: the retained-form dispatch returns80010007 before its entry marker;
no redirected activity occurs. Prove the actual launcher-owned UOM close/reopen
lifecycle before reconsidering the failed message oracle. No runtime repair or
acceptance is claimed.
Native cancellation94/94 retains exact identities, normal unassisted closure,
settings/packages and four reviewed principal dialog images on the extent candidate.
Packaged smoke86/86 retains prior identities and preservation; its automatic
cleanup is unobserved because the harness can force termination without a receipt.

**Partial UOM Edit observation,2026-09-29:** D18 catalog15 adds
`PRODUCTION_UOM_EDIT` for `mBtnUomCatalogSend_Click`, caption **Edit UOM Catalog on
Sheet**, on Operations > Production > Production Settings > UOM Catalog.
Owner `PRODUCTION_UOM_STAGING`, Production/Command, existing launcher PROD_POST
permission rechecked in the captured current context. REQUESTED is Info/Unknown;
OPENED and REUSED are Info/Unchanged for saved authority; REJECTED is
Warning/Unchanged; DENIED is Blocked/Unchanged; FAILED is Error/Unknown.
Only OPENED/REUSED satisfy CommandCompleted; source references stay empty.
No catalog rows, paths, notes or formulas enter observations. Stale/closed/loading/
re-entrant actions are suppressed; optional tracking cannot block authorized
staging. Catalogs1-14 and Core publication permission remain unchanged.
Runtime registration is implemented: focused RED98/134 ->232/232 on the observation
candidate. Its initial paths84/84 needed fixture-dialog assistance; the extent
candidate's unassisted evidence above supersedes that path limitation. Final
regressions remain. See [UOM evidence](../../../invSys_fork/tests/integration/plan022_slice4be_production_uom_activity_results.md).

**UOM staging preservation correction,2026-09-29:** Existing **Edit UOM Catalog on
Sheet** (`mBtnUomCatalogSend_Click`) was untracked in this earlier candidate. The approved reuse contract
is implemented in `validation-production-uom-staging`: retain existing edits and
custom columns; load saved catalog only for a new empty workbench; reopen a unique
unlisted managed region; reject ambiguous shapes before mutation. Retrieve resolves
the seven managed columns by normalized name and leaves extra columns local.
Reuse status: "UOM Catalog draft reopened in the captured workbook. Existing edits
retained; saved catalog not reloaded." Expanded actual-handler RED60/18 becomes
GREEN78/78; a visible78/78, five builds/compiles, layout and static gates pass.
Full chain fails5/1 with live roles40/1 at Shipping Sent/native c0000028; recovery
cleanup required assistance. No release acceptance or new tracking ID is claimed.
See [preservation evidence](../../../invSys_fork/tests/integration/plan022_slice4be_production_uom_staging_results.md).

**Partial 4be.1 instruction-editor observations,2026-09-29:** These existing
Operations > Production > Process Designer > Instructions buttons inherit D18's
local-draft and captured-context rules. Catalog14 is implemented with focused
packaged RED105/306 -> GREEN411/411; acceptance of all five remains pending.
OwnerId PRODUCTION_DESIGNER, role Production, class
Command; existing PROD_POST or ADMIN_MAINT guard. No instruction text, selection
value, draft identity or source-event reference is recorded.

| Existing handler | Caption | ControlId (acceptance pending) |
|---|---|---|
| `mBtnProcessInstructionAdd_Click` | Add | `PRODUCTION_PROCESS_INSTRUCTION_ADD` |
| `mBtnProcessInstructionUpdate_Click` | Update | `PRODUCTION_PROCESS_INSTRUCTION_UPDATE` |
| `mBtnProcessInstructionRemove_Click` | Remove | `PRODUCTION_PROCESS_INSTRUCTION_REMOVE` |
| `mBtnProcessInstructionUp_Click` | Up | `PRODUCTION_PROCESS_INSTRUCTION_UP` |
| `mBtnProcessInstructionDown_Click` | Down | `PRODUCTION_PROCESS_INSTRUCTION_DOWN` |

REQUESTED precedes authorization/validation; successful local edits use STAGED.
Blank Add, missing selection and out-of-range moves use REJECTED. Preserve trimmed
Add/Update, including empty Update, and existing ordinal/selection behavior.
Saved definitions remain unchanged. DENIED prevents the edit; FAILED preserves
uncertainty rather than implying rollback. Stale target/session/closed captured
workbook cannot edit or redirect activity. Initialization/re-entrancy does not
produce extra clicks; optional tracking failure cannot block authorized editing.
Only STAGED satisfies CommandCompleted; empty references never establish Domain
application. Catalogs1-13, original identities, unknown columns and prior GREENs
remain protected. Focused gates retain exact identities, normal closure and
settings/package preservation. Publication/recording/comparison passes105/105 with
six reviewed principal images, separate guide provenance and observed runs, and
read-only preservation. Current-candidate chain32/32, live roles48/48, Create
Warehouse15/15, Settings202/202, draft390/390 and lifecycle615/615 retain exact prior
identities, normal closure and preservation. Packaged layout geometry/native
actions and complete captures pass after a tested DPI capture-tool correction.
Settings observations449/1 expose a stale historical fixture; corrected467/467
retains all450 prior identities and eight reviewed captures. Both runs require
assisted cleanup; normal Settings shutdown remains open. Native cancellation94/94
retains four complete captures and normal closure. Smoke86/86 retains prior
identities with automatic cleanup unobserved. Reusable run-only fails at batch
scale with the prior RPC/native signature and no termination request; prior67
observations are not re-established. Standard-flow tracing/VBE and VBE-only
controls subsequently pass with automatic cleanup; no cold-package repair or
normal shutdown is inferred. A separate saved-compile candidate retains all248
exact component source hashes but also crashes cold at the initial Production
launcher with the same native signature and no termination request. This
experiment is rejected as a repair; native/COM diagnosis remains open. Two native
observer modes pass workflow assertions without VBE preparation but require final
termination; neither reproduces the cold crash. A blank-workbook control exposes
retained child COM references as a possible harness cleanup influence. Subsequent
packaged cleanup controls retain7/7 scoped callbacks but still require termination
after30 seconds; no cleanup repair or acceptance status change is established. Other
regression gates remain pending. See the
[instruction evidence](../../../invSys_fork/tests/integration/plan022_slice4be_production_instruction_results.md).
This refines approved D18 without a new authority or permission grant.

**Batch-boundary diagnostic,2026-09-29:** Traced/untraced7/7 controls retain the
same identities; fixed marker calibration passes70/70. The traced sequence returns
through repeated launcher, visibility and scale-test boundaries, with55 allowlisted
entries and four instrumented compiles. Settings/packages remain intact and no
Excel Application failure is observed, but automatic final termination is requested
in both controls. No normal-shutdown or full Production/restart acceptance follows.
The earlier native crash remains unexplained.
The subsequent full standard run stops0/1 at the same adapter with RPC/native
failure before full-only steps; no final termination is requested, and settings/
packages restore. Stop unchanged broad retries. No runtime, caption, permission,
catalog13 or pending-control coverage change.
Static metrics/28 caps remain unchanged;3 schemas and295 PowerShell parses pass. See
[diagnostic evidence](../../../invSys_fork/tests/integration/plan022_slice4be_production_batch_boundary_results.md).

**Projection-boundary checkpoint,2026-09-29:** Traced/untraced35/35 controls pass;
the unchanged candidate's full chain/live roles/Create Warehouse then pass32/48/15
with exact prior identities, normal unassisted closure, settings/package/report
preservation and zero Excel Application failures. Earlier crashes are retained
with cause unresolved. No control/runtime contract changes;3 schemas,291 parses
and unchanged static metrics/28 caps hold. The user is attending visible gates
and requires pausing the goal if desktop error5 returns. Focused reusable
Production subsequently retains its aggregate PASS and all67 Boolean values with
preservation; normal closure is unproved because the automatic termination fallback
was unobserved. Its `-ProductionRunOnly` scope excludes
the separate full restart/export gate. Draft/path regression retains 390/390 exact
prior identities, five compiles, normal unassisted closure and preservation, with
zero Excel Application failures. Full reusable/restart subsequently stops0/1 at
the batch-scale adapter with RPC0x800706BE and ntdll.dll0xc0000028 before full-only
steps. Settings/packages restore; no desktop error5 is observed. This native
crash is neither meaningful product RED nor normal closure; finer internal-boundary
evidence is required before another unchanged full retry. Full restart/export and broader acceptance remain
pending. Coverage audit1.5 corrects stale evidence status;
catalog13 and55 pending Production buttons are unchanged. No runtime/control
contract changes or product D13 behavioral RED are applicable to this reconciliation.
Separate tooling-only receipt RED9/18 becomes27/27 through the actual restart/final
cleanup blocks; all nine existing termination decisions are retained. This corrects
evidence observability without changing cleanup policy or proving earlier shutdown.
Refreshed static metrics/28 caps remain unchanged;3 schemas and292 parses pass.
See [boundary evidence](../../../invSys_fork/tests/integration/plan022_slice4be_projection_boundary_results.md).

**Continuation reconciliation, 2026-09-28:** Current-candidate Settings finishes
202/202, with five instrumented compiles, exit0, Excel closed, restored settings
and preserved packages. This records the completed2026-09-25 run without repeating
it; runtime/control contracts are unchanged. The user will keep the desktop
unlocked during screen-dependent work. Disconnect reproduces error5; direct-monitor
access passes60/60 without testing an actual lock. Visible acceptance remains
conditional on desktop access, and the projection-rebuild chain failure is open.
The user-disabled `invSys.StationUpdate` task is verified disabled; preserve that
station preference. See [current evidence](../../../invSys_fork/tests/integration/plan022_slice4be_production_lifecycle_visible_results.md).

**Native and paired lifecycle evidence, 2026-09-25 UTC:** The same candidate passes
94/94 native cancellation and84/84 paired presentation checks, with normal closure,
restored settings and preserved packages. Four reviewed question images show actual
No choices; five paired-view images show six instructions, a separate observed run,
three views and six matches/zero extras with an applied Designs conclusion. Author/
reader separation, captured workbook and immutable evidence pass. The first four
native captures are rejected; developer capture RED6/2 becomes8/8 before replay.
An initial56/1 presentation fixture omits author capability and is not behavioral
RED. Runtime, catalog13 and normative contracts are unchanged. Static metrics/28
caps hold;3 schemas/290 PS parses pass. The current-candidate lifecycle regression
retains615/615 exact prior identities with normal closure and preservation; smoke
passes86/86 likewise. Full chain reproduces the projection-rebuild crash (chain5/1,
live roles32/1, Create Warehouse15/15); restoration follows recovery-process
termination, so this is failed assisted closure. Broader regressions and human/NAS acceptance
remain. See [visible lifecycle evidence](../../../invSys_fork/tests/integration/plan022_slice4be_production_lifecycle_visible_results.md).

**Lifecycle Action Path GREEN checkpoint, 2026-09-25 UTC:** A packaged
recording of24 actual lifecycle actions exposes a D5 processor read defect: absent
optional Timezone triggers provisioning, which removes tracking policy and prevents
the successful action's completion from being recorded. The intermediate read-only
correction preserves Config and policy through all24 actions, exact original
recording order, real Activity/Designs publication and Viewer detail selection.
Diagnostic command/applied/pending classifications produce668 PASS/40 expected
FAIL across708 checks. Final `validation-production-paths` now builds/compiles all
five packages, passes cold start and records **708/708 functional GREEN**, preserving
the exact RED check set and all five protecting test hashes. Both ordered six-action
conclusions and immutable source/journal/publication checks pass. Compiled comparison
isolates four Core modules; no form or control contract changes.
Shutdown still needs qualification: Windows marks Excel exited but retains its
kernel-busy process entry. No Excel termination is requested. Completed-worker
termination and tested controller recovery verify settings restoration and all
package hashes at02:52 UTC. The controller exits; the retained entry disappears
before03:15 without an agent-requested restart. No normal-shutdown acceptance is
claimed for that long run. Native/paired gates subsequently pass as recorded above;
current-candidate390/202/86, full-chain/live-role, reusable and broader visible
acceptance remain required. Refreshed source static metrics hold. See
[path evidence](../../../invSys_fork/tests/integration/plan022_slice4be_production_lifecycle_paths_results.md).

**Non-button audit clarification:** Production coverage audit1.4 accounts for34
exact handlers and their current owner helpers. Actual Output and Batch Note Change
handlers can update reusable in-memory state; mirrored List/Tree choices and the
hidden connection list can create duplicate callbacks; a non-reusable location
change can clear staging allocations. These source facts require explicit semantic
commit/owner tests under D18. They grant no new tracking IDs, terminal outcomes or
acceptance. The thirteen registered IDs and55 pending constructed buttons remain.

**Production lifecycle coverage, 2026-09-24:** The six existing designer buttons
below inherit Architecture D18's explicit lifecycle owner contract. OwnerId
`PRODUCTION_DESIGN_LIFECYCLE`, role Production, class Command; existing PROD_POST
or ADMIN_MAINT capability. Catalog13 preserves1-12. The lifecycle candidate now
registers these controls: focused RED139 PASS/155 expected FAIL becomes294/294
through actual handlers, fixed metadata, exact Designs references, pre-write
denial/rejection and stale target/session guards. Acceptance remains incomplete.

**Subsequent safety evidence, 2026-09-25 UTC:** The unchanged lifecycle candidate
passes615/615 after316 PASS/299 expected RED failures, retaining all294 original
and486 failure-extension identities. All six handlers have before-write, uncertain
append, processing and refresh-failure evidence with exact owner references; an
applied source never upgrades a failed refresh to command completion. Tracking-off
and unavailable storage leave authorized commands usable. Nested actual handlers
produce one owner submission and one correlated observation pair. A closed captured
workbook refuses all six actions without redirecting to the surviving decoy window.
Unknown columns, saved workbook bytes and prior activity records are preserved.
Both final runs compile five instrumented packages, close normally after a delay,
restore settings and preserve package/test bytes; no runtime change was needed.
The earlier fixture failures, including assisted VBA80010007 cleanup, remain recorded.

| Existing handler | Caption | ControlId |
|---|---|---|
| `mBtnProcessSave_Click` | Save Draft | `PRODUCTION_PROCESS_SAVE` |
| `mBtnProcessRelease_Click` | Release | `PRODUCTION_PROCESS_RELEASE` |
| `mBtnProcessObsolete_Click` | Obsolete | `PRODUCTION_PROCESS_OBSOLETE` |
| `mBtnRecipeSave_Click` | Save Draft | `PRODUCTION_RECIPE_SAVE` |
| `mBtnRecipeRelease_Click` | Release | `PRODUCTION_RECIPE_RELEASE` |
| `mBtnRecipeObsolete_Click` | Obsolete | `PRODUCTION_RECIPE_OBSOLETE` |

Surface is Operations > Production > Process Designer / Recipe Designer.
REQUESTED/FAILED retain Unknown effect; pre-write REJECTED/DENIED and declined
confirmation CANCELLED retain Unchanged. PENDING/CONFIRMED retain Unknown effect
and exact Submitted Designs references. FAILED preserves genuinely attempted
Submitted/Unknown references. No entered design text or definition IDs enter
activity records. Only CONFIRMED is positive CommandCompleted; SourceEventsApplied
requires the complete matching published Designs group under D18. Actual handler,
context/capability, failure/cancellation, policy, publication, both Action Path
methods and visible evidence remain required. Native cancellation, original recording,
publication, Designs applied/awaiting/incomplete conclusions and both new lifecycle
Action Path methods remain open after615/615. The corrected closed-workbook evidence
does not erase the earlier invalid fixture attempts or establish their broader cause.
See [lifecycle evidence](../../../invSys_fork/tests/integration/plan022_slice4be_production_lifecycle_results.md).
No new button or permission grant.

Current-candidate smoke86/86 and headless Settings202/202 pass. Full-chain/live-role
acceptance is open: two candidate attempts and the frozen predecessor each fail
with RPC800706BE during inventory projection rebuilding (chain5/1, live32/1,
Create Warehouse15/15), requiring assisted recovery. Reusable Production also
stops before its aggregate observations. Cursor error5 returned; no new visible
acceptance is claimed. These failures do not invalidate earlier scoped records,
but those records do not accept the lifecycle candidate.
The existing draft/recording/publication/diagnostic regression retains 390/390;
Excel exits normally after a delay, before any recovery executes. Settings and
package hashes restore. No new lifecycle Action Path or capture acceptance follows
from this earlier-family regression.

**Production header correction, 2026-09-24:** `hdrManagerCheck8` retains
**Committed / Used**, with its shared list/header column widened from72 to100
points so the caption fits one line. Packaged RED16 PASS/four expected fit FAIL
becomes20/20; every preceding palette/launcher/shutdown check remains passing.
Four reviewed sizes show the full heading, clear adjacent headings and eight
palette rows without overlays. No identity, row count, authority or workflow
change. This resolves the clipped-heading item from the preceding checkpoint;
human/full-workflow visible acceptance remains separate. Five builds/compiles,
cold start, layout8/8+7/7 and static checks pass. See
[header evidence](../../../invSys_fork/tests/integration/plan022_production_header_results.md).
The header candidate also passes chain/live-role/Create Warehouse32/48/15 with
normal closure, broader reusable Production with67 unchanged Boolean observations
and smoke86/86. Reusable/smoke cleanup does not establish unassisted exit.

**Production palette evidence, 2026-09-24:** The unchanged current multiline
candidate passes 16/16 after captured predecessor RED 12 PASS/four expected
height FAIL. All 11 prior checks remain. Four reviewed minimum/default/native-
maximize/restored captures show eight complete display-only rows. The separately
tested isolated cleanup uses the real Close handler and exits normally; broader
reusable cleanup is still unproven. The predecessor also displays eight short
rows, so the height RED is not evidence of a clipped eighth row. A clipped
**Committed / Used** Inventory Check heading and maximized lower-status tooltip
prevent whole-form visual acceptance. See
[palette evidence](../../../invSys_fork/tests/integration/plan022_production_palette_results.md).
No control contract or runtime package changes. Separately, the earlier smoke
86/86 proves behavior but not unassisted shutdown; its possible termination was
not recorded. Detail, Viewer and full-chain closure evidence is unaffected.

**Multiline rendering refinement, 2026-09-24:** Architecture v4.11 D18 names
`lblDetailMultiline` (**Multiline fields for selected line**) and
`fraDetailMultiline`, containing read-only caption/value Labels for permitted
multiline fields of the existing selected line. It preserves the field list,
profile order, original characters and context clearing. Native scrolling must
reach every line/width at all supported sizes without overlaps. No editor,
additional selection, authority access or activity is introduced. This is a
display refinement of existing D18. Final captured RED is 57 PASS / 31 expected
FAIL; GREEN is **88/88**, retaining all 56 prior checks and seven native-input
checks. Fourteen principal images are reviewed, including the last of multiple
fields and the long final line through its last character. Profile/sign-out/target
clearing, normal closure, settings/pins and five instrumented compiles hold.
Two permitted fields retain their values, profile order and separate geometry
in both roles. Cursor access has returned; the earlier error5 cause is unproven.
The DPI detector correction is separately tested; earlier incomplete attempts
remain recorded. Current-candidate chain/live-role/warehouse creation pass
32/32, 48/48, 15/15. Viewer regression passes 98/98 with all prior identities and
three reviewed images; packaged smoke passes 86/86. Human and broader Slice4be
acceptance remain open. See
[multiline evidence](../../../invSys_fork/tests/integration/plan022_slice4be_multiline_results.md).
Office Label display separators may normalize to CRLF. CRLF/LF/CR must each
render as a line break, and exact original strings remain unchanged in the
loaded field list/projection. No source or authority value is normalized.

**Original event text, 2026-09-24:** Slice 4be.3 restores D18's existing value
contract with a single-pass Viewer decoder. Actual publication and form selection
record 52 PASS / four expected FAIL, then 56/56; all preceding 50 checks remain.
Literal escape text and real CRLF/LF/CR, tabs, Unicode and mixed text preserve
their exact values in Operations and Admin. Both runs close normally, restore
settings and preserve packages/source bytes. Four Detail images are reviewed;
native scrolling, non-editability, profile restrictions and context invalidation
remain protected. All five candidate packages compile; only the Viewer form
changes among 244 components. No control or authority contract changes.
Viewer regression retains 98/98 with three reviewed images. Current-candidate
chain/live-role/Create Warehouse pass 32/48/15 on an unchanged-candidate retry,
with normal closure, restored settings/reports and no Application failures. The
first attempt's Excel/ntdll crash and assisted recovery cleanup remain recorded;
the underlying crash cause is unproven. Static/layout gates pass without growth
in dynamic calls, duplicate groups or oversized-module limits.
Complete multiline readability and the broader capture/shutdown gates remain
open. See [original-text evidence](../../../invSys_fork/tests/integration/plan022_slice4be_original_text_results.md).

**Caption lifecycle diagnosis, 2026-09-24:** Developer capture tooling now rejects
offscreen candidates and verifies cursor positioning before input. Eight disposable
cases pass: seven reviewed captures and the expected offscreen rejection, with
original topmost state restored and normal closure. No product control or package
changes. The complete Shipping/Boxing diagnostic remains 1632 PASS / one capture
failure, with 82 checks unreached. Its owned form is on-screen and not cloaked;
the successful native raise call leaves it below VS Code and all three hit tests
resolve there. GDI use is 816 at failure (930 peak), not quota exhaustion.
Underlying z-order cause remains unresolved. Host/Excel termination is required;
original settings restore and package/tooling hashes hold, with zero Application
failures. Sixteen new diagnostic images are not claimed as accepted visual evidence.
Multiline work must also protect literal escape sequences through the actual
published Viewer path: static source/algorithm inspection identifies a decoding
risk but is not packaged D13 RED. The focused product work can proceed while
broader capture/normal-shutdown gates remain open. See
[diagnostic evidence](../../../invSys_fork/tests/integration/plan022_slice4be_capture_lifecycle_results.md).

**Event Detail probe and capture verification, 2026-09-24:** The stale Boxing
read-only probe is reconciled with approved D18: non-editable ListBox cells allow
native selection/scrolling with Locked=False. Focused probe reconciliation records
49 PASS / one expected probe FAIL, then 50/50, retaining all 44 preceding checks
including native typing/value preservation and adding five instrumented compiles.
Four principal images are reviewed; both runs close normally and preserve settings,
source/package evidence. No runtime or control behavior changes.
An isolated Shipping/Boxing submission route passes 794/794, including all 82
checks unreached in the preceding partial run, five compiles and seven reviewed
captures. The failed capture section now succeeds, and Excel closes normally
after a delay; settings and package/tooling hashes are restored/preserved, with
zero Application failure events. This does not explain the older failure or
replace full recording coverage. The corrected complete route reaches 1632 PASS /
one repeated caption-capture exception, leaving 82 checks unreached. Both corrected
read-only assertions and all seven Auth-recreation checks pass; sixteen images
are reviewed. Disposable Excel termination is required; the original host writes
the terminal report and restores settings. Five packages/217 tooling hashes remain
unchanged, with zero Application failures. Normal shutdown and broader acceptance
remain open. Observe caption hit-test/z-order/cloaking state before another full retry.
See [probe/capture evidence](../../../invSys_fork/tests/integration/plan022_slice4be_detail_overflow_results.md).

**Approved D8-A implementation, 2026-09-24:** Candidate
`validation-auth-read-separated` passes focused packaged 82/82 after 60 PASS /
22 expected FAIL. Ordinary Load/Reload, sign-in and capability refresh refuse
missing, invalid or unreadable exact-context Auth without creating, repairing or
saving authority. The actual Admin Settings Save handler denies mutation with
missing authority and leaves that file absent. Healthy open/dirty workbooks,
custom columns, valid TTL, explicit provisioning and the D2 credential-authorized
station transition remain protected. No form control is added or repurposed.
All five packages build/compile; only Core/modAuth changes among 244 components.
The updated unit passes 1/1 and full-chain/live-role/Create Warehouse pass
32/48/15, with exact previous identities, normal closure, settings/report
restoration, preserved packages/tooling and zero Application failure events.
Maintenance metrics do not grow. Broader Shipping/Boxing reaches 1630 PASS /
three FAIL; all seven historical Auth-recreation checks now pass. Two stale
tests require the superseded Locked=True setting; an owned-caption capture
exception leaves 82 previous checks unreached. Sixteen images are reviewed.
Completed-host and residual-Excel termination are required; settings restore,
but normal shutdown is not accepted. Reconcile the probe and isolate capture
failure before a broad retry; do not weaken the approved read-only contract.
This supersedes implementation-pending wording below, without promoting older
visible evidence to a new candidate. Multiline and full Slice 4be acceptance
remain open. See [D8-A evidence](../../../invSys_fork/tests/integration/plan022_slice4be_auth_read_results.md).

**Approved Event Detail implementation, 2026-09-24:** The isolated
`validation-approved-detail-scroll` candidate passes focused native-input GREEN
44/44 after 43 PASS / one expected movement FAIL. Every prior identity is retained;
the added native typing check proves letters/Backspace/Delete cannot edit field
values. Four reviewed captures establish default/restored/maximized presentation
and the readable right edge after native scrolling. Only frmEventDetail changes
among 244 compiled components; all five packages compile and Operations cold
start passes. Both focused runs restore settings, preserve source bytes/package
hashes and close without assistance, with zero audited Excel Application failures.
Viewer regression is 98/98 with three reviewed images; owner regression is
460/460 with every prior identity retained. Owner image review accepts 16 clean
captures, limits four with taskbar overlays, and rejects three incorrect dialog
crops; automated capture checks alone do not establish visible acceptance.
Full-chain/live-role/Create Warehouse pass 32/48/15 with exact preceding checks,
normal unassisted closure, restored settings/reports, preserved package/tooling
hashes and zero Application failures. Static metrics remain unchanged. Multiline,
D8-A implementation and broader Slice 4be/user acceptance remain open.
The scoped Production path gate also passes 390/390 with every prior identity,
five instrumented compiles and ten reviewed designer/Detail/diagnostic images.
It closes Excel normally after a delay, restores settings, preserves packages
and records zero Application failures. Two earlier partial attempts remain
preserved; existing bounded readiness observation is enabled in the controller,
without replaying commands. This does not establish comprehensive Production
tracking or resolve the causes of earlier desktop/harness failures.

**User approval recorded, 2026-09-24:** Architecture v4.11 now makes D8-A Auth
read/provisioning separation and D18 Event Detail selection/scrolling effective.
This supersedes historical pending-approval wording below without changing any
recorded test result. Ordinary Auth reads must leave authority unchanged; explicit
authorized setup retains provisioning. Event Detail may use `Locked=False` solely
for non-editable selection and scrolling. The approval checkpoint retained
native-input RED of 42 PASS / one expected movement FAIL; subsequent evidence
above supersedes its pending GREEN and scoped single-line visual status.
Multiline readability remains separately open. D8-A requires broader focused
Core/package coverage beyond the seven existing Shipping failures. No runtime
change or new acceptance is claimed; the 390/390 Production GREEN is preserved.

The [remaining Slice 4be acceptance checklist](../../../invSys_fork/tests/integration/plan022_slice4be_remaining_acceptance.md)
indexes the existing six workstreams and candidate gates. Control-level contracts
and acceptance remain in this catalog; the checklist introduces no new approval.

The [Production form tracking coverage audit](invSys-Production-Tracking-Coverage-v1.md)
accounts for 68 constructed buttons: seven registered tracking IDs and 61 pending
observation contracts. It lists each exact caption, control and handler, separates
14 unconstructed Recipe Builder buttons, and identifies 34 non-button handlers
for reachability/semantic review. This is source evidence, not registration,
runtime behavior, a new permission, or complete Production/Operations coverage.
The six visible pages, hidden internal connection list, disabled future scaling
controls and experimental-but-constructed Tree controls remain distinct.
Architecture v4.11 D18 is unchanged. Lifecycle queue acceptance, projected status
and exact event application must remain distinct in the next implementation.

The earlier current-candidate comparison attempt records 177 PASS / 8 FAIL with 237
preceding checks unreached. The actual policy-change interruption assertion
passes, but two byte-preservation checks, five diagnostic foreground captures
and a 0x800AC472 form-state read fail. One How-To image is reviewed; diagnostic
and paired-view acceptance remain open. Excel closes without assistance after
a delay, with zero audited Application failure events and preserved source/test/
package hashes. Desktop access succeeds during this attempt; the earlier error 5
remains unexplained. Preserve this failed attempt and require focused diagnosis
before repeating the broad gate. This evidence update changes no control contract.

The subsequent focused reader correction passes **124/124**, retaining all 116
preceding checks. Eight additional boundary checks permit only the exact audit
observations from deliberate policy saves while preserving every read-only
interval and subsequent record hash. Both original preservation check IDs pass;
the guard calibration passes 74/74. Five instrumented projects compile, static
metrics and size limits are unchanged, and Excel closes without assistance after
a delay with zero audited Application failures. No runtime/package or control
contract changes. The earlier diagnostic-capture and COM failure remain open at
this focused checkpoint; it provides no new visible comparison acceptance.

The following comparison attempt records **333 PASS / one harness exception**,
with 96 preceding checks unreached. All 15 diagnostic-library captures and the
Pending/Partial paired comparisons pass; 23 images are directly reviewed. The
Applied pair-label read fails with 0x800AC472, preventing its paired captures and
later checks. All reached preceding checks pass. Excel closes without assistance
after a delay; zero Application failures and unchanged 299 runtime/192 test/five
package hashes are audited. The bounded State-read retry calibration passes
36/36 after five expected failures, but this does not resolve the broader COM
failure. No control contract changes; full comparison and release remain open.

The passive chain retains 32/48/15 chain/live-role/Create Warehouse passes and
restores settings/reports, but original restart Excel crashes in combase.dll
without post-Quit COM reattachment or another Quit. Clean shutdown remains failed.
No process is terminated by the cleanup guard; Excel is now closed. The detailed
test record preserves both Application events and corrected event-query evidence.
The subsequent verification-only correction passes 12 original restart checks
and eight header-compatibility checks with normal closure and zero Application
failures. The full-chain retry fails earlier at projection rebuilding, before
the corrected stage: chain 5 PASS/one exception, live roles 32 PASS/one exception,
Create Warehouse 15/15; 27/16 prior checks unreached. An ntdll.dll/c0000028 crash
and Office mismatch remain unresolved. Saved generated fixtures are closed with
assistance; settings/reports are restored and runtime/packages remain unchanged.
No control contract or new visible acceptance is claimed. Exact evidence is in
`tests/integration/plan022_slice4be_shutdown_header_results.md` in the code repository.
A fresh-session projection control passes six processor/identity/replay checks,
but excludes the preceding role sequence and does not resolve its crash. Excel
exits without assistance only after worker release, so strict lifecycle acceptance
fails despite zero delayed Application failures. Runtime and packages are unchanged;
no new visible control acceptance is claimed. The same test record retains all
three earlier fixture-precondition calibration failures and the completed control.
The later same-session control passes 35/35 ordered preceding checks. A complete
candidate chain then passes 32/48/15 with all prior identities, normal unassisted
closure and zero delayed Application failures. Settings/three reports and all
299 runtime/253 tooling/five package hashes are preserved. The candidate chain
gate is verified; earlier unexplained crashes remain recorded. No new control
contract or visible human acceptance is implied; the remaining workstreams stay open.
Direct curation on the same frozen candidate retains 77/77 checks and all 18 sizing
captures, with five instrumented compiles, normal immediate closure and zero
Application failures. All source/package hashes remain unchanged. The library
captures show unavailable recordings and reachable direct curation; populated
recording-library acceptance is outside their scope. Picker/editor controls and
authored-versus-observed evidence remain visible across all six sizing states.
Exact result: `tests/integration/plan022_slice4be_guide_action_curation_results.md`.
The presentation-restart attempt retains 25 passing checks, then fails close-macro
dispatch and fixture cleanup; two prior checks are unreached. Two captures pass;
the restored Compare capture is rejected for an Excel insufficient-memory dialog,
also preserved in a diagnostic capture. Native GDI peak reaches the configured
10,000 quota and 301 XLMAIN windows are observed; origin is unproven. Empty test
Excel requires assisted termination. Current restart acceptance remains open;
see `tests/integration/plan022_slice4be_guide_presentation_results.md` for exact
evidence, settings-restoration limits and the required focused resource diagnosis.
The focused diagnosis reproduces native-window retention with a synthetic XLAM
without invSys. Holding a saved workbook prevents growth in the host control.
Saved-workbook packaged attempts reach all 32 checks with normal closure but
retain one outdated preservation failure: the explicit Save My Preference
appends exactly its required correlated REQUESTED/COMPLETED observations. The
corrected test validates that pair while preserving every prior file and
all subsequent read-only bytes. It passes 34/34 with all 27 preceding identities,
five compiled probes, normal closure, restored settings, zero Application failures
and unchanged runtime/package hashes; guard calibration passes 32/32. Current
captures have a Task Manager thumbnail over the lower-right control area, and an
84.485-second selected-view observation remains unresolved. Earlier clean captures
remain separate evidence; full visible acceptance and responsiveness stay open.
No runtime/control contract changes or waiver of the add-in-only failure.
See `tests/integration/plan022_slice4be_gui_resource_results.md` for exact scope.

The subsequent focused layout RED confirms two unnecessary refreshes for two
unchanged-size notifications; real resizing still revalidates. The paired-view
correction remembers completed dimensions and suppresses only those duplicate
notifications. Every D18 view action and activation retains its existing checks.
Five packages compile with only `frmActionPathView` changed among 243 compiled
components. Focused GREEN passes 36/36 with all 34 prior identities, zero redundant
refreshes, two real-resize validations, normal closure and preserved bytes.
The capture-disabled observation takes 8.355 seconds; full responsiveness is still
open. Remaining evidence is tracked in
`tests/integration/plan022_slice4be_layout_stability_results.md`; visible acceptance
remains open after a separate Windows cursor-positioning failure. No displayed
wording, control, authority, preference or evaluation contract changes.
The new candidate also retains all 32 chain, 48 live-role and 15 Create Warehouse
checks, with normal closure and preserved artifacts; broader/visible acceptance
remains incomplete.
The four-size extension passes 40/40, retaining all preceding 36 identities and
proving bounds/non-overlap at minimum, default, larger and restored sizes. Its
capture-disabled observation is 6.879 seconds; no screenshot acceptance is inferred.
The separate CRLF build guard passes 12/12 with 243 identical compiled components;
it changes no control behavior. Its audit finds a pre-existing D12 Production
completion boundary failure (13/14 on both current and predecessor source). That
failure was not waived by the 32/48/15 behavioral chain. See
`tests/integration/plan022_crlf_build_regions_results.md`.
The boundary correction subsequently passes 52/52 through actual two-batch form
actions after a 50 PASS/two expected FAIL RED, plus the original 14/14 audit.
Both batches enter Core through the captured workbook-name bridge and restore UI
state. Five packages compile; only mProduction changes among 243 compiled
components. No displayed control or workflow contract changes. Current-candidate
regression status is in `tests/integration/plan022_production_quiet_boundary_results.md`;
visible acceptance is not inferred from these automated results.
Its full chain/live roles/Create Warehouse pass 32/48/15 with exact prior identities,
normal unassisted closure, restored settings/reports and preserved package bytes.
The separate reusable-Production aggregate failed on both the boundary candidate
and its predecessor at EightPaletteRows=False (67 matching Boolean observations).
Successful two-batch and Chai completion envelopes do not waive the accepted
eight-row layout requirement. A focused packaged measurement/correction remains
required; no palette runtime change is included in the boundary correction.
The subsequent palette correction is protected by RED 7 PASS/four expected FAIL
and GREEN 11/11. Disabling IntegralHeight before assigning Height preserves the
requested 96 points at minimum/default and restored sizes (118.6 expanded), with
all-page bounds/overlap checks passing. The prior 88.45-point result is retained
as RED; the accepted predicate is unchanged. See
`tests/integration/plan022_production_palette_results.md` for regression and
visible acceptance limits. That original run does not establish native visibility;
the later scoped capture checkpoint at the top of this catalog supplies it.
The broader reusable gate now passes with the same 67 Boolean observations;
only EightPaletteRows changes from False to True. All previously passing reusable
and Chai observations remain passing. Normal-shutdown proof is separate from the
existing reusable harness's cleanup behavior.
The palette candidate's full chain/live roles/Create Warehouse pass 32/48/15
with exact prior identities, normal unassisted closure and preserved settings,
reports and package bytes. Broader Slice 4be and whole-form visible acceptance remain open.

The 2026-09-24 desktop recheck succeeds without elevation, and the separate blank
fixture calibration captures all three cases with normal closure. The palette
candidate's presentation attempt stops at Create guide fixture dispatch (10 PASS/
one harness exception), before restart/layout/screenshots; settings/packages are
preserved and Excel closes normally. No control contract or product visible
acceptance changes. Earlier error5 remains unexplained; console/RDP switching is
a hypothesis. See `tests/integration/plan022_slice4be_layout_stability_results.md`
in the code repository before retrying that exact fixture boundary.

Production designer draft tracking has a focused checkpoint under D18/catalog12.
Owner PRODUCTION_DESIGNER; class Command; PROD_POST or the existing ADMIN_MAINT
alternative. All six capture the original operator workbook and target/session.

| ControlId | Surface / caption | Actual frmProduction handler | Local success |
|---|---|---|---|
| PRODUCTION_PROCESS_NEW | Process Designer / New Process | mBtnProcessNew_Click | STAGED |
| PRODUCTION_PROCESS_CLEAR | Process Designer / Clear | mBtnProcessClear_Click | STAGED |
| PRODUCTION_PROCESS_VALIDATE | Process Designer / Validate | mBtnProcessValidate_Click | VALIDATED or REJECTED |
| PRODUCTION_RECIPE_NEW | Recipe Designer / New Recipe | mBtnRecipeNew_Click | STAGED |
| PRODUCTION_RECIPE_CLEAR | Recipe Designer / Clear | mBtnRecipeClear_Click | STAGED |
| PRODUCTION_RECIPE_VALIDATE | Recipe Designer / Validate Recipe | mBtnRecipeValidate_Click | VALIDATED or REJECTED |

Surfaces are under Operations > Production. EventCode is ControlId + `_` + outcome;
REQUESTED Unknown, local success/rejection and DENIED Unchanged for saved
definitions, FAILED Unknown. No entered values, source-event references or
Domain-applied conclusion. No observation from passive initialization/internal
helpers. Disabled collection preserves actions; stale session/target/workbook
refuses before draft mutation. Catalog1-11 stay exact. Packaged RED 63 PASS/165
expected FAIL becomes 228/228 GREEN, covering all six handlers, valid Process
validation, denial, disabled collection and stale bindings. Five-package compile
passes; reusable Production retains all 67 Boolean observations.
The exact-caption follow-up adds six checks:
231 PASS/three expected metadata failures becomes 234/234 GREEN, retaining the
initial 228. All fixed captions now match the actual buttons; all five corrected
packages compile and only the vocabulary module changes. At that checkpoint,
positive Recipe validation, path integration and native designer visibility
remain unverified; the subsequent evidence below advances those gates.
The corrected candidate also retains all 202 compiled Settings checks and ten
reviewed native captures, with immediate unassisted closure and settings/package
preservation. This establishes Settings visibility without administrator elevation,
not native Production designer acceptance or permanent error5 resolution.
Reusable Production retains all 67 Boolean observations. Full chain/live roles/
Create Warehouse retain the exact prior 32/48/15 checks with unassisted closure,
settings/report restoration, preserved hashes and no Application failure events.
The reusable harness retains its separately documented cleanup limitation.
The valid Recipe fixture passes: expanded RED 67 PASS/177 expected FAIL
becomes 244/244 GREEN, retaining all 234 previous checks without runtime changes.
The fixture saves/releases an actual fresh Process and validates a Recipe that
reads it through the Designs boundary. Diagnostic integration is specified
under D18: NEW/CLEAR + STAGED and VALIDATE + VALIDATED are positive local
CommandCompleted facts. The editor must offer VALIDATED for the two Validate
controls. REQUESTED/REJECTED/DENIED/FAILED remain negative and empty source
references cannot prove Domain application. Actual recording/publication/Viewer/
expectation/Evaluate tests reach 370 PASS/eight expected FAIL while retaining all
244 previous checks. Five compiles and eventual unassisted closure pass; original
records, journal order and saved authority are preserved. The two Core omissions
are then corrected. Five-package build/compile/cold start and static checks pass;
only two of 244 compiled components change (+4 lines, no dynamic/duplicate growth).
The first visible attempt stops at 315 PASS/one desktop cursor exception, with two
reviewed Production designer captures and unassisted closure. The separate
capture-disabled run passes 390/390, retaining all 378 RED and 244 prior GREEN
identities. Remaining Detail/diagnostic images and owner/full-chain regressions
await restored desktop input. Broader six-control acceptance remains incomplete.
The GREEN run closes without assistance, restores settings, preserves five
package/215 tooling hashes and has no Excel Application failure events.
See `tests/integration/plan022_slice4be_production_designer_results.md` in the code
repository for exact candidate scope and remaining gates.

The 26 Settings controls have an expanded 450/450 actual-handler GREEN after
141 original failures and five denied-Reload synthetic-selection failures.
The diagnostic candidate passes 780/780 after 27 expected failures; shutdown and
broader acceptance gates remain pending. The normative diagnostic
terminal-fact table remains binding. A completed staging/read/selection action retains its exact
STAGED/REFRESHED/SELECTED observation and never asserts saved settings. The three
save controls use their verified persistence outcomes; Tracking Policy Save
remains interrupted and supplies no positive terminal fact. Actual-handler and
editor/Evaluate RED/GREEN remain required for completion. This clarification inherits D18's
existing owner rule and grants no new permission or persistence authority.

The terminal-map gate records 753 PASS / 27 expected FAIL through the actual
expectation editor and Evaluate, retaining all 450 prior checks. Its 19 negative
evaluations pass and 54 captures are reviewed. The Core map's fresh compiled
candidate passes 780/780 with 54 reviewed captures and preserved completion pins.
Its pre-Quit typed workbook count is zero, but the completed host requires
identified cleanup and the wrapper reports closure unavailable. Normal shutdown
is not accepted from this run. The residual Excel entry disappears by the final
19:43:10 UTC audit without reboot or guard bypass; zero matching Office failure
events are recorded. The RED test stalled after Quit and
required identified test-process cleanup; normal shutdown is not accepted from
that run. The same frozen candidate then passes **202/202** compiled Settings
regression checks, retaining all 191 earlier checks with ten accepted captures,
immediate unassisted final closure and zero Application failure events. Native
maximize/restore, four-package Operations-only access, unknown columns and
captured contexts remain protected. Earlier capture/RPC attempts remain preserved;
their cause is unproven. The first full-chain attempt passes Create Warehouse
15/15 but stops at Receiving Confirm Writes with an unresolved `0x80020009`
harness failure. That attempt supplies no release acceptance. Broader regressions
and release acceptance remain pending. The same candidate's focused owner
regression passes 460/460 with 23 accepted images and immediate unassisted
closure. Seven earlier Boxing capture failures are resolved through the existing
ownership-checked capture helper; the failed attempt remains preserved.
The full-chain retry passes 32/32, live-role 48/48 and Create Warehouse 15/15,
but its strict audit fails on Excel shutdown error events. The behavioral result
does not establish clean full-chain or release acceptance; root cause is unresolved.
The separate UOM regression passes 228/228 with all eleven images accepted,
preserved earlier checks and immediate unassisted closure without Application
failure events. Broader acceptance remains pending.
The broader Boxing/Shipping attempt is incomplete after a capture-harness failure
and one rejected DPI-misframed image. The focused capture-geometry correction
passes 4/4 after its observed failure; this is not packaged operator acceptance.
On 2026-09-23 UTC, restored desktop access permits the fresh broader run to finish
with all 1,707 prior passes and the same seven pending D8-A failures across 1,714
checks. All 22 captures are reviewed, including the formerly misframed UNBOX case.
The completed test host requires teardown cleanup; its Excel process subsequently
disappears without an Excel termination request. Strict normal-closure verification
fails. The separate behavior audit preserves source/package and image hashes and
records zero Application failure events through 20:54:30 UTC. This is behavioral
regression retention with a shutdown limitation, not full acceptance. Event Detail
scrolling/multiline reachability and human acceptance remain separately pending.

The five UOM/Boxing diagnostic completion mappings now pass **460/460** packaged
checks after **eight expected RED failures**. The recorded owner facts, actual
expectation editor and Evaluate protect the correction. All twelve visible
evaluation results are reviewed; the positive cases retain **Command completed;
Domain application not asserted**, and cancellation/rejection remain negative.
All five packages build/compile, Operations cold start passes, and static limits
remain satisfied (+4 Core lines only). GREEN has 22 accepted captures and one
rejected unpainted General Settings image. Fresh UOM regression supplies painted
Settings proof, retains 228/228 checks and has eleven accepted captures.
Boxing/Shipping retains 1,707 passes and the same seven unapproved D8-A failures,
with 22 accepted captures; it closes normally after a delay, without assistance.
The fresh full-chain retry passes 32/32, live roles 48/48 and Create Warehouse
15/15; cleanup requires normal Quit of a verified empty instance and retaining
recovery files. The preceding failed chain remains a separate failure with
unproven cause. How-To/Diagnostic/Compare retains 421/421 prior checks and 31
reviewed captures, with immediate unassisted normal closure, unchanged pins and
no matching Application errors. This is not complete Slice 4be or human acceptance. See the
[owner completion result record](../../../invSys_fork/tests/integration/plan022_slice4be_owner_command_completion_results.md).

The real Receiving task now passes **421/421** packaged comparison/evaluator
checks, retaining all 376 prior checks and adding 45. How-To, Diagnostic and
Compare both show the same explicitly paired guide/run across pending, partial
and fully applied publication; only full application concludes. All 31 captures
are directly reviewed and hashed. Excel closes normally without assistance;
source/package pins and static limits remain unchanged, with no matching
Application errors. The same frozen candidate retains the release evidence below.
The earlier 242-pass readiness interruption remains separately recorded as an
incomplete run, not product RED. Test-only readiness coverage is 44/44 plus
78/78 privacy/replay checks; the successful live run needs only first-read Ready.
This is automated visible evidence, not human acceptance.

Direct-curation coverage now passes **77/77**, retaining all prior 71 checks and
adding native maximize/restore for Action Paths, Choose tracked actions and
Action Path guide. All **18** captures are directly reviewed and hashed. The
unchanged frozen candidate closes normally without assistance, preserves source
and package pins, and has no matching Application errors. This is test coverage
of existing behavior; no control or runtime contract changes.

The same integrity candidate retains preference restart **27/27**, Viewer
**94/94**, Boxing/Shipping **1,707 PASS plus seven pending D8-A failures**, and
evaluation **376/376**. Their **47** current captures are directly reviewed and
hashed. All gates close Excel normally without assistance, preserve source and
package pins, and have no matching Application errors. D8-A remains unapproved;
no known failure is reclassified as GREEN. Full-chain **32/32**, live-role
**48/48** and Create Warehouse **15/15** are also verified with unchanged
source/package pins and restored tracked reports. That chain requires assisted
normal cleanup of a verified empty Excel instance and retention of recovery
files; unattended cleanup is not claimed.

The integrity candidate now retains the complete **351/351** guide regression,
including all 46 published-edit checks. All 52 current captures are directly
reviewed and hashed. How-To/Diagnostic/Compare, saved preferences, invalidation,
incomplete/failed conclusions and immutable editing remain protected. Excel
closes normally; running sources/packages remain unchanged and no matching
Application errors occur. Supporting release gates are recorded above;
comprehensive coverage, transfer and human acceptance remain open.

Native maximize/restore is verified for the paired view and all three direct
curation surfaces, alongside their minimum/default/larger/restored dimensions.
Comprehensive control coverage, training transfer and human acceptance remain open.

The verified Operations comparison uses the existing controls and an explicit
maintenance grant in its generated author fixture; ordinary Viewer permissions
remain unchanged. The current runtime coverage step is the existing Admin UOM
Add/Remove/Reset commands, specified under D18.
Their initial packaged RED is 58 PASS / 68 expected FAIL: owning effects and all
43 setup/baseline checks pass, while eleven outcomes lack activity evidence and
held forms fail session/target binding. One of three inspected native captures
is rejected for a blank body. The isolated implementation now passes **126/126**,
with all five packages built/compiled and Operations cold start passing. All three
fresh native confirmations are directly reviewed and hashed; Excel closes normally,
source/package pins remain unchanged and no matching Application errors occur.
Static metrics are 249 components / 6,036 procedures / 132,551 lines, dynamic calls
9/45 and duplicate groups 192; all 28 prior limits pass. The missing Cancelled
choice in the expectation editor has its own actual-editor RED: 96 PASS and
exactly two expected failures, selecting and retaining the authored cancelled
step. Native cancellation, unchanged Config and existing checks pass; all six
captures are reviewed. The catalog-filtered candidate fix now passes **98/98**
on the new isolated package set, with all five builds/compiles, Operations cold
start, six reviewed fresh captures and normal Excel closure. Static metrics and
all 28 limits remain unchanged; all three report schemas pass.
The expanded Admin UOM gate is **225/225**, retaining all 126 prior checks.
Catalog compatibility, all twelve published action pairs, exact original
observations and policy/unknown-column preservation pass. Actual commands retain
their results with unavailable storage, older policy or disabled collection;
tracking notices match availability. Nine fresh confirmations are reviewed.
Normal closure, unchanged source/package pins and no matching Application errors
are verified for both 98/98 and 225/225 gates. Broader regression/release gates
remain pending; no operator acceptance is inferred from these tests.
The Settings regression retains all **191/191** prior checks, including restart,
Operations-only preferences and native maximize/restore. Ten captures are reviewed;
nine are usable. The initial General-tab image has unpainted controls, so fresh
UOM layout evidence remains required. Excel closes normally, sources stay unchanged
and no matching Application errors occur. This is an implementation checkpoint,
not completion of Slice 4be or Release 1.
Fresh General-tab coverage now passes **228/228**, retaining all 225 activity
checks. All eleven current captures are reviewed and usable, including loaded
Config/UOM lists and visible Add/Remove/Reset controls. The viewing checks change
no configuration or activity. Five instrumented compiles, normal closure,
unchanged runtime/package hashes and zero matching Application errors pass.
This replaces the missing General evidence without accepting the earlier image.
The frozen Admin UOM candidate now also passes full-chain **32/32**, live-role
**48/48** and Create Warehouse **15/15**, retaining prior check identities and
source/package hashes with restored tracked reports and no Application errors.
Cleanup requires normal Quit of an exactly verified empty test instance and
confirmation to retain recovery files; unattended cleanup is not claimed.
The same Admin UOM candidate retains curation/native layouts **77/77**, saved-view
restart **27/27**, published Viewer/filter/Shipping-state **94/94**, and complete
guide/published-edit/paired-view regression **351/351**, and actual Operations
comparison **421/421**, and Boxing/Shipping **1,707 PASS plus exactly seven known
D8-A failures**. Every prior GREEN identity and source/package hash is preserved;
all 129 captures are directly reviewed and hashed. Excel closes normally without
assistance in all six gates, with no matching Application errors. D8-A remains
unapproved and its failures are not GREEN. The UOM/Boxing terminal mapping now has
the focused evidence above; comprehensive coverage, transfer and human acceptance
remain open. The pending Settings refinement is not implementation evidence.

Before the native-layout extension, the source-integrity candidate passes **71/71** focused checks after four
behavioral RED failures. Private Core rejects malformed original RecordId and
attempt/result catalog/package/build disagreement while retaining valid neighbors.
All five packages build/compile; twelve current layout captures are reviewed.
Normal closure, unchanged source/package pins and zero matching Application
errors are verified. Existing size/dynamic-call/duplicate limits pass. No control
or schema changes. Supporting regressions are recorded above; full Slice 4be and
human acceptance remain open.

Direct tracked-action curation now passes **55/55** focused checks and **63/63**
expanded integration checks on the corrected isolated candidate. All five
packages build and compile. The source adapter verifies the published envelope
digest and retains its original body without changing either schema. The actual
published-reader/Edit/Save round trip preserves stable step IDs, empty SourceRun,
original observations and immutable predecessor linkage. All twelve library,
picker and editor captures are directly reviewed at minimum/default/larger/
restored sizes. Action Paths uses **Saved recordings** beside **Choose tracked
actions**, **Published guides** and **Create guide**; the existing empty-recording
unavailable notice does not prevent direct action selection. Normal unassisted
Excel closure, unchanged source/package pins and zero matching Application events
are verified. Static dynamic calls remain 9/45, duplicate groups 192 and all 28
prior size limits pass. Supporting regressions are in progress; human acceptance,
deployment, transfer and comprehensive remaining D18 scope remain open. Exact
evidence: code `tests/integration/plan022_slice4be_guide_action_curation_results.md`.
The following RED history predates this GREEN and is retained for traceability.

Supporting guide regression has a retained read-only COM interruption after
137 passing checks, not a completed acceptance result. A separately opt-in,
bounded harness retry for the exact rejected observational getters passes
78/78 offline checks after 70 PASS / 8 expected FAIL. It cannot replay operator
actions and changes no runtime/package/control. The full guide gate is restarted
with fresh disposable fixtures; its result remains pending.

Direct-curation source-integrity follow-up now has packaged **67 PASS / four
expected FAIL** over 71 checks. The actual picker accepts malformed result identity
and mismatched attempt/result catalog/package/build metadata despite valid inner/
outer hashes. All prior 63 checks and four valid-neighbor preservation checks pass.
Private Core validation must enforce existing D18 before a new candidate is tested.
The second broader guide attempt reaches 286 passing checks before an unrelated
COM dispatch interruption; no operator action is replayed. Normal closure and
unchanged source/package pins are verified; full regression remains incomplete.

The first isolated curation build compiles, but rejects valid published actions.
Published activity lines include their existing ContentSha256 envelope field;
guide observations require their original 26-field body. D18 now explicitly
requires checking that digest before copying the unchanged body from a detached
source. No schema is changed or hash check relaxed. Correct the focused test's
body comparison and rerun it against the retained candidate before fixing the
source adapter. Picker layout captures alone do not establish working curation.

Direct curation now has focused packaged **12 PASS / 41 expected FAIL**, 53 unique
typed checks, before runtime edits. Actual unrecorded Admin activity and publication,
all five instrumented compiles and preservation checks pass; only missing picker/
draft/save/guard behavior fails. The expanded run preserves all 49 preceding
identities/outcomes. Normal Excel closure, unchanged 175 source pins and 55 frozen
package pins, and zero matching Application events are verified. Exact evidence:
code `tests/integration/plan022_slice4be_guide_action_curation_results.md`.
Implementation, GREEN and full acceptance remain pending.

**Direct curation entry implemented; human acceptance pending:** D18 names
`frmActionPaths.btnChooseGuideActions` (**Choose tracked actions**) and the
Operations-owned `frmGuideActionPicker`, independently of any selected recording.
The picker uses `lblGuideActionSource`, `txtGuideActionSearch`, `lstGuideActions`,
`lblGuideActionStatus`, `btnCreateSelectedGuide` (**Create guide**) and
`btnCancelGuideActions` (**Cancel**). It defaults to 900 by 650 points, minimum
760 by 600, with the existing Action Paths and guide-editor sizes preserved.
Selection across search uses exact ActivityIds from the acknowledged loaded Events
publication and current ACTION_PATH_MAINT/visibility policy. Original observations
stay separate from authored order; no recorded run or conclusion is fabricated.
The guide uses unchanged schema 1 with empty SourceRun and an initially None
expectation. Changed selected source/context/policy/permission or picker closure
invalidates owned staging; repeated identical entry reuses it. Source reads and
non-save actions are non-mutating; explicit Save retains existing immutable
version behavior. Packaged behavioral RED precedes implementation; all acceptance
gates remain required. This is the D18 direct-curation refinement, not approval of
the pending Event Detail or D8-A proposals.

The corrected guide-edit candidate now passes full Release 1 chain **32/32**, live
roles **48/48**, and Create Warehouse **15/15**, preserving every prior chain/live
identity. All three tracked reports are restored; 233 source pins and 55 frozen
package pins remain unchanged, with zero matching Application events. Cleanup was
assisted: normal Quit followed a verified empty Excel instance, and its directly
reviewed recovery dialog retained files for later viewing before confirmation.
No force or recovery deletion occurred. Exact evidence is in
`tests/integration/plan022_slice4be_published_guide_edit_results.md` in the code
repository. Remaining D18 implementation and human acceptance stay open; this
checkpoint neither deploys the candidate nor approves the pending Event Detail
or D8-A proposals.

Diagnostic regression also retains **376/376** with all 19 captures directly reviewed
and hashed. Four awaiting sources, partial application and all-applied conclusion
remain visibly distinct; expectation editing, integrity rejection and exact selection
binding pass. Excel closes normally, sources/packages remain unchanged and matching
Application events are zero. The later live-role/full-chain gate is recorded above;
human acceptance remains open.

The corrected candidate retains Viewer **94/94** and Boxing/Shipping **1,707 prior
GREEN checks**, with exactly the seven already recorded pending D8-A Auth-recreation
failures. All 3 Viewer and 22 Boxing/Shipping captures are directly reviewed and
hashed. Both gates close Excel normally without intervention, preserve test/package
bytes and have zero matching Application events. Boxing's slower normal shutdown
is retained in the evidence. Human acceptance remains open; known Event Detail
scrolling is not accepted by these captures.

**Complete visible guide regression verified:** The unchanged corrected candidate
passes **351/351**, retaining all 305 prior checks and 46 published-guide edit
assertions. All 52 captures were individually reviewed and hash-verified, including
minimum/default/larger/restore layouts, native maximize/restore, scrolled diagnostic
results, unavailable evidence, reopened editing and preserved version conflict.
Excel closes normally; the Application event audit is clear; running sources and
packages are unchanged. The optional readonly retry was not needed. Maintenance
metrics remain unchanged and all 28 module-size limits pass. Role regressions,
live roles, full chain and human
acceptance remain separate gates. The earlier interrupted attempt remains evidence
of an unproven COM cause, not a diagnosed runtime defect or architecture approval.

Fresh-process preference on the corrected guide-edit candidate now passes **27/27**.
The original owned Excel exits normally before a different verified process opens
Operations/Core/Domain without Admin. Saved Compare both overrides the previous
unsaved How-To switch; explicit guide/run selection retains exact identities and
creates no evaluation. All three captures were individually reviewed. Final closure,
unchanged Config/training/probe/source/package bytes and zero matching Application
events are verified. This supplements the complete visible gate above.

**Published-guide editing and notices have isolated GREEN:** The initial **17 PASS /
34 expected FAIL** becomes **51/51**. Visible review then finds a blank draft notice;
the follow-up establishes **55 PASS / three expected notice FAIL** before correction.
The corrected candidate now passes **58/58**, including all 46 edit assertions.
Five packages compile; normal closure, zero matching Application events and unchanged
running sources/candidate are verified. Ten captures were directly reviewed across
four reader/editor sizes, reopen and conflict. The normal draft notice is retained;
the reader status sits beneath provenance and appends Core's explicit edit reason
while preserving the read notice. Minimum/default sizes and controls stay the same.
The reviewed formatter consolidation restores duplicate groups to 192, dynamic calls
stay 9/45, and all 28 prior module-size limits hold. Broader acceptance remains
pending; neither separate architecture proposal is approved. Earlier COM interruption
remains harness evidence.

The first broader edit regression is interrupted at **286 console-observed passes /
one harness failure** before reaching the edit assertions. An unpainted owned view
and rejected readonly Count call are preserved. Fixture cleanup then prevents the
typed result and controller exit record from being written; those records are not
reconstructed as runtime results. The exact empty owned Excel instance closes by
assisted normal Quit. Focused 58/58 remains valid; report-retention tooling repair
and the complete broader retry recorded above address the interrupted gate. No runtime fix or full acceptance is
claimed from this interruption.

Supporting tooling now passes 8/8 offline result-retention and 38/38 readonly
probe/privacy checks. The optional retry is bounded to the exact Action Path view
Count getter and two observed COM rejections; other callbacks keep single execution.
First-failure evidence remains. Runtime packages are unchanged and the full broader
retry now passes as recorded above. Automatic review blocked removal of the leftover generated
temporary fixture; it is retained while fresh isolated fixtures are used.

**Paired preference restart verified on the isolated candidate:** The focused
actual-handler gate passes **27/27**, including all 15 restart checks. Normal
owned-instance closure precedes a different Excel process loading Operations and
Core/Domain without Admin. Settings and the explicitly paired view restore Compare
both rather than the unsaved How-To choice; fresh entry creates no automatic pair
or conclusion. Config/training/probe bytes and running sources remain unchanged.
Final Excel closure is normal, with zero matching Application events. All three
new captures were directly reviewed and hash-verified. This supplements the full
visible 305/305 and retained earlier regressions; no runtime change or new contract
was needed. Human acceptance, Edit implementation, direct curation, transfer and
broader Slice 4be completion remain open.

**Earlier paired preference restart attempt:** Its first attempt retains all 294
preceding passes, adds three passing actual-handler preference checks and then
fails in the harness while hashing probe XLAMs still held writable by Excel:
297 PASS / one harness failure. Excel closes normally; zero matching Application
events and unchanged running sources are verified. The new unsaved How-To capture
was directly reviewed. No fresh-session result or runtime RED is claimed. The
focused retry creates its guide and separate run through accepted handlers, moves
hashing after normal closure and reopens Operations without Admin. This supplements
the unchanged full regression evidence; it does not replace it or approve either
pending architecture proposal.

**4be.5 discovered control; isolated implementation, acceptance pending:** Published guides
`btnEditPublishedGuide`, **Edit guide**, opens the existing Action Path guide editor
for the exact selected ID/version/hash with ACTION_PATH_MAINT. No observed-run
selection is required or substituted. Reopen restores authored fields, stable
authored/expected StepIds and original source evidence; Save appends an immutable
revision of the same guide. Repeated entry retains staging; Cancel discards it.
An occupied next version reports conflict while preserving edits. Current
permission/policy/integrity and captured selection/context are checked in Core;
restricted content is never silently dropped to save. Closing/changing the owning
reader invalidates its draft and child expectation editor. Existing read/Use access,
advisory boundaries and default/minimum layouts remain. The normative D18
published-guide editing refinement and Plan 022 govern the recorded entry RED,
focused GREEN, reviewed layouts and pending broader regression evidence. This records
no runtime or human acceptance and does not approve either pending proposal.

**4be.5 controls; isolated candidate, acceptance pending:** Action Paths `btnViewActionPath`,
**View guide and run**, opens reusable Operations `frmActionPathView` for the
explicitly staged exact guide and selected recording. `cboActionPathView` selects
How-To, Diagnostic or Compare both; locked `txtActionPathHowTo` and
`txtActionPathDiagnostic` distinguish authored instructions from actual selected-run
observations/results. `lblActionPathPair`, `lblActionPathViewStatus`,
`btnRefreshActionPathView` and `btnCloseActionPathView` show provenance/status and
provide read-only Refresh/Close. Fresh open uses the saved effective preference;
local switching never saves it or evaluates. Settings and the existing library's
Evaluate keep their explicit scopes. Changed pair/context invalidates this view;
reopen explicitly. Default/minimum 960x680/840x600 and larger/maximized/restored
layouts must remain readable. D18's paired-presentation refinement governs current
policy/integrity, capture-off availability, None expectations and exact saved-result
association. Existing library observations stay available. These training controls
are excluded from activity capture. Packaged missing-control RED is **207 PASS /
36 expected FAIL**, preserving all 204 prior identities, with normal closure and
zero matching Application events. Core/view/library implementation builds and
compiles in all five isolated packages; focused GREEN is **243/243**, including
all 39 presentation and 204 preceding checks. Slow shutdown completes normally
without intervention and with zero matching Application events. Visible and
broader acceptance remain pending. Static duplicates/dynamic calls and all
28 preceding module-size limits hold. The library's compact
section label reads **Observed controls / Saved result** beside the new entry;
the original evidence and saved-result panes retain their separate meanings.

The first expanded visible attempt retains all 243 focused identities with
272 PASS / one harness failure after missing-step captures. Excel rejects a generic
control call; cleanup receives `0x800AC472`. The exact control/action is unproven.
Excel closes normally, with zero matching Application events and unchanged
candidate hashes. All 30 captures are retained, without claiming that every image
was reviewed. Safe stage diagnostics are added for the retry. This attempt is
neither product RED nor a completed visible gate.

The retry records 255 PASS / one harness failure after the saved Diagnostic choice:
all 204 guide-binding and 233/243 focused identities are reached, with ten focused
checks not reached. All 25 captures were individually reviewed. Normal closure,
zero matching Application events and unchanged packages are verified. Shared
failure-boundary diagnostics and tests for historical unavailable steps/current
unreadable policy are pending; no runtime behavior changes. Independent Viewer/
filter/Shipping state passes 94/94 with immediate closure, zero matching
Application events and three reviewed captures. The known Shipping heading
adjacency and pending Event Detail scrolling issue remain open, along with the
remaining presentation and release gates.

Boxing/Shipping retains all 1,707 previous GREENs with exactly seven pending D8-A
findings. Normal closure after slow shutdown, zero matching Application events and
unchanged package hashes are verified. All 22 captures were individually reviewed;
the owned-form capture helper now exposes the expected denied/stale-session
Shipping notices. This changes capture tooling only. Business success and tracking
unavailability remain visibly separate. No pending architecture decision, layout
limitation, paired visible gate or full-release requirement is waived.

Evaluation on the same frozen candidate passes 376/376, preserving all preceding
identities, with immediate normal Excel closure and zero matching Application
events. All 19 captures were individually reviewed and hash-verified. Pending and
partial publication remain Awaiting; only full application shows Conclusion
observed. The expectation editor fits minimum/default/large layouts and displays
ordered outcomes, retry choices and explicit conclusion selection correctly.
This does not close the paired visible gate or full Release 1 chain.

The paired candidate subsequently passes full chain 32/32, ordered live roles
48/48 and Create Warehouse 15/15, retaining preceding identities and restoring
all three tracked generated reports byte-for-byte. Zero matching Application
events and unchanged frozen packages are verified. Cleanup required verified
empty-instance normal Quit and reviewed recovery retention, without forced
termination or deletion. Record this as assisted cleanup; paired visible acceptance,
human UAT and full Slice 4be completion remain open.

The next expanded visible run retains all 243 focused identities with 294 PASS /
one harness failure, normal closure, zero matching Application events and unchanged
packages/test sources. All 39 captures were reviewed and hash-verified, including
minimum-size complete match/extra identities, missing/rejected/None cases,
capture-off historical results and same-session visibility clearing. Historical
unavailable-evidence preparation fails before its presentation checks: the test
incorrectly expects Stopped after an excluded command, while the recorder's
existing interruption path closes Incomplete. Correct that fixture and retain
sanitized count/flag evidence; no runtime contract changes. The expanded gate,
final unavailable-policy cases and fresh-process paired preference remain pending.

The corrected full visible retry now passes **305/305**, retaining all 294 preceding
passes and all 243 focused identities. Its 11 new checks prove the actual Incomplete
capture gap, both unavailable expected steps, clearing under dirty/unreadable Config,
preservation of unsaved edits and stored bytes, and restoration of the same historical
evaluation. Excel closes normally; zero matching Application events and unchanged
packages/test sources are verified. Review combines the 39 earlier reviewed captures
with three new availability captures on the same frozen candidate; all reviewed hashes
are checked, without claiming every retry image was directly reviewed. Static metrics
and all 28 prior module-size limits hold. Fresh-process paired preference, human UAT,
remaining D18 scope and the pending Event Detail/D8-A decisions remain open.

**Guide-to-run controls (isolated candidate; acceptance pending):** D18 names
`lblGuideObservedRun` and `btnUseGuideForRun`, **Use for selected run**, in the
Operations Published guides reader. The label names the explicitly selected
recording/journal version captured when the operator opens that reader. Its action
stages the exact selected guide version's expectation; it never chooses the guide's
source run or evaluates automatically. Ordinary permitted readers need no maintenance
capability. Changed run/version/context or unavailable guide evidence prevents use;
reopen from the intended recording to bind it. Browsing/refresh and closing the
reader do not replace or discard explicitly staged intent. The existing separate
Evaluate action remains responsible for immutable diagnostics. Minimum/default
760x600/900x650, current visibility and excluded training-control capture rules apply.
Actual packaged missing-behavior RED is **171 PASS / 33 expected FAIL**, preserving
all preceding 166 identities. Every failure belongs to the new guide binding;
focused GREEN is **204/204**, including all 37 guide-binding checks. The visible
packaged gate passes **214/214**, retaining all focused 204 and preceding visible
177 identities. All 15 captures were directly reviewed: guide/run provenance,
minimum/default/larger/restored layouts, staged intent and the separately evaluated
result are readable. Excel closes normally, with zero matching Application events.
Earlier capture failures remain recorded. Candidate Viewer regression passes
**94/94** and Boxing/Shipping retains **1,707 PASS / seven unchanged D8-A FAIL**;
both close normally with zero matching Application events. All three Viewer and
22 Boxing/Shipping images were reviewed. Individual-file inspection confirms
correct Boxing zero-quantity rejection and accepted-Unbox feedback, correcting an
earlier batch-review filename association. Some Shipping regions remain unpainted
and need focused capture/painting comparison; those images do not satisfy that
visible gate. Evaluation now passes **376/376**, retaining every prior identity;
all 19 images were individually reviewed, with normal closure and zero matching
Application events. The candidate chain fails **5/1**, live roles **32/1**, at the
processor automation boundary during projection rebuild (RPC `0x800706BE`);
Create Warehouse passes **15/15**. Its cleanup needed normal Quit of verified
empty test Excel and reviewed recovery retention. Tracked reports are restored;
zero matching Application events do not establish the native cause. Full-chain
and human acceptance remain open; these results do not accept the paired views.
The strict owned-foreground Viewer capture rerun also passes 94/94, closes normally
and records zero matching Application events. Its three individually reviewed
images include fully painted Shipping Hold/Not Shipped feedback. The adjacent
headings remain a layout limitation; permission-denied/stale-session captures
still need the broader Shipping regression.
The isolated candidate builds and all five packages compile. Its six changed
existing components and one new private Core helper preserve the static duplicate,
dynamic-call and preceding module-size limits.

**Current Event Detail candidate:** The isolated overflow candidate changes only
Operations `frmEventDetail`, sizing locked field columns for their original text.
Focused RED is 37 PASS / four expected FAIL; behavioral GREEN is **41/41**, retaining
all 34 preceding identities. Build and all-five-package compile pass; static
duplicates/dynamic calls and all 28 preceding module limits do not regress.
Viewer regression passes **94/94**; its three captures were reviewed. Activity
labels and filters are readable; Shipping feedback is fully painted, while the
adjacent System Key/Alternative headings remain a limitation. Candidate
Boxing/Shipping retains all 1,714 checks at **1,707 PASS / seven unchanged D8-A FAIL**,
with zero matching Application events and all 22 captures directly reviewed.
Immediate terminal Excel closure was False; the strict closure guard passed before
the next gate started 171 ms later, without intervention. Complete visible
scrolling is not yet established: three later 41/41 capture runs show a scrollbar
without demonstrated movement. Evaluation regression passes **376/376**, retaining
all preceding identities, with normal closure, zero matching Application events
and all 19 captures directly reviewed. The candidate's first two full-chain runs
failed (5/1 each; live roles 36/1 and 32/1; Create Warehouse 15/15 each). A stage
separator correction fixes the first report's misleading Production label; it
does not fix the RPC failure. Recovery files were retained and tracked reports
restored after normal closure of verified empty test Excel processes. Accepted
deployment is unchanged. See [overflow evidence](../../../invSys_fork/tests/integration/plan022_slice4be_detail_overflow_results.md).
The subsequent run passes **32/32 chain, 48/48 live roles and 15/15 Create Warehouse**,
preserving prior identities, with zero matching Application events. Final cleanup
needed normal Quit of verified empty test Excel and reviewed recovery-file retention;
this is an assisted functional pass. Excel is closed and tracked reports restored.
Immediate post-input detail images still do not prove scrolling; that visible gate
remains open independently of the new guide-binding candidate.
The guide-binding candidate's visible-host detail test also passes 41/41 with
normal closure and zero matching Application events. All seven images were
reviewed; typed application visibility and verified input geometry still produce
no visible scroll movement. A disposable locked/unlocked comparison is pending,
without changing the runtime lock contract.
That comparison now demonstrates horizontal movement only while temporarily
unlocked, with unchanged field values and verified restoration of `Locked=True`.
The 41 checks pass and Excel closes normally. D18's explicit pending proposal
would allow `lstEventFields.Locked=False` for selection/scrolling while retaining
non-editable field values. It is **not approved or implemented**; the current
runtime lock requirement still governs. Native-scroll RED/GREEN and source-byte
preservation are required if the proposal is approved.
The protecting native-input RED now passes 42 checks and fails only actual
horizontal movement, retaining every previous 41-check identity. Field values
remain unchanged, Excel closes normally and the native event audit is empty.
The locked runtime remains unchanged while approval is pending.

**Preceding expectation-candidate evidence:** The visible guide gate passes
**177/177**, preserving all 166 focused identities and adding nine directly
reviewed guide/reader/expectation captures plus startup/package-state assertions.
All nine captures satisfy the native foreground guard without invoking the
experimental accessibility fallback. The fallback was subsequently discarded
after its label-only calibration target could not receive focus; no accessibility
dependency or focus-policy workaround remains. The earlier 204/204 combined gate
retains its scope. Runtime remains **827a427** and accepted deployment is unchanged.

The full-chain retry passes **32/32**, retaining every prior chain identity,
with live roles **48/48** and Create Warehouse **15/15**. This is an assisted
functional pass: a verified empty Excel residual was closed normally and recovery
files were explicitly retained. The preceding RPC failure remains recorded;
neither result establishes its cause or unattended recovery reliability. Both
windows and the guide gate have zero Application events 1000/1001/1002. All 30
frozen package hashes and both unrelated documents remain unchanged. Event Detail
passes 34/34 with three reviewed captures in the experimental-helper run; its
default/restored Coverage clipping remains open. The retained native helper passes
Viewer/filter/Shipping state 94/94, preserving all prior identities; activity and
filter images are readable, but the Shipping image is partially painted and does
not establish complete visible feedback. Boxing/Shipping preserves all 1,714
identities at **1,707 PASS / seven known D8-A FAIL**, with normal Excel closure
and zero matching Application events. All 22 images were reviewed; stale-session
feedback is fully painted in this run. Detail clipping and adjacent Shipping
System Key/Alternative headings remain readability limitations. Evaluation passes
**376/376**, preserving every prior identity, with normal closure and zero native
Application events. All 19 captures were reviewed: 15 diagnostic and four editor
views. The detail overflow RED then reaches **37 PASS / four expected FAIL**,
preserving all prior 34 identities; runtime remains unchanged before correction.
Full Slice 4be,
comparison features, physical deployment and human Release 1 acceptance remain open.
Visible/chain evidence checkpoint: code **ba7cfd0**, pushed to main; runtime
remains **827a427** and the retained test helper is **66f909d**.

**Preceding Viewer startup comparison:** Writable temporary XLAM copies whose probes
remain unsaved reproduce error 440 (18 PASS / two startup FAIL). Compiling and
saving the probes in those isolated copies passes 20/20, including the actual
public opening/reuse callback, visible Excel, captured context, loaded package
paths, warehouse preservation and the saved/reopened workbook. Neither comparison
performs a calibration warm-up. Runtime remains 827a427; this is a harness-state
finding, not a new control contract or product fix. SavedCopies is now available
for the compiled guide-expectation gate. After metadata-reader harness corrections,
83 checks pass before the first foreground capture fails. Keeping a saved/reopened
ordinary workbook open gives 84 PASS / two FAIL: foreground remains elsewhere
despite visible Excel and an enabled/non-minimized form, and the workbook's
in-memory Saved-state check fails. Its exact path and closed-file hash are preserved;
the cause of the Saved-state change is unproven. Neither attempt produces a PNG;
both controllers close Excel. These findings do not complete visible acceptance.
Calibration remains opt-in, and frozen inputs are never saved or replaced.
The interrupted shown-form attempt has no final result or proven normal cleanup;
four temporary fixture references remained in local settings and the original
in-memory snapshot was unavailable. Later normal cleanup does not establish
restoration of that earlier selection. Exact reports and scope are in the
maintained capture-diagnostic evidence. Eighteen completed startup observations
have verified counts/native-event windows; eight invalid option combinations are
rejected before Excel starts. Nine scripts parse and all 30 frozen packages plus
both unrelated documents are preserved. Full-chain regression is next; full
Slice 4be/Release 1 acceptance remains open.
Saved-probe/capture diagnostic checkpoint: code **66f909d**, pushed to main;
runtime remains **827a427**. The later full-chain result is recorded above.

**Viewer startup diagnostic scope:** Assignment of Excel.Visible=True does not
prove its resulting state. The default-startup focused trace reads Boolean False
and opens/reuses the visible modeless Viewer (15/15). Early-visible setup reads
Boolean True and fails at SetWarehouse's caption assignment (14 PASS / two
startup FAIL). The saved/reopened ordinary workbook case also fails there
(16 PASS / two startup FAIL), preserving its active identity, Saved state and
closed-file hash. All three compile five instrumented packages and preserve
context, warehouse bytes, publication/Shipping authority and normal cleanup.
The earlier 166/166 and 204/204 did not measure application visibility at entry;
their default-startup scope is retained. Extended event tracing and the reduced
Viewer-only probe set each report 16 PASS / two startup FAIL: initialization
returns, and no Layout or Activate handler runs before the caption failure.
Fixed labels and numeric errors are diagnostic only; the cause remains unresolved.
All nine startup attempts close Excel and have zero Application events 1000/1001/
1002 in their measured windows. Eight scripts parse, 91 links resolve, and all
30 package hashes plus both unrelated documents are preserved. The saved-probe
comparison above supersedes the then-planned blank-caption diagnosis. No control, runtime or
normative contract change or failure correction is claimed.
Startup diagnostic checkpoint: code **cda7ecb**, pushed to main; runtime remains
**827a427**. Four invalid diagnostic option combinations are rejected before
Excel setup. Excel and both new diagnostic controllers are closed.

**Latest combined gate:** The guide-expectation candidate passes **204/204**,
retaining every preceding 170 combined identity and all 166 focused protecting
identities. Exit 0; Excel closes normally after the immediate controller check.
The extended measured window has zero Application events 1000/1001/1002. All 30
package hashes and both unrelated documents remain unchanged. A blank-form
capture comparison succeeds with hidden and visible Excel, so hidden Excel alone
does not reproduce the packaged foreground failure. Its restored-hidden image
has a title bar but no rendered form body despite capture success and expected
dimensions. All three images are reviewed; this is not product visible evidence.
A separate packaged setup diagnostic keeps Excel visible from startup with
unchanged capture guards. It stops **9 PASS / one harness FAIL** at Viewer entry,
before guide behavior. The inspected Visual Basic dialog reports Automation
error 440; Debug locates `modInventoryViewer.OpenInventoryViewer` at
`mInventoryViewer.SetWarehouse warehouseId`. This is a stopped-call location,
not a proven cause. Reviewed VBE Reset ends the diagnostic; its caller then
returns `0x800A9C68`, and normal cleanup closes Excel. The measured window has
zero Application events 1000/1001/1002. All 30 package hashes and both unrelated
documents remain unchanged. Six scripts parse and 91 local links resolve.
No control/runtime contract or accepted deployment changes. See the maintained guide-expectation and capture
diagnostic evidence for exact reports. Remaining broader and release gates stay open.
Combined regression/diagnostic checkpoint: code **5b0505e**, pushed to main;
runtime remains **827a427**. Excel and both diagnostic/regression controllers are
closed. The subsequent startup and saved-probe comparisons above extend this evidence.

**Guide-expectation implementation gate:** The isolated candidate implements
`btnGuideExpectedConclusion` (**Expected conclusion**) and
`lblGuideExpectationSummary` in `frmActionPathGuide`, preserving its default and
minimum dimensions. The shared editor explicitly says **Use for this guide**.
None, repeated expected steps, retry choices, four editor layouts, stage-only
summary, immutable first/next saves, scope isolation, Cancel and current
policy/capability/target guards pass: **166/166**, retaining every protecting
identity. Five packages build/compile; Operations cold start passes. Exactly
seven of 234 compiled components change. Normal Excel closure is verified after
the successful controller's immediate check still saw the process.
An earlier first-Save screenshot fails its foreground check after 81 passing
behaviors; no PNG or visual acceptance results. The diagnostic now records only
window/process/class identities and activation result on failure, retaining the
same ownership/foreground guards. The separate diagnostic run also stops at
81 PASS / one harness FAIL, with no PNG: all three attempts leave VS Code in
front of the intended Excel form despite reported activation success. The cause
is unresolved. Excel closes and no Application events 1000/1001/1002 occur in
the measured capture window. Static duplicate groups decrease 193 to 192,
dynamic counts remain 9/45 and all 28 existing module limits pass. All 30 package
hashes and both unrelated documents are preserved; four scripts parse and 89
local links resolve. Build/compile/behavior native windows also have zero
Application events 1000/1001/1002 through verified cleanup. At that checkpoint,
broader candidate regressions, visible evidence and full-chain acceptance remained
open; the newer results above extend that scope. Comparison/release gates stay open.
See the maintained guide-expectation evidence for exact reports and commands.
Focused implementation checkpoint: code **827a427**, pushed to main. This is
not complete Slice 4be or Release 1 acceptance; accepted deployment is unchanged.

**Preceding reader broader gates and guide-expectation RED:** Reader-candidate evaluation passes 376/376 with every
preceding identity retained, Excel closed and zero Application events 1000/1001/
1002. All 15 diagnostic captures are directly reviewed. The full-chain attempt
fails 5 PASS / one harness FAIL; live roles stop at Run Receiving ConfirmWrites
with 14 PASS / one harness FAIL (`0x80020009`), while Create Warehouse is 15/15.
The zero-event native window does not identify a cause. Normal empty-instance
Quit and an inspected retain-recovery-files choice allow cleanup; local settings
and tracked reports are restored. No forced termination or accepted deployment
change occurs. Candidate/frozen packages and unrelated documents are preserved.
Guide-expectation RED completes independently: **136 PASS / 30 expected FAIL**,
166 total, retaining all 132 prior identities with no harness exception. Missing
entry, guide scope, staged summary and immutable definitions are the expected
failures; four new preservation checks pass. Excel closes, 25 frozen package
hashes and both unrelated documents are preserved, and its measured window has
zero Application events 1000/1001/1002. This RED precedes the implementation GREEN above.
The detailed reader evidence below records exact paths and visible limitations.
At the verified RED/evidence checkpoint **a5babcb**, runtime was **fdcfac9**;
the later implementation GREEN is recorded above.

**4be.5 guide-expectation control contract:** D18's guide-expectation authoring
refinement adds `btnGuideExpectedConclusion` (**Expected conclusion**)
and `lblGuideExpectationSummary` to `frmActionPathGuide`. They share its top
provenance area while preserving the existing default/minimum sizes. The shared
`frmActionPathExpectation` uses **Use for this guide** and guide-specific help.
None is the initial definition; captured success does not supply an expectation.
Use stages only in the captured, permission-checked guide draft; Save guide
publishes it with that immutable version. Cancel and scope/context/policy/capability
loss cannot leak intent between drafts or change saved observations. These new
controls now pass the focused GREEN above, following actual packaged RED.
Reader GREEN and all remaining comparison/release gates retain their scope below.
At the prepared-test checkpoint, code was **7c11619**, pushed; runtime was **fdcfac9**.
Four changed PowerShell scripts parse, 89 local links resolve, and all 25 frozen
package hashes plus both unrelated documents were preserved. That checkpoint did
not claim RED execution or visible capture; the later results above provide them.

**Reader candidate:** The isolated published-guide reader builds and compiles in
all five packages; Operations cold start passes. Its controls retain exact
version/hash selection, locked authored/observed panes and captured ownership.
Core validates predecessor links and current policy through a shared private
recording/guide read guard. Static evidence is 241 components / 5,951 procedures /
131,237 lines, with duplicate groups reduced to 193, dynamic calls unchanged at
9/45 and all 28 existing module limits retained. The protecting gate passes
132/132, preserving every RED identity. Excel closes, 25 current/frozen package
hashes and both unrelated documents are unchanged, and build/compile/test windows
have no Application events 1000/1001/1002. Focused behavioral acceptance does not
complete the visible, broader regression, deployment or full Release 1 gates.
The dedicated Save/reader capture run passes 135/135, including all 132 protecting
identities and three directly reviewed images. Publication wording, exact version
labels, authored instructions and original observations fit visibly. Excel closes,
25 package hashes and both unrelated documents are preserved, and its run has
no Application events 1000/1001/1002. Static evidence is refreshed with unchanged
metrics. Serial recording/detail/Viewer/Boxing/evaluation/full-chain regressions
are running. Automated captures are not human or full Release 1 acceptance;
preceding RED is retained below.
Focused reader implementation checkpoint: code **fdcfac9**, pushed to main.
The isolated candidate remains under serial regression; no deployment changed.

**Completed reader regressions:** Combined recording/guide/Save/reader is
170/170 (all 105 preceding combined checks retained), Event Detail 34/34 and
Viewer/filter/Shipping state 94/94 (all preceding identities retained). Each
exits 0 with Excel closed and zero Application events 1000/1001/1002. Candidate
hashes and unrelated documents are preserved. Exact report references and time
windows are in the maintained published-guide evidence linked below. These
completed gates do not establish the pending Boxing/Shipping, evaluation or
full-chain result; the separate directly reviewed three-image gate retains its
scope. D8-A remains unapproved.

Boxing/Shipping subsequently retains all 1,714 preceding checks and 18 owner
observations: 1,707 PASS / seven unchanged D8-A FAIL. Immediate cleanup was
pending; the evaluation preflight then verifies no Excel. Its extended window
has zero Application events 1000/1001/1002 and candidate/user hashes remain
unchanged. Evaluation/full-chain and direct Boxing-image review remain pending.
Subsequent direct review covers all 22 Boxing-run PNG captures, including
accepted/rejected Make/Unbox, separate tracking feedback and published evidence.
The stale-session screenshot is only partially painted, so complete visible
stale-session feedback remains unproven; the Coverage-width issue also remains.
Evaluation and full-chain gates remain pending.
Six completed detail/Viewer images are now directly reviewed. They expose an
open readability issue: the long Coverage field is clipped at Event Detail's
default/restored width, though readable maximized. This does not change the
contract or justify full visible acceptance; a focused protecting case and
compatible presentation refinement are required before a runtime correction.

**Next 4be.5 reader controls:** Architecture D18's published-guide reader
refinement names `btnPublishedGuides` (**Published guides**) in Action Paths and
the reusable Operations-owned `frmActionPathLibrary` (**Published guides**).
Its controls are `txtGuideSearch`, `lstPublishedGuides`, `btnRefreshGuides`,
locked `txtPublishedInstructions`/`txtPublishedObservations`,
`lblPublishedGuideSource`, `lblPublishedGuideStatus` and `btnCloseGuides`.
Search uses name/tags/ID; selection binds an exact immutable version and hash.
Signed-in ordinary readers require no ACTION_PATH_MAINT. Each action revalidates
context/current policy; hidden steps/evidence stay hidden. Authored instructions
and observed controls retain separate order and provenance. The default is
900 by 650 points, minimum 760 by 600. These controls are not implemented or
accepted yet: actual packaged missing-behavior RED precedes runtime changes.
The unchanged Save candidate completes **102 PASS / 30 expected reader FAIL**,
132 total, preserving all 97 prior GREENs without a harness exception. Entry,
search, exact-version display, policy/integrity and ordinary-reader access are
missing. Five new source/read-only preservation checks pass. Excel closes,
20 package hashes and both unrelated documents are preserved, and the run has
zero Application events 1000/1001/1002. See the
[published-guide RED evidence](../../../invSys_fork/tests/integration/plan022_slice4be_guide_library_results.md).
Test/evaluation checkpoint: code **627a961**, pushed to main; runtime remains
**c3bb22b**. Reader implementation follows this verified RED.
Full guide editing, both presentations/comparison, transfer and R1 acceptance
remain open. The preceding Save gate remains recorded below.

**Current Save guide result:** The corrected isolated candidate passes all 97
protecting checks, five-package build/explicit compile and Operations cold start.
First/next immutable versions, original observations, source/package provenance,
stable steps, oversize/conflict rejection, Cancel and current policy/permission/
target guards pass through the actual editor. All four editor layouts fit Save
and publication wording. Static evidence retains 194 duplicate groups, 9/45
dynamic calls and all 28 module limits. Excel closes, 20 package hashes and both
unrelated documents remain unchanged, and ten audited windows have no Application
events 1000/1001/1002. Current screenshots and broader regression/full-chain/
deployed/NAS/human acceptance remain open. No accepted deployment was changed.
Focused implementation checkpoint: code **c3bb22b**, pushed to main. The full
evaluation regression now passes 376/376 against the same isolated candidate,
retaining every prior check. All 15 pending/partially applied/applied diagnostic
captures were directly reviewed across the supported layouts/source viewport.
Only all applied terminal references display Conclusion observed; Stopped remains
capture lifecycle. Terminal exit is 0 with Excel closed, candidate/user-document
hashes preserved and zero Application events 1000/1001/1002 in the run window.
Save editor captures and the remaining release gates are still open.

**Save implementation history:** The initial isolated candidate adds Save guide and
permanent publication wording to the existing editor. Core stages a separate
guide record and appends immutable versions with exact prior links. Unclosed
sources display Interrupted. All five packages compile and Operations cold start
passes; its initial focused GREEN attempt is pending at that checkpoint. Fresh static evidence
retains 194 duplicate groups, 9/45 dynamic calls and all 28 existing module limits.
This is candidate status, not accepted guide persistence or full Release 1 UAT.
The behavioral attempt reaches 80 PASS / 17 publication-dependent FAIL. A
disposable trace identifies rejection of the existing REQUESTED RecordId =
ActivityId relationship. The normative clarification preserves that source
relationship while keeping guide/Step identities distinct; the corrected GREEN
is recorded above. Two capture attempts fail the foreground guard independently,
so current Save guide visible evidence is not yet accepted.

**Next test entry -- Save guide:** D18's immutable guide-save refinement adds
proposed `btnSaveGuide` (**Save guide**) to `frmActionPathGuide`, with wording that
Save publishes a version for permitted Viewers in this warehouse. Current editor
sizes remain unchanged. Core will validate the captured source, current policy
and ACTION_PATH_MAINT before appending a new immutable guide version. Cancel will
discard unsaved edits while preserving saved versions. The actual packaged Save
handler, first/next versions, rejection paths and source preservation require RED
before implementation. The corrected focused test completes 97 checks: 71 PASS /
26 expected missing-save and unclosed-source-label FAIL, retaining all 67 preceding
Viewer/draft GREENs without a harness exception. Source preservation and fixture
restoration pass; Excel closes and frozen packages remain unchanged. This control
and persistence are not yet implemented or accepted. See the
[Save guide RED evidence](../../../invSys_fork/tests/integration/plan022_slice4be_guide_save_results.md).
Test checkpoint: code **e96863d**, pushed to main; runtime remains **b10b301**.

**Current implementation status:** The corrected isolated guide candidate compiles
in all five packages and passes 72/72 focused checks: all 67 protecting identities
plus five actual editor captures. Reordered/minimum/default/larger/restored views
were directly reviewed. Source evidence, draft reuse, step identity/order, Cancel,
context invalidation and ordinary-reader denial pass through packaged controls.
The initial policy-hash rejection and its correction remain recorded in the guide
evidence. Combined recording/guide passes 105/105 and Event Detail passes 34/34,
both with terminal exit 0 and Excel closed. Subsequent Viewer/filter/Shipping state
passes 94/94, evaluation 376/376, and Boxing/Shipping 1,707 PASS / seven known
unapproved D8-A FAIL. The chain terminates at 5 PASS / one RPC harness FAIL;
live roles reach 32 PASS / one harness FAIL, Create Warehouse 15/15. Tracked
reports are restored and Excel closes after verified empty-session Quit and
visible recovery-file retention. No native repair or full-chain acceptance is
claimed. Human, deployed/NAS and full guide acceptance remain open. Accepted
packages are unchanged. Save guide's earlier foreground-capture and stale fixture
Viewer failures remain documented separately from the corrected behavioral RED.

**4be.5 guide draft entry:** Under the approved D18 refinement, the Action Paths
library adds `btnCreateGuide` (**Create guide**) for a permitted selected recording
and ACTION_PATH_MAINT. It opens/reuses `frmActionPathGuide` (**Action Path guide**)
bound to that exact source run/version and captured Viewer context. Editor
controls are `txtGuideName`, `txtGuideTags`, `txtGuideInstructions`, `lstGuideSteps`,
`txtGuideStepInstruction`, `btnGuideStepUp`, `btnGuideStepDown`, `btnRemoveGuideStep`,
locked `txtGuideEvidence`, `lblGuideSource`, `lblGuideStatus` and `btnCancelGuide`.
Authored instructions remain distinct from observed controls/outcomes. Draft edits
and Cancel write no training, source or authority files. Historical D13 test entry:
The first meaningful focused RED is 41 PASS / 14 expected missing-entry/editor FAIL.
The expanded test establishes 41 PASS / 26 expected FAIL, retaining all 55 preceding
identities and 38 baseline Viewer GREENs. It covers authored labels/tags, stable step IDs, actual Move up/
Move down/Remove actions, source-order preservation, layout and clearing of stale
evidence. Editor default/minimum sizes are 900 by 650 / 760 by 600 points;
its selected step value is the stable StepId. The locked evidence pane retains
permitted original observations independently of guide step order or omissions.
Two earlier attempts stopped at fixture capability-call/grant errors, not product
RED; the guide fixture now explicitly grants ACTION_PATH_MAINT. Production permissions
are unchanged. Draft implementation now has focused GREEN and automated visible
evidence as recorded above; remaining acceptance is pending. Save/version/publication,
search, How-To/Diagnostic/Compare, export/import and full Release 1 remain required.
At the RED checkpoint, all five instrumented compiles passed before forms;
runtime source and frozen packages were unchanged, Excel closed and four audited
test windows contained no Application events 1000/1001/1002. Current implementation
evidence is recorded above. See the
[guide draft evidence](../../../invSys_fork/tests/integration/plan022_slice4be_guide_draft_results.md).

Guide RED checkpoint: code **7972cd0**. Accepted runtime baseline remains **9bfac38**;
the isolated Operations guide editor/Core draft candidate is under regression.
Focused GREEN implementation checkpoint: code **b10b301**, pushed to main.
This checkpoint does not complete Slice 4be.5 or Release 1 acceptance.

**Activity-line label test entry (historical):** D18 specifies a source-neutral contributing
line prompt and published caption/outcome labels for User activity. Inventory key
labels/accessors, repetitions, grouping, cached selection and read-only evidence
remain intact. The real Admin Save/publication/Viewer-selection route protects the
change; the existing inventory-only prompt and two Unavailable labels are expected
RED before Operations changes. Boxing publication checks retain every prior GREEN
and add label/key assertions. Implementation and gates were pending at that entry;
the following checkpoint records the verified result.

Focused RED is 36 PASS / two expected failures. The isolated Operations correction
passes 38/38 GREEN, five-package build/explicit compile/cold start and both focused
runs' instrumented compiles. The inspected Admin capture distinguishes Save Value -
REQUESTED from Save Value - COMPLETED. Only the detail controller/form change among
225 compiled identities. Static duplicates/dynamic calls/candidates are unchanged;
the cached label helper adds one method and 17 lines. Detail is 34/34, published
Viewer/filter/Shipping state 94/94, evaluation 376/376 and Boxing/Shipping 1707 PASS /
seven known D8-A FAIL, with all 698 Boxing checks passing. Preceding GREENs, package
and protected source hashes, two unrelated user documents and 28 module limits
hold. Nineteen diagnostic/editor captures are inspected or byte-verified.

The first chain fails with an RPC harness exception during projection rebuild
after 32 live-role passes; Create Warehouse passes 15/15. A verified empty Excel
residual is closed normally, retaining recovery files; settings and tracked reports
are restored. No Excel Event1000 appears in the nine audited gate windows, but the
RPC failure remains unexplained. The fresh unchanged-candidate chain passes 32/32,
with live roles 48/48 and Create Warehouse 15/15. It also needs normal closure of a
verified empty residual and retention of recovery files. Settings/reports are
restored, Excel closes and its verified window has no Application events
1000/1001/1002. Final preservation passes. This assisted functional chain does not
prove unattended recovery or a native repair. The isolated label correction is
verified; guides/How-To/Compare and broader Release 1 acceptance remain open. See the
[label evidence](../../../invSys_fork/tests/integration/plan022_slice4be_event_detail_labels_results.md).

Code checkpoint: **9bfac38**; isolated candidate
`deploy/validation-event-detail-labels`. Accepted deployment remains unchanged.

**Published Viewer checkpoint (preceding candidate):** The unchanged Boxing candidate completes
1689 PASS / seven known D8-A FAIL. All 112 new publication/detail checks and
680 Boxing checks pass, retaining every preceding identity/GREEN and all 18
owner-return records. Real Admin publication and actual Viewer/Detail handlers
preserve both owning Inventory events, all package/component lines and four
complete activity pairs with exact references. Six new captures are inspected.
Five instrumented compiles, fresh unchanged static evidence, 28 growth limits,
325 historical package pins and the five candidate hashes pass. Excel closes
with no Event1000 in that run's audited window. Earlier full-chain/live-role
results retain their original scope; no runtime or deployment change is claimed.
Test/evidence checkpoint: code **17e6677**; runtime remains **8ccb5b9**.

That candidate's activity line picker shows **Unavailable** for both observations,
because neither has an inventory key. Its inventory-only prompt needs a D18
display refinement and protecting RED before correction; selected detail fields
already distinguish the observations correctly. No fabricated System_Key is
permitted. See the [published Viewer evidence](../../../invSys_fork/tests/integration/plan022_slice4be_boxing_published_read_results.md).
Broader coverage, guide/comparison and human acceptance remain open; D8-A remains
unapproved and earlier native faults remain unresolved.

**Final candidate checkpoint:** The isolated Boxing candidate completes 1577 PASS /
7 known D8-A FAIL across 1584 checks. All 568 Boxing checks pass, retaining all 1553
preceding GREENs and 18 owner-return records. Sixteen actual-form/saved-path captures
are inspected, including three bounded library layouts and correct tracking notices.
This is automated visible evidence, not human acceptance. Five-package compile and
Operations cold start pass; exactly seven compiled components change, all package
pins and 28 module limits hold, and dynamic calls remain 9/45. Fresh static evidence
has one fewer duplicate group. Final build/compile/test windows have no Event1000;
the earlier native build failure remains unresolved. The functional Release 1 chain
passes 32/32, live roles 48/48 and Create Warehouse 15/15, with settings/report
restoration. Its separate native audit records one combase.dll access violation
during the restart/cleanup interval; the exact failing call is unproven. These
first-run functional passes did not establish a clean native chain gate. Settings passes
191/191, retaining all 187 prior GREENs; four added checks exercise both Boxing
editors and saved flags. Ten Settings captures are inspected and that native-event
window is clean. Full Receiving passes 854/854, preserving the recorded 845 baseline
plus nine accepted native-focus/closed-workbook checks, with no Excel Event1000 in
that window. Action Path evaluation passes 374/374 with every prior GREEN retained,
nineteen inspected or byte-verified captures and no Excel Event1000 in that window.
The separate worksheet suites retain 215/215 guard and 210/210 scenario GREENs;
their native-event windows are clean. The fresh unchanged-candidate chain passes
32/32, with live roles 48/48 and Create Warehouse 15/15, and no Excel Event1000 in
its audited window. Excel closes and settings/reports are restored. Final package,
compiled-source, module-limit, parser, link and unrelated-change preservation pass.
This completes the isolated Make/Unbox observation checkpoint, with no accepted
deployment change. The earlier native faults remain unresolved, D8-A is unapproved,
and complete guide/comparison, remaining control coverage and human Release 1
acceptance remain open. The code Boxing results retain exact evidence and scope.

Code checkpoint: **8ccb5b9**, committed and pushed; isolated candidate
`deploy/validation-boxing-activity-visible`.

**Earlier checkpoints (historical):**

**Implementation entry:** Under the approved D18 catalog-9 refinement, Make Boxes
and Unbox now enter the existing captured-context/permission guard and pass owner
submission/required-step facts to optional observations. The observation uses
explicit processing/refresh returns before legacy report fallback. Extracted
list-copy/report helpers preserve module limits. The committed 1560-check RED route
protects this change; isolated build/compile, GREEN, layout/visible evidence, static
maintenance, live-role and full-chain verification are still pending.

The first compiled candidate passes **544/544 Boxing checks**, retaining all prior
1560 identities/1388 GREENs in a 1553 PASS / 7 known D8-A FAIL route. Catalog/reference
regression is 101/101. Its context guards, ordered recording, explicit outcomes and
tracking notices now pass. A later candidate preserves exception text before fact
calls and is running the full route with actual-form and saved-path captures, three
library layouts and read-only evidence preservation. These visual/final-candidate
gates and the remaining full Release 1 checks are pending. The initial native build
failure remains recorded; a successful retry does not establish its repair.

Optional-tracking tooling checkpoint: `d6bdcdf`, committed and pushed.

The expanded Boxing route completes **1388 PASS / 172 expected FAIL**, retaining
all preceding 1486 checks/1321 GREENs and Shipping recording40/40. Six actual
Make/Unbox tracking cases add 67 passes and seven expected failures: four absent
unavailable notices and three rejected catalog-9 policy-validity assertions.
Every action submits once and applies exact package/component Inventory lines;
binding, staging/custom values, Config, prior activity and unrelated workbook are
preserved. Catalog-8 policy is valid and excludes Boxing. Catalog-9 policy is
unsupported, so disabled-collection acceptance remains pending until validity and
behavior pass together. All 18 outcome-fact records remain retained.

Five instrumented compiles, fresh unchanged static metrics/component sizes, all
28 limits, 325 package pins/protected sources, two script parses and 84 links pass.
Excel closes normally with no Event1000 in the verified window; unrelated user
files remain intact. Runtime stays `5e2c45a` without rebuild/deployment or a new
full-chain/human acceptance claim. Next wire catalog-9 observations, the pre-owner
context guard and explicit required-step facts, then complete the remaining gates.

**Boxing optional-tracking test entry:** Exercise actual Make/Unbox with an
unavailable activity store, an older catalog-8 policy and catalog-9 disabled
collection. Require preserved exact business application, one submission, binding,
unknown values, policy bytes and prior activity. Failed storage/older-policy
exclusion must show Tracking unavailable; disabled collection must be validated
as an explicit supported policy before its behavior can be accepted. Catalog 9
remains unimplemented, so rejected policy validity is expected RED. All previous
1486 checks/1321 GREENs remain required; runtime and acceptance remain unchanged.

Boxing outcome tooling checkpoint: `029af12`, committed and pushed.
Runtime remains `5e2c45a`; the isolated candidate has not been rebuilt or deployed.

The final corrected route completes **1321 PASS / 165 expected FAIL**, preserving
all prior 1180 checks/1123 GREENs and Shipping recording40/40. Eighteen Make/Unbox
cases add 198 independent passes and 108 missing-observation failures. All 18
redacted owner-fact records are retained. Generic owner success survives failed
processing, staging and refresh; failed refresh can also retain legacy sync True.
The observation must therefore receive explicit required-step failure facts under
the existing D18 rule. Five instrumented compiles, all static sizes/limits and 325
package pins/protected sources hold. Excel closes with no Event1000 in the verified
window; unrelated user files are preserved. Earlier compile/setup and test-calibration
limitations are recorded in the code evidence. Runtime remains unchanged. Next protect
tracking-store/disabled/old-policy behavior before catalog-9 outcome implementation;
full Slice4be and Release1 acceptance remain open.

**Boxing outcome test entry:** Extend the approved D18 Make/Unbox refinement
through the actual handlers for deferred/failed processing, failed staging,
failed refresh, server refusal, lost/exceptional acknowledgment, uncertain
acceptance and refusal after allocation but before writes. Direct submission
write counts are captured before catch-up processing; independent owner returns
and exact Inventory log lines protect outcome/source classification. A failed
required step remains FAILED even when a generic owner return or report fallback
says success. An allocated ID without write entry is not a submitted source.
All preceding 1180 checks and 1123 GREENs remain required. This is test development
under the current contract, with no new runtime or acceptance claim.

Boxing context/permission tooling is committed and pushed as `b6de0e5`.
Runtime remains `5e2c45a` on the unchanged isolated candidate.

The expanded Boxing run completes **1123 PASS / 57 expected FAIL**. Every prior
1074 check and 1041 GREEN remains, including Shipping recording40/40. The new
matrix has 82 passes, 16 context failures and eight missing denial-observation
assertions. Same-user reauthentication and another authorized target still let
the old form enter the mutation owner; the probe stops there before writes.
Signed-out calls reach the service but are refused by its permission check.
Revoked SHIP_POST blocks mutation, but its REQUESTED/DENIED observations are absent.
Both authority files, captured binding, staging/custom values and unrelated
workbook are preserved; Auth restoration and launcher reuse pass. Five instrumented
compiles, 325 package pins/protected sources and all static limits hold. Excel
closes with no Event1000 in the verified window. Runtime, deployment and full
acceptance remain unchanged; failed staging/refresh and tracking/submission cases
still need protecting evidence before outcome wiring.

**Boxing context/permission test entry:** The existing D18 Boxing refinement now
has additional actual Make/Unbox handler probes for sign-out, same-user new session,
an alternate authorized warehouse and revoked SHIP_POST within the same session.
Healthy calls calibrate both service and mutation entry; the mutation probe then
stops test work before writes. Stale forms must reject before service dispatch,
while denied permission must stop mutation and produce REQUESTED/DENIED observations.
Both warehouse authority files, captured workbook, staging/custom values and the
unrelated workbook are protected. This adds evidence under the existing contract;
runtime catalog 9 and broader acceptance remain pending.

The preceding Boxing RED checkpoint is code `2593385` / docs `deea147`, pushed.
Its 1041 GREENs and all 1074 checks must remain in the expanded run.

**Boxing observation contract, implementation pending:** D18 catalog 9 names the
existing **Make Boxes** and **Unbox** handlers as BOXING_MAKE and BOXING_UNBOX,
owned by BOXING_WORKFLOW with SourceRole Boxing and the existing SHIP_POST gate.
No new visible command is introduced. The protecting packaged test observes real
Make/Unbox and invalid-quantity actions, independent submitted IDs and explicit
owner refresh returns, then requires their ordered recording evidence. Missing
activity is expected RED on the frozen catalog-8 candidate. Other Boxing controls,
context/permission/failure cases and the combined role recording remain required.
This refines existing D18; runtime and human acceptance remain unchanged.

The packaged RED completes **1041 PASS / 33 expected FAIL**: 32 independent
Boxing business/preservation checks pass and 26 missing-observation checks fail;
the other seven failures are the existing D8-A findings. All prior 1016 checks
and 1009 GREENs, including the 40 Shipping recording checks, remain. Five
instrumented compiles pass, Excel closes, no Event1000 is recorded in the verified
window, and 325 package pins/protected sources plus all static limits hold.
Context/permission and failed staging/refresh outcomes need protecting evidence
before runtime wiring; the current owner Boolean may coexist with a staging warning.
See the code repository's `plan022_slice4be_boxing_activity_results.md`.

**Shipping recording tooling checkpoint:** `7c0307e`, committed and pushed.
Runtime remains `5e2c45a`; no XLAM rebuild or deployment.

**Shipping recording scope:** D18's existing Start/Stop Recording controls now have
an additional actual-handler test around eight Shipping actions. All 40 focused
recording assertions pass on the unchanged `validation-recording-notice` candidate:
one ordered sequence, distinct repeated Add occurrences, all four submitted event
IDs, sixteen exact observation bodies and the immutable eighteen-version journal.
The initial envelope comparison included the activity file's outer storage hash;
the corrected assertion compares every observation-body field, with journal
integrity verified separately. This is test calibration, not a runtime repair or
architecture change. The combined cross-role sequence and full acceptance remain
required. See the code repository's
[Shipping recording evidence](../../../invSys_fork/tests/integration/plan022_slice4be_shipping_recording_results.md).

The complete route finishes **1009 PASS / seven existing D8-A FAIL**, retaining
all 1016 preceding checks and 1008 preceding passes. All comparable earlier
Shipping GREENs remain; four prepared-order fixture checks retain their separate
scope. Five instrumented compiles pass, Excel closes, 325 package pins/protected
sources and all 28 module limits hold, and the verified completed-run windows have
no Excel Event1000. Earlier setup/native failures remain unresolved. No deployment,
full-chain rerun or human acceptance is claimed by this test-only checkpoint.

**Current runtime source checkpoint:** `5e2c45a`, isolated candidate
`deploy/validation-recording-notice`. Six expected notice RED cases become GREEN
in the complete 374/374 packaged gate. Five-package build/compile, static limits,
19 reviewed captures and the 32/32 Release1 chain pass (48/48 live roles; 15/15
Create Warehouse). Excel is closed and no Event1000 was recorded for the full
gate or chain window. Earlier native failures and full user acceptance remain open.
Accepted deployment and unrelated user files are preserved.

**Capture-only notice test entry:** D18's existing lifecycle/result separation now
names **Stopped. Capture frozen.** as the library notice before and after evaluation.
The actual packaged selection and Evaluate handlers must retain that truthful notice
for Pending, Partial and Applied results. The former **conclusion not evaluated**
suffix supplies the RED; the correction changes only displayed wording, not records,
evaluation authority, selection binding or permissions. The prior 368 passing checks
and relevant packaged, compile, layout, static, live-role and chain gates are retained.

The frozen baseline completes 260 PASS / six expected notice failures. Core's
one-line wording correction builds and compiles all five packages; only
`modRecordingReader` differs among 225 compiled components. The complete candidate
gate passes 374/374, retaining all 368 prior and 260 RED-pass identities. All nineteen
captures pass and are reviewed, with six byte-identical restored/source views checked
against their inspected defaults. The notice is truthful before and after all three
evaluation stages. Static metrics and component line counts do not change; 325 package
hashes/protected sources and all 28 module limits hold. Excel closes with no recorded
Event1000 for that test process. The Release1 chain passes 32/32, live roles 48/48 and
Create Warehouse 15/15. Local settings and tracked reports are restored, all jobs
terminate and Excel closes. No Excel Event1000 is recorded in the verified chain
window. Earlier native failures remain unresolved; this is not a general repair.
The capture-only notice correction is complete for this isolated checkpoint;
full user acceptance remains separate.

**Remaining recording acceptance:** Current recording evidence covers actual
Receiving and Admin actions together, plus Shipping in a separate recording.
Explicit Production, Boxing and Shipping participation in the same cross-role
recording remains to be proven through their packaged handlers; their
ordinary business-chain regressions do not establish that D18 recording scope.
Preserve separate captured workbooks, actor/warehouse, order and exact source IDs.
This is an evidence gap, not a confirmed runtime defect. Guide/comparison/import/export
and human acceptance remain open.

**Previous title source checkpoint:** `44f0334`, isolated candidate
`deploy/validation-library-title`. The title correction passes 368/368 packaged
checks, five-package build/compile, static limits, 19 inspected captures, and the
32/32 Release1 chain (48/48 live roles; 15/15 Create Warehouse). A native crash is
recorded during the chain. The lifecycle notice was unresolved at that checkpoint;
the current checkpoint above corrects it. Full Slice4be/Release1 human acceptance
remains open. Accepted deployment and unrelated user files are preserved.

**Previous runtime source checkpoint:** `7c1bb5e` (diagnostic selection continuity,
complete terminal-reference validation and verified-UTC display), compiled candidate
`deploy/validation-evaluation-selection`. Code is committed and pushed.
Earlier checkpoint notes below retain their historical scope.
Full Slice4be and Release1 acceptance remain open.

**Previous evidence tooling checkpoint:** `cb9e080` adds the diagnostic-pane capture gate
and records its unsuccessful full/diagnostic attempts. Seven Pending layout and
preservation checks pass; visible-pane acceptance and full regression retention
remain unverified. Four scripts parse, 83 links resolve, and 315 package pins and
the protected sources remain unchanged. Excel is closed; no new runtime release.

**Inventory date:** 2026-08-31

**Architecture:** invSys v4.11, Release 1
**Scope:** every checked-in VBA UserForm source file used by Core, Admin,
Operations, Receiving, Production, or Shipping, including active controls,
runtime-created controls, status surfaces, and generated column labels.

## 1. Purpose and authority

**Library-title test entry:** D18 makes the existing **Action Paths** window title
explicit for runtime-constructed packages. The actual library launcher must expose
that Caption. A focused assertion precedes any runtime correction; capture discovery
may use the observed title without treating an incorrect title as accepted. Existing
layout, selected-run/result and preservation checks remain binding. This clarifies
the existing library surface and changes no workflow, permission or authority.

**Historical diagnostic wording defect:** The Applied capture exposed **Conclusion
observed** beside the retained lifecycle notice **conclusion not evaluated**.
The actual evaluation/library handlers protect its correction under D18's separate
lifecycle/result rules. The title correction did not resolve this notice; the
capture-only checkpoint above does. Full visible/human acceptance remains pending.

**Library-title candidate:** The actual packaged RED reports three `UserForm1`
titles. Setting the approved caption during form initialization is the only runtime
change. Five-package build/compile pass, with only that form differing among 225
compiled components. The full visual route finishes 363 PASS / 5 foreground-capture
FAIL, retaining all 324 prior passing checks and passing all three title assertions.
Two captures that passed in RED fail here; visible evidence is not complete.
Excel closes. A maximum-three-attempt capture activation calibration is under test
on the same frozen candidate, retaining exact owner/foreground checks and one final
result per view. No accepted deployment or human acceptance changes.

The retry completes **368/368 PASS** on `deploy/validation-library-title`, retaining
all 324 baseline, 254 RED-pass and 363 first-attempt passing identities. All fifteen
diagnostic-pane and four editor captures pass and are inspected; all title, layout,
selection, source and preservation checks remain GREEN. The lifecycle notice above
was still open at that checkpoint and is resolved by the capture-only notice above.
Excel closes normally, with no recorded Event1000
for that process; this does not establish a native repair. All 320 package hashes,
protected sources and 28 module limits hold; three scripts parse and 83 links resolve.
The same candidate's full Release1 chain passes 32/32, live roles 48/48 and Create
Warehouse 15/15. The three tracked reports and local settings are restored; all
jobs terminate and Excel closes. A native Excel `c0000409` failure, module unknown,
occurs during the chain despite passing assertions and remains a reliability finding.
This does not accept the remaining guide/comparison/import/export work, deployed
NAS use or human UAT. The subsequent capture-only notice checkpoint above supplies
the required actual-handler RED/GREEN.

**Diagnostic-pane visible-evidence entry:** The unchanged `7c1bb5e` runtime has a
324/324 packaged baseline. The next evidence-only extension captures actual saved
Pending, Partial and Applied results at minimum/default/larger/restored sizes and
the scrolled terminal-source view. It checks selected run/result/text, training and
activity bytes, publication bytes and publisher/Shipping-owner call counts across
those view operations.
These implement D18's existing visible/layout and non-mutation gates; no runtime or
architectural contract changes, new release, or human acceptance is claimed.

The first attempt stops at 109 PASS / one native/bootstrap harness failure before
the added visual checks. Two test-owned recovery dialogs are resolved using the
visually verified retain-for-later choice; Excel exits and 315 package pins remain
unchanged. Native reliability remains unproven. The unchanged full route is retried.

The retry also stops at 109 PASS / one bootstrap harness failure. A committed-harness
comparison stops later at 185 PASS / one processor Excel/RPC failure. Scoped
diagnosis proves seven Pending layout/preservation checks but fails all five native
window captures and then the processor (51 PASS / 6 FAIL). The capture fixture now
sets Excel visibility before form creation; the next attempt stops in Admin Seed
before exercising that correction. No diagnostic-pane capture or current full-gate
acceptance is recorded. The viewport uses the existing disposable control probe;
runtime and the approved visible contract remain unchanged.

**Selection-continuity test entry:** The existing library Evaluate/selection/Refresh
handlers must keep result ID, text and staged expectation bound to the exact selected
journal version. A selection change before append invalidates the pending evaluation;
after append, the saved file remains but its result cannot populate another selection.
Same-version Refresh retains the saved result; a newer selected version clears it.
The result pane renders verified evaluation/load times as `yyyy-mm-dd hh:mm:ss UTC`,
preserving the original wire evidence. Packaged tests for these approved D18 constraints
precede runtime changes; the current 293 PASS / 4 capture-failure checkpoint remains
the baseline and does not yet prove these new cases. The frozen diagnostic run now
completes at 197 PASS / 19 FAIL: fifteen behavioral RED cases and four foreground
captures, with no terminal harness exception. Core/Operations selection guards,
complete terminal-reference validation and verified-UTC display follow that RED;
the isolated `deploy/validation-evaluation-selection` candidate now builds/compiles
all five packages and completes the full route at **324/324 PASS**, preserving all
293 prior passing identities. All eighteen binding checks and all fifteen behavioral
RED cases pass. Four editor foreground captures also pass and were visually inspected
at minimum/default/larger and ordered-step states. They do not prove human acceptance
or diagnostic-pane appearance. The first full attempt still records an Excel access
violation with unknown module; the successful run has a temporary nonresponsive
interval and recovers without intervention. Native reliability remains unresolved.
Static duplicate/dynamic-call counts and all 28 module limits hold. The candidate's
Release1 chain passes 32/32, live roles 48/48 and Create Warehouse 15/15; settings and
tracked reports are restored. A native Excel failure (`c0000409`, module unknown)
is recorded during that chain despite the passing assertions. Storage/limits passes
78/78, retaining all 77 preceding passing checks, including 256 actions, the visible
partial reason, continued action 257, exact 1 MiB integrity and explicit oversize
rejection. All test jobs are terminal and Excel is closed. Final verification preserves
315 package pins and protected sources; accepted deployment is unchanged.

**Diagnostic result test entry:** The already approved library Evaluate/result
surface must create a separate immutable diagnostic record and show only a saved,
currently permitted result. D18 now names its required wire provenance fields.
Packaged tests will protect journal/expectation/publication hashes, actors/policies,
ordered matches and every exact terminal source with applied line/key evidence.
Core owns the retained explicit publication, historical policy read, evaluator and
result store; Operations owns the button and locked result display. No conclusion
may be inferred from submission, current-state supplements, hidden evidence or a
missing result control. The existing 210 GREEN checks remain the baseline.

The in-validation library places locked observation and diagnostic panes beside
each other, with Evaluate next to Expected conclusion. Separate expectation,
evaluation and library status labels retain their meanings. The 720 by 520 minimum
is unchanged; the actual layout gate must verify the new controls. Failed saved
reads clear the diagnostic text and explain incomplete evidence; Refresh never
appends a result. The corrected isolated candidate
`deploy/validation-diagnostic-evaluation-reasons` builds/compiles all five packages,
including Operations cold start. Its RED-only diagnostic route completes at
185 PASS / 4 FAIL, preserving all 172 preceding passing checks. Exact saved provenance,
terminal sources, current/historical policy distinction, retries, invalid saved
records and sign-out pass in that scope. Missing/outcome-mismatch steps are explained;
stale results retain every terminal reference as unavailable. The four foreground
capture failures leave visible operator acceptance pending. The subsequent complete
packaged route finishes at **293 PASS / 4 FAIL**, retaining all **210** prior passing
identities and gaining **83**, with no duplicate checks or terminal harness exception.
All library/editor layout and unrelated-workbook/unknown-column preservation checks
pass. The same four foreground captures remain failures; Excel closes normally.
The separate storage/limits gate passes 77/77, preserving every previous passing
identity. The 256-action partial status/counter and continued ordinary action 257
pass; exact 1 MiB storage/read, unchanged identical append and explicit oversize
rejection pass without partial publication. Excel closes normally. The earlier expanded
frozen RED reaches Pending/Partial at 151 PASS / 30 FAIL and then loses Excel/RPC;
its one terminal harness failure is not product RED or a native-failure diagnosis.

The corrected candidate passes full chain 32/32, live roles 48/48 and Create Warehouse
15/15, with settings and tracked reports restored. An Excel access violation in
combase.dll during the chain remains unresolved despite those passing assertions.
The verified empty recovery instance exits normally after choosing to retain recovery
files; three loaded add-in hashes are preserved. Static evidence retains 28 module
limits, 192 duplicate groups and 9/45 dynamic calls. Verification preserves 310 package
pins and protected sources, parses 24 scripts and resolves 83 links. Neither diagnostic
isolation nor automated layout checks establish full or human acceptance. Guide
authoring, How-To/Diagnostic/Compare, selection fidelity, native and Release 1 gates
remain open; the accepted deployment is unchanged.

**Selected-run expectation implementation checkpoint:** The library's existing
`btnExpectedConclusion` contract now uses the same Operations editor as active
recording. `modExpectationEditor` owns one instance across both entry points.
Core's `modPathExpectation` retains analysis intent against the selected validated
journal's exact RecordId/version/hash and captured context. Cancel discards only
the draft; Use for this evaluation stages intent without writing a guide, changing
the journal, or creating workflow activity. `lblExpectationSummary` distinguishes
Captured expectation, This evaluation, and no selected conclusion. Changing the
run or context clears staged intent and any open analysis draft. The existing
library minimum remains 720 by 520 points. These implement D18's approved rules;
the evaluator/result surface and guide authoring remain pending.

The unchanged captured candidate completes the expanded packaged RED at 189 PASS /
60 FAIL, retaining all 189 preceding passing identities with no terminal harness
exception. Two new failures protect a nonempty draft across a run switch and
absence of inherited steps in the new selection. Implementation began only after
those actual-handler RED observations. The candidate then completes at 210 PASS /
39 FAIL, retaining all 189 prior passing identities and gaining 21 GREEN checks.
Opening, None defaults, Cancel, ordered editing, analysis staging/provenance,
captured provenance and both run-switch checks pass. Existing recording/editor
regressions and library minimum/default/larger/restored layouts pass. The sign-out
result assertion now requires a populated conclusion before sign-out; an absent
result control cannot count as cleared evidence. It remains RED. The 39 failures
are 35 pending evaluator checks and four foreground captures. No diagnostic-result
or visible/operator acceptance is claimed. Five packages build/compile, including
Operations cold start. Static evidence preserves all 28 module limits, 192 duplicate
groups and 9/45 literal/unresolved dynamic calls. The full chain passes 32/32,
live roles 48/48 and Create Warehouse 15/15. Local settings and tracked reports are
restored, and Excel closes normally. Final verification preserves 290 package
pins and protected sources; 17 scripts parse and 83 local links resolve. The
approved architecture is unchanged; evaluator, guide/presentation, visible/NAS
and full Release 1 acceptance remain open.

**Captured expectation implementation checkpoint:** Viewer Events now provides
Expected conclusion for an active recording. Operations owns the reusable
`frmActionPathExpectation`; its minimum size is 760 by 550 points. Add creates a
distinct StepId; Remove and Move up/down edit the draft while the conclusion
picker retains the exact selected StepId. The retry checkbox defaults to allowed
and applies to the step being added; explicit False persists through reorder and
Stop. Supporting labels explain intent and draft status. Cancel discards
the draft; Use for this recording stages it in Core under the captured context
and SequenceId. Stop remains immediate, freezes the staged definition and clears
the editor. The editor's controls are excluded from ordinary activity capture as
specified by D18. No workflow or guide permission is granted.

Core retains a separate headless draft, validates it before staging, and writes
schema-2 journals with None on Start/Observation and the explicit definition on
Close. The primitive `modActionRecording` editor bridge uses an EXPECTATION1
projection (draft/sequence/terminal identity plus ordered step rows); it accepts
fixed edit commands only. This implements the existing D18 contract. The packaged
gate reports 189 PASS / 58 FAIL, retaining all 175 prior passing checks. Captured
staging, schema-2 writing, compatibility, caption, all three layouts, exact reorder,
retry defaults, stale binding and sign-out clearing pass. Two actual-editor retry
checks first failed on the unchanged caption candidate, then passed after the
default was corrected to D18's True. The 58 remaining failures are 54 pending
evaluation checks and four foreground-capture failures. Windows exposes no
foreground window and denies input-desktop access; no visible operator acceptance
is claimed. Library evaluation, guides and both presentations remain required.
All five packages build/compile, including Operations cold start. Final-candidate
action-limit/storage checks pass 77/77. The first controller-exit run reaches
120 passing checks then three harness failures during a new explicit run. A
diagnostic rerun passes 123/123 and closes both controllers and Excel. The final
chain passes 32/32, live roles 48/48 and Create Warehouse 15/15. Its new local-settings
restoration check retains all 31 prior checks and proves restoration after Excel
exits. The first restart attempt's failed cleanup loses
the in-memory local-selection backup. The test fixture is deselected, and the
intended warehouse must be selected again. Tooling now retains restoration state
while processes remain; lifecycle/settings/redaction checks pass 10/10 and private-
pipe checks 6/6. The full-chain validator uses the same in-memory restoration helper.
The rerun restores its starting deselected state; the original pre-test selection
is not recovered. All 285 package pins and protected sources are preserved;
26 scripts parse and 83 links resolve. No native-failure fix or visible/operator
acceptance is claimed by the successful reruns.

**New-writer test entry:** The actual recorded journal must use schema 2, carry
None on Start/Observation, and retain None on ordinary Stop without editor input.
These are distinct from reading schema-2 compatibility variants. Existing
lifecycle/identity checks cover both supported envelopes; the new-write check
strictly requires schema 2. No visible control or runtime behavior changes in
this test entry. Sixteen source-import harnesses also receive the existing Core
validator dependency, with parser/path/diff verification. The shared editor and
captured staging remain the next implementation boundary under D18.

The candidate completes at **175 PASS / 62 FAIL**, retaining all 175 previous
passing identities without a harness exception. Exactly the three new writer
checks add RED; editor/evaluator RED remains. Excel closes normally, all 265
package pins and protected sources are preserved, and runtime remains `ad3f92f`.
This supplies test-first evidence, not new writer or visible acceptance.

**Compatibility/editor-binding entry:** Actual library selection now protects
schema-1 and schema-2 expectation records and rejects mixed journals or malformed
expectations. `lstExpectedSteps` retains each exact StepId as its hidden bound
value; reordering must preserve that identity and the selected terminal. A draft
left open across Stop/Start cannot apply to a different SequenceId. Sign-out must
clear or unload even a nonempty hidden draft. These tests implement the existing
D18 refinement. The frozen candidate records 173 PASS / 61 FAIL. Strict Core
validation/read support now passes all 15 compatibility checks in the new candidate:
175 PASS / 59 FAIL overall, all 173 prior passing identities retained, no harness
exception. The shared Operations editor, captured staging/schema-2 writer and
evaluator remain pending; the new editor-binding tests are still RED.

All five packages build/compile, including Operations cold start. Full chain
31/31, live roles 48/48 and Create Warehouse 15/15 pass in isolated fixtures.
Excel is closed; 265 package pins and protected sources are preserved. Static
evidence retains all 28 large-module ratchets, 192 duplicate groups and 45/9
unresolved/literal calls. This checkpoint adds no visible control; existing
Viewer/library layout checks pass. It does not supply new operator acceptance or
resolve earlier native failures. Detailed evidence is maintained in the recording
results document referenced below.

**Expectation/evidence semantics RED:** The actual editor/Evaluate suite
now adds captured expectation on Stop, rejected-then-successful retry matching,
ordered/distinct required actions, command-only wording, cancellation and ordinary
Viewer evaluation. It checks that new publication requires explicit Refresh and
failed Refresh retains stale evidence until a successful Refresh. Current policy
restrictions and historical capture eligibility remain distinct. These are D18
test additions; all named expectation/evaluation controls remain unimplemented
until packaged GREEN proves otherwise. No new architectural behavior is proposed.

Corrected packaged result: **160 PASS / 56 FAIL**, no harness exception and normal
Excel closure; all 153 prior passing identities retained. The first 160/55 run had
a weak sign-out assertion that could pass from a disabled button. The corrected
check inspects retained text even when hidden and prohibits a derived-result write;
it remains RED with the absent editor/evaluator. The real rejected Save preserves
configuration bytes, and both rejected/successful observations stay visible.
All 260 package pins and protected sources remain unchanged. These runs do not
resolve earlier native failures or supply implementation/visible acceptance.

**Latest expectation/evaluation RED (2026-09-14):** The actual library/editor
probe and Admin BatchSize/processor handlers reach pending, three-applied and
four-applied evidence for one recorded Operations/Admin sequence. The unchanged
candidate reports 153 PASS / 33 FAIL with no harness exception and normal Excel
closure. Every 135 prior passing identity and all 108 foundation checks remain
GREEN. Failures concern missing expectation/evaluation controls and saved results;
the controls below remain pending, not accepted. All 260 package pins, 15 protected
sources and the reviewed Shipping visibility-only change are preserved.

The first attempt reports 138/23, including an RPC harness failure at the second
processor call. Its verified empty child Excel closes normally with three add-in
files unchanged. The comparison does not explain that native failure. Captured
expectation/schema compatibility, retry/order/missing and command-only semantics,
stale/restricted/corrupt evidence, result integrity/permissions and visible
comparison still require tests and implementation. Runtime remains `99a69aa`.

**Latest Operations sequence proof (2026-09-14):** The actual Receiving Ribbon
callback, Add/Confirm handlers and Admin Save Value record nine actions across
two submissions. The20-entry journal preserves18 observations; two source
references in the first submission remain among four in the second, and all six
references display. Deferred processing applies four distinct events; publication
retains their exact System_Key values. The corrected focused run ends135PASS/2FAIL,
with normal Excel closure. Only Evaluate availability fails in the pending and
applied library views. Every108 foundation identity and all130 prior passing
identities remain GREEN. Original journal bytes, unknown staging columns and
unrelated workbook bytes/content are preserved.
Final verification preserves all260 package pins,15 protected source files and
the existing reviewed Shipping visibility-only change. Excel is closed; three
changed scripts parse and83 local document links resolve.

Saved-state changes remain diagnostic, consistent with historical Receiving
GREEN; no code forces an unrelated workbook clean. An earlier publication/RPC
failure ends120PASS/1harness failure. Its remaining empty Excel instance closes
normally with its three loaded add-in files unchanged. A capture-enabled run
fails an existing foreground guard before the new scenario. Native reliability
and visible acceptance remain open; the subsequent successful fixture run does
not explain those failures. Runtime/packages/architecture are unchanged.

**Expectation/evaluation refinement (2026-09-14; not implemented):** Architecture
v4.11 D18 now names the shared expectation editor, optional captured expectation,
separate evaluation draft and immutable derived result. Plan 022 sequences actual
handler RED before runtime changes. A visible Evaluate button alone cannot satisfy
GREEN. Comprehensive role coverage, How-To/Diagnostic/Compare, versioned guides and
full Release 1 acceptance remain required.

| Operations surface/control | D18 behavior; captured editor implemented, library evaluation and acceptance pending |
|---|---|
| Viewer Events `btnRecordingExpectation` | **Expected conclusion** opens the editor for this active recording. **Use for this recording** stages Core-owned intent; Stop immediately freezes the run, including default None. |
| Library `btnExpectedConclusion`, `lblExpectationSummary` | **Expected conclusion** opens analysis for the selected run; label distinguishes **Captured expectation**, **This evaluation**, and exact-version **Guide expectation**. Editing analysis never changes a recording or guide. |
| `frmActionPathExpectation` | Modeless **Expected steps and conclusion**, captured to the originating Viewer/session/warehouse and recording or selected run. No workflow execution or permission grant. |
| `lstExpectedSteps`, `cboExpectedControl`, `cboExpectedOutcome`, `chkExpectedRetry` | Fixed registered captions with hidden exact IDs; ordered stable StepIds, required outcomes and retry matching, bounded to 256 steps. No entered business values or executable text. |
| `btnAddExpectedStep`, `btnRemoveExpectedStep`, `btnExpectedStepUp`, `btnExpectedStepDown` | Edit/reorder the draft while preserving StepIds; repeated controls get distinct steps. |
| `cboTerminalStep`, `cboTerminalKind` | Select a required step and command completion or application of every exact source event emitted by its matched occurrence. Default None cannot assert success. |
| `btnUseExpectation`, `btnCancelExpectation` | Use validates/stages in the originating scope. Cancel discards only the editor draft. A signed-in user may stage analysis for a permitted run without guide-maintenance capability. |
| Library `btnEvaluatePath`, `txtPathEvaluation`, `lblEvaluationStatus` | **Evaluate** invokes headless Core using the selected journal and explicitly loaded permitted Events evidence. Locked result shows one of the five D18 statuses and evidence provenance; each saved result is immutable. |
| Training editor/evaluation controls above | Deliberate activity-capture exclusion to avoid self-referential workflow evidence. Saved training records supply provenance. These are not unregistered business controls silently omitted from comprehensive coverage. |

Run/context changes clear staged analysis and prior result selection. All controls
must fit supported minimum/resized layouts, preserve visible original observations,
and fail truthfully for unavailable/restricted/stale/corrupt required evidence.
Schema-2 recording Close captures the explicit expectation; schema-1 journals stay
readable and unchanged. Separate schema-1 Evaluation records append under the
fixed Evaluations child directory. None of these pending controls or formats is
claimed as packaged GREEN or visible operator acceptance.

**Earlier recovery proof (2026-09-14):** The neutral coordinator exits the creator
fully before a fresh reader opens the same saved fixture, without repeating
bootstrap or editing VBA before pristine Viewer launch. This passes123/123 with
normal final Excel closure, retaining all112 prior passing identities. The real
unclosed journal is Interrupted, never resumed or concluded; its original attempt
and outcome remain visible. Reads preserve fixture files, ordinary work stays
outside the old sequence, and a new explicit recording has a distinct identity.
All260 package pins,15 protected sources and the existing reviewed Shipping
visibility-only change pass preservation. Seven changed harness scripts parse.

Private transfer checks pass5/5 after an explicit UTF-8 correction; worker
protocol/redaction checks pass6/6. A path-argument setup failure occurs before
Excel/checks and is corrected before the123/123 run. Neither setup defect is
D13 product RED. No runtime, package or architectural contract changes occur,
and no new build/static/full-chain/human acceptance is claimed. Earlier native
failures remain unexplained. Next exercise real Operations multi-submission and
multi-event sequences with exact source references and later published outcomes;
conclusions, guides/comparison and full visible acceptance remain required.

**Earlier controller comparison:** Shared14 fixture helper bodies are unchanged;
all13 prior restart identities remain and a distinct-controller check is added.
The reader receives fixture data only through a private stdin pipe; protocol/
redaction checks pass6/6. Its full run records112PASS/2harness flags for one compiler
failure during pristine Viewer launch, before driver installation. A fresh reader
controller alone does not resolve it while the creator controller remains alive.
The verified failed Excel process is terminated after its compiler dialog, and
both controllers exit with Excel closed. Runtime/package/contract changes are not
made; this is not behavioral RED or completed interrupted-reader acceptance.

A standalone new-process test, with no interruption within that testcase and no
VBA edits, uses Admin Generate Warehouse and passes6/6: first Viewer launch, reuse,
fixture preservation and package preservation. Excel closes normally. This setup
also performs bootstrap in fresh Excel, so it does not isolate the compiler cause.
That comparison led to the neutral-coordinator proof above. Full D18 sequences,
conclusions, guides/comparison and visible acceptance remain required.

**Current restart gate:** `-CheckRecordingRestart` creates a real unclosed recording
through Viewer Start and Admin Save Value, then deliberately interrupts only its
verified disposable Excel process. A fresh process must show Interrupted through
the Action Paths library, with no resumed recorder or rewritten evidence; ordinary
work stays outside that run and a new explicit recording gets a distinct identity.
The neutral coordinator retains the108-check reader foundation and passes all15
restart checks, including pristine Viewer/controller calibration and verified
creator exit. The older direct-controller entry remains a comparison case.
Runtime/package/contract changes are not made.

**Earlier 2026-09-14 execution update:** The previous residual is a Document Recovery
prompt. Selecting/verifying **Yes, I want to view these files later**, then OK,
allows normal Excel exit without forced termination or deleting recovery files.
The first restart gate records111PASS/1harness failure. Its108 earlier checks and
three actual interruption/fresh-process checks pass; opening Viewer after test
driver installation produces a VBA compiler file-access error. The exact failed
test is reset out of verified break mode, then the harness exits and Excel closes.
This is not product RED or completed restart acceptance. The next run adds a
pristine packaged Viewer launch before installing fresh-process drivers, retaining
all12 original restart checks. That calibrated run also ends111PASS/1harness
failure: the pristine Viewer hits the same compiler error before any fresh-process
probe is installed. Probe editing is therefore not a necessary trigger. The
verified scope is Viewer launch after intentional interruption under the same
PowerShell controller; general operator cold-start failure is not established.
The compiler error is acknowledged; unusable COM debugger access then requires
termination of only the exact failed test process. Both tests are terminal and
Excel is closed. All260 package pins,15 protected source files and the existing
reviewed Shipping visibility-only change are verified. Next isolate the fresh
reader after the creator fully exits, using private fixture transfer. No
runtime/package/contract change is made; native and visible acceptance stay open.

**Current D13 evidence:** Actual Viewer Start/Stop and Admin Save Value establish
two recordings. The frozen candidate first reports127PASS/3FAIL; the calibrated
expanded matrix reports96PASS/9FAIL, proving stale policy, append and exception
failures incorrectly interrupt the newer run. Owning-run failure controls pass.
Internal Core interruption now checks exact Context/SequenceId. The unchanged
candidate retry passes154/154, retaining every prior117/130/105 check identity.
All five packages compile; only the two intended Core modules differ across211
compiled components. Static candidate identities, duplicate/dynamic-call metrics
and all28 oversized source-file limits are preserved. Controls/captions and the
approved D18 contract are unchanged.

The same candidate passes full chain31/31, live-role48/48 and Create Warehouse15/15.
The first combined run's109/1 RPC failure remains unresolved. The passing chain's
Document Recovery prompt was resolved with its recovery-retention option and
normal exit. Following the two restart attempts described above, Excel is closed;
260 package pins,15 protected sources and the reviewed Shipping visibility-only
change pass preservation. Native reliability and visible human acceptance remain
open. The creator-exit gate above now passes; continue real Operations/multi-event
sequences, conclusions and How-To/Diagnostic/Compare.

**Current reader validation:** The rebuilt candidate compiles five packages and
passes117/117 focused checks plus59/59 Viewer filters. Library bounds/non-overlap
and actual Close/reopen pass alongside preserved recording/reader identities.
The copied builder is removed; static audit confirms only the three scoped
RDR-UI-THUNKS-01 duplicate exceptions and unchanged dynamic-call/module limits.
Publication's first attempt fails in fixture setup with RPC unavailable; guarded
recovery preserves three loaded add-in files. The unchanged candidate then passes
publication82/82, detail34/34, full chain31/31, live48/48 and Create Warehouse15/15.
The chain records another combase/c0000005 Excel fault despite passing assertions;
candidate hashes are unchanged and Excel is closed. Native-clean, recording
restart, comparison and visible/human acceptance
remain open.

**Saved-run reader test entry:** D18 names Events `btnActionPaths` and the
reusable captured `frmActionPaths` library: `txtPathSearch`, `lstActionPaths`,
`btnPathRefresh`, read-only `txtPathEvidence`, and `lblPathStatus`. Selection
validates complete journals; missing Close is Interrupted and corruption is
Incomplete evidence. Current policy applies on every library action. Open,
Search, selection and Refresh never publish, repair, resume capture or mutate
training/authority. Packaged71/18 RED becomes89/89 focused GREEN with all prior
68 checks retained; five packages compile and ten package pins are preserved.
At that initial checkpoint, duplicates189->193 and reader geometry/integrity
follow-ups remained open; current validation above supersedes those findings.
Restart and visible acceptance remain open. Guide authoring, evaluation and How-To/Diagnostic/Compare both
remain required.

**Reader provenance refinement:** Observation package-set/catalog must match
its journal; owning Admin/Operations build IDs remain distinct from Core's
journal build. Attempt/result pairs retain their own matching build identity.
Lower supported catalogs show Older release; differing opaque
package/build identities alone show Different release/build with relative age
unavailable. The reader retains original observations and never infers age from
a GUID. The first expanded run proves two common-provenance failures; its
proposed Core/role build equality is invalid and removed. Two warning
expectations were corrected before implementation. The corrected frozen run is
99/5 with all89 prior reader checks retained; four failures are valid RED and
the invalid Core/role build-equality expectation is excluded. The corrected
candidate passes117/117, including library bounds/non-overlap at720x520,820x640,
1000x760 and restored default. Maintenance exception
RDR-UI-THUNKS-01 is limited to three single-statement event-body duplicate groups;
the copied builder is removed and the static audit passes within that scope.

**Recorded-run foundation:** The isolated compiled candidate passes64/64
recording lifecycle/durability checks after35/29 RED, retaining the original
50 check identities. A separate68-check baseline establishes36/32 RED for the
256-action boundary. The current cleaned candidate compiles all five packages;
its extended limits/storage/layout run passes77/77 with all prior50/64/68
identities retained. Full chain31/31, live48/48, Create Warehouse15/15,
filters59/59 and Settings187/187 pass. After two publication harness/native
failures, the preserved baseline and unchanged recording candidate each pass82/82
with normal Excel closure; the earlier reliability failures remain unresolved.
A native fault during the passing chain and unavailable foreground/input
desktop leave clean native and visible acceptance open.
Core owns primitive recording commands and immutable Start/Observation/Close
journals; Operations owns the buttons and counter. Stop is capture lifecycle,
never a diagnostic conclusion. Current-policy full-journal reads, actual Excel
interruption/restart, Operations recording, conclusions, guides/comparison and
visible/human acceptance remain open.

**Durable recording test entry:** The D18 recording surface is backed by an
append-only Start/Observation/Close journal, distinct run/record identities and
hash-linked immutable versions. Start may show active only after durable save;
storage failure is explicit and preserves ordinary work. Missing Close means
Interrupted and never resumes recording. Tests extend the preserved lifecycle
RED with persisted original observations and policy/context interruption.
Implementation and the full recording acceptance gates remain open.

**Historical 4be.4 recording lifecycle RED:** Viewer Start Recording, Stop Recording,
Cancel Recording and `lblRecordingStatus` implement the already approved D18
surface. The status/counter distinguishes capture disabled, active, stopped,
cancelled and incomplete; stopping alone never means Conclusion observed.
The new packaged `-CheckActionRecording` test retains all 30 published-reader
checks and uses the actual Viewer controls plus Admin Save Value to protect
sequence ordinals, distinct repeated actions, immutable attempts/results and
Stop/Cancel behavior. Missing controls are observed product behavior, not a
missing macro seam. Implementation, GREEN, remaining role coverage, record
storage/limits/interruption, conclusions and visible acceptance remain open.
The unchanged compiled maintenance candidate records **34 PASS / 16 FAIL**,
50 unique checks with all prior 30 published-reader identities retained GREEN
and no harness exception. Missing controls/status and blank sequence identities/
zero ordinals on valid Admin attempt/result pairs are behavioral RED. The four
new passing checks prove ordinary activity and byte preservation only, not
successful stopping or cancellation. Excel closes normally, five candidate
hashes remain unchanged, and no Excel Application Error 1000 appears in this
run's observation window; earlier native faults remain unresolved.
See [recording lifecycle evidence](../../../invSys_fork/tests/integration/plan022_slice4be_action_recording_results.md).

**Publication/Viewer implementation checkpoint:** D18's View, Event family, Source
and Recorded outcome selectors filter complete loaded groups, retain every detail
line, combine with Search and the last refreshed date range, and reset to page one.
Operator actions remains the default; All published events labels reservations
Inventory Reserved. Controls are session-only and Events-only. Inventory retains
its accepted list space at minimum/default/larger/restored sizes.

Focused filter RED33/22 becomes55/55. Four added Inventory geometry assertions
record55/4 RED, then59/59 GREEN. The final isolated maintenance candidate compiles
all five packages and passes publication82/82 (all prior66 plus16 group checks),
filters/layout59/59, full chain31/31, live48/48 and Create Warehouse15/15.
Shipping56/56, paging16/16, Refresh16/16 and Detail34/34 pass on the preceding
binding candidate with exact prior identities retained; source comparisons isolate
subsequent changes to the Inventory geometry line and reviewed Core cleanup.

A per-module re-audit corrected an earlier misleading size-ratchet claim:
WarehouseSync had grown1753->1759 despite an unchanged count of28 large modules.
Seven reviewed unused private routines and one constant are removed; WarehouseSync
is now1727 lines. Every individual large-module limit passes, as do1000/200-line
limits for new modules/procedures. Static counts are209 components/5727 procedures,
1136 scanner/1138 reviewed candidates,189 duplicates and45 unresolved/9 literal calls.
No growth exception is used.

The final full-chain run records a combase/c0000005 Excel fault despite passing
checks. Foreground capture also remains unavailable: current observation finds no
foreground window or readable input desktop. Clean native and visible acceptance
remain open. Package/source preservation passes and Excel is closed; accepted
deployment and NAS workbooks are unchanged. The source checkpoint remains part of
incomplete Slice4be. Catalog version8 registers31 controls, including one Production
and one Admin control. Comprehensive activity coverage, recordings, How-To/Diagnostic/
Compare both and user acceptance remain required. Optional tracking of the four
new selectors is pending4be.1; population/rendering is never user input.
See [filter and maintenance evidence](../../../invSys_fork/tests/integration/plan022_slice4be_event_filters_results.md).

**Shipping state presentation test entry:** Architecture v4.11 D18 explicitly
maps published BOM package/alternative summaries to all contributing component
details through existing BomId/BomVersion fields, retaining unavailable event IDs.
Actual Box Designer, Box Maker, Add/Hold, Admin publication and Viewer handlers
record50PASS/6FAIL with all30 reader checks retained. Package summary values,
complete component selection/search and the held-state label need correction.
State provenance, exact held key and source-byte/read boundaries pass. No new
control, display field, canonical schema or write authority is introduced; the
accepted BOX_DESIGNED/SHIP_HELD summaries and full detail remain the target.
The isolated correction passes56/56 and five-package compile, with the same RED
identities, plus paging16/16, Refresh16/16 and Detail34/34. Static call/duplicate/
size ratchets hold. Full-chain31/31, live48/48 and source integration15/15 pass,
but Windows records another Excel combase/c0000005 fault during the run. Clean
native execution and visible acceptance remain unproven. Excel is closed and
package/source preservation checks pass; runtime remains uncommitted. See
[Shipping Viewer evidence](../../../invSys_fork/tests/integration/plan022_slice4be_shipping_viewer_results.md).

**Grouped Events paging candidate:** Under D18's approved paging refinement,
Operations adds Previous, Next and a page/matching/available-group count below
the Events list. The list reserves space for this navigation strip; its controls
anchor at the bottom on resize. Search starts on page1, boundaries disable the
corresponding button, and one selected summary retains every source/ID detail
line. Multiple contributing values are labelled Multiple rather than choosing a
quantity or summing unlike units. These controls are implemented in an isolated
candidate; packaged GREEN, layout and visible acceptance are being verified.
An expanded actual Day/All handler test records24PASS/1FAIL: verified UTC activity
is incorrectly compared with local Now. The correction compares verified UTC
groups with UTC, retaining the labelled local approximation for unverified history.
The UTC candidate passes group/page16/16, reader25/25, Refresh16/16 and Detail34/34.
Expanded real-form geometry establishes25/4 RED for a status label clipped by
1.4 points at every tested size. Moving it up four points preserves its height
and passes minimum/default/larger/restored geometry. These resize checks do not
constitute foreground or human acceptance. Mixed-source equal-time ordering then
records29/1 RED, retaining all25 prior GREEN and the four layout checks. The pager
now resolves the named SourceKind field and follows D18's SourceKind/SourceId/Source
tie order. The corrected isolated candidate compiles all five packages and passes
reader30/30, group/page16/16, stale Refresh16/16 and Detail34/34, retaining every
prior regression identity. Static call/duplicate/size ratchets hold and protected
package/source pins match with Excel closed. Shipping presentation, remaining
filters, broader role/chain and full/visible acceptance stay open; runtime is still
an uncommitted candidate pending those implementation gates.
See [paging evidence](../../../invSys_fork/tests/integration/plan022_slice4be_event_groups_results.md).

**Current Events publication checkpoint (2026-09-13):** Core's ordinary snapshot
path publishes the separate bounded Events artifact under D18. The public Admin
Generate Inventory Snapshot API returns its independent Events notice; this does
not establish a new Ribbon control or complete visible Admin acceptance.
Calibrated pre-implementation RED is **27 PASS / 39 FAIL**. The reviewed isolated
candidate compiles all five XLAMs and passes publication **66/66**, Detail **34/34**,
Refresh **16/16**, Settings **187/187**, populated Viewer, smoke **86/86**, native
Shipping layout **1/1**, reusable Production/restart **2/2**, and Receiving
**854/854**. Receiving and Settings retain every previous check identity/GREEN
without duplicates. Earlier native failures remain recorded in the linked evidence.

The latest full-chain retry finishes **31/31**, with live **48/48**, but Windows
records a native Excel fault just after the report. The verified empty recovery
child closes without saving and preserves all three loaded add-in files. Clean
native shutdown and publisher acceptance therefore remain unproven. A tooling-only
package cleanup correction has focused **5/8 RED -> 13/13 GREEN**, real-Excel
**13/13** with zero package-close exceptions, and unchanged child-exit decisions
**4/4**. It does not explain or repair the native fault. Both released-deleted-handle
and unchanged-handle diagnostics pass **48/48**; no projection-fixture patch follows.

The actual Box Maker handler proves immediate publication of its durable owner
event before explicit Admin publication; all prior65 check identities/GREEN remain.
Preservation matches175 historical/15 candidate package pins,15 exact sources and
one reviewed visibility-only Shipping source change. The Shipping fixture's
unknown-column edit saves and reopens in VBA; earlier unreadable fixture output
never justified a runtime Shipping repair. The inspected held-line capture shows
pending sync, not a completed shipment or Action Path conclusion.

Viewer publication reads/paging, remaining Operations/Admin control coverage,
recordings, How-To/Diagnostic/Compare both, NAS and human acceptance remain open.
See [Events publication evidence](../../../invSys_fork/tests/integration/plan022_slice4be_events_publication_results.md)
and [package cleanup evidence](../../../invSys_fork/tests/integration/plan022_slice4be_package_cleanup_results.md).

**Published Viewer read test entry:** The existing D18 contract is now protected
by a separate real Settings -> Admin publication -> Viewer Open/Refresh/Search/
selection test. It checks current Admin visibility against already published
activity, invalid publication rejection, stale recovery and captured-context
invalidation. Missing runtime behavior must produce behavioral RED before the
Core/Operations reader changes. This adds no control or new architectural rule.
The complete packaged run is **9 PASS / 14 FAIL**,23 unique checks and no harness
failure. Publication fixture, source bytes and captured-context guards pass;
published activity/detail, rejection/recovery and the Shipping read boundary fail.
The passing hide-only check cannot establish policy enforcement because the
positive restore case fails. Optional foreground captures remain unavailable.
See [published read RED](../../../invSys_fork/tests/integration/plan022_slice4be_published_read_results.md).
The candidate Core/Operations reader follows the normative `EVENTS1` wire
refinement, preserving named details and separate Published/Loaded timestamps.
It applies current visibility at Core read time and removes the Viewer Shipping
authority fallback. This is implementation in progress, not acceptance GREEN;
the page/filter controls and complete Event Viewer/Action Path behavior remain open.
The isolated reader candidate now passes **23/23**, retaining every RED identity,
and five-package compile/cold-start checks. Refresh **16/16** and Detail **34/34**
remain GREEN after the same synthetic projection lines are published in the new
format. Broader all-source/paging, Shipping presentation, maintenance, role/chain
and visible acceptance remain pending; runtime implementation is not yet accepted.
The volume/group suite is now8PASS/8FAIL: every prior identity and all seven prior
GREEN checks remain, and published-only read now passes. Paging, counts/navigation
and unlike-unit summaries remain RED. Static evidence keeps dynamic-call,
duplicate-group and oversized-module ratchets unchanged; obsolete helper cleanup
still requires review before the runtime checkpoint is complete.

**Shipping publication test entry:** D18 requires current-state ShippingBOM and
station-profile ShippingHolds evidence, retaining every permitted line and exact
key. Actual Box Designer/Box Maker, Add and Hold handlers prepare a generated
fixture for the public Admin publication assertion. No control, caption or
permission changes; complete publication and human acceptance remain pending.
The test must distinguish absent publication from failed fixture preparation and
preserve both source bytes and every prior publication check.
Packaged diagnostic RED is **26 PASS / 21 FAIL**, no harness failure; all previous
36 check identities/21 GREEN remain. Actual two-component Boxing, Add/Hold and
durable owner-event fixture checks pass. The inspected held-line capture retains
pending sync; it cannot prove a completed shipment or Action Path conclusion.
All 175 package pins/16 protected source pins match and Excel is closed. See
[Shipping publication RED](../../../invSys_fork/tests/integration/plan022_slice4be_shipping_publication_red.md).
The next publisher implementation follows D18's fixed Core/Operations source
bridge and separate Events result. Admin Generate Inventory Snapshot retains its
permission and inventory path contract while reporting Events success, failure or
bootstrap deferral separately. No Viewer publication action is introduced.

**Slice 4be.3 publication/paging, test entry:** D18's approved complete-group,
published-only read and 100-record page rules govern the next focused packaged
test. Previous/Next and page/matching counts are discovered controls, currently
pending. Search/page changes use loaded evidence, and grouped summaries retain
all contributing detail without combining unlike units. No implementation GREEN
or complete-publication acceptance is claimed by this entry. The unchanged
detail candidate records **7 PASS / 9 FAIL** through actual Viewer handlers:
volume loading, filtered detail and source preservation pass; paging, grouped
summary and the published-only read boundary fail. See
[group/paging RED evidence](../../../invSys_fork/tests/integration/plan022_slice4be_event_groups_results.md).
The public Admin Generate Inventory Snapshot command is the next publication
test entry: D18 specifies a separate Core-owned Events JSON artifact with
verified publication time, whole-group bounds, source coverage and integrity.
This adds no operator mutation control and grants Viewer no publication action.
Publication implementation and its focused GREEN remain pending.
The public Admin command succeeds but changes canonical Inventory bytes:
combined RED is **8 PASS / 19 FAIL**, with a **1 PASS / 10 FAIL** publication-only
diagnostic isolating Inventory while other source hashes stay unchanged. D18
requires Core's scoped read-only source resolver; Admin will retain its existing
permission gate and delegate source acquisition to that reader. No source repair
or Auth provisioning change is authorized by the publication feature.
The scoped-reader candidate now passes **4/4** source-read checks after the
expanded source-scope baseline proved writable/open/changed source behavior.
Combined evidence remains **11 PASS / 18 FAIL** because publication and paging
are pending. Five packages compile; Detail **34/34**, Refresh **16/16**,
Settings **187/187**, Viewer and smoke **86/86** pass. Native layout and static
ratchets hold. The public Admin caption/permission gate is unchanged; its source
acquisition now stays read-only. Create Warehouse source integration is **15/15**
after correcting its import dependencies and the class export format; the
candidate XLAMs are unchanged by that harness recovery. Full-chain retry is
**31/31** with completed live-role **48/48**; the earlier native failure remains
recorded without an inferred cause. Full Receiving retains every prior GREEN:
**854/854**, no missing or duplicate checks. All 165 prior + five candidate package
pins and 16 protected source pins match with Excel closed. See the
[publication/source-read evidence](../../../invSys_fork/tests/integration/plan022_slice4be_publication_results.md)
for completed correction gates and remaining scope. This is not full Slice 4be acceptance.

**Publication coverage test extension:** D18's activity-group wire detail requires
the real Admin Settings Save Value attempt/result to publish as one exact-ID
group with all original records and truthful result metadata. Named source
coverage and reconciled counts replace a count-only coverage assertion as proof.
ShippingHolds is explicitly station-local current state, separate from ShippingBOM
and shared user activity. No operator control or permission changes in this test
entry; complete publication and fresh human acceptance remain pending.
The isolated actual-handler test is **6 PASS / 15 FAIL**; all four existing
source-read checks remain GREEN. The combined Viewer/publication attempts failed
in setup before reaching the new assertions. This diagnostic is not acceptance
GREEN; unchanged-package preservation passes. See
[mixed-source publication RED](../../../invSys_fork/tests/integration/plan022_slice4be_publication_coverage_red.md).
Designs' D18 `PUBLICATION_EVENTS` owner read is packaged **15/15 GREEN** after
3 PASS / 12 FAIL RED. It adds no visible control or permission; canonical reads
belong to publication and remain unavailable to Viewer handlers. The Events
artifact still fails fifteen publication checks. Compile/cold-start, Detail
34/34, Refresh 16/16, Settings 187/187, populated Viewer, smoke 86/86 and chain
31/31 with ordered live-role 48/48 pass. Receiving retries a recorded native-focus
setup failure and retains all 854/854 GREEN identities. Static limits and final
175-package/16-source preservation checks pass; physical/human acceptance remains
open. See [Designs source evidence](../../../invSys_fork/tests/integration/plan022_slice4be_designs_publication_source_results.md).

**2026-09-13, Slice 4be.3 selected-event detail:** Operations owns a read-only
Event Detail surface with exact source-event grouping, separate repeated-key
lines and cached profile rendering. The final packaged focused suite is
**34/34 GREEN**, including context loss during line selection and resize;
Refresh-failure regression is **16/16**. Five packages compile/cold start.
Settings retains **187/187**, populated Viewer passes, packaged smoke is
**86/86**, and full chain is **31/31** with ordered live-role child **48/48**.
Native layout and inspected captures pass; static ratchets hold with no
unexpected compiled-code changes. Automated evidence is not human acceptance.
All 150 prior / 15 candidate package pins and 16 protected source pins match;
Excel is closed and accepted deployment/NAS remain untouched.
Missing legacy metadata remains Unavailable, and profile changes apply only on
explicit Refresh. See the maintained
[Event Detail evidence](../../../invSys_fork/tests/integration/plan022_slice4be_event_detail_results.md)
for RED history and exact gate scope. Comprehensive publication, activity on the
new controls, Action Paths and human acceptance remain open.

**2026-09-13, Slice 4be.3, Events Refresh failure:** Existing D18 requires
Unavailable coverage and retained Stale content within the captured context.
The focused packaged callback/form-handler test is **16/16 GREEN**, after
6 PASS / 7 FAIL initial RED and 14 PASS / 2 FAIL empty-envelope RED. Failed
Events reads preserve rows/search/selection without reading Shipping supplements;
successful refresh clears Stale, and session/target changes invalidate content.
Five packages compile/cold start. Settings retains **187/187**, populated Viewer
regression passes, packaged smoke is **86/86**, and static ratchets hold.
The final synthetic Stale capture is inspected. Full chain is **31/31** with its
ordered live-role child **48/48**; all 140 prior / 10 candidate package pins and
16 protected source pins match. Excel is closed. See the maintained
[Refresh evidence](../../../invSys_fork/tests/integration/plan022_slice4be_viewer_refresh_results.md).
This enforces D18 without changing the normative contract. Comprehensive Events,
publication, Action Paths and human acceptance remain open.

**2026-09-13, Slice 4be.2, Operations Settings continuation:** Add Viewer
**Settings** and its Operations-owned **Event Tracking** surface with read-only
warehouse policy and the existing personal preference contract. The D18 surface
refinement requires captured-context reuse, no silent retargeting and preservation
of Viewer state. The combined packaged suite is **187/187**, preserving all 145
preceding checks and adding 36 Operations and six actual Admin launcher/Close
checks. Four-package isolation proves named Admin absence. The populated Viewer
regression passes all existing facts and Settings preservation on all three tabs.
Default/native maximize/restore, header alignment and readable captures pass.
The real Admin Close now unloads its default instance, correcting retained staging
missed by private-instance tests; actual-launcher RED 3/6 becomes GREEN 6/6.
Five packages compile, cold start and smoke 86/86 pass. Full-chain retry is 31/31
with ordered live-role child 48/48; its earlier native failure remains recorded.
All 115 prior / 25 candidate package pins and 16 protected source pins match.
Comprehensive activity, Viewer consumption, both presentations and human acceptance
remain open; the 187 checks do not complete Slice 4be.

**2026-09-13, Slice 4be.2, personal preference continuation:** Protect the four
fixed view choices, separate Save My Preference / Reset to Default / Reload,
effective-view and diagnostic-availability labels through the actual Settings
surface. D18 specifies the local storage/failure-display refinement. Surface RED
is 107 PASS / 5 FAIL; clean action RED is 123 PASS / 1 FAIL. All 141 local
Settings checks pass; the complete run is 145/145 with the added new-Excel-process
restoration and Core read with no Admin package loaded. Every prior GREEN remains.
Five packages compile, smoke is 86/86 and the capture was inspected. Static limits
and 105 prior package / 16 protected source pins hold. A native failure in an
extra restart-fixture bootstrap remains documented. Operations UI without Admin,
Viewer consumption, comprehensive activity and human acceptance remain pending.

**2026-09-13, Slice 4be.2, Event Detail profile work:** Event Tracking now has
Tracking, Event Detail and Action Paths section tabs. The profile editor stages
family/field enablement and order, locks required context, previews synthetic
values and exposes its own Save/Reset/Reload. D18's schema refinement describes
the complete profile snapshot and Core-owned Config tables. Surface RED is
64 PASS / 8 FAIL; clean no-write Save RED is 94 PASS / 3 FAIL. The corrected
candidate passes all 42 profile checks: 105 PASS / 2 FAIL overall, retaining every
prior GREEN. Save/reload, append-only versions, unknown columns, cancellation and
malformed-latest defaults pass. Five packages compile and smoke is 86/86; the
version-2 editor capture was inspected. Full Receiving remains 854/854; static
limits and all 90 prior package / 16 protected source pins hold.
Viewer consumption, preferences,
comprehensive activity and human acceptance remain open.

**2026-09-13, Slice 4be.2, previous cancelled-save correction:** A real Excel BeforeSave
cancellation exposed a false saved message and loss of staged policy edits.
Core now verifies Workbook.Saved after its single save call; cancellation reports
an unverified save and retains staging. Expanded packaged RED is 61 PASS / 4 FAIL;
the correction is 63 PASS / 2 FAIL, including 34/34 policy and 18/18 D5 checks.
Per-control staging/persistence, Reload and actual Close-discard checks pass.
Five packages compile and smoke is 86/86. Only the Core policy command changes
in the 180-component comparison. No contract change or completed Settings/user
acceptance is claimed; profiles/preferences and comprehensive activity remain open.

**2026-09-13, Slice 4be.2, previous tracking policy checkpoint:** Admin's Event Tracking
tab now stages collection, visibility, sequence eligibility, capture, optional
Admin visibility and the warehouse Action Path default. Save Tracking Policy
uses the D5 Core whole-request/expected-version command; Reset stages defaults
and Reload reads the current policy. Packaged policy RED is 44 PASS / 3 FAIL;
the expanded candidate is 54 PASS / 2 FAIL, including all 25 policy and 18 D5
checks. Detail profiles, personal preferences, policy-save observations and
comprehensive new-control activity coverage remain pending. The version-2
saved-policy capture was inspected; this is not human or Slice 4be acceptance.
Full Receiving remains 854/854 and packaged smoke 86/86; five packages compile,
static limits hold and preserved package/source pins match.
The governing D18 contract is unchanged. See the linked Settings evidence.

**2026-09-13, Slice 4be.2, previous UI checkpoint:** General/Event Tracking tabs
and section headings are implemented in the isolated tabbed candidate; the
tracking editors are explicitly unavailable pending implementation. Focused
tab/layout checks pass 10/10 and D5 remains 18/18. The overall 31-check run is
28 PASS / 3 FAIL for the still-missing save actions, capture control and personal
selector. Five packages build/compile, cold start passes and smoke is 86/86.
This is not completed Settings, Action Path or Release 1 acceptance. See the
linked Settings evidence below and section 4.3 for the actual controls.

**2026-09-13, Slice 4be.2, initial RED:** The packaged Settings surface has protecting
RED: 26 checks, 21 PASS / 5 FAIL, preserving all 18 prior D5 identities and GREENs.
The live form still lacks the approved General/Event Tracking tabs, tracking
sections/actions, capture-off control and Action Path view selector. Opening
does not change Config bytes. The capture was inspected; this is not human
acceptance, tracking persistence GREEN or proof of the Ribbon-open gate. No
runtime control has changed. See
[Settings RED and remaining action tests](../../../invSys_fork/tests/integration/plan022_slice4be_tracking_settings_results.md).

This is the readable Release 1 control catalog after review-checklist answers
1-3 and 6-7. It describes the implemented source and explicitly labels packaged
or visible acceptance still pending. For the deliberate D15 Production priority
change, it also records the approved target controls and separately labels the
implemented and packaged D13 acceptance state. The normative authority remains
`invSys-Design-v4.11.md`.

The catalog was derived from:

- the 17 retained `.frm` files under `src` after reviewed reachability cleanup;
- all four checked-in `.frx` designer blobs;
- the current deployed five-package set in `deploy/current`;
- runtime control-construction calls and their event handlers; and
- the 2026-08-04 and 2026-08-08 operator screenshots and acceptance reports.

The retained forms produce 17 distinct components. Item search uses the single
Core-owned `frmItemSearch` runtime canvas plus role profiles in
`Core.cDynItemSearch`; no role-named or duplicate template shell remains.

The original inventory sections cover forms. Under D18, the activity coverage
catalog must additionally account for every reachable Operations/Admin Ribbon
control and worksheet button, including deliberate exclusions and pending
implementation. The older `controls.md` remains historical guidance; it does not
limit D18's comprehensive coverage requirement.

### Status terms

| Term | Meaning |
|---|---|
| Active | A current launcher or workflow constructs and uses the form. |
| Runtime-generated | The `.frm` has an empty designer and creates controls in VBA. |
| Designer-backed | Controls are stored in a checked-in `.frx` blob. |
| Stub | A visible, intentional Release 1 placeholder, currently Purchasing in Receiving. |

## 2. Acceptance findings that affect this catalog

### Role launcher/session stability: visible checkpoint passed

Against `WHT7025AE` / `S1`, repeated Receiving, Production, and Shipping
launches reused their respective saved workbooks and forms; no additional
operator workbook opened. Activating another workbook did not rebind the forms,
and minimizing the bound workbook minimized its form with it. After restarting
Excel and repeating the launches, the session remained stable. The verified
workbook names are `WHT7025AE.Receiving.Operator.xlsm`,
`WHT7025AE.Production.Operator.xlsm`, and
`WHT7025AE.Shipping.Operator.xlsm`.

### Central Aggregator global snapshot: packaged GREEN; physical UAT pending

The advisory-only Global Inventory Snapshot now displays the exact immutable
`System_Key` beside `WarehouseId`, SKU, quantity, timestamp, and source
snapshot. It preserves distinct same-SKU entities rather than merging them by
SKU. The packaged two-isolated-warehouse proof is 10/10 GREEN, including a
same-warehouse catch-up from 8 to 11 while the other warehouse remains 5. This
does not constitute visible acceptance on two physical computers; that Release
1 checkpoint remains open. The 2026-09-01 read-only NAS preflight found one
NAS-backed `WH1` target with two station entries, while the only separate
`WH80` configuration remains rooted at local `C:\\invSys\\WH80`; it is not a
second connected warehouse. Physical Aggregator acceptance therefore requires
explicit staging of a second NAS-backed warehouse root and a second Windows/
Excel station. The approved UAT sequence and evidence boundary are Plan 022
Slice 4bd; it must retain WarehouseId/System_Key distinction and mark the
global snapshot advisory/read-only.

The Admin ribbon must expose the existing `ADMIN_MAINT`-gated **Aggregate
Global Snapshot** command before the physical checkpoint. The command is an
operational entry point for the existing Aggregator service, not a new source
of inventory authority: it uses the selected warehouse configuration's
`PathSharePointRoot`, writes only the advisory global snapshot, and reports
missing configuration or published snapshots with setup guidance. It does not
create, change, or select a warehouse runtime root.

### Multi-server Aggregator source set: implementation in progress; isolated D13 GREEN; physical UAT pending

Architecture D17 adds `frmAggregationSources` to the existing `ADMIN_MAINT`
**Aggregate Global Snapshot** command. The form discovers currently connected
and remembered NAS roots on open, has a refresh action, and exposes Windows
user/password fields with **Connect + Discover** only after explicit **Add
Server**. It also has a
multi-select source list, selected-source count, rejected/skipped list,
**Aggregate Selected Sources**, and **Close**. The source list displays
WarehouseId, server root, published snapshot path, freshness, source
fingerprint, and READY state. Discovery is read-only: only a readable runtime
`tblWarehouseConfig`, its configured published snapshot, and a matching
snapshot WarehouseId produce a selectable source. Credentials are cleared
after connection, are never saved in the source set, and the form never changes
the normal Send To warehouse target. Physical two-server/two-computer UAT is
still pending.

### Slice 4be shared Events and How-To/Diagnostic Action Paths: approved; foundation in progress

**Approved D5 prerequisite, 2026-09-06:** Admin Settings **Save Value** keeps its
existing UI but invokes a dedicated Core configuration-write service. Core
rechecks sign-in, `ADMIN_MAINT`, and the form's captured warehouse/station at save;
a changed target requires reopening Settings. Production **Retrieve UOM Catalog**
retains its validated UOM-only `PROD_POST` route; it does not grant general
configuration access. Config read/Reload must not repair or save source data.
The successful save status is **Configuration saved.** Missing required
configuration is rejected before writing and directs the administrator to
explicit setup; unrelated dirty workbooks are preserved.
Packaged D13 is GREEN at 18/18, including missing required configuration;
all five projects compile, live-role regression
passes 48/48 and the ordered Release 1 chain passes 30/30. The actual Settings
save was visibly captured and inspected; fresh human acceptance is not claimed.
See the [D5 evidence](../../../invSys_fork/tests/integration/plan022_slice4be_d5_config_commands_results.md)
for package hashes, remaining/final regression gates and compile-only repairs.
The separate Event Detail/Action Path contract was approved on 2026-09-07.

Architecture D18 is approved as revised on 2026-09-07 and synchronized with
Plan 022 Slice 4be. The user approved a synthesis:
shared event/control evidence supports both a How-To guide and a diagnostic
sequence, with both presentations available for comparison. This replaces the
inactive proposal that would have discarded curated Save/Import/Export.
The current normative contract explicitly extends the bounded Viewer baseline.
The controls below are approved targets; implementation and visible acceptance
remain pending. Existing D5 evidence above remains valid.

| Approved target surface/control | Displayed wording and behavior |
|---|---|
| Viewer Events scope | **Operator actions** (default) / **All published events**; Business event/User activity/Current state labels. Internal reservation is **Inventory Reserved**, never **Shipment Held** without Hold. |
| Viewer filters and paging | Search, **Event family**, source/outcome and accepted remembered date filter; **Previous**, **Next**, matching/available/page counts. 100 matching records per page; newest 5,000 complete durable groups, explicit omissions and coverage. |
| Viewer selected event | **Event Detail**, with versioned allowlisted profile and all contributing exact-key/UOM lines; **Show Action Path** (off per form session) opens related guide/evidence using the preferred view. Missing control evidence says **Recorded controls unavailable**. |
| Viewer time/status | **Published**, **Loaded**, **Stale**, **Recorded time (zone unavailable)**, and missing/disabled/excluded source coverage. No false empty-success or invented UTC. |
| Viewer Action Paths tab | Name, tags, instructions, selected-events summary, path search/results, version/origin/release status, observed-run selection and **How-To**, **Diagnostic**, **Compare both**. Switching preserves path/version/run selection. |
| How-To editing | Add/remove/reorder selected steps and edit human instructions; **Create Guide from Recording**, **Save**, **Export**, **Import**. Save/export/import require ACTION_PATH_MAINT. **Authored instruction**, **Observed control**, **Business outcome** distinguish provenance; editing never changes observation history. |
| Diagnostic recording | **Start Recording**, **Stop Recording**, **Cancel Recording**, recording status/counter, expected ordered steps and terminal outcome, **Evaluate**. Recording and Evaluate never dispatch controls. Explicit Run is separately authorized under D18-REPLAY-01. One actor/warehouse sequence may span several forms/submissions. |
| Diagnostic result | **Conclusion observed**, **Awaiting published result**, **Failed**, **Cancelled**, **Incomplete evidence**; **Interrupted** and **Partial: action limit reached** explain capture completeness. A command-only conclusion says **Command completed; Domain application not asserted**. |
| Compare both | Same guide version and observed run, How-To instructions beside actual controls/results; matched/missing/extra/failed/unavailable steps. Imported observations say **Origin evidence** and cannot prove a local run. |
| Admin Settings tabs | **General** retains existing settings/carrier/UOM/connection controls; dedicated **Event Tracking** tab contains Tracking, Event Detail and Action Paths sections. Warehouse policy/profile editing requires ADMIN_MAINT at open/save. |
| Tracking policy | Family/control catalog with optional collection, Viewer visibility, recorded-sequence eligibility, and **Required** rows that cannot disable canonical/audit collection. Command/result collection defaults on; navigation/selection defaults off. **Capture recorded controls** defaults off and enables eligible navigation during explicit recording. |
| Eligible Admin activity | AdminViewerEventLoggingEnabled defaults True, controls eligible non-inventory projection visibility only, never required business/security/audit recording. Hidden sources also remain hidden in saved guides; show **Hidden by policy**. |
| Detail profile | Event family, allowlisted field selection/enabled/order, synthetic preview, displayed version and **Save Detail Profile**. Required identity/outcome/source/time/coverage/freshness remain visible. |
| Default and personal view | **Preferred Action Path view**: How-To / Diagnostic / Compare both. Warehouse default How-To; user may choose **Use warehouse default** or a local override, scoped by Windows user + invSys user + warehouse and restored after restart. It does not change collection policy. |
| Operations personal Settings | Viewer **Settings > Event Tracking** exposes the view preference and effective tracking status read-only. Signed-in Operations-only users can save their preference without installing Admin or gaining ADMIN_MAINT. |
| Settings actions | **Save Tracking Policy**, **Save Detail Profile**, **Save My Preference**, **Reload**, **Reset to Default**. Separate save scopes; Reset stages only, Close discards unsaved edits. No synthetic-preview recording. |
| Evidence availability | **Not tracked**, **Hidden by policy**, **Tracking unavailable**, **Unavailable**, **Older release**; gaps cannot satisfy a diagnostic conclusion. Counter limit 256 actions; maximum saved record 1 MiB with explicit failure, never silent truncation. |
| Structured warning/error | Stable EventCode, logical owning workflow, operation/correlation, severity, fixed explanation/next step and **Changed**, **Unchanged**, or **Unknown** operational-data effect. Unknown/partial outcome cannot imply success or rollback. No raw exception text or backend procedure names. |

Every discovered control or safeguard records its governing architecture rule,
logical owner, handler/reachability, context, status, protecting test and rationale.
These entries may clarify or constrain the architecture; contradictory or
materially weaker behavior requires an explicit approved architecture decision.
The shared recorder is re-entrancy guarded and cannot execute remediation,
retry a business action or dismiss existing errors. How-To remains advisory;
RetryAllowed describes comparison with an observed retry only.

**4be.1 first discovered controls and test identities (2026-09-07):** These
catalog entries implement D18's owner/code/instance distinction; they add no
capability or workflow action. Their candidate observation implementation passes
70/70 focused checks; full catalog coverage and user acceptance remain pending.
The first packaged test was RED at 19 PASS / 12 FAIL, including all 18 existing
D5 checks still GREEN; the two controls below supply three exercised cases.
See [first activity RED](../../../invSys_fork/tests/integration/plan022_slice4be_activity_red_results.md).

| Stable ControlId | Context / existing handler | Logical owner and facts | Verification / rationale |
|---|---|---|---|
| ADMIN_SETTINGS_SAVE_VALUE | Admin Settings Save Value; `frmAdminSettings.mBtnSaveConfig_Click`; captured warehouse/station and ADMIN_MAINT | CORE_CONFIGURATION; CONFIG_SAVE_REQUESTED has Unknown effect; CONFIG_SAVE_COMPLETED has Changed only when a changed value was confirmed saved | First 4be.1 packaged test reuses the actual successful D5 form action; proves shared evidence without moving write ownership into the recorder. |
| PRODUCTION_UOM_RETRIEVE | Production Retrieve UOM Catalog; `frmProduction.mBtnUomCatalogRetrieve_Click`; validated PROD_POST route, ADMIN_MAINT compatibility | CORE_CONFIGURATION; UOM_RETRIEVE_REQUESTED has Unknown effect; UOM_RETRIEVE_COMPLETED has Changed for a confirmed version increment; UOM_RETRIEVE_DENIED has Unchanged/Blocked after pre-write denial | First 4be.1 test exercises successful and denied real form actions, preserves staging on denial and requires no user-control observation from a direct service call. |
| ADMIN_UOM_ADD | Settings > General > Recipe UOM Catalog > `btnUomAdd` / **Add**; `frmAdminSettings.mBtnUomAdd_Click`; captured context and existing ADMIN_MAINT | CORE_CONFIGURATION; catalog 10, Command; confirmed saved change differs from already-present UNCHANGED; empty source references and no entered value | D18 packaged RED 58/68 then GREEN 126/126; expanded catalog/policy/publication gate 225/225. Baseline release regressions and the separate diagnostic mappings below are verified; broader acceptance remains open. |
| ADMIN_UOM_REMOVE | Same section > `btnUomRemove` / **Remove**; `frmAdminSettings.mBtnUomRemove_Click`; existing no-selection validation and ADMIN_MAINT | CORE_CONFIGURATION; catalog 10, Command; owner confirms Changed/Unchanged, validation and denial remain distinct | Focused actual-handler GREEN 126/126, expanded gate 225/225; no selected UOM in activity. Broader acceptance pending. |
| ADMIN_UOM_RESET | Same section > `btnUomReset` / **Reset**; `frmAdminSettings.mBtnUomReset_Click`; existing ADMIN_MAINT and native Yes/No question | CORE_CONFIGURATION; catalog 10, Command; REQUESTED before confirmation, CANCELLED only for No, context rechecked before owner dispatch | Actual Yes/No paths pass in focused 126/126, with three reviewed native captures. Cancelled editor choice has separate 96/2 RED then 98/98 GREEN with six fresh captures; broader acceptance pending. |

These are the initial test cases, not a claim of comprehensive coverage. The
full reachable Operations/Admin catalog and remaining result branches are still
required. New stable codes and controls inherit D18 semantics; they do not
substitute for immutable RecordId/ActivityId or exact inventory System_Key.
The initial foundation reads D18's versioned Config policy tables; built-in
policy is explicitly version 0, while malformed policy reports tracking
unavailable. A training-store failure appends **Tracking unavailable** to the
owning form's normal result without suppressing that result or repeating work.
The actual Save Value and Retrieve UOM Catalog handlers also reject a changed
invSys session before executing the command, including sign-out/sign-in as the
same actor. Settings says **Session or warehouse changed. Reopen Settings before
saving.** Production says **Session or warehouse changed. Reopen Production
before retrieving the catalog.** This enforces D18's captured-session rule;
optional store failure still permits an otherwise authorized command.
See [foundation candidate evidence](../../../invSys_fork/tests/integration/plan022_slice4be_activity_foundation_results.md).

**UOM/Boxing diagnostic completion, 2026-09-22 -- isolated candidate verified:**
D18's explicit UOM COMPLETED/UNCHANGED and Boxing CONFIRMED mappings pass
460/460 after eight actual-recording/editor/Evaluate RED failures. Request,
denial, rejection, failure, Reset cancellation and pending submission do not
become positive completions. Command completion retains its visible warning
that Domain application is not asserted; the separate all-source application
rule remains. No control or owning outcome is added. The applicable regressions,
release-chain retry and fresh General Settings proof are verified above;
comprehensive control coverage and human acceptance remain open.

**Settings editor observation controls, 2026-09-22 -- isolated observation checkpoint; completion pending:**

Architecture v4.11 D18's Settings editor observation refinement governs these
26 catalog-11 additions. The expanded actual-handler candidate passes 450/450,
retaining all first-GREEN checks after 141 expected failures and resolving five
additional denied-Reload synthetic-selection failures. Eight visible captures,
five compiles, cold start and static limits pass. Diagnostic terminal mappings
then pass 780/780 after 27 expected failures, with 54 reviewed captures. The
completed test has a shutdown limitation; normal shutdown, broader regressions
and release acceptance remain pending. No row is accepted merely by registration. See the
[Settings observation evidence](../../../invSys_fork/tests/integration/plan022_slice4be_settings_editor_activity_results.md).
Admin Tracking and Event Detail saves
retain CORE_CONFIGURATION/ADMIN_MAINT authority; their other actions use
ADMIN_SETTINGS_UI and cannot write saved settings. Both personal-preference
surfaces use CORE_PERSONAL_PREFERENCE and the existing captured signed-in context,
without adding a service capability. Admin's form access gate remains separate.
All records use fixed captions and empty source references, never selected values.

| Stable ControlId | Fixed caption / surface | Actual callback | Class / owner fact |
| --- | --- | --- | --- |
| ADMIN_TRACKING_SELECT_CONTROL | Family / control; Admin > Settings > Event Tracking > Tracking | cAdminTrackingPolicy.mRows_Click | Navigation; SELECTED, saved settings unchanged |
| ADMIN_TRACKING_CAPTURE | Capture recorded controls; same Tracking section | cAdminTrackingPolicy.mCapture_Click | Navigation; STAGED, unsaved policy only |
| ADMIN_TRACKING_ADMIN_VISIBLE | Show optional Admin events; same section | cAdminTrackingPolicy.mAdminVisible_Click | Navigation; STAGED |
| ADMIN_TRACKING_DEFAULT_VIEW | Warehouse default view; same section | cAdminTrackingPolicy.mView_Change | Navigation; STAGED |
| ADMIN_TRACKING_COLLECT | Collect selected control; same section | cAdminTrackingPolicy.mCollect_Click | Navigation; STAGED |
| ADMIN_TRACKING_VISIBLE | Visible in Viewer; same section | cAdminTrackingPolicy.mVisible_Click | Navigation; STAGED |
| ADMIN_TRACKING_SEQUENCE | Eligible for recorded sequence; same section | cAdminTrackingPolicy.mSequence_Click | Navigation; STAGED |
| ADMIN_TRACKING_SAVE | Save Tracking Policy; same section | cAdminTrackingPolicy.mSave_Click | Command; Core save result remains separate from POLICY_CHANGED interruption; no fabricated COMPLETED activity |
| ADMIN_TRACKING_RESET | Reset to Default; same section | cAdminTrackingPolicy.mReset_Click | Command; STAGED, no save |
| ADMIN_TRACKING_RELOAD | Reload; same section | cAdminTrackingPolicy.mReload_Click | Command; REFRESHED, read only |
| ADMIN_DETAIL_SELECT_FAMILY | Event family; Admin > Settings > Event Tracking > Event Detail | cAdminEventDetail.mFamily_Change | Navigation; SELECTED |
| ADMIN_DETAIL_SELECT_FIELD | Field; same Event Detail section | cAdminEventDetail.mRows_Change | Navigation; SELECTED |
| ADMIN_DETAIL_SHOW_FIELD | Show selected field; same section | cAdminEventDetail.mEnabled_Click | Navigation; STAGED |
| ADMIN_DETAIL_MOVE_UP | Move Up; same section | cAdminEventDetail.mUp_Click | Command; STAGED |
| ADMIN_DETAIL_MOVE_DOWN | Move Down; same section | cAdminEventDetail.mDown_Click | Command; STAGED |
| ADMIN_DETAIL_SAVE | Save Detail Profile; same section | cAdminEventDetail.mSave_Click | Command; COMPLETED only from confirmed Core profile save |
| ADMIN_DETAIL_RESET | Reset to Default; same section | cAdminEventDetail.mReset_Click | Command; STAGED, no save |
| ADMIN_DETAIL_RELOAD | Reload; same section | cAdminEventDetail.mReload_Click | Command; REFRESHED, read only |
| ADMIN_PATH_PREFERENCE_SELECT | Preferred Action Path view; Admin > Settings > Event Tracking > Action Paths | cAdminActionPathPreference.mChoice_Change | Navigation; STAGED |
| ADMIN_PATH_PREFERENCE_SAVE | Save My Preference; same Action Paths section | cAdminActionPathPreference.mSave_Click | Command; verified local personal save only |
| ADMIN_PATH_PREFERENCE_RESET | Reset to Default; same section | cAdminActionPathPreference.mReset_Click | Command; STAGED, internal choice change unobserved |
| ADMIN_PATH_PREFERENCE_RELOAD | Reload; same section | cAdminActionPathPreference.mReload_Click | Command; REFRESHED, read only |
| VIEWER_PATH_PREFERENCE_SELECT | Preferred Action Path view; Operations > Viewer > Settings > Event Tracking | frmEventTrackingSettings.mChoice_Change | Navigation; STAGED |
| VIEWER_PATH_PREFERENCE_SAVE | Save My Preference; same Operations section | frmEventTrackingSettings.mSave_Click | Command; same context-only Core personal boundary |
| VIEWER_PATH_PREFERENCE_RESET | Reset to Default; same section | frmEventTrackingSettings.mReset_Click | Command; STAGED, internal choice change unobserved |
| VIEWER_PATH_PREFERENCE_RELOAD | Reload; same section | frmEventTrackingSettings.mReload_Click | Command; REFRESHED, read only |

Each handler guards its captured context before work. REQUESTED precedes owning
validation/permission checks when collection is eligible. Older saved policies
do not enable these controls implicitly. Save outcomes come from explicit owner
branches; no report parsing, COMPLETED save outcome from staging, or clean-rollback inference.
The normative Settings terminal-fact table separately defines completion of each
explicit staging/read/selection action; it never substitutes that action for
Save, alters the original outcome or asserts Domain application. All 26 controls
remain pending packaged evidence.
Successful Tracking Policy save preserves its existing version-change recording
interruption. Disabled/unavailable tracking cannot block or retry the owning
command. Initialization, direct services, programmatic selections, preview and
post-save rendering/Reload remain unobserved. The focused test must exercise each
actual callback once and independently verify the owner's effects, policy/context
invalidation, preference isolation, prior catalog definitions and unchanged source
records. General Settings/lifecycle/navigation and other role coverage stay pending.

**Receiving discovered control, 2026-09-07 -- focused candidate GREEN:**

| Stable ControlId | Context / existing handler | Logical owner and facts | Verification / rationale |
|---|---|---|---|
| RECEIVING_CONFIRM_WRITES | Receiving Receipts tab, Confirm Writes; `frmReceiving.mBtnConfirm_Click` -> `modReceivingActivityAction.ConfirmWrites` -> existing `modReceivingPostingService.ExecuteConfirmWrites`; captured role workbook, warehouse/session and RECEIVE_POST | RECEIVING_WORKFLOW; entry and CONFIRMED/PENDING effects Unknown; every exact source event comes from the owning queue operation. Submission or batch-level success alone cannot establish every Domain event's application. | D18 governs. Initial 30 PASS / 8 FAIL progressed to 133/133, then 190/190 GREEN on unchanged packages. Applied, pending, stale, unavailable-store, denied, partially validated, uncertain-submission and explicit-retry form cases preserve business/binding/extra-column guards. Eight actual captures inspected. See current evidence for compatibility, delivery and release gates. |

See [Receiving activity RED](../../../invSys_fork/tests/integration/plan022_slice4be_receiving_activity_red_results.md)
and [current candidate evidence](../../../invSys_fork/tests/integration/plan022_slice4be_receiving_activity_results.md).
The catalog-3 extension now tracks Add Selected, Add Disposition and Confirm
Dispositions through their actual handlers; see the coverage record below and
[staging/disposition evidence](../../../invSys_fork/tests/integration/plan022_slice4be_receiving_staging_results.md).
This entry records an
existing reachable control and its D18 evidence requirement; it adds no workflow,
permission or application authority. Codes and source-reference validation are
implemented; denial, validation rejection, uncertain submission failure and
explicit retry now have focused real-handler evidence. Publication, remaining
control coverage and human acceptance remain unfinished.

The D18 wire refinement defines `RECEIVE_CONFIRM_REQUESTED`,
`RECEIVE_CONFIRM_CONFIRMED`, `RECEIVE_CONFIRM_PENDING`,
`RECEIVE_CONFIRM_DENIED`, `RECEIVE_CONFIRM_REJECTED` and
`RECEIVE_CONFIRM_FAILED` for this control. CONFIRMED/PENDING have Unknown Domain
effect; confirmed queue references carry SubmissionState Submitted, uncertain
submission carries Unknown. Pre-submission rejection/denial has no references.
Catalog 2 adds the control and retains catalog-1 reads; an older saved policy
must explicitly include the new control before optional tracking is available.
The form must reject a stale session before confirmation and append Tracking
unavailable when optional observation fails without blocking authorized work.
The setup ownership regression also proves Admin Seed closes only Config opened
by its implicit station-inbox setup, preserving a pre-existing workbook and its
unknown columns. No new operator control or permission was introduced by that fix.
These declarations inherit D18; the current confirmation cases have packaged
GREEN evidence, while the remaining outcome/coverage work is identified above.

The completed activity catalog must account for all reachable Operations/Admin controls,
including intentional exclusions. Future eligible Admin activity gains stable
IDs in a separate NAS `Training\Activity\<WarehouseId>` store; existing
station-local audit history and pre-sign-in activity are not fabricated as
complete warehouse history. Action Paths remain in NAS
`Training\ActionPaths\<WarehouseId>`. Both stores are non-authoritative.
Neither recording nor evaluation processes or mutates business authority.

**Receiving coverage, 2026-09-08 (D18; catalog 6 packaged GREEN):**
The following identities account for the current Receiving surface. Rows marked
pending are reserved and do not enable collection. Command/result defaults
and optional navigation/selection defaults remain D18's rules. Every future
handler test must distinguish explicit operator actions from programmatic field
changes and preserve the captured workbook/session. No field value is recorded.

Candidate `validation-receiving-navigation-identity` passes the complete
**771/771** activity/form suite, retaining every prior 596/767 check identity.
All thirteen mouse/keyboard routes, programmatic/internal exclusions, stale or
closed captured context and optional-policy/store failures are protected.
`NavigationSelection` preserves existing detail/tab owners;
`modReceivingNavigation` owns the typed UI boundary/presentation and
`cReceivingSelectionInput` owns form-local input provenance. Geometry/captions
are preserved; optional navigation collection defaults off. Recording integration
remains pending.

The release chain exposed duplicate Core-generated System_Key values during
Admin Seed. D14's existing uniqueness requirement is restored by the shared
native GUID utility, with no change to saved identities or Domain rejection.
Focused identity checks pass 100,000 creations without duplicates; the corrected
ordered chain passes 30/30. Build/compile, smoke 86/86, live roles 48/48, Viewer,
layout/native transitions and public launchers 3/3 pass. Full reusable Production
and clean restart pass 2/2; all technical gates for this checkpoint are GREEN.
Native identity unavailability raises "System identity unavailable." instead of
inventing a key; Training retains its existing failure wording. Plan 022 and the
[navigation evidence](../../../invSys_fork/tests/integration/plan022_slice4be_receiving_navigation_results.md)
retain the RED evidence and explicit three-group event-adapter maintenance
exception; no business authority or existing size limit is relaxed. Comprehensive
4be coverage and human acceptance remain open.

**Receiving denial acceptance update, 2026-09-08:** The later candidate still
requires a passing full reusable Production/restart gate. Read-only dependency
inspection variants pass 2/2, but timing-only and save-only variants fail. Corrected
native observers capture `0xc0000005` before `0xc0000028`; the initial observer's
2/2 result is inconclusive because it could swallow unrelated exceptions.
Synthetic calibration now passes 15/15. A separately copied five-package set,
explicitly recompiled before saving with all 168 source components unchanged,
passes the initial complete workflow and fails restart (1 PASS / 1 failure).
The same set passes 2/2 with fixed harness restart markers and no VBA/project
inspection, leaving timing/intermittency unresolved. All 20 pinned packages in
the four preserved diagnostic sets remain unchanged; Excel is closed.
No control wording, capability, ownership or runtime source changes in this
diagnosis; no build fix, checkpoint completion or human acceptance is established.
See [Production diagnostic evidence](../../../invSys_fork/tests/integration/plan022_slice4be_production_provenance_diagnostics.md).

The subsequent full exit-boundary diagnostic passes 2/2 with verified terminal
first process and distinct restarted process, without adding a wait. The original
candidate still fails at batch scale with a first-chance execute access violation;
its supplying VBA call remains unknown. Metadata calibration passes 24/24. A
separate live SaveAs/detector calibration disproves the suspected build-order
defect: the saved XLAM is not loaded, and the existing builder passes 7/7 external
edit checks with a 5/5 detector calibration. No build or runtime implementation
changed; these findings do not close the Production gate or alter any control.
See [exit/execute evidence](../../../invSys_fork/tests/integration/plan022_slice4be_production_exit_and_execute_results.md).

Memory-metadata calibration now passes 27/27 observer and 10/10 allocation checks.
Initial-session and fresh-restart observed full workflows each pass 2/2 without
an exception capture, as does one bounded original-candidate repeat. The actual
failing memory region remains unclassified; all 20 package pins are preserved.
No runtime/control change or Production acceptance follows from these diagnostic
passes. Native worksheet input remained unproved on 2026-09-08, when the session
lacked input-desktop access and a foreground window. See
[memory diagnostic evidence](../../../invSys_fork/tests/integration/plan022_slice4be_production_memory_diagnostics.md).

**Current verification, 2026-09-12:** The unchanged original candidate now passes
the unmodified full Production/restart gate **2/2** after outage recovery, with no
debugger, source instrumentation, project inspection or reduced workflow. The
earlier native crash remains unexplained; no runtime fix or human acceptance is
claimed. The separate Release-marker diagnostic also passes 2/2 with 11 complete
sequences. All 20 package pins are preserved and Excel is closed. Desktop access
is now available. Subsequent native input calibration passes 8/8 and the packaged
worksheet caller proof passes 115/115; see the coverage row and surface evidence below.
See [Release/recovery evidence](../../../invSys_fork/tests/integration/plan022_slice4be_production_release_boundary_diagnostics.md).

**Worksheet activity refinement, 2026-09-12:** D18 reserves catalog7
RECEIVING_WORKSHEET_CONFIRM, a Command owned by RECEIVING_WORKFLOW with existing
RECEIVE_POST eligibility, caption Confirm Writes, surface Operations > Receiving
> Received Tally, and prefix RECEIVE_WORKSHEET_CONFIRM_. Actual native entry
captures its worksheet/workbook and trusted session, retains that binding, and
rechecks context before owner entry. Programmatic macro/service calls remain
unattributed. Owner REJECTED retains Warning/Unknown; no rollback is implied.
Catalogs1-6 and prior controls remain unchanged. Native115/115 protects
reachability; the isolated candidate now passes focused worksheet activity133/133
after meaningful RED121PASS/12FAIL and preserves full activity845/845. Expanded
native submission scenarios now pass175PASS/35FAIL RED ->210/210 GREEN, including
pending/unknown references and tracking-failure notification-boundary checks. Native
denial, sign-out, workbook-switch, closure and mid-tracking target/session guards
pass215/215 on the rebuilt set, including directly verified second warehouse ID,
runtime root and signed-in actor. Remaining stability/visible acceptance is pending. Plan022
and the worksheet evidence below record the same scope and remaining gates.

Candidate regression limits: live48/48, Viewer, layout geometry and standard
isolated Production/restart2/2 pass; the unchanged clean full chain passes30/30
after an earlier native failure. Combined public launchers still fail twice at
Production's batch-scale check after Receiving, while the pinned original passes
3/3. Native crash causes remain unresolved. An identical-source rebuild passes
the combined launcher gate3/3, focused worksheet210/210 and all five compiles;
its full activity845/845 and smoke86/86 also pass. Its first live-role run stops
at39PASS/1harness exception in Production Complete Run (RPC0x800706BE, native
c0000028/ntdll.dll); recovery files were preserved. The original comparison and
unchanged clean rebuild then both pass48/48; native stability remains unresolved.
Rebuilt full chain30/30, Viewer and layout geometry/window checks also pass;
Windows still records a combase.dll access violation in the chain time window.
Full reusable Production/restart passes2/2 without reduced flags or diagnostic
mutations. Source checkpoint01891bb is
pushed; neither set is an accepted deployment. The empty layout
validation form also shows partial clipping of the **Committed / Used** heading;
normal-form recheck and visible acceptance remain pending. No Production layout
source changed in this worksheet checkpoint.

| Stable identity / surface | Existing route and logical owner | Coverage status / protecting evidence required |
|---|---|---|
| RECEIVING_OPEN; Operations Receiving Ribbon button | Generated `RibbonOnActionOperations` dispatch for `btnOperationsReceivingForm` -> `modTS_Received.ShowReceivingForm True`; RECEIVING_WORKFLOW | D18 REQUESTED precedes the existing Core RECEIVE_POST guard; its pre-owner rejection records DENIED/Blocked/Unchanged with empty references. Same fixed caption Receiving; RECEIVE_OPEN_DENIED explains "Receiving form launch was not authorized." and advises "Review Receiving permissions before reopening." Repeated attempts stay distinct; getEnabled/direct guard calls and pre-sign-in are excluded. Captured context and optional tracking failure cannot authorize or redirect launch. Meaningful RED 112/21 -> focused GREEN 133/133; native-dialog GREEN 137/137 with both actual notices inspected; full activity 845/845 retains prior 771 and discovery 105 identities. The unchanged full reusable Production/restart gate passes 2/2 after recovery on 2026-09-12; earlier native crashes remain unexplained and are retained in evidence. No human acceptance or comprehensive 4be completion is claimed. |
| RECEIVING_ADD_SELECTED; Receiving Add Selected | `frmReceiving.mBtnAdd_Click` -> `AddSelectedInventory` -> `modTS_Received.StageReceivingFormItemForWorkbook`; RECEIVING_STAGING | Candidate GREEN: attempt/staged/pre-validation rejection/service failure, stale context, optional store failure and no activity from direct staging. Exact receipt System_Key/EventId and unrelated workbook preserved. Existing validation is extracted to `modReceivingAddInput`; no new business write owner. |
| DISPOSITION_ADD_SELECTED; Returns Add Disposition | Same Add handler -> `StageInventoryDispositionForWorkbook`; RECEIVING_DISPOSITION | Candidate GREEN: allocated existing keys and distinct RETURN/DUMP behavior, staged/rejected/failed observations and optional store failure, with no selected values in activity. |
| RECEIVING_CONFIRM_WRITES; Receiving Confirm Writes | Actual form -> `modReceivingActivityAction.ConfirmWrites` -> posting owner; RECEIVING_WORKFLOW | Candidate implementation and focused outcomes covered above; publication/sequence consumption still pending. |
| DISPOSITION_CONFIRM; Returns Confirm Dispositions | Same Confirm handler -> posting/disposition owner; RECEIVING_DISPOSITION | Candidate GREEN: four exact source events retained, independent RETURN/DUMP depletion and application once, Unknown Domain effect in activity. Publication/sequence consumption remains pending. |
| RECEIVING_REFRESH; Receiving/Returns Refresh | `mBtnRefresh_Click` -> `RefreshClicked` -> `RefreshReceivingUiForWorkbook`; RECEIVING_WORKFLOW | Candidate GREEN through actual handlers on both tabs. REQUESTED; REFRESHED/Info/Changed only for owner-confirmed non-stale projection; STALE/Warning/Changed for cached/fallback local metadata or projection; FAILED/Error/Unknown. The form preserves the owner's stale/failure cause; Boolean True alone does not prove freshness. Stale context prevents owner entry. Internal refreshes do not impersonate clicks. |
| RECEIVING_CLEAR; Receiving/Returns Clear | `mBtnClear_Click` -> `ClearReceivingFormStagingForWorkbook`; RECEIVING_STAGING | Candidate GREEN through actual handlers on both tabs. CLEARED/Changed for nonempty local staging, EMPTY/Unchanged, FAILED/Unknown for an owner failure including a partial two-table deletion. Unknown headers and captured context are preserved; no inventory mutation or replay. |
| RECEIVING_CLOSE; Close or window close | Button and native `UserForm_QueryClose` -> `modReceivingActivityAction.CloseForm`; RECEIVING_WORKFLOW | Checkpoint GREEN in the 596-check suite and all release gates: synchronous native UI dismissal, invalidated reuse and native teardown; button completion follows Unload. Records/notices are immediate, including failed optional storage, with no extra next-launch activity. Internal unload/termination never starts a click. CLOSED stays Info/Unchanged with empty references and staging preserved. Human acceptance remains open. |
| RECEIVING_PAGE_RECEIPTS / RECEIVING_PAGE_RETURNS / RECEIVING_PAGE_PURCHASING | `mTabs_Change` -> `ApplyReceivingTab`; RECEIVING_NAVIGATION | Catalog-6 packaged GREEN (771-check suite); captions Receiving / Returns / Purchasing. Optional collection defaults off. REQUESTED then UI-only SELECTED; native input versus programmatic initialization must be proved. Purchasing stays the approved non-operational stub. |
| RECEIVING_SELECT_ITEM / DISPOSITION_SELECT_ITEM | `mLstReceiveItems_Click` -> `LoadSelectedReceiveItemDetails`; RECEIVING_NAVIGATION | Catalog-6 packaged GREEN (771-check suite); captions Receive Item Results / Return Item Results. Default off; automatic location/condition fills are not separate user actions. |
| RECEIVING_SELECT_AGGREGATE / DISPOSITION_SELECT_AGGREGATE | `mLstAggregate_Click` -> selected-reference detail; RECEIVING_NAVIGATION | Catalog-6 packaged GREEN (771-check suite); captions Aggregate Received / Aggregate Returns. Default off; no reference text or inventory values in activity. |
| RECEIVING_SELECT_HISTORY / DISPOSITION_SELECT_HISTORY; RECEIVING_SELECT_STAGED / DISPOSITION_SELECT_STAGED | `mLstInventory_Click` / `mLstStaged_Click` -> `NavigationSelection`; RECEIVING_NAVIGATION | Catalog-6 packaged GREEN (771-check suite); captions Receiving Entries History / Return Entries History and Received Tally / Return Tally. Default off; require a deliberate selection boundary. Existing list rendering is not an observation. |
| RECEIVING_SELECT_CONDITION / DISPOSITION_SELECT_KIND | `mCboCondition_Click` on Receiving / `mCboDisposition_Click` on Returns -> `NavigationSelection`; RECEIVING_NAVIGATION | Catalog-6 packaged GREEN (771-check suite); captions Condition * / Disposition *. Default off; record usage only, never selected values or automatic/programmatic changes. Locked Returns condition/location/lot fields do not expose an independent editing action. |
| Text entry/search, Receipt ID, read-only reference detail/status, labels/headers, scroll/resize/minimize/maximize | Current text Change handlers filter projections; remaining fields are input/display surfaces | Deliberately excluded from warehouse activity as keystroke/input/display/window mechanics. Do not log text changes, focus changes, entered values or automatic repaint/layout. |
| ReceivedTally `btnConfirmWrites` -> `modTS_Received.ConfirmWrites` | Catalog7 candidate registers `RECEIVING_WORKSHEET_CONFIRM` through the Receiving activity adapter and existing posting owner; programmatic compatibility calls remain unattributed | Native115/115 and calibration8/8 retained. First candidate: worksheet RED175PASS/35FAIL ->210/210GREEN, full activity845/845, build/compile/cold-start PASS (2026-09-12). Native empty rejection and exact multi-event Applied/Pending/UnknownSubmission, optional store failure, older-policy notice, unknown columns and unrelated-workbook checks pass. Ordinary support sheets remain VeryHidden. Native context/denial guards pass215/215 on the rebuilt set; human acceptance remains pending. Combined launcher failures and the separate rebuild's3/3 are scoped above; rebuilt package gates pass as scoped above, while native stability and human acceptance remain open. See [worksheet evidence](../../../invSys_fork/tests/integration/plan022_slice4be_receiving_worksheet_activity_results.md). |

**Open/Close packaged RED, 2026-09-07:** The actual generated Ribbon callback
and Close/QueryClose handler tests produce **531 PASS / 47 FAIL** across 578
checks, preserving all prior 491 GREEN checks with no harness exception.
Missing observations, old-session form reuse and absent optional-tracking notices
are the intended failures. Dismissal, staged identities/unknown values, authority
bytes, unrelated workbooks, older-policy compatibility and same-name workbook
reopening pass. Three lifecycle captures are inspected; native close interaction
and human acceptance remain separate. Static metrics and 28 existing size limits
hold. The subsequent catalog-5 candidate passes **578/578**, five compiles and
cold start. An independently rebuilt candidate retains module limits after
internal helper extraction; source regressions pass. Expanded native-window
close exposes **592 PASS / 4 FAIL** after correcting a fixture window-lookup guard.
All 578 prior checks remain GREEN; actual native dismissal is the missing behavior.
The first correction completes its pending observation at termination. All five
projects compile, but the narrow run stops
at **131 PASS / 1 harness exception** after native-window destruction, with a
VBE7 access violation. Unchanged catalog 4 completes without crashing (129/55).
Diagnostic suppression of termination publication still crashes (125/7); keeping
the launcher reference avoids the crash but delays records/notices (176/8).
The next correction commits synchronous UI dismissal before its observation and
allows native teardown, with reuse invalidated and no immediate cache release.
The resulting candidate passes five builds/compiles, cold start and **596/596
GREEN**, preserving all 491/578 prior checks, with both native closures and
immediate records/notices passing. Three operator captures are inspected; all
28 module limits and maintenance metrics hold. Packaged 86/86, live-role 48/48,
full chain 30/30, Viewer, layout and three launchers pass. Reusable Production
stops with an RPC harness failure/ntdll fault during edit/export; unchanged
catalog 4 passes 2/2, while a candidate retry fails at a different stage. A
separate observer test exposes automatic confirmation acceptance (6/1); its
native modal-only correction passes 7/7 and public launchers 3/3. Full candidate
Production and clean restart then pass 2/2 with unchanged XLAMs/assertions and no
new Excel crash. All package hashes remain unchanged and Excel is closed. The
native crash's cause is unproven; failed runs remain recorded. This completes the
technical Open/Close checkpoint, not comprehensive 4be coverage or user acceptance.
See the code repository's
`tests/integration/plan022_slice4be_receiving_lifecycle_results.md`.

This map is a discovery record under the normative contract, not evidence that
the remaining controls are implemented or that every other Operations/Admin
surface has been mapped. The retained catalog-4 candidate registers eight controls:
the original two configuration actions, four Receiving Add/Confirm actions and
the shared Refresh/Clear controls. Catalog 5 adds Open/Close for ten controls.
The initial catalog-4 candidate passed 439/439 focused
checks. Additional packaged tests exposed incorrect cached/stale source outcomes
before changing the owner/bridge to report explicit REFRESHED/STALE/FAILED state.
Both controls have empty business source references, fixed local-scope messages,
visible optional tracking failure
and no collection from direct/internal calls. Earlier catalog policies cannot
implicitly enable them. The new test cases cover both Receiving and Returns.
Expanded packaged RED is **365 PASS / 74 FAIL**, retaining all previous 262
GREEN checks with no harness exception. Current-table header checks, partial
Clear effects, local-only authority bytes and direct/internal negative attribution
pass. Initial implementation resolves the missing observations, stale guards,
closed-workbook feedback and False-result success message. A True-but-stale
result produced a further **463 PASS / 28 FAIL** behavioral RED. The corrected
candidate is **491/491 GREEN**, with all previous checks retained. All 22 current
Refresh/Clear/freshness form captures were inspected. Build/compile/cold start,
packaged 86/86, live-role 48/48, full chain/restart 30/30, Viewer, layout and three
launchers pass. Dedicated reusable Production is 2/2 GREEN, including clean
restart and the complete reusable/Chai cases. All five candidate hashes remain
unchanged, and no Excel process remains. Three Production layout captures were
also inspected; these automated captures do not constitute human acceptance.
The packaged harness now provisions isolated Config and verifies runtime roots
and complete owned-workbook cleanup. Comprehensive D18 coverage and human
acceptance remain open. See
[Refresh/Clear evidence](../../../invSys_fork/tests/integration/plan022_slice4be_receiving_local_results.md).

**Catalog-3 outcome definitions (D18; candidate GREEN):** Add Selected
and Add Disposition use RECEIVE_ADD_ and DISPOSITION_ADD_. REQUESTED is
Info/Unknown; STAGED is Info/Changed for confirmed workbook-local staging only,
with no source submission references. Form pre-validation is
REJECTED/Warning/Unchanged. A failed owning service call/exception remains
FAILED/Error/Unknown; raw report text cannot manufacture a denial or rollback.
Confirm Dispositions uses DISPOSITION_CONFIRM_ with the existing confirmation
outcomes, all exact submitted Inventory references and Unknown Domain effect.
Versions 1/2 remain readable; older policies do not implicitly enable these new
controls. Actual-handler RED is 206 PASS / 15 FAIL, retaining the earlier 190
checks. Independent receipt/RETURN/DUMP application, exact identities, captured
workbook, extra columns and no activity from direct staging already pass.
Expanded actual invalid-quantity and protected-sheet cases are **210 PASS /
35 FAIL**, with the original business errors and staged row values preserved;
first GREEN is **245/245**, expanded to **262/262** with catalog-2 policy
compatibility, actual catalog-3 reads, stale Add and unavailable tracking tests.
Eleven new actual form captures were inspected. Five compiles, static maintenance,
81/81 packaged smoke, 48/48 live-role, 30/30 full-chain/restart, Viewer, Production
layout/window states and three packaged launchers pass. Following native
Excel/RPC interruptions in candidate and pre-change builds, cooperative dialog
observer shutdown passes two independent full reusable Production/clean-restart
runs, each 2/2, and the three launchers again. Both runs close Excel normally,
preserve package hashes and record no native crash event. All checkpoint gates
pass. See the linked staging/disposition evidence for retained failures and the
limits of the harness hypothesis. This is not Release 1 or human acceptance.

Headless Core owns the activity/library boundaries and versioned policy/profile
commands; Admin and Operations own their respective UI. Existing D5 scalar/UOM
behavior remains protected. Optional tracking failure never repeats or blocks a
business action; loss of context/policy/restart leaves an incomplete sequence.
Current policy applies to saved-guide rendering as well as Events. Guide
export/import preserves provenance, excludes secrets and never imports inventory.

Required evidence: focused packaged public-handler RED/GREEN for coverage,
policy/profile and user preference, recording/conclusions, How-To/Diagnostic/
Compare both, save/search/version/export/import and read non-mutation; all
current GREEN regressions plus five-package compile, layout/static/live-role/
full-chain/restart; visible comparison on the same Operations and Admin tasks,
including incomplete evidence. Fresh user acceptance remains open.

The curated descriptions below describe the retained authoring portion of D18;
the approved shared contract above also includes recorded diagnostic evidence.
They do not restrict ordinary authorized users from recording their own actions.

### Shipping/Boxing shared activity: source discovery; implementation pending

Shipping/Boxing D18 observation coverage is still pending. The
[current source map](../../../invSys_fork/tests/integration/plan022_slice4be_shipping_coverage.md)
records actual form-handler/owner routes, separate SHIP_POST and ADMIN_MAINT
permissions, navigation/exclusions and unresolved native/worksheet reachability.
It registers no new ControlIds and claims no packaged activity acceptance.
The first packaged test now targets the actual Shipping Add/Update/Remove/Hold/
Return/Stage/Sent handlers using a generated, authorized fixture and captured
launcher form. Missing shared activity is the expected RED; independent staging,
exact-key and workbook guards must pass first. Exact source/outcome definitions
and Domain evidence remain required before implementation, as recorded in Plan022.
The self-contained run now records105PASS/32FAIL, expanded to125PASS/40FAIL with
all failures confined to missing activity. Independent exact-key shipment
application and ten-made/eight-left reconciliation, staging/binding, unknown
Update/Stage values and source-read non-mutation pass. This is D13 RED, not
implementation or acceptance; negative/pending cases and precise catalog/owner
outcomes remain next. See [Shipping activity evidence](../../../invSys_fork/tests/integration/plan022_slice4be_shipping_activity_results.md).

The negative extension records 137 PASS / 47 FAIL while retaining all prior checks
and GREEN results. Actual Add rejects zero quantity without changing staging or
canonical history, but its rejection activity is absent. After verified sign-out
and same-user sign-in, the existing form still changes local staging; this is
RED against D18's captured-session rule. No new canonical application is observed.
Owner/submission boundary checks and the remaining context/pending/failure matrix
must protect the eventual repair. No runtime, catalog-version or architectural
contract change is claimed by this test checkpoint.

Strengthened RED is 139 PASS / 49 FAIL: 46 missing-activity assertions and three
stale-session guards. Normal actions calibrate unsaved boundary counters;
the stale Add reaches both the staging owner and submission boundary. Invalid
quantity stops before submission. All earlier checks and GREEN results survive.
No canonical application is observed in the stale case, but submission acceptance
or absence of pending work is not established. The repair must reject the stale
form before owner entry under the existing D18 rule.

D18 now explicitly constrains all seven Shipping mutation controls to reject an
invalid captured session before owner entry, including after a UI yield, with
**Session or warehouse changed. Reopen Shipping before continuing.** A lost
workbook shows **The captured Shipping operator workbook is no longer available.
Reopen Shipping.** Rejection stops automatic sync.
Explicit authorized relaunch replaces the stale form on its eligible captured
workbook and preserves active/held staging and unknown columns; repeated valid
launch still reuses the same form. Ordinary Close remains unchanged. This inherits
approved D18; implementation and packaged GREEN remain pending. The dedicated
matrix uses stopped-owner probes alongside the preserved real-owner sequence.

The isolated candidate now passes all46 previously failing context/relaunch
assertions:292 PASS / 46 FAIL overall, retaining all prior GREEN checks. The
remaining46 failures concern missing activity; the suite remains failing overall.
All seven mutation controls reject the tested signed-out, reauthenticated and
changed-target contexts; explicit launch replaces the stale form while preserving
workbook staging and subsequent valid reuse. Five-package build/compile/cold-start,
smoke86/86, live-role48/48, full-chain30/30, Viewer, public launchers3/3, Shipping
layout1/1 and full reusable Production/restart2/2 pass. The visible rerun retains
292/46 and shows the session notice legibly. Main Shipping key-editor/button and
adjacent-header crowding needs baseline comparison; no layout code changed here.
An Excel c0000005/combase.dll fault during the passing full-chain window remains
unresolved. Broader context/activity coverage and human acceptance remain open;
see [context evidence](../../../invSys_fork/tests/integration/plan022_slice4be_shipping_context_results.md).

Shipping's registered automatic-sync callback must independently validate the
captured session/workbook before sync or overlay maintenance and stop rescheduling
with the same context notice when stale. Healthy pending scheduling remains;
internal dispatch is not a user-control event. This inherits D18, adding no control
or permission. Unchanged-package interruption tests record319 PASS /49 FAIL:
all18 real pending-yield checks pass, while signed-out timer owner rejection,
rescheduling rejection and its notice fail. The other46 failures remain missing
activity. This RED precedes the repair result below; see the context evidence above.

The timer candidate now passes all30 interruption/timer checks:322 PASS /46
missing-activity FAIL overall, retaining every prior GREEN. Build/compile/cold-start
and static gates pass; candidate release results follow. An initial native Excel
c0000028/ntdll.dll failure is retained separately from the successful retry.
The new capture shows the same legible notice and existing key-editor/header
crowding as the preceding guard candidate. This is focused timer acceptance;
comprehensive activity, native stability and human layout acceptance remain open.

Candidate smoke passes86/86. Live-role validation fails at Production Complete
Run after39 passing checks on both the timer candidate and the preceding pinned
guard candidate, with the same native c0000028/ntdll.dll fault. Live-role acceptance
remains open; the passing Shipping timer checks do not clear this gate.

Independent candidate gates pass full-chain30/30, Viewer, launchers3/3 and Shipping
layout1/1; a combase.dll/c0000005 fault during the passing chain remains open.
Reusable Production first fails fixture sign-in; its fresh full-settings retry
signs in but fails with RPC/native c0000028 at the batch-scale contract. No current
reusable Production/restart acceptance is claimed. A fixed-phase Complete Run
diagnostic stops between quiet-UI entry/typed completion and output restoration;
the source cause is unresolved. All tests are terminal; Excel is closed and40
package/eight source pins match. No accepted deployment/NAS or user files changed.

The unchanged-source rebuilt timer set now passes ordinary live-role48/48, full
reusable Production/restart2/2, Shipping322/46 with no lost GREEN, smoke86/86,
ordered full-chain30/30, Viewer and Shipping layout1/1. All five build/compile/
cold-start gates and170 exported component comparisons pass. Combined launchers
still fail at Production batch scale after sign-in (1 PASS /1 native harness
failure); an additional native fault occurs during the passing full chain.
These results advance this isolated candidate's evidence without resolving native
stability, combined launcher acceptance, existing header/key-editor crowding or
human UAT. See [native validation evidence](../../../invSys_fork/tests/integration/plan022_slice4be_native_validation_results.md).
No runtime control/caption, permission or architecture changes in this comparison.

Supplemental4be.1 workbook-close coverage now tests the actual captured-workbook
close event and registered late timer, with normal Excel events and an unrelated
active workbook. It protects UI/callback release, no redirected submission or
fabricated click, and saved staging/key/unknown-value preservation. This is test
coverage under existing D18, with no new control, caption, permission or lifecycle
contract. After correcting the shared fixture's disabled-event setup, all11 close
checks pass:333 PASS /46 missing-activity FAIL overall, retaining all368 previous
checks and322 GREENs without duplicates or other failures. Native67/1 and an
Excel-open refusal before Shipping remain separate harness failures. The normal
close needs no runtime repair. Excel is closed;45 package/eight current source
pins match. This does not substitute for capability-loss, uncertain submission,
a separately retained stale-form test or full4be.1-4be.6/human acceptance.

Shipping capability-loss testing now covers Add, Update Row, Remove, Send Hold,
Return, To Shipments and Shipments Sent under existing SHIP_POST eligibility.
It verifies actual Core denial with the same signed-in session, calibrated handler
boundaries, and a real Send Hold action's local effect. Results are pending;
this is D18/D13 test-first coverage, with no new control, permission or runtime
behavior. All379 prior checks and333 GREENs remain required.

Under D18's Shipping mutation permission constraint, these seven handlers must
verify current SHIP_POST through Core before entering local/submission mutation
owners, rechecking after yields and between separate row mutations. Keep captured
context validation around the permission check. Failed verification stops the
new mutation and cancels pending sync with the fixed notice **Shipping permission
could not be verified. Review Shipping access before continuing.** The wording
does not infer a specific credential/configuration cause or rollback. Core's
permission/security ownership and service guards remain; the automatic timer's
existing context checks, normal Close and launcher reuse/recovery do not change.
This consistent D18 constraint adds no permission or catalog version. Runtime
implementation now has focused GREEN after normative clarification0cc61c9:
RED374/61 -> GREEN389/46 across the same435 checks. All15 new permission failures
are fixed, including the real denied Send Hold movement; all prior GREENs remain.
The46 remaining failures are missing Shipping activity. Five-package build/compile/
cold-start and smoke86/86 pass; the captured permission notice is legible. Existing
key-editor/header crowding and human acceptance remain open. Candidate remaining
gates and exact scope are tracked in [capability evidence](../../../invSys_fork/tests/integration/plan022_slice4be_shipping_capability_results.md).

Candidate full-chain30/30, Viewer, launchers3/3, full Production/restart2/2 and
Shipping layout1/1 pass. Live-role initially fails14/1 at Receiving confirmation;
a fresh ordinary run passes48/48. The original exception and a separate native
combase.dll/c0000005 fault during the passing chain remain unresolved. All50
package/eight current source pins match, static/source checks pass and Excel is
closed. These gates do not claim native stability, human layout acceptance or
complete Shipping activity/Settings/Viewer/Action Path coverage.

Supplemental access tests now exercise permission revocation at Add/To Shipments/
Shipments Sent's existing UI yield and unavailable Auth/Config for all seven
mutation handlers. They retain all435 checks/389 GREENs and protect the exact fixed
access notice, no owner dispatch, no silent authority recreation, and file/staging
preservation. This is evidence work under existing D18/D5; results are pending,
with no new control, runtime behavior or architectural contract.

The first missing-Auth probe rejects Shipping mutation but recreates the Auth
file. The blanket no-recreation expectation is not yet an approved Auth contract:
D5 governs Config reads, while the normative Phase 6 auto-bootstrap entry includes
Auth. Architecture v4.11's **pending D8-A** proposal would separate ordinary Auth
reads from explicit authorized provisioning. It is awaiting user approval and
does not change controls, permissions, wording or runtime acceptance. The test
helper preserves unexpected generated-fixture files and restores the originals;
its earlier incomplete run remains evidence, not full matrix acceptance.

The corrected unchanged-package matrix completes505 PASS/53 FAIL across558 checks,
retaining all435 prior identities/389 GREENs. All123 additions run:116 pass; the
seven missing-Auth creation findings await the explicit D8-A decision. Each such
action rejects mutation, all actual-yield revocations and missing-Config cases
pass, and the46 missing-activity failures remain. See
[access-interruption evidence](../../../invSys_fork/tests/integration/plan022_slice4be_shipping_access_results.md).
No control, visible wording, runtime contract or broad acceptance status changed.

Shipping submission discovery now follows the preserved558-check matrix through
the real Add handler in another generated fixture. Four unsaved acknowledgment/
fallback faults observe actual owner results and exact IDs, distinguishing queue
acceptance from Domain application. The applied-log-only reference expectation
needs calibration against pending submissions before activity implementation.
No new control, outcome contract or runtime behavior is introduced by these tests;
D8-A approval and full Shipping activity acceptance remain pending.

[Submission evidence](../../../invSys_fork/tests/integration/plan022_slice4be_shipping_submission_results.md)
now records initial605-check discovery and a separately scoped136/136 focused
result, including66 owner/persistence/path checks. Pending IDs survive lost or
exceptional acknowledgment; owner failure can follow actual server acceptance.
Two revised full runs stop early with native Excel faults, so the focused result
does not prove full-matrix GREEN. Activity reference expectations must include
pending owner submissions before observation implementation. All packages/source
pins remain unchanged; no control or outcome definition is newly registered.

The normal Shipping activity test now uses exact source IDs
acknowledged by the actual handler's submission owner, including pending work.
Domain-log catch-up remains separate and cannot attribute earlier submissions to
the current control. Existing assertion identities remain; no control or runtime
contract changes. An early native failure is localized by call arity/order to
Admin fixture generation, before the Shipping launcher. The harness now measures
its bootstrap settings and verifies explicit fixture roots before generation;
the resulting complete route finishes650 checks:597 PASS/53 FAIL. All605 preceding
checks and552 GREENs remain,45 new checks pass, and all66 submission checks pass
within the full route. Send submits one source and applies four including three
earlier actions; pending Add/Remove sources remain attributed to their own clicks.
All bootstrap-root flags are True before/after instrumentation and before generation,
so this evidence does not support root reset or establish a native repair. The46
missing-activity checks and seven pending D8-A findings remain. Runtime22e14b6,
all50 package/eight source pins and the existing control definitions are unchanged.
See the [owner-reference evidence](../../../invSys_fork/tests/integration/plan022_slice4be_shipping_owner_reference_results.md).

### Shipping activity catalog 8: Core definitions implemented; handlers pending

Architecture v4.11 D18 defines the following Command observations on
Operations > Shipping, OwnerId SHIPPING_WORKFLOW and existing SHIP_POST eligibility.
EventCode prefixes are the exact ControlId followed by an underscore. Catalogs 1-7
and their saved policies retain their definitions; an older policy does not enable
these new controls. This table defines the handler target; registration alone is
not packaged handler acceptance.

| ControlId | Caption | Handler | Successful owner outcomes |
|---|---|---|---|
| SHIPPING_ADD | Add | mBtnAdd_Click | STAGED or PENDING |
| SHIPPING_UPDATE | Update Row | mBtnUpdate_Click | STAGED or PENDING |
| SHIPPING_REMOVE | Remove | mBtnRemove_Click | STAGED or PENDING |
| SHIPPING_HOLD | Send Hold | mBtnHold_Click | STAGED |
| SHIPPING_RETURN | Return | mBtnReturn_Click | STAGED |
| SHIPPING_STAGE | To Shipments | mBtnStage_Click | STAGED or PENDING |
| SHIPPING_SEND | Shipments Sent | mBtnSend_Click | PENDING or CONFIRMED |

REQUESTED/Info/Unknown begins each eligible real handler. REJECTED/Warning/Unchanged
and DENIED/Blocked/Unchanged require no preceding mutation/submission. STAGED is
Info/Changed for local staging only, with empty references and no restart-durability
claim. PENDING is Notice/Unknown with accepted source references; Send CONFIRMED
is Info/Unknown for its completed processing/refresh path, still requiring separate
published evidence of source application. FAILED/Error/Unknown retains every known
Submitted/Unknown source after partial or uncertain work. Hold/Return never have
source references. No raw status/error text or entered values enter observations.
The normative clarification governs exact eligibility and owner-fact constraints.

The packaged test retains all 650 previous checks and adds supplemental catalog/
reference checks. Definitions, owner plumbing, actual handler activity and full
release/visible acceptance must be reported separately. D8-A remains pending.

Core registration/reference validation now passes 213/213 supplemental packaged
checks, following 89 meaningful failures among 204 RED checks. Nine added checks
prove a catalog-7 policy remains valid, excludes every new control and preserves
Config bytes. All five builds/compiles, Operations cold start and 86/86 package smoke
pass. The full Shipping route stops in Admin fixture generation before handlers;
live-role validation stops 39/1 during Production completion. Native failures and
full candidate acceptance stay open. Full-chain stops4/1; Viewer fails fixture
sign-in, and combined launchers stop1/1 after Receiving. Separate full reusable
Production/restart passes2/2 and Shipping layout1/1. Static schemas/previous limits,
55 package pins and nine current source pins pass; Excel is closed. No new handler
activity, comprehensive Events UI, human comparison or full-release acceptance is
claimed. See the [catalog evidence](../../../invSys_fork/tests/integration/plan022_slice4be_shipping_catalog_results.md).

Validation recovery on the unchanged catalog candidate completes the traced
Shipping route at810 PASS/53 FAIL, preserving all650 preceding checks/ GREENs and
213 catalog checks. The early-probe-order experiment failed281/1 and was reverted;
fixed-phase tracing supplies functional evidence, not a native repair. Both normal
Viewer runs pass; deliberate credential rejection stops before entry with sanitized
AUTH_STATUS_4. Its subsequent c0000409 Excel fault remains recorded, so clean native
shutdown is unproven. Earlier sign-in/native causes remain unresolved. All55 package
pins and nine source pins match; Excel is closed. No runtime control, wording,
permission, identity or architecture changes result from these test corrections.
See [validation recovery evidence](../../../invSys_fork/tests/integration/plan022_slice4be_validation_recovery_results.md).

The protecting test adds27 exact identity/REQUESTED/owner-outcome assertions
through the same eight normal actions and invalid-quantity handler. After a
retained bootstrap failure, the complete Shipping-first diagnostic finishes890
checks:810 PASS/80 FAIL. All863 prior identities/GREENs remain; the27 additions are
meaningful missing-activity RED. No Excel fault is observed in that run window;
55 package/nine source pins and static checks pass. Existing D18 outcomes govern;
runtime handler observation and full release acceptance remain pending. See
[exact outcome evidence](../../../invSys_fork/tests/integration/plan022_slice4be_shipping_exact_outcomes_results.md).

The first implemented Shipping activity candidate builds/compiles and executes890
checks at873/17; all73 missing normal activity assertions pass. Ten previous checks
need the explicit D18 reconciliation: retain the REQUESTED record proven to exist
before later sign-out, and preserve the exact primary access message while allowing
the separately required fixed tracking-unavailable notice. No post-loss record or
new-context attribution is permitted. Expanded timing/notice/fallback/store-failure
tests and remaining release gates are pending; seven D8-A findings remain unapproved.

Checkpoint2026-09-13: the expanded prior-package route completes953 checks at
828/125, preserving all890 preceding identities. Failures are117 missing activity,
seven pending D8-A findings and one independently proven/corrected hash-format
assertion. Candidate setup still fails during Admin Seed; no expanded GREEN is
claimed. Five builds/compiles, smoke86/86, Viewer and combined launchers3/3 pass.
Separate live-role39/1 fails natively. Full chain reports30/30 (ordered child48/48)
but has an Excel fault in its window, and its runner does not validate the child
exit code; those assertions do not yet establish accepted full-chain completion.
The actual child-decision test now records2 PASS/2 FAIL before correction and
4 PASS/0 FAIL afterward. The runner checks child completion explicitly; the
corrected packaged rerun completes31/31 with every prior check retained, but a
repeat Excel native fault keeps native-clean chain acceptance open. Independent reusable
Production/restart2/2 and Shipping layout1/1 pass.

The seven controls retain their existing D18 captions/outcomes and independent
captured-context/permission checks. An allocated-only submission identity must not
appear in activity; Core can allocate before writing, so actual dual-route
pre-write failure needs a protecting test before that owner-fact refinement.
Partial/mixed results, policy variations, remaining coverage, visible comparison
and human acceptance remain open. See [owner activity evidence](../../../invSys_fork/tests/integration/plan022_slice4be_shipping_owner_activity_results.md).

The real Add pre-write-refusal test completes402 checks at401 PASS/1 FAIL:
Core allocates the ID but both routes refuse before their calibrated writers,
with authority/submission bytes unchanged. FAILED currently contains the unwanted
reference. D18 now details the primitive writeAttemptedOut evidence used to
exclude allocated-only identities while preserving legitimate Submitted/Unknown
references, unchanged owner behavior and all existing control wording. This is
the protecting RED for the correction; implementation GREEN remains pending.
The corrected candidate (committed/pushed code807c7e1) passes402/402 focused checks and completes the full
Shipping route at967 PASS/7 FAIL across974 checks; only pending D8-A findings fail.
All preceding890/953-check identities and GREENs remain, with no duplicates or
observed Excel fault in the focused/full Shipping windows. Five builds/explicit
compiles, smoke86/86, Viewer, independent Production/restart2/2 and Shipping
layout1/1 pass. Separate live-role39/1 and combined-launcher1/1 native failures
remain open. After source-harness dependency repair, Create Warehouse passes15/15;
full-chain stops at4 PASS/1 Harness.Exception with RPC0x800706BE before ordered
live-role completion, with an Excel fault in that window. Receiving stops591/30
across621 checks (29 outdated catalog assertions, one keyboard-input harness
failure);225 prior identities remain unexecuted. Test allowlists now include8,
but focused navigation still stops106/1 at the same first keyboard action.
No Excel fault is observed in either Receiving window. Full845 preservation and
keyboard-target calibration remain open. Final65 package/16 source pins match
with Excel closed. See
[pre-write identity evidence](../../../invSys_fork/tests/integration/plan022_slice4be_shipping_prewrite_refusal_results.md).

Receiving native-input follow-up (committed/pushed codea300cc3): focused266/266
now passes with real keyboard
and mouse handlers, catalog8 reads, policy/stale-context cases and the surviving
closed-workbook form. Nine calibration checks protect wrong-window refusal and
the exact closed workbook/form identities. Runtime forms and package files are
unchanged. Full Receiving854/854 retains every prior845 check and GREEN, with no
duplicates. The fresh form capture was inspected;65 package/16 source pins match
with Excel closed. No Excel fault is observed in these calibration/full windows.
Separate native failures, D8-A, Release1 and comprehensive Action Path acceptance
remain open. See
[native-target evidence](../../../invSys_fork/tests/integration/plan022_slice4be_receiving_native_target_results.md).

### Curated Action Path storage: NAS-only contract locked; implementation pending

Action Paths will be stored only under the selected warehouse NAS runtime root:
`<WarehouseRuntimeRoot>\Training\ActionPaths\<WarehouseId>`. This is a
non-authoritative training library, separate from inventory, events, designs,
configuration/auth, inboxes, and outboxes. No SharePoint dependency is
approved for the current Action Path implementation.

### Curated Action Path: approved; implementation pending

Architecture D18 adds an **Action Paths** tab to Viewer. Its authoring controls are
selected-Events summary, path name/tags/instructions, **Save**, path search and
results, version/compatibility warning, **Export**, and capability-gated
**Import**. The tab is a non-authoritative training library: it does not run
macros, write selected event records, or import inventory. `ACTION_PATH_MAINT`
is required for save/import/export; signed-in Viewer users may search/read
published paths.

### Admin Viewer-event projection and data lifecycle: approved; implementation pending

Admin Settings will expose `AdminViewerEventLoggingEnabled` with wording that
it controls only eligible non-inventory Admin activity in Viewer, never audit
or authority records. A separate `ADMIN_MAINT` Data Lifecycle surface will
inspect size/age/count and create hashed archives of explicitly
non-authoritative collected data. Automatic/deletion retention controls are not
approved for Release 1.

### Automatic update and rollback: tooling and physical UAT passed

Architecture D16 defines a five-package immutable release feed under the
configured SharePoint Addins root, with an optional same-layout NAS mirror.
The implemented publisher creates a hash-verified immutable release and only
then advances `current-release.json`; the implemented station updater runs only
with Excel closed, copies into a side-by-side local cache, and repoints only
the Operations/Admin leaf registration. It automatically defers on an open
Excel process and restores the prior registration/pointer if registration
fails. Manual rollback requires a local Windows administrator, an explicit
non-sensitive reason code, a retained hash-verified release, and closed Excel.
It never rolls back inventory, designs, configuration/auth, snapshots, or
operator workbooks. The task installer defaults to preview and requires
`-Apply` to copy/verify the local station-maintenance toolset and register the
logon/15-minute updater; the task never depends on a Git checkout. No new form
or Ribbon control is introduced by this contract; physical
SharePoint/NAS/station UAT passed on 2026-09-03: immutable NAS-feed publication,
hash-verified cache/leaf registration, elevated task installation, successful
on-demand task run, and clean Excel startup all completed without a Git
checkout or a warehouse-runtime-root deployment path.

**Slice 4bj NAS station-setup contract -- implemented; visible clean-user
accepted:**
the publisher-controlled NAS deployment share will expose a stable
**StationSetup** script that a permitted Windows user can run without browsing
GitHub or selecting individual XLAMs. It retrieves the current immutable
five-package release, validates the manifest/hashes, caches it locally, and
registers the Operations/Admin leaves only while Excel is closed. It does not
create a warehouse, change the selected warehouse, write runtime authority, or
sign in an invSys user. The usual **Server Sign In**, target selection, and
**invSys Sign In** controls remain the first in-app sequence. The existing
Admin **Create New Warehouse** control remains capability-gated by
`ADMIN_MAINT`; Windows/NAS path permission is an additional required boundary,
not a substitute for invSys authorization.

For ordinary Windows use, the same NAS feed root exposes
`Install-invSys-Station.cmd`. The wrapper launches the StationSetup PowerShell
bootstrap with process-scoped execution-policy bypass so a network-share
script is not rejected before verification; it contains no credentials and
does not alter the server, selected target, or capability controls.
Focused station-setup D13 is GREEN at 9/9 (including a temporary NAS
feed-to-local-cache/leaf-registration run), D16 regression is 18/18 GREEN,
and the ordinary NAS command launcher physically applied
`R1-20260904-977d2a2` to this station. On 2026-09-04 a second user successfully
logged into `jwj-nas-1` and installed the command launcher; target selection
and invSys authentication remain separate required steps.

**Slice 4bl Explorer-compatible remembered-root revalidation -- implemented
and visibly accepted:** **Server Sign In** must not report a remembered NAS root
unreachable solely because the WNet reconnect API fails when File Explorer has
already established access to that same UNC folder. Core first performs direct
folder validation under the current Windows session, then retains the existing
credential/reconnect failure path if that validation fails. No visible role,
target, or NAS-permission control changes. User-entered roots with accidental
extra leading backslashes normalize to standard UNC form; protocol-prefixed
text remains invalid. The public **Scan Roots** button must discover visible
Windows SMB server/share candidates before consulting the Root textbox, without
opening a root or listing runtimes. The user selects a root, enters NAS
credentials, presses **Connect**, and then receives only validated warehouse
runtimes. A typed root is fallback only when no candidate is discoverable.
Focused D13 is GREEN at 8/8; five-package compilation and Ribbon generation
are GREEN. On 2026-09-04, visible operator UAT passed NAS sign-in followed by
the separate invSys sign-in.

**Slice 4bk account-onboarding packet -- implemented; visible message review
pending:** the existing `frmCreateDeleteUser.btnCopyPin` control is visibly
captioned **Copy Account & Setup**. It copies, but does not send, the selected
user's account details and the configured NAS StationSetup command plus the
network precondition and binding sign-in sequence. It never copies NAS
credentials or creates a Windows/NAS identity. Focused form-action D13 is
GREEN at 7/7; D16 remains 18/18 GREEN, StationSetup remains 9/9 GREEN, and
Ribbon generation is 48/48 GREEN. The user must still review one copied packet
in the visible Admin form before this control is marked accepted.

### Demo Inventory lifecycle: packaged GREEN; seed/delete visibly accepted

`frmSeedInventory` displayed and its public callback reported one applied
processor event. The operator then refreshed, but the three demo entities were
not visible in that checkpoint. Subsequent read-only inspection found the demo
entities in all three saved role projections, and the packaged test proved the
same three unique `System_Key` values with `Condition=GOOD` through
canonical inventory, snapshot, saved Receiving workbook, and the Receiving
form's actual Refresh handler. That result is insufficient for a complete
Receiving-to-Production-to-Shipping workflow. The Demo Inventory form now
requires a data-set choice: the built-in 24-item Release 1 workflow kit or an
uploaded CSV chosen by the operator. Upload selects the source; Seed applies
it. The built-in kit contains raw ingredients, WIP, finished/shippable goods,
cases/boxes, tins, shipping cartons, dividers, labels, tape, and void fill,
with `System_Key`, `Condition=GOOD`, and catalog metadata. Repeating Seed skips
active item/location/condition groups rather than manufacturing duplicate
keys. Confirmed Delete depletes active `DEMO-` keys through audited adjustment
events without erasing history. The packaged public callback is now GREEN through the event,
canonical inventory, catalog, published snapshot, saved Receiving projection,
and the Receiving form's actual Refresh handler for the complete 24-row kit.
All 24 entities were visible, all keys were unique, every condition was `GOOD`,
and the isolated packaged Receiving -> Production -> Box Maker -> Shipping ->
restart/reconciliation chain passed 30/30. The 2026-08-09 dedicated NAS
checkpoint confirmed that the visible Seed Inventory action added inventory.
The 2026-08-19 checkpoint confirmed both Seed Demo Inventory and Delete Demo
Inventory work against the selected warehouse. The redundant bottom-right
Cancel button is removed. Closing the form without choosing an action is silent
and does not imply that a previously completed seed or delete was cancelled.

### Admin sign-in at the computer station: corrected; visible retest pending

The selected warehouse and station now resolve as `WHT7025AE` /
`X1-PRO-AI`, but the first Admin sign-in attempt found the user's capability
still scoped to the generated `S1` placeholder. The Core form-action boundary
now transitions only that successfully authenticated user's effective active
`S1` capabilities to the exact current-computer station. It preserves dates,
existing target rows, and denies, and cannot manufacture a missing role. The
focused tests are 3/3, the Core session block is 33/33, and the dedicated NAS
package run is 16/16. Visible Admin sign-in with the human credential remains
the next checkpoint.

### Receiving receipt/disposition actions: packaged GREEN; receipt retest pending

The 2026-08-19 visible checkpoint confirmed that `RETURN`, `DUMP`, and
reference concatenation worked and that disposition events appeared in Return
Entries History. The next ordinary Citric Acid receipt failed during **Add
Selected** with Excel error 1004, while a successful Confirm Dispositions
surfaced eighteen native Saving notifications. Ordinary receipt staging now
uses the same complete event-isolated tally/aggregate transaction as
disposition staging, restores the caller's prior Excel event state, and reports
the exact failed stage, error number, source, and description. The real form
confirmation handler now brackets queue, processor, refresh, and local cleanup
inside the shared quiet-UI boundary. Packaged evidence confirms quiet UI was
active during the handler and fully restored afterward; visible receipt and
Saving-notification retests remain required.

### Shipping exact-key Add and active component choices: Add visibly accepted; component retest pending

The 2026-08-20 Shipping checkpoint proved Box Maker could create shippable
boxes, but **Add** on the Shipping tab failed with `invSys table missing TOTAL
INV/SHIPMENTS/ROW columns.` The form already carried the selected immutable
`System_Key`; the local reserve apply step was the remaining legacy `ROW`
consumer. It now dispatches current-schema reservations by exact `System_Key`
and retains the numeric path only for isolated legacy test compatibility.

Box Designer's Component inventory also displayed every durable entity,
including repeated zero-balance entities. The picker now excludes nonpositive
balances and removes only repeated projections of the same `System_Key`.
Distinct positive entities remain separate even when code, item, location, and
description match. Shipping Add, Box Designer save, and Box Maker Make/Unmake
now remain inside the shared quiet-UI boundary; that boundary also hides and
restores Excel's status bar while required persistence runs. Automated
exact-key, form-action, live-role, and maintenance evidence is GREEN. The
2026-08-20 operator checkpoint confirmed Add, Update Row, Remove, Return, To
Shipments, and Shipments Sent all reached their intended actions. The filtered
component list and Saving-notification behavior still need a visible retest
against the new package.

### Shipping post-send inventory projection: visible acceptance passed

The 2026-08-20 shipment of five `12-pack Chai Box v1` packages completed and
canonical inventory correctly changed from 100 to 95 in Inventory Viewer, but
the still-open Shipping form kept displaying NAS Inv 100, Projected Inv 100,
and Locked 0. The action took about 84 seconds, including about 58 seconds in
the server processor, and surfaced twenty native Saving notices.

The transaction was correct; the stale form was a separate projection defect.
The Shipping runtime boundary ran the processor but did not refresh the
captured operator workbook afterward, and the form recalculated from its cached
shippables array. It also requested a second snapshot publication even though
`modProcessor.RunBatch` had already generated the canonical snapshot. Shipping
now reuses that processor snapshot, refreshes the captured operator read model,
reloads `lstShippables`, and only then derives Projected Inv and Locked. The
duplicate publication and one duplicate legacy stage-cleanup call are removed;
the processor's required three durability saves remain.

Focused post-send contracts are 4/4, packaged XLAM is 74/74, live role workflows
are 47/47, and the ordered Release 1 chain is 30/30. In the live public form
action, shipping five units from twenty refreshed the same operator workbook to
fifteen before the form action returned. The 2026-08-20 visible retest then
shipped six packages and confirmed that the still-open Shipping list showed the
correct NAS Inv, Projected Inv, and Locked values. The Viewer agreed with the
deducted balance. Total time improved from about 84 seconds to about 65 seconds;
the report attributed about 49 seconds to processor batch persistence and 836
milliseconds to canonical read-model refresh.

Excel still surfaced native Saving progress notices during required NAS writes:
four during a one-row **Add**, with additional notices during Shipments Sent.
Slice 4u therefore preserves the inbox, reservation-ledger, and processor
durability boundaries, adds one `Persistence summary:` line to the existing
Shipping status/message output, and batches all reservation-ledger row updates
into one workbook save per multi-row action. Native Excel save-progress windows
cannot be reparented into a VBA form; the invSys summary is the authoritative
single action report, while Excel may still display its own progress UI for the
two logical server saves required by a one-row Add.

### Receiving and Production persistence feedback: packaged GREEN; visible retest pending

Slice 4v extends the same feedback contract to the other operator forms.
Successful **Confirm Writes** and **Confirm Dispositions** append one
`Persistence summary:` line to Receiving's existing multiline status box after
the batched inbox write, processor application, read-model refresh, and staging
cleanup. Successful Production **Complete Run** appends one summary to
Production's existing multiline status box after its consume/complete events
and processor work. Both public action paths use the shared quiet-UI boundary.

The shared Receiving/Production run-and-refresh path no longer publishes a
second snapshot after `modProcessor.RunBatch`; the processor remains the sole
snapshot and durability owner. Its required inventory, outbox, and inbox saves
are unchanged. Native Excel save-progress windows cannot be moved into a form,
so any that remain must be counted separately from the one invSys status
summary. Focused persistence feedback is 4/4, packaged XLAM is 74/74, live role
workflows are 47/47, the ordered Release 1 chain is 30/30, and reviewed cleanup
is 13/13.

### Reusable Production Processes and Recipe graphs: packaged workflow GREEN

Architecture v4.11 D15 and Plan 022 Slice 4x deliberately replace the current
single **Recipe Builder** page with **Process Designer** and **Recipe Designer**.
The packaged form now has five top-level pages: Process Designer, Recipe
Designer, Ingredients Assignment, Production Run - List, and experimental
Production Run - Tree. The former four-page Recipe Builder surface is removed.
The List-run now loads released reusable Recipes and executes their Process
graph; the legacy single-builder path is not a silent fallback.

Process Designer owns named Process draft/save/release/obsolete/reuse actions,
requirements, acceptable SKU alternatives, instructions, and one or more output
definitions. Recipe Designer selects exact released Process versions, connects
individual outputs to downstream requirements, controls execution order, and
shows unresolved-input, compatibility, quantity, and circular-dependency
validation. Production Run - List preserves `0.001%` through `1000%` scaling,
allocates exact available inventory `System_Key` entities, creates each Process
output under a distinct new key, consumes routed intermediate outputs by that
same key, and leaves unconnected output balances as finished/co-product
inventory. The existing launcher, captured saved workbook, persistence summary,
quiet-UI boundary, and experimental Tree scope remain unchanged.

The headless Designs Domain boundary is implemented and automated GREEN for
Process/Recipe schema, lifecycle events, immutable versions, graph validation,
released-only lists, exact-version serialized definitions, and released-Recipe
validation. The same read contracts are GREEN through the Core cross-XLAM and
Operations primitive bridges. The reusable Production range is 17/17 GREEN,
packaged five-XLAM validation is 74/74 GREEN, and packaged Ribbon validation is
142/142 GREEN. The final static baseline contains 152 components, 4,987
procedures, 1,033 candidates, 8 literal `Application.Run` targets, 45 unresolved
dynamic calls, and 189 duplicate-body groups; deliberate Slice 4x growth is
bounded by the 13/13 reviewed exception contract.

The packaged public-launcher form-action path is GREEN for Process
save/release/obsolete/reuse, assignment-backed version creation, and Recipe
select/connect/order/save/release/obsolete. The same run proves captured
saved-workbook binding and second-launch reuse. Minimum/default/expanded and
native maximize/restore geometry is GREEN across all five pages. The actual
List-run handlers are GREEN for inclusive scaling, exact-key allocation,
insufficiency/stale rejection, two multi-output batches, routed intermediate
consumption, a 20%-of-10-unit co-product yield basis, retained co-products, and
correlated persistence. Public Viewer
Events exposes **Production Input Consumed** and **Production Output Created**.
Clean-session saved-workbook restart is GREEN through the public launcher and
actual Run List **Load** handler: a second Excel process reopens the same saved
Production workbook and loads the persisted exact released Recipe. Dedicated-
NAS launcher readiness is 16/16 across two clean sessions with no canonical
file changes from launcher use. Visible reusable-workflow and five-page layout
UAT remain open.

### Slice 4y Process worksheet editing: packaged GREEN, visible UAT pending

The 2026-08-23 checkpoint accepted **Upload Data Set** and **Seed Demo
Inventory**. The supplied screenshot is Inventory Viewer and proves that the
uploaded seeded sample is visible there, so Viewer remains accepted and
unchanged.

The same checkpoint rejected manual/GUID Process identities and the unexplained
display word **Basis**. The approved target uses locked, automatically generated
three-character Base-36 Process, Recipe, Requirement, and Output IDs. Raw
**Basis** wording is replaced by **Batch basis quantity** for percentage inputs
and **Yield basis quantity** for percentage outputs. Slice 4y first proved a
single-table round trip at focused source 6/6 and packaged callback/restart 2/2;
its toggle was then deliberately superseded by Slice 4z. The dedicated NAS
launcher gate remains 16/16 GREEN with no canonical file changes. Visible
formulation-table and five-page layout UAT remain pending.

### Slice 4z multi-table import workbench: packaged GREEN; visible UAT pending

The 2026-08-24 checkpoint visibly accepted the first generated Process table
on **invSys Process Editor**. It rejected the single toggle/single-table model,
operator-authored Percent, output Item Code and Design ID, free-text Record Type,
and omission of Ingredient Assignment data. The approved target has separate
create/retrieve actions, multiple simultaneous selected tables, calculated
Percent/basis columns, validation dropdowns, generated output Design identity,
and item-search-backed acceptable managed items. Packaged RED/GREEN is complete;
visible retest remains pending under Plan 022 Slice 4z.

The focused source contract is now 7/7 GREEN and the packaged public-launcher
gate is 2/2 GREEN. The packaged run created three simultaneous Process tables,
retrieved only the selected first table, preserved the other two through a clean
Excel restart, and retrieved those remaining tables one at a time. Formula
evidence is 611.2 lb with 16.4/32.7/1.8/49.1 percentages totaling 100.0%.
Final regression evidence is XLAM 74/74, Ribbon/compile 142/142, live roles
47/47, ordered Release 1 chain 30/30, launcher contracts 24/24, dedicated NAS
16/16, deterministic static baseline 19/19, and reviewed cleanup 13/13. The
initial expanded-page layout RED exposed a Retrieve-button/Description overlap;
the relocated 170-point **Retrieve Selected Process** control is GREEN across
all five pages and native minimize/restore/maximize transitions. Visible
operator workbench UAT remains pending.

### Slice 4aa text-safe IDs, catalog UOMs, and bulk import: packaged GREEN; visible UAT pending

The accepted worksheet Percent formulas remain unchanged. The Process table now
requires text-safe generated Base-36 metadata/row identities, automatic INPUT
Requirement IDs, UOM validation from Settings' **Recipe UOM Catalog**, numbered
acceptable managed-item/SKU pairs on INPUT rows, actual Core picker opening on
cell entry, and Ctrl+click multi-table DRAFT import. This is a deliberate D15
refinement protected through the public Production launcher, worksheet event,
and Process create/retrieve handlers.

The 2026-08-24 focused RED was `1/8`, with seven missing behavior contracts.
Focused source is now `8/8` GREEN and historical Slice 4z source remains `7/7`
GREEN. The packaged Production/restart proof is `2/2` GREEN and records all
eight bulk-import fields true, including actual `PickerOpened`, multi-area
selection, and multi-table DRAFT persistence through the public form handler.
The full packaged, role-workflow, Release 1 chain, NAS, static, reviewed-growth,
and five-page layout regressions are GREEN. Operator-visible UAT remains
required before acceptance is checked complete.

### Slice 4ab Process picker inventory projection: inventory visibility accepted; selection UAT pending

The 2026-08-24 operator checkpoint accepted Process-table creation, multiple
tables, and automatic opening of **Production Item Search**. The opened picker
showed no rows even though seeded managed inventory was visible in Inventory
Viewer. This is a blocker against the existing control contract: every
acceptable-item picker result must come from the current warehouse managed
inventory projection, use exact nonblank `System_Key` identity internally, and
write only the selected managed item/SKU alternative to the Process table. The
picker must not require or expose legacy `ROW`, and selecting an alternative
must not allocate an inventory entity.

The focused source contract is `4/4` GREEN. The packaged public Production
callback and clean-restart proof is `2/2` GREEN and records both
`PickerOpened=True` and `PickerInventoryRows=True` after resolving active exact
Inventory Domain entities and deduplicating them to acceptable SKU alternatives.
Packaged XLAM, Ribbon/compile, live role, ordered Release 1 chain, launcher, NAS,
static, and reviewed-growth regressions are GREEN. On 2026-08-25 the user
visibly confirmed that seeded warehouse inventory now appears; selecting an
item into the expected numbered acceptable managed item/SKU pair remains in the
final workflow acceptance.

### Slice 4ac Process OUTPUT managed-item picker: packaged proof superseded by Slice 4ad RED

The 2026-08-25 operator checkpoint accepted that Production Item Search now
contains current managed inventory and identified the missing equivalent action
for OUTPUT rows. Under the revised D15 contract, entering an OUTPUT **Name**
cell opens that same picker. Commit writes the visible managed item name and a
hidden, system-managed **Output SKU**; no Item Code or `System_Key` is authored
by the operator. Output and Design IDs remain generated, and Production run
completion remains the only point that creates a physical output under a new
`System_Key`.

Focused RED was `1/6`; focused source is now `6/6` GREEN. The packaged public
Production callback plus clean restart is `2/2` GREEN and proves the actual
worksheet selection event and Core picker commit with all five OUTPUT contract
fields true. Packaged XLAM, Ribbon/compile, live role, Release 1 chain,
launcher, dedicated NAS, static, and reviewed-growth gates are GREEN. Visible
confirmation that OUTPUT search, selection, and retrieval behave correctly in
the user's saved Production workbook remains pending.

The subsequent visible checkpoint showed the packaged test targeted OUTPUT
Name while the operator used the same visible **Acceptable Managed Item 1**
column that opens search for INPUT. That OUTPUT path remained unreachable, so
Slice 4ac's automated result is retained as historical evidence but does not
satisfy visible acceptance.

### Slice 4ad Process picker INPUT/OUTPUT reachability: packaged GREEN; visible retest pending

Production Item Search must open when the operator enters **Acceptable Managed
Item 1** for either INPUT or OUTPUT. INPUT commit fills its numbered alternative
pair. OUTPUT commit fills the visible managed-item selector and hidden **Output
SKU**, while preserving a nonblank descriptive Output Name and never retaining
a physical `System_Key`. OUTPUT Name may remain a convenience picker target but
cannot be the only OUTPUT route.

Focused source RED was `5/6`; the corrected packaged public-handler RED was
`0/2` and recorded the three OUTPUT picker fields false while adjacent
Production workflows remained GREEN. Focused source is now `6/6` and packaged
Production plus clean restart is `2/2`, with open, commit, SKU round-trip,
descriptive-name retention, and no-physical-key fields all true. Packaged XLAM,
Ribbon/compile, live role, Release 1 chain, launcher, dedicated NAS, static, and
reviewed-growth gates are GREEN. The user's visible INPUT/OUTPUT retest remains
required.

### Slice 4ae Process picker cell boundary and row identity: packaged GREEN; visible retest pending

Production Item Search opens only from **Acceptable Managed Item n** cells:
all numbered alternatives on INPUT/REQUIREMENT and **Acceptable Managed Item
1** on OUTPUT. OUTPUT Name and every other Process-table cell are not picker
targets. INPUT, REQUIREMENT, OUTPUT, and INSTRUCTION rows share one automatic,
text-safe, three-character Base-36 row-ID namespace across the whole table;
`000` is reserved, existing unique IDs remain stable as rows are entered in any
order, and duplicates are corrected by the public worksheet change handler.

Focused source RED was `0/6`; packaged ProductionReusable RED was `1/2` with
OUTPUT Name suppression and row uniqueness false while the prior picker path
remained functional. Focused source is now `6/6`; packaged ProductionReusable
is `2/2` and records `OutputNamePickerSuppressed=True`, `UniqueRowIds=True`, and
`FirstAssignedIdRetained=True`. Packaged XLAM, Ribbon/compile, live role,
Release 1 chain, launcher, dedicated NAS, deterministic static, and reviewed
growth gates are GREEN. Rebuilt packages are in `deploy/current`; visible
operator acceptance remains pending.

### Slice 4af Recipe identity initialization and editable version: packaged GREEN; visible retest pending

Recipe Designer initializes a blank draft with the next collision-checked
three-character Base-36 Recipe ID and proposed version `1` after the form loads,
on **New Recipe**, and on **Clear**. Save Draft and Release also supply either
missing generated value before validation. Recipe ID remains locked. Recipe
Version is editable, accepts a positive whole number, and preserves the
operator's valid nonblank value through lifecycle handlers; immutable existing
versions are never overwritten. Focused test-first RED was `0/6`; focused
source is `6/6` GREEN and packaged Production plus clean restart is `2/2`
GREEN through the actual initialization, New Recipe, Save Draft, and Release
paths. The packaged action changes Version from `1` to `9` and records the
edited value retained. Rebuilt packages are registered; visible acceptance is
pending.

### Slice 4ag reusable-run actual output and list readability: visibly accepted

Production Run - List uses the scaled definition as **Planned**, but every
reusable output requires its own positive **Actual Output** before completion.
The actual quantity governs created managed inventory and becomes **Last
Actual** after completion; planned quantity remains visible. Palette, Inventory
Check, and Production Output display exact identity as readable **System_Key**,
not **Inventory ID**. Focused test-first RED was `0/6`; focused source is `6/6`
GREEN and packaged Production plus clean restart is `2/2` GREEN through the
actual output-row selection/change and Complete Run handlers. Packaged evidence
records `ActualOutputAccepted=True`, `LastActualDisplayed=True`,
`ActualInventoryQty=True`, and `SystemKeyHeadersReadable=True`. Full preserved
regressions are GREEN. Visible acceptance on 2026-08-26 confirmed the completed
tea batch's Last Actual, newly managed output inventory, and reusable batch
behavior.

### Slice 4ah Admin inventory edit selection binding: visibly accepted

In Edit Item mode, selecting a visible `cmbEditItem` dropdown row must bind that
row's exact catalog SKU and load its editable fields before Save. Typed search
may filter candidates but is not itself a selection. Combo-dropdown and
`lstEditItemResults` choices must use the same SKU-backed loader. Selecting
**Utility** in Qty mode for the bound item emits `TRACK_QTY=FALSE` and
`ITEM_KIND=UTILITY`, so a numeric tank quantity is not required. Focused
test-first RED was `0/5`; focused source is `5/5` GREEN and packaged XLAM/Admin
handler validation is `75/75` GREEN. The packaged handler records
`ComboSelected=True`, `FieldsLoaded=True`, `UtilityReady=True`, and
`ValidationReady=True`. Visible acceptance on 2026-08-26 saved Filtered Water as
Utility without the false selection error. Slice 4aj separately corrects the
Production quantity display for that accepted catalog state.

### Slice 4ai Admin inventory worksheet workbench: packaged GREEN

The Admin ribbon launcher wording changes to **Add/Edit Inventory Items** while
retaining `btnAdminAddInventoryItem`, `modAdmin.Add_InventoryItem`, and
`ADMIN_MAINT`. `frmAddInventoryItem` adds **Create Inventory Table** and
**Upload Selected Inventory Table**. The first creates a uniquely named local
staging table on **invSys Inventory Editor** in the captured workbook and then
returns control to the worksheet; the second resolves the selected invSys table
in that same workbook and runs whole-table preflight before existing Admin
catalog/event/processor actions. Multiple tables and pasted CSV-shaped rows are
allowed. ADD Item Code is generated; EDIT uses an exact existing Item Code and
requires a reason. UOM and Qty Mode are dropdown-backed, extra columns become
custom fields, `ROW`/`System_Key` are prohibited, and Upload Status/Result make
successes and retryable failures visible. The focused contract is `8/8` GREEN,
packaged action validation is `76/76`, and Ribbon/compile validation is
`142/142`. The packaged action invokes the real form handlers in a captured
saved workbook and records table creation, whole-table preflight, counted and
Utility ADD, exact EDIT, generated code, and row-status evidence. Release 1,
launcher, NAS, static, and growth regressions are GREEN; visible acceptance is
pending.

### Slice 4aj Production batch history and Utility projection: packaged GREEN

Production Output retains a distinct completed row per batch and Process output
instead of overwriting the prior batch. The active batch remains selectable for
the existing Actual Output handler. The visible heading **Planned** becomes
**Used Goods**, showing scaled compatible inputs consumed by the Process, and a
new **Process Total** column shows cumulative actual output for the same
Process/output/UOM across retained rows. Each completed row keeps its own Last
Actual, Batch, Recall, and exact `System_Key`. Run palette **Inv** and Inventory
Check display **Utility** when catalog metadata says `TRACK_QTY=FALSE` or
`ITEM_KIND=UTILITY`, while required/used quantities continue to show measured
usage. Focused RED was `1/7`; focused GREEN is `7/7`. Packaged Production plus
clean restart is `2/2` and records `BatchHistoryRows=True`,
`ProcessTotal=True`, and `UtilityDisplay=True` through the real operator
handlers. XLAM/Ribbon, live-role, Release 1, NAS, deterministic-static, and
reviewed-growth gates are GREEN. Visible acceptance is pending.

### Slice 4ak Admin-created inventory visibility and dropdowns: automated GREEN, visible acceptance pending

**Add Item** and inventory worksheet `ADD` create a managed entity through
`INVENTORY_CREATE` with a new `System_Key`; the operator path may not write a
blank-key `MIGRATION_SEED` quantity. After processor/snapshot Refresh, a counted
positive-quantity item is visible in Inventory Viewer and the Production
managed-item picker. An explicit Edit/Save can create the first entity for a
catalog-only item produced by the superseded Add defect when the operator
supplies a positive target. **Default location** and **Category** are editable
dropdowns populated from distinct current warehouse catalog values, with the
configured default included for location. Focused RED was `2/7`; focused GREEN
is `7/7`. The packaged Admin test invokes the real **Add Item** handler and
records `SubmitHandler=True`, `ExactEntityCreate=True`,
`LocationDropdown=True`, and `CategoryDropdown=True`; the full packaged handler
gate is `77/77`. Preserved evidence is: launcher source `24/24`,
ProductionReusable packaged and restart `2/2`, Ribbon/compile `142/142`, live
role workflows `47/47`, ordered Release 1 `30/30`, dedicated NAS runtime
`16/16`, deterministic static `19/19`, and reviewed growth/cleanup `13/13`.
Visible acceptance remains open for Honey in Viewer and the Production picker
and for both dropdowns in the deployed form.

### Slice 4al Add/Edit managed-inventory deletion: automated GREEN, visible acceptance pending

In Edit Item mode, **Delete Item** becomes enabled only after the operator
selects an exact catalog-backed SKU. The real button handler requires a second
confirmation and a nonblank reason. It retires every active exact `System_Key`
entity for that SKU through one audited `ADMIN_INVENTORY_ADJUST` event: counted
balances are reduced to zero and Utility/Service entities receive zero-delta
retirement evidence. Catalog, entity, and event history remain durable; after
Refresh, retired rows are omitted from ordinary Edit search, managed inventory,
Inventory Viewer levels, and Production pickers. Focused RED was `1/7`. A
post-deployment declaration-scope regression then recorded `7/8` RED before the
real public handler declarations were corrected; focused GREEN is now `8/8`.
Packaged action validation is `79/79`. Ribbon/compile
`142/142`, live roles `47/47`, ordered Release 1 `30/30`, dedicated NAS `16/16`,
deterministic static `19/19`, and reviewed growth/cleanup `13/13` remain GREEN.
Visible acceptance is pending.

### Slice 4am zero starting quantity: automated GREEN, visible acceptance pending

Counted **Add Item** and inventory worksheet `ADD` accept an explicit numeric
Starting Qty of zero and reject negative values. Zero creates one active exact
`System_Key` entity and remains visible in managed inventory, Inventory Viewer,
Receiving choices, and Process Designer's managed-item picker after Refresh.
It is not allocatable stock: Production Run exact-key allocation still lists
positive available counted entities only. Retirement remains the explicit
Delete Item action. Focused RED was `1/8`, with a strengthened rebuild-state RED
at `7/8`; focused GREEN is `8/8`. Packaged action validation is `81/81`,
Ribbon/compile is `142/142`, live roles are `47/47`, ordered Release 1 is
`30/30`, dedicated NAS runtime is `16/16`, deterministic static is `19/19`,
and reviewed growth/cleanup is `13/13`. Visible acceptance is pending.

### Slice 4an mixed-UOM Process assembly: automated GREEN, visible acceptance pending

Process worksheet INPUT **Basis Qty** and **Percent** are grouped by normalized
UOM. Each group has its own basis subtotal and percentages totaling 100.0%; LB
material and EA packaging may therefore coexist in one Process and scale from
their declared quantities. **Retrieve Selected Process** must preserve every
row's UOM and must not invent an LB-to-EA conversion. Blank or catalog-invalid
UOM, invalid quantities, and a UOM group's invalid percentage total remain
errors. Recipe connections still require compatible UOM. Packaged public-
handler RED was `0/2`; focused GREEN is `7/7` and packaged Production plus clean
restart is `2/2`, with `MixedUomAccepted=True` and
`MixedUomRowsPreserved=True`. Packaged XLAM `81/81`, Ribbon/compile `142/142`,
live roles `47/47`, ordered Release 1 `30/30`, dedicated NAS `16/16`,
deterministic static `19/19`, and reviewed growth/cleanup `13/13` are GREEN.
Visible retrieval acceptance is pending.

### Slice 4ao Recipe connection labels and UOM control: automated GREEN, visible acceptance pending

Recipe Designer's connection Output control displays the selected Process
output name while retaining the generated Output ID as its hidden bound value.
The connection UOM control is `cmbConnectionUom`, a dropdown-list populated
from Settings' current Recipe UOM Catalog. Connect and Update continue to stage
the hidden Output ID and the selected catalog UOM. Focused RED was `0/7` and
GREEN is `7/7`; packaged public-handler plus clean-restart evidence is `2/2`
with name display, hidden ID persistence, catalog selection, and Update all
true. Packaged XLAM `81/81`, Ribbon/compile `142/142`, live roles `47/47`,
Release 1 `30/30`, NAS `16/16`, static `19/19`, and growth `13/13` remain
GREEN. Visible acceptance is pending.

### Slice 4ap named Recipe graph layout: packaged GREEN, visible acceptance pending

Recipe Designer displays Process, Output, and Requirement names while retaining
generated IDs as hidden selection/persistence keys. Released Processes and
Recipe Process Nodes appear above a full-width Connections projection; both
node and connection projections have aligned column headers. The connection
editor explicitly labels upstream and downstream Processes, rejects a
same-node self-reference, and states that a final/co-product output is
intentionally left unconnected and becomes managed inventory. Focused
`2/9` RED and `9/9` GREEN are recorded. Packaged Production/restart is `2/2`,
including name display with hidden identity, aligned headers, full-width
geometry, visible selection, Connect/Update/Disconnect, same-node rejection,
and finished-output guidance. Packaged XLAM `81/81`, Ribbon/compile `142/142`,
live roles `47/47`, ordered Release 1 `30/30`, NAS `16/16`, static `19/19`, and
growth `13/13` remain GREEN. Visible acceptance is pending.

### Slice 4aq output-first Recipe routing: packaged GREEN, visible acceptance pending

Recipe Designer selects outputs and offers only compatible **Feeds Process**
targets. Matching uses output item/SKU identity, Ingredients Assignment, and
UOM; the exact downstream `RequirementId` remains an internal bound key rather
than an operator ingredient dropdown. The full-width **Output Flow** shows
parallel stages, converging outputs, downstream output flow, and terminal
**Finished inventory** rows. Auto Order derives topological stages while
preserving unique deterministic execution ordinals. Focused RED/GREEN,
packaged evidence, and the complete regression set are GREEN. Focused source is
`8/8`; Slice 4ap `9/9`, Slice 4ao `7/7`, Slice 4an `7/7`, and Production layout
`8/8` remain GREEN. Packaged Production plus restart is `2/2`; packaged XLAM
`81/81`, Ribbon/compile `142/142`, live roles `47/47`, ordered Release 1
`30/30`, dedicated NAS `16/16`, deterministic static `19/19`, and reviewed
growth `13/13` are GREEN. Visible sample-Recipe acceptance remains pending.

### Slice 4ar output-yield clarity and multi-Process run plan: packaged GREEN, visible acceptance pending

Recipe Designer's Output Flow columns are **Stage / Produced by / Output /
Feeds Process / Output Qty / Yield % / UOM**. Output Qty and Yield % always
describe the producing Process output. The editor immediately below uses
**Required Qty / Required % / UOM** for the separate downstream connection.
Quantity-defined outputs display and retain a default 100% yield and their Qty
as Yield basis quantity; explicit yield values remain editable and persistent.

Process Designer and Ingredients Assignment list boxes receive aligned headers.
Acceptable Items displays managed item name, UOM, and item/SKU code rather than
an opaque Requirement ID/code pair. Production Run - List labels its full graph
projection **Multi-Process Run Plan**, identifies inventory choices by Process
name, and exposes the existing Process selector as a filter. A disabled **Scale
from target output Qty (coming later)** option is visible as a deliberate stub;
it has no handler that changes run state in Slice 4ar.

Automated evidence recorded 2026-08-30: focused Slice 4ar RED `0/8` then
GREEN `8/8`; prior Output Flow contract `8/8`; Production layout `8/8`;
packaged public Production actions `2/2`; packaged XLAM regression `81/81`;
Ribbon/VBA compile `142/142`; live roles `47/47`; ordered Release 1 `30/30`;
dedicated NAS `16/16`; deterministic static `19/19`; and reviewed growth
`13/13`. Visible acceptance of the sample four-Process workflow remains open.

### Slice 4as compact Process Output editor: packaged GREEN, visible acceptance pending

Process Designer's visible Output editor is one compact row ordered **ID /
Output / Design / Ver / Output Qty / Yield % / Yield basis / UOM**. The hidden
output SKU control retains state without reserving a visible gap. Design,
Version, Qty, Yield %, and Yield basis move left into that space; UOM moves up
to the same row and is a dropdown-list populated from the current warehouse
**Recipe UOM Catalog**. Existing Add/Update handlers remain the action boundary.

Automated evidence recorded 2026-08-30: focused RED `1/6` then GREEN `6/6`;
packaged public Production actions and clean restart `2/2`; packaged XLAM
`81/81`; Ribbon/VBA compile `142/142`; live roles `47/47`; ordered Release 1
`30/30`; dedicated NAS `16/16`; deterministic static `19/19`; and reviewed
growth `13/13`. Visible confirmation of the compact row/dropdown remains open.

### Slice 4at location-stock allocation and Capacity stub: automated GREEN, NAS rerun and visible acceptance pending

Ingredients Assignment widens its visible managed-item `System_Key` column
without changing the SKU alternative saved by **Add Acceptable**. Production
Run's **Acceptable Inventory For Run** projects one row per managed
SKU/UOM/Location/Condition stock bucket with summed availability. The bucket's
contributing exact keys remain hidden; **Apply** deterministically expands the
requested quantity across them, and Inventory Check/completion continue using
those exact keys. Receive Item Results adds a blank **Capacity (coming later)**
column. Capacity has no handler, validation, persistence, or inventory effect.

Automated evidence recorded 2026-08-30: focused RED `0/7` then GREEN `7/7`;
packaged Production real-handler and restart evidence `2/2`, including one
visible location-stock bucket and deterministic expansion across multiple
exact keys; packaged Receiving durability `1/1`, including the blank Capacity
stub; packaged XLAM `81/81`; Ribbon/VBA compile `142/142`; live roles `47/47`;
ordered Release 1 `30/30`; deterministic static `19/19`; and reviewed growth
`13/13`. Static metrics are 154 components, 5,223 procedures, and 1,050
scanner candidates. The current NAS rerun could not start because the
configured dedicated test root was unavailable; prior NAS `16/16` remains the
last verified result. Operator confirmation remains open.

### Slice 4au Receiving result projection: packaged GREEN, visible acceptance pending

Receive Item Results is constrained to ten operator-visible columns because
MSForms ListBox `.List` does not safely expose an eleventh column. The hidden
representative exact `System_Key` is held in a row-aligned form collection and
is still passed to Add Selected and Returns disposition actions. Capacity
remains the blank, inert sixth visible column. The public Receiving control
test must load at least one result row and prove the ten-column projection and
hidden-key map. All four Receiving column-header labels disable wrapping so
they cannot paint a second line over their ListBoxes.

Automated evidence recorded 2026-08-30: focused RED `0/7` then GREEN `7/7`;
packaged Receiving public-action evidence `1/1`; packaged XLAM `81/81`;
Ribbon/VBA compile `142/142`; live roles `47/47`; ordered Release 1 `30/30`;
deterministic static `19/19`; and reviewed growth `13/13`. Static metrics are
154 components, 5,224 procedures, and 1,050 scanner candidates.

### Connection progress, aggregate reference detail, and Events view: packaged GREEN

Slice 4w renders **Connecting to warehouse storage...** before the synchronous
Windows SMB authentication call and yields once so the connection form, mouse
pointer, and Excel status bar update before Windows begins the potentially slow
network handshake. The underlying `WNetAddConnection2` call remains synchronous;
on a remote NAS, Windows may still mark Excel busy until authentication returns.

Receiving's aggregate list remains a fixed-height, one-line MSForms ListBox.
Because that control cannot wrap or vary individual row height, selecting an
aggregate row now copies its complete concatenated PO/BOL/return reference into
a separate locked, multiline **Selected references** box. The box wraps and
scrolls, follows resize, and clears when staging is cleared.

Inventory Viewer has exactly two tabs: **Inventory** and **Events**. Runtime
construction reuses the TabStrip's two native pages; operator-visible `Tab1`
or `Tab2` placeholders are prohibited. Events is read-only.
Events is an operator-action log: rows correspond to meaningful control clicks,
not internal processing steps that happen while completing those clicks.
Receipts, Returns, Dumps, Box Made/Unboxed, Shipped, and Shipping **Remove**
activity come from the
published `tblInventoryEvents` snapshot projection. Current saved box
alternatives and currently held shipment rows supplement that projection as
`BOX_DESIGNED` and `SHIP_HELD`; these two supplements describe current activity,
not an immutable revision history. Slice 4x adds **Production Input Consumed**
and **Production Output Created** rows with Recipe/Process/run references after
the corresponding packaged event-publication contract is GREEN; design
lifecycle history remains outside this inventory-action projection. Slice 4al
adds **Inventory Adjustment** for the audited Admin retirement action; its
reference and details retain the selected SKU, reason, and exact-key event
evidence without returning the retired entity to active inventory levels.
An ordinary Shipping Add also writes an internal `SHIP_RESERVE` event. That
staging artifact is not shown as **Shipment Held**, because the operator did not
use Hold and its zero inventory delta would only report that nothing happened.
Actual current held-shipment supplements remain visible. Shipping **Remove**
also remains visible because it records the explicit release of locked inventory.
Event dates use readable `yyyy-mm-dd hh:mm:ss` text rather than Excel serial
numbers. **Refresh** replaces the open Events list with the newest published
projection; it does not process or modify authority workbooks.
The Events page exposes an editable **Event range** selector. **All** is the
first-use default and preserves the complete published view. **Day**, **Week**,
and **Month** apply rolling 1-, 7-, and 30-day windows; an operator may instead
type a whole number from 1 to 36500 for a custom rolling window. **Refresh** applies
the selected range together with the Search text. The control is hidden on the
Inventory page, so inventory-level filtering remains text-only.
Each valid applied range is stored through the existing per-Windows-user invSys
preference convention and restored when a new Viewer form opens, including in a
later Excel session. Invalid stored text falls back to **All**. This preference
never enters Config, Inventory, Snapshot, or another warehouse workbook.

**Slice 4bc amendment:** Viewer now has a third native page, **ListBox->Table**;
the former two-tab-only statement is superseded. Event headers are rebuilt from
the same calculated widths as the Events list. The ribbon and form caption say
**Viewer**, not **Inventory Viewer**.

Receiving, Returns, Production, and Shipping now render a form-owned pending
status and repaint before persistence starts. Excel-native Saving windows cannot
be moved into a UserForm and may still appear during required NAS saves; invSys
does not suppress required durability merely to hide Office progress UI.

### Production resizing: responsive Run List user accepted

`frmProduction` maximized its native window while the MultiPage and child
controls remained near their base dimensions in the upper-left corner. The
focused validator reproduced the failure at DPI-derived `Zoom=60`. The deployed
correction holds the form at `Zoom=100`; packaged validation now passes native
minimize/restore/maximize/restore and bounds/fill/overlap checks for all five
pages.

Slice 4ay adds responsive readability to **Production Run - List** without
changing any run, inventory, identity, or completion contract. The form's
readable baseline is `1110 x 800` points. **Inventory Check** reserves at least
eight rendered rows and **Selected Process Instructions** at least four. The
Recipes, **Multi-Process Run Plan**, **Acceptable Inventory For Run**,
**Inventory Check**, **Selected Process Instructions**, and **Production
Output** lists share added/removed Run-List height through Operations-local
proportional anchors. Their captions and relevant column headers follow the
same bands. **Selected Process Instructions** is Left + Right anchored, so its
left edge stays fixed while its right edge follows width changes.

Focused D13 RED was `0/5`; source GREEN is `5/5`. The packaged public
`mProduction.BtnOpenProductionForm` proof reports
`CheckEightRows=True`, `InstructionsFourRows=True`, `AllListsGrew=True`,
`InstructionLeftStable=True`, `HeadersAligned=True`, and
`GeometryHealthy=True`; it also retains the existing reusable two-batch and
Chai fork/convergence GREEN assertions. Native visual validation passed at
minimum, default, expanded, minimize, restore, and maximize states, capturing
the Production Run - List page. A user-visible drag-resize retest on the
deployed package remains required before visible acceptance is marked complete.

The 4ay follow-on corrects two visible Run List details without changing any
Production execution or inventory contract: the **Production Run - List** page
keeps a vertical scrollbar visible so constrained-height operators can reach
all of its controls, and caption anchoring explicitly excludes `hdr...` column
labels. This prevents the Run Plan **Qty** header from being assigned to the
palette-caption band during a vertical resize. The focused contract was
meaningfully RED at `5/7` and GREEN at `7/7`; the packaged public launcher now
reports `RunListVerticalScrollbar=True` and
`RunPlanQtyHeaderAligned=True`. Native default and expanded captures show the
visible scrollbar and retained **Qty** header. The deployed-package operator
drag-resize retest remains the only outstanding visible evidence for this
layout refinement.

### Production actual-output regulation: user accepted

Slice 4az adds a planned sixth `mpProduction` page, **Production Settings**.
It will present draft-only Process and Recipe scopes so an operator can select
an output and define **Regulated**, **Floor**, and **Ceiling** in that output's
UOM. Recipe scope will either inherit the selected exact Process-version/output
default or retain an immutable Recipe-version override. It is not a mutable
warehouse preference and cannot alter an active run or an already released
definition.

**Actual Output** remains the authoritative quantity created under the new
`System_Key`; **Planned** remains comparative. The visible effective minimum
will communicate `max(scaled Floor, routed commitment)`, while the configured
ceiling remains an upper bound. Thus a configured `600–610 LB` range alongside
a `610 LB` routed requirement permits only a compliant actual at or above 610;
no form control will silently turn a 605-LB exact key into 610 LB or derive an
input/output mass balance. This section records the approved contract only;
The **Production Settings** page now includes a locked, scrollable **How to
use** instruction box. It explicitly directs Process-default editing to a
DRAFT Process in **Process Designer**, Recipe-override editing to a DRAFT
Recipe with its Process nodes in **Recipe Designer**, and the required Save
Draft/Release path. It also states that **Production Run** reads a released
Recipe version only: loading or selecting a Process there cannot modify its
settings or an active run. Recipe-node selection remains stable after an
override is applied or inspected. Packaged form-action and full production
chain evidence remain required before this control contract is accepted.

### Slice 4ba -- variable Process quantity controls: user accepted

This approved contract adds **Output Qty mode** to the Process Output editor with two
choices: **Enter a number** for the existing fixed-yield path, and **Variable
-- determined by Actual Output** for an indeterminate output. In the variable
mode the Qty, Yield %, and Yield basis entries are locked/blank; the existing
Production Run **Actual Output** field is required at completion and becomes
the exact quantity created under the new `System_Key`. The Process worksheet
adds a **Qty Mode** list dropdown with the same two persisted values, preserving
the mode on Send/Retrieve. This proposed control does not authorize worksheet
history import or a mass-balance calculation, and cannot alter a released
Process/Recipe or active run.

The same approved contract adds **Input Qty mode** with **Enter a number** and
**Variable -- determined at Check In**. Variable inputs lock/blank Qty,
Percent, and Batch basis. At Check In, the operator uses the existing
external-stock palette to choose compatible stock and commits the measured
positive amount by expanded exact `System_Key`; the palette remains external
stock only. A variable input cannot receive a Recipe route in Release 1, so
**Inventory Check** remains read-only for every routed intermediate and no
unplanned routed consumption is introduced. The worksheet **Qty Mode**
dropdown applies to INPUT and OUTPUT rows and preserves these choices on
Send/Retrieve.

The controls and persistence paths are implemented. The packaged public form
action reports `RequirementActual=True` and `OutputActual=True`; visible
worksheet Send/Retrieve and actual-input Check In acceptance remain pending.

### Shipping status/message resizing: packaged correction GREEN; visible retest pending

The 2026-08-08 screenshots show `txtStatus` initially above Search Boxes and
then translated below Search Boxes after a height resize. It was incorrectly
anchored Left + Right + Bottom. It is now anchored Left + Top + Right, so its
Top and Height remain fixed while its Width follows the form. The focused
source contract and the packaged public-launcher grow/shrink proof are GREEN.
A visible grow/shrink/maximize/restore retest remains pending.

### Inventory Viewer: Inventory and Events views packaged GREEN

Operations now contains a signed-in, capability-neutral **Inventory Viewer**
entry. It opens one reusable modeless form and reads only the current published
inventory snapshot on explicit refresh. Its Events tab reads a published event
projection plus current Shipping design/hold activity. It does not open a Receiving,
Production, or Shipping form and never writes, repairs, processes, or refreshes
an authority workbook. Packaged validation proved repeated launch reused the
same form generation, local filtering reduced the list to the matching row,
three snapshot levels loaded, Event ranges produced the expected Day, Week,
Month, custom 14-day, and All row counts, and the inspected snapshot hash did
not change.
The published projection excludes internal `SHIP_RESERVE` rows from the
operator-facing list; therefore ordinary Shipping Add does not produce a
misleading zero-quantity **Shipment Held** row. Actual held-shipment supplements
and explicit Shipping **Remove** activity remain visible.
The Operations ribbon entry now uses a visible built-in Excel table icon.

### Shipping visible identity path: `System_Key` correction packaged GREEN

`frmShipmentsTally` now exposes `System Key` in the shippable list, line editor,
shipment list, and hold list. The form passes the exact string key to the
captured-workbook staging, reservation, hold/return, and Shipments Sent paths;
the event creator emits `System_Key` without a managed `ROW` field. The focused
source contract is 12/12 GREEN, and the packaged public Shipping launcher proof
confirms that the control preserves a nonnumeric key and that the reservation
key is derived from it. Private legacy worksheet-maintenance routines are not
represented as Release 1 controls or authority paths; they remain subject to
separate reachability review before removal.

## 3. Complete form inventory

| Package/source area | Form | Current status | Control surface |
|---|---|---|---|
| Admin | `frmAddInventoryItem` | Active, runtime-generated | Add/edit inventory metadata and custom fields |
| Admin | `frmAdminDesignLifecycle` | Active, runtime-generated | Design refresh/import/release/obsolete actions |
| Admin | `frmAdminSettings` | Active, runtime-generated | Config, connection policy, carriers, UOM catalog |
| Admin | `frmCreateDeleteUser` | Active, runtime-generated | Warehouse user and capability maintenance |
| Admin | `frmCreateWarehouse` | Active, designer-backed plus runtime buttons | Greenfield warehouse creation |
| Admin | `frmReAuthGate` | Active, designer-backed | Destructive-action re-authentication |
| Admin | `frmRetireMigrateWarehouse` | Active, designer-backed plus runtime controls | Archive, retire, migrate, or delete warehouse |
| Admin | `frmSeedInventory` | Active, runtime-generated | Choose, seed, delete, or upload a demo inventory data set |
| Admin | `frmSetupTesterStation` | Active, reused designer plus runtime controls | Disposable tester-station setup and cleanup |
| Core | `frmItemSearch` | Active runtime canvas | Controls and role profiles supplied by `cDynItemSearch` |
| Core | `frmSignIn` | Active, runtime-generated | invSys user authentication |
| Core | `frmWarehouseConnection` | Active, runtime-generated | NAS/root connection and warehouse target selection |
| Operations | `frmInventoryViewer` | Active, runtime-generated | Read-only current inventory levels, search, freshness, refresh |
| Production | `frmProduction` | Active, runtime-generated; Slices 4x/4y GREEN, Slice 4z packaged GREEN with visible UAT pending | Process design, multi-table worksheet import, Recipe graph design, ingredient assignment, run-list, and experimental run-tree workflows |
| Receiving | `frmReceiving` | Active, runtime-generated | Receiving, outbound Return/Dump disposition, and non-operational Purchasing tab |
| Shipping | `frmBoxVersionSaveChoice` | Active, runtime-generated | Choose update-versus-new box alternative behavior |
| Shipping | `frmShipmentsTally` | Active, runtime-generated | Shipping, Box Designer, and Box Maker tabs |

## 4. Admin forms

### 4.1 `frmAddInventoryItem` — Add/Edit Inventory Item

This form edits inventory item metadata and queues the supported add/edit
workflow. It does not make a worksheet row the durable identity.

**Acceptance limitation,2026-10-15 Pacific:** D8-INV-01 implementation has scoped
authority, managed-field, exact-quantity and bounded-retry qualifications. Full
comparison135 is272/28, with remaining ROW, changed-input and Config failures.
Source68949ab0 removes ROW wording/payload/signatures and its seven protecting
assertions pass within baseline137's49/1. Complete acceptance remains open; input
matrix138 is88/20 and automatic approval review blocks the next catalog phase.
The table describes the maintained contract; the code Inventory receipt records
exact cohorts and the required unresolved Config diagnosis. Both authorized
zero-quantity paths are protected; replacement/remaining phase gates stay open.

| Control | Type / displayed text | Purpose |
|---|---|---|
| `btnDeleteItem` | Button — **Delete Item** | Visible only in Edit mode. After an exact SKU is selected, requires confirmation and a reason, then retires all active exact `System_Key` entities for that SKU through audited Admin adjustment lines. Counted balances become zero; non-counted Utility/Service entities receive zero-delta retirement evidence. Canonical catalog/entity/event history is retained, while the retired item is removed from ordinary Edit search, managed inventory, Viewer levels, and Production pickers after Refresh. |
| `btnAddMode` | Button — **Add Item Mode** | Selects add mode and clears add fields. |
| `btnEditMode` | Button — **Edit Item** | Selects edit mode and exposes inventory search/results. |
| `btnCreateInventoryTable` | Button — **Create Inventory Table** | Creates a uniquely named bulk ADD/EDIT staging table in the captured workbook and closes the modal form after the saved table is confirmed. Changed authority or table inputs stop further writes. Partial results identify the captured table when known and require reopening before retrying; they do not claim rollback. Phase97/97 is qualified under D8-INV-01; name binding and final regressions remain pending. |
| `btnUploadInventoryTable` | Button — **Upload Selected Inventory Table** | Uses the captured workbook/table and live Core authority. Preflights pending rows and verifies a signed-in claimed `IMPORTED` ADD against its exact saved event, `System_Key` and payload before skipping it. An invalid receipt refuses the whole selection, retains the prior receipt and displays the refusal explanation. Applicable EDIT, headless and final acceptance gates remain open. |
| `cmbEditItem` | Combo box — Inventory item | Typed text filters candidates. Choosing a dropdown row binds its exact catalog SKU and loads that item's editable fields. Visible display text alone is not identity. |
| `lstEditItemResults` | List box | Shows filtered candidate inventory items; choosing a row converges on the same SKU-backed edit loader as a combo dropdown choice. |
| `txtItemName` | Text box — Item name * | Required descriptive item name. |
| `cmbUom` | Combo box — UOM * | Selects the unit of measure. |
| `txtQty` | Combo box — Starting qty * / Set qty / Qty mode | For counted Add, accepts a required numeric Starting Qty of zero or greater; negative values are rejected. Zero creates an active managed item before stock arrives or is produced. Edit continues to accept a nonnegative target quantity. **Utility**, **Service**, and **Not counted** remain available for non-counted catalog items; Utility saves `TRACK_QTY=FALSE` and `ITEM_KIND=UTILITY`. |
| `cmbLocation` | Editable combo box — Default location | Selects a distinct current catalog location or the configured warehouse default; also accepts a new location value. |
| `cmbCategory` | Editable combo box — Category | Selects a distinct current catalog category or accepts a new category value. |
| `txtDescription` | Text box — Description | Stores the long description. |
| `txtVendorName` | Text box — Vendor(s) | Stores vendor display metadata. |
| `txtVendorCode` | Text box — Vendor code | Stores the vendor-specific code. |
| `txtExternalCode` | Text box — External code | Stores a non-invSys external code. |
| `txtImagePath` | Text box — Picture path/URL | Stores an image reference. |
| `txtEditReason` | Text box — Why the edit? * | Requires an audit reason in edit mode. |
| `txtCustomName` | Text box — Additional field | Names a proposed custom field. |
| `txtCustomValue` | Text box — Value | Supplies the proposed custom-field value. |
| `btnAddField` | Button — **Add** | Adds an ordinary custom name/value pair; rejects managed identity, Condition and other reserved names. |
| `lstCustomFields` | List box | Displays pending custom fields. |
| `btnRemoveField` | Button — **Remove** | Removes the selected pending custom field. |
| `btnOK` | Button — **Add Item** or edit action | Validates and submits the current mode. |
| `btnCancel` | Button — **Cancel** | Closes without submitting. |
| `lblTitle` | Label | Shows the current add/edit title. |
| `lblContext` | Label | Explains that invSys generates the internal item code. |
| `lblGenerated` | Label | Shows internal Item Code and warehouse/station context without ROW, protected by baseline137. Physical identity remains the owning generated System_Key. |
| `lblStatus` | Label | Displays validation and completion status. |
| `lblEditItem`, `lblItemName`, `lblUom`, `lblQty`, `lblLocation`, `lblCategory`, `lblDescription`, `lblVendorName`, `lblVendorCode`, `lblExternalCode`, `lblImagePath`, `lblEditReason`, `lblCustomName`, `lblCustomValue` | Field labels | Identify the controls listed above. |

### 4.2 `frmAdminDesignLifecycle` — Designs Lifecycle

The Admin ribbon exposes one **Design Lifecycle** launcher. Release and
Obsolete are actions inside this form, not separate ribbon launchers.

| Control | Type / displayed text | Purpose |
|---|---|---|
| generated label | **Design versions** | Section heading. |
| `lstDesigns` | Multi-column list box | Lists design/version/status records. |
| `btnRefresh` | Button — **Refresh** | Reloads the design list. |
| generated label | **Audit note** | Identifies the required note field. |
| `txtNote` | Multiline text box | Captures the release/obsolete audit note. |
| `btnRelease` | Button — **Release selected** | Requests release of the selected design version. |
| `btnObsolete` | Button — **Obsolete selected** | Requests obsolescence of the selected version. |
| `btnMigrate` | Button — **Import Legacy Recipes** | Invokes the explicit recipe-migration action. This is not old inventory migration. |
| `lblStatus` | Label | Displays action results or errors. |
| `btnClose` | Button — **Close** | Closes the form. |

### 4.3 `frmAdminSettings` — Warehouse Settings

| Area | Controls | Purpose |
|---|---|---|
| Settings pages | `mpSettings` | **General** is the default page and contains the existing editors. **Event Tracking** contains the three approved sections. Page navigation does not save configuration; activity instrumentation for these new page controls remains pending under 4be.1. |
| Event Tracking sections | `mpEventTracking`; `lblTracking`, `lblEventDetail`, `lblActionPaths` | Nested **Tracking**, **Event Detail**, **Action Paths** section tabs inside the existing Event Tracking tab. Each section has a separate staged editor. Section-selection activity is pending registration/instrumentation. |
| Warehouse tracking flags | `chkCaptureControls`, `chkAdminEventsVisible`, `cmbWarehouseDefaultView`, `lblRequiredTracking` | **Capture recorded controls** defaults off; **Show optional Admin events** defaults on. **Warehouse default view** offers How-To, Diagnostic and Compare both. Required business/audit collection is labelled Required and cannot be disabled. These controls stage the policy; the warehouse default is not a personal preference. |
| Per-control tracking | `lstTrackingControls`, `chkControlCollect`, `chkControlVisible`, `chkControlSequence` | Lists the currently registered family/control and Collect, Visible, Sequence and Availability fields. **Collect selected control**, **Visible in Viewer**, **Eligible for recorded sequence** stage those flags. Logical family IDs are currently displayed; broader catalog coverage and final operator wording/interaction acceptance remain pending. |
| Tracking policy actions | `btnSaveTrackingPolicy`, `btnResetTrackingPolicy`, `btnReloadTrackingPolicy`, `lblTrackingPolicyStatus`; `cAdminTrackingPolicy.SavePolicy`, `.ResetPolicy`, `.ReloadPolicy` | **Save Tracking Policy**, **Reset to Default**, **Reload**. Separate policy status reports staged changes or saved version. Save enters headless Core with captured context and expected version, appending one complete validated version. A cancelled Excel save reports that persistence could not be verified and retains staged edits. Reset stages defaults; Reload discards staging; Close discards unsaved changes. Catalog11/27 handler observations and policy-save interruption have scoped evidence in the Settings activity and user-policy records; comprehensive coverage and human acceptance remain open. |
| Detail family and fields | `cmbDetailFamily`, `lstDetailFields`, `chkDetailEnabled`, `lblDetailRequired`, `lblDetailVersion`; `cAdminEventDetail` | **Event family**, field caption / Show / Order / Required list, **Show selected field**. Nine display families and 42 allowlisted fields; required identity, outcome, source, time and safety context cannot be disabled. The selector and checkbox stage the complete profile, retaining other families' edits. |
| Detail field order | `btnDetailMoveUp`, `btnDetailMoveDown`; `cAdminEventDetail.mUp_Click`, `.mDown_Click` | **Move Up**, **Move Down** swap adjacent display positions within the selected family. Boundary buttons are disabled; ordering changes display staging only. |
| Detail synthetic preview | `txtDetailPreview`, `lblDetailPreview` | **Synthetic preview** is locked, multiline and scrollable, with fixed labelled examples. Preview/rendering do not observe or execute user actions and do not read live event data. |
| Personal Action Path view | `cmbPreferredActionPathView`, `lblActionPathPreference`, `lblActionPathPreferenceScope`; `cAdminActionPathPreference` | **Preferred Action Path view**: Use warehouse default, How-To, Diagnostic, Compare both. Selection stages a personal choice scoped to Windows user, invSys sign-in and warehouse; it grants no tracking permission. |
| Personal effective status | `lblActionPathEffectiveView`, `lblActionPathEvidence` | Shows the saved effective choice and policy version, or unavailable policy; capture off explicitly reports unavailable diagnostic evidence. Selecting a view does not create evidence. |
| Personal preference actions | `btnSaveActionPathPreference`, `btnResetActionPathPreference`, `btnReloadActionPathPreference`, `lblActionPathPreferenceStatus`; `cAdminActionPathPreference.SavePreference`, `.ResetPreference`, `.ReloadPreference` | **Save My Preference**, **Reset to Default**, **Reload** have local personal scope only. Reset stages Use warehouse default; Close discards staging. Core local persistence, isolation, fallback, Config preservation and Excel restart pass. Operations has its own verified personal surface (section 6.2). Catalog11 personal-preference observations have scoped Settings activity evidence; human acceptance remains open. |
| Detail profile actions | `btnSaveDetailProfile`, `btnResetDetailProfile`, `btnReloadDetailProfile`, `lblDetailProfileStatus`; `cAdminEventDetail.SaveProfile`, `.ResetProfile`, `.ReloadProfile` | **Save Detail Profile**, **Reset to Default**, **Reload** have profile-only scopes. Core validates captured Admin context, the whole request and expected version, appending one complete profile version. Reset stages defaults; Close discards unsaved profile edits. Catalog11 profile selection/toggle/order/save/reset/reload observations have scoped Settings activity evidence. Viewer application and human acceptance require their separate evidence. |
| Heading/context | `lblTitle`, `lblConfigWorkbook`, `lblStatus` | Shows **Warehouse Settings**, the current config workbook, and action status. |
| Config grid | `lblConfigKeyHeader`, `lblConfigValueHeader`, `lblConfigTypeHeader`, `lblConfigScopeHeader`, `lblConfigRequiredHeader`, `lstConfig` | Lists config key, value, type, scope, and required status. |
| Selected config | `lblSelectedKey`, `txtConfigKey`, `lblSelectedValue`, `txtConfigValue` | Shows the selected key and permits value editing. |
| Config actions | `btnSaveConfig` (**Save Value**), `btnReloadConfig` (**Reload**) | Saves the selected value or reloads config. |
| Connection policy | `lblServerConnection`, `chkManualServerCredentials`, `lblServerConnectionScope`, `btnSaveConnectionPolicy` | Controls whether Connect Server always requests manual credentials for this Windows user. |
| Carrier catalog | `lblSection`, `lblCarrier`, `txtCarrier`, `btnAdd`, `btnRemove`, `btnReset`, `lstCarriers` | Adds, removes, resets, and lists Shipping carriers. |
| UOM catalog | `lblUomSection`, `lblUom`, `txtUom`, `btnUomAdd`, `btnUomRemove`, `btnUomReset`, `lstUoms` | Adds, removes, resets, and lists recipe UOM values. |
| Exit | `btnClose` — **Close** | Unloads the default Settings instance and releases staged editors so the next actual Admin launcher reads saved state in the current context. Actual-launcher RED 3/6 becomes GREEN 6/6 for hidden-instance removal, personal/policy discard and Config preservation; the combined Settings suite is 187/187. |

The default form size is 744 by 696 points. Close/status stay outside `mpSettings`
and remain available on both pages. The height includes room for the native
resizable frame; both displayed page layouts pass their packaged bounds checks.

### 4.4 `frmCreateDeleteUser` — Users & Roles

| Area | Controls | Purpose |
|---|---|---|
| Title/status | `lblTitle`, `lblStatus` | Shows **Users & Roles** and workflow status. |
| Warehouse root | `lblRoot`, `txtWarehouseRoot`, `btnRootFind`, `btnRootScan` | Selects or scans the warehouse root. |
| NAS credentials | `lblNasUser`, `txtNasUser`, `lblNasPassword`, `txtNasPassword`, `btnNasConnect`, `btnNasLogout` | Connects or disconnects this Windows session from the NAS. Password text is masked. |
| Warehouse selection | `lblWarehouse`, `cmbWarehouse`, `lblAuthPath`, `txtAuthPath`, `lblWarehouses`, `lstWarehouses` | Selects a discovered warehouse and shows its Auth workbook path. |
| User list | `lblUsers`, `lstUsers`, `btnRefreshUsers` | Lists and reloads users in the selected Auth workbook. |
| User identity | `lblUserId`, `txtUserId`, `lblDisplay`, `txtDisplayName` | Edits user ID and display name. |
| Credential | `lblPin`, `txtPin`, `btnGeneratePin`, `btnCopyPin` | Accepts or generates a PIN/password. **Copy Account & Setup** copies a human-deliverable account/onboarding packet for the selected warehouse: the configured NAS StationSetup command, required network-access precondition, and install -> Server Sign In -> target -> invSys Sign In sequence. It does not send email, provision NAS access, expose NAS credentials, or grant roles. |
| Scope | `lblWhScope`, `txtWarehouseId`, `lblStationScope`, `txtStationId`, `chkRoamingStation` | Sets warehouse and station scope; Roaming removes the fixed-station requirement. |
| Capabilities | `lblRoles`, `chkAdmin`, `chkReceivePost`, `chkReceiveView`, `chkShipPost`, `chkProdPost`, `chkInboxProcess` | Assigns Admin maintenance, Receiving post/view, Shipping post, Production post, and inbox-processor capabilities. |
| Record actions | `btnClear`, `btnSave`, `btnDeactivate`, `btnDelete` | Clears the editor, creates/updates a user, deactivates the selected user, or deletes it through the guarded action. |
| Exit | `btnClose` | Closes the form. |

### 4.5 `frmCreateWarehouse` — Create Warehouse

Designer-backed controls:

| Control | Type / displayed text | Purpose |
|---|---|---|
| `lblIntro` | Intro label | Explains greenfield warehouse creation and initial publication. |
| `txtWarehouseId` | Text box — Warehouse ID | Required stable warehouse identifier. |
| `txtWarehouseName` | Text box — Warehouse Name | Required display name. |
| `txtStationId` | Text box — Station ID | Creates the initial station, defaulting to the Windows computer name. |
| `txtAdminUser` | Text box — Admin User | Creates/scopes the initial admin user. |
| `txtPathLocal` | Text box — Local Path | Target warehouse hub/runtime path. |
| `txtPathSharePoint` | Text box — SharePoint Path | Locally synced invSys SharePoint root. |
| `chkPublishInitial` | Check box — Publish initial artifacts to SharePoint | Enables initial discovery/artifact publication. |
| `lblSummary` | Wrapped status label | Shows validation, bootstrap, publication, and generated-workbook results. |
| `btnOK` | Button — **Create**, **Retry Publish**, or **Close** | Advances creation/retry/completion according to form state. |
| `btnCancel` | Button — **Cancel** or **Close** | Cancels before creation or closes after completion. |
| `lblWarehouseIdError`, `lblWarehouseNameError`, `lblStationIdError`, `lblAdminUserError`, `lblPathLocalError`, `lblPathSharePointError` | Inline error labels | Show validation errors beside their fields. |
| `lblWarehouseIdCaption`, `lblWarehouseNameCaption`, `lblStationIdCaption`, `lblAdminUserCaption`, `lblPathLocalCaption`, `lblPathSharePointCaption` | Field labels | Identify the six input fields. |

Runtime-added controls:

| Control | Displayed text | Purpose |
|---|---|---|
| `btnHubPathHelperRuntime` | **Browse...** | Browses for the NAS hub/runtime folder. |
| `btnSharePointHelperRuntime` | **Find...** | Detects or browses for the locally synced SharePoint root. |
| `btnOpenReceivingRuntime` | **Open Workbook** | Opens the generated station-local Receiving workbook after successful creation. |
| `cboWarehousePurpose` | **Operational** / **Training** | Closed choice for a new warehouse; existing-runtime publication uses saved identity. |
| `btnPublishExisting` | **Publish Existing Warehouse** | Publishes an existing selected runtime under the newly captured source Admin session, without creating it again. |

The publish-only action ignores the new-warehouse identity fields. A denied retry
retains the confirmed local creation and instructs the operator to reopen Create
Warehouse. Successful reopened publication shows **Initial publication complete.**
The186-point footer button is anchored left/bottom; Create/Retry/Close and Cancel
remain separated at minimum and expanded sizes. Programmatic handler/layout and
visible capture proof is recorded above; native folder-helper acceptance remains open.

### 4.6 `frmReAuthGate` — Re-Authenticate

| Control | Type / displayed text | Purpose |
|---|---|---|
| `lblPrompt` | Label | Explains that credentials must be re-entered. |
| `lblAdminUserCaption`, `lblAdminUserValue` | Labels — Admin user | Identify and show the user being re-authenticated. |
| `lblRoleCaption`, `lblRoleValue` | Labels — Role | Identify and show the required role/capability context. |
| `lblPasswordCaption`, `txtPassword` | Label and masked text box — Password | Accept the re-authentication secret. |
| `lblError` | Error label | Displays failed validation/authentication. |
| `btnOK` | Button — **OK** | Attempts re-authentication. |
| `btnCancel` | Button — **Cancel** | Cancels the guarded action. |

### 4.7 `frmRetireMigrateWarehouse` — Retire / Migrate Warehouse

| Area | Controls | Purpose |
|---|---|---|
| Title/instructions | `lblTitle`, `lblSelectionIntro` | Explains source warehouse, operation mode, and archive settings. |
| Runtime root | `lblWarehouseRootRuntime`, `txtWarehouseRootPathRuntime`, `btnWarehouseRootBrowseRuntime`, `btnWarehouseRootRefreshRuntime`, `lblWarehouseRootErrorRuntime` | Selects/scans the NAS hub or warehouse runtime root and reports errors. |
| NAS credentials | `lblNasUserRuntime`, `txtNasUserRuntime`, `lblNasPasswordRuntime`, `txtNasPasswordRuntime`, `btnNasConnectRuntime` | Connects the current Windows session to the selected NAS root. |
| Discovered warehouses | `lblFoundWarehousesRuntime`, `lstSourceWarehousesRuntime` | Lists WarehouseId and folder for discovered runtimes. |
| Source/target | `lblSourceWarehouse`, `cmbSourceWarehouse`, `lblSourceWarehouseError`, `lblTargetWarehouse`, `cmbTargetWarehouse`, `lblTargetWarehouseError` | Chooses the source warehouse and optional migration target. |
| Mode frame | `fraMode` | Contains the operation-mode options. |
| Active mode options | `optArchiveOnlyRuntime`, `optArchiveRetireRuntime`, `optArchiveMigrateRuntime`, `optArchiveRetireDeleteRuntime` | Select archive-only, retire/archive, migrate inventory, or irreversible retire/archive/delete behavior. |
| Hidden designer mode options | `optArchiveOnly`, `optArchiveMigrate`, `optArchiveRetire`, `optArchiveRetireDelete` | Legacy designer controls hidden in favor of the runtime option controls. |
| Archive destination | `lblArchiveDestPath`, `txtArchiveDestPath`, `btnArchiveDestBrowseRuntime`, `lblArchiveDestPathError` | Selects and validates the output archive path. |
| Publication/re-auth | `chkPublishTombstone`, `lblReAuthError`, `lblDeleteWarning` | Enables tombstone publication and shows re-auth/deletion warnings. |
| Confirmation panel | `fraConfirm`, `lblConfirmIntro`, `lblConfirmSummary`, `chkConfirmAction`, `lblConfirmError` | Presents the exact action and requires confirmation for destructive work. |
| Result panel | `fraResult`, `lblResultSummary` | Displays the final result. |
| Navigation | `btnBack`, `btnCancel`, `btnOK` | Goes back, cancels, advances/executes, or closes according to the active panel. |

### 4.8 `frmSeedInventory` — Demo Inventory

| Control | Type / displayed text | Purpose |
|---|---|---|
| `lblTitle` | Label — Demo inventory for which warehouse? | Explains the target choice. |
| `lblWarehouse`, `cmbWarehouse` | Label and combo box — Warehouse | Lists valid current target options and retains WarehouseId/station/root/status metadata. |
| `lblStation`, `txtStation` | Label and locked text box — Station | Shows the Windows computer name used automatically as station identity. |
| `lblUser`, `txtUser` | Label and text box — Admin user | Supplies the invSys user for the seed event. |
| `lblRoot`, `lblRootValue` | Labels — Runtime root | Shows the selected runtime root. |
| `lblDemoDataSet`, `cboDemoDataSet` | Label and combo box — Data set | Selects **R1 Workflow Kit (built-in)** or any CSV stored in the selected warehouse's managed data-set library. Uploaded definitions remain selectable on later launches. |
| `lblStatus` | Status label | Shows target readiness, validation, or inbox-repair result. |
| `btnRepairInboxes` | Button — **Repair Inboxes** | Ensures Receiving, Shipping, and Production inboxes exist for the station. |
| `btnSeedDemoInventory` | Button — **Seed Demo Inventory** | Applies the selected data set. Repeated application skips active item/location/condition groups, while missing or depleted groups receive new keys. |
| `btnDeleteDemoInventory` | Button — **Delete Demo Inventory** | After confirmation, depletes active `DEMO-` entities through exact-`System_Key` adjustment events; canonical history is retained. |
| `btnUploadDemoInventory` | Button — **Upload Data Set** | Chooses and validates a CSV, then copies it into the selected warehouse's `admin\demo-inventory-data-sets` library. Upload does not add inventory; reopen the form, select the stored definition, and click Seed. A same-named definition is rejected rather than overwritten. |
| `btnDeleteDemoDataSet` | Button — **Delete Data Set** | After confirmation, deletes only the selected uploaded CSV definition. It does not reverse or alter inventory already seeded from that definition. The built-in R1 kit is protected and cannot be deleted. |

Uploaded CSVs require `ITEM_CODE`, `ITEM`, `QTY`, `UOM`, and `LOCATION`.
`CONDITION`, `DESCRIPTION`, `CATEGORY`, and `VENDOR` are optional. Every item
code must begin `DEMO-`, quantities must be positive, required cells must be
complete, and duplicate item/location/condition groups are rejected before
anything is queued.

The two delete controls have deliberately different authority. **Delete Demo
Inventory** depletes active demo stock through audited inventory events but
retains canonical history and all data-set definitions. **Delete Data Set**
removes an uploaded CSV definition but leaves previously seeded stock and
inventory history unchanged.

Current acceptance status: the public Admin action contract is GREEN for
built-in selection, persistent uploaded-definition selection, repeated
idempotent seed, exact-key inventory depletion, uploaded-definition deletion,
R1 deletion rejection, selected CSV seed, repeated CSV seed, invalid-file
rejection, and canceled deletion. The
isolated packaged Receiving/Production/Box Maker/Shipping full chain is GREEN;
visible dedicated-NAS acceptance of the revised form remains required.

### 4.9 `frmSetupTesterStation` — Test Environment Setup

This is an Admin-only isolated test-environment provisioner, not the normal
station identity mechanism and not merely a diagnostics runner. It is retained
because it creates and cleans up disposable warehouse/operator fixtures used by
packaged regression tests. The form reuses the Create Warehouse designer blob. It hides all designer
controls first, then selectively reuses fields and adds new prompt/actions. Its
saved and runtime captions both read **Test Environment Setup**.

Under approved D8-TESTER-01, the form retains its original source workbook/session.
Headless Core owns Setup and Delete, source Admin checks and the versioned ownership
receipt. Reopened or different-Admin access requires fresh authority through the
receipt's source warehouse. Unmarked/nonempty/conflicting destinations and borrowed
open workbooks refuse; unknown files survive cleanup. Failed partial cleanup retains
ownership for retry. Default and enlarged layouts keep Find and both Close buttons
accessible after success. Implementation qualification is tracked at the top of this catalog.

D18 catalog42 records the Ribbon opening and these deliberate handlers under
`ADMIN_TESTER_`: OPEN, SETUP, DELETE, OPEN_WORKBOOK, BROWSE_HUB, FIND_SHAREPOINT,
and CLOSE. Both buttons labeled Close and window close produce one dismissal
observation. Entry values, typing, defaults and layout events are excluded.
Setup/Delete completion comes from Core; guide conclusions retain the original
source context and never imply inventory application or replay eligibility.

Visible input mapping:

| Prompt/control | Reused or runtime input | Purpose |
|---|---|---|
| `lblUserIdPrompt` | `txtAdminUser` | Tester invSys UserId. |
| `lblPinPrompt` | `txtWarehouseName` | PIN input; the reused field is masked. |
| `lblConfirmPinPrompt` | `txtConfirmPinRuntime` | Confirms the PIN; masked. |
| `lblWarehousePrompt` | `txtWarehouseId` | Tester warehouse identifier. |
| `lblStationPrompt` | `txtStationId` | Test station identifier; ordinary workflows use the Windows computer name. |
| `lblPathLocalPrompt` | `txtPathLocal` | Exact empty or receipt-owned disposable runtime root. |
| `lblSharePointPrompt` | `txtPathSharePoint` | Optional empty or receipt-owned publication root. |

Other visible controls:

| Control | Displayed text | Purpose |
|---|---|---|
| `lblAdminUserError`, `lblWarehouseNameError`, `lblConfirmPinErrorRuntime`, `lblWarehouseIdError`, `lblStationIdError`, `lblPathLocalError`, `lblPathSharePointError` | Inline errors | Report validation errors for the mapped fields. |
| `lblSummary` | Status label | Fixed setup/delete/open outcomes; entered values and raw nested reports are excluded. |
| `btnHubPathHelperRuntime` | **Find...** | Browses for the NAS hub. |
| `btnSharePointHelperRuntime` | **Find...** | Detects or browses for the SharePoint root. |
| `btnDeleteGeneratedRuntime` | **Delete Generated** | Requires confirmation, fresh captured-source authority and a matching receipt; deletes only allowlisted owned artifacts. |
| `btnOpenReceivingRuntime` | **Open Workbook** | Appears after success and opens the generated Receiving workbook. |
| `btnOK` | **Setup** or **Close** | Runs setup, then becomes Close. |
| `btnCancel` | **Close** | Closes the form. |

Hidden but still present from the shared designer blob:
`lblIntro`, all six original `*Caption` labels, `chkPublishInitial`, and the
unused original layout positions. They are not part of the visible tester
workflow.

### 4.10 Reviewed Admin cleanup

Reachability showed that `frmAdminControls`, `frmAdminEmail`, `frmEditUser`,
`ufAdminItemSearch`, and `ufDynItemSearchTemplate` had no current public
launcher or useful deployed control surface. They were removed before the
package rebuild. The nine active Admin forms above are the Release 1 set.

## 5. Core forms

### 5.1 `frmSignIn` — invSys Sign In

The form authenticates only against the current committed warehouse target.
Changing warehouse, station, or runtime root signs out the prior session so a
credential can never be silently checked against the previously selected
warehouse. The target line must show the selected Warehouse ID and this
computer's Windows name before the user enters the warehouse-specific
credential.

The ribbon entry is explicitly labeled **invSys Sign In** while signed out and
**invSys Sign Out** while signed in. invSys Sign Out clears only the invSys
identity/capability session so another user can sign in without repeating the
server credential. A disconnected invSys Sign In action does not reopen this
form; it tells the operator to use **Server Sign In** first.

| Control | Type / displayed text | Purpose |
|---|---|---|
| `lblTitle` | Label — Sign in to invSys | Form heading. |
| `lblTarget` | Context label | Shows selected warehouse and station or that no server is connected. |
| `lblStatus` | Status label | Shows authentication guidance/errors. |
| `lblUser`, `txtUser` | Label and text box — User ID | Accepts the invSys user ID. |
| `lblSecret`, `txtSecret` | Label and masked text box — PIN/password | Accepts the invSys credential. |
| `btnOK` | Button — **Sign In** | Authenticates against the selected warehouse Auth workbook. |
| `btnCancel` | Button — **Cancel** | Cancels sign-in. |

### 5.2 `frmWarehouseConnection` — Connect Warehouse Storage

| Area | Controls | Purpose |
|---|---|---|
| Heading/status | `lblTitle`, `lblStatus` | Shows **Connect Warehouse Storage** and connection guidance/results. |
| Root | `lblRoot`, `txtRoot`, `btnScan` | Accepts and scans a NAS/server warehouse root. |
| Credentials | `lblUser`, `txtUser`, `lblPassword`, `txtPassword`, `btnConnect` | Connects the Windows session to the server; password is masked. |
| Station | `lblStation`, locked `txtStation`, `lblStationHelp` | Shows the Windows computer name. The role contract still decides whether a station inbox is required; the user does not choose a bespoke station. |
| Targets | `lblTargets`, `lstTargets` | Lists discovered warehouse runtimes and their readiness. |
| Confirmation | `btnOK`, `btnCancel` | Selects the highlighted target or cancels. |

The Operations **Send To** selector and this form share the same target-binding
contract. If the selected warehouse still contains only a legacy station such
as `S1`, selecting it may add this computer's Windows name to station config
after the warehouse Auth workbook validates. Arbitrary typed or stale station
names are still rejected. The selected target is committed only after all
validation succeeds; a failure reports the attempted target and explicitly
states that the prior current target remains unchanged.

Automated 2026-08-17 evidence is GREEN for the exact ribbon action path,
current-computer enrollment, cross-target sign-out, authentication binding, and
two clean dedicated-NAS sessions against `WHT7025AE` / `X1-PRO-AI`. The visible
operator sign-in with the user's existing warehouse credential remains the next
acceptance action.

The separate server control reads **Server Sign In** while disconnected and
**Server Sign Out** while connected. Server Sign Out also clears invSys
authentication and the selected target, disconnects the Windows SMB session,
returns both controls to their Sign In labels, and leaves capability-gated
operator buttons disabled. Selecting a warehouse through **Send To** now forces
Excel to requery the deployed Operations dropdown and server/access labels
immediately; opening Runtime Context is not required to refresh them.

**Slice 4bi onboarding contract — approved, implementation in progress:** On a
new Windows/Office profile with no remembered NAS root, an explicit Operations
**Server Sign In** opens this same form; it is not an Admin-only recovery.
The operator enters an authorized UNC root and clicks **Scan** when Windows is
already connected to the NAS, or supplies a server account only through the
masked **Connect** action when Windows credentials are needed. The operator
then selects a listed runtime and clicks **OK**. This remembers only the
validated root/target in the current profile. It neither creates nor repairs a
warehouse, grants an invSys role, or signs in the invSys user; after success,
the normal **invSys Sign In** action remains required. On later use, a usable
remembered root remains non-modal. The form must not persist the password or
display a Windows/NAS account as the invSys user.

### 5.3 Dynamic item-search window (`cDynItemSearch`)

The controller adds the following four controls to the clean Core-owned
`frmItemSearch` runtime canvas. Callers select a role profile rather than a
role-named form:

| Control | Type | Purpose |
|---|---|---|
| `txtSearch` | Text box | Filters the loaded role/mode-specific list. |
| `chkShippable` | Check box — **Shipping items only** or **Shippable only** | Restricts results for Shipping/component modes. |
| `lst` | Multi-column list box | Displays search results; selection/double-click/keyboard behavior routes the chosen item. |
| `txtDesc` | Read-only multiline text box | Displays description/details for the current result. |

The form caption varies by context: Receiving, Shipping, Production, Admin,
Production Ingredient, Production Palette Item, Production Recipe, or Shipping
Component Search.

### 5.4 Shared runtime canvas

`frmItemSearch` intentionally contains no designer controls or legacy event
code. `cDynItemSearch` owns all controls, search behavior, result routing, and
role-profile wording. This is the only Release 1 item-search form component.

## 6. Operations forms

### 6.1 `frmInventoryViewer` — Inventory levels and events

Ribbon entry: Operations > Overview > **Inventory Viewer**. It is visible
without a role capability restriction, while its action requires a signed-in
invSys session and selected warehouse.

**Slice 4bc control amendment:** The displayed ribbon/form name is **Viewer**.
`tabsInventoryViewer` has **Inventory**, **Events**, and **ListBox->Table**.
The third page exposes `lblExportListBox` -- **ListBox name**,
`txtExportListBox`, and `btnExportListBox` -- **Export ListBox to Table**. The
operator enters a declared name of an open Viewer/Receiving/Production/
Shipping/Boxing list box. The action writes only that list's currently
displayed headings and values to a new worksheet table. Hidden/internal columns,
authority refresh/process/write, and export of a declared Admin list without
Administrator authentication are prohibited. Events headings use the list's
calculated column geometry and remain readable/aligned during resize.

| Control | Type / displayed text | Purpose |
|---|---|---|
| `tabsInventoryViewer` | Tabs — **Inventory**, **Events** | Switches between the current inventory-level projection and the read-only event/activity projection. |
| `lblTitle` | Label — **Current inventory levels** | Identifies the read-only overview. |
| `btnRefresh` | Button — **Refresh** | Reads the current published inventory snapshot or Events projection; it does not process or alter authority workbooks. |
| `btnSettings` | Button — **Settings** | Opens or reuses Operations Event Tracking Settings in the Viewer's captured session/warehouse context. Preserves the selected Viewer tab, search, selection and loaded projection. |
| `btnEventsPrevious`, `btnEventsNext` | Buttons — **Previous**, **Next**; pending | Navigate 100 matching source-event groups per page using the loaded projection. Disabled at their respective boundaries; captured-context validation remains required. |
| `lblEventPage` | Page / matching-record count; pending | Identifies the current page and matching group count. Coverage/publication limits remain separately visible; no line count is substituted for a complete-group count. |
| `lblEventsView`, `cboEventsView` | **View** — Operator actions / All published events; candidate | Defaults to Operator actions. All published events includes internal SHIP_RESERVE as Inventory Reserved, never an invented Hold. |
| `lblEventsFamily`, `cboEventsFamily` | **Event family** — All families; candidate | Filters complete loaded groups by a contributing line's family. Choices come only from the policy-permitted projection. |
| `lblEventsSource`, `cboEventsSource` | **Source** — All sources; candidate | Displays Inventory, Designs, User activity, Box designs and Held shipments when supplied by the loaded projection. |
| `lblEventsOutcome`, `cboEventsOutcome` | **Recorded outcome** — All outcomes; candidate | Matches a recorded outcome while retaining all attempt/result lines. Unavailable means no supplied outcome; this selector never asserts a sequence conclusion. |
| `btnStartRecording` | **Start Recording**; candidate | Any captured signed-in Viewer user may start when capture policy enables it. Active status requires a durable Start entry. It does not grant task or guide-maintenance permission. |
| `btnStopRecording` | **Stop Recording**; candidate | Enabled during capture and while a manual review is pending. Opens the frozen review. Save recording commits the closing evidence. Stopped never means Conclusion observed. |
| `btnCancelRecording` | **Cancel Recording**; opens discard confirmation | Closes the current run as cancelled without undoing work or erasing observations. |
| `lblRecordingStatus` | Recording status / counter; candidate | Shows capture off, active count out of256, stopped, cancelled, incomplete/save failure or Partial: action limit reached. The Events-only row sits below selectors and above event headers; Inventory list space is preserved. |
| `lblSearch`, `txtSearch` | Label and text box — **Search** | Filters the already loaded rows locally across all visible columns. |
| `lblHeaders` | Header label | Inventory identifies Item Code, Item, UOM, Quantity, Location, and Condition. Events identifies Date, Event, Reference, Item, Qty, UOM, Location, Condition, User, and Details. |
| `lstInventory` | Six- or ten-column list box | Inventory displays active managed levels aggregated by item code, item, UOM, location, and condition, including active zero-quantity items created before stock arrives or is produced; retired items remain omitted. Events currently displays Receipts, Returns, Dumps, Box Made/Unboxed, Shipped, **Remove** (the `SHIP_RELEASE` action that returns locked inventory to warehouse availability), **Inventory Adjustment** (including audited Admin item retirement), current Box Designs, and current Held Shipments. Slice 4x adds Production Input Consumed and Production Output Created after packaged GREEN. Both views are read-only. |
| `lblStatus` | Status/freshness label | Shows row count/read time, **Stale** after failed Events Refresh with retained rows, or **Unavailable** when no Events content can be retained. Search preserves the Stale notice. Session/target changes clear loaded content and direct the user to reopen Viewer. |
| `btnClose` | Button — **Close** | Closes the Viewer without affecting an operator workbook. |

The modeless form is reused on repeated launch. It is resizable: Search,
headers, list, and status expand or reposition through the shared Operations
anchor manager while remaining readable.
The four Events selectors are session-only, combine with Search and the last
successfully refreshed date range, and reset paging to the first match. They do
not read authority or publish. Their optional activity registration remains
pending under4be.1; automatic population/rendering is excluded from user input.
Hidden Events navigation must preserve Inventory's accepted list area. Candidate
behavior/geometry checks are not visible operator acceptance.

### 6.2 `frmEventTrackingSettings` — Operations personal settings

Entry: Viewer > **Settings**, without an Admin package or ADMIN_MAINT capability.
The Operations-owned modeless form captures its parent context. Repeated opens
retain staging; another session cannot retarget the open instance. Close discards
unsaved choices, and closing Viewer closes its Settings. The real Save handler,
role/context guards and native layout pass in the 187-check packaged suite.

| Control | Display / purpose |
|---|---|
| `mpOperationsSettings` | **Event Tracking** tab. |
| `lblPreferenceScope` | Identifies the warehouse scope of the user's personal choice. |
| `lblReadOnlyPolicy`, `lblPolicyColumn1` through `lblPolicyColumn6`, `lstReadOnlyTrackingPolicy` | Read-only policy version/default status and operation/control collection, Viewer visibility, sequence eligibility and availability. Headers use the list's column widths; the operation column is 140 points to avoid clipping. Version zero displays **Built-in defaults**. The internal control identity column is hidden. |
| `lblRequiredCollection` | Required canonical/audit collection stays enabled; navigation requires capture and explicit recording. |
| `lblPreferredView`, `cmbPreferredActionPathView` | **Preferred Action Path view**: Use warehouse default, How-To, Diagnostic, Compare both. Selection stages a personal choice. |
| `lblEffectiveView`, `lblDiagnosticEvidence` | Effective view with policy version and evidence availability from the same validated Core policy read. |
| `btnSaveMyPreference` | **Save My Preference**: personal local storage only, subject to captured-context validation; no warehouse write authority. |
| `btnResetMyPreference` | **Reset to Default** stages Use warehouse default. |
| `btnReloadMyPreference` | **Reload** restores the saved personal choice and current read-only policy. |
| `lblPreferenceStatus` | Staging, read/save result, or fixed context/unavailability feedback. |
| `btnClose` | **Close** discards staging and releases this Settings instance. |

Default/minimum size is 744 × 640 points; the policy list grows with the form,
personal controls remain below it, and Close remains at the lower right. Packaged
geometry/capture and context/role evidence are tracked in the Settings results.
Activity coverage of these discovered controls remains pending under D18.

### 6.3 `frmEventDetail` — Selected event and contributing lines

Entry: select a line in Viewer > **Events**. The Operations-owned modeless form
reuses its captured instance and closes with Viewer. It groups the loaded lines
by exact owning source/EventID within the captured warehouse. Filtering the main
list does not discard contributing detail. Repeated System_Key values remain
separate lines; quantities and unlike units are never combined. Legacy blank
identities remain Unavailable and are not grouped together.

| Control | Display / purpose |
|---|---|
| `lblDetailProfile` | Loaded profile version and built-in/default/read status. |
| `lblDetailLines` | **Contributing lines - select a line to inspect its fields**. Isolated RED/GREEN, regression/layout and assisted full-chain evidence verified; human/deployed acceptance remains open. |
| `lstEventLines` | User activity uses original published fixed caption + ` - ` + recorded outcome, with Unavailable for missing values. Other lines keep exact System_Key labels, retaining repeats. Key accessors and cached selection remain unchanged, without another projection/profile read. Isolated regression and visible evidence verified; human/deployed acceptance remains open. |
| `lblDetailFields` | **Permitted event and selected-line fields**. |
| `lstEventFields` | Read-only caption/value list following the saved profile's enabled fields and order. Approved 2026-09-24: `Locked=False` is implemented solely for selection and native scrolling; values remain non-editable. Required identity, source, time provenance, coverage, uncertainty and guidance remain visible. Complete permitted single-line text is reachable using native horizontal scrolling when wider than the viewport, with minimum/larger/maximized/restored geometry protected. Fresh RED 43 PASS / one expected movement FAIL; GREEN 44/44 with four reviewed captures, unchanged values/source bytes and a native typing preservation check. Broader candidate and human acceptance remain open. Separate multiline native/visible evidence is now recorded below. Scrolling remains excluded window mechanics. Raw Note and unknown user columns are excluded. |
| `lblDetailMultiline` | **Multiline fields for selected line** labels the area beneath the existing field list. Packaged size-state geometry and scoped visible evidence are GREEN. |
| `fraDetailMultiline` | Read-only caption/value Labels for permitted multiline fields, following the existing line selection and loaded-profile order. An empty area states **No multiline fields for this line.** Native horizontal/vertical scrolling reaches the last of multiple fields and the wide last line; 88/88 focused checks and 14 reviewed principal images establish scoped automated acceptance. Exact original strings remain in the list/projection, while CRLF/LF/CR are interpreted as display line breaks. Profile-hidden fields stay excluded; sign-out and target invalidation clear retained labels and scroll positions. No editor, authority read/write or activity is introduced. Human acceptance remains open. |
| `lblDetailStatus` | Read-only line count or fixed context-loss guidance; field freshness identifies retained Stale data after failed Refresh. |
| `btnClose` | **Close** releases the detail instance without changing source workbooks. |

Original-value preservation is additionally protected by the 2026-09-24 packaged
56/56 gate (after 52 PASS / four expected FAIL): literal escape sequences and
actual line breaks/tabs/Unicode remain exact in this list for Operations and
Admin. The decoder fix does not establish complete multiline visual readability.
See [original-text evidence](../../../invSys_fork/tests/integration/plan022_slice4be_original_text_results.md).

Default/minimum size is 820 × 640 points. The line selector stretches horizontally;
the field list grows with the form and Close stays at the lower right. Packaged
default/larger/restore and native maximize/restore geometry pass. Context loss
clears retained detail on selection or layout; repeated invalidation is safe.
The current-state Box Design/Held Shipment supplements explicitly retain their
current-state classification and unavailable historical identity/outcome fields.
These discovered controls still require D18 activity-catalog instrumentation.
Automated captures are not human acceptance or proof of complete publication.

## 7. Receiving forms

### 7.1 `frmReceiving` — Receiving, outbound disposition, and Purchasing stub

| Area | Controls | Purpose |
|---|---|---|
| Tabs | `tabsReceiving` — **Receiving**, **Returns**, **Purchasing** | Switches between ordinary receipts, outbound inventory disposition, and the reserved Purchasing page. Receiving and Returns share one captured-workbook staging surface; Purchasing has no write action. |
| Receipt identity | `lblReceiptId`, `txtReceiptId` | Shows a generated, locked receipt ID. |
| Reference | `lblRef`, `txtRef` | Accepts PO/BOL reference text on Receiving or a Disposition Ref on Returns. |
| History filter | `lblSearch`, `txtSearch` | Filters Receiving Entries History as the user types. |
| Managed item search | `lblItemSearch`, `txtItemSearch`, `lblReceiveItemsTitle`, `lblReceiveItemsHeader`, `lstReceiveItems` | Filters and displays exactly ten visible result columns: Code, Item, UOM, Available, Location, blank **Capacity (coming later)**, Lot, Condition, Description, and Vendor. Capacity is an inert future-work stub. The representative exact `System_Key` is stored outside the ListBox in a row-aligned internal map, so identity remains available to the action handlers without exceeding the MSForms ten-column `.List` limit. The Condition column is visible on both Receiving and Returns. Rows with the same item code/UOM/location/lot/condition are aggregated and nonpositive totals are hidden. Receiving uses the hidden representative key for catalog lookup and creates a new durable inventory key. Returns uses the selection to allocate the requested quantity deterministically across the exact existing `System_Key` entities represented by that row. The header is single-line and cannot wrap over the list. |
| Quantity | `lblQty`, `txtQty` | Accepts quantity for the selected item; defaults to 1. |
| Receipt condition | `lblCondition`, `cboCondition` | Establishes physical condition at receipt-line creation. Defaults to `GOOD`; R1 choices are `GOOD`, `BAD`, `DAMAGED`, `EXPIRED`, and `REJECTED`. On Returns it is selection-backed and locked so a disposition cannot silently cross a Condition bucket. Condition is not edited in Inventory Viewer. |
| Receipt/disposition attributes | `lblReceiveLocation`, `txtReceiveLocation`, `lblLotNumber`, `txtLotNumber` | Receiving requires a location and accepts an optional lot; the operator may edit both before staging. On Returns the selected source location and lot are locked so the action preserves the exact inventory boundary. Lot is a traceability grouping, not identity or condition. |
| Disposition type | `lblDisposition`, `cboDisposition` | Visible and required only on Returns. Offers `RETURN` for goods sent out to a vendor/other party and `DUMP` for goods discarded; defaults to `RETURN`. Both reduce on-hand inventory. |
| Disposition reason | `lblReturnReason`, `txtReturnReason` | Visible and required only on Returns. Records why the selected inventory is being returned or dumped. |
| Top actions | `btnRefresh`, `btnAdd` | Reloads views or stages the selected item/quantity. The add button reads **Add Selected** on Receiving and **Add Disposition** on Returns. Both ordinary receipt staging and disposition allocation execute their complete tally/aggregate transaction with Excel events isolated, restore the caller's prior event state, and report the failing stage, error number, source, and description if Excel rejects a write. |
| Receiving/Return history | `lblInventoryTitle`, `lblInventoryHeader`, `lstInventory` | Displays a ten-column `ReceivedLog` projection: date, receipt type, reference, item, quantity, UOM, location, lot, condition, and return reason. The title is **Receiving Entries History** on Receiving and **Return Entries History** on Returns. Full user/vendor/code/`System_Key`/`EventId` evidence remains in the workbook log. |
| Staged receipt/return | `lblStagedTitle`, `lblStagedHeader`, `lstStaged` | Displays the ten-column local tally projection: reference, type, item, quantity, UOM, location, lot, vendor, condition, and return reason. The title is **Received Tally** on Receiving and **Return Tally** on Returns. This table, not the aggregate view, is the posting authority; every line retains its separate immutable `System_Key`, item code, source key, event ID, and workflow state. |
| Aggregate view | `lblAggregateTitle`, `lblAggregateHeader`, `lstAggregate` | Displays **Aggregate Received** or **Aggregate Returns**. It rebuilds from every tally row, groups by receipt type, item code, UOM, location, lot, and Condition, sums quantity, and concatenates distinct PO/BOL/return references in first-seen order. Different Conditions remain on separate rows. Return reasons are likewise concatenated for display. The aggregate is read-only and never collapses the separately keyed posting lines. |
| Aggregate reference detail | `lblAggregateReferences`, `txtAggregateReferences` — **Selected references** | Shows the complete concatenated PO/BOL/return reference for the selected aggregate row in a locked, wrapped, vertically scrollable box. This is the supported readable alternative to variable-height ListBox rows, which MSForms does not provide. It clears with the aggregate/staging surface. |
| Write actions | `btnConfirm`, `btnClear` | **Confirm Writes** queues ordinary receipts as `RECEIVE`, preserving the durable `System_Key` generated once by the owning Add Selected staging boundary. On Returns the button reads **Confirm Dispositions** and queues distinct `RETURN` or `DUMP` events against the staged existing keys; the Domain applies the positive action quantity as a negative exact-entity delta and rejects overdraw. **Clear** clears local staging. Multi-line confirmation batches queue and persistence work by safe workbook/artifact phase, so save cycles do not grow once per row. The real confirmation handler remains inside the shared quiet-UI boundary for queue, processor, refresh, and cleanup work, then restores the prior Excel UI/event/calculation state. A successful confirmation appends one `Persistence summary:` line to `txtStatus`; the processor remains the only snapshot writer. |
| Status/exit | `txtStatus`, `btnClose` | Shows multiline action, error, and consolidated persistence status and closes the form. Excel-native save-progress windows, if any, are separate Office UI and are not duplicated as invSys dialogs. |
| Purchasing placeholder | `lblPurchasingStub` | States that Purchasing is not operational and exposes no purchasing write action. |

### 7.2 Reviewed Receiving cleanup

`frmReceivingSavedList`, `ufReceivingItemSearch`, and
`ufDynItemSearchTemplate` were unreachable empty shells and are removed. The
intentional Purchasing stub remains inside the active `frmReceiving` because
the reviewed Release 1 workflow reserves Purchasing there.

Healthy invSys sign-in reads existing valid Config/Auth workbooks without
normalizing or saving them. Schema repair still occurs when a required table or
header is genuinely missing. This keeps the necessary repair path while
removing the repeated Saving notices caused by unchanged read-only loads.

## 8. Production forms

### 8.1 `frmProduction` — shared role form

| Control | Type | Purpose |
|---|---|---|
| `mpProduction` | MultiPage | Five pages: **Process Designer**, **Recipe Designer**, **Ingredients Assignment**, **Production Run - List**, and experimental **Production Run - Tree**. |
| `txtProductionStatus` | Locked multiline text box | Shows bound workbook, inventory/design authority, validation, action, and consolidated persistence status. |
| `btnProductionClose` | Button — **Close** | Closes the Production form. |

### 8.2 Process Designer and Recipe Designer

#### Process Designer

| Control group | Required displayed controls/actions | Purpose |
|---|---|---|
| Saved Processes | header-backed `lstProcesses`; `btnProcessRefresh`, `btnProcessNew`, `btnProcessLoad` -- **View Process**, `btnProcessReuse` -- **Edit as New Version** | Lists **ID / Version / Process / Status**. View loads an immutable saved version for reference. Edit as New Version loads its complete definition into the next generated DRAFT version and rebases retained Output Design Versions without rewriting the selected version. |

The Saved Processes command row retains a clear vertical gap below its list at
the minimum form size; its buttons must not overlap the list's rendered border.
| Process identity | `txtProcessName`, locked `txtProcessId`, locked `txtProcessVersion`, `txtProcessDescription` | Edits the versioned Process header. invSys allocates the next available three-character Base-36 ID and version; the operator does not type either identity. |
| Worksheet workbench | `btnProcessWorksheetCreate` -- **Send Process to Sheet**; `btnProcessWorksheetRetrieve` -- **Retrieve Selected Process**; `btnProcessWorksheetAddAlternative` -- **Add Acceptable Item** | Sends the current new/editable Process to uniquely named Process tables in the exact captured `Production.Operator.xlsm`. Existing immutable definitions first advance to the next generated version. Add appends one numbered managed-item/hidden-SKU pair. Retrieve accepts one table or Ctrl+click across several, validates all before submission, and removes each table only after confirmed DRAFT save; a final workbook-save failure may leave local deletion. Catalog22 records local STAGED for Send/Add, all-selected CONFIRMED or partial FAILED for Retrieve, with exact Designs references and initial/post-yield binding guards. Focused595, worksheet107, picker115 and independent paths139 GREEN; broader acceptance remains pending. |
| Requirements | header-backed `lstProcessRequirements`; locked `txtRequirementId`, `txtRequirementName`, `txtRequirementQty`, `txtRequirementPercent`, `txtRequirementYieldBasis`, `txtRequirementUom`; `btnProcessRequirementAdd`, `btnProcessRequirementUpdate`, `btnProcessRequirementRemove`, `btnProcessRequirementUp`, `btnProcessRequirementDown` | Defines typed external/upstream input requirements under **ID / Requirement / Qty / % / Batch basis / UOM**. IDs are generated Base-36 values. Worksheet input rows calculate basis and percent within each normalized-UOM group, so unlike groups may coexist without implicit conversion. |
| Outputs | header-backed `lstProcessOutputs`; locked `txtProcessOutputId`, `txtProcessOutputDesignId`, `txtProcessOutputDesignVersion`; `txtProcessOutputName`, `txtProcessOutputQty`, `txtProcessOutputPercent`, `txtProcessOutputYieldBasis`; catalog-dropdown `cmbProcessOutputUom`; hidden/internal `txtProcessOutputItemCode`; `btnProcessOutputAdd`, `btnProcessOutputUpdate`, `btnProcessOutputRemove`, `btnProcessOutputUp`, `btnProcessOutputDown` | Defines one or more output designs in one compact row under **ID / Output / Design / Ver / Output Qty / Yield % / Yield basis / UOM**. The hidden SKU reserves no visible gap. Quantity-defined outputs default to Yield %=100 and Yield basis=Output Qty; explicit percentage/basis values survive Update/save/reload. Output and Design identities are generated. UOM is selected from Settings' Recipe UOM Catalog. A managed output item is picker-selected and its SKU is retained internally; the operator does not type Item Code. Save/Release rejects a Process with no output, a noncatalog UOM, or an output without a selected managed SKU. |
| Worksheet table columns | **Record Type**, text-safe generated **ID**, **Name**, **Qty**, **Percent**, **Basis Qty**, catalog-dropdown **UOM**, generated **Design ID**, **Design Version**, **Instruction**, automatic **Requirement ID**, hidden/system-managed **Output SKU**, **Acceptable Managed Item 1** through **4** (and added pairs), with each matching managed hidden **Accepted SKU n** | Record Type is dropdown-backed. INPUT, OUTPUT, and INSTRUCTION IDs use one table-wide Base-36 namespace and remain unique regardless of entry order; INPUT Percent/Basis Qty are formula-managed per normalized-UOM group, INPUT Requirement ID and OUTPUT Design identity are system managed, and mixed-UOM assembly rows are valid when every group totals 100.0%. Core item search opens only from a valid **Acceptable Managed Item n** cell: INPUT fills that numbered alternative pair; OUTPUT pair 1 fills the visible managed item and hidden Output SKU while retaining its descriptive Name. OUTPUT Name never opens search. Neither path stores a physical `System_Key`; historical ALTERNATIVE rows remain import-compatible. |
| Instructions | header-backed `lstProcessInstructions`, `txtProcessInstruction`; `btnProcessInstructionAdd`, `btnProcessInstructionUpdate`, `btnProcessInstructionRemove`, `btnProcessInstructionUp`, `btnProcessInstructionDown` | Lists **Step / Instruction** and defines reusable operator instructions independently from input/output rows. |
| Lifecycle | `btnProcessValidate`, `btnProcessSave`, `btnProcessRelease`, `btnProcessObsolete`, `btnProcessClear` | Validates and queues immutable Designs Domain Process lifecycle events. |

#### Recipe Designer

| Control group | Required displayed controls/actions | Purpose |
|---|---|---|
| Saved Recipes | `lstRecipes`; `btnRecipeRefresh`, `btnRecipeNew`, `btnRecipeLoad` | Lists Recipe ID/version/status records and starts or loads a draft. |
| Recipe identity | `txtReusableRecipeName`, locked `txtReusableRecipeId`, editable `txtReusableRecipeVersion`, `txtReusableRecipeDescription` | Edits the versioned Recipe header. invSys allocates the next collision-checked three-character Base-36 Recipe ID and proposes version `1` for a blank draft on form load, New Recipe, Clear, and as a Save Draft/Release fallback. The operator may replace Version with another positive whole number; Recipe ID cannot be typed, and an existing immutable ID/version is never overwritten. |
| Process library/nodes | header-backed `lstReleasedProcesses`, header-backed `lstRecipeNodes`; `btnRecipeAddProcess`, `btnRecipeRemoveProcess` | Reuses exact released Process versions and assigns a hidden node identity within this Recipe. Operator projections show Process name, version/status/order rather than generated Process codes. The two lists sit side by side above Output Flow. |
| Output routing | name-visible/ID-bound `cmbConnectionFromNode`, `cmbConnectionOutput`, compatibility-filtered `cmbConnectionToNode` displayed as **Feeds Process**, hidden/internal `cmbConnectionRequirement`, `txtConnectionQty`, `txtConnectionPercent`, catalog-backed `cmbConnectionUom`, internal `lstRecipeConnections`, visible header-backed `lstRecipeConnectionDisplay`; `btnRecipeConnect`, `btnRecipeUpdateConnection`, `btnRecipeDisconnect` | Routes selected outputs to later Processes. Feeds Process contains only nodes with one unresolved requirement whose UOM and Ingredients Assignment item/SKU match the selected output; invSys binds the matching Requirement ID internally. An arbitrary downstream ingredient list is never shown and a same-node self-reference is invalid. |
| Output Flow | `lstRecipeConnectionDisplay` with **Stage / Produced by / Output / Feeds Process / Output Qty / Yield % / UOM** | Full-width projection of connected and terminal outputs using the producing Process output definition. Independent outputs can share a stage and converge on one later Process; unconnected outputs display **Finished inventory**. The separate editor labels connection values **Required Qty / Required % / UOM**. Hidden node/Output/Requirement IDs remain the stored graph identity. |
| Execution order | `lstRecipeNodes`; `btnRecipeMoveUp`, `btnRecipeMoveDown`, `btnRecipeAutoOrder` | Auto Order derives deterministic topological execution order and visible stages. Independent Processes may share a visible stage while persisted execution ordinals remain unique. Validation rejects an order inconsistent with the directed graph. |
| Validation/lifecycle | `lstRecipeValidation`; `btnRecipeValidate`, `btnRecipeSave`, `btnRecipeRelease`, `btnRecipeObsolete`, `btnRecipeClear` | Reports unresolved inputs, compatibility, quantity/yield, missing definition, and circular-dependency failures before lifecycle events are queued. |

### 8.2.1 Historical pre-Slice 4x Recipe Builder surface

These controls document retired historical behavior. `BuildRecipeBuilderPage`
is retained as unreachable legacy source for reviewed cleanup only; the runtime
five-page form does not construct it, and it is not a Designs-enabled authority
or fallback.

| Control group | Controls | Purpose |
|---|---|---|
| Saved recipes | `lstBuilderRecipes` | Lists recipe ID/name/description choices. |
| Recipe fields | `txtRecipeName`, `txtRecipeId`, `txtRecipeRowBudget`, `txtRecipeDescription` | Edit recipe identity, row budget, and description. |
| Recipe actions | `btnBuilderRefresh`, `btnBuilderNew`, `btnBuilderLoad`, `btnBuilderSave`, `btnBuilderProcess`, `btnBuilderFormulas`, `btnBuilderClear`, `btnBuilderRelease` | Refresh, start, load, save, add process tables, save formulas, clear, or release a recipe. |
| Line fields | `txtLineProcess`, `cmbLineIo`, `txtLineIngredient`, `txtLinePercent`, `cmbLineUom`, `txtLineAmount` | Edit process, input/output classification, ingredient/output/instruction, percent, UOM, and amount. |
| Line actions | `btnLineUomAdd`, `btnLineAdd`, `btnLineUpdate`, `btnLineRemove`, `btnLineMoveUp`, `btnLineMoveDown` | Add UOM, add/update/remove a recipe line, or reorder it. |
| Builder grid | `lstBuilderLines` | Lists Process, I/O, ingredient/output/instruction, %, UOM, amount, and ingredient ID. |
| Labels | Saved Recipes, Recipe Name, Recipe ID, Row Budget, Description, Process, In/Out, Ingredient / Output / Instruction, Percent, UOM, Amount, Recipe Builder Lines | Identify the controls and generated list headers. |

Historical pre-Slice 4x generated list-header control families are `hdrBuilderLines1` through
`hdrBuilderLines8`, `hdrLoaderRecipes1` through `hdrLoaderRecipes3`,
`hdrLoaderLines1` through `hdrLoaderLines8`, `hdrRunPalette1` through
`hdrRunPalette10`, `hdrManagerCheck1` through `hdrManagerCheck6`, and
`hdrManagerOutput1` through `hdrManagerOutput8`. Blank or hidden data columns
still received a header control where the old runtime builder created one. The
current Process/Recipe designer lists use the exact IDs recorded in section
8.2; their minimum/default/expanded and maximize/restore geometry is GREEN.

### 8.3 Ingredients Assignment page

**D18 observation contract, implemented2026-10-01; acceptance pending.** Catalog23
preserves1-22 and adds the nine entries below, owner `PRODUCTION_ASSIGNMENT`, role
Production, surface Operations > Production > Ingredients Assignment, capability
PROD_POST with the existing ADMIN_MAINT alternative. Caption/label and placement
stay as constructed; no layout change is authorized by this registration.

| ControlId | Existing caption/label | Packaged handler | Class | Positive outcome |
|---|---|---|---|---|
| `PRODUCTION_ASSIGNMENT_REFRESH` | Refresh | `mBtnAssignRefresh_Click` | Command | REFRESHED |
| `PRODUCTION_ASSIGNMENT_PROCESS` | Select Process | `mBtnAssignRecipe_Click` | Command | PRESENTED |
| `PRODUCTION_ASSIGNMENT_REQUIREMENT` | Select Requirement | `mBtnAssignIngredient_Click` | Command | SELECTED |
| `PRODUCTION_ASSIGNMENT_ADD` | Add Acceptable | `mBtnAssignAdd_Click` | Command | STAGED |
| `PRODUCTION_ASSIGNMENT_REMOVE` | Remove Row | `mBtnAssignRemove_Click` | Command | STAGED |
| `PRODUCTION_ASSIGNMENT_CLEAR` | Clear | `mBtnAssignClear_Click` | Command | STAGED |
| `PRODUCTION_ASSIGNMENT_SAVE` | Save Alternatives | `mBtnAssignSave_Click` | Command | CONFIRMED |
| `PRODUCTION_ASSIGNMENT_PROCESS_SELECT` | Processes | `mLstAssignRecipes_Click` | Navigation | PRESENTED |
| `PRODUCTION_ASSIGNMENT_REQUIREMENT_SELECT` | Ingredient Requirements | `mLstAssignIngredients_Click` | Navigation | SELECTED |

Process selection replaces shared local requirements/alternatives after parsing;
Navigation identifies the user gesture and does not assert a read-only local
effect. Only deliberate selections are collected under optional Navigation policy.
Button/helper/list cascades must not duplicate observations; search typing is not
logged. Refresh reports only completion of the existing local routine, without
certifying source availability or freshness. PRESENTED does not certify a valid
released Process. Add/Remove/Clear affect the shared Process draft; alternatives
use requirement/item-code identity and do not allocate or reidentify System_Keys.
Missing selection, duplicate and missing removal match are REJECTED; empty Clear
can finish STAGED. Existing quiet no-ops/status wording and parse/normalization/
version rules remain. Only the existing saved-design owner can persist changes.

REQUESTED is Info/Unknown; positive local outcomes are Info/Unchanged relative
to saved authority; REJECTED is Warning/Unchanged, DENIED Blocked/Unchanged and
FAILED Error/Unknown. Save may replace unsaved Process Designer data before a
validation refusal; Unchanged does not promise rollback of that local preparation.
Save retains the clone/load-new-version/restore/validate/PROCESS_SAVE sequence.
CONFIRMED means the owning command finished and PENDING means submission was
confirmed but subsequent work did not finish, both Unknown Domain effect. Save
alone accepts exact typed Designs references: Submitted for CONFIRMED/PENDING,
Submitted or Unknown after actual write attempt for FAILED; no unused generated
IDs, report-text parsing, Inventory references or invented effects. Other controls
and REQUESTED/REJECTED/DENIED have empty references. Activity text remains fixed
and redacted; only Save's permitted source references carry owning event identity.

Original live workbook/session/warehouse and current capability are required before
reads/edits and rechecked across yields. No retargeting, programmatic duplicate
actions or optional-tracking blockage. For each exact control only its declared
positive fact establishes CommandCompleted. Save SourceEventsApplied requires
every exact owning published Designs event; none of the eight local actions can
establish it. Follow the normative subsection for full outcome/source validation.
Focused349/349 and789/789 GREEN are recorded above. Separate guide/observed runs,
publication, Event Detail, explicit intent, independent-reader three-view checks
and preservation now pass219/219. Viewport limits and delayed unassisted shutdown
are recorded above. Separate Save source-failure paths also pass150/150, including
applied/awaiting/incomplete distinctions and REQUESTED refusal. Broader regressions
and human acceptance remain pending. The table below describes the existing UI.

| Control group | Controls | Purpose |
|---|---|---|
| Processes | header-backed `lstAssignRecipes`, `btnAssignRecipe`, `btnAssignRefresh` | Lists **Version / Process** and selects the exact Process version whose requirements are being assigned. |
| Requirements | header-backed `lstAssignIngredients`, `btnAssignIngredient` | Lists **Requirement / UOM / Process / Type / Qty / %** and selects one declared requirement; connected Recipe requirements do not allocate inventory alternatives during a run. |
| Assignment actions | `btnAssignSave`, `btnAssignClear` | Saves acceptable managed item/SKU alternatives as part of a new Process draft version, or clears the editor. |
| Inventory search | `txtInventorySearch`, header-backed `lstAssignInventory` | Filters and lists **System_Key / Managed Item / UOM / Inv / Location / Description** candidates with a readable-width immutable key. |
| Allowed choices | header-backed `lstAssignAllowed`, `btnAssignAdd`, `btnAssignRemove` | Lists **Managed Item / UOM / Item Code** alternatives and adds/removes rows without exposing Requirement ID or allocating a physical entity. |
| Labels | Approved wording: Processes, Ingredient Requirements, Search Inventory, Managed Items, Acceptable Items | Identifies the page sections. |

### 8.4 Production Run - List page

| Control group | Controls | Purpose |
|---|---|---|
| Recipe loader | `lstLoaderRecipes`, header-backed `lstLoaderLines` labelled **Multi-Process Run Plan**, `btnLoaderRefresh`, `btnLoaderLoad`, `btnLoaderClear` | Selects an exact released Recipe version and shows the complete validated Process graph/execution order with Process, line type, requirement/output name, scaled Qty, %, UOM, and textual Status. Status keeps **! INSUFFICIENT**, **NEEDS ALLOCATION**, **WAITING UPSTREAM**, **READY**, and **COMPLETE** visible for the whole Recipe while one Process is selected. |
| Batch scaling | `txtBatchScalePercent`, `btnApplyBatchScale` | Applies a List-run batch scale from `0.001%` through `1000%`; `100%` preserves the released recipe quantities. |
| Target-output scaling stub | disabled `chkRunTargetOutputScale`, disabled `cmbRunTargetOutput`, disabled `txtRunTargetOutputQty` | Displays **Scale from target output Qty (coming later)** without calculating or changing Recipe/run state in Slice 4ar. |
| Run inputs | `cmbRunProcess`, `cmbRunLocation`, `txtPaletteSplit`, `txtPaletteQty`, `btnRunApplyPalette`, `txtRunBatchNote` -- **Batch Note** | Selects the one Process to allocate, Check In, and complete at a time, plus its run location. Applies either percent-of-requirement or explicit quantity to the selected external inventory requirement. Connected intermediate requirements become runnable only after their upstream Process output exists under its exact run key. Unresolved inputs belonging only to another Process do not block the selected Process. Batch Note is optional, freezes at the first Check In for the Recipe/version/RunId/batch, and is carried as correlated event detail. |
| Palette | `lstRunPalette` | Lists owning **Process**, ingredient requirement, acceptable managed stock, requirement %, allocated quantity, **Stock / Requirement UOM**, **Native / Requirement Available**, and location while retaining hidden node/requirement and representative entity identities. The paired UOM/availability values use the same native-first order and their headings remain readable while resizing. One row represents one SKU/UOM/Location/Condition bucket, not one receipt. Apply expands it into exact-key allocations. At least eight ordinary result rows are visible at the approved default and minimum form sizes. |
| Run instructions | header-backed `lstRunInstructions` | Shows **Step / Instruction** for the selected Process throughout allocation, Check In, and completion. Instructions come from the pinned released Process version and are read-only in Production Run. |
| Inventory check | `lstManagerCheck` | Lists external allocations plus read-only routed inputs. Every routed row identifies the downstream requirement, source Process/output, readable exact produced `System_Key`, committed quantity, UOM, and remaining balance; it is never selectable stock and survives Process selection, Refresh, and normal navigation in the active Recipe version/RunId/batch. At minimum geometry the compact audit/output bands remain scrollable, so rows are not discarded to fit the form. External rows continue to show exact allocation identity and current available inventory; insufficiency or staleness blocks Check In/completion. |
| Outputs | `lstManagerOutput`, `txtOutputReal` -- **Actual Output** | For a reusable run, retains one row per completed batch/Process output plus the selectable active-batch row. Completed rows show **Last Actual**, Batch, **Used Goods**, cumulative **Process Total**, recall code, and their readable distinct new **System_Key**. Used Goods is a deterministic per-Process/batch grouped UOM summary such as `5 LB; 12 EA`, never a numeric sum of unlike units. Selecting an active output row loads its staged actual; editing Actual Output retains a positive per-output quantity. Complete Run requires every actual, creates managed inventory at that actual quantity, and rejects an actual smaller than routed downstream commitments. Legacy completion continues to use the same visible quantity field through its preserved path. |
| Run actions | `btnManagerCheckIn`, `btnManagerApplyOutput`, `btnManagerRefresh`, `btnManagerNext`, `btnManagerPrint` | Checks exact inputs into the selected Process, completes that Process when its dependencies are READY, refreshes, advances after every Recipe Process completes, or prints recall data. **Complete Run** keeps event/processor work inside the shared quiet-UI boundary, creates every selected-Process output under its own new key, consumes routed intermediates by exact key, and appends correlated persistence feedback. Independent READY Processes may complete in either order; downstream Processes wait for their upstream output keys. |
| Labels | Recipes, Multi-Process Run Plan, Process filter, Run Location, % of Requirement, Qty, Acceptable Inventory For Run, Inventory Check, Production Output, Actual Output, Batch Note | Identifies the page sections and generated headers. Exact identity remains visible in Inventory Check and Production Output but is hidden behind the Run stock-bucket projection. Output quantity columns display **Last Actual**, **Batch**, **Used Goods**, and **Process Total**. Run palette Inv and Inventory Check show **Utility** rather than a numeric balance for catalog Utility items. Normalized `EA` is whole-unit only throughout visible role flows; a fractional value is rejected rather than rounded. |

**Slice 4bb control contract — approved:** when an enabled,
**Approval record:** user approved Slice 4bb; this contract is implemented.

When an enabled same-dimension external-stock UOM conversion applies,
`lstRunPalette` adds visible **Stock / Requirement UOM** and
**Native / Requirement Available** labels/values in the same native-first
order. Selected stock retains its
hidden exact `System_Key`; the allocation editor accepts Requirement UOM and
does not relabel native stock as converted stock. Rows with no permitted
conversion are visibly nonselectable with an explanatory status. The Production
Settings page adds compact **Edit UOM Catalog on Sheet** and **Retrieve UOM
Catalog** actions, not another form. The first writes a captured-workbook
fill-out table with **UOM / Dimension / Base UOM / Units Per Base UOM /
Convertible / Enabled / Notes**; the second retrieves only the selected table,
reports every validation failure, and publishes a new UOM Catalog version only
when the complete table is valid. `EA` remains whole-unit only and is never a
conversion target/source. `CS` remains nonconvertible until a separate
SKU/package-specific contract is approved. This does not alter read-only routed
Inventory Check rows or Recipe-edge UOM compatibility.

Slice 4av automated acceptance recorded 2026-08-30: the focused public-action
package completed two multi-Process batches through the operator Check In and
Complete Run handlers with `SelectedProcessOnly=True`,
`WholeRecipeStatus=True`, `RunInstructionsVisible=True`, and
`EightPaletteRows=True`. It also preserved exact-key inputs, distinct output
keys, routed-intermediate consumption, co-product balance, actual-output
inventory authority, batch history, Utility display, and stock-bucket
expansion. Visible operator acceptance of the Chai Recipe remains open.

Slice 4ax automated acceptance recorded 2026-08-31: a separate packaged public
handler run created the named four-Process **Classic Chai Fork Convergence**
fixture and completed Tea Brewing + Spice Blending -> Chai Convergence -> Final
Bottling in batch 1. The same Inventory Check list showed both read-only
routed inputs at convergence and the exact concentrate key at bottling; the
test then proved exact-key consumption, a new final bottled `EA` key, and one
unchanged Recipe/version/RunId/batch identity across Refresh and Process
selection. It is GREEN with `ChaiFourProcessesCompleted=True`,
`ChaiFinalBottlingCompleted=True`, and `ChaiRunNotRestarted=True`. This does
not replace the dedicated NAS operator-visible Chai UAT, which remains open.
The current approved five-package set was revalidated on the dedicated NAS
test leaf in two clean sessions at 16/16, with zero canonical-file changes from
launcher use; that is deployment/launcher evidence, not a visible Chai run.
That UAT must visibly preserve the displayed Recipe/version/Run/Batch across
Refresh and Process selection, show **WAITING UPSTREAM** before upstream
completion and **READY** only afterward, keep routed inputs read-only and out
of **Acceptable Inventory For Run**, and retain the exact input/output keys,
co-product balance, UOM-grouped **Used Goods**, and correlated Viewer Events
through Final Bottling. On 2026-09-01 the operator explicitly accepted the
Production scope as complete enough; that acceptance closes the outstanding
Production-visible checkpoint while preserving the separate Aggregator,
comprehensive Viewer, deployment, and historical-analysis work recorded in
Plan 022.

Slice 4aw automated acceptance recorded 2026-08-30: **View Process** distinguishes
an immutable loaded definition from **Edit as New Version**. The latter keeps
the full definition but generates the next Process version and rebases each
retained Output Design Version. **Send Process to Sheet** exports the current
new/editable definition to the captured workbook; sending a viewed existing
version first promotes it to the next generated version. Retrieval saves that
edited table through the same public DRAFT authority and never rewrites the
saved/released source version. Focused source began RED at `0/6` and is GREEN
at `7/7`. The packaged public action is GREEN at `1/1` with
`ReleasedProcessEditable=True`, `ExistingProcessExported=True`,
`ExportRoundTrip=True`, `OutputDesignVersionRebased=True`, and
`OutputYieldRebased=True`. Packaged XLAM validation is `81/81`, packaged
Ribbon/VBA compile validation is `142/142`, Production layout validation passes
at minimum/default/expanded/native sizes, Slice 0 tooling is `62/62`, the full
Release 1 chain is `30/30`, and live role workflows are `47/47`. Visible
acceptance of the corrected bottling Process remains open.

### 8.5 Production Run - Tree page

This page remains an experimental alternative and is not the Release 1
workflow focus. Slice 4x intentionally makes no Tree behavior contract change;
Production Run - List is the Release 1 path to validate.

| Control group | Controls | Purpose |
|---|---|---|
| Tree choices | `lstRunTree` | Displays hierarchical recipe ingredient/inventory choices. |
| Tree inputs | `txtTreePaletteSplit`, `txtTreePaletteQty`, `cmbTreeRunProcess`, `cmbTreeRunLocation`, `btnRunTreeApplyPalette` | Applies percent/quantity/process/location to the selected tree choice. |
| Tree navigation | `btnRunTreeExpandAll`, `btnRunTreeCollapseAll` | Expands or collapses all tree groups. |
| Generated headers | Ingredient, System Key, Inventory Item, % Req, Qty, UOM, Inv, Location | Identify tree columns. |

The unconstructed `mBtnManagerPrepare`, `mBtnManagerUsed`,
`mBtnManagerMade`, and `mBtnManagerTotal` event variables/handlers were removed;
they were never visible controls. Current packaged geometry validation is GREEN
for all five pages at minimum/default/expanded size and through native
minimize/restore/maximize/restore. Visible dedicated-NAS layout acceptance
remains open.

### 8.6 Reviewed Production cleanup

`frmCreateRecipeTable`, `frmCreateSubstitutionList`, `frmIngredientPalette`,
`frmSubstitution`, `ufProductionItemSearch`, and
`ufDynItemSearchTemplate` were empty or unreachable shells and are removed.

## 9. Shipping forms

### 9.1 `frmShipmentsTally` — Shipping/Boxing role form and tabs

| Control | Type | Purpose |
|---|---|---|
| `tabsShippingRole` | TabStrip — **Shipping**, **Box Designer**, **Box Maker** | Selects the active Shipping sub-workflow. |
| `txtStatus` | Locked multiline text box | Displays validation, queue, history, and action status; remains fixed above Search Boxes during resize. |
| `btnClose` | Button — **Close** | Closes the form. |

### 9.2 Shipping tab

| Area | Controls | Purpose |
|---|---|---|
| Heading/history | `lblTitle`, `btnHistory`, `btnHistorySheet`, `btnRefresh` | Shows Shipments, opens history, exports history to a sheet, and refreshes data. |
| Search/filter | `lblPicker`, `txtPicker`, `chkUseExisting`, `lblSyncState` | Filters boxes, optionally uses existing shippable inventory, and shows pending/complete sync state. |
| Shippables | `lstShippables` plus `hdrShipBox`, `hdrShipVersion`, `hdrShipInv`, `hdrShipProjected`, `hdrShipLocked`, `hdrShipUom`, `hdrShipLoc`, `hdrShipSystemKey` | Lists Box, Alternative, NAS Inv, Projected Inv, Locked, UOM, Location, and immutable System Key. |
| Line editor | `txtRef`, `txtBox`, `txtVersion`, `txtQty`, `txtUom`, `txtLocation`, `txtSystemKey`, `txtCarrier`, hidden `txtDescription` | Edits reference, quantity, and carrier while preserving the selection-backed box/alternative/UOM/location/System_Key identity. |
| Line labels | `lblRef`, `lblBox`, `lblVersion`, `lblQty`, `lblUom`, `lblLocation`, `lblSystemKey`, `lblCarrier` | Identify the editor fields. |
| Line actions | `btnAdd`, `btnUpdate`, `btnRemove` | Adds, updates, or removes a shipment row. Exact-key reserve/release writes remain durable; the form reports the completed inbox and reservation-ledger boundaries once in `txtStatus`. |
| Shipments list | `lblShipments`, `lstShipments` | Displays active shipment staging rows. |
| Shipment headers | generated `hdrRef*`, `hdrLineBox*`, `hdrLineQty*`, `hdrLineUom*`, `hdrLineArea*`, `hdrLineLocked*`, `hdrLineSystemKey*`, `hdrLineDesc*`, `hdrLineCarrier*` | Identify Ref, Box, Qty, UOM, Area, Locked, System Key, Alternative, and Carrier. One header set is built for each shipment/hold list. |
| Shipment actions | `btnStage`, `btnSend`, `btnHold` | Moves rows to shipment staging, sends completed shipments, or places selected rows on hold. |
| Hold list | `lblHold`, `lstHold`, `btnReturn` | Displays Not Shipped rows and returns selected rows to active staging. |

**D14 correction:** the visible form and its reachable Release 1 backing path
use exact string `System_Key`; no numeric value was relabeled as a key.
The **Add** reserve step resolves and updates that exact inventory entity on a
current schema with no managed `ROW` column.

After **Shipments Sent** processes the queued event, the form refreshes its
captured operator workbook from the processor-generated canonical snapshot,
reloads the shippables list, and then derives NAS Inv, Projected Inv, and Locked.
A completed shipment must therefore be visible immediately without depending on
an old local array or a later timer-driven refresh.

Successful Add/Update/Remove, To Shipments, and Shipments Sent reports include
one `Persistence summary:` line in `txtStatus`; the Shipments Sent modal summary
contains the same line. Multiple selected rows share one reservation-ledger
open/save cycle. The summary does not replace or weaken the canonical workbook
saves, and it does not promise suppression of Excel-native save-progress UI.

The uncalled readiness list and header builder were removed after reachability
review; they were never constructed by the active layout.

### 9.3 Box Designer tab

| Area | Controls | Purpose |
|---|---|---|
| Heading/actions | `lblBoxBuilderPage`, `btnBoxBuilderNewPage`, `btnBoxBuilderRefreshPage` | Starts a box definition and reloads box designs. |
| Designs | `lstBoxBuilderDesignsPage` | Full-width list of design identity/name/alternative/status metadata. |
| Component inventory | `lblBoxBuilderInventory`, `lstBoxBuilderInventoryPage`, `lblBoxBuilderComponentQty`, `txtBoxBuilderComponentQty`, `btnBoxBuilderAddComponentPage`, `btnBoxBuilderRemoveComponentPage` | Selects positive-balance inventory entities and quantities for the box definition. Each row retains its hidden immutable `System_Key`; duplicate projections of the same key and nonpositive balances are omitted, while repeated item names with different keys remain distinct physical entities. |
| Component search | `txtBoxBuilderSearch` | Filters loaded component choices locally by code, item, description, UOM, or location. |
| Definition fields | `lblBoxBuilderName`, `txtBoxBuilderName`, `lblBoxBuilderVersion`, `cboBoxBuilderVersion`, `lblBoxBuilderStatus`, `cboBoxBuilderStatus`, `lblBoxBuilderUom`, `txtBoxBuilderUom`, `lblBoxBuilderLocation`, `txtBoxBuilderLocation`, `lblBoxBuilderDescription`, `txtBoxBuilderDescription` | Edits box name, alternative, Active/Archived status, UOM, location, and description. |
| Selected components | `lblBoxBuilderComponents`, `lstBoxBuilderComponentsPage` | Full-width list of the component set for the selected alternative. The hidden component identity is preserved as `System_Key` and persisted as `ComponentSystemKey` in the Shipping BOM. |
| Save/alternative actions | `btnBoxBuilderSavePage`, `btnBoxBuilderUpdateVersionPage`, `btnBoxBuilderNewVersionPage`, `btnBoxBuilderDeleteVersionPage`, `btnBoxBuilderArchivePage`, `btnBoxBuilderDeletePage` | Saves the box, updates or creates an alternative, deletes an alternative, archives the box, or deletes it through guarded paths. |

### 9.4 Box Maker tab

| Area | Controls | Purpose |
|---|---|---|
| Heading/refresh | `lblBoxMakerPage`, `btnBoxMakerRefreshPage` | Identifies Box Maker and reloads released designs/inventory state. |
| Designs/alternative | `lstBoxMakerDesignsPage`, `lblBoxMakerVersion`, `cboBoxMakerVersion` | Selects a released box design and alternative. |
| Quantity/actions | `lblBoxMakerQty`, `txtBoxMakerQty`, `btnBoxMakerMakePage`, `btnBoxMakerUnmakePage` | Accepts quantity and makes boxes or unboxes them through the event path. |
| Components | `lblBoxMakerComponents`, `lstBoxMakerComponentsPage` | Displays selected-alternative component requirements and availability resolved by the exact preserved `ComponentSystemKey`. Make/Unmake event payloads use those string keys and the package `System_Key`, never a numeric row surrogate. |

All Designer/Maker list boxes now use an explicit vertical, full-width layout
and participate in native form resizing without overlap. Each list has
a monospaced header strip whose position and width are recalculated from the
list geometry after anchor application. A managed item without a Shipping BOM
alternative displays `NA`; only a Shipping BOM/package alternative displays
the compatible stored labels `v1`, `v2`, and so on.

### 9.5 `frmBoxVersionSaveChoice`

| Control | Type / displayed text | Purpose |
|---|---|---|
| `lblTitle` | Label — Save Box Alternative | Heading. |
| `lblBody` | Wrapped label | Explains the choice for the current box alternative. |
| `btnUpdate` | Button — **Update Alternative** | Selects in-place update behavior where allowed. |
| `btnNewVersion` | Button — **New Alternative** | Creates another box design choice; this is an alternative, not a software release sequence. |
| `btnCancel` | Button — **Cancel** | Cancels without saving. |

### 9.6 Reviewed Shipping cleanup

`frmShippingCreateList`, `frmShippingSavedList`, `ufShippingItemSearch`, and
`ufDynItemSearchTemplate` were empty or unreachable shells and are removed.

## 10. Review checklist decisions

| Item | 2026-08-08 decision / state |
|---|---|
| 1. Necessary for Release 1? | Operations/Admin and the active role-form tabs are sufficient. Unreachable shells and unconstructed controls were removed. Inventory Viewer was added as the one missing overview surface; Purchasing remains the intentional Receiving stub. |
| 2. Operator wording? | Accepted as good enough for Release 1. |
| 3. Visibility? | Controls may remain visible to all signed-in users for Release 1. Existing capability checks on mutating actions remain defense-in-depth; Inventory Viewer has no role-capability restriction. |
| 4. Mutation/queue/admin distinction? | **Release 1 decision:** Search, filters, history, Viewer Refresh, and role Refresh are read-only projections. Add/Update/Remove/Hold and disposition selection change only captured-workbook staging until an explicit post. Process/Recipe edits are local drafts until Save/Release/Obsolete queues a Designs Domain lifecycle event. Confirm Writes, Confirm Dispositions, Production completion, Make/Unmake, and Shipments Sent queue inventory events; the processor is the only inventory authority writer. `RETURN` and `DUMP` are separate audited events but share the Receiving `RECEIVE_POST` capability. Admin controls perform named administrative actions and retain capability/re-auth/audit gates. Status text should state `staged`, `queued`, `applied`, or `refreshed` rather than imply that a local edit immediately changed inventory. |
| 5. Durable identity uses `System_Key`? | **Accepted rule:** every physical inventory entity, inventory event/log row, reservation, shipment, Production allocation/output, and Shipping BOM package/component reference uses immutable `System_Key`. Every executed Process output receives a new key; an intermediate connection consumes that same exact key and never uses Process output definition identity as physical inventory identity. Aggregate quantity views may group by SKU/location and need not impersonate one key. A Return/Dump aggregate selection must be expanded into exact existing keys before posting; it never creates a replacement key or borrows quantity across item/location/lot/Condition boundaries. Process, Recipe, and other Designs definitions use their specialized version identities; an inventory entity produced from any definition still receives its own `System_Key`. `EventId`, shipment IDs, and run IDs identify their own records. |
| 6. Readable resize proportions? | Required. Production, Shipping `txtStatus`, Viewer, and the explicit full-width Box Designer/Box Maker layouts are source- and packaged-geometry GREEN. Visible maximize/restore/grow/shrink confirmation remains part of the dedicated UAT checkpoint. |
| 7. Empty shells? | Retired after source reachability review and focused regression contracts. Only the visible Purchasing stub remains intentionally. |

## 11. Required follow-up to close the control review

- Sign into Admin at `WHT7025AE` / `X1-PRO-AI` with the existing invSys user
  and confirm the Admin ribbon controls enable without a capability error.
- Repeat visible Production maximize/restore and Shipping/Boxing grow/shrink checks.
- Repeat the ordinary Receiving **Add Selected** action, then confirm one
  receipt batch and one disposition batch. Each successful confirm must show
  one `Persistence summary:` line in Receiving status; record any remaining
  Excel-native Saving notices separately.
- Complete one Production Run - List batch and confirm one `Persistence
  summary:` line appears in Production status; record any remaining
  Excel-native Saving notices separately.
- Preserve the accepted uploaded-data-set visibility in Inventory Viewer. Then
  confirm generated locked Base-36 IDs, the clarified batch/yield basis wording,
  and one complete
  **Edit Process on Sheet** / **Retrieve Process from Sheet** / repeat-edit
  round trip with formula percentages totaling 100.0%.
- After Slice 4x packaged GREEN, create/release/reuse a named multi-output
  Process, connect it in a released Recipe, confirm unresolved/circular graph
  rejection, assign acceptable alternatives, and complete two saved-workbook
  List batches with distinct output keys, exact routed-intermediate consumption,
  co-product balance, and Production Viewer Events.
- In Box Designer, confirm Component inventory omits zero-balance rows and does
  not repeat the same exact entity. Shipping Add, Update Row, Remove, Return,
  To Shipments, and Shipments Sent are visibly action-reachable, and the
  post-send NAS/Projected/Locked refresh is visibly accepted. Retest the new
  `Persistence summary:` line and record any remaining Excel-native Saving
  notices separately from the invSys status output.
- Verify Server Sign In paints its connecting status before the remote NAS wait,
  select a four-reference Aggregate Received row and read all references in
  **Selected references**, then open Inventory Viewer > **Events** and confirm
  receipt/disposition/boxing/shipping activity is visible without changing
  canonical inventory.
- Run the complete 24-row seed-to-ship workflow on the dedicated test warehouse,
  including Receiving Location/Lot/Condition, one `RETURN`, one `DUMP`, their
  resulting Viewer quantities, aggregate totals, and Production List scaling.
- Review and adjust checklist item 4 only if an operator test exposes an
  ambiguous status or mutation boundary.
- Review private legacy Shipping worksheet-maintenance routines for reachability
  before removal; they are outside the packaged Release 1 form/action authority
  path and must not be reintroduced as compatibility behavior.
