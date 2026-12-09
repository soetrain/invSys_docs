# invSys Architecture v4.11 - Release 1 Plan
**Project:** invSys Multi-Warehouse Inventory System  
**Version:** 4.11 (VBA Release 1)  
**Date:** July 26, 2026  
**Author:** Codex  
**Purpose:** Complete architectural specification for Release 1 (VBA/Excel only).

**Decision update, 2026-09-24:** The user approved D8-A Auth read/provisioning
separation and D18 Event Detail selection/scrolling. The operative requirements
below supersede earlier pending-approval checkpoint wording in this document,
Plan 022 and the controls catalog. Approval is not implementation or acceptance;
all protecting D13 and release gates remain required.

---
## Reference Links
- `https://www.perplexity.ai/search/https-github-com-soetrain-invs-IL_KZ22YSsW5kMph4kOzxA?preview=1#7`
- `https://www.perplexity.ai/search/this-is-my-retconned-plan-plan-1l63Rt2_SDSKyOklg90qdA#7`

### v4.11 Revision Summary
- Consolidates Receiving, Production, and Shipping deployment into `invSys.Operations.xlam`.
- Reduces operator-visible invSys ribbon tabs to one Operations tab, with a second Admin tab only on administrative setups.
- Keeps Core and both Domain XLAMs separate and headless.
- Preserves independent role modules, forms, capabilities, staging, inboxes, and event contracts.
- Adds legacy role-add-in retirement, coexistence prevention, selective project builds, package-manifest validation, and consolidated-package test gates.
- Adds a scoped test-first development rule for Core, Domain, service, and high-risk form-action work.
- Replaces worksheet `ROW` identity with immutable system-wide `System_Key`,
  establishes extensible-header rules with managed `Condition`, and adopts a
  greenfield Generate Warehouse/demo-seed boundary with no old-inventory import.
- Defines Production as reusable versioned Processes assembled into validated
  Recipe graphs, with multi-output completion and exact-key run allocation.

---
## Release Strategy
### Release 1: VBA-Only Foundation (AUTHORITATIVE FOR SHIPPING)
**Scope:** Complete event-sourced inventory system implemented entirely in VBA/Excel.
- Core: Auth, Config, LockManager, Processor (VBA)
- Domain: InventoryDomain, DesignsDomain (VBA)
- Role UIs: Receiving, Shipping, Production (VBA + RibbonX), packaged together in `invSys.Operations.xlam`
- Admin: Console, processor orchestration (VBA)
- HQ: Aggregation via VBA macro (Excel-based)
- Distribution: SharePoint team document library
- Published deployment set: Five XLAM add-ins (`Core`, `Inventory.Domain`, `Designs.Domain`, `Operations`, `Admin`) + workbooks

**No external dependencies:** R1 requires only Excel + SharePoint (no Python, .NET, or other runtimes).

### Operator Deployment Model (R1 Locked)
- XLAM installation is account-scoped. On a given Windows/Excel account, each installed invSys XLAM loads into every workbook opened in that Excel session.
- This is expected baseline behavior for the simplest end-user workflow and is not itself a defect.
- An operations-only account installs Core, both Domain XLAMs, and Operations. An administrative account also installs Admin.
- A normal operator sees one invSys ribbon tab, **Operations**. An administrative setup may show **Operations** and **Admin**. Core and both Domain XLAMs are headless.
- The normal operator path is a saved workbook (`.xlsm` or `.xlsb`) reopened under that shared XLAM session, not an unsaved transient `Book1`.
- `Book1` / new-blank-workbook testing remains useful as a diagnostic stress case, but Phase 6 completion cannot be claimed from that path alone.
- Phase 6 proving must explicitly cover four stages in order: one-account local use, multi-PC LAN use, LAN + WAN use, then central aggregation.

### D16 -- Immutable Five-Package Deployment, Automatic Update, and Rollback (R1 Locked)

**Decision:** GitHub remains invSys source and review authority. The approved
station-distribution feed is the configured SharePoint team-library Addins root:
`<PathSharePointRoot>\Addins`. Its release layout is:

GitHub XLAM download and repository cloning are developer-only acquisition
paths. They are not supported operator installation, update, or rollback
mechanisms; workstations consume only a verified D16 feed/cache.

**NAS station-setup entry point:** A NAS D16 feed must also publish a
user-runnable, versioned **StationSetup** entry point. A Windows user who can
reach the designated read-only deployment share may explicitly run that entry
point to retrieve the current release, validate its complete five-package
manifest and hashes, cache it side-by-side under that user's local invSys
folder, and register only the Operations/Admin startup leaves for the next
Excel startup. The entry point uses the existing D16 updater and may offer
best-effort registration of the periodic updater, but successful first use
must not depend on Task Scheduler creation, GitHub, a Git checkout, SharePoint,
or an existing invSys warehouse target. Excel-open deferral, hash mismatch,
incomplete release, and registration failure remain fail-closed and preserve
the known-good local registration. The deployment share is publisher-write /
station-read; station setup never writes warehouse runtime, inventory, designs,
configuration/auth, inbox/outbox, snapshots, or user credentials.

The feed root also exposes a double-clickable `Install-invSys-Station.cmd`
launcher for ordinary Windows users. It invokes the feed's StationSetup
bootstrap in a process-scoped PowerShell execution-policy bypass, avoiding a
local machine-policy prompt for a publisher-controlled NAS script. The wrapper
contains no credentials and does not weaken the independently enforced NAS ACL,
release/hash validation, Excel-closed rule, invSys authentication, or capability
checks.

**Explorer-compatible NAS revalidation:** When a remembered UNC root is already
reachable through the current Windows/Explorer SMB session, Core accepts that
root by direct folder validation before attempting a WNet reconnect. A WNet
error alone must not make an Explorer-proven root appear unreachable. If direct
validation fails, the existing reconnect and credential-recovery path remains
fail-closed; this rule neither broadens NAS ACLs nor changes invSys roles.
User-entered UNC roots normalize redundant leading backslashes to the canonical
two-separator UNC form before validation; a protocol prefix remains invalid.
The Core-owned **Server Sign In** connection form's **Scan Roots** action must
discover candidate warehouse shares from the current Windows user's visible SMB
server/share connections, before any root text is required. It presents the
candidate roots without opening them or selecting a runtime. The operator then
selects one root, enters Windows/NAS credentials, and uses **Connect**; only a
successful connection scans and lists that root's warehouse runtimes for final
selection. Discovery is read-only and does not reconnect, persist a credential,
create a target, or grant an invSys role. A manually entered root remains an
explicit fallback when Windows exposes no discoverable SMB server/share.

**Admin user-onboarding packet:** Creating or updating an invSys user does not
send email, provision a Windows/NAS account, or grant network access. The
Admin **Copy Account & Setup** action may place a human-deliverable packet on
the administrator's clipboard. For the configured NAS deployment it must state
the stable `Install-invSys-Station.cmd` path, require the recipient to have
authorized NAS/Tailscale access before using it, identify the selected
warehouse scope, and give the binding sequence **install -> Server Sign In ->
select target -> invSys Sign In**. It must never include a NAS password,
Windows credential, unselected warehouse, or a claim that installation grants
an invSys role. The ordinary user still receives the explicit invSys User ID
and PIN only as the administrator elects to deliver them.

After setup, the explicit Operations **Server Sign In** -> warehouse target ->
**invSys Sign In** sequence remains binding. A Windows/NAS identity is not an
invSys identity. **Create New Warehouse** remains an `ADMIN_MAINT` action for a
signed-in invSys administrator and can create only at a path that the current
Windows session is authorized to write; NAS reachability or D16 setup alone
never grants that capability.

```text
<PathSharePointRoot>\Addins\
  current-release.json
  Releases\
    <ReleaseId>\
      release-manifest.json
      invSys.Core.xlam
      invSys.Inventory.Domain.xlam
      invSys.Designs.Domain.xlam
      invSys.Operations.xlam
      invSys.Admin.xlam
```

`ReleaseId` is immutable. Its manifest names exactly the five normative XLAMs,
their SHA-256 hashes, package-set version, Git commit, build timestamp, and
minimum compatibility metadata. A publisher validates every file and hash in a
new release directory before atomically replacing `current-release.json`.
The feed retains the current release plus the two immediately preceding
verified releases. A NAS may mirror this feed for LAN delivery, but it must
preserve this layout and may never be placed inside a warehouse's
`PathDataRoot`, authority workbooks, inbox/outbox, config/auth, or operator
workbook area.

**Station update rule:** A Windows Task Scheduler station updater checks the
feed at user logon and every 15 minutes. It applies an available release only
when no Excel process is running. It verifies the complete remote manifest and
hashes, copies the complete release side-by-side into a station-local cache,
verifies the copied hashes, then repoints only the account-scoped Excel startup
registration to the cached Operations and Admin leaf XLAMs. Core and the Domain
XLAMs remain headless bridge dependencies; the updater does not register them
as visible Add-ins. The update is automatic and non-interrupting: it is applied
before the next Excel/invSys session and its release/status is shown after that
session starts. There is no in-place replacement of a loaded XLAM.

**Station tool location rule:** Git is source/review authority, not a
workstation dependency. When the update task is installed, it stages the small
PowerShell station-maintenance toolset into the user's local invSys deployment
directory and verifies the copied files before registering the task. The task
targets that local toolset, never a repository checkout. This toolset is not an
XLAM, is not an independent launcher, is not part of the five-package release,
and has no access path to warehouse authority other than the explicit Addins
feed supplied to the updater.

**D16-VBA-LOAD-01 — source-loading station prerequisite (PROPOSED; requires approval):**

Require `HKCU\Software\Microsoft\Office\16.0\Excel\Options\ForceVBALoadFromSource`
as DWORD1 before Excel starts on a supported Windows R1 station. This explicitly
adds an Excel loading prerequisite; it does not change any warehouse, role,
recording, workbook-binding or business-result contract.

- StationSetup must disclose that source loading affects all VBA workbooks in
  that Windows account and may increase opening time, and obtain explicit consent.
  After release/hash validation, with Office applications closed, establish DWORD1
  before activating the release. An existing DWORD1 needs no rewrite. Decline,
  access denial or a conflicting value type preserves the previous installation.
- Preserve the prior value's absence/type/value when setup changes it. Failed
  setup restores that state only if the value still matches the setup-owned write;
  it must not overwrite a subsequent user change. No other Office option changes.
  The automatic updater verifies this prerequisite before release activation and
  does not silently install it. Package rollback retains the supported loading
  prerequisite. Core/Domain and running workbooks never write this setting.
- D13 must first expose the missing prerequisite through the actual station-setup/
  update handlers, then prove consent/refusal, idempotence, Office-open deferral,
  failed-setup restoration, concurrent-change preservation, unchanged registration
  on refusal, and unchanged warehouse files. Re-run ordinary packaged, restart,
  full-chain and visible operator gates in the resulting supported configuration;
  no assertions or acceptance requirements are waived.

Evidence motivating this proposal: on Excel16.0.20430.20146, ordinary loading
fails in both directory-01 and the frozen console-03 predecessor. Temporary
source loading passes a separate live48 and chain32/live48/Create15 with clean
delayed audits, preserved packages and restored settings. Native cause remains
unproven; diagnostic success is not approval or completed station implementation.
Until approval and protecting implementation evidence, the existing contract
remains operative and directory-01's ordinary-chain qualification stays open.
Exact comparisons: code `tests/integration/plan022_slice4be_admin_directory_columns_results.md`.

**Failure and rollback rule:** The updater fails closed. A missing/partial
release, hash mismatch, cache-copy failure, registration failure, or Excel-open
condition leaves the active known-good cached release and its registry startup
paths untouched, records only redacted local diagnostics, and retries later.
On an update failure after staging, it automatically restores the prior
verified known-good cached release. A deliberate manual rollback is a
station-administration operation available only to a local Windows
administrator while Excel is closed; it selects one of the retained verified
releases, re-verifies it, repoints the leaf registration, and records the
reason/time/from/to versions locally. Rollback never reverses inventory or
design events, snapshots, config/auth data, user data, or operator workbooks.

**Boundary rules:** The deployment scripts and scheduled task are Windows
deployment utilities, not invSys runtime/domain dependencies. A release never
contains inventory, designs authority workbooks, config/auth workbooks,
credentials, inbox/outbox data, snapshots, or operator workbook state. No
XLAM may be built, copied, replaced, registered, unregistered, or rolled back
while an Excel process is running. D13 must prove incomplete-release rejection,
hash-mismatch rejection, Excel-open deferral, complete five-package update,
automatic known-good restoration, manual rollback, Operations/Admin leaf
registration order, and byte-for-byte non-mutation of authority workbooks.

### D17 -- Multi-Server Advisory Aggregation Source Set (R1 Locked)

**Decision:** The existing single-target **Aggregate Global Snapshot** command
remains valid, but an `ADMIN_MAINT` user may instead open an Admin aggregation
source-set form. On open, the form discovers warehouses available through the
already connected current and remembered NAS/server roots; it does not require
the operator to re-enter credentials for an existing Windows connection. The
user may explicitly choose **Add Server** for another server connection, then
select accessible warehouses from that server too. Credentials are supplied to
the existing Windows storage connection flow only for the current session;
they are never stored in an aggregation source, configuration, export, event,
or log.

A source set is session-scoped and explicit: it contains a server endpoint
descriptor, WarehouseId, published snapshot path/freshness/hash, and selection
state. It never changes the current operational `Send To` warehouse target,
authenticates an invSys user, creates a runtime, or makes a remote warehouse
authoritative. Aggregation copies and reads only selected published snapshots,
rejects an unreadable/stale/incompatible source and duplicate WarehouseId with
different source identity, and writes its advisory result only to the
designated existing aggregation output feed. The source-set form must visibly
show selected, skipped, and rejected sources with reasons.

The result remains a read-only advisory projection. It preserves every source
WarehouseId and exact `System_Key`, never merges entities merely by SKU, and
cannot write inventory, events, designs, configuration/auth, inbox/outbox, or
operator workbooks on any source server. Two-PC/two-warehouse UAT remains a
separate proof: two selected sources must be distinct NAS-backed warehouse
runtimes and station identities. D13 must begin with public Admin-form/action
RED for current-server discovery, additional-server discovery, selection
validation, duplicate/source rejection, read-only aggregation, and source
authority non-mutation.

### D8-AGG-01 — Interactive Aggregation authority and output ownership (APPROVED,2026-10-14)

Proposed2026-10-13 Pacific, within4be-A's remaining Admin coverage. D17 defines
the advisory source set but does not settle live authorization at the later write,
stale-form binding or borrowed output ownership. D8's processor rules and the
approved Users/Create/Tester decisions did not implicitly authorize this change.
The user explicitly approved the tightened D8-AGG-01 contract on2026-10-14
Pacific, clearing Handoff180's approval blocker and authorizing D13 implementation
toward complete4be-A. This approves all four tightenings below, not implementation
acceptance or package promotion. Do not request this approval again.

The packaged diagnostic on tester-recording-02 has65 PASS/7 FAIL: switching the
active workbook redirects the owner and changes the unrelated workbook; a saved
user-ID hint after sign-out, another warehouse's Admin and a replacement session
each reach Core aggregation. No persisted unauthorized output is proved: the
callback reaches SaveAs then fails with Excel1004. A direct Core comparison using
a normalized output path succeeds with exact selected entities/quantities and
unchanged sources. See code `plan022_slice4be_admin_aggregation_results.md`.
This is one normalized-path direct Core verification, not a full source/output
matrix or packaged-action success. The doubled-interior-separator SaveAs hypothesis
is unproved until a path-only packaged comparison isolates it.

**Tightened and approved2026-10-14 Pacific.** Source and
trusted-feed validation now share the authority recheck boundaries below; output
failure/retry state and the required packaged path comparison are explicit.

Local entry evidence on unchanged product source,2026-10-14 Pacific: the complete
path-only packaged drive/UNC comparison gives74 PASS/10 FAIL, retaining65/7.
Normalization alone fixes the drive fixture's SaveAs failure; both UNC variants
persist, but original dispatch is noncanonical. Expanded post-inspection,
borrowed-output and failure/retry boundaries give88 PASS/35 FAIL without a harness
exception, with preserved pins/settings, normal closure and delayed zero native
events. This is protecting RED only; remaining refusal/phase/retry coverage and
implementation are pending. The code Aggregation receipt records exact scope;
the single earlier direct Core verification remains historical supplemental evidence.

**Approved contract:**

- Admin captures the original operator workbook and Core's live invSys user/session
  generation, warehouse/station and trusted source Config/output scope on opening
  the form. Aggregate uses that context; changing the active workbook never rebinds
  it. A closed original workbook or changed session/target requires reopening.
- A headless Core command owns interactive aggregation. It rechecks ADMIN_MAINT
  against the captured source warehouse, not the selected remote snapshot warehouses,
  before work and immediately before output mutation. Recheck after source inspection
  and any confirmation, connection/picker/result dialog, event-pumping or external
  wait that returns to the command. Sign-out, changed user/session/warehouse/station,
  lost rights or missing/invalid authority refuses. A Windows/Office identity,
  provisioned-user check or local user-ID hint cannot substitute for live sign-in.
  Ordinary checks do not repair or save Config/Auth; unrelated dirty authority refuses.
- Core derives the output from the captured trusted source's existing configured
  feed, using a valid joined path. Capture the trusted Config identity, relevant
  output-feed settings and exact normalized destination at form opening. At every
  authority recheck boundary above, read that same trusted source's current saved
  feed configuration without repair/save and compare it with the captured binding.
  A feed change between capture and mutation, including during source inspection
  or a yield, refuses the current attempt and requires reopening; do not follow the
  changed feed or rely only on an entry-time check. Dirty or unreadable trusted
  configuration refuses too. Changed output configuration requires reopening;
  a selected snapshot, typed path or active workbook cannot redirect the feed.
  Refuse a destination open in Excel (including unsaved edits), a read-only output,
  or a destination overlapping source authority/snapshots before mutation. Never
  close/save a borrowed workbook or replace another target to make the command work.
  Refusal before promotion leaves existing output bytes unchanged; after a write
  attempt, report only verified effects under the failure/retry rule below.
- Retain D17 source discovery/selection and read-only snapshot rules, exact
  WarehouseId/System_Key identity, rejection rules and advisory-only meaning.
  Revalidate the entire selected set at the same moments and on the same triggers
  as authority: before work, immediately after source inspection, immediately on
  return from every confirmation, connection/picker/result dialog, event-pumping
  or external wait, and immediately before any output mutation. After a yield,
  this joint recheck precedes further command work or the next write phase.
  Check D17 identity, published-path binding, freshness, readability, schema and
  duplicate/rejection rules; compare the source hashes/fingerprints with the exact
  snapshots used to build the candidate. A changed or invalid selected source
  refuses the attempt; refresh/reselection and a new authorized attempt are required.
  No source is silently omitted and no partial source set reports success.
  No source runtime is created or changed.
  Admin feedback/audit stays with the original operator workbook and preserves
  unknown columns.
- Core builds the complete selected-set result in command-owned staging and checks
  the joint authority/source/feed boundaries before promotion to the captured feed.
  Never promote a partial-source or incompletely written candidate. Authority,
  source or feed refusal before promotion leaves the existing feed bytes unchanged;
  if a write phase yields, refusal on return prevents further writes or promotion.
  Only independently verified complete persistence reports completion. If a write
  or promotion fails, or its effects cannot be confirmed, report failure or an
  indeterminate/incomplete outcome with only the verified persistence facts; never
  claim rollback, unchanged output or success from a returned call alone.
  Retain surviving command-owned staging and a durable Core-owned retry record
  until the output's actual state is verified and the attempt is explicitly resolved.
  Persist pending state before the first feed mutation; an unresolved pending
  attempt after interruption/restart is indeterminate until independently verified.
  The record binds the captured destination, selected-source fingerprints, phase
  and confirmed/unknown persistence state; it contains no credentials or operational
  row values and is internal ownership/retry evidence, not activity, an export or
  an authorization grant. Preserve the actual feed bytes when their state is
  uncertain; never delete or overwrite them merely to manufacture a clean retry.
  Retry requires a newly captured authorized context and complete source/feed/output
  revalidation. No stale candidate is automatically promoted. Later context/source
  changes do not erase already verified persistence or establish a rollback.
- Use direct typed calls within each project and declared primitive/serialized
  cross-XLAM envelopes. Status, activity and logs use fixed outcomes/counts, excluding
  credentials, entered values, paths and raw error reports. The source-selection UI
  retains its D17 source descriptors and fixed rejection reasons. Existing scheduled
  headless aggregation authorization remains separate. No recording ID, Training
  designation or replay eligibility is added by this decision.

Approval authorizes D13 implementation, not acceptance. Extend and run the actual
packaged Ribbon/form RED and direct Core denial tests before product source edits:
authorized exact output, switched/closed original workbook, stale session/hints,
saved rights loss, source changes and trusted-feed changes during inspection and
at every reachable yield/write boundary, changed/dirty/unreadable Config,
borrowed/dirty/read-only output, and source rejection/non-mutation. Protect
pre-promotion refusal without feed mutation; injected staging/promotion failures
and interrupted/reopened attempts must distinguish verified
preservation, confirmed complete persistence and unknown/partial effects, retain
retry evidence and refuse stale or unverified retry. Identify absent yield sites
as inapplicable, not covered.

The focused RED must also include a path-only packaged comparison through the same
public Ribbon/form handler on the unchanged baseline. Keep the source set, captured
feed, authority, workbook and package fixed; change only joined-path normalization
in a disposable test copy and compare the dispatched path, failing phase and actual
persistence. Test drive and UNC feeds, retaining the UNC prefix while normalizing
interior/trailing separators; neither variant may redirect the captured destination.
The contract assertion is the exact canonical destination and complete selected-set
output with unchanged sources. Baseline failure of that assertion is meaningful
RED; the normalized comparison establishes causality only if it isolates and removes
the packaged failure. If it does not, leave the hypothesis unresolved and investigate
the actual failing boundary. Direct Core success is supplemental and never replaces
this comparison or packaged GREEN. Missing fixtures, compile or harness failures
are not behavioral RED.

Require focused GREEN, packaged compile/layout, relevant
regressions/full chain/live roles, static limits, normal closure and visible evidence.
The current diagnostic proves only the narrower failures stated above. D17 two-PC/
two-NAS UAT and4be-A early B0 remain separate open gates. Approval authorizes
implementation within this contract; focused RED/GREEN and all applicable gates
remain required before acceptance.

### D18 -- Shared Events and How-To/Diagnostic Action Paths (R1 Locked)

**Original user description of Action Path (verbatim; intent, not a replacement
for the approved D18 contract):**

> Action Path uses Event Logger to get a record of user-side actions taken in invSys. This record is saved and used to train other users, other users follow the guidance created by the Action Path system. systems evolve, breaking the guidance, thus Action Path's should also be runnable-macro like, to prove the guidance works. if broken, somebody gets notified to fix or something.
>
> Action Path's created from the Event Logger need to be importable and exportable, so they can be created in one warehouse owned by someone, then exported and imported to another warehouse, that would be a warehouse created for training.
>
> it is easy to create Warehouses, that can be a collection of warehouses if one wants, via the location field (good enough for R1 release). So creating fake training warehouses is no problem in invSys.
>
> Event Logger needs to be capable of logging all user-side actions in the system, including Admin actions, for training purposes.
>
> What Event Logger logs, needs to be editable in Admin, on or off, for real warehouses where real inventory and a team is using the system, because real warehouses will have roles and rights boundaries between users. in Admin, Event Logger options are needed to record or not a user-side event and to record or not a user.

**D18-REPLAY-01 -- Approved R1 delivery and execution contract**

**Approved, 2026-10-04:** The user explicitly approved D18-REPLAY-01, including
the execution boundaries below. Both 4be-A and 4be-B are required for R1.
This decision amends the earlier observation-only restrictions as listed below;
Plan 022 and the maintained controls catalog track the same contract. D19 is unchanged.
Approval authorizes test-first implementation, not deployment or acceptance.

**Delivery and finish line:**

| Part | Required outcome |
|---|---|
| 4be-A -- Recording and guidance | Comprehensive Operations/Admin observations; usable Event Viewer/detail; Admin recording policy; versioned How-To authoring and guide export/import; How-To/Diagnostic/Compare and personal preferences. |
| 4be-B -- Replay and proof | Run saved How-Tos through ordinary handlers in a training runtime; supply inputs and carry outputs; verify fresh business conclusions; preserve partial outcomes; transfer executable guides; save results and show Admin Needs attention. |

Define the approved shared interface before closing A. The early B0 test records
a Receiving workflow, authors its guide/inputs, replays it through packaged
handlers and verifies fresh results. Establish meaningful RED
before implementation, then GREEN before A acceptance. B0 is a small part of B
performed early; broader B coverage follows A. Neither B0 nor A alone closes R1.
Retain accepted work and evidence; do not restart or rename historical 4be.x tests.

**Explicit amendments to earlier D18 restrictions:**

| Earlier restriction | Approved replacement |
|---|---|
| Action Paths are observation/evaluation only; Diagnostic has no replay | Add explicit Run How-To. Diagnostic/Evaluate stays read-only; viewing, filtering, selecting, importing or refreshing never starts execution. |
| Viewer/training operations do not invoke business mutation | Only explicit Run may dispatch ordinary owners and their normal writes/processing/publication in the bound training runtime. Viewer becomes no new Domain authority. |
| No executable Navigate/Retry/Repair/Override types | Allow registered ordinary actions; retain the ban on arbitrary code, generic repair/override and automatic retries. RetryAllowed remains a comparison rule. |
| Events omit entered values; guide transfer has no executable inputs | Preserve event redaction and old files. Add a separate versioned execution profile and optional transfer section; old guides show Execution not configured. |
| Optional tracking never blocks ordinary work | Preserve that rule. Replay needs eligible capture and stops subsequent dispatch if required evidence is lost. |
| Policy has per-control flags; evaluations describe individual runs | Add per-user optional recording and a local Admin summary of saved validation results. |

The Shared foundation, presentation, transfer and acceptance clauses below and
Plan 022's critique disposition incorporate these amendments. Diagnostic/Compare
stay read-only; ordinary publication and recorder controls retain their scopes.

**Execution boundaries:**

1. **Target and rights.** Existing Generate Warehouse offers Operational (default)
   or Training; Core persists purpose through its owning Config command. Run accepts
   only a generated Training runtime with its own authority, inbox/outbox,
   projections and library. A workbook copy or imported guide cannot designate a
   target Training; Run cannot relabel an operational warehouse or copy live authority.
   An operator may provision their own separate warehouse as its
   Admin; this grants no rights elsewhere and does not change D8-A Auth reads.
   Location may represent grouped training areas inside that runtime. Manual guide
   use remains available wherever current rights allow; automatic R1 replay is
   restricted to Training.
   Creation schema: `WarehouseConfig/tblWarehouseConfig.WarehousePurpose` contains
   exactly `Operational` or `Training`, defaulting to `Operational` for existing
   callers that omit purpose. Core's bootstrap Config command validates the choice
   before provisioning and writes it by header name, preserving other columns.
   Purpose is creation-only, not an ordinary Settings update. Missing/unknown purpose
   never qualifies a runtime for replay and reads do not add or repair it. A saved
   Training value alone is insufficient: the runner must also verify the captured
   generated runtime and its own authority paths under this boundary.
2. **Binding and ownership.** Show and capture target, actor/session, role workbooks,
   guide/profile and package versions. Recheck context and ordinary capabilities
   before each dispatch and after yields; never fall back to ActiveWorkbook.
   Operations hosts the runner within the reusable launcher. Typed adapters invoke
   the same operator callbacks/handlers, without duplicating business logic.
   Preserve D5, D8, D12, headless Core/Domain, direct same-project calls and declared
   serialized/primitive cross-XLAM bridges. Admin is required only for Admin steps.
   Authoring requires ACTION_PATH_MAINT; guide use grants no author privileges.
3. **Inputs and transfer.** Logs supply action order/provenance, not omitted input
   values. A reviewed, immutable execution profile binds the exact guide version/hash,
   stable StepIds/ControlIds, adapter versions, typed dummy inputs/prompts/fixture or
   prior-output references, and expected conclusion. Retain 256-step/1 MiB bounds.
   Reject malformed, duplicate, unknown or incompatible data; no arbitrary code,
   procedure names, expressions, filesystem destinations or credentials as executable
   input. Credential entry stays interactive and unsaved. New entities get fresh
   owning-boundary System_Key values; later steps preserve them. No original-key
   reuse, legacy mapping or ambiguous SKU/row selection; preserve unknown columns.
   Imports never execute/provision, and require local compatibility/input binding.
   Replay of an edited guide needs a newly bound profile; old guides remain readable/
   editable. Training inputs stay in the profile or transient prompts, not event logs.
4. **Run and stop.** Run opens setup; Start Run dispatches. Support Run all and
   Step through/Next Step with one busy guard. Missing input prevents its dependent
   action. Refusal, owner failure, lost context/capability or required capture stops
   later dispatch. Stop takes effect at the current owner's safe return boundary;
   retain partial/submitted/unknown outcomes. No automatic retry, rollback, reseed,
   repair or restart. A new attempt requires explicit setup against known training
   state. Pixel coordinates/SendKeys are not the execution contract.
5. **Coverage.** Account for every reachable Operations/Admin control, separately
   recording observation status and replay support: automatic, operator-required,
   or helper/programmatic exclusion with reason. External effects such as deployment
   or Windows connection changes require operator handling in R1. Unsupported
   deliberate actions stay open; scope exceptions need approval. Runner/editor
   controls are excluded from their own replay sequence, not automatically from
   the observation catalog. Automatic logging/rendering internals remain excluded
   under existing D18 rules. Operator-required steps need actual evidence and
   cannot be reported as automatically executed.
6. **Proof.** Each run gets fresh identity, recording, ActivityIds and exact source
   references. Never borrow unrelated actions or another run's success. Reuse the
   evaluator: every required ordered step and the saved conclusion must be proved.
   CommandCompleted needs positive owner evidence; SourceEventsApplied needs every
   exact source event applied. Dispatch completion, generated IDs or aggregate
   counts are insufficient. Missing expectations/evidence cannot pass.
   **Validate/Verify run means read-only evaluation**, not execution: ordinary
   Publish/Refresh is explicit and separate. Append immutable results; show original
   observations, instructions, new attempts and verified outcomes distinctly.
7. **Recording policy.** Admin Settings > Event Tracking controls optional actions
   and authenticated invSys warehouse users. User default enabled preserves
   control defaults; disabled user overrides capture requests. Enabled user grants
   neither disabled-control collection nor visibility/workflow rights. ADMIN_MAINT
   and the existing D5 versioned command govern saves. Changes affect future
   collection, retain history/required audit and end an affected recording as partial.
   Ordinary authorized work continues; replay stops if required capture is lost.
8. **Admin results.** Save exact guide/profile/run/target/version provenance, time
   and permitted result/reason codes. Working means latest applicable local proof;
   Broken means established workflow/conclusion failure; Needs validation means no
   compatible local result; Incomplete/blocked means a conclusive check was prevented.
   The last three populate Needs attention. Older passes cannot hide newer failures
   or interruptions. Changed versions/imports need local revalidation; preserve
   history and source-visibility rules. No manual Working toggle, scheduled execution,
   email, external notification service or automatic repair. Authorized users retain
   access to their permitted guides/results outside Admin.

**Implementation and acceptance:** Define versioned profile/policy/result/transfer
schemas before coding their consumers; strict validation and old-format compatibility
are required. Exact fields, adapter factoring and test cases are implementation work
under D13, not additional product decisions unless they change these boundaries.
Retain the existing evaluator and all accepted owner fixes.

**Per-user tracking policy wire v2 (A1):** This implements approved boundary7;
it adds no authority or permission. The existing six-field policy request gains
`Users`, an array of exact `{UserId, Record}` objects, with integer `SchemaVersion=2`.
UserId is a nonempty, trimmed string matched case-insensitively like Auth; Record
is a JSON Boolean. Reject duplicate identities, unknown fields and wrong types;
retain the existing 1 MiB request limit and complete control-catalog validation.
Users are sparse overrides: an absent identity is enabled, including newly created
users. Enabled never overrides disabled controls or grants visibility/capabilities.

Config appends v2 policy metadata with `UserCount` and rows in
`tblEventTrackingUsers(PolicyVersion, UserId, Record)`. Count must exactly match the
selected version's unique rows, including zero; missing/partial/orphan/invalid
data fails closed for optional tracking, without falling back or repairing.
Keep v1 policy history readable with every user enabled. A v1 request may save
only while the current policy is v1/defaults; it cannot replace a v2 policy and
silently remove its user flags. Editors project v1/defaults as v2 in memory;
reads never upgrade storage. Explicit Save adds the metadata column/table as
needed, appends one complete version in one save, and preserves old rows and
unknown columns. The existing D5 target/version/dirty/locked/cancelled-save rules
apply to all three tables together.

Admin's Tracking section lists warehouse Auth identities and **Record user**;
selection/toggle stage only, Save/Reload/Reset/Close retain their existing scopes.
Read the captured target's existing Auth source without ensure/save or credential
fields; missing/dirty/unreadable roster cannot silently become an empty list.
Validate new/changed user overrides against that roster at Save. Retain unchanged
overrides for removed users, label them unavailable, and do not silently erase them.
Reset stages the empty override list. Operations shows the caller's effective
recording availability without gaining Admin's roster/editor authority.

At Begin/Finish and recording/replay boundaries, apply the current actor's flag
to optional collection/capture only. Keep visibility, history, required audit and
ordinary work authorization independent. Policy loss/change ends an affected
recording partial and stops replay before another owner dispatch. Record policy
action/version/outcome only; exclude user-policy values from activity payloads.
The selector/toggle join the control census and ordinary observation tests.
Catalog27 registers `ADMIN_TRACKING_SELECT_USER` and `ADMIN_TRACKING_USER_RECORD`
as Admin Settings navigation/staging actions, with fixed Warehouse user/Record user
captions and SELECTED/STAGED outcomes. Older catalogs do not admit them. They
follow existing navigation-off/capture rules and never log the selected identity
or flag value; Save retains its existing Core policy/version boundary.

**Shared execution wire v1 (B0):** Reuse the training store's ASCII-escaped JSON,
generated GUIDs, UTC timestamps, atomic immutable versions and trailing
`ContentSha256` over the body. Reject duplicate/unknown fields, wrong types,
unsupported versions, more than 256 steps or more than 1 MiB. This defines the first
consumers; per-user policy and transfer extensions must likewise be defined before
their consumers and before A closes.

| Record | Fields and constraints |
|---|---|
| Execution profile v1 | `SchemaVersion=1`, `RecordKind=ExecutionProfile`, `ProfileId`, `Version`, `RecordId`, `PreviousRecordId`, `PreviousSha256`, `WarehouseId`, `CreatedByUserId`, `CreatedAtUTC`, `Guide`, `CatalogVersion`, `PackageSetVersion`, `AdapterSetVersion=1`, `Steps`, `ExpectedConclusion`, `ContentSha256`. Version/history/identity/hash rules match immutable guides. Store in `ExecutionProfiles/<ProfileId>.<Version>.json` under the current Action Paths root. |
| Guide binding | `ActionPathId`, `Version`, `RecordId`, `ContentSha256` identify one exact local guide. `ExpectedConclusion` is that guide's existing definition, with a non-None terminal. Every required ordered expectation must correspond to the guide's action order; unchanged control IDs alone cannot rebind an edited guide. D18-COURSE-01 changes guide metadata, not this expectation shape. |
| Execution step | `StepId`, `ControlId`, `AdapterId`, `AdapterVersion`, `Inputs`. Steps match the guide's stable StepIds/control IDs in its saved order, exactly once. Adapter IDs name registered typed adapters, never procedures. Registry metadata separately declares automatic/operator-required/excluded support and reason. An operator-required step needs explicit completion evidence; it cannot silently succeed. |
| Typed input | `Name`, `Type`, `Binding`. Each adapter declares exact allowed names, semantic types and bounds. Binding is one strict variant: `{Kind:Literal,Value:<typed scalar>}`, `{Kind:Prompt,PromptId:<registered name>}`, `{Kind:Fixture,FixtureId:<local registered fixture>}`, or `{Kind:PriorOutput,StepId:<earlier step>,OutputName:<declared output>}`. No arbitrary expressions, paths, credentials or original inventory keys. Item/SKU references select a validated item type, never substitute for durable entity identity. |
| Run record v1 | `SchemaVersion=1`, `RecordKind=ExecutionRun`, `RunId`, `Revision`, `RecordId`, `PreviousRecordId`, `PreviousSha256`, `WarehouseId`, `StationId`, `CreatedByUserId`, `CreatedAtUTC`, `ContextSha256`, `Guide`, `Profile`, `PackageSetVersion`, `PackageBuilds`, `Mode`, `State`, `ReasonCode`, `Recording`, `Steps`, `ContentSha256`. Profile binding uses `ProfileId`, `Version`, `RecordId`, `ContentSha256`; package rows use `PackageId`, `BuildIdentity`. Modes are RunAll/StepThrough. States are Ready/Running/Stopped/Completed/Blocked/Failed/Unknown; Completed describes dispatch, never verified business success. Store immutable revisions in `Runs/<RunId>.<Revision>.json`. |
| Fresh run evidence | `Recording` is `{}` before capture, then contains fresh `ActionPathId`, `SequenceId`; finished step rows contain `StepId`, `ControlId`, `State`, `ReasonCode`, `ActivityId`, `SourceEventRefs`, `Outputs`. States are Completed/OperatorCompleted/Blocked/Failed/Unknown. Reuse the existing source-reference schema. `Outputs` is an array of `{Name,Type,Value}` using declared names/types and validated values only. Original observation IDs are provenance, never replay outputs. ContextSha256 binds the captured runtime/session without storing credential material or executable destinations. |

**Operator-required Production completion (D18-REPLAY-01 items 2–6).** Execution profile v1 may name
`PRODUCTION_RUN_COMPLETE` as its own version-1 adapter with empty Inputs.
Its registry classification is operator-required. Capture the destination
selection after this step becomes eligible. Only the ordinary Production
Complete Run button may perform completion. An explicitly selected worksheet
output takes precedence over the Process filter, including outside replay.
Preserve the Process default when no output is selected.

An execution containing this step uses run schema v2. All v1 fields and limits
apply. Add `OperatorClaims`, an ordered array of at most 256 records with exact
fields `StepId, BindingId, Kind, SelectionSha256, ActivityId, OwnerValidated, AfterObservation`. Allocate a fresh
unique BindingId in an immutable eligibility revision for that StepId. The
three remaining string fields start empty and OwnerValidated starts false. Explicit confirmation fills Kind
(`ReusableProcess` or `WorksheetOutput`) and the SHA-256 of the owner-resolved
prepared selection. An ordinary click may associate one freshly recorded
ActivityId before its first business write. The owner sets OwnerValidated once
when its actual resolved target still matches immediately before completion.
AfterObservation is zero at eligibility. Confirmation fixes it to the number of
records already present in the same fresh sequence (0–512). Only a later
REQUESTED record can be claimed.
Both the early claim and this write-boundary validation are required for credit.
Each field can be filled once.
Prior claims and immutable run, guide, profile, context and recording bindings
survive subsequent revisions. V1 stays readable and has no claims.

The Operations binding lives only with the captured form, Workbook object,
session and destination. Reusable confirmation binds the checked-in local
batch/node instance and its prepared inputs and actual outputs. Worksheet
confirmation binds a unique local staging marker and the prepared input/output
state. Any marker used for Training is separate from the output System_Key,
which the ordinary completion owner still creates. The marker has no effect on
ordinary work or permission and never travels in a guide. Duplicate, replaced,
changed or ambiguous selection cannot earn credit. Stop, close, abandonment
and context loss revoke live attachment. Reopening may inspect persisted claims
without resuming or attaching a later action. An in-flight ordinary owner keeps
its own authorization and safe return boundaries.

An explicit check may resolve the same claimed activity later while this run
remains eligible. Require the matching REQUESTED and CONFIRMED in its fresh
sequence and every exact submitted Inventory source applied in the loaded
destination publication. Append one OperatorCompleted step row. Before proof
the step remains unfulfilled. Retain partial/refused outcomes, stop later work
on refusal or context loss, and leave unrelated ordinary work independent.
Check and Verify are read-only with respect to business state. Repeated checks
cannot dispatch or duplicate credit. Whole-guide Verify uses the credited
activity for each completed operator step. Historical evaluation retains its normal rules.

Run verification retains the existing immutable evaluator result format and exact
guide/recording binding; it must select this run's fresh recording. A runner stores
no independent success Boolean that could override evaluator evidence. Admin result
index/transfer extensions remain B work; their future schemas must reference these
identities without weakening source visibility or changing old guide/journal files.

B0 adapter registry v1 uses each registered ControlId as its AdapterId, with
AdapterVersion1. It covers Receiving Open/Refresh/Clear/Select item/Add selected/
Confirm writes through their ordinary handlers. Select item takes `SourceEntity`
(InventoryEntity), bound to the registered `RECEIVING_SOURCE_ENTITY` prompt: choose
one exact currently available entity in the captured training runtime at setup;
never serialize its original key into the profile or infer identity from SKU/row.
Add selected takes `Reference` (RequiredText, 128 characters), `Quantity`
(PositiveDecimalText, 32 characters, invariant dot, no exponent, at most 10^12),
`Location` (RequiredText, 128), `LotNumber` (OptionalText, 128), and `Condition`
(ReceivingCondition: ordinary Receiving choices). Text inputs exclude control
characters. Decimal text preserves existing JSON
wire support; validation precedes conversion to the owner's numeric input.
These B0 inputs use Literal bindings except the entity Prompt; other registered
bindings/controls remain required B coverage, never silently successful exclusions.

Protect real packaged callbacks with focused RED/GREEN, including permissions,
training isolation, inputs/identity, context loss, nested entry, partial effects,
recording policy, transfer/version changes and saved results. Receiving with exact
applied-event proof and Admin Seed in a newly generated runtime are early examples,
not the complete replay inventory. Finish complete approved coverage, packaged XLAM/
compile/layout/static-maintenance/live-role/full Release 1 chain, current GREEN
regressions, captured binding/restart and visible operator comparison including
multiline/long values and incomplete runs. Replay complements these gates; it proves
the specified conclusion in the tested context, not the whole system universally.
Commit/push completed slices. RUN-SCALE-01/RUN-UI-01 were separately approved
2026-10-11; their implementation and acceptance remain required.

**Approval boundary:** The A/B split and this execution contract are approved.
Further material changes require a new explicit decision. Implementation, B0
proof and acceptance remain outstanding.

**Approved 2026-09-07 -- Slice 4be synthesized contract.** The user approved the
detailed shared Events contract, including comprehensive Operations/Admin
coverage, one versioned Action Path with How-To, Diagnostic and Compare both
presentations, dedicated Event Tracking Settings, and personal view selection.
This decision replaces the earlier curated-only D18 and the after-R1 deferral
of comprehensive Viewer history. Curated authoring/search/version/export/import
is retained within this contract; captured observations and diagnostic results
remain distinct from authored instructions.

The inactive replacement-only proposal is superseded. D5 Core command ownership,
D12 packaging, D13 test-first gates and D19 required-audit/retention boundaries
remain binding. Contract approval authorizes implementation in tested slices; it
does not claim runtime implementation, deployment or user acceptance.

**Semantic inheritance:** More-specific plans, controls, implementation records
and tests may clarify, implement, test and constrain these rules, including
newly discovered controls. They must name their governing rule and preserve its
meaning. A contradiction or material weakening requires an explicit approved
architecture decision here before implementation, then synchronized Plan 022
and controls updates. A plan edit, generated report or handoff cannot supply
that decision. Tightening a test or recording a discovered control within the
existing rules does not require repeat approval.

**Considered critique, 2026-09-07:** Events remain observations, owners determine
business effects, and How-To/Diagnostic presentations do not execute recovery.
The ownership, structured-evidence and re-entrancy details below clarify these existing
boundaries. Suggested executable Navigate/Retry/Repair/Override Action Path
types are not adopted. D18-REPLAY-01 now permits explicit Run to dispatch registered
ordinary workflow commands in a generated Training runtime; arbitrary execution,
generic repair/override and automatic retries remain prohibited.
RetryAllowed describes matching an observed retry, never permission to retry.

**Operator entry:** Operations > Viewer > Events retains the accepted inventory,
Events and ListBox->Table surfaces. Selecting an event opens Event Detail;
**Show Action Path** defaults off per form session and reveals related steps
using the preferred view. **Action Paths** opens the searchable guide/recording
library. Missing observations say **Recorded controls unavailable**; the user
may still read an authored guide, whose provenance remains visible.

**Shared foundation and ownership:**

- Core owns publication orchestration, authenticated projection reads, authorized
  configuration commands, and a separate non-authoritative user-activity append
  service. Inventory and Designs Domain retain canonical event/state authority.
  Operations owns Viewer and its role handlers; Admin owns its handlers and
  policy/profile editor. D12's five packages remain; Core/Domain gain no UI.
- Viewer reads published projections and the selected warehouse training library.
  Open/Refresh/filter/detail/path presentation/diagnostic actions never open canonical
  workbooks, process inboxes, repair data, or trigger publication. The ordinary
  publisher uses existing owning read boundaries. Guide/profile saves write only
  the training library; personal preferences write only local UI state. Explicit
  Run alone may dispatch ordinary owners and their normal business writes under
  D18-REPLAY-01; the runner gains no canonical authority.
- Repeated launch reuses Viewer and captured role workbooks. Every action checks
  its captured warehouse, invSys session and role workbook where applicable.
  Sign-out, target change or loss of that binding invalidates loaded content and
  terminates active recording as incomplete; no ActiveWorkbook redirection.
  D13 verification,2026-10-02: Complete Run's initial binding gap is confirmed by
  the real packaged handler (80 PASS/9 FAIL/89, with all68 prior checks retained).
  Target/session/sign-out changes after Check In still reached the owner; a
  replaced session actually consumed inventory. The existing shared binding guard
  now runs before either completion branch. Unpromoted complete-binding01 passes
  89/89, shared42/five compiles, three reviewed refusal captures and normal cleanup/
  delayed zero native audits. Only frmProduction changes among283 packaged
  components. Static metrics/28 caps are unchanged; three schemas/377 parses pass.
  This enforces the existing rule, adds no observation contract and proves only
  the tested initial reusable binding cases. New-hash smoke86 and layout18 requested
  pairs/six activated pages/two actual sizes also pass; all six PNGs exactly match
  the previously reviewed empty-form captures. Preservation/closure/delayed audits
  pass. New-hash full-chain32/live-role48/warehouse creation15 also preserve every
  prior ordered PASS result, with settings/reports restored, pins preserved,
  closed Excel and delayed zero native audit. Later yields, closed-workbook entry,
  partial submissions, new-hash Check In regression and full acceptance remain
  open. Exact RED/GREEN/build evidence is in
  `tests/integration/plan022_slice4be_production_complete_results.md`.
  Further D13 test-only verification,2026-10-02: unchanged complete-binding01
  produces126 PASS/24 FAIL/150, preserving all89 prior checks. Sign-out and loss
  of the current Core Production capability after the real pending UI yield or
  AvailableQuantity/EntityKind read return still alter owner staging/projection;
  writer refusal arrives later. Exact input balances are preserved in these six
  cases. D-NAS governs the Core capability boundary; D5's Config-command rules
  are not substituted for it. Six new captures, shared42/five compiles, fixture/
  settings/package preservation, unassisted closure/delayed zero audit and static
  three schemas/378 parses pass. Carrying existing captured-context/Core capability
  checks through these boundaries constrains this rule under semantic inheritance;
  no new observation, authority, permission or rollback contract is introduced.
  Correction verification,2026-10-02: unpromoted complete-continuation01 passes
  150/150 through the actual handler with owner counters before the first guard.
  An owner-only binding on the existing action context rechecks captured context
  and current Core capability at entry, after the pending UI yield and through
  the existing selected-Process Check In read continuation. It creates no activity.
  All six interruptions preserve owner/projection state at the boundary and exact
  input balances; pending-yield interruption never enters the completion owner.
  Six new refusal captures, shared42/five compiles, preservation, unassisted closure
  and delayed zero native audit pass. Cold build changes exactly three of283
  components. Static adds one small-class method/nine lines for owner-only binding;
  all28 oversized module caps and dynamic-call counts remain unchanged. Three
  schemas/378 parses pass. This is accounted implementation growth under existing
  semantic inheritance, not a new contract or a maintenance-cap exception.
  On this same candidate, Check In629, packaged smoke86 and layout18 requested
  size/page pairs across six activated/maximized pages pass. Prior ordered PASS
  results and geometry are retained; all six layout PNGs match previously reviewed
  empty-form captures exactly. Pins/settings/reports are preserved with natural
  closure and delayed zero native audits. Same-candidate full-chain32/live-role48/
  warehouse creation15 also retain all prior ordered PASS results with restored
  settings/reports, preserved pins, closed Excel and delayed zero native audit.
  Closed-workbook entry, reentrancy, later
  partial submissions and tracking acceptance remain open; exact evidence is in
  the same integration record.
- Preserve exact source identities and immutable System_Key, every contributing
  event line, and unknown user columns through normalized header lookup.
  ActivityId, SequenceId and ActionPathId identify only their own records.
  No canonical business-event schema change or legacy-inventory import is proposed.

**Observation semantics and structured evidence:**

- A record states an observed fact and context; its publication never authorizes,
  schedules or performs a business/configuration/deployment mutation, repair,
  retry, guard override or automatic navigation. The shared layer validates and
  records evidence; the existing workflow/Domain owner alone determines effects,
  blockers, allowed next actions and canonical outcomes.
- The coverage catalog adds logical OwnerId and stable EventCode for each
  supported observation/outcome, plus severity, data-effect mapping, sanitized
  operator explanation and advisory next step. Source handler names belong in
  the maintained developer catalog, never in ordinary Viewer payloads. OwnerId
  is a registered logical workflow identifier, not an executable target.
- Extend the required activity envelope with OwnerId, EventCode, Severity
  (Info/Notice/Warning/Blocked/Error), and DataEffect (Changed/Unchanged/Unknown).
  EventCode identifies the kind of observation; RecordId/ActivityId identify
  immutable instances. SequenceId is optional outside recording; otherwise it
  joins the actor/warehouse interaction. ActivityId always correlates an attempt,
  its result and its source-event references. Optional source references are
  empty when none exist, not fabricated IDs or null-looking string values.
- Known fixed codes supply UserMessage and NextStep from the catalog; store only
  allowlisted cause codes and source references, never raw Err.Description,
  arbitrary TechnicalDetail, entered data or hidden security material. Existing
  permitted business-detail fields retain their separate profile contract.
  Unsupported outcome detail is explicitly unavailable, not invented diagnosis.
- DataEffect is reported by the owning boundary from facts it actually knows.
  Handler entry defaults Unknown. Confirmed pre-write rejection/read-only action
  may report Unchanged; confirmed applied mutation may report Changed. A partial
  failure or mere submission acknowledgement cannot imply a clean rollback or
  completed Domain effect. Uncertain status remains Unknown with guidance to
  inspect the owning workflow. Severe findings retain code, operation, context,
  plain explanation and uncertainty; logging must not swallow existing errors.
- Use a re-entrancy guard inside the shared observation path. Logging/preview/
  rendering failures cannot recursively log themselves, reopen forms or cause
  business actions. Same record ID is idempotent; distinct repeated user actions
  retain distinct ActivityIds. Coalesce only repeated tracking-failure notices
  within the same ActivityId; never deduplicate away attempts or owner errors.
  Closing/cancelling a guide or recording never invokes or retries a workflow.
- Diagnostic R1 scope stays the approved evaluation of already permitted
  projection/training evidence. The critique's broader connectivity/lease/repair
  tools are not implicitly authorized. Any future command belongs to its owning
  workflow, with its own authorization, contract decision and D13 evidence.

**What is tracked and published:**

**Inventory coverage refinement (2026-10-21, D18 semantic inheritance):**
The existing Admin Add/Edit Inventory surface is covered through its captured
operator workbook and invSys session. Navigation observations use logical owner
`ADMIN_INVENTORY` and capability `ADMIN_MAINT`: `ADMIN_INVENTORY_OPEN` (Add/Edit
Inventory, OPENED only after presentation), `ADMIN_INVENTORY_ADD_MODE` (Add Item Mode,
SELECTED), `ADMIN_INVENTORY_EDIT_MODE` (Edit Item, SELECTED), and
`ADMIN_INVENTORY_CLOSE` (Close, CLOSED for Cancel or window close). Successful
presentation, mode changes and dismissal assert no canonical change (Unchanged);
the REQUESTED entry observation remains Unknown.
Programmatic configuration, repeated activation, Hide after OK, and cleanup
Unload are not additional user actions. Fixed FAILED observations remain Unknown.
Existing tracking policy, per-user suppression, stale-context refusal, redaction,
non-blocking storage failure and independent guide evidence apply unchanged.
Capture the owning Core command context before optional observation work can
yield. Recheck that captured context before presentation; a closed or same-name
replacement workbook cannot substitute for the original operator workbook.

An independent recording of these exact positive navigation outcomes may satisfy
an authored `CommandCompleted` conclusion. It asserts navigation only, never
Domain application. A missing Close after session interruption remains incomplete;
the source guide cannot supply that missing observation. This clarifies the
existing D18 conclusion rule; it adds no control, authority or replay capability.

The navigation increment is not complete Inventory coverage. Selection and local
custom-field actions and the UOM prompt are defined separately below. Create
Inventory Table, Upload, Add/Edit acceptance and retirement remain pending until their
actual-handler tests and owner outcomes qualify.
Typing/filtering and programmatic selection are excluded. Modal OK only accepts
inputs: canonical completion belongs to the later owning command. Worksheet
receipt failures and partial catalog/quantity outcomes must retain uncertainty;
no completion may be inferred from a hidden form or a Boolean submission alone.
No Inventory replay adapter or changed business authorization is introduced.

**Inventory selection/local-field refinement (2026-10-21, D18 semantic inheritance):**
Catalog45 appends eight controls under existing ADMIN_INVENTORY/ADMIN_MAINT:
`ADMIN_INVENTORY_SELECT_ITEM`, `ADMIN_INVENTORY_SELECT_UOM`,
`ADMIN_INVENTORY_SELECT_QUANTITY_MODE`, `ADMIN_INVENTORY_SELECT_LOCATION`,
`ADMIN_INVENTORY_SELECT_CATEGORY`, `ADMIN_INVENTORY_SELECT_CUSTOM_FIELD`
(Navigation, SELECTED), and `ADMIN_INVENTORY_CUSTOM_FIELD_ADD` /
`ADMIN_INVENTORY_CUSTOM_FIELD_REMOVE` (Command, STAGED for a completed local
draft change). Invalid Add reports REJECTED; Remove without a selected row reports
UNCHANGED. These terminal facts assert no canonical change (Unchanged);
REQUESTED/FAILED remain Unknown. Only SELECTED/STAGED/UNCHANGED can satisfy the
corresponding independent CommandCompleted conclusion. Record no selected value,
field name/value, item identity, entered text or path in this activity envelope.

Both item dropdown and search-result selection represent the same logical
selection control. A single choice produces one correlated attempt/result, even
when MSForms delivers Change and Click. Deliberate repeated choices remain
separate actions. Typing/filtering, initialization, loading an item's dependent
fields, mode-driven defaults and cleanup produce no extra selection observations.
Existing optional-recording policy, captured context, redaction and non-blocking
failure rules apply; local staging does not create a canonical event reference.
The UOM prompt is covered by the next refinement; worksheet and Add/Edit/Delete
owning outcomes remain pending. This refinement adds observations, not permissions,
canonical authority, automatic navigation or replay capability.

**Inventory UOM prompt refinement (2026-10-21, D18 semantic inheritance):**
Catalog46 adds `ADMIN_INVENTORY_UOM_ADD` (Command, ADMIN_INVENTORY,
ADMIN_MAINT) for the existing Add UOM choice. Record REQUESTED before the prompt;
STAGED means the returned UOM was selected in the local form, whether newly
inserted or already present. Empty input/cancel is CANCELLED; the existing
post-dialog owner refusal is REFUSED. These known outcomes assert no canonical
change; REQUESTED/FAILED remain Unknown. Only STAGED can satisfy this control's
independent CommandCompleted conclusion. Recording follows the existing captured
context and policy: loss of the recording context can leave only the attempt,
never a fabricated terminal result. No entered UOM or canonical reference is
recorded. Programmatic initialization is excluded; the prompt's automatic combo
updates do not also record SELECT_UOM. A later deliberate existing-UOM choice
still records normally. This does not save the warehouse UOM catalog, alter the
existing post-dialog authority check, or authorize replay.

UOM qualification2026-10-21: actual-handler RED56/12 -> GREEN68/68; independent
guide-editor RED73/1 ->74/74 after exposing its catalog-defined REFUSED choice.
Complete seven-step and interrupted three-step recordings retain distinct
conclusions and exact provenance. Retained selections65, smoke86 and Settings202
preserve exact prior ordered checks;16 captures reviewed. Five compiles/cold start,
36 source guards, static limits and normal preserved closure/audits qualify.
See code `plan022_slice4be_inventory_uom_recording_results.md` for exact candidate
scope and exclusions. This does not accept comprehensive Inventory or4be-A.

**Inventory Add Item observation (2026-11-24, D18 semantic inheritance).**
Catalog 48 appends `ADMIN_INVENTORY_ADD` for the existing **Add Item** button
on Admin > Inventory. It is a Command owned by `ADMIN_INVENTORY` under
`ADMIN_MAINT`. The form starts REQUESTED/Unknown before validation. The
owning creation routine supplies the result. REFUSED/Unchanged is limited
to a known pre-write refusal. APPLIED/Changed requires confirmation of the
exact saved creation. PENDING/Unknown means submission succeeded and saved
application is unconfirmed. PARTIAL/Changed requires the owner's saved
application fact and an unfinished command confirmation. FAILED/Unknown
covers uncertain failure. Only APPLIED satisfies CommandCompleted.

APPLIED, PENDING and PARTIAL each carry the one exact submitted Inventory
event reference. FAILED may carry a single attempted or submitted reference
from that owner. REQUESTED and REFUSED carry none. Recording follows the
captured workbook, actor, session and warehouse. When recording authority
is lost, the original attempt can remain incomplete. Exclude entered item
data, quantities, keys, remarks and raw errors from optional activity. The
Add Item Mode navigation control remains a separate observation.

**Inventory Delete Item observation (2026-11-24, D18 semantic inheritance).**
Catalog 49 appends `ADMIN_INVENTORY_DELETE`, caption Delete Item, class
Command, owner ADMIN_INVENTORY, capability ADMIN_MAINT. The actual form
records REQUESTED before confirmation. CANCELLED and REFUSED are known
pre-write outcomes (Unchanged). APPLIED/Changed requires this command's
submitted Inventory event, exact saved retirement and confirmed catalog
retirement. SAVED/Changed identifies the confirmed catalog save when there
is no new event owned by this click. Both may satisfy CommandCompleted.
Only independent published source evidence can satisfy SourceEventsApplied.

PENDING/Unknown records a known submission with unconfirmed application.
PARTIAL/Changed requires a verified saved retirement event from this click
and incomplete command or catalog confirmation. FAILED/Unknown covers an
uncertain failure. APPLIED, PENDING and PARTIAL each carry one exact
Submitted Inventory reference. FAILED may carry one owner-supplied Submitted
or Unknown reference. The other outcomes carry none. An event found solely
by comparing an earlier pending payload must never be attributed to this
click. Recording authority loss can leave the original request incomplete.
Keep the reason, SKU, entity keys and entered data out of the optional
activity. D8-INV-01 continues to govern retirement and retry.

**Inventory worksheet observation refinement (2026-10-21, D18 semantic inheritance):**
Catalog47 appends `ADMIN_INVENTORY_CREATE_TABLE` and
`ADMIN_INVENTORY_UPLOAD_TABLE`, both Command/ADMIN_INVENTORY/ADMIN_MAINT.
Record REQUESTED before the real form handler's guard; recheck the captured
command context after observation before invoking the existing owner. Owners
return fixed primitive outcome facts separately from their operator report;
recording never parses that report or derives success from Hide or a Boolean.

Create reports SAVED only after the existing owner confirms its saved local
table and completes the presentation steps; canonical DataEffect is Unchanged.
REFUSED identifies a known pre-write refusal (Unchanged). PARTIAL means local
changes may remain or saving/completion is unconfirmed (Unknown); FAILED is
Unknown. There are no canonical source references. Only SAVED is a positive
CommandCompleted result; it does not assert inventory application.

Upload reports EMPTY for no pending rows and REJECTED for whole-selection
preflight refusal (both canonically Unchanged). REFUSED is a known initial
authority/target refusal (Unchanged). CONFIRMED requires the existing owning
commands' exact durable completion and the operator result save; it has Unknown
DataEffect because a retry may confirm previously applied work. PARTIAL/FAILED
retain Unknown and never assert rollback or complete batch application. Only
CONFIRMED is positive CommandCompleted. Record every distinct exact Inventory
event ID actually returned by the owning submission/receipt path, including
contributing work before a partial failure; no ID is recovered by payload matching,
human-report parsing or by treating a merely planned event as submitted. Use the
existing four-field source envelope and its Submitted/Unknown meaning. Catalog-only
edits may legitimately return no event reference. SourceEventsApplied still
requires independent published proof and cannot follow from CONFIRMED alone.

Existing policies, per-user suppression, captured context, non-blocking storage,
redaction, exact identity, unknown columns and authority/receipt semantics remain.
Context loss may leave only the attempt. Programmatic Hide/cleanup creates no
Close action. Fixed explanations contain no entered value, table/path or raw
error. This adds no replay adapter or permission. Packaged D13, partial/retry
evidence and independent guide qualification are pending.

Qualification checkpoint2026-10-21: worksheet observation implementation is draft,
not compiled or accepted. Create's completed RED prefix is65 PASS/8 FAIL; its run
then fails Upload fixture setup. A separate Upload cohort completes69 PASS/17 FAIL,
including three Config byte comparisons requiring scoped diagnosis. Native shutdown
was delayed after TerminateProcess returned error5 at07:56:40Z; desktop
monitor counters remained zero. The controller later confirmed closure and settings/
package preservation at08:02:23Z; the delayed native audit is clear. The cause is
unresolved and the intervened shutdown is not normal-closure acceptance. No GREEN
is claimed.
Exact scope is in `plan022_slice4be_inventory_worksheet_recording_results.md`.

Selection qualification2026-10-21: RED40/25 -> GREEN65/65; independent guide75
proves complete15-step and interrupted13-step observations. Retained boundaries151,
Catalog/Edit50, smoke86 and Settings202 preserve exact prior ordered checks;
16 guide/Settings captures were reviewed. Build, static limits, preservation and
normal closure/audits qualify. Exact scope is in the code
`plan022_slice4be_inventory_selection_results.md`;4be-A remains incomplete.

Navigation evidence2026-10-21: actual Ribbon/form RED32/31 -> packaged GREEN63/63
with the same ordered checks. Catalog44/190 preserves all186 prior definitions.
Normal preserved closure, five compiles/cold start, source guards and static
limits qualify; current smoke86 and Settings202 retain exact prior checks, with
ten reviewed Settings captures. Inventory visible/guide and remaining release
gates stay open.
The code `plan022_slice4be_inventory_recording_results.md` records exact evidence
and excluded test-adapter attempts. This is not comprehensive Inventory acceptance.

**4be.1 Complete Run action-entry prerequisite (D18 clarification; acceptance pending):**
Loading and entry nested within an active Production action are not independent
operator completion attempts. The actual Complete Run handler must suppress them
before staging, owner reads or inventory submission, preserving the state and
message of the active action. A normal outer completion retains ownership until
its yielding work finishes, restores the prior loading/busy flags on every exit
and reports its own result. A later deliberate click remains a separate attempt.
This constrains existing D18 action-entry semantics under semantic inheritance;
it adds no observation/catalog entry, permission, automatic retry or inventory
rollback. D13 must invoke the actual handler with loading/busy flags and from the
real pending UI yield, proving owner-entry counts and exact inventory effects.
D13 verification,2026-10-02: unchanged continuation01 yields169 PASS/16 FAIL/185,
preserving all150 prior ordered PASS results. Loading and busy entry complete and
consume inventory; loading also changes its flag. A recursive click reaches the
completion owner twice and leaves completed output with a Check In refusal,
although exact inputs are consumed only once. Three new captures, shared42/five
compiles, preservation, natural closure/delayed zero audit and unchanged static
metrics/28 caps with three schemas/379 parses pass. The typed completion entry
helper now suppresses loading/busy calls and holds the outer guard across yields.
Unpromoted entry02 passes185/185, retaining all169 prior passes; three reviewed
captures, shared42/five compiles, preservation and normal closure/delayed zero
audit pass. Cold build preserves282 old components, changes the form and adds one
helper. Static growth is one small module/procedure and25 lines; oversized caps
and dynamic calls are unchanged, with three schemas/379 parses passing.
Test-only expansion on unchanged entry02 passes206/206, retaining all185 prior
ordered passes. A forced error at the real reusable pending yield reaches the
caller with all five error fields unchanged and guards restored; boundary state
and exact inputs are preserved. A separate click completes once without reopening
or resetting flags. Two captures were reviewed; the fault still displays the
pending message, not a new operator error presentation. Check In629 retains all
prior ordered passes. Both gates preserve packages/settings and close normally
with delayed zero native audits. Static metrics/caps are unchanged, with three
schemas/379 parses passing. Same-candidate smoke86 and layout18 pairs pass; six
images match previously reviewed captures. The chain fails with a native Excel
crash during canonical inventory projection rebuild: warehouse15 passes, live-role
32 PASS/1 harness failure, chain5 PASS/1 harness failure. Assisted fixture cleanup
preserves saved bytes; settings/reports/packages are restored. This is neither
product RED nor desktop error5. The native failure requires investigation before
chain acceptance. Closed-workbook, worksheet interruption, partial-submission and
completion acceptance remain pending.
Subsequent diagnostic comparison: a second broad chain repeats that native
failure. Existing same-session controls pass35/35 both traced and untraced; a
diagnostic-only Full option retains all ordered live-role checks and passes48/48
untraced. All three preserve prior checks, close normally, restore settings and
retain report/package bytes with zero delayed native events. Core/Inventory
Domain compiled-source hashes are unchanged. These results do not prove a native
repair or full-chain acceptance; investigate the preceding Admin/source-creation
context before another broad attempt. The hypothesis introduces no architectural
exception or runtime change.
Static verification retains all metrics/28 caps and passes three schemas/379 parses.
Further verification-tooling evidence: an actual-chain-prefix test records
3 PASS/1 expected exit-boundary FAIL because Admin Excel remains after Quit when
the next source stage can start. Adding the existing cleanup wait at that boundary
passes4/4, preserving the three Admin checks, package/settings bytes, natural
closure and delayed zero native audits. Separate setup diagnostics with natural
exit waits retain Admin3/source15/live48. This changes no architectural or product
contract and makes no product RED/native-cause repair claim. The unchanged entry02
packages subsequently pass the corrected chain32/live-role48/warehouse15, retaining
all prior ordered checks, normal unassisted closure, package preservation, restored
settings/reports and delayed zero native audit. Earlier failure evidence remains;
full Slice4be acceptance and Complete Run's remaining coverage are not established.
Static metrics/28 caps are unchanged, with three schemas/380 parses passing.
Native closure verification,2026-10-02: unchanged entry02 passes258/258, preserving
all206 prior ordered checks and adding52 assertions through the actual handler.
At entry the form survives workbook closure and visibly refuses the stale binding
on one delivered click. At the pending yield and two inventory-read returns,
native closure dismisses the form; no dismissed controls are queried or recreated.
Every case returns with zero later reads/reinitializations and preserves owner
state, exact inputs, saved operator bytes and the unrelated workbook. No activity
is redirected. One surviving-form refusal capture was reviewed. Five compiles,
settings/package preservation, natural closure and delayed zero native audit pass;
static metrics/28 caps are unchanged, with three schemas/381 parses passing.
This adds evidence under the existing contract only; worksheet completion,
partial-submission facts, observations and full acceptance remain open.
Existing completion
validation, one selected Process and captured context/Core permission rules remain
authoritative. Exact evidence is in
`tests/integration/plan022_slice4be_production_complete_results.md`.

**4be.1 Production lifecycle observations (implementation in progress):** Under the
existing discovered-control and owner-evidence rules, catalog13 adds exactly
`PRODUCTION_PROCESS_SAVE`, `PRODUCTION_PROCESS_RELEASE`,
`PRODUCTION_PROCESS_OBSOLETE`, `PRODUCTION_RECIPE_SAVE`,
`PRODUCTION_RECIPE_RELEASE`, and `PRODUCTION_RECIPE_OBSOLETE`, preserving
versions1-12. OwnerId is `PRODUCTION_DESIGN_LIFECYCLE`, role Production, class
Command, capability PROD_POST with its existing ADMIN_MAINT alternative. Surfaces
are Operations > Production > Process Designer / Recipe Designer. Captions remain
Save Draft, Release and Obsolete; EventCode is ControlId + `_` + OutcomeCode.
Only the actual user handlers observe these actions; shared submission helpers,
worksheet imports, setup and programmatic refresh are not additional clicks.

Require the live captured operator workbook and unchanged target/session before
draft identity generation, validation, confirmation or submission; check current
capability before mutation. Recheck context after confirmation and other yielding
boundaries. Current-context denial is observable; stale context must not emit
under a replacement binding. Tracking-off/failure cannot block an otherwise
authorized workflow. Do not persist names, descriptions, payloads, entered notes,
paths or generated definition/component identities in activity records.

REQUESTED is Info/Unknown. REJECTED is Warning/Unchanged for confirmed local
pre-submission validation; DENIED is Blocked/Unchanged; CANCELLED is
Notice/Unchanged for declining Release/Obsolete confirmation. Those four outcomes
have empty references. PENDING is Notice/Unknown after confirmed submission when
the existing processing/projection/refresh command does not finish successfully.
CONFIRMED is Info/Unknown when that owning command finishes successfully; it is
not proof that this event changed Designs. FAILED is Error/Unknown and retains
any possibly submitted event identity with its actual submission state. Never
parse report text, counts or current definition status to claim Domain application.

SourceEventRefs uses the existing four-field envelope with registered SourceKind
`Designs` for these six controls. Preserve the exact generated EventId and captured
warehouse. PENDING/CONFIRMED require a nonempty Submitted reference; FAILED may
retain Submitted or Unknown only when the owner reached a write attempt. Do not
invent a source ID after failure or record an unused pre-write generated ID.
Inventory references remain invalid for these controls, and Designs references
remain invalid for existing Inventory controls. Unknown fields, duplicate IDs,
unsupported sources/states and cross-warehouse references remain rejected.
The owning submission path exposes typed local facts and declared primitive
cross-package results; canonical business-event schemas stay unchanged.

For these exact six controls, only CONFIRMED is a positive CommandCompleted fact.
SourceEventsApplied still requires every exact referenced event in an available
owning published source. Designs applied evidence requires a complete nonempty
Designs Business event group: each contributing line has its exact EventID,
matching WarehouseId, nonempty AppliedAtUTC and positive integer AppliedSeq,
and matches its corresponding published outcome. Retain complete line count/hash;
SystemKeys is empty for Designs, with no invented inventory identity. A current
Process/Recipe status, another event, submission or processor count is insufficient.
Missing submitted IDs yield Awaiting only with complete available Designs coverage;
unavailable/omitted required evidence remains Incomplete. Reads/evaluation never
open authority, process queues or publish. Imported origin evidence stays origin-only.

Required D13 evidence includes all six actual packaged handlers, fixed metadata,
retained catalog versions, confirmed/pending/uncertain references, denied/rejected/
cancelled outcomes, tracking-off, re-entrancy and stale target/session/workbook
guards; preserve unknown workbook columns and existing local-draft semantics.
Published Events, recording, How-To/Diagnostic and Designs applied/awaiting/
incomplete cases require their own packaged evidence before acceptance. This
clarifies discovered controls under D18; it does not change permissions or authority.

**4be.1 Production designer draft observations (implementation in progress):** The
reachable Process Designer and Recipe Designer New, Clear and Validate handlers
inherit the observation/context rules above. Catalog 12 adds
`PRODUCTION_PROCESS_NEW`, `PRODUCTION_PROCESS_CLEAR`,
`PRODUCTION_PROCESS_VALIDATE`, `PRODUCTION_RECIPE_NEW`,
`PRODUCTION_RECIPE_CLEAR`, and `PRODUCTION_RECIPE_VALIDATE`, preserving catalog
versions 1-11 exactly. OwnerId is `PRODUCTION_DESIGNER`, role Production, class
Command, capability PROD_POST with the existing ADMIN_MAINT alternative. Fixed
surfaces are Operations > Production > Process Designer / Recipe Designer;
fixed captions match the existing buttons: Process Designer has New Process,
Clear and Validate; Recipe Designer has New Recipe, Clear and Validate Recipe.
EventCode is ControlId + `_` +
OutcomeCode. These controls have no source-event references or Domain-applied
terminal fact. They never persist draft text or generated design/component IDs
in activity payloads.

REQUESTED is Info/Unknown. New/Clear success is STAGED, Validate success is
VALIDATED and invalid draft validation is REJECTED (Warning); each is Unchanged
with respect to saved definitions, explicitly described as local draft staging
or validation, following the existing Settings staging distinction. DENIED is
Blocked/Unchanged. FAILED is Error/Unknown and preserves uncertainty. COMPLETED,
CONFIRMED and APPLIED are not supported outcomes for these controls. Save,
Release, Obsolete and other Production controls remain separate coverage.

Before any draft reset/validation, require the original live operator workbook,
captured target/session and current Production/Admin capability. Stale target,
session or closed workbook refuses the action without retargeting or emitting
under a replacement context; current-context capability denial may be observed.
Disabled/unavailable optional tracking must not block an otherwise authorized
action. Internal draft helpers and initialization never masquerade as clicks.
Packaged tests must invoke the six actual handlers, preserve saved authority and
unknown workbook columns, distinguish valid/rejected validation, cover disabled
tracking and stale bindings, and retain prior catalog versions. This is a D18
discovered-control refinement, not an amendment to authority or permissions.

**Explicit diagnostic terminal facts for the six Production draft controls:**
Following the existing registered-owner rule and Settings staging distinction,
the exact Process/Recipe NEW and CLEAR controls above use STAGED as their positive
CommandCompleted outcome. The exact two VALIDATE controls use VALIDATED. The
expectation editor must offer that supported outcome for each validation control.
REQUESTED, REJECTED, DENIED and FAILED are never positive terminal facts. A
stopped, intact recording and an explicitly authored matching expectation remain
required; do not classify other controls by an outcome suffix, severity, message,
handler return or DataEffect. A successful diagnostic retains the display
"Command completed; Domain application not asserted" and the original local-draft
observation. SourceEventsApplied cannot conclude from these empty-reference
observations. Recording preserves exact original action order. Events publication
preserves exact original records, control/outcome identities, captions, correlation
and timestamps under the existing activity-group wire contract. This extends the
existing D18 owner map to discovered controls; it does not change their actions,
observations, saved authority or required permissions.

**4be.1 UOM workbench observation (discovered-control refinement):**
Under D18's comprehensive coverage, captured-context and owner-fact rules,
catalog15 adds `PRODUCTION_UOM_EDIT` for `mBtnUomCatalogSend_Click`, caption
**Edit UOM Catalog on Sheet**, surface Operations > Production > Production
Settings > UOM Catalog. Preserve catalogs1-14. OwnerId is
`PRODUCTION_UOM_STAGING`, role Production, class Command. Recheck the existing
launcher's PROD_POST capability in the captured current context before opening
staging; this does not confer Core catalog-publication permission.

REQUESTED is Info/Unknown before current-context permission and staging validation.
The owning worksheet boundary reports OPENED for a newly created workbench and
REUSED for an existing or reopened draft, both Info/Unchanged with respect to
saved authority. REJECTED is Warning/Unchanged for invalid or ambiguous staging;
DENIED is Blocked/Unchanged before mutation; FAILED is Error/Unknown without a
rollback claim. EventCode is ControlId + `_` + OutcomeCode. Only OPENED and REUSED
are positive CommandCompleted facts. Empty source references cannot establish
SourceEventsApplied. COMPLETED, CONFIRMED, STAGED, VALIDATED and APPLIED are not
supported outcomes for this control.

Use the original live captured workbook and warehouse/session. Stale context,
sign-out or closed binding refuses action without attributing it to a replacement
context. Loading and re-entrant entry produce no duplicate action. Optional
disabled/unavailable tracking must not block an authorized workbench operation;
unavailable tracking is visibly reported. Store fixed explanations only: no UOM
rows, cell values/formulas, workbook paths, entered notes or source-event identities.
The approved workbench reuse/preservation contract and Core authorization remain
unchanged. Packaged actual-handler RED/GREEN and published Action Path evidence
are required; discovery/registration does not establish acceptance. This is a
semantic-inheritance clarification, not a new permission or authority boundary.

**4be.1 Process requirement/output observations (discovered-control refinement):**
Under the approved D18 local-draft and semantic-inheritance rules, catalog16 adds
`PRODUCTION_PROCESS_REQUIREMENT_ADD`, `PRODUCTION_PROCESS_REQUIREMENT_UPDATE`,
`PRODUCTION_PROCESS_REQUIREMENT_REMOVE`, `PRODUCTION_PROCESS_REQUIREMENT_UP`,
`PRODUCTION_PROCESS_REQUIREMENT_DOWN`, `PRODUCTION_PROCESS_OUTPUT_ADD`,
`PRODUCTION_PROCESS_OUTPUT_UPDATE`, `PRODUCTION_PROCESS_OUTPUT_REMOVE`,
`PRODUCTION_PROCESS_OUTPUT_UP` and `PRODUCTION_PROCESS_OUTPUT_DOWN`, preserving
catalogs1-15. OwnerId is `PRODUCTION_DESIGNER`, role Production, class Command,
existing PROD_POST capability with the existing ADMIN_MAINT alternative. Surfaces
are Operations > Production > Process Designer > Requirements / Outputs; captions
are Add, Update, Remove, Up and Down. EventCode is ControlId + `_` + OutcomeCode.

REQUESTED is Info/Unknown before current-context permission and local validation.
STAGED is Info/Unchanged with respect to saved definitions when the owner finishes
the requested local row edit. REJECTED is Warning/Unchanged when validation fails,
Remove has no selected row, or movement has no valid source/destination. This is
not a claim that every editor field was untouched: preserve existing identity
generation, output identity/yield normalization before validation, and Remove's
editor reset even with no selected row. Never infer local rollback from rejection.
DENIED is Blocked/Unchanged before editing; FAILED is Error/Unknown with a visible
instruction to inspect the current draft, not a rollback claim.

Preserve the existing Update lookup by component identity, remembered-selection
fallback and append behavior when no row resolves. Add clears its editor after
success; Update retains it. Existing trimmed fields, ACTUAL/FIXED quantity rules,
whole-UOM validation, output catalog validation, generated component identities
and output yield-default behavior remain. Output removal clears only that output's
local regulation; movement preserves component identities, selection-following and
the existing helper's instruction-ordinal normalization. No implicit draft save,
release, Config publication, inventory action or new authority is introduced.

Before identity generation, normalization or any edit, require the original live
captured workbook, unchanged warehouse/session and current capability. Stale,
signed-out or closed binding refuses without redirecting or recording under a
replacement context. Loading, re-entrancy, initialization and programmatic control
changes do not create extra actions. Disabled or unavailable optional tracking
cannot block authorized edits; unavailable tracking is visibly reported. Activity
contains no names, quantities, UOM choices, component/design IDs, selected-row
values, workbook paths or source-event references.

For exactly these ten controls, only STAGED is a positive CommandCompleted owner
fact. REQUESTED, REJECTED, DENIED and FAILED cannot conclude; COMPLETED, CONFIRMED,
VALIDATED and APPLIED are unsupported. Empty source references cannot establish
SourceEventsApplied. Packaged actual-handler tests must protect existing edit and
rejection side effects, captured-context/permission guards, nested suppression,
optional tracking, redaction, immutable records, saved authority and unknown
workbook columns. Publication, original recording order and How-To/Diagnostic/
Compare both require separate evidence. This records discovered controls within
the approved contract; it does not amend authority, permissions or saved semantics.

**4be.1 Check In observation (discovered-control refinement,2026-10-01; catalog and handler integrated, broader acceptance pending):**
Under approved D18 semantic inheritance, catalog25 shall add the existing
`PRODUCTION_RUN_CHECK_IN` Command, caption `Check In`, actual handler
`frmProduction.mBtnManagerCheckIn_Click`, owner `PRODUCTION_RUN_LOCAL`, role
Production, surface `Operations > Production > Production Run - List`, capability
PROD_POST with the existing ADMIN_MAINT alternative. Preserve catalogs1-24 exactly.
This specifies observation of the existing D14/D15 owner, not new inventory authority.

Verification checkpoint,2026-10-01: native mid-read closure observations pass212
checks after149/63 missing-record RED; the owner/interruption baseline passes404.
All prior non-observation checks remain ordered and passing. Sign-out leaves only
REQUESTED; same-context permission/workbook loss records REQUESTED/FAILED. Routed
observation verification passes157 checks, retaining101 prior non-observation
checks, including two more native closures. This changes no normative behavior.
CHECK-IN-PERMISSION-WORDING-01 is corrected in unpromoted activity03. Replacing
the temporary validation binding with shared Begin had changed initial denial
wording; exact-message actual-handler RED226/3 becomes229/229 GREEN. The wrapper
restores `Production permission changed. Reopen Production before continuing.`
only after typed DENIED, retaining denied records, owner non-entry, state/guards
and optional tracking notices. No outcome is inferred from text. Cold startup/five
compiles, one changed compiled component/282 preserved, static ratchets, smoke86
and layout18 pass. Full chain32, live-role48, Create Warehouse15 and owner/
interruption404 also pass on activity03 with exact prior results, preservation,
unassisted shutdown and delayed zero audits. The earlier212 native-closure/157
routed gates remain activity02 evidence; this correction changes only initial
DENIED presentation. Wider policy/fault and Action Path acceptance remain open.
This restores the established contract; no wording exception is introduced.
Recording/publication/independent-reader checkpoint,2026-10-01: unchanged activity03
passes reusable91/91 and worksheet101/101 after respective missing-pair RED49/1
and54/1 on routed01. Each prepares prerequisites before recording and observes
one actual Check In per separate guide-source/observed run. Actual Admin publication,
exact Event Detail selection and readers without guide-author capability pass.
How-To, Diagnostic and Compare preserve their pairing and evidence; only
CommandCompleted concludes, while SourceEventsApplied remains unavailable.
Twelve captures were reviewed, with long Production fields still clipping. This
adds verification of the existing rule, not a new contract or whole-workflow proof.
The shared Load Recipe path regression retains87/87 with preserved prior order,
five compiles, preservation, unassisted closure and delayed zero Excel audit.
Wider policy/store-fault, multiline/layout, human/NAS and Release1 acceptance remain open.

Optional-policy verification,2026-10-01: unchanged activity03 passes434/434,
retaining229 earlier checks and adding205 for disabled collection, a valid older
policy, malformed policy and an unavailable Activity store. Reusable/worksheet
owner success remains independent of tracking; permission denial still prevents
owner entry. Exact notices, identity/custom columns, no false/fallback/redirected
records, policy non-repair and preservation pass. Six new captures were reviewed;
five compiles, static ratchets and unassisted shutdown/delayed zero audit pass.
This verifies the existing rule; no new runtime behavior or new RED is claimed.
Post-REQUESTED interruption verification,2026-10-01: unchanged activity03 passes
525/525, retaining all434 prior checks. A valid external policy-version change or
blocked terminal Activity append after the real owner/REQUESTED preserves owner
success, captured context, exact notices, identities/custom columns and prior
evidence in both staging modes. The separate recording closes automatically as
Incomplete with one REQUESTED and an intact three-entry chain. Actual Admin
publication and ordinary-reader expectation/Evaluate handlers cannot conclude
Check In/STAGED from any of the four interrupted runs. Eight new captures, five
compiles, static ratchets, preservation and normal shutdown/delayed zero audit
pass. This is verification only, with no new contract or runtime correction.
Recovery/refusal verification,2026-10-01: unchanged activity03 passes629/629,
retaining525 prior checks. Missing/unknown keys are REJECTED; unavailable identity
headers and ambiguous false reusable owner results are FAILED, without successful
terminals or invented sources. Unreadable policy after REQUESTED preserves owner
success and the unfinished journal; actual Viewer Refresh reports unavailability.
After availability recovers in the same live session, actual Stop closes it as
Incomplete/UNFINISHED_ACTIONS. Ordinary-reader diagnostics cannot infer the missing
STAGED result. Ten new captures, five compiles, unchanged static ratchets,
preservation and unassisted shutdown/delayed zero audit pass. This adds evidence
under existing D18, not a new immediate-closure or restart contract. Remaining Run
controls, multiline/layout and full human/NAS Release1 acceptance remain open.

- One deliberate handler entry produces a REQUESTED/result pair when collection
  is enabled and the existing context/policy gates allow both writes. Loading,
  nested entry and invalid captured binding do not start
  owner work or redirect recording. Permission denial before owner entry is
  DENIED. Mid-action binding/permission loss is FAILED; preserve the current guard
  after every yielding read and stop subsequent owner work. FAILED is the local
  interrupted outcome, not permission to bypass Core's recording guards: after
  sign-out or warehouse/session change the attempt may have no terminal record.
  Never redirect that record into the new context or synthesize a successful pair.
- STAGED requires this attempt's positive owner result and completed local
  refresh under the still-current captured binding. For reusable runs, the owner
  must validate the selected Process, mark it checked in and freeze its batch note;
  for worksheet staging, exact-key Inventory Check writes and manager refresh
  must finish. Neither a returned Sub, status text nor an already-checked state
  proves this attempt. This outcome does not certify read freshness, inventory
  reservation, consumption, submission, application or whole-run completion.
- An explicit selection/input validation refusal is REJECTED. Failed writes,
  unavailable required surfaces, ambiguous false owner results, caught exceptions
  and interrupted refresh are FAILED. Record the outcome at the owning boundary;
  never classify by parsing status/error text. Earlier local note, allocation or
  staging changes may remain; no rollback is implied. Existing operator wording,
  selected-Process rules, validation/read order and fail-soft behavior are preserved.
- EventCode is ControlId plus `_` plus OutcomeCode. REQUESTED is Info/Unknown;
  STAGED is Info/Unchanged, REJECTED Warning/Unchanged, DENIED Blocked/Unchanged,
  FAILED Error/Unknown. DataEffect describes canonical authority, not local edits.
  Only STAGED establishes CommandCompleted for this control. Other positive names
  are unsupported. SourceEventRefs is empty and cannot establish SourceEventsApplied.
- Persist only fixed catalog text and the existing redacted envelope; no entered
  notes, Process/recipe names, inventory identities, quantities, paths, credentials,
  raw status or exceptions. Optional tracking failure must not block Check In.
  Admin policy and all three Action Path views use the shared event contract.

D13 must first show absent records through the packaged actual handler while its
owner result is independently verified, including refusal after prior success,
loading/nested suppression, worksheet exact identity/custom-column preservation
and unchanged canonical authority. Subsequent acceptance requires policy/fault,
permission/context interruption, recording/publication and independent How-To/
Diagnostic/Compare evidence, in addition to the existing packaged regression gates.
Complete Run is specified below; Print Recall remains unintegrated.

Print Recall's entry inherits D18 captured binding: before its existing report
owner or diagnostic runs, require the original open workbook, warehouse/session
and that workbook's Production sheet. A missing captured sheet must not fall
through to another open workbook. This clarifies the existing rule; it does not
accept preview/printing, report preservation, or Print Recall observations.

The same captured binding governs Print Recall's inventory-location lookup,
including supported inventory-sheet aliases. A missing captured inventory sheet
or table leaves that optional lookup unavailable; it must not read another open
workbook. This preserves the existing blank-location behavior when no local
lookup is available and adds no inventory authority or report identity contract.

D14 also governs that optional location relationship: compare opaque System_Key
values exactly, without trimming or case folding, and resolve the location within
the matched table row by its normalized header. Moving a table or reordering its
columns must not change the lookup. A near-miss key is not an entity match and
retains the existing unavailable/blank location behavior. The shared recall-log
lookup inherits the same rule. This fixes existing identity/header semantics;
it introduces no report column, identity conversion or inventory write.

Print Recall's refusal also inherits D14 preservation: an empty output table,
missing recall column or absence of recall-coded rows must be detected before
creating or clearing RecallCodesPrint. Preserve its existing tables, custom
columns, formulas and unrelated cells when refusing. This does not exempt a
successful report rebuild from D14 or approve a different report identity/schema.

Successful report rebuilds likewise use normalized managed-header writes and
preserve unknown columns, values, formulas and positions, other tables and
unrelated worksheet cells. Reuse the existing named report table; refuse missing
or ambiguous managed headers, conflicting tables or occupied managed destination
cells before destructive writes. Existing custom-column cells in an expansion
remain preserved and do not themselves cause refusal. New report tables require
an unoccupied area. These are D14 preservation
constraints, not a new report identity, printing-success or observation contract.

Print Recall feedback inherits D18's owner-evidence rule: each click prepares its
report once and displays that invocation's result. Missing eligible data or unsafe
layout is REJECTED; a report/preview exception is FAILED; normal return from native
preview is PREVIEW_RETURNED and displays "Print preview closed." It is not proof
of a printed page. Refusal/failure after earlier success must replace the prior
status. The compatibility command may expose these primitive results to its typed
form caller while retaining its existing native refusal/error dialogs. The form
must not rebuild the report through GetRecallPrintDiagnostic to infer success;
that existing diagnostic API remains available for explicit compatibility callers.
This clarifies truthful feedback and single-invocation ownership; observation
catalog integration, native preview and interruption acceptance remain separate.

Print Recall also inherits D18's Production action-entry rules: loading or busy/
nested callbacks do not enter the report owner or replace the active status.
One deliberate outer click holds the existing busy guard across preview and
restores both guards on exit. Before report preparation, require the current
PROD_POST capability or its existing ADMIN_MAINT alternative as well as captured
binding; denial uses the existing Production permission-change message. This is
a clarification of existing role and entry boundaries, not a new capability or
observation contract. Post-yield context/closure and native preview acceptance
still require their own proof.

On return from Print preview, recheck the original binding and current capability
before presenting completion or doing further owner work. Context or permission
loss uses the existing refusal on a surviving form; a dismissed form stays
dismissed and must not be queried or recreated. Preserve already prepared report
effects without retry or rollback. This applies D18's existing post-yield rule;
the preview-return result alone cannot prove a current authorized conclusion.

**Print Recall observation refinement (discovered control; acceptance pending):**
Catalog29 adds `PRODUCTION_RUN_PRINT`, caption Print Recall, handler
`frmProduction.mBtnManagerPrint_Click`, owner `PRODUCTION_RECALL_REPORT`, role
Production, class Command, surface `Operations > Production > Production Run - List`.
Preserve catalogs1-28 and the existing PROD_POST/ADMIN_MAINT gate. This observes
the existing report/preview command; it changes no report schema or business owner.

For eligible optional recording, one outer click records REQUESTED and the owner's
terminal result while the captured recording context remains valid. Loading/busy
and nested entry produce no additional attempt. Entry permission refusal is DENIED;
existing report validation refusal is REJECTED; report/preview exceptions, a missing
captured Production worksheet and interrupted continuation are FAILED. After preview, require
the original binding, permission and still-loaded form before accepting
PREVIEW_RETURNED. A dismissed form stays unloaded. Context loss follows the shared
incomplete-recording rules; never write a terminal result into another session.

EventCode is ControlId plus `_` plus OutcomeCode. REQUESTED is Info/Unknown;
PREVIEW_RETURNED is Info/Unchanged, REJECTED Warning/Unchanged, DENIED
Blocked/Unchanged and FAILED Error/Unknown. Only PREVIEW_RETURNED establishes
CommandCompleted, meaning report preparation and preview return, never physical
printing, report freshness/completeness or inventory application. SourceEventRefs
is empty. Preserve existing owner wording and local report effects without rollback.
Record fixed catalog text and the shared redacted envelope only: no report cells,
recall codes, inventory identities, paths, entered values or exception text.
Optional tracking failure must not block the ordinary Print command.

D13 begins with absent-record RED through the packaged actual handler while
independently proving owner results. Acceptance also requires policy/fault,
permission/context/closure, recording/publication and How-To/Diagnostic/Compare
proof. Existing Print preservation/native-preview regressions remain required.

**Complete Run observation refinement (discovered control; focused GREEN, acceptance pending):**
Under approved D18 semantic inheritance, catalog28 adds `PRODUCTION_RUN_COMPLETE`,
caption Complete Run, actual handler `frmProduction.mBtnManagerApplyOutput_Click`,
owner `PRODUCTION_RUN_COMPLETION`, role Production, surface
`Operations > Production > Production Run - List`. Keep existing owner capability
checks and the form's PROD_POST/ADMIN_MAINT gate. Preserve catalogs1-27. This observes
the existing selected reusable Process or worksheet output command; it does not
complete other Processes.

For eligible optional recording, one deliberate outer click records REQUESTED and
its owning terminal outcome while the original recording context remains valid.
Context loss may leave an incomplete attempt; never finish under a replacement.
CONFIRMED requires positive owner acknowledgment and finished local refresh;
it establishes CommandCompleted for this control, not whole-batch completion or
Domain application. PENDING requires acknowledged submission with unfinished
processing/refresh. Pre-submission selection/validation refusal is REJECTED;
initial permission refusal is DENIED; exceptions, interrupted continuation and
uncertain writes are FAILED. Preserve partial effects without rollback or retry.
Use Info/Unknown for REQUESTED/CONFIRMED, Warning/Unknown for PENDING,
Warning/Unchanged for REJECTED, Blocked/Unchanged for DENIED and Error/Unknown
for FAILED. Other positive outcome names are unsupported.

Use existing Inventory SourceEventRefs, captured warehouse and exact event IDs.
CONFIRMED/PENDING require nonempty Submitted references; FAILED retains actual
Submitted or Unknown write-attempt references. Never expose merely allocated,
unattempted IDs. SourceEventsApplied independently requires every referenced exact
event in the owning published evidence. Preserve redaction, live captured-context
and capability checks, loading/busy/nested suppression, existing operator wording,
unknown columns and nonblocking optional recording. Retain the standard activity
envelope; omit quantities, business values, raw messages, business entity/definition
identities and paths. Only the existing source-reference fields carry event identities.
D13 must exercise both ordinary handler branches, refusals after prior success,
partial submissions, policy/store failure, publication and all three guide views.
This clarifies existing observation rules; it grants no new execution or authority.

Focused verification,2026-10-05: actual-handler RED120/60 becomes GREEN180/180 on
`validation-complete-activity-01`. Both reusable and worksheet completion produce
exact source-linked observations; refusal after success, initial denial, loading/
busy suppression, disabled recording and custom-column preservation pass. These
results do not establish partial/fault, publication or guide-view acceptance.
Activity02 retains180/180 and corrects native workbook-close cleanup under this
same contract: focused RED58/1 -> GREEN59/59; never access the unloaded form while
finishing observation and restoring action guards. Full completion318/318 retains
the prior checks and all four native closures; broader acceptance remains open.
Activity03 RED190/8 -> GREEN198/198 retains180 prior checks and proves DENIED at
the worksheet PROD_POST gate when form ADMIN_MAINT access succeeds, preserving
both native refusals, input/custom columns and recovery. No permission is widened.
Activity04 RED211/8 -> GREEN219/219 retains198 checks and corrects worksheet output
projection/selection under D14: display stored keys, resolve nonempty keys exactly
and uniquely, preserve unkeyed creation staging, history and canonical inventory.
The unchanged activity04 package's expanded GREEN432/432 retains219 checks and
proves reusable consume/output interruptions and optional logging policy/store
faults through both completion branches. A separate GREEN404/404 proves twelve
queued/uncertain-submission cases, exact Submitted/Unknown references and partial
owner effects, with native acknowledgments and preservation. Recording-to-guide
gates pass reusable95/95 and worksheet101/101: older loaded evidence cannot prove
fresh sources; owning publication, independent exact evaluation, authoring and all
three views pass. Both guide capture sets are readable after a focused tooling
RED/GREEN correction for covered foreground windows; worksheet101 retains every
prior check. Scoped status scrolling passes129/129 for unavailable tracking and
410/410 for submission faults, retaining404 fault checks; reviewed captures reach
the final warning/diagnostic lines through the existing locked multiline control.
No new runtime contract or application form behavior is introduced.
Exact receipts and regression status are maintained in
`tests/integration/plan022_slice4be_production_complete_activity_results.md`.

**Next Batch observation refinement (existing D18 rule; focused GREEN, acceptance pending):**
Catalog26 adds `PRODUCTION_RUN_NEXT_BATCH`, caption Next Batch, actual handler
`mBtnManagerNext_Click`, under the existing PRODUCTION_RUN_LOCAL owner, Production
Run - List surface and PROD_POST/ADMIN_MAINT rights. Preserve catalogs1-25. STAGED
requires positive owner acknowledgment and completed local refresh: advance a
completed reusable batch, or finish existing worksheet output/palette preparation.
An incomplete reusable batch is REJECTED without advancement; missing worksheet
or failed owner/refresh is FAILED, never inferred successful from a Sub returning.
Retain existing worksheet selection/keep rules, exact identities, custom columns
and normal notifications. Apply the existing Run outcome/severity/effect rules,
empty source references, optional nonblocking recording, captured-context checks
and loading/busy/nested suppression. This adds observation and truthful owner
acknowledgment, not inventory application, rollback or a new workflow.
Packaged RED110/57 -> GREEN167/167 retains all70 binding checks and proves both
owner branches, suppression, missing-sheet refusal, permission and policy-off
behavior. Five compiles/smoke86/layout18 and static caps pass. Full chain has a
native Boxing crash; recovered fixture bytes/settings/packages are preserved,
cause unproved. Standalone ordered live48 passes on the same candidate with normal
closure/preservation. Chain and broader tracking/guide acceptance remain open. Evidence:
`tests/integration/plan022_slice4be_production_next_results.md`.
Scoped guide proof,2026-10-05: reusable86/86 and worksheet94/94 pass on unchanged
activity04 packages. Separate source/observed recordings, canonical-byte preservation,
exact publication/detail, explicit authoring, reader pairing and all three views
pass with readable captures. Five compiles/static checks, normal closure and
preservation pass. This adds evidence, not behavior; later interruption gates are
recorded below. Remaining controls and comprehensive A1/A2 acceptance remain open.

Optional-recording verification,2026-10-05: unchanged activity04 passes302/302,
retaining all167 observation checks in order. Both owner branches preserve ordinary
Next Batch behavior with Off/older/invalid policy, unavailable store and terminal
append failure. Terminal failure leaves REQUESTED only; prior history and canonical
bytes remain unchanged. Five compiles/static checks and four reviewed warning
captures pass. Excel exits unassisted after delayed cleanup; final restoration,
package preservation and delayed zero Excel errors pass. No contract or runtime
behavior changes. A separate231/231 gate retains70 ordered binding checks and proves
sign-out/permission loss at both owner returns and actual inventory-read returns.
Later reads stop; partial local state survives; REQUESTED-only/FAILED records cannot
claim success. Four refusal captures, five compiles/static checks, normal closure,
preservation and delayed zero Excel errors pass.
Native dismissal correction,2026-10-05: RED123/33 becomes GREEN156/156 on
`validation-next-closed-01`, preserving identical checks and all123 prior GREENs.
Exact loaded-form guards prevent repeated cleanup and the worksheet's one later
read after native closure. Both owner/read-return branches finish FAILED without
sources, reinitialization or saved-byte changes. Diagnostic loop escape is used
only in RED. Five cold compiles, static caps, smoke86 and preservation pass;301/303
compiled components and all forms are unchanged. Affected302/302 and231/231
regressions pass on this candidate, retaining every prior ordered check. Fresh
captures, unassisted closure, restoration and delayed zero Excel errors pass.
Interrupted-recording proof now passes213/213 on unchanged next-closed01, retaining
70 ordered binding checks. Both owner branches preserve ordinary work under
terminal policy/store faults. Exact incomplete journals survive publication;
reader expectation/Evaluate returns Incomplete without invented completion or
Domain sources. Fourteen captures, five compiles/static checks, unassisted closure,
restoration and delayed zero Excel errors pass. Original Check In helper regression
retains629/629 ordered checks on frozen activity03 with closure/restoration and zero
delayed errors. Broader A1/A2/full-chain acceptance stays open; no new contract or
candidate promotion.

**4be.1 Run preparation and allocation observations (discovered-control refinement; Core catalog implemented, eight form handlers integrated; acceptance pending):**
Under approved D18 semantic inheritance, catalog24 shall add these nine existing
controls, preserving catalogs1-23 exactly. OwnerId is `PRODUCTION_RUN_LOCAL`, role
Production, capability PROD_POST with its existing ADMIN_MAINT alternative.
These observations preserve D14/D15 and the current algorithms; they do not
promote the experimental Run Tree into D15 Release1 workflow acceptance.

| ControlId | Existing caption | Actual handler | Class | Positive local outcome |
|---|---|---|---|---|
| `PRODUCTION_RUN_SCALE` | Apply Scale | `mBtnApplyBatchScale_Click` | Command | STAGED |
| `PRODUCTION_RUN_CLEAR` | Clear Run | `mBtnLoaderClear_Click` | Command | STAGED |
| `PRODUCTION_RUN_LOAD` | Load Recipe | `mBtnLoaderLoad_Click` | Command | STAGED |
| `PRODUCTION_RUN_LOADER_REFRESH` | Refresh | `mBtnLoaderRefresh_Click` | Command | REFRESHED |
| `PRODUCTION_RUN_MANAGER_REFRESH` | Refresh | `mBtnManagerRefresh_Click` | Command | REFRESHED |
| `PRODUCTION_RUN_ALLOCATE` | Apply | `mBtnRunApplyPalette_Click` | Command | STAGED |
| `PRODUCTION_RUN_TREE_ALLOCATE` | Apply | `mBtnRunTreeApplyPalette_Click` | Command | STAGED |
| `PRODUCTION_RUN_TREE_EXPAND` | Expand | `mBtnRunTreeExpandAll_Click` | Navigation | PRESENTED |
| `PRODUCTION_RUN_TREE_COLLAPSE` | Collapse | `mBtnRunTreeCollapseAll_Click` | Navigation | PRESENTED |

The first six controls use surface `Operations > Production > Production Run - List`;
the last three use `Operations > Production > Production Run - Tree`. Expand and
Collapse follow the existing optional Navigation policy, default off. Both Apply
controls allocate inventory locally; their palette is an inventory chooser, not
an appearance preference. Check In, Complete Run, Next Batch, Print Recall and
the remaining nonbutton handlers require their own owner facts and tests.

Preserve the existing boundaries and limitations:

- Load Recipe requires a selection and valid batch scale. Its released reusable
  loader clears prior run state before validating the graph and Process versions.
  A false load result is FAILED and may leave cleared or partial local state.
  STAGED requires the owner to load successfully and finish its local control
  refresh; it proves neither allocation, check-in nor inventory application.
- Apply Scale keeps the 0.001%-1000% validation and refusal after any completed
  reusable Process. Successful reusable scaling resets allocations, output keys,
  actual outputs, check-in/completion, batch note and frozen-note state. Its
  existing non-reusable branch reloads the selected worksheet recipe and prepares
  output staging. Preserve that branch without introducing legacy fallback when
  DesignsEnabled=True. No output rows prepared remains the existing local staging
  outcome, not proof of a valid or completable run.
- Clear Run preserves reusable reset and the five existing list clears. Its
  non-reusable branch retains explicit chooser/generated-table cleanup and local
  refresh. It does not acquire authority to clear inventory or unrelated data.
  D14 unknown-column rules still govern refresh/resize/rebuild; this refinement
  grants no exception. Missing owner surfaces cannot be reported as a completed
  clear merely because a helper returned quietly. Existing Tree/selection state
  is not silently repaired as part of observation work.
- Loader Refresh retains cache reset and recipe-list refresh; Manager Refresh
  retains its different current sequence. For a loaded reusable run, REFRESHED
  means only that the existing local refresh finished: fail-soft source reads
  cannot establish availability, freshness, completeness or authoritative emptiness.
  In the non-reusable branch the declared LOCAL read-model owner must also return
  success; a false result is FAILED even though subsequent local refresh occurs.
  Preserve existing status/error presentation, read paths and branch differences.
- List Apply may refresh an empty palette and select its sole row before calling
  the allocation helper. Tree Apply directly calls that helper. Reusable allocation
  retains quantity precedence, location validation, UOM/conversion rules and exact
  System_Key expansion across the selected stock bucket; its successful local
  change invalidates check-in/completion. Non-reusable allocation retains active
  List/Tree inputs, input-source precedence, normalized-header writes, overrides
  and synchronization. A location refusal can clear the row's existing allocation;
  other refusals can follow mirrored input changes. Do not claim rollback or no
  local effects. STAGED requires reaching the actual successful local boundary,
  not merely returning from the Sub or parsing its displayed status.
- Expand/Collapse retain their dictionary and tree-rebuild operations, including
  current process-group behavior. PRESENTED means that local presentation routine
  finished, including an empty tree; it does not certify inventory or allocation.
  No additional reads, writes, navigation or workflow execution are introduced.

EventCode is ControlId + `_` + OutcomeCode. REQUESTED is Info/Unknown. The declared
positive outcomes are Info/Unchanged with respect to canonical saved authority;
local staging and read-model effects described above remain possible. Established
selection/input/allocation refusals are REJECTED/Warning/Unchanged. Current
capability refusal is DENIED/Blocked/Unchanged before owner reads or mutation.
False owner load/read results, unavailable required owner surfaces and exceptions
are FAILED/Error/Unknown; no partial-state rollback is asserted. All source-event
references are empty: these nine controls do not submit inventory or Designs events.

**Approved decision RUN-SCALE-01 (user approval 2026-10-11):** Actual
worksheet Apply Scale reads the older Design/BOM projection (`tblDesigns`) for an
entry selected from released reusable Recipes, then can scale prior local values
after that read fails. D15 requires released Process/Recipe authority when
`DesignsEnabled=True`; the branch-preservation wording above grants no exception.
Required resolution: with Designs enabled and no reusable run loaded, Apply Scale
refuses before invoking the worksheet recipe owner or changing local staging,
displaying "Load a released recipe before applying scale." Record REJECTED under
the existing Run observation contract after the normal captured-context and
capability checks. The operator uses the existing Load Recipe action to load and
validate the selected released Recipe and its pinned Processes, then uses Apply
Scale on that run. Do not auto-load, query Design/BOM as a substitute, or create a
legacy Design with a matching Recipe identity. Loaded reusable scaling keeps its
existing limits, completed-Process refusal and reset behavior. With Designs
disabled, the existing non-reusable branch remains subject to D14 and the existing
failure-observation rules. This decision explicitly qualifies D18's
non-reusable branch-preservation and message-preservation instructions; it does
not weaken D15 authority. Required D13 evidence: actual packaged Apply Scale
refusal with a real released selection, unchanged local/custom values and exact
identity, no Design/BOM read, correct observation, and the existing Load Recipe
then Apply Scale sequence reaching STAGED through released Process/Recipe reads.
Approval authorizes implementation. Focused packaged evidence on 2026-10-11 is
RED134/84 to GREEN218 for the enabled load-first boundary and actual released
Load/Scale sequence, followed by503/503 loaded-run and binding checks.
Independent Load/Scale guide proof is RED53/1 to GREEN104, with two distinct
recordings and a local-command conclusion; it does not assert inventory application.
Designs-disabled refusal/caught-owner-failure recording has scoped RED111/49 to
GREEN160 on 2026-10-11. It preserves existing messages and partial local effects;
successful worksheet reload, D14 rebuild preservation and full acceptance remain
separate requirements. The missing-definition D14 guard has scoped RED54/7 to
GREEN61 on 2026-10-11: an unavailable definition after refresh returns False
before staging rebuild, preserving unknown columns. Subsequent Scale effects and
wording remain unchanged in that candidate; approved RUN-SCALE-02 below governs
the next implementation. See the current Plan022 record.

**Approved decision RUN-SCALE-02 (user approval 2026-10-11):** With Designs disabled,
a failed worksheet recipe load can still scale prior local values and display
"Loaded recipe, but no output rows were prepared". The missing-definition D14
guard preserves custom fields and records FAILED, but RUN-SCALE-01 currently
preserves these subsequent effects and wording. Approved exception: after the
worksheet owner returns False and captured-context checks pass, Apply Scale stops
before scaling, output preparation or subsequent refresh. Display exactly
"Recipe could not be loaded. Scale was not applied." Keep FAILED/Error/Unknown;
do not claim rollback of effects inside the owner. Successful worksheet loads,
loaded reusable runs and the enabled/unloaded refusal retain their contracts.
Require actual-handler RED/GREEN for missing definitions and caught owner
failures, unchanged prior quantities/custom fields, exact wording and observations.
Approval authorizes implementation; acceptance still requires the stated evidence.
Scoped packaged evidence on2026-10-11 is RED61/3 to GREEN64 for an unavailable
definition, and RED159/3 to GREEN162 for a caught loader failure. Both preserve
prior quantities/custom fields and show the approved message; wider acceptance
remains recorded separately in Plan022 and the controls catalog.

**D14 worksheet reload verification,2026-10-12:** Successful worksheet Scale now
has scoped actual-handler RED66/3 to GREEN69, extended to86 checks for repeated
reload with custom columns between managed fields. The correction retains custom
columns/values/formulas in chooser, palette and output staging and resolves managed
fields by normalized name. It preserves the exact input key, prepares output without
allocating a premature key, and does not compound the scale on repetition. This
implements D14 without changing the successful-load contract. Independent successful
and interrupted worksheet Scale guide proof now passes197 on that unchanged candidate:
fresh exact recordings, published observations, authorized authoring, reader evaluation
and all three views retain provenance and distinguish concluded from incomplete evidence.
This verifies existing D18, without claiming Domain application or human acceptance.
General rebuild coverage remains separate; Plan022 and the controls catalog record
the current candidate and regression scope.

**Approved decision RUN-UI-01 (user approval 2026-10-11):** Packaged
worksheet allocation tests show that List/Tree Apply can display "Acceptable
inventory allocation updated" when its required local table or QUANTITY column
is unavailable. The FAILED observation requirement above does not itself waive
the instruction below to keep existing operator messages. Approved narrow
exception: in the non-reusable Apply branch, missing required local staging
tables/columns display "Allocation could not finish: the required local staging
table or columns are unavailable." Record FAILED under the existing observation
rules; do not repair surfaces or claim rollback. All other current messages and
ordinary branch semantics remain governed by the existing contract. The four
worksheet message assertions now protect this approved exception; retain their
recorded failures and require focused packaged RED/GREEN before acceptance.

Each deliberate handler entry creates one attempt/result pair with its own
ActivityId. Helpers, loading, programmatic selection/mirroring, nested callbacks
and per-keystroke quantity changes are not extra actions. Require the original live
captured workbook, warehouse and session plus current capability before reads or
mutation, and recheck after yielding boundaries before further work. Invalidation
must not retarget or record under a replacement context. Optional disabled,
older-policy-excluded or unavailable tracking cannot block an authorized action.
Keep existing operator messages and fixed tracking-unavailable guidance; persist
only fixed redacted facts, never input values, design identities, item codes,
System_Keys, quantities, locations, UOMs, paths, raw errors or status text.

Only the exact control's declared positive outcome establishes CommandCompleted.
REQUESTED/REJECTED/DENIED/FAILED cannot conclude; CONFIRMED, VALIDATED, COMPLETED
and APPLIED are unsupported. Empty references cannot establish SourceEventsApplied.
D13 requires actual packaged-handler RED/GREEN for all nine controls, retained
branch/partial effects, exact-key planning, unknown columns, loading/nested
suppression, binding and yield guards, optional policy, redaction and immutable
older records. Separate recording, publication, Event Detail and independent
How-To/Diagnostic/Compare tests must distinguish local completion from inventory
application. Compile/layout/static/live-role/full-chain/reusable gates remain
required. Discovery does not authorize changing a preserved algorithm: any
contradiction must be resolved under architectural precedence before implementation.

**4be.1 Check In correctness prerequisites (D14/D15/D18 clarification; acceptance pending):**
Before accepting Check In observations, its actual operator handler must satisfy
the existing identity, local-column, selected-Process and action-entry rules.
The Run preparation subsection's algorithm-preservation instructions govern its
nine listed controls; they grant no exception to these higher-level requirements.
An implementation or coverage audit cannot authorize a conflicting Check In path.

- In a loaded reusable run, the operator selects one Process. No selected Process
  must not silently invoke whole-run Check In, set checked-in state or freeze the
  batch note. The handler must visibly request Process selection. The selected
  Process retains D15's external exact-key, location and upstream readiness
  validation; insufficiency in another Process does not reject it.
- Worksheet Inventory Check staging must retain the exact selected `System_Key`.
  A matching SKU, item name or location is not a replacement identity. Missing,
  unresolved or ambiguous entity identity cannot be repaired by choosing the first
  matching inventory entity. D14 also governs the Inventory Check table itself:
  refreshing its managed values must preserve unknown columns, values, formulas
  and positions. Keeping only their headers is insufficient.
- The existing nine Inventory Check headings must label their actual values.
  Worksheet staging supplies `System_Key`, `ITEM_CODE`, `ITEM`, `UOM`, `USED` and
  `TOTAL INV` to the displayed System_Key, Code, Item, UOM, Committed / Used and
  Remaining Balance columns, respectively. Type, Process / Requirement and Source
  Process / Output remain blank because that staging table supplies no such
  context. Do not display an identity as a Type or a SKU as a Process. This is a
  projection alignment rule, not a new staging schema, inferred routing fact,
  inventory movement or change to the reusable nine-column projection.
- Loading and nested action entry must not run Check In or alter its local state.
  D18's original captured workbook, warehouse, session and current permission
  requirements apply before owner reads or mutation and after yielding boundaries.

Successful Check In is local validation/staging and batch-note freezing under D15;
it does not submit or apply inventory events. A returned Sub, status message or
pre-existing checked-in state is insufficient evidence of this attempt's success.
Protect these prerequisites through the actual packaged `mBtnManagerCheckIn_Click`
handler before adding its observation contract. This clarification enforces the
existing D14/D15/D18 rules; it creates no new control catalog entry, permission,
inventory authority or exception for an incompatible legacy path. Separate owner
facts, observation RED/GREEN, independent Action Paths and broader Release1 gates
remain required before acceptance.

**4be.1 Ingredients Assignment observations (discovered-control refinement; acceptance pending):**
Under the approved D18 semantic-inheritance, comprehensive-coverage and owner-fact
rules, catalog23 adds the following nine existing controls, preserving catalogs1-22
exactly. OwnerId is `PRODUCTION_ASSIGNMENT`, role Production, surface Operations >
Production > Ingredients Assignment, with PROD_POST and its existing ADMIN_MAINT
alternative. This refines observations of existing actions; it does not change
their editing, read, validation, save or inventory-allocation algorithms.

| ControlId | Existing caption/label | Actual handler | Class | Positive local outcome |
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

The two Navigation entries identify deliberate list selections and follow the
existing optional navigation policy/defaults. Navigation does not imply absence
of local draft effects: Process selection replaces shared local assignment data.
Each explicit button or list action receives its own ActivityId. Calling its
shared helper, initialization, list rebuilding, mirrored/programmatic selections
and nested callbacks are not additional user actions. Search typing creates no
per-keystroke observations. Other selectable lists and page selection retain
separate pending coverage; these nine entries do not establish comprehensive UAT.

Preserve the existing local boundaries and limitations:

- Refresh resets the inventory cache, refreshes the shared four Design reads/five
  displayed lists, clears visible requirements/allowed items and reloads inventory.
  It does not itself replace the alternatives collection. REFRESHED means that
  local routine returned; bridge failure and valid empty results may both yield
  Empty. It certifies neither source availability/freshness/completeness nor empty
  authoritative inventory. Preserve existing read paths and status wording.
- Select Process and Processes selection read the selected exact Process version.
  Parse failure returns before clearing; a parsed array replaces the local
  requirements/alternatives and refreshes allowed items, including the current
  valid-empty-array behavior. PRESENTED means that local operation finished,
  not that a complete, released or production-valid Process was established.
- Select Requirement and its list selection refresh the allowed-item view for
  the selected requirement. SELECTED describes that view operation only.
- Add Acceptable requires the selected requirement, selected inventory entry and
  its ITEM_CODE, and retains case-insensitive requirement/code duplicate rejection.
  Alternatives identify acceptable item types, not allocated inventory entities;
  no System_Key is generated, replaced or used as an alternative identity.
- Remove Row removes one matching local requirement/code pair. Missing selection
  or no matching alternative is REJECTED, with the existing quiet no-op retained;
  recording rejection must not invent a new success or warning status on the form.
- Clear empties both visible lists and replaces the shared alternatives collection;
  completing that operation is STAGED even when already empty. Add/Remove/Clear
  affect the shared Process draft, not an isolated worksheet or saved definition.
- Save Alternatives retains its clone -> load selected Process as next editable
  version -> restore alternatives -> validate -> PROCESS_SAVE sequence. Loading
  may replace unsaved Process Designer contents before later validation or saving
  fails. Preserve version calculation, normalization and payload construction.
  Rejection/failure must not claim local restoration or rollback. Only the existing
  Designs owner may submit/process the save; no inventory event is submitted.

EventCode is ControlId + `_` + OutcomeCode. REQUESTED is Info/Unknown before
permission and validation. The six local button outcomes and the two navigation
outcomes above are Info/Unchanged with respect to saved authority. REJECTED is
Warning/Unchanged for an established missing-selection, duplicate or validation
refusal; local preparation before Save validation may remain. A false load result
or exception is FAILED/Error/Unknown. DENIED is Blocked/Unchanged before reads or
mutation. Keep existing operator status/error presentation; append fixed optional
tracking-unavailable guidance without persisting raw errors, values or status text.

Save uses the existing lifecycle distinctions: CONFIRMED/Info/Unknown requires
the owning submission/processing/projection/refresh command to finish successfully;
PENDING/Notice/Unknown means submission was confirmed but that command did not
finish successfully; FAILED/Error/Unknown retains any actual uncertain write
attempt. Neither CONFIRMED nor PENDING proves Domain application. Only Save accepts
source references, using the existing four-field Designs envelope, exact owning
EventId, captured warehouse and actual Submitted/Unknown state. CONFIRMED/PENDING
require a nonempty Submitted reference. FAILED may retain Submitted or Unknown
only after the owner reached the corresponding write boundary; never record an
unused pre-write generated ID or parse an ID from report text. All other controls
and Save REQUESTED/REJECTED/DENIED have empty references. Inventory references are
invalid. Typed local owner facts supplement the existing return/status behavior.

Before reads, draft replacement, validation or submission, require the original live
captured workbook, unchanged warehouse/session and current capability. Recheck after
yielding boundaries and before subsequent mutation/submission/refresh. Stale,
signed-out or closed binding refuses without retargeting or recording under a
replacement context. Loading/re-entrancy guards must preserve the existing action
once while suppressing cascaded observations. Disabled, excluded older-policy or
unavailable optional tracking cannot block otherwise authorized work. Store only
fixed redacted observations: no entered text, selected IDs/rows, design/version or
component identities, item codes, System_Keys, quantities, UOMs, paths or payloads;
Save's permitted exact source references remain the sole identity exception.

Only each exact control's declared positive outcome establishes CommandCompleted;
the two navigation controls use the same explicit owner map, not a generic
navigation-success inference. REQUESTED/REJECTED/DENIED/PENDING/FAILED do not
conclude. SourceEventsApplied for Save requires every exact referenced event in
complete available published Designs evidence under the lifecycle rules above;
submission, matching current status or processor totals are insufficient. The other
eight controls cannot establish SourceEventsApplied from empty references.

D13 must exercise all nine packaged entry handlers, explicit versus cascaded input,
real released definitions and saved new draft versions, valid-empty/malformed reads,
duplicate/no-selection/no-match/empty-clear behavior, preserved shared draft effects,
partial failure, confirmed/pending/uncertain submission facts, every binding guard,
optional policy/failure behavior, redaction and immutable older records. Separate
recordings, publication, exact Event Detail, authored intent and independent-reader
How-To/Diagnostic/Compare evidence must distinguish local completion from exact
Designs application. Compile/layout/static/live-role/full-chain/reusable regressions
remain required. This is discovery within approved D18; changing the preserved
algorithms requires a separate architecture decision before implementation.

**4be.1 Production designer load/refresh observations (discovered-control refinement; acceptance pending):**
Under approved D18 semantic inheritance, catalog19 adds these existing controls,
preserving catalogs1-18 exactly. This specifies observations of existing local
presentation/staging behavior, not a new source-read or validation contract.

| ControlId | Caption | Actual handler | Positive local outcome |
|---|---|---|---|
| `PRODUCTION_PROCESS_REFRESH` | Refresh | `mBtnProcessRefresh_Click` | REFRESHED |
| `PRODUCTION_PROCESS_LOAD` | View Process | `mBtnProcessLoad_Click` | PRESENTED |
| `PRODUCTION_PROCESS_REUSE` | Edit as New Version | `mBtnProcessReuse_Click` | STAGED |
| `PRODUCTION_RECIPE_REFRESH` | Refresh | `mBtnRecipeRefresh_Click` | REFRESHED |
| `PRODUCTION_RECIPE_LOAD` | Load | `mBtnRecipeLoad_Click` | PRESENTED |

OwnerId is `PRODUCTION_DESIGNER`, role Production, class Command, capability
PROD_POST with the existing ADMIN_MAINT alternative. Surface is Operations >
Production > Process Designer or Recipe Designer as applicable. EventCode is
ControlId + `_` + OutcomeCode. REQUESTED is Info/Unknown before permission and
selection checks. The declared positive outcome is Info/Unchanged with respect
to saved definitions. Missing selection is REJECTED/Warning/Unchanged; current
permission refusal is DENIED/Blocked/Unchanged. A false load-helper result or
exception is FAILED/Error/Unknown; advise inspecting the current designer without
claiming rollback. Do not copy raw parse errors or definition values into activity.

Preserve the current algorithms and their limits:

- Either Refresh invokes the existing shared four-list read and fills all five
  displayed design lists. Preserve selection/reset behavior and existing status
  wording. REFRESHED means this local refresh routine returned, not that the
  sources were available, current, complete or empty. Existing bridge failures
  and valid empty results both yield Empty; observations must not distinguish
  those cases by inventing success evidence or silently repairing the bridge.
- View Process and Load Recipe preserve the selected identity/version lookup,
  parser, clear-and-populate sequence, component identity normalization, graph
  display/choice refresh, regulation behavior and status wording. PRESENTED means
  the existing local loader returned True. It does not certify a complete design,
  exact source identity, release status or suitability for production. In
  particular, the existing parser accepts a syntactically valid empty record
  array; preserve that behavior and do not claim a valid loaded definition from it.
  A rejected parse returns before clearing the current designer as today.
- Edit as New Version preserves the same Process load and current next-version
  calculation, output design identity/version update, editor reset and component
  normalization. STAGED means the local editable draft was prepared; it does not
  reserve or save a version or guarantee that a later Save will be accepted.
  Preserve existing next-version fallback when its list read is unavailable.
- None of these actions saves, releases, publishes, processes inventory or writes
  canonical definitions. Loading may replace unsaved local edits exactly as it
  already does. No new confirmation, parser tightening, source repair or workflow
  permission is authorized by this observation refinement.

Before reading, clearing, normalizing or changing selection, require the original
live captured workbook, unchanged warehouse/session and current capability.
Stale/signed-out/closed binding refuses without retargeting or recording under a
replacement context. Loading and nested/programmatic calls create no additional
user actions. Only these five actual Click handlers observe the commands; shared
load/refresh helpers and fixture preparation are not extra clicks. Optional
tracking disabled/unavailable cannot block an authorized action; unavailable
tracking is visibly reported. Store fixed redacted facts, never names, definition
or component identities, versions, row contents, parse text, paths or source-event
references. Saved authority and unknown workbook columns remain unchanged.

For each control only its declared positive local outcome establishes
CommandCompleted. REQUESTED/REJECTED/DENIED/FAILED cannot conclude; outcomes from
another control, VALIDATED/CONFIRMED/APPLIED and invented source references are
unsupported. SourceEventsApplied remains unestablished. How-To/Diagnostic must
preserve this distinction between local control completion and business validity.
D13 requires packaged actual-handler RED/GREEN before implementation, including
real released definitions, empty/malformed read results, unchanged saved authority,
selection/replacement/normalization behavior, partial failure, all context guards,
re-entrancy, optional tracking, redaction and immutable older records. Separate
recording/publication/three-view evidence and compile/layout/static/live-role/
full-chain/reusable regressions remain required. This refinement names discovered
controls within the approved D18 contract and requires no repeat approval; a
change to the preserved read/load algorithms would require a separate decision.

**4be.1 Production output-regulation observations (discovered-control refinement; acceptance pending):**
Under approved D18 semantic inheritance, catalog20 adds these two existing
Production Settings commands, preserving catalogs1-19 exactly:

| ControlId | Caption | Actual handler |
|---|---|---|
| `PRODUCTION_OUTPUT_REGULATION_APPLY` | Apply Regulation | `mBtnOutputRegulationApply_Click` |
| `PRODUCTION_OUTPUT_REGULATION_CLEAR` | Clear Override | `mBtnOutputRegulationClear_Click` |

Both have OwnerId `PRODUCTION_DESIGNER`, class Command, role Production,
capability PROD_POST with the existing ADMIN_MAINT alternative, and surface
`Operations > Production > Production Settings`. EventCode is ControlId plus
`_` plus OutcomeCode. REQUESTED is Info/Unknown. STAGED is Info/Unchanged with
respect to saved definitions and means only that the existing local staging
routine returned successfully. It does not validate, save or release a version.
Missing selection or an existing validation refusal is REJECTED/Warning/Unchanged;
current permission refusal is DENIED/Blocked/Unchanged. An exception is
FAILED/Error/Unknown with fixed guidance to inspect the current local draft;
do not assert rollback or include raw error text or entered values.

Preserve D15 and the current local editing algorithms. Apply retains Process
output defaults or the selected Recipe-node/output override, including its exact
ProcessId/ProcessVersion/OutputId binding. Preserve enabled positive bounds,
floor-not-above-ceiling and normalized whole-EA checks, existing disabled-bound
handling and numeric-field conversion. Existing validation refusals remain
refusals; conversion exceptions remain failures and cannot become successful
staging observations. This refinement does not tighten, relax or repair input
conversion. Clear removes only the selected Recipe override or disables and
empties only the selected Process-output default. A selected output with no
existing regulation can still finish the existing Clear routine as STAGED.
Missing-selection Clear retains its quiet local no-op; recording that rejection
does not require inventing a new validation dialog.

Preserve the existing regulation-list refresh, source-read behavior and status
wording. Source availability, complete/valid design contents and successful
canonical mutation are not implied. Save/Release remain separate owning actions;
neither command changes saved definitions, released versions, active runs,
inventory identity or unknown workbook columns. No global regulation authority
or automatic refresh of a different draft is introduced.

Before any edit or read, require the original live captured workbook, unchanged
session/warehouse and current capability. Invalid binding refuses without
retargeting or recording under a replacement context. Loading, reentry and
programmatic control changes produce no extra user actions. Disabled/unavailable
optional tracking cannot prevent authorized staging; unavailable tracking is
visibly reported. Records contain fixed control/outcome facts only, never design
or component identities, scope selections, bounds, UOMs, row contents, paths,
raw exceptions or source-event references.

For exactly these controls only STAGED establishes CommandCompleted.
REQUESTED/REJECTED/DENIED/FAILED cannot conclude; COMPLETED, CONFIRMED, VALIDATED
and APPLIED are unsupported. Empty source references cannot establish
SourceEventsApplied. D13 requires packaged actual-handler RED/GREEN for both
scopes, existing validation/clear effects, captured context, permissions,
loading/reentry, partial failure, optional tracking, redaction, prior-record and
saved-authority preservation. Separate publication/recording/How-To/Diagnostic/
Compare evidence and the required regressions remain necessary. This names
discovered controls under approved D18; a change to the preserved editing or
conversion algorithms requires a separate architecture decision.

**4be.1 Process worksheet observations (discovered-control refinement; acceptance pending):**
Under approved D18 semantic inheritance, catalog22 adds exactly
`PRODUCTION_PROCESS_WORKSHEET_SEND`, `PRODUCTION_PROCESS_WORKSHEET_ADD_ITEM`,
and `PRODUCTION_PROCESS_WORKSHEET_RETRIEVE`, preserving versions1-21. OwnerId is
`PRODUCTION_PROCESS_WORKSHEET`, role Production, class Command, capability
PROD_POST with the existing ADMIN_MAINT alternative. Surface is
Operations > Production > Process Designer. Captions remain Send Process to Sheet,
Add Acceptable Item, and Retrieve Selected Process. EventCode is ControlId + `_`
+ OutcomeCode. These are observations of the three actual user handlers; internal
worksheet maintenance, item selection, import helpers and nested lifecycle saves
are not additional user clicks.

D14/D15 continue to own the workbench behavior. Send creates a new local table,
saves the captured workbook, then clears the form draft only after success. Add
appends a numbered item/SKU pair to the selected table and saves that workbook.
Retrieve validates every selected table before its first Designs submission,
restores the prior form draft on validation rejection, imports in the existing
deterministic order and removes/saves only each confirmed table. Tables whose
Designs draft save is unconfirmed, unselected tables and retained unknown columns
remain. After a confirmed draft save, the existing removal boundary deletes the
local table before saving the workbook; failure of that final workbook save may
leave the local removal in memory. FAILED must not assert restoration or that
every table remains. This distinguishes failed draft submission from subsequent
local cleanup failure; it does not authorize pre-confirmation removal or change
the existing save algorithm. Managed formula/identity maintenance during
validation may remain locally even when retrieval is rejected; rejection does
not imply that every worksheet cell was unchanged. Preserve existing draft
version generation, mixed-UOM handling, status/error presentation and save rules.

Before identity generation, normalization, editing, saving or submission, require
the original live captured workbook, unchanged warehouse/session and current
capability. Recheck context after yielding boundaries and before each submission
or subsequent table removal. Stop remaining work on context loss; never retarget
or emit under a replacement binding. Loading, re-entrancy and programmatic setup
create no extra actions. Optional tracking being disabled/unavailable cannot
block an authorized command, and unavailable tracking remains visible.

REQUESTED is Info/Unknown. DENIED is Blocked/Unchanged before edits. REJECTED is
Warning/Unchanged with respect to saved Designs after a known pre-submission
validation/selection refusal; local staging maintenance may remain. Send/Add
success is STAGED, Info/Unchanged with respect to Designs, explicitly describing
the local workbook save. These outcomes have empty source references. Retrieve
success is CONFIRMED, Info/Unknown, only when every selected draft's owning save,
processing/refresh path and selected-table removal/save finishes successfully.
CONFIRMED requires nonempty Submitted Designs references and does not prove
Domain application. FAILED is Error/Unknown for exceptions, failed required steps,
partial/mixed results or uncertain acknowledgments; preserve the existing work
already done and never claim rollback. PENDING, APPLIED, COMPLETED, VALIDATED and
CANCELLED are unsupported for these three controls. STAGED is supported only for
Send/Add; CONFIRMED only for Retrieve.

Only Retrieve may carry source references. Retain every exact event identity
actually supplied by each owning Designs submission for this ActivityId, with
its individual Submitted or Unknown state. A failed multi-table command may
contain both states; do not collapse them, lose earlier successful submissions,
borrow catch-up events, include a preallocated-but-unsubmitted identity or invent
an ID. Unknown is permitted only with FAILED. The existing exact four-field,
captured-warehouse, identity, uniqueness and size constraints remain binding;
Inventory references are invalid. Typed local facts extend the existing owning
submission observations without changing canonical schemas or write authority.

Only STAGED for the exact Send/Add controls and CONFIRMED for the exact Retrieve
control establish CommandCompleted. REQUESTED, REJECTED, DENIED and FAILED do not.
SourceEventsApplied requires complete owning published evidence for every exact
reference; retain D18's distinction between Awaiting and unavailable/Incomplete
coverage. Empty references never establish application. How-To, Diagnostic and
Compare remain advisory and never execute or retry these actions. Publish only
fixed redacted messages and allowed source identities, not names, table/workbook
paths, cell data, selected text, generated definition IDs or error descriptions.

D13 requires actual packaged-handler RED/GREEN before implementation, covering
local saves, single/multiple selected retrievals, all-before-write validation,
partial results, failed removal/save, exact per-event references, guards,
optional tracking, older policies, prior records, normalized/custom columns and
unchanged Inventory business state. Separate recording/publication/detail and
all three Action Path modes, compile/layout/static/live-role/full-chain/reusable
regressions and visible evidence remain required. This refines discovered controls
within approved D18; it changes no authority, permission, worksheet save or import
algorithm, and confers no acceptance by documentation alone.

**4be.1 Production Close observations (discovered-control refinement; acceptance pending):**
Under approved D18 semantic inheritance, catalog21 adds `PRODUCTION_CLOSE` for
the existing `btnProductionClose` / `mBtnClose_Click` and explicit native window
close. Catalogs1-20 retain their exact definitions; an older saved policy cannot
implicitly enable the new control. Its OwnerId is `PRODUCTION_WORKFLOW`, class
Command, role Production, caption Close, surface `Operations > Production`,
capability PROD_POST and EventCode prefix `PRODUCTION_CLOSE_`. The capability
describes the existing workflow eligibility; it is not a new permission gate on
dismissal. Losing permission must never trap a retained form on screen.

One deliberate dismissal records one correlated REQUESTED/Info/Unknown followed
by CLOSED/Info/Unchanged only when UI dismissal is committed. Unchanged refers to
saved definitions, workbook staging and inventory authority: it does not promise
to retain unsaved controls in a form being unloaded. Preserve existing dismissal
and local-state disposal. Do not save, post, clear workbook staging, reload a
catalog or add a confirmation prompt. The fixed CLOSED explanation is
"Production form dismissed; no save, posting or Domain application is asserted."
A dismissal exception may record FAILED/Error/Unknown with fixed guidance to
inspect the form; it must never become CLOSED merely because its handler returned.
All source-event references are empty. No draft values, identities, paths, raw
exceptions or credentials belong in these observations.

Observe only the captured still-open workbook and original invSys session and
warehouse. A stale session, changed warehouse, signed-out user or missing captured
workbook still permits dismissal, without attribution to a new context or active
workbook. Programmatic Unload, termination, workbook shutdown, initialization and
internal replacement add no user Close records. Optional disabled/unavailable
tracking cannot block dismissal or retry the owner; unavailable tracking must
remain visibly reported through an operator notice even after the form disappears.

Native QueryClose may synchronously hide the form, finish that dismissal's
observation, then allow normal native teardown. It must not retain a hidden
reusable instance, cancel close while reporting CLOSED, or defer the record until
a subsequent launch. The existing public launcher must reopen the same eligible
operator workbook normally, preserving workbook staging and unknown columns.
This refinement does not change repeated-launch resolution, rebinding or reuse.
Production Open remains a separately unproved control surface.

For this control only CLOSED establishes CommandCompleted, solely for dismissal.
REQUESTED and FAILED cannot conclude; CONFIRMED, APPLIED, VALIDATED and STAGED
are unsupported. Empty source references cannot establish SourceEventsApplied.
D13 requires packaged actual-handler and native-window RED/GREEN, internal-unload
and workbook-close exclusions, public-launcher reopening, captured-context and
permission-loss cases, optional tracking, redaction, immutable prior observations
and preserved authority/workbook data. Separate recordings, publication and
How-To/Diagnostic/Compare evidence must retain the same local-only meaning.
Compile, layout, static-maintenance, live-role, full-chain and reusable regressions
remain required. This names an existing control under D18; it changes no business
owner, close behavior, permission or authority contract and needs no repeat approval.

Implementation constraint for this existing Close contract: the form keeps only
typed delegates to a bounded Operations helper. Maintenance exception
`PRODUCTION-CLOSE-NATIVE-HOOK-01` permits exactly four added source lines in
`frmProduction` (11,681 to11,685) for the native QueryClose event and its separator.
The existing button handler is replaced in place. Observation, context checks,
completion and notices remain outside the oversized form. No other oversized
module growth or dynamic-call/duplicate-body increase is authorized by this
exception; it changes no operator behavior defined above.

**4be.1 Recipe connection write stability (approved 2026-09-30 UTC):**
The structure refinement below requires preserving the existing editing algorithm.
Packaged baseline tests reveal that Update can retain old quantity/percentage and
lose routing values despite a successful local status. The disposable diagnostic
confirms all seven expected editor values immediately before Update and one
hidden-list selection callback during the handler; afterwards three routing
fields are empty and quantity/percentage retain their original values. The
callback reloads the editor while the writer still reads subsequent fields from
that editor. This diagnosis and approval preceded runtime changes; the frozen
baseline remains available for the protecting RED evidence.

Approved explicit exception: after existing connection validation succeeds,
Connect/Update capture the seven editor values once and write that snapshot to
the chosen local connection row. Selection callbacks must not substitute older
or cleared editor values into the same write. Preserve the existing validation,
case-insensitive duplicate exclusion, append/update selection rules, quantity and
percentage trimming, visible refresh and separate owning Save command. An
unchanged-value Update must preserve the row and may finish STAGED. This is local
draft behavior only; it changes no authority, permission, schema or Domain write.
Failures remain FAILED/Unknown without a rollback promise.

The user explicitly approved this connection-write change on 2026-09-30 UTC.
This decision qualifies the preservation language in the next subsection;
the stable-input correction is authorized before runtime implementation and must
not be hidden as tracking instrumentation. Protect it
through the actual packaged Update handler, including all seven fields, blank/
nonnumeric/negative-other-field cases allowed by current validation, unchanged
values, other rows, selection and existing reusable Production regressions.

**4be.1 Recipe structure observations (discovered-control refinement; acceptance pending):**
Under the approved D18 local-draft and semantic-inheritance rules, catalog18 adds
the following existing Recipe Designer commands, preserving catalogs1-17 exactly:

| ControlId | Caption | Actual handler |
|---|---|---|
| `PRODUCTION_RECIPE_ADD_PROCESS` | Add Process | `mBtnRecipeAddProcess_Click` |
| `PRODUCTION_RECIPE_REMOVE_PROCESS` | Remove Process | `mBtnRecipeRemoveProcess_Click` |
| `PRODUCTION_RECIPE_CONNECT` | Connect | `mBtnRecipeConnect_Click` |
| `PRODUCTION_RECIPE_UPDATE_CONNECTION` | Update | `mBtnRecipeUpdateConnection_Click` |
| `PRODUCTION_RECIPE_DISCONNECT` | Disconnect | `mBtnRecipeDisconnect_Click` |

OwnerId is `PRODUCTION_DESIGNER`, role Production, class Command, capability
PROD_POST with the existing ADMIN_MAINT alternative. Surface is Operations >
Production > Recipe Designer. EventCode is ControlId + `_` + OutcomeCode.
REQUESTED is Info/Unknown before current-context permission and local validation.
STAGED is Info/Unchanged with respect to saved definitions after the selected
local edit finishes. REJECTED is Warning/Unchanged for missing selection or
existing validation refusal; DENIED is Blocked/Unchanged before editing. FAILED
is Error/Unknown and advises inspecting the current draft without promising rollback.

Preserve existing edit semantics except for the approved stable-input correction above:

- Add Process copies the selected entry from the released-Process list into a
  new local node, using the existing count-based `N` identifier search with
  case-insensitive collision detection. Preserve Process identity/version/name,
  appended execution order, selected row and connection-choice refresh. The
  observation does not assert a fresh Domain status check or save/release.
- Remove Process requires a selected node, removes its incoming and outgoing
  local connections using case-insensitive node matching, removes that node,
  renumbers remaining execution order and refreshes choices/display. Preserve
  unrelated nodes, connections and instruction values; missing selection is a
  no-op and cannot conclude successfully.
- Connect and Update retain the existing required source/output/target/input
  checks, self-node refusal, at-least-one-positive quantity/percentage check,
  UOM selection and existing whole-quantity validation. Do not silently tighten
  the other quantity/percentage field or add graph repair/validation. Preserve
  case-insensitive duplicate-target-input refusal and Update's exclusion of its
  selected connection from that check. Connect appends; Update overwrites the
  selected hidden connection row, or appends when no row is selected. Preserve
  all seven declared connection fields, trimming of quantity/percentage text,
  selection and display refresh. An unchanged-value Update can finish STAGED.
- Disconnect retains visible display-row mapping to the hidden connection index
  and the existing hidden-selection fallback when that mapping is negative.
  An invalid final index is a no-op/refusal. A valid row is removed, display and
  choices refresh, and the connection editor clears. Preserve unaffected rows
  and existing status wording, including no new success notice for Remove Process.

Require the original live captured workbook, unchanged warehouse/session and
current capability before any edit or normalization. Stale, signed-out or closed
bindings refuse without retargeting or attributing records to a replacement
context. Loading, re-entrancy and programmatic choice/display callbacks create
no extra actions. Disabled or unavailable optional tracking cannot block an
authorized edit; unavailable tracking is visible. Record fixed redacted facts,
never draft text, node/Process/Recipe identities, entered numbers, selections,
workbook paths or source-event references. A partial failure may retain local
changes and cannot claim rollback or saved-definition mutation.

For these five controls, only STAGED establishes local CommandCompleted, with
Domain application not asserted. REQUESTED/REJECTED/DENIED/FAILED cannot conclude;
VALIDATED/COMPLETED/CONFIRMED/APPLIED are unsupported. Empty references cannot
establish SourceEventsApplied. D13 requires packaged actual-handler RED/GREEN
before runtime edits, protecting these existing behaviors, partial-failure
uncertainty, context/permission/loading/nested guards, optional tracking,
redaction, immutable earlier records, saved authority and unknown user columns.
Separate recording/publication/How-To/Diagnostic/Compare evidence and current
compile/layout/static/live-role/full-chain/reusable regressions remain required.
This names discovered controls within the approved contract; it changes no
authority store, permission boundary or Domain schema. The only authorized
connection-edit algorithm correction is the explicit stable-input decision above.

**4be.1 Recipe ordering observations (discovered-control refinement; acceptance pending):**
Under the approved D18 local-draft and semantic-inheritance rules, catalog17 adds
`PRODUCTION_RECIPE_MOVE_UP`, `PRODUCTION_RECIPE_MOVE_DOWN` and
`PRODUCTION_RECIPE_AUTO_ORDER` for the existing `mBtnRecipeMoveUp_Click`,
`mBtnRecipeMoveDown_Click` and `mBtnRecipeAutoOrder_Click` handlers. Preserve
catalogs1-16 exactly. OwnerId is `PRODUCTION_DESIGNER`, role Production, class
Command, capability PROD_POST with the existing ADMIN_MAINT alternative. The
surface is Operations > Production > Recipe Designer; fixed captions remain
Move Up, Move Down and Auto Order. EventCode is ControlId + `_` + OutcomeCode.

REQUESTED is Info/Unknown before current-context permission and local validation.
STAGED is Info/Unchanged with respect to saved definitions when a selected row
moves to a valid adjacent row, or when the existing Auto Order operation finishes
and its local acyclic check succeeds. Auto Order on an empty or already ordered
draft may therefore finish STAGED without changing row order. This is not recipe
validation, proof of complete/resolved graph references, or a claim of persistence.
REJECTED is Warning/Unchanged for an invalid movement source/destination or an
unsuccessful local acyclic check. DENIED is Blocked/Unchanged before editing;
FAILED is Error/Unknown with an instruction to inspect the current draft.

Preserve the existing ordering algorithm, its node-count-squared pass bound,
case-insensitive node identity matching, declared-column row movement and
selection-following. Preserve instruction-ordinal normalization on actual movement,
recipe execution-order renumbering and connection-choice refresh. Up/Down retain
renumbering/choice refresh even when movement cannot occur. Auto Order retains
its connection-display refresh and may partially reorder/renumber before rejecting
a cycle or other graph shape rejected by the existing check. Rejection does not
promise a local rollback. Keep all node/component identities and connection values;
do not introduce graph repair, implicit validation, save/release, inventory actions,
new authority or a different ordering algorithm.

Before ordering or normalization, require the original live captured workbook,
unchanged warehouse/session and current capability. Stale, signed-out or closed
bindings refuse without redirecting or attributing activity to a replacement
context. Loading, re-entrancy and programmatic selection/choice refresh create no
extra actions. Disabled/unavailable optional tracking must not block authorized
ordering; report unavailable tracking visibly. Activity contains fixed explanations
only, with no draft text, node/process/recipe IDs, quantities, selection values,
workbook paths or source-event references.

For exactly these three controls, only STAGED is a positive CommandCompleted
owner fact, retaining the existing "Domain application not asserted" distinction.
REQUESTED, REJECTED, DENIED and FAILED cannot conclude; VALIDATED, COMPLETED,
CONFIRMED and APPLIED are unsupported. Empty references cannot establish
SourceEventsApplied. Required packaged-handler RED/GREEN protects actual movement,
no-selection/bounds behavior, empty/already ordered and rejected graph cases,
partial-failure uncertainty, captured-context/permission/loading/nested guards,
optional tracking, redaction, immutable records, saved authority and custom columns.
Recording/publication and How-To/Diagnostic/Compare need separate evidence. This
specifies discovered controls within the approved contract; it does not weaken an
architectural rule or change the existing local ordering semantics.

**4be.1 Process instruction editor observations (discovered-control refinement):**
The existing `mBtnProcessInstructionAdd_Click`, `mBtnProcessInstructionUpdate_Click`,
`mBtnProcessInstructionRemove_Click`, `mBtnProcessInstructionUp_Click` and
`mBtnProcessInstructionDown_Click` handlers inherit the approved D18 local-draft,
captured-context, owner-fact and no-keystroke rules. Catalog14 adds exactly
`PRODUCTION_PROCESS_INSTRUCTION_ADD`, `PRODUCTION_PROCESS_INSTRUCTION_UPDATE`,
`PRODUCTION_PROCESS_INSTRUCTION_REMOVE`, `PRODUCTION_PROCESS_INSTRUCTION_UP` and
`PRODUCTION_PROCESS_INSTRUCTION_DOWN`, preserving catalogs1-13. OwnerId is
`PRODUCTION_DESIGNER`, role Production, class Command, existing capability PROD_POST
with the existing ADMIN_MAINT alternative. Fixed captions are Add, Update, Remove,
Up and Down; the fixed surface is Operations > Production > Process Designer >
Instructions. EventCode is ControlId + `_` + OutcomeCode.

REQUESTED is Info/Unknown before current-context capability and local validation.
STAGED is Info/Unchanged with respect to saved definitions: the selected local
instruction operation finished. Blank Add, absent required selection and a move
beyond either list boundary produce REJECTED (Warning/Unchanged), not completion.
Preserve existing authorized edit semantics: Add and Update trim text; Update may
set an empty instruction for subsequent validation; Remove and movement preserve
the existing ordinal rules. Do not introduce automatic saves, releases, text
clearing or selection changes. DENIED is Blocked/Unchanged before the edit. FAILED
is Error/Unknown and does not imply rollback of a partially changed local list.
COMPLETED, CONFIRMED, VALIDATED and APPLIED are unsupported for these five controls.

Use the original live captured workbook and target/session, without redirecting
to the active window. Stale context/closed workbook refuses the edit without a
replacement-context record. Current-context denial is observable. Re-entrant,
initialization and programmatic list changes do not create extra user actions;
optional disabled/unavailable tracking must not block the authorized edit.
Activity carries no instruction text, selected-row value, draft/design identity
or source-event reference. Canonical Designs and inventory remain unchanged.

For precisely these five controls, only STAGED is a positive CommandCompleted
owner fact; REQUESTED/REJECTED/DENIED/FAILED are not. SourceEventsApplied cannot
conclude from their empty references. Record original action order and publish
original identities; How-To, Diagnostic and Compare retain that distinction.
Packaged tests invoke the actual handlers, cover valid/rejected/denied edits,
tracking failure and stale bindings, preserve unknown workbook columns and saved
authority, and retain prior catalog definitions and GREEN identities. This
clarifies discovered controls under semantic inheritance; it changes no authority,
permission grant or saved-definition contract.

**Reconcile action coverage refinement (D18; focused recording gate implemented):**
Catalog34 adds these existing Admin controls under `ADMIN_SHIPMENT_RECONCILE`
ownership and existing ADMIN_MAINT authority. Catalog1--33 definitions remain
unchanged. This records existing actions; D14-RECON-01/D8-RECON-01 still govern
business behavior, including permitted Admin local targets.

| ControlId | Caption / surface | Handler boundary and outcomes after REQUESTED |
|---|---|---|
| `ADMIN_RECONCILE_OPEN` | Shipment Reconcile / Admin | Public launcher; OPENED only on actual selection-form presentation; REJECTED when no valid history/target is available; FAILED on an opening error. |
| `ADMIN_RECONCILE_INSPECT` | Inspect / Admin > Shipment Reconcile | Actual Inspect handler through callback validation and its existing native narrative confirmation; NO_CORRECTION for a valid inspection needing no correction, CANCELLED for empty/cancelled narrative, REJECTED for invalid selection/history/changed quantity, DENIED for failed live authorization, CONFIRMED only when the queue owner accepts the correction, FAILED for other errors. |
| `ADMIN_RECONCILE_CANCEL` | Cancel / Admin > Shipment Reconcile | Actual Cancel handler, including Escape and native window-close; CANCELLED after dismissal, FAILED if dismissal fails. Internal unload is not an operator action. |

Open/Cancel are Navigation; Inspect is Command. Typing, scrolling, native narrative
entry and confirmation responses are not fabricated as separate command clicks:
the native dialog belongs to Inspect and its response determines Inspect's result,
as with other command confirmation dialogs. No selection, narrative, key, quantity,
path or raw error text enters activity. OPENED, NO_CORRECTION, CANCELLED, REJECTED
and DENIED have Unchanged effect; REQUESTED/CONFIRMED/FAILED remain Unknown about
canonical data. Messages are fixed and must distinguish queuing from application.
Only OPENED for Open and CONFIRMED for Inspect are positive CommandCompleted facts.
CONFIRMED references exactly the new correction event as Inventory/Submitted;
FAILED may reference an owner-returned new event as Unknown. Never use the older
corrected shipment as evidence that this action submitted a correction. Other
outcomes have no references. SourceEventsApplied requires later published exact
Domain evidence; command completion alone cannot satisfy it.

Optional tracking cannot block or repeat Reconcile. Capture the originating
context; changed context leaves incomplete original evidence without attributing
the action to a later target/user. Require packaged absent-record RED before
implementation, retained203 checks, per-control/user suppression, tracking failure,
publication/guide conclusions and visible native evidence. The initial NAS-context
test does not settle local-target recording eligibility; no local exclusion or
shared-store policy change is authorized by this refinement.

Focused acceptance,2026-10-12: unpromoted recording-06 passes248/248, retaining
all203 prior identity/authority/native checks. Actual Open/Inspect/Cancel handlers
produce the specified records; global/action/user suppression preserves business
execution. Core rejects invalid correction references. Original business context
is captured before optional logging; reauthentication during logging refuses the
correction. The same candidate subsequently passes258/258 with the exact248-check
prefix: real activity-store write failures preserve one business execution,
one fixed warning, truthful incomplete records and unchanged inventory.
The command-guide extension passes330/330 with the exact258 prefix: independent native
recordings, exact publication, versioned guide authoring, Concluded versus
Incomplete CommandCompleted evaluation and all three presentations pass. Six
guide captures show multiline instructions, full provenance and saved conclusions.
Original evidence and inventory remain unchanged through that gate. The subsequent
360/360 extension retains all330 checks and proves SourceEventsApplied through
actual version2 guide editing and independent evaluation: Awaiting before exact
owning application, Concluded after fresh publication. Exact System_Key/source-line
hash, duplicate protection and other-entity/custom-value preservation pass.
Original Submitted observations and the earlier Awaiting result remain immutable.
Two additional reviewed captures show the saved source status/conclusion. This
adds tests only, not a replay adapter or a new contract. Local-target recording
qualification is tracked by D18-LOCAL-01 below. Exact D13 evidence is in the code Reconcile receipt;
this is not complete4be-A acceptance.

**D18-LOCAL-01 — local recording eligibility (APPROVED by user, 2026-10-12 Pacific; local increment qualified):**
The199-check packaged diagnostic confirms that Reconcile queues in a genuinely
resolved WH_SOURCE_LOCAL context and in the valid signed-in fallback fixture,
while enabled policy remains readable but recording context/activity/journal
stores are unavailable. Neither case records activity or shows a tracking warning.
This is observed behavior, not an accepted exclusion from comprehensive recording.

Approved decision: optional activity recording and the recording/guide library
use the captured, fully resolved warehouse's own existing RuntimeRoot, whether
local or UNC. A valid signed-in local fallback warehouse is also eligible as its
own context. No trusted invSys actor or no valid existing runtime remains
ineligible. An unavailable NAS library never redirects a captured context into a
different local root. Preserve all role/capability, per-action/per-user policy,
integrity, immutable history and session/target binding checks. Optional storage
failure remains non-blocking with truthful incomplete evidence and the existing
tracking-unavailable notice. This decision changes no business-operation or replay
target eligibility; their existing gates still apply independently.

Change the shared context/activity/journal eligibility consistently;
do not patch Reconcile alone. D13 must first show missing local observations and
journal creation through packaged handlers, then prove local recording/library
use, NAS behavior, sign-out/target-change refusal, policy suppression, storage
failure and unchanged business results. Diagnostic evidence alone is not GREEN
acceptance of the implementation. Plan022 and Controls1.563 track this approved
decision. Focused packaged RED210/24 becomes GREEN285, retaining234 focused and195
compatible historical assertions; four old local-absence expectations are
superseded by this approval. Forty-eight boundary checks and three reviewed saved-
guide captures pass. NAS/native360, Settings202, per-user104, smoke86 and
chain32/live-role48/Create15 pass on the same unpromoted candidate, with five cold
compiles, static checks, preservation and clean native audits. This qualifies the
local increment, not comprehensive4be-A acceptance; see the code
`plan022_slice4be_local_recording_results.md`. No business/replay gate is changed.

Implementation clarification within this approved decision: recording completion
checks the captured actor's capability through headless Auth for the exact current
warehouse/station. It must not substitute the NAS-only role-UI reachability check
for that authority check. The original session/context must still match after
authorization; retain the registered capability and existing Production Admin
alternative. Business callbacks and replay keep their independent eligibility.
The initial completion/capture failures and their corrections remain traceable in
the code receipt. Recording-policy editing retains its independent NAS gate; local
enforcement tests configure policy in a permitted context before resolving locally.

**Users & Roles writes (D18 discovered-control refinement; acceptance pending):**
Shared expected-conclusion editor refinement: selecting a registered Users write
control must offer SAVED; selecting ADMIN_DEMO_SEED must offer APPLIED alongside
its other registered outcomes. Selecting an outcome does not fabricate evidence
or change the existing CommandCompleted/SourceEventsApplied distinction. Retain
existing choices and exclude outcomes not registered for the selected control.
Protect these choices through the actual packaged selection handler before fixing
the shared list. This clarifies existing D18 authoring, not a new replay contract.

Focused editor evidence,2026-10-12: actual-handler RED35/4 -> GREEN43 retains
all39 RED checks and selects the four outcomes. Saved/Applied captures are readable.
This establishes shared choice availability, not independent Users/Seed guide
conclusions; see the code expected-outcome choices receipt for qualification.

Catalog38 adds `ADMIN_USER_SAVE` (Create / Update), `ADMIN_USER_DEACTIVATE`
(Deactivate), and `ADMIN_USER_DELETE` (Delete), Command class, Admin > Users &
Roles surface, `ADMIN_USERS_ROLES` owner and existing ADMIN_MAINT capability.
All prior157 definitions remain unchanged. This implements D18 coverage under
semantic inheritance; approved D8-USERS-01 remains the write authority contract.

Observe the actual form handlers using their original captured context and inputs.
REQUESTED precedes validation/confirmation. Core supplies SAVED only after confirmed
Auth persistence, REJECTED for pre-write validation refusal, DENIED for authority
refusal, and FAILED for an execution/persistence error. The form supplies CANCELLED
when Delete confirmation is declined. REQUESTED/SAVED/DENIED/FAILED have Unknown
data effect; REJECTED/CANCELLED have Unchanged effect. Do not infer rollback or a
data difference from a save. Only SAVED supports CommandCompleted. No source-event
references or Domain application are asserted. Fixed messages disclose action and
outcome only, never target-account IDs, credentials, scopes, role selections,
paths, entered values or raw errors. The envelope retains its required actor ID.

Optional recording must neither block nor repeat the write. Suppression is quiet;
storage/context failures show one fixed tracking notice and honest incomplete
evidence. Changed context never attributes a stale form action to a new actor or
warehouse. Preserve reads, confirmation, owner feedback, schema/ownership rules
and the approved D18-LOCAL-01 decision. D13 requires actual-handler absent-record
RED, retained authority regressions, success/refusal/cancellation/failure cases,
policy and storage/context boundaries, publication and independent guide evidence.
Other Users & Roles controls and existing layout defects remain pending.

Focused evidence,2026-10-12: missing-record RED33/37 -> GREEN353/353 on unpromoted
users-recording-01, retaining all259 prior authority checks. Actual handlers cover
confirmed saves, dirty-authority rejection, real BeforeSave cancellation, Reader
denial, declined Delete and quiet global/action/user suppression. All157 prior
definitions remain unchanged. Five cold/instrumented compiles, four reviewed
captures, preservation and delayed native audits pass. Context/storage boundaries,
publication, saved-guide conclusions and native acceptance remain open. The shared
editor's SAVED/APPLIED correction is qualified by the separate editor evidence above.
See the code Users recording receipt.
Fresh smoke86, Settings202, Seed114, Console118 and chain32/live-role48/Create15
retain their prior ordered checks, with normal closure/restoration and zero
delayed native failures through20:00:09.5420332UTC. This qualifies the automated
recording checkpoint, not comprehensive Users or4be-A acceptance.

Subsequent storage evidence,2026-10-12: GREEN420 retains all353 checks and adds
six real attempt/outcome file-Open failures through the three packaged handlers.
Each still persists once, shows one fixed notice and leaves honest partial evidence;
fresh read-only Auth checks, privacy and preservation pass. Packages are unchanged.
See the code Users storage receipt; context/continuous recording, publication,
independent guides and native acceptance remain open.

Context-entry diagnostic,2026-10-12: packaged RED254/3 shows Save, Deactivate and
Delete omit the fixed tracking notice when sign-out happens inside optional
recording entry. All nine sign-out/actor/warehouse-change cases preserve Core's
write refusal, both authorities and prior activity without stale attribution.
The observer compared against a live context read before the optional call;
compare after the call to enforce the existing notice requirement. This is an
implementation correction under D18/D8-USERS-01, with no authority or policy change.

Expanded GREEN493/493 retains all420 prior checks and all257 focused RED checks
in order. Nine context changes and six real storage failures pass on the corrected
candidate. Five cold/instrumented compiles, four reviewed captures, unchanged
static metrics/caps, preservation and delayed native audits pass. Only the Admin
observer changes among335 compiled components. Fresh chain32/live-role48/Create15
retains prior checks and passes unassisted closure, preservation and native audits.
See the code Users context receipt; broader context/continuous recording and guide
acceptance remain open.

Subsequent test-only qualification,2026-10-12: GREEN129 proves three continuous
Users sequences, exact publication and independently evaluated SAVED guides.
Nine fresh Auth results confirm one persistence per command. A real final-outcome
Open failure leaves business success and incomplete recording; evaluation cannot
borrow the source run's conclusion. Six reviewed guide captures show multiline
instructions, provenance and successful/incomplete conclusions in the three views.
Five instrumented compiles, unchanged static metrics/caps, preservation and delayed
native audit pass. Packages match the qualified493/chain candidate; no product or
contract change. See the code Users guide receipt. Native warning/confirmation,
existing clipping, other controls and further context/reentrancy coverage remain open.

**Admin Console coverage (D18 discovered-control refinement):**
Catalog36 adds `ADMIN_CONSOLE_OPEN`, caption **Admin Console**, Admin surface,
Navigation class, `ADMIN_CONSOLE` owner and existing ADMIN_MAINT capability.
Catalog1–35 definitions remain unchanged. The actual `modAdmin.Admin_Click`
callback records REQUESTED then OPENED only when `OpenAdminConsole` returns True
after its existing preparation, refresh and sheet activation; False or an error
records FAILED. All three have Unknown data effect because console preparation
changes local projections; REQUESTED/OPENED are Info, FAILED is Error. Only OPENED
supports CommandCompleted. No processing, deployment or Domain application is
asserted; all references are empty and SourceEventsApplied cannot conclude.

Capture the original operator workbook and existing console read scope before
optional observation. Preserve existing scan/aggregation semantics, custom columns,
owning result/error behavior and Ribbon permission gates. Logging must not retarget,
repeat or block the owner, or displace its selected surface. Session changes leave truthful original evidence and
one tracking-unavailable notice. Do not log console values, account/warehouse
payloads, paths or diagnostics. Only fixed action/outcome messages enter activity.
Normal suppression preserves the original operation without a tracking warning.
No user-side refresh command or console button is invented by this entry.

D13 first exercises the actual packaged Ribbon/callback for missing records,
successful presentation, a real opening failure, live authorization, policy
suppression and workbook/authority preservation. Then protect context/storage
failure boundaries and independent recording/publication/guide conclusions with
visible evidence. This implements comprehensive D18 coverage under semantic
inheritance; it changes no business permission or D18-LOCAL-01 decision.

Verified2026-10-12: eligible NAS callback/boundary118 on console-03, with guide188
and six reviewed captures reused from console-02 after compiled-component comparison.
Fresh Verify130, Reconcile258, Settings202, smoke86 and chain32/live-role48/Create15,
compiles, preservation, delayed native audits and static03 pass. The code receipt
`plan022_slice4be_admin_console_results.md` states exact reuse limits. This closes
this control's coverage, not D18-LOCAL-01 or4be-A.

**D18-ROOT-01 -- Add Warehouse Root persistence feedback (APPROVED 2026-10-13):**
The packaged `btnAdminWarehouseRoot` diagnostic proves that a refused local
preference write is suppressed by `RememberWarehouseScanRoot`, after which the
callback can say "Warehouse root remembered and directory refreshed." RED53/1
retains all30 preceding preservation checks; no observation is implemented yet.

Approved owner rule: report the root as remembered only after the current-profile
preference write returns without error and readback exactly matches the intended
stored root list. Write error, read error or mismatch means unconfirmed persistence,
without claiming that no partial change occurred or that anything was rolled back.
Retain normalization, case-insensitive deduplication, newest-first ordering and
the eight-root limit. Blank/Cancel still exits without writing or refreshing.
Do not add existence checks, repair, credentials, target selection or authority.

On unconfirmed persistence, retain the existing single directory-refresh attempt.
Its final feedback must start "Warehouse root preference could not be confirmed."
If refresh succeeds, append "Warehouse directory refreshed." If refresh fails,
append its existing error report/fallback. Use one warning dialog for this combined
result. Confirmed persistence keeps existing success/failure feedback. Preserve
captured workbook/custom columns, permissions and the original owner sequence;
optional future recording must not expand discovery or redirect the operation.
The local Admin preference remains separate from canonical Config and Domain data.

Extend the packaged test before implementation to protect write
refusal, failed/mismatched readback, successful persistence, cancellation and
directory failure after either persistence result. Observation must use these
owner facts; it cannot infer success from a returned Sub or displayed text.
This approved decision changes failure feedback and makes persistence confirmation
explicit; it does not add a catalog definition or establish4be-A acceptance.
See code `plan022_slice4be_admin_root_write_results.md` for exact diagnostic evidence.

Verified2026-10-13: expanded RED96/15 -> GREEN120 on unpromoted root-feedback-01,
with reviewed native warnings, directory149, smoke86, chain32/live48/Create15,
five cold compiles and static limits. The owner correction is scoped-qualified;
catalog39/161 is unchanged at that owner checkpoint; recording is qualified below.

**Aggregation recording (D18 discovered-control refinement,2026-10-15; acceptance pending):**

Catalog43 adds seven existing controls under owner `ADMIN_HQ_AGGREGATION`,
ADMIN_MAINT and surface **Admin > Aggregation**, preserving catalogs1-42.
This inherits approved D18 observations and D8-AGG-01 ownership; it grants no
Training purpose, replay adapter, Windows access or additional warehouse authority.

| ControlId suffix after `ADMIN_AGGREGATION_` | Existing entry | Class | Positive owner fact |
|---|---|---|---|
| OPEN | Aggregate Global Snapshot callback / visible form | Navigation | OPENED |
| REFRESH | Refresh Connected | Command | DISCOVERED; discovery returned, not complete warehouse coverage. |
| ADD_SERVER | Add Server | Navigation | STAGED; connection entry focused, no connection asserted. |
| CONNECT | Connect + Discover | Command | CONNECTED; the Windows connection returned success. |
| SELECT_SOURCE | Deliberate source-list click | Navigation | SELECTED; session-only choice, not aggregation. |
| AGGREGATE | Aggregate Selected Sources | Command | COMPLETED only after the owning command confirms complete advisory output. |
| CLOSE | Close button or window close | Navigation | CLOSED once for actual dismissal. |

Record an eligible deliberate action's correlated REQUESTED/result pair using
the captured source workbook/session. Preserve policy/user/storage/context gates,
the live form surface and ordinary authorized work. Initialization, programmatic
load/smoke, source-list population, typing, rendering and progress are not separate
actions. Optional notices are yields: jointly recheck the original source,
trusted feed and captured selected paths before further owner work.

Only the table's positive facts satisfy CommandCompleted for their own control.
AGGREGATE also supports REJECTED, DENIED, FAILED, CANCELLED, INDETERMINATE and
COMPLETED_STOPPED. A stopped complete output stays acknowledged; incomplete or
unknown persistence stays nonpositive. Describe only confirmed output/receipt
facts: neither failed connection nor a later workbook-audit failure establishes
that a retry receipt exists. Preserve known Core results without inferring rollback
or inventing artifacts. Offer the supported outcomes in the expectation editor.
All source references are empty and DataEffect is Unknown; advisory aggregation
never establishes canonical inventory application. REQUESTED/positive/CANCELLED
are Info; REJECTED/DENIED/INDETERMINATE/COMPLETED_STOPPED Warning; FAILED Error.
Logs exclude credentials, entered roots/paths/values, row values, receipt contents
and raw reports. Windows connection remains operator-required for R1 replay;
scheduled/headless aggregation retains its separate authorization.

D13: actual callback/form absent-observation RED52/52 becomes scoped GREEN104 on
recording01, with exact persisted output, source preservation, policy suppression
and optional-store faults. A focused actual failed-connection/post-save-audit
RED25/2 becomes focused GREEN27 on recording02, retaining all assertions/order and
484 tooling pins. Complete source maintenance/static ratchets pass without an
exception (194 duplicates,9/45 dynamic calls and size caps). Recording02's full
104 passes too; same-package/tooling retention with27 proves125 distinct checks.
Independent guides and relevant regressions remain pending. Earlier
owner-09 joint matrices447 retain source45336d88 scope. Overall4be-A/B0 stays open.

**Tester recording (D18 discovered-control refinement,2026-10-13; scoped-qualified):**
Catalog42 adds seven existing Admin controls under owner `ADMIN_TESTER_SETUP`,
ADMIN_MAINT and surface **Admin > Test Environment Setup**; preserve catalogs1-41.
This implements comprehensive D18 observations after qualified D8-TESTER-01,
without changing owner authority, receipt ownership, Training purpose or replay.

| ControlId suffix after `ADMIN_TESTER_` | Caption / entry | Class | Positive result |
|---|---|---|---|
| OPEN | Test Environment Setup / existing Ribbon callback | Navigation | OPENED after visible presentation. |
| SETUP | Setup / Setup branch | Command | COMPLETED only when the Core Setup owner returns success. |
| DELETE | Delete Generated | Command | COMPLETED only after Core confirms cleanup and receipt finalization. |
| OPEN_WORKBOOK | Open Workbook | Navigation | OPENED for the captured generated Receiving workbook. |
| BROWSE_HUB | Find warehouse folder / existing hub helper | Command | STAGED after assignment of a selected folder. |
| FIND_SHAREPOINT | Find publication folder / existing SharePoint helper | Command | STAGED after detection/selection is assigned. |
| CLOSE | Close / either Close button / window close | Navigation | CLOSED once for an actual dismissal. |

Record one REQUESTED/result pair for each eligible deliberate action. Preserve
Core's fixed COMPLETED/REJECTED/DENIED/FAILED result codes; form validation is
REJECTED, declined cleanup or empty hub selection is CANCELLED, and absent
publication-folder detection/selection is UNAVAILABLE. Opening errors are FAILED.
Do not infer results from displayed text or repeat owners for evidence. DENIED or
FAILED can follow partial work; neither claims rollback or an untouched destination.
Only the table's positive results satisfy CommandCompleted for their own control;
offer those outcomes in the existing expectation editor. All source references
are empty: Setup completion is no proof of inventory application or replay fitness.
DataEffect is Unknown except CANCELLED (Unchanged). REQUESTED/positive/CANCELLED
are Info, REJECTED/DENIED/UNAVAILABLE Warning, and FAILED Error.

Capture the original source workbook/session before optional recording. Retain
that context throughout the form; reopening captures anew, stale forms never
rebind. Source policy/user/storage/lifecycle gates remain independent of the
destination being provisioned or deleted. Preserve owner results, exact generated
workbook opening and the live surface around optional tracking; tracking loss
must not block ordinary authorized work and gives at most the existing notice.
Events/logs exclude credentials, entered paths/values, destination identities,
receipt contents and raw downstream reports. Typing, initialization, programmatic
defaults/assignments, progress labels, resize and rendering are not separate actions.
External folder dialogs remain operator-required; these observations add no replay
adapter or authorization. Retain D8-TESTER-01's separate headless fixture path.

D13: exercise actual packaged callback/handlers for absent-observation RED, then
GREEN including the existing164 owner checks, policy/user/context/storage gates,
owner-result/redaction preservation, independent recordings and saved successful,
failed and incomplete guide conclusions, visible comparison and applicable
compile/layout/static/live-role/full-chain checks. This is semantic inheritance
under approved D18; overall4be-A and early B0 remain open.

Packaged RED20/46 on tester-owner-08 becomes GREEN92, then expanded GREEN299 on
unpromoted tester-recording-01, retaining164 owner checks. Candidate02's fresh299
checks pass independent successful/incomplete/failed guide conclusions and visible
comparison, with clean preserved native closure. Compiled-component comparison and
fresh layout checks qualify reuse of the unchanged owner evidence. Candidate02
also passes Create381, Settings202, recording80, smoke86, chain32/live48/Create15,
cold compile/Operations startup and static limits, with preserved native closure.
Code `plan022_slice4be_admin_tester_recording_results.md` records exact scope and
visual limitations. Overall4be-A and early B0 remain open; no package promotion.

**Create Warehouse recording (D18 discovered-control refinement,2026-10-13; scoped-qualified):**
Catalog41 adds the following ten existing Admin controls under owner
`ADMIN_WAREHOUSE_CREATE`, existing ADMIN_MAINT and surface **Admin > Create Warehouse**.
Preserve catalogs1-40 and approved D8-CREATE-01. This names observations under
approved semantic inheritance; it grants no new owner permission or replay adapter.

| ControlId suffix after `ADMIN_CREATE_` | Caption / actual entry | Class | Result facts |
|---|---|---|---|
| OPEN | Create New Warehouse / Ribbon callback | Navigation | OPENED only after the form is visibly presented; FAILED on opening failure. |
| SUBMIT | Create / Create branch | Command | CREATED_LOCAL when bootstrap succeeds without requested publication; CREATED_PUBLISHED when both succeed; CREATED_PUBLISH_FAILED or CREATED_PUBLISH_DENIED preserve successful creation with unsuccessful publication. |
| RETRY_PUBLISH | Retry Publish / retry branch | Command | PUBLISHED on the existing publication owner's success. Never bootstrap. |
| PUBLISH_EXISTING | Publish Existing Warehouse | Command | PUBLISHED using the selected runtime's saved identity; never bootstrap. |
| OPEN_WORKBOOK | Open Workbook | Navigation | OPENED only for the exact captured generated Receiving workbook. |
| BROWSE_HUB | Browse... | Command | STAGED after the returned folder is assigned; CANCELLED when the picker returns no selection. |
| FIND_SHAREPOINT | Find... | Command | STAGED after detection/selection is assigned; UNAVAILABLE when neither returns a folder. |
| PURPOSE | Warehouse purpose | Navigation | SELECTED for a deliberate changed choice, with no selected value. |
| PUBLISH_OPTION | Publish initial artifacts to SharePoint | Command | STAGED for a deliberate changed option, with no Boolean value. |
| CLOSE | Close / Cancel / window close | Navigation | CLOSED for one actual dismissal; proves no save or publication. |

Each eligible deliberate handler entry records one REQUESTED/result pair. Validation
or duplicate refusal records REJECTED; Core authorization refusal records DENIED;
unconfirmed owner failure records FAILED. Core supplies fixed primitive outcome
codes alongside existing Boolean/report results; do not parse displayed text.
Create's partial outcomes distinguish an unconfirmed publication failure from a
publication authorization refusal. No outcome claims rollback. Source references
stay empty: these are owner command facts, not inventory event/application proof.
DataEffect is Unknown except CANCELLED (Unchanged). REQUESTED and positive results
are Info; REJECTED, DENIED and UNAVAILABLE are Warning; FAILED and the two partial
publication outcomes are Error. Messages exclude entered values, paths, credentials,
raw reports and destination identities; the envelope stays bound to the source.

Only CREATED_LOCAL/CREATED_PUBLISHED, PUBLISHED, OPENED, STAGED, SELECTED and CLOSED
support CommandCompleted for their respective controls. Expose the exact outcomes
in the existing expectation editor. A guide requiring CREATED_PUBLISHED cannot
borrow a prior success for a fresh partial or interrupted attempt. Preserve local
creation truth, exact generated-workbook opening, source session and captured
workbook. Reopening creates a new capture context; stale forms never rebind.

Policy, per-user, storage, context and recording-lifecycle gates remain unchanged;
optional tracking must not prevent ordinary authorized work or replace its result.
Capture/restore the exact live surface around optional tracking and report at most
one tracking-unavailable notice. Initialization, programmatic field updates, typing,
validation labels, resizing and rendering are not separate user actions. Textboxes
are unsaved inputs to the explicit commands, never keystroke observations. Picker
dialogs remain operator-required for replay; recording them grants no replay support.

D13 requires packaged callback/handler RED/GREEN, preservation of the110 owner
checks, policy/user/context/storage boundaries, independent successful/partial/
interrupted recordings and saved guide conclusions, visible evidence, compile,
layout, static, live-role and full-chain gates. No comprehensive4be-A acceptance
is implied by this refinement.

Verified2026-10-13 on unpromoted create-recording-02: catalog41/172, focused381
retaining all110 owner checks, four independent recordings and saved Concluded/
Incomplete/Failed results. Purpose/layout36,13 reviewed captures, Settings202,
recording80, smoke86, chain32/live48/Create15 and compile/static/preservation gates
pass. See code `plan022_slice4be_admin_create_recording_results.md` for REDs,
exact evidence and exclusions. Overall4be-A and native picker/replay acceptance
remain open.

**Add Warehouse Root recording (D18 discovered-control refinement; scoped-qualified):**
Catalog40 adds `ADMIN_WAREHOUSE_ROOT_ADD`, caption **Add Warehouse Root**, Admin
surface, Command class, owner `ADMIN_WAREHOUSE_ROOT_PREFERENCE`, existing
ADMIN_MAINT capability. Preserve catalog1-39 and approved D18-ROOT-01 behavior.
At the actual callback, record REQUESTED before the existing prompt/owner work;
blank/Cancel records CANCELLED without preference write or directory refresh.
Use the owner's confirmed-persistence Boolean and directory-open Boolean for
REMEMBERED_REFRESHED, REMEMBERED_REFRESH_FAILED, UNCONFIRMED_REFRESHED or
UNCONFIRMED_REFRESH_FAILED. An unexpected owner error records FAILED and retains
the existing error behavior. Never infer persistence from a returned Sub or UI text.

Only REMEMBERED_REFRESHED supports CommandCompleted. These records assert no
warehouse creation, target selection or Domain application.
Expose all four persistence/refresh outcomes in the guide expectation editor;
an independently observed unconfirmed result must not conclude a guide requiring
REMEMBERED_REFRESHED. An interrupted capture remains Incomplete.
Source references remain empty; effects are Unknown except CANCELLED (Unchanged). REQUESTED,
CANCELLED and REMEMBERED_REFRESHED are Info; unconfirmed persistence with successful
refresh is Warning; failed refresh or unexpected failure is Error. Record fixed
facts only, never entered paths, stored root lists, diagnostics or credentials.

Optional recording retains the original workbook, discovery scope, preference
normalization/order/limit, single owner invocation and D18-ROOT-01 feedback.
Discovery includes the owner's actual post-write remembered roots, while optional
recording must not add newly opened Config workbooks or change ambient warehouse
roots. D18 policy, per-user suppression, captured session/warehouse and storage
gates apply; tracking failure adds at most the existing optional tracking notice.
If optional discovery capture fails before observation starts, preserve owner work
and close any active recording for the captured context as Incomplete /
TRACKING_UNAVAILABLE; never fabricate the missing action or close another context.
No new permission, fallback storage, source reference or replay adapter is granted.

Protect the actual packaged callback with focused RED/GREEN, the existing owner
gate, policy/context/storage boundaries, independent recording/publication/guide
conclusion proof and visible evidence. This is semantic inheritance of approved
D18 and D18-ROOT-01, not a new owner contract or4be-A acceptance.

Scoped evidence: focused370 on unpromoted `validation-root-recording-04`, with
independent Concluded/Incomplete/Failed guide results and11 reviewed captures.
Directory219, Settings202, recording80, smoke86, chain32/live48/Create15 and
compile/static/preservation gates pass. See code
`plan022_slice4be_admin_root_recording_results.md` for REDs, exclusions and reuse
limits. Comprehensive Admin coverage and remaining4be-A acceptance stay open.

**View Warehouses coverage (D18 discovered-control refinement; scoped-qualified):**
Catalog39 adds `ADMIN_DIRECTORY_OPEN`, caption **View Warehouses**, Admin surface,
Navigation class, `ADMIN_WAREHOUSE_DIRECTORY` owner and existing ADMIN_MAINT
capability. Preserve catalog1-38. The actual `btnAdminWarehouses` callback records
REQUESTED before invoking its existing directory owner, then OPENED only when
that owner returns True after refresh and activation; False or an error records
FAILED. These observations remain subject to D18 policy/context/storage gates.
Effects remain Unknown,
references empty; REQUESTED/OPENED are Info and FAILED is Error. Only OPENED can
satisfy CommandCompleted. This proves presentation, not warehouse creation,
target selection, complete discovery, processing or Domain application.

Preserve the original workbook and existing open-Config/scan-root read scope
before optional observation; preserve the optional root prompt and any explicit
root it adds. Logging must not expand discovery by opening configuration books,
retarget the callback, repeat the owner, displace its selected surface, or change
the existing result/error. Preserve D14 local columns. Fixed observation messages
exclude paths, directory values, credentials and raw diagnostics. Suppression
must not warn; context/storage failures leave truthful evidence and at most one
tracking-unavailable notice without replacing the business result.

D13 requires actual packaged dispatch RED/GREEN, owner failure, policy/user/role
boundaries, read-scope preservation, then independent recording/publication/guide
conclusions and visible evidence. The separate Add Warehouse Root control is not
covered by this entry. This specifies a discovered control under approved D18
semantic inheritance; it changes no permission, authority or replay eligibility.

Focused packaged RED79/9 on local-recording-02 qualifies the absent definition/
observations while retaining the directory preservation checks. Candidate
directory-recording-01 implements catalog39 and captured read scope; focused101
and expanded149 pass, retaining prior checks. Independent guide219 preserves all149
and proves successful/incomplete saved conclusions from separate recordings.
Five cold compiles, static limits, seven reviewed captures, Settings202 and smoke86
pass, followed by chain32/live-role48/Create15 and Console188/six reviewed captures.
All preserve prior checks, packages/settings and normal closure with clean native
audits. This qualifies the scoped control on an unpromoted candidate.
See code `plan022_slice4be_admin_directory_recording_results.md` for scope and
excluded capture/fixture attempts. Preparation/root prompting retains its original
order before the observed directory owner; this is not complete Admin coverage.

**Verify Add-ins Published coverage (D18 discovered-control refinement):**
Catalog35 adds `ADMIN_VERIFY_ADDINS`, caption **Verify Add-ins Published**, Admin
surface, Command class, `ADMIN_ADDINS_VERIFY` owner and existing ADMIN_MAINT
capability. Catalog1–34 definitions remain unchanged. Observe the existing
`modAdmin.Verify_AddinsPublished` entry: REQUESTED, then VERIFIED only when its
owning file check returns True; otherwise FAILED. Unexpected errors also remain
FAILED. All outcomes have Unknown data effect because the callback can prepare
local workbook surfaces. VERIFIED is Info; FAILED is Error; REQUESTED is Info.
Only VERIFIED is positive CommandCompleted. It means the five required add-in
files were present and nonempty. VERIFIED must be selectable in the shared
Expected conclusion editor for this control. This is not hash/manifest validation,
deployment promotion or Domain application. SourceEventRefs is always empty; SourceEventsApplied
cannot conclude. Messages are fixed, with no paths, raw diagnostics or entered
values in activity. Existing operator result wording and verification rules stay.

Capture the original workbook/context and verification folder before optional
observation, preserve unknown columns, and never retarget because logging changes the active
workbook/session. An originally empty folder stays empty; it must not fall through
to a later target. If the captured session changes during observation, show the
fixed tracking-unavailable notice without altering the original file-check result.
Tracking failure/suppression must not block or repeat the file check.
Existing Ribbon permission gates remain; no new direct-call permission
exception or replay adapter is introduced. D13 requires packaged absent-record
RED/GREEN for successful/missing/zero-byte checks, owner invocation/result,
preservation, policy suppression, context changes and honest guide conclusions.
This implements existing comprehensive D18 coverage under semantic inheritance;
it does not decide D18-LOCAL-01 or change D16 publication verification.

Acceptance evidence2026-10-12: recording/guide202/202 preserves the prior130 checks;
the missing VERIFIED expectation choice has22/1 RED and23/23 GREEN. Six reviewed
captures show independent successful/incomplete conclusions and all three views.
Candidate03 also retains Reconcile360, Settings202, smoke86 and chain32/live-role48/
Create15. Compiles, static06 limits, preservation and delayed native audits pass.
See the code Verify Add-ins receipt for exact pins, scope and the excluded
native-error run. Eligible NAS recording/guide coverage is accepted; local
eligibility and remaining Admin coverage keep4be-A open.

- Maintain a versioned coverage catalog for every reachable Operations/Admin
  launcher, form command, deliberate page/selection action and result. Each
  entry names a stable ControlId, fixed captions, role/family, public handler,
  existing capability, tracking class, completion-evidence source, and any
  deliberate exclusion/reason. Retired controls require reachability evidence;
  unimplemented controls are marked pending. Comprehensive means every reachable
  action is accounted for, not keystroke or mouse-movement surveillance.
- Operations coverage includes shared session/target actions, Viewer,
  Receiving/Return/Dump, inventory creation/adjustment/retirement, Shipping
  Add/reserve/Remove/Hold/Send, Boxing build/unbox, and active Production
  Process/Recipe lifecycle, allocation, input, output and run actions.
  Admin coverage includes Settings, Generate/Create Warehouse, Seed, user
  management, processor/lock/reissue, snapshots/publication, Aggregator and
  implemented maintenance commands. Sensitive inputs are never recorded.
- Distinguish **Business event**, **User activity**, and **Current state**.
  Business events preserve their canonical identities. New user activity gets
  immutable generated ActivityId at real handler entry and linked outcome
  records; one action may reference zero, one or several business events.
  An attempted click, validation rejection, denial, cancellation, accepted
  submission, completed command and later Domain application are distinct.
  Programmatic control changes and backend calls are not user clicks.
- Activity envelopes carry schema/package version, record/ActivityId, optional
  SequenceId, WarehouseId, station and invSys actor IDs, ControlId/fixed captions,
  sequence ordinal, verified UTC, policy version, sanitized outcome code and
  source-event references. No keystrokes, entered selector values, arbitrary
  free text, secrets, credential/security internals, workstation/network paths
  or backend procedure names. User-management activity states action/outcome
  only; it does not disclose credential or account payloads to ordinary Viewers.
- Authorized originating handlers append only their eligible records through a
  Core primitive/serialized boundary to
  `<WarehouseRuntimeRoot>\Training\Activity\<WarehouseId>`.
  This new store contains immutable per-record JSON/integrity metadata, separate
  from canonical audit/event/inventory/design/config/auth/inbox authority.
  Core validates context, registered control and record type; recording a denied
  attempt grants no operation. Required audit/security writers remain effective.
- Use generated filenames, at most 1 MiB per record, warehouse/schema/hash
  validation and atomic publication. Retries with the same record ID are
  idempotent; a conflicting duplicate is rejected. Independent stations use
  distinct IDs. No shared mutable workbook or arbitrary caller-supplied path.
  Failed optional tracking never retries, blocks or rolls back the business
  command; show **Tracking unavailable** and incomplete evidence. There is no
  silent durable local fallback for an unavailable NAS library.
- New eligible Admin actions use this shared store. Existing station-local
  tblAdminAudit has no stable event ID or complete central discovery contract:
  historical coverage is unavailable; do not fabricate IDs from row positions
  or silently import station logs. Pre-sign-in actions have no trusted warehouse
  actor and are explicitly excluded from this warehouse activity store; existing
  security handling remains. Do not later attribute them to a new target/user.
  Target-changing actions end recording in the original context. Creation with
  no existing valid runtime cannot log to a nonexistent store.
- Default **Operator actions** preserves accepted labels and hides internal
  SHIP_RESERVE mechanics. **All published events** may show **Inventory Reserved**,
  never **Shipment Held** without an actual Hold. Box Design/Held Shipment
  supplements remain labelled **Current state**, not invented durable history.
- Publish the newest 5,000 complete durable business-event/activity groups plus
  separately labelled current-state supplements. Group by warehouse/source/ID,
  retaining all detail and outcome lines, including repeated System_Key and
  unlike UOMs. Never choose one key for a multi-entity event or sum unlike units.
  Coverage shows source families, available/omitted event and detail-line counts,
  earliest/latest included times, exclusions, policy version, schema/release,
  verified publication UTC and missing sources. A group is never split by the
  publication limit: complete means all available contributing lines, not that
  an attempted command necessarily succeeded. Sort by recorded timestamp then
  source kind/ID for deterministic ties, with the zone caveat below. No
  historical action is inferred from current state.
- Viewer pages 100 matching records after applying Search, family/source/outcome
  and accepted All/Day/Week/Month/custom 1-36500-day filters across the loaded
  projection. Preserve the remembered date preference. All means all published
  dates, with visible limits and matching/available counts. Saved sequence
  evidence can be read from its training record beyond this publication window;
  missing canonical history cannot be fetched by Viewer.
- **4be.3 paging-control refinement:** Operations Events exposes **Previous**,
  **Next** and a page/matching-record count (`btnEventsPrevious`,
  `btnEventsNext`, `lblEventPage`). A record is one complete source/ID group;
  selecting it preserves every contributing detail line. Paging and Search use
  the loaded projection only, validate the captured context and never publish
  or read authority. Search starts at the first matching page; navigation is
  disabled at the corresponding boundary. Multiple contributing values are
  identified as multiple in summary columns rather than silently presenting
  one line's quantity or combining unlike units. ListBox export continues to
  export the currently displayed headings and values. These controls implement
  the existing 100-record paging contract; all-source publication/coverage and
  the 5,000-complete-group publication bound remain independently required.
- **4be.3 filter-control refinement:** Events exposes View, Event family, Source
   and Recorded outcome selectors (`cboEventsView`, `cboEventsFamily`,
   `cboEventsSource`, `cboEventsOutcome`). View defaults to Operator actions;
   All published events includes internal reservations using their existing
   Inventory Reserved label. The other selectors default to All families,
   All sources and All outcomes. Choices derive only from the loaded,
   policy-permitted projection; source captions use Inventory, Designs,
   User activity, Box designs and Held shipments. Missing metadata is Unavailable.
   Each selected criterion must match a contributing line in the complete group;
   Unavailable matches groups with no supplied value for that criterion. Combining
   criteria uses AND, without trimming the group's detail lines. A recorded
   outcome match is an observation filter, never a sequence conclusion.
   Selector changes apply to loaded content immediately and start on page one;
   they validate captured context, preserve Search/date constraints and Stale
   status. A staged date value waits for Refresh; selectors use the last
   successfully refreshed date range. They never read or publish. Explicit
   Refresh retains an available
   selection; a disappeared choice resets to its All choice. These session-only
   selectors are visible on Events and fit the supported minimum/resized form.
   The existing remembered date control and its Refresh action stay unchanged.
   Hidden Events navigation must not consume the Inventory tab's accepted list
   area; Inventory retains its list-to-bottom-control spacing when resized.
- Display yyyy-mm-dd hh:mm:ss with verified zone/offset where known. Existing
  UTC-named fields containing local Now are not proof of UTC: label them
  **Recorded time (zone unavailable)** and explain approximate cross-source
  ordering/date filters. Use verified UTC for new activity/publication/load.
  Display Published and Loaded separately. Failed Refresh retains visibly
  **Stale** content; incompatible schemas fail with guidance. Missing coverage
  reads **Unavailable**, never empty success. D19 prohibits destructive retention.

**4be.3 persisted Events publication refinement:** Core publishes
`<WarehouseRuntimeRoot>\<WarehouseId>.invSys.Snapshot.Events.json` separately
from canonical workbooks and the existing inventory-level snapshot. The ordinary
owning snapshot/publication path creates this projection; Viewer never does.
The existing inventory snapshot contract and unknown columns remain intact.
An Events artifact has SchemaVersion 1, PackageSetVersion, BuildIdentity,
WarehouseId, generated PublicationId, verified PublishedAtUTC, PolicyVersion,
Groups, CurrentState, Coverage and ContentSha256. Its ASCII-escaped UTF-8 JSON
and trailing ContentSha256 use the same exact-byte hash convention as activity
records. Validate the complete candidate before atomically replacing the prior
projection; a failed publication leaves the prior complete artifact available.

Each durable Groups entry carries owning Source, exact SourceId, SourceKind,
RecordedAt with TimeProvenance, all permitted Lines and available Outcomes.
CurrentState is separate and cannot supply invented historical identities or
completed outcomes. Coverage identifies each expected Inventory, Designs,
activity and Shipping current-state source, its availability/exclusions and
available/included/omitted group and line counts, with included time bounds.
Unavailable owner metadata stays unavailable. The 5,000 bound applies across
durable groups after deterministic ordering; the boundary group retains every
contributing line. No raw authority payload or unknown user field is serialized.

Core's authenticated read validates warehouse/schema/integrity and current
visibility policy. Missing or incompatible Events publication reports unavailable
coverage; retained content can only be shown as Stale within the same captured
context. A supported older inventory-only envelope retains its explicit legacy
coverage limitations and never authorizes canonical Shipping reads as a fallback.
This storage refinement implements D18's existing publication/read separation;
it does not accept partial source coverage or change canonical write authority.

**4be.3 Viewer projection wire refinement:** The existing Core Events read entry
returns a primitive escaped tab-separated `EVENTS1` envelope. The header contains
status, warehouse, verified publication UTC, detail-line count, wire version,
verified load UTC, publication identity, current visibility-policy version,
coverage explanation, ordered detail-field IDs, package version and build identity.
Each line retains the eighteen legacy display/identity slots followed by named
detail values in the declared field order. Empty values remain unavailable;
current state never receives an invented durable event identity. Source metadata
and all contributing lines remain distinct from the currently visible summary.
Supported legacy Inventory-only envelopes retain their explicit coverage limits;
parsing them never invokes canonical Shipping readers. This wire refines the
approved primitive cross-package read boundary without adding a new authority or
loosening current-policy checks, complete-group publication or paging rules.

**Snapshot source-read constraint:** The existing Admin Generate Inventory
Snapshot command delegates inventory source resolution to Core's snapshot
orchestrator. That read resolves the existing canonical file in the captured
warehouse/runtime, without create, schema-ensure, repair or save. A supplied or
already-open source is borrowed unchanged; Core closes without saving only a
read-only workbook opened by that scoped read. This corrects a discovered
mutating-resolver path under D3/D18, without changing authentication, capability
provisioning, canonical writer APIs or the command's existing permission gate.

**4be.3 activity grouping and coverage wire detail:** A user-activity group uses
Source `Activity`, SourceKind `User activity`, and the exact ActivityId as
SourceId. Lines preserve every permitted original record, including each exact
RecordId and its verified timestamp. Outcomes contains the available result
records, excluding REQUESTED attempts; it never synthesizes an applied business
outcome. RecordedAt is the earliest available contributing record timestamp,
with its actual TimeProvenance; each later result retains its own timestamp.
Business groups retain their exact owner EventID and contributing lines under
the same earliest-record ordering rule. Quantity display values remain strings
with each line's own Uom; grouping never adds unlike units or loses repeated keys.

Coverage.Sources identifies Inventory, Designs, Activity, ShippingBOM and
ShippingHolds separately. Each entry names Source, Availability, Scope and a
sanitized explanation. AvailableGroups/IncludedGroups/OmittedGroups and
AvailableLines/IncludedLines/OmittedLines reconcile within that source; unknown
counts are unavailable, not zero. Current-state counts remain separate from the
5,000 durable-group limit. Shipping hold visibility is limited to the originating
station's existing local store; that source cannot imply discovery of other
stations or warehouse-wide Hold history. Comprehensive shared user activity and
all-source publication remain required. This makes existing D18 provenance and
coverage obligations testable; it does not accept missing sources as complete.

**4be.3 Designs publication read:** The existing Designs query dispatcher adds
`PUBLICATION_EVENTS` with expected WarehouseId and runtime-root strings. Core's
publisher calls this owner query through the existing query bridge. It validates
the current allowed target against both arguments, reads only the existing
canonical Designs file, and never creates, ensures, repairs or saves a source.
An open clean source is borrowed unchanged; an unsaved source is unavailable.
Only a source opened by the query is closed, without saving. Missing/ambiguous
required headers or mismatched warehouse rows make the source unavailable.

The primitive result is a versioned escaped tab-separated string. Its first
line contains `EVTSRC1`, `Designs`, Availability, WarehouseId, returned-line count,
read mode (`ReadOnly`, `Borrowed` or `None`) and a fixed reason code. The next
line names exported fields; subsequent lines contain their values. Backslash,
tab, CR and LF are escaped losslessly. Export EventID, UndoOfEventId, AppliedSeq,
EventType, OccurredAtUTC, AppliedAtUTC, WarehouseId, StationId, UserId,
DefinitionType, DefinitionId, DefinitionVersion and Note only. All contributing
rows and exact identities remain; PayloadJson, unknown columns and source paths
are excluded. Recorded dates remain zone-unverified. An unavailable result has
zero returned rows, not a claim that the source contains zero events. This is an
owner read for publication, not a new Viewer read path or business write command.

**4be.3 Shipping current-state publication detail:** CurrentState entries name
Source `ShippingBOM` or `ShippingHolds`, SourceKind `Current state`, and Lines.
They do not invent SourceId/EventID, historical outcomes or observation times.
ShippingBOM lines preserve the twenty named fields of the owning Shipping BOM
schema, including exact PackageSystemKey, ComponentSystemKey, version fields and
each component's own quantity/UOM. ShippingHolds lines preserve Ref, Item, Qty,
UOM, Location, Description, Area, Carrier, ShipmentLineId, ReserveEventId and
exact System_Key from the existing local store. The obsolete positional slot
is neither imported nor exposed. Unknown columns are excluded, never removed
from their source. Existing recorded timestamps remain zone-unverified.
Coverage scope is `Warehouse` for ShippingBOM and `Station profile` for
ShippingHolds; local holds never imply other-station or historical coverage.
Actual Box Designer/Box Maker and Shipping Add/Hold handlers must prepare the
protecting publication fixture. Full contributing lines and source preservation
are asserted through the public Admin publisher, not inferred from a helper's
empty-success result. This clarifies D18's existing current-state and owner-read
rules; it adds no write authority or new operator action.

**4be.3 Shipping state presentation refinement:** Preserve the accepted
`BOX_DESIGNED` package/alternative summary and `SHIP_HELD` held-line summary while
reading only the published Events artifact. A ShippingBOM summary uses the owning
package item, package UOM/location and alternative label, with no invented package
quantity. Its contributing lines remain associated by exact PackageSystemKey and
BomVersion within the captured warehouse and source. The existing named detail
fields BomId and BomVersion carry that package reference and owning version;
System_Key, item and quantity/UOM in each detail line remain the component's own
values. This is a current-state presentation association, never an EventID,
ActivityId, canonical identity replacement or fabricated historical group.
SourceId stays unavailable. Selecting the summary or searching one component
retains every contributing component line; unrelated blank IDs remain separate.
The eighteen compatibility display slots may therefore contain package summary
values while their named detail fields contain the selected component values.
ShippingHolds retains its owning reference, item, quantity/UOM, location and exact
inventory key, remains station-profile current state and supplies no completed
shipment outcome. This mapping implements the existing accepted-summary,
complete-detail and unavailable-identity rules without changing a canonical schema,
the display-field allowlist, publication limits or Viewer read authority.

**4be.3 publication implementation boundaries:** Core calls the fixed Operations
entry `modShippingPublicationSource.ReadForPublication` with source name,
expected WarehouseId and runtime root, using only primitive strings. This is a
declared cross-XLAM owner-read boundary under D12, never a Viewer fallback or a
dynamic workflow dispatcher. Shipping validates the matching allowed target and
returns the `EVTSRC1` envelope convention used by Designs, with the named
Shipping source and its permitted headers. Missing/dirty/unreadable/malformed
sources return unavailable with a fixed reason; only transient read-only source
handles are closed. Hold reads remain limited to the current station profile.

The Inventory snapshot's existing Boolean/path result is independent of Events
publication. Core supplies a separate Events result/notice; Admin's explicit
Generate Inventory Snapshot report includes it. Failure never claims Events
success or replaces the prior complete Events file. Bootstrap without a matching
allowed target retains inventory creation and explicitly defers Events publication
until an ordinary publication runs with that context. No target is synthesized
or changed to make an owner query succeed. The Events JSON parser may read the
complete bounded-group artifact; Activity/guide parsers retain their 1 MiB limits.

**Settings -- dedicated Event Tracking tab:**

- Admin Settings gains **General** (existing controls) and **Event Tracking**
  tabs. Event Tracking contains **Tracking**, **Event Detail**, and **Action
  Paths** sections. Operations Viewer also exposes **Settings > Event Tracking**
  for signed-in users' personal preferences, without requiring Admin installed.
  This Operations-owned surface shows effective policy read-only; only Admin's
  editor exposes warehouse policy/profile writes, gated by ADMIN_MAINT at open
  and save. Existing role capabilities still govern every action.
- Tracking lists family/control, optional collection, Viewer visibility, and
  recorded-sequence eligibility. Required canonical/audit collection is labelled
  **Required** and cannot be disabled. Optional command/result activity defaults
  on; optional navigation/selection collection defaults off. **Capture recorded
  controls** (ViewerActionPathCaptureEnabled) defaults off and enables collection
  of eligible navigational controls during explicit recording only.
  AdminViewerEventLoggingEnabled remains default True and controls only eligible
  non-inventory Admin projection visibility, never required audit/business events.
- D18-REPLAY-01 adds optional recording by authenticated warehouse user, default
  enabled. A disabled user overrides optional action/capture requests without
  changing workflow rights, visibility, history or required audit. Persist these
  flags through the same versioned D5 policy command; affected recordings end partial.
- Collection affects future activity only; disabling does not erase history.
  Visibility applies on each authorized read/Refresh, including saved-path
  rendering, so a hidden source cannot leak through a guide. Show **Hidden by
  policy**, **Not tracked**, or **Unavailable** as appropriate. Display profiles
  do not confer access. Self-observation must not recurse: explicit Viewer
  commands may be eligible, but automatic rendering/refresh internals, tracking
  writes, preview and preference reads never generate control events.
- **Preferred Action Path view** offers **How-To**, **Diagnostic**, and **Compare
  both**; both presentations ship for user comparison. Admin sets a warehouse
  default, initially How-To. A signed-in user can choose **Use warehouse default**
  or save a local override scoped by Windows user, invSys user and WarehouseId,
  restored after Excel restart. Invalid preference falls back to the effective
  warehouse default. It never writes Config or changes what Admin permits
  tracking. Show unavailable diagnostic evidence when capture is off.
- **Save Tracking Policy**, **Save Detail Profile**, **Save My Preference**,
  **Reload**, and **Reset to Default** have explicit separate scopes. Reset
  stages defaults; Close discards unsaved edits. Preview uses synthetic values.
  Headless D5 Core commands persist append-only warehouse policy/profile
  versions with expected version and captured target, validating the whole
  request before one save. Reject stale versions, unknown fields/controls,
  invalid flags/order, missing required Config, capability/context mismatch,
  locked/read-only or unrelated dirty Config. Preserve unknown columns.
- Existing runtime workbook setup must preserve saved policy/profile versions
  and additional sheets, including user content, when completing managed schema.
  A missing optional header does not authorize sheet deletion or a return to
  built-in recording defaults. Initial sheet normalization belongs only to new
  workbook creation. This applies the existing preservation/history contract;
  ordinary reads remain non-mutating under D5.
- Policy metadata is PolicyVersion, SchemaVersion, CatalogVersion, CreatedAtUTC,
  CreatedByUserId, DefaultView, capture flag, per-user optional recording flags,
  and per-control collection/visibility/sequence flags. Legacy Admin projection
  and capture settings are
  compatibility views of that same policy; reject conflicting writes and update
  them atomically, never maintain independent contradictory policies. Track a
  policy save by version/outcome only, without storing configuration values.
- Check effective policy/context at action boundaries. A mid-sequence collection
  change ends recording as partial before new policy applies. Missing optional
  policy uses labelled defaults; malformed/unreadable policy disables optional
  collection with a visible error, never repairs Config or suppresses required
  audit. D5's fail-closed business-write requirements remain binding.

**4be.2 Operations Settings surface refinement:** Viewer has a Settings button
that opens an Operations-owned modeless Event Tracking settings form. It shows
the current warehouse tracking policy and its control flags read-only, required
canonical/audit collection, the four personal choices, effective view/evidence
status, and personal Save/Reset/Reload. It exposes no warehouse policy or detail
profile writer. Core's signed-in serialized policy projection shares the same
validated policy reader as the Admin editor; it adds no write permission.
The personal read boundary may additionally return serialized policy, policy
version and saved catalog version from that same validated read, so policy flags
and the effective personal view cannot come from separate refreshes.

The Settings instance captures the Viewer session/warehouse context. Repeated
opens in that context reuse the instance and retain staging. A different or
expired context cannot silently retarget it; closing/reopening establishes the
new context. Closing Settings discards its staging; closing Viewer closes its
Settings instance. Opening/using Settings preserves Viewer tab, search, selection
and projection data. These discovered controls implement D18's existing role
surface and captured-context requirements; they do not add business authority.

**4be.2 Admin Close lifecycle clarification:** The existing Close-discard rule
applies to the default Settings instance opened by `modAdmin.Open_Settings`.
Close releases that form and its staged editors; the next actual launcher call
constructs the current saved state and captures the current context. Hiding the
default instance and retaining unsaved choices is not Close-discard. Tests must
exercise repeated real launcher calls and the real Close handler, not substitute
disposal of a test-owned private instance. This enforces the existing D18 rule
without changing Admin authorization, save ownership or modal presentation.

**4be.2 personal preference storage refinement:** The local preference uses the
existing current-Windows-user settings mechanism (`SaveSetting`/`GetSetting`,
HKCU), under invSys / ActionPathPreferencesV1. Its value key encodes the exact
invSys user and WarehouseId separately, without delimiter collisions. The only
stored value is one of the four fixed choices above. A missing or invalid value
selects Use warehouse default; reads never repair it. Core validates the
captured signed-in context at each personal read/save and verifies a save by
reading back the exact choice. No ADMIN_MAINT capability is added to the personal
boundary; Admin's existing form gate remains, and Operations must expose its own
signed-in surface without an Admin dependency. Invalid/unreadable warehouse
policy is shown as unavailable effective policy/evidence, never an invented
effective default or permission. It does not prevent saving a valid local choice.
Preference reads, rendering and synthetic previews create no activity. These
storage and failure-display details implement the approved local preference
scope under semantic inheritance; full restart/role/UI acceptance remains required.

**4be.1 implementation clarification:** Persisted policy metadata uses
`tblEventTrackingPolicies` and per-control rows use `tblEventTrackingControls`
in authoritative Config. Both absent, with no user-policy table, means built-in
PolicyVersion 0; saved versions are positive integers. V1 needs only this pair;
v2 also requires the user table/count defined above. A partial set, duplicate version/control,
unknown catalog entry or malformed latest version is an error, never fallback
to an older permissive policy. Header lookup is normalized and unknown columns
are preserved. Activity SchemaVersion/CatalogVersion begin at 1; RecordId and
ActivityId are generated GUIDs. Activity JSON is UTF-8 without a BOM, with
non-ASCII characters escaped losslessly; ContentSha256 is the final property
and hashes the complete JSON object before that property is appended. These
wire/table choices refine the approved contract without adding authority.
Schema, catalog, policy and ordinal fields are JSON integers, not coercible
strings. Verified activity/policy UTC uses a valid calendar/time value in
`yyyy-mm-ddTHH:mm:ss.fffZ` format. An activity outside a recording has ordinal
0; a recorded action has an ordinal from 1 through 256. The originating form
rejects a stale session before its command, independently of optional tracking
availability; re-authenticating the same user does not revive that form binding.

**4be.1 Receiving/source-reference clarification:** Each SourceEventRefs entry
has exactly string fields WarehouseId, SourceKind, EventId and SubmissionState.
WarehouseId must match the activity; SourceKind is the registered owning source
(initially Inventory for Receiving). EventId preserves the exact owner-generated
identity passed to the submission boundary. Submitted means that boundary
confirmed acceptance; Unknown retains a possibly submitted identity after an
uncertain failure. Neither state proves Domain application. Reject duplicate
references, unknown fields/source/state, cross-warehouse references and invalid
identity text; never rewrite an identity or silently drop individual references.
Identity text is bounded to 128 ASCII letters, digits, hyphens or underscores;
unsupported source identity makes optional evidence unavailable, not a business
failure. The existing 1 MiB bound applies to the whole record without truncation.
Attempts and known pre-submission denials/rejections have empty references.
Receiving command confirmation may report CONFIRMED with Unknown Domain effect;
a submitted command whose processing/refresh did not finish reports PENDING with
Unknown effect. Both retain every related source reference, and only later
owning published evidence can satisfy an all-events-applied conclusion.

Catalog version 2 adds the Receiving confirmation control while retaining the
version-1 definitions. Reads validate against the record/policy's own supported
catalog version, preserving original captions and outcomes. A valid version-1
policy continues governing its two registered controls; a newly introduced
control absent from that saved version has unavailable optional tracking until
an explicit whole-policy update includes it. Do not reinterpret that valid older
policy as a permissive policy for newly introduced controls, repair it on read,
or fall back from malformed latest policy. This refines D18's versioned coverage
and older-release rules without changing configuration or business authority.

**4be.1 Receiving staging/disposition clarification:** Catalog version 3 adds
RECEIVING_ADD_SELECTED (RECEIVING_STAGING), DISPOSITION_ADD_SELECTED and
DISPOSITION_CONFIRM (RECEIVING_DISPOSITION), preserving versions 1 and 2.
The older-policy rule above applies to every newly registered control. The
actual Add handler records REQUESTED before validation; STAGED/Info/Changed
means its owning service confirmed a change to workbook-local staging only.
It neither submits an event nor proves an inventory effect. Its source references
remain empty, including preallocated staging EventIds that have not been submitted.
Local form validation reports REJECTED/Warning/Unchanged before service entry;
an unsuccessful service call or exception reports FAILED/Error/Unknown unless
the owner provides a more specific supported result. Do not classify raw error
text, assume rollback, or invent a capability denial from a generic failure.
Add uses fixed prefixes RECEIVE_ADD_ and DISPOSITION_ADD_; its message and next
step explicitly identify local staging. Direct staging service calls do not
produce user-control activity. Captured-session rejection precedes staging
independently of optional tracking; optional append failure preserves the
authorized staging action and displays Tracking unavailable.

Confirm Dispositions uses DISPOSITION_CONFIRM_ and the same owner-reported
REQUESTED/CONFIRMED/PENDING/DENIED/REJECTED/FAILED semantics and exact Inventory
source references as Receiving confirmation. Its captions/messages name inventory
dispositions. RETURN and DUMP retain their existing exact-entity depletion
authority; tracking neither reallocates quantities nor initiates retry. These
are discovered controls and outcome refinements under approved D18, not a new
business contract or a weakening of D5/D12/D13.

**4be.1 Receiving Refresh/Clear clarification:** Under the approved coverage,
owner-outcome and captured-context rules, catalog 4 adds RECEIVING_REFRESH
(RECEIVING_WORKFLOW) and RECEIVING_CLEAR (RECEIVING_STAGING). Their fixed captions
are Refresh and Clear on the shared Receiving/Returns surface. Catalogs 1-3
retain their definitions; an older policy cannot implicitly enable either new
control. This introduces no new business permission or authority boundary.

Both actual button handlers record REQUESTED/Info/Unknown only after validating
their captured session, warehouse and still-open role workbook. Stale context
rejects before the local owner call, independently of optional tracking. Direct
service calls and internal/programmatic refreshes are not user-control activity.

RECEIVE_REFRESH_REFRESHED/Info/Changed means the existing read-model owner
confirmed a workbook-local projection refresh from a non-stale source.
RECEIVE_REFRESH_STALE/Warning/Changed means that owner retained cached inventory
or loaded a stale fallback and updated local freshness metadata. Changed refers
only to local projection/metadata work, not fresh inventory or Domain effect.
The existing Boolean refresh result remains compatible: True may include STALE.
The owner additionally returns the primitive string REFRESHED, STALE or FAILED
through the declared Core/Operations refresh bridge; callers must not infer
freshness from Boolean success or parse human-readable reports. The actual form
preserves the owner's cached/stale explanation instead of replacing it with a
fresh-success message. Unknown/missing outcome evidence cannot assert REFRESHED.
This clarification inherits the approved owner-fact and freshness rules; it
changes neither snapshot selection nor business-write authority.
RECEIVE_CLEAR_CLEARED/Info/Changed means the
owner cleared nonempty local staging/aggregation; RECEIVE_CLEAR_EMPTY/Info/
Unchanged means it was already empty. All references remain empty: these actions
neither submit business events nor establish Domain application. Fixed messages
state the local scope. Required headers and unknown user columns remain governed
by D14; explicit Clear removes staged rows, not the table's column schema.

Each control uses its RECEIVE_REFRESH_ or RECEIVE_CLEAR_ prefix for REQUESTED
and FAILED. FAILED/Error/Unknown retains uncertainty after an unsuccessful owner
call or exception. In particular, failure clearing a second table must not imply
rollback of an earlier deletion. A false refresh result must retain the owner's
visible cause rather than report completed refresh. Optional observation failure
shows Tracking unavailable while preserving the existing authorized local action;
it cannot retry the owner, redirect to ActiveWorkbook, or conceal its failure.
These discovered controls and precise outcomes refine D18 without weakening
D5, D12 or D13.

**4be.1 Receiving Open/Close clarification:** Catalog 5 reserves RECEIVING_OPEN
and RECEIVING_CLOSE, owned by RECEIVING_WORKFLOW, with fixed captions Receiving
and Close on Operations > Receiving and existing RECEIVE_POST eligibility.
Catalogs 1-4 retain their definitions; older policies cannot implicitly enable
these new controls. This is a discovered-control refinement of the approved
coverage and captured-context rules, not a new permission or business owner.

The actual Receiving Ribbon dispatch records one REQUESTED/Info/Unknown and an
owner-confirmed OPENED or REUSED outcome (RECEIVE_OPEN_ prefix). Both outcomes
are Info/Unknown: opening can provision or initialize a local workbook, and
form visibility alone proves neither a persisted data effect nor Domain success.
FAILED/Error/Unknown preserves the launcher's visible cause and uncertainty.
The existing launcher alone resolves/provisions the workbook and establishes
the form binding. Reuse requires the same still-open workbook and captured
invSys session/warehouse; a new explicit launch replaces an invalid form without
attributing the old form's internal unload as a user Close. Initialization,
direct compatibility macro calls and backend refreshes are not extra clicks.

The Close button and explicit window close each record one correlated REQUESTED
and CLOSED pair (RECEIVE_CLOSE_ prefix), with CLOSED/Info/Unchanged describing
only dismissal of the UI, never posting or clearing staged work. Termination,
internal replacement, workbook shutdown and programmatic Unload add no Close
activity. A stale session or missing captured workbook still permits dismissal
but cannot attribute that dismissal to another context. All Open/Close source
references are empty. Optional tracking failure remains visible through the
existing operator notification surface and cannot block closing, retry opening,
redirect a workbook, or replace the underlying failure. Disabled Ribbon actions
remain subject to their existing capability guard; comprehensive denial coverage
must be separately proved before claiming the whole launcher surface complete.

CLOSED requires committed UI dismissal: cancelling native close while leaving
the form open cannot satisfy that outcome, even if a nested Unload call returns.
The native handler may synchronously hide the form, finish that dismissal's
observation, and allow native window teardown. It must invalidate launcher reuse;
it cannot retain a hidden reusable form or defer the record/notice until another
launch. Termination and reference release are internal lifetime operations, not
new user actions or the completion clock. This clarifies the existing owner-fact
rule; it introduces no new close command or authority boundary.

**4be.1 Receiving launcher-denial clarification:** The existing RECEIVING_OPEN
control also accounts for an authenticated dispatch rejected by the existing
RECEIVE_POST guard before workbook resolution/provisioning or form opening.
Record REQUESTED/Info/Unknown at the action boundary, then
RECEIVE_OPEN_DENIED (DENIED/Blocked/Unchanged) from that guard's actual rejection,
with empty source references, the fixed explanation "Receiving form launch was
not authorized." and advisory "Review Receiving permissions before reopening."
Unchanged describes the rejected launch, not suppression of existing security
handling. Repeated dispatches remain separate ActivityIds. Catalog 6 gains this
outcome for its existing control; no prior outcome or control definition changes.

The typed Receiving action entry may perform the existing Core cached capability
check so an outer generated guard does not discard the attempt before it is
observed. It must execute that guard exactly once before any launch owner work;
the Ribbon's capability mapping and getEnabled behavior remain unchanged. This
clarifies D18 observation placement without weakening D12 capability gating or
moving authorization ownership out of Core. Polling/getEnabled and direct guard
calls never create user activity. Pre-sign-in dispatch remains excluded from
warehouse activity. Capture the session/warehouse before the guard: a change
during notification cannot attribute completion to a new context. Incomplete
tracking remains visible and cannot authorize, retry or perform the denied
launch. The ordinary direct compatibility call retains its existing non-click
semantics. This is semantic inheritance of approved D18, not a new permission.

**4be.1 Receiving worksheet confirmation clarification:** Catalog 7 registers
RECEIVING_WORKSHEET_CONFIRM, a Command owned by RECEIVING_WORKFLOW, caption
Confirm Writes, surface Operations > Receiving > Received Tally, and existing
RECEIVE_POST eligibility. Its EventCode prefix is RECEIVE_WORKSHEET_CONFIRM_.
Catalogs 1-6 retain their definitions; older saved policies cannot implicitly
enable this newly registered control. This accounts for the native worksheet
button proven reachable in the 115-check packaged discovery. It does not add a
business command, permission, mandatory form-opening step or authority store.

The existing `modTS_Received.ConfirmWrites` boundary distinguishes a native
`btnConfirmWrites` caller on ReceivedTally from a programmatic macro call. A
native action captures its actual worksheet/workbook and the current trusted
warehouse/session at entry, verifies that same eligible Receiving workbook,
and retains those references through the owning command and observation.
Recheck the captured session before owner entry, including after optional
tracking work; a changed context cannot submit or attribute to a new target.
Never resolve a different eligible workbook or revisit ActiveWorkbook after
capture. This action binding neither revives a stale form/recording nor changes
their existing lifetime rules. Direct compatibility/service calls retain their
existing non-click semantics and do not emit worksheet user-control activity.

Use the existing Receiving owner's REQUESTED, CONFIRMED, PENDING, DENIED,
REJECTED and FAILED facts, severities and data effects. In particular REJECTED
remains Warning/Unknown: validation may follow local staging normalization and
does not establish an untouched workbook or rollback. DENIED is Blocked/Unchanged
from the existing pre-write capability guard. Confirmation and pending submission
remain Unknown Domain effect; all exact owner-returned Inventory event references
are retained under the existing Submitted/Unknown rules. Attempts and pre-submit
denials/rejections have empty references. Fixed explanations and advisory next
steps identify the worksheet workflow; they contain no entered values or handler
names. Optional tracking failure remains visible through Receiving's existing
notification surface without preventing, repeating or rolling back the authorized
command, and without replacing its failure. Whole-policy/version, immutable
identity and unknown-column rules remain binding. These details inherit D18's
approved coverage, owner-fact and captured-action rules; they do not weaken D5,
D12 or D13 or alter the posting service's business contract.

**4be.1 Shipping mutation-context clarification:** The existing shared captured-
context rule applies before Shipping Add, Update Row, Remove, Send Hold, Return,
To Shipments and Shipments Sent enter their owning workflow. Capture the trusted
session/warehouse once for a new form; setting its workbook, refreshing or
relaunching must not renew that old form's session. A signed-out, reauthenticated,
changed-target or closed-workbook form cannot mutate staging, submit, or attribute
activity to a new context. This check is independent of optional collection.
Recheck after any intervening UI yield and before owner entry. Keep existing Core
capability checks and their authority; observation does not confer a permission.

A REQUESTED observation durably recorded in the valid captured context before a
later interruption remains valid. It must not be deleted or reattributed when the
session is lost, and no later outcome may be recorded under an invalid/new context.
Tests must distinguish evidence already present before interruption from activity
created after it; counting all records added during the entire handler as forbidden
would contradict D18's required pre-validation/pre-authorization attempt.

Use the fixed context notice **Session or warehouse changed. Reopen Shipping
before continuing.** A lost workbook instead identifies the unavailable captured
Shipping workbook. Mark the old form unusable for commands and cancel its automatic
synchronization. An explicit authorized launcher invocation replaces a stale form
with a newly captured form bound to the same eligible workbook, preserving active
and held staging, exact keys and unknown columns. It does not silently rebind or
revive the old instance. Repeated launch within the same valid context retains
the accepted form/workbook reuse; ordinary Close behavior remains unchanged.

The registered automatic-sync callback enforces the same captured-context check
before synchronization or overlay maintenance, even if no user command has yet
rejected the stale form. Rejection shows the same context notice and exits without
scheduling another callback. Healthy pending synchronization retains its existing
owner and scheduling behavior. This internal callback is not a user-control event.

**Shipping mutation permission constraint:** D18's existing role-capability rule
also applies to local staging mutations, including Send Hold and Return, which
may emit no event. Before the seven mutation handlers above enter an owning
mutation boundary, verify the current SHIP_POST permission through the existing
Core role-access check, independently of optional activity collection. A valid
captured session or a previously enabled launcher is not a fresh permission result.
Recheck permission after intervening UI yields and between separately entered
multi-row mutations, retaining the captured session/workbook check around that
authorization work. A denied or unavailable check stops the new mutation and
cancels pending automatic synchronization through the form's existing rejection
path. Show **Shipping permission could not be verified. Review Shipping access
before continuing.** This wording does not diagnose a missing permission from
an unavailable Auth/Config read or claim rollback of earlier completed work.
The fixed context/access message remains intact. D18's separately required fixed
**Tracking unavailable** notice may follow it when optional evidence also fails;
the tracking notice never replaces or changes the primary access/context message.

Core retains permission and required security-decision ownership; existing service
and event-writer checks remain. Automatic synchronization retains its existing
context/owner checks and is not reclassified as a user mutation or observation.
Ordinary Close and explicit launcher reuse/recovery remain unchanged. This
constraint inherits the approved D18 capability/owner-fact rules: it introduces
no new permission, actor, activity outcome, catalog version or authority store.

These are implementation constraints inherited from approved D18's context,
owner-fact and workbook-preservation rules, not new ControlIds, outcomes, catalog
versions, permissions or authority stores. Shipping activity/source-reference
definitions and remaining control coverage require their own protecting evidence.

**4be.1 Admin UOM command observation refinement (observation regressions verified; diagnostic-completion acceptance pending):**
Under D18's comprehensive Admin coverage, actual-entry and owner-fact rules,
catalog 10 adds the three existing General > Recipe UOM Catalog commands below.
All use OwnerId CORE_CONFIGURATION, SourceRole Admin, Class Command, existing
ADMIN_MAINT eligibility, Surface **Admin > Settings > Recipe UOM Catalog**, and
EventCode prefix ControlId followed by an underscore. Catalogs 1-9 retain their
original definitions; an older saved policy does not implicitly enable these
new controls. Registration does not claim packaged implementation or acceptance.

| ControlId | Fixed caption | Existing frmAdminSettings handler |
|---|---|---|
| ADMIN_UOM_ADD | Add | mBtnUomAdd_Click |
| ADMIN_UOM_REMOVE | Remove | mBtnUomRemove_Click |
| ADMIN_UOM_RESET | Reset | mBtnUomReset_Click |

Each actual handler validates its captured session/warehouse/station before
observation or command dispatch. Valid entry observes REQUESTED/Info/Unknown
before validation, authorization or Reset confirmation. Existing Remove
no-selection validation and existing capability requirements remain. Reset keeps
its existing Yes/No question, revalidates captured context after confirmation,
and never invokes the owner when cancelled or stale. Programmatic list loading,
rendering, UOM service calls and catalog reads create no control observations.

COMPLETED/Info/Changed requires Core's confirmed saved change.
UNCHANGED/Info/Unchanged requires the owning UOM/configuration boundary to confirm
no change, including an already-present Add; Boolean success alone cannot select
COMPLETED. REJECTED/Warning/Unchanged means confirmed pre-write validation failure;
DENIED/Blocked/Unchanged means authorization was not established before mutation.
Only Reset supports CANCELLED/Notice/Unchanged for the actual No response.
FAILED/Error/Unknown preserves uncertainty after an exception or unverified save;
it never claims rollback. These actions have empty SourceEventRefs: configuration
changes are not Inventory event submissions. Fixed explanations contain no UOM
value, selector content, credential, path or backend procedure name.

Admin retains UI/confirmation and observation ownership. Core modUomSettings
propagates explicit sanitized facts from the existing modConfigCommands writer;
Core/Domain remain headless and the existing public service argument order stays
compatible. Optional tracking failure preserves the authorized command and its
normal result, adds Tracking unavailable, and never retries the command. This
is semantic inheritance of D5/D18, not a new capability, authority store or UOM
business rule. UOM selection, text entry exclusions and other Admin controls
remain separately accounted for; these three commands are not comprehensive
Admin acceptance.

**4be.2 Event Detail editor heading alignment (visual acceptance clarification):**
The existing Admin Event Tracking > Event Detail field list retains its hidden
field identity and visible Field, Show, Order and Required columns. Each visible
heading must align with the corresponding list-column start within three points,
fit its column, and remain above the list without overlap at the default form
size, enlarged size and restored size. Measure the actual font and current list
column widths; space-padded caption text is not evidence of alignment. Keep field
order, required-field protection, selection, preview, profile save/reload and
tracking observations unchanged. This applies D13's existing visual-only
acceptance rule and D18's Settings surface; it introduces no control action,
configuration schema, authority or permission change. Define and run the packaged
geometry criterion on the current candidate before correcting the layout, then
verify the same criterion and visible screenshots on the corrected candidate.

**Admin Settings entry/navigation refinement (catalog33; scoped implementation, acceptance pending):**
Under approved D18 comprehensive recording and semantic inheritance, add these
discovered controls without changing their existing UI, permissions or owners of
settings data. Preserve catalogs1-32. All six have owner ADMIN_SETTINGS_UI, role
Admin, class Navigation and capability ADMIN_MAINT (existing form eligibility).
Follow navigation-off defaults, explicit per-control/per-user policy and active
capture eligibility; older policies do not implicitly enable the new controls.

| ControlId | Existing operator entry | Caption / surface |
|---|---|---|
| ADMIN_SETTINGS_OPEN | Packaged Settings launcher `modAdmin.Open_Settings` | Settings / Admin |
| ADMIN_SETTINGS_PAGE_GENERAL | `frmAdminSettings.mpSettings`, General tab | General / Admin > Settings |
| ADMIN_SETTINGS_PAGE_EVENT_TRACKING | `frmAdminSettings.mpSettings`, Event Tracking tab | Event Tracking / Admin > Settings |
| ADMIN_SETTINGS_PAGE_TRACKING | `mpEventTracking`, Tracking tab | Tracking / Admin > Settings > Event Tracking |
| ADMIN_SETTINGS_PAGE_EVENT_DETAIL | `mpEventTracking`, Event Detail tab | Event Detail / Admin > Settings > Event Tracking |
| ADMIN_SETTINGS_PAGE_ACTION_PATHS | `mpEventTracking`, Action Paths tab | Action Paths / Admin > Settings > Event Tracking |

Open records REQUESTED/Info/Unknown at deliberate public entry, then OPENED/Info/
Unchanged only after that invocation visibly presents Settings in its captured
context. Fixed wording: "Settings form opened. No settings save or Domain application is asserted."
The existing eligibility/configuration refusal permits DENIED/Blocked/Unchanged or
REJECTED/Warning/Unchanged as applicable; a caught opening failure permits FAILED/
Error/Unknown. No hidden form, constructor, smoke test, focus regain or internal
reopen creates an Open observation. Preserve the real modal launcher/default-instance
Close/reopen behavior and operator surface preparation. Unchanged describes saved
settings/Domain authority, not a claim that operator workbook setup did nothing.

A deliberate mouse/keyboard change to a different tab records REQUESTED/Info/Unknown
and SELECTED/Info/Unchanged after its destination is displayed. Fixed wording:
"Settings page selected. No settings save or Domain application is asserted."
Initialization, programmatic assignment, layout/refresh, focus movement, same-tab
clicks and nested display work are excluded. Returning to Event Tracking records
only that outer tab; its retained inner page is not a second user action.
A failed selection observation permits FAILED/Error/Unknown, never assumed success.

Use exact captured warehouse/session and current policy; never attribute an old form
to a replacement context. Navigation remains local display work, including after
permission/context loss; it grants no save/read authority and must not silently
reload another warehouse. Optional logging failure cannot block or retry opening
or navigation; retain a visible fixed tracking notice. EventCode is ControlId plus
underscore/outcome, references are empty, and observations contain no entered values,
paths, credentials or raw errors. Only OPENED for Open and SELECTED for these five
tabs establish local CommandCompleted; SourceEventsApplied cannot conclude.

Require packaged launcher and native mouse/keyboard RED/GREEN, constructor/programmatic
exclusion, repeated activation, captured-context/permission/policy/storage cases,
preserved authority/custom columns/older evidence, exact publication and independent
guide conclusions before accepting this family. This refines approved D18; it does
not introduce replay adapters or weaken D5/D8/D12/D14.

Scoped verification,2026-10-12: unpromoted `validation-admin-entry-02` passes
public-launcher RED17/7 -> GREEN24 and native five-tab RED33/10 -> GREEN43.
Both mouse and keyboard destinations, constructor/programmatic/same-tab exclusions,
captured successful context and preservation pass. Five cold/instrumented compiles,
static ratchets and normal delayed closure pass; three default-size captures are
reviewed. Public-launcher negative cases, active capture, publication, independent guides, broader layout
and human acceptance remain open. Exact receipts: code
`plan022_slice4be_admin_entry_results.md`. This is scoped evidence, not family closure.

Boundary verification follow-up,2026-10-12: the complete native tab gate passes177,
retaining43 prior checks. Policies, context/permission loss, repeated activation,
older policy and storage notice pass with preserved authority, five compiles and
clean delayed closure. Same-helper facts verify60 exact cursor moves/restorations
and desktop matches. Public launcher24 also retains prior order. Earlier fixture
and cursor prerequisites remain separate failed attempts; the intermittent cursor
cause is unresolved. No runtime/contract change or package promotion; exact receipts
and four reviewed captures are in the same results record. Broader gates remain open.

Extended launcher verification passes76 with all24 prior checks: default/disabled/
user/control recording policies, older-policy/storage notices and same-session
permission denial. Presentation, exact OPENED/DENIED conclusions, saved authority,
five compiles and clean delayed closure pass through the real public callback.
The subsequent launcher gate passes98, retaining all76 checks: signed-out entry,
configuration-read refusal and caught form-initialization failure exercise the real
public callback and owner notices without presenting Settings. The latter two use
one-shot faults in unsaved disposable collaborators, not a claimed disk outage.
Exact REJECTED/FAILED pairs cannot conclude; signed-out entry produces no optional
activity. Five compiles, authority/history preservation and clean delayed closure
pass; no runtime or contract change.

Continuous modal recording verification subsequently passes125 on the same candidate:
actual Viewer recording captures public Open, five native tab selections and Close
without reopening Settings. Independent source/observed runs and a sign-out-interrupted
run publish exactly. Packaged author/evaluator controls bind the saved guide and fresh
observed journal: seven matched actions conclude local commands; one matched/six missing
remain Incomplete. Five compiles, all43 shared checks, six reviewed captures across
the three views, preservation and clean delayed closure pass. Native receipts verify
13 exact clicks/restorations and desktop matches. Broader coverage/layout/human gates
remain open; this is existing-contract evidence, not runtime or replay expansion.

**Admin Settings Close observation refinement (catalog32; acceptance pending):**
Under approved D18 comprehensive recording and semantic inheritance, register
`ADMIN_SETTINGS_CLOSE` for `frmAdminSettings.mBtnClose_Click` and explicit native
window close. Preserve catalogs1-31. Owner is ADMIN_SETTINGS_UI, role Admin,
class Command, caption Close, surface `Admin > Settings`, capability ADMIN_MAINT.
This describes existing form eligibility; permission loss must never prevent
dismissal. Older policies do not implicitly enable the new control.

For one deliberate dismissal, record REQUESTED/Info/Unknown and then
CLOSED/Info/Unchanged only after dismissal is committed. Fixed CLOSED wording is
"Settings form dismissed; unsaved form edits discarded. No settings save or Domain application is asserted."
Unchanged refers to saved settings/authority, not discarded unsaved form controls.
A dismissal exception permits FAILED/Error/Unknown, never assumed CLOSED.
EventCode is ControlId plus underscore and outcome; references remain empty.
Only CLOSED supplies a local CommandCompleted fact; SourceEventsApplied cannot
conclude. No values, keys, paths, credentials or raw errors belong in observations.

Retain the form's captured warehouse/session and current policy. Stale, switched
or signed-out context still permits Close, without recording under a replacement
context. Optional tracking failure cannot block dismissal or retry it; show its
fixed notice even after the form disappears. Internal Unload, cleanup, termination
and Excel shutdown create no user Close event. Native QueryClose may hide the
form, finish the dismissal observation and allow ordinary teardown, as in the
existing Production Close contract; no hidden reusable instance, deferred event,
new save, confirmation or authority write is introduced. Retain public-launcher
reopening and unsaved-edit discard. Settings Open and deliberate pages remain
separate coverage. Require actual-handler/native-window RED/GREEN, internal-unload
exclusion, captured-context/permission/policy/storage cases, preserved authority,
immutable records and independent guide conclusion before accepting this control.

Scoped verification,2026-10-12: independent Close guide proof passes123 on unchanged
`validation-run-scale-stop-01`, following Close RED34/19 -> GREEN53 and extended70.
Distinct successful/interrupted recordings retain exact provenance and dismissal-only
conclusions in all three views. Six captures are reviewed; human and broader acceptance
remain pending. See code `plan022_slice4be_admin_close_results.md`; this adds evidence,
not a new contract. Settings Open/pages remain separate coverage.

**General Settings observation refinement (catalog31):** Register the nine
existing General controls below under D18's comprehensive recording rule. This
clarifies observation and existing captured-context/access requirements; it does
not move storage, grant permissions or authorize replay. Catalogs1-30 retain
their definitions. Launcher, Close and page navigation remain separate coverage.

| ControlId | Existing control / handler | Class / owner |
| --- | --- | --- |
| ADMIN_SETTINGS_RELOAD | btnReloadConfig / mBtnReloadConfig_Click | Command / CORE_CONFIGURATION |
| ADMIN_SETTINGS_SELECT_CONFIG | lstConfig / mLstConfig_Click | Navigation / ADMIN_SETTINGS_UI |
| ADMIN_CARRIER_ADD | btnAdd / mBtnAdd_Click | Command / CORE_LOCAL_SETTINGS |
| ADMIN_CARRIER_REMOVE | btnRemove / mBtnRemove_Click | Command / CORE_LOCAL_SETTINGS |
| ADMIN_CARRIER_RESET | btnReset / mBtnReset_Click | Command / CORE_LOCAL_SETTINGS |
| ADMIN_CARRIER_SELECT | lstCarriers / mLstCarriers_Click | Navigation / ADMIN_SETTINGS_UI |
| ADMIN_UOM_SELECT | lstUoms / mLstUoms_Click | Navigation / ADMIN_SETTINGS_UI |
| ADMIN_CONNECTION_SELECT | chkManualServerCredentials / deliberate choice | Navigation / ADMIN_SETTINGS_UI |
| ADMIN_CONNECTION_SAVE | btnSaveConnectionPolicy / mBtnSaveConnectionPolicy_Click | Command / CORE_LOCAL_SETTINGS |

Role is Admin; surfaces are `Admin > Settings > General`, with Shipping Carriers,
Recipe UOM Catalog or Server Connection appended for their controls. Captions
are fixed existing labels; uncaptioned lists use Selected config key, Carrier
and UOM. Use fixed Connection option for the checkbox. Command eligibility is
ADMIN_MAINT; navigation retains Admin form access without granting a write.
Current action/user policy, navigation defaults and explicit recording rules apply.

Validate the form's captured context before staging, reading or writing. Begin
eligible REQUESTED before input validation and the owning permission recheck;
stale context cannot revive or retarget an editor. Automatic list population,
post-save reload, initialization and direct services do not create clicks.
One deliberate selection invokes one observation boundary; absent selections
produce no invented selected item. Entered/selected values, carrier names,
config keys, paths, credential information and checkbox values stay out of logs.

The carrier list and connection option retain their existing per-Windows-user
storage; Changed means only that local setting. UOM/config storage remains
unchanged. Owners return explicit primitive outcomes, not inferred Boolean or
message classifications: COMPLETED/Changed for a verified changed local save,
UNCHANGED/Unchanged for an already-matching carrier/connection result,
REJECTED/Unchanged for invalid input or missing selection, DENIED/Unchanged for
lost write capability, CANCELLED/Unchanged for Reset No, and FAILED/Unknown for
an uncertain write. Reset retains its ordinary confirmation and rechecks context
and permission after it. No retry, rollback or new persistent fallback is added.
Reload returns REFRESHED/Unchanged only after a successful captured config read;
list selection returns SELECTED/Unchanged; connection choice returns
STAGED/Unchanged and is not saved until Save Connection Option. Failed read or
staging uses FAILED/Unchanged. Owner status and optional tracking notices remain
separate. SourceEventRefs are empty; no Domain application is asserted.

EventCode is ControlId plus underscore and outcome. Positive CommandCompleted
facts are exact control/owner mappings: local save commands accept COMPLETED or
UNCHANGED, Reload accepts REFRESHED, the three lists accept SELECTED, and the
connection choice accepts STAGED. None proves inventory mutation or substitutes
for another Save. Required D13 evidence includes actual handlers, native Reset
Yes/No, duplicate/no-selection cases, policy/storage faults, stale context,
permission loss, immutable prior evidence and independent recorded conclusions.

**4be.1 Settings editor observation refinement (isolated observation checkpoint; completion pending):**
The diagnostic candidate passes 780/780 after 27 expected failures, retaining
all 450 observation checks. That run has an unresolved shutdown limitation.
Separate Settings (202/202), owner (460/460) and UOM (228/228) regressions retain
their prior GREENs, accepted images and immediate unassisted final closure.
The full-chain retry passes 32/32, live-role 48/48 and Create Warehouse 15/15,
but its strict audit fails on Excel shutdown error events. After the preserved
capture failures, the broader Boxing/Shipping run retains 1,707 prior passes and
seven pending D8-A failures, with 22 reviewed captures. The DPI geometry correction
passes 4/4 and its packaged captures are now reviewed, but test-host teardown
requires cleanup and clean shutdown remains unaccepted. The later comparison
attempt stops at 177 PASS / 8 FAIL with 237 prior checks unreached; the actual
policy-change interruption assertion passes, but comparison acceptance remains
open. Its two byte-preservation failures, five foreground-capture failures and
COM form-state failure require focused diagnosis. A subsequent compiled reader
gate passes 124/124 while retaining 116 prior checks: its corrected fixture
accounts for exact observations from deliberate policy saves and preserves all
read-only file hashes. The next comparison attempt reaches 333 passes and one
harness exception, leaving 96 prior checks unreached. All 15 diagnostic-library
captures and Pending/Partial paired views pass, with 23 reviewed images and
delayed unassisted closure. A new 0x800AC472 Applied pair-label read prevents
remaining comparison acceptance. Runtime/packages remain unchanged; comprehensive
coverage and clean release
acceptance remain pending. Plan 022 and its referenced test record preserve the
exact results, failed attempts and limitations; the following contract remains
normative and unchanged by this checkpoint.
The passive full-chain control also retains 32/48/15 chain/live-role/Create
Warehouse passes, but the original restart Excel process still crashes after
Quit without external COM reattachment or another Quit. Restored settings/reports
and unchanged packages do not override this failed clean-shutdown gate.
The subsequent verification-only header-scan correction passes 12 original
restart checks and eight header-compatibility checks with normal closure and
zero Application failures. The broad retry fails earlier during projection
rebuilding, before that corrected stage: chain 5 PASS/one exception, live roles
32 PASS/one exception, Create Warehouse 15/15, with 27/16 prior checks unreached.
An ntdll.dll/c0000028 crash and Office mismatch remain unresolved. This checkpoint
changes no normative behavior; focused tooling GREEN does not establish full
release acceptance. Plan 022 and the linked shutdown-header test record preserve
the failed attempt, assisted recovery and unchanged runtime/package evidence.
A subsequent fresh-session projection control passes six processor/identity/replay
checks but does not reproduce the preceding live-role context. Its strict worker-
lifetime closure check fails; Excel exits without assistance after worker release,
with zero delayed Application failures. No runtime correction or architectural
change follows from that diagnostic; full-chain acceptance remains unresolved.
The subsequent same-session control retains all 35 preceding ordered checks with
normal closure. A complete candidate chain then passes 32/48/15 chain/live-role/
Create Warehouse checks with all prior identities, normal unassisted closure and
zero delayed Application failures. Settings/reports and runtime/package hashes
are preserved. This verifies that candidate's chain gate, not the complete D18
scope or human acceptance; earlier crashes remain unexplained and recorded.
The same frozen candidate also retains 77/77 direct-curation checks with 18
reviewed sizing captures, five instrumented compiles, normal immediate closure
and zero Application failures. The library captures prove layout/direct entry
with unavailable recordings, not populated-library acceptance. No contract change.
The subsequent presentation-restart attempt retains 25 passing checks but fails
close dispatch/fixture cleanup; two preceding checks remain unreached and the
Compare capture contains an insufficient-memory dialog. Native evidence reaches
the configured GDI quota; assisted empty-process closure is not acceptance.
Resource-growth origin remains unresolved. Plan 022 and the presentation test
record retain the failure without changing the normative contract.
The subsequent native trace localizes growth before pairing/capture, and an
Excel-only synthetic XLAM reproduces one retained window per VBA open/close.
A separate saved workbook prevents growth in that control; the R1 operator
deployment model already requires saved-workbook acceptance. This is not a new
runtime workaround or a waiver of the retained add-in-only stress failure.
The saved-workbook packaged control also exposes an obsolete test expectation:
Save My Preference appends its required VIEWER_PATH_PREFERENCE_SAVE REQUESTED/
COMPLETED pair under the existing Settings observation contract below. Tests
must validate only that exact correlated pair at the explicit Save boundary,
preserve all preceding Config/training bytes, then preserve the new records too
through subsequent read-only/restart actions. No general activity-directory
exclusion is permitted. Detailed evidence and remaining acceptance are in
`tests/integration/plan022_slice4be_gui_resource_results.md`; no contract changes.
That corrected saved-workbook control now passes 34/34, retaining all 27 preceding
identities, with five compiled probes, normal unassisted closure, restored settings,
zero Application failures and unchanged runtime/package hashes. The guard's
calibration passes 32/32. Current images have an external thumbnail over the
lower-right controls, and a selected-view observation takes 84.485 seconds;
full visible acceptance and operator responsiveness remain open. Earlier clean
captures remain separate evidence. The add-in-only failure is not waived or fixed.
The subsequent 4be.5 diagnosis identifies repeated unchanged-size layout callbacks
performing full reads. A packaged handler RED observes two unwanted refreshes;
real resizing still revalidates. The focused correction suppresses only redundant
layout notifications and retains all D18 action/activation validation. Its new
five-package candidate compiles with only the paired-view component changed.
Focused GREEN passes 36/36, retaining all 34 previous identities, zero redundant
refreshes and two real-resize validations, with normal closure and byte preservation.
Capture-disabled timing improves to 8.355 seconds but does not establish full
responsiveness or visible acceptance. Remaining gates are tracked in
`tests/integration/plan022_slice4be_layout_stability_results.md`. This is an
implementation correction under the existing contract, not a validation waiver.
The new candidate also retains all 32 chain, 48 live-role and 15 Create Warehouse
checks with normal closure and preserved artifacts; visible and broader acceptance
remain separate gates.
The four-size packaged layout extension passes 40/40, retaining all preceding 36
identities. Its capture-disabled observation is 6.879 seconds; this establishes
geometry and the redundant-read correction, not full visible acceptance.
The associated CRLF build-helper correction passes 12/12 and produces all 243
compiled components identically to the validated candidate. Its audit separately
finds a pre-existing Production Workbook-object call across the Core boundary;
the existing D12 primitive-boundary rule remains binding. Exact evidence and the
original required focused test are in `tests/integration/plan022_crlf_build_regions_results.md`.
That Production boundary now has a packaged two-batch RED (50 PASS/two expected
FAIL) and GREEN (52/52). The one-call correction uses the existing captured-name
bridge, restores UI state and passes the original 14/14 boundary audit. Five
packages compile; only mProduction changes among 243 compiled components. This
restores D12 without a new contract. Candidate regression and acceptance limits
are tracked in `tests/integration/plan022_production_quiet_boundary_results.md`.
The corrected candidate's full chain/live roles/Create Warehouse pass 32/48/15
with all preceding identities, normal unassisted closure and preserved settings,
reports and package bytes. Visible and broader Slice 4be acceptance remain open.
The separate reusable-Production gate failed on both boundary and
preceding candidates at EightPaletteRows=False, with 67 matching Boolean
observations. This is not waived by passing completion/Chai envelopes or the full
chain; the accepted eight-row requirement remains binding pending focused layout
measurement and correction on those candidates.
The subsequent focused palette probe confirms MSForms rounds the requested
96-point height to 88.45 when Height is assigned before IntegralHeight=False.
Moving that existing setting earlier restores the requested height: packaged RED
7 PASS/four expected FAIL, GREEN 11/11 across minimum/default, expanded and
restored sizes, with all-page bounds/overlap preserved. This is an existing-layout
correction. Evidence and the remaining visible/regression limits are in
`tests/integration/plan022_production_palette_results.md`. The separately protected
fixture text-format correction changes no runtime Auth behavior; D8-A is still pending.
The broader reusable gate then passes: all 67 Boolean observations are retained,
and only EightPaletteRows changes from False to True. Its existing cleanup helper
does not establish normal shutdown; native visible evidence remained open at that checkpoint.
The subsequent focused palette capture checkpoint on the multiline candidate
retains all 11 checks and passes 16/16 with four reviewed size captures and
separately protected normal fixture shutdown. This establishes eight visible
display-only palette rows, not whole-form or human acceptance. The predecessor
also shows eight short rows; its RED proves requested-height loss, not a clipped
eighth row. The clipped Inventory Check heading and broader reusable cleanup
remain separate. This records evidence under the existing contract; see the
same palette results record for limits and exact runs. The subsequent header
correction retains the existing readability contract: packaged RED16 PASS/four
expected caption-fit FAIL becomes20/20, with four reviewed captures. Widening
only the existing Committed / Used column preserves its complete caption and
shared list/header alignment. No workflow or identity changes; exact candidate
and regression scope are in `tests/integration/plan022_production_header_results.md`.
The palette candidate's final full chain/live roles/Create Warehouse pass 32/48/15
with exact preceding identities and normal unassisted closure. Settings, reports,
package bytes and source pins are preserved; no Application failure events occur.
The next discovered coverage group comprises the ten deliberate Tracking editor
actions, eight Event Detail editor actions, and four personal-preference actions
on each of the Admin and Operations surfaces. Catalog 11 preserves every catalog
1-10 definition and adds exactly these 26 controls. General Settings commands,
launcher/Close/page navigation and other role controls remain separately pending;
this group does not establish comprehensive coverage.

The maintained controls catalog names each stable ControlId and actual handler.
Tracking control selection, its six flag/default-view choices, Detail family/
field/show-field selection, and each personal-view choice are Navigation.
Save, Reset, Reload and Detail Move Up/Move Down are Command. Existing D18
collection, visibility and explicit-recording defaults apply; an older saved
whole policy cannot implicitly enable a newly registered control. Selected
values, field IDs, staged requests and personal choices never enter activity.
Each record uses fixed captions, its exact originating Admin or Operations
surface and empty SourceEventRefs. Rendering a source's status is not a source
business event and must not manufacture an EventID or System_Key.

Every deliberate handler validates its captured session/warehouse before any
staging, read or save, then begins its eligible REQUESTED observation before
validation and the owning permission check. A context mismatch stops the action
and requires reopening; it never retargets a held editor. Existing Admin form
access and ADMIN_MAINT policy/profile save guards remain. Local staging and
deliberate reads confer no warehouse write permission. Core direct services,
initialization, programmatic selections, synthetic preview, post-save Reload
and Reset's internal choice changes remain unobserved. The actual private
control callback must execute once per tested user action; assigning a control
value and also invoking its callback must not fabricate two user actions.

Core's policy/profile writers and personal-preference owner expose explicit
primitive outcomes from their existing validation, authorization and persistence
branches. Callers never classify a Boolean or parse report text as Changed,
denial or rollback. Verified appended profile versions and changed personal
choices use COMPLETED/Changed; an already-matching verified personal choice uses
UNCHANGED/Unchanged without asserting a new change. Confirmed pre-write
validation and denial use REJECTED/Unchanged and
DENIED/Unchanged. An uncertain save uses FAILED/Unknown. Deliberate successful
Reload uses REFRESHED/Unchanged, display selection uses SELECTED/Unchanged, and
confirmed staged changes or Reset/Move use STAGED/Unchanged with fixed wording
that identifies unsaved staging. These latter effects describe saved settings;
they do not imply that the form's staging was unchanged. A failed read/staging
action that cannot write saved settings retains Unchanged with explicit failure
wording. Do not report COMPLETED merely because rendering or staging succeeded.
Preserve the owning status and any optional-tracking notice independently;
logging failure cannot block, repeat or silently alter an authorized action.

**Explicit diagnostic terminal facts for these Settings controls:** Under D18's
registered-owner CommandCompleted rule, the following exact mappings describe
completion of the named action. They do not rename its recorded outcome or turn
an unsaved edit into persisted settings. This is the same distinction used by
existing explicit Receiving/Shipping STAGED terminal mappings.

| Exact Settings controls | Positive CommandCompleted outcome |
| --- | --- |
| ADMIN_DETAIL_SAVE | COMPLETED |
| ADMIN_PATH_PREFERENCE_SAVE, VIEWER_PATH_PREFERENCE_SAVE | COMPLETED or UNCHANGED |
| ADMIN_TRACKING_RELOAD, ADMIN_DETAIL_RELOAD, ADMIN_PATH_PREFERENCE_RELOAD, VIEWER_PATH_PREFERENCE_RELOAD | REFRESHED |
| ADMIN_TRACKING_SELECT_CONTROL, ADMIN_DETAIL_SELECT_FAMILY, ADMIN_DETAIL_SELECT_FIELD | SELECTED |
| ADMIN_TRACKING_CAPTURE, ADMIN_TRACKING_ADMIN_VISIBLE, ADMIN_TRACKING_DEFAULT_VIEW, ADMIN_TRACKING_COLLECT, ADMIN_TRACKING_VISIBLE, ADMIN_TRACKING_SEQUENCE, ADMIN_TRACKING_RESET | STAGED |
| ADMIN_DETAIL_SHOW_FIELD, ADMIN_DETAIL_MOVE_UP, ADMIN_DETAIL_MOVE_DOWN, ADMIN_DETAIL_RESET | STAGED |
| ADMIN_PATH_PREFERENCE_SELECT, ADMIN_PATH_PREFERENCE_RESET, VIEWER_PATH_PREFERENCE_SELECT, VIEWER_PATH_PREFERENCE_RESET | STAGED |
| ADMIN_TRACKING_SAVE | None; policy-change interruption remains binding |

REQUESTED, DENIED, REJECTED and FAILED never supply a positive terminal fact.
The explicit control, owner and registered outcome must match; no generic
STAGED/SELECTED/REFRESHED classifier is permitted. A positive staging/selection/
read conclusion proves only that action in a complete eligible stopped run;
its fixed observation still identifies unsaved staging or a read, with saved
settings Unchanged. It never substitutes for a required Save step. Keep the
visible **Command completed; Domain application not asserted** caveat and all
capture, context, visibility and immutable-evidence requirements. These controls
have empty source references and cannot establish SourceEventsApplied. This
clarifies discovered controls under the approved semantic-inheritance rule;
it changes no existing control, persistence boundary or permission.

**Policy-save interruption is retained:** The existing successful Tracking
Policy save creates a new version and interrupts the active recording with
POLICY_CHANGED. An eligible pre-save REQUESTED record remains under its original
policy. No ordinary completion may be appended by bypassing current-version
eligibility, reusing another activity's identity or inventing a post-save click.
The form reports the actual saved policy and the interrupted/unavailable tracking
result separately. An incomplete attempt cannot establish a diagnostic conclusion.
The policy-save control therefore offers only its observable request/pre-write
rejection/denial/failure outcomes, not an unreachable normal COMPLETED terminal.
If the old policy did not collect the attempt, enabling collection cannot create
it retroactively. This preserves D18's policy-change and incomplete-evidence
rules; it does not authorize cross-version activity completion.

**Personal-preference authority is retained:** Both originating surfaces use the
already approved signed-in captured-context boundary, with no new ADMIN_MAINT or
role capability at the personal save service. The catalog explicitly identifies
these eight controls as CORE_PERSONAL_PREFERENCE with that existing authority
mode. Shared completion validation may recognize only those registered controls
under that mode after current-context validation; it must retain the existing
capability checks for every capability-bearing control and fail closed for any
unknown mode/control. Admin's form gate remains separate. This is an explicit
representation of the existing personal boundary, not a permission exception for
configuration commands or a renamed outcome that evades their guards.

The other registered owners are CORE_CONFIGURATION for policy/profile saves and
ADMIN_SETTINGS_UI for their local editor actions. Exact permissions, whole
version writes, expected-version checks, unknown-column preservation, personal
Windows/invSys-user/warehouse isolation, and read-only Operations policy display
remain unchanged. D13 requires actual-handler RED/GREEN, programmatic/direct-call
non-observation, policy-change interruption and old-policy coverage, independent
owner-effect evidence, publication/expectation compatibility, packaged builds,
compile/layout/static gates and current Release 1 regressions. This refinement
names discovered controls under approved D18 semantic inheritance; it changes
no authority store, business permission or recording-interruption rule.

**4be.1 Boxing Make/Unbox activity refinement:** D18 comprehensive control coverage
registers two existing Box Maker commands in catalog 9 (isolated implementation
verified; broader acceptance remains open):
`BOXING_MAKE` / **Make Boxes** / `mBtnBoxMakerMake_Click`, and
`BOXING_UNBOX` / **Unbox** / `mBtnBoxMakerUnmake_Click`. Both have OwnerId
BOXING_WORKFLOW, SourceRole Boxing, Surface **Operations > Shipping > Box Maker**,
Class Command, existing SHIP_POST eligibility and EventCode prefix ControlId plus
underscore. Catalogs 1-8 retain their definitions; an older saved policy does not
implicitly enable these new entries. Other Boxing controls remain separately
accounted for and require their own implementation and evidence.

The real handler validates its captured workbook/session/warehouse before any
observation or owner dispatch. A valid context observes REQUESTED/Info/Unknown
before authorization/validation; permission must then be established before the
mutation owner, independently of optional tracking. A stale form is not revived
by signing in again as the same user. Direct services, programmatic rendering and
automatic synchronization do not impersonate either control.

DENIED/Blocked/Unchanged means authorization was not established before mutation.
REJECTED/Warning/Unchanged requires explicit owner/form validation rejection
before submission or mutation. Both have empty references. PENDING/Notice/Unknown
requires accepted submission and unconfirmed completion of the processing/refresh
path. CONFIRMED/Info/Unknown additionally requires the owner's explicit successful
processing/refresh return, never report-text parsing or a generic success flag.
Neither establishes individual inventory application. FAILED/Error/Unknown
retains all accepted or possibly submitted references after an uncertain, partial
or failed action; it never implies rollback. STAGED is not a Make/Unbox outcome.

SourceEventRefs preserve every owning Inventory event ID for this action, including
each event's multiple contributing package/component lines in published evidence.
PENDING/CONFIRMED require only Submitted references; Unknown is allowed only with
FAILED. The existing four-field, warehouse, uniqueness, write-entry, size and
preallocated-but-unsubmitted exclusion rules apply. No earlier action's event is
borrowed merely because it is processed during catch-up. Completion is evaluated
from owning published evidence, not from cleared staging or the activity outcome.
This refinement implements existing D18 ownership and observation rules; it adds
no business capability, canonical schema or authority path. Box Designer saves
and ADMIN_MAINT maintenance permissions are separate.

**4be.1 Shipping activity/source-reference clarification:** Under the approved
D18 comprehensive coverage, owner-fact and exact-reference rules, catalog 8 adds
the following Command controls, all owned by SHIPPING_WORKFLOW with existing
SHIP_POST eligibility, SourceRole Shipping, and Surface Operations > Shipping.
The EventCode prefix is the ControlId followed by an underscore. Catalogs 1-7
retain their original definitions; an older saved policy cannot implicitly enable
a newly registered control. Registration does not claim handler implementation.

| ControlId | Fixed caption | Actual form handler |
|---|---|---|
| SHIPPING_ADD | Add | mBtnAdd_Click |
| SHIPPING_UPDATE | Update Row | mBtnUpdate_Click |
| SHIPPING_REMOVE | Remove | mBtnRemove_Click |
| SHIPPING_HOLD | Send Hold | mBtnHold_Click |
| SHIPPING_RETURN | Return | mBtnReturn_Click |
| SHIPPING_STAGE | To Shipments | mBtnStage_Click |
| SHIPPING_SEND | Shipments Sent | mBtnSend_Click |

Each eligible real handler observes REQUESTED/Info/Unknown before validation or
authorization, after validating its captured session/warehouse/workbook. Direct
service calls and automatic synchronization do not impersonate user controls.
The preceding independent context and permission constraints remain effective.

- REJECTED/Warning/Unchanged requires confirmed validation rejection before any
  staging write or submission. DENIED/Blocked/Unchanged describes authorization
  not established before any mutation; it does not diagnose why access was
  unavailable. Both have empty references. A later interruption after earlier
  work instead reports FAILED/Error/Unknown with all known source references.
- STAGED/Info/Changed is supported for Add, Update Row, Remove, Send Hold, Return
  and To Shipments when the owner confirms workbook-local staging changed without
  any new source submission. Its message identifies local staging only; it does
  not prove inventory application or persistence across restart. References are
  empty. Hold and Return always have empty references, including their failures.
- PENDING/Notice/Unknown is supported for Add, Update Row, Remove, To Shipments
  and Shipments Sent when the owner confirms its requested local work and every
  new source submission was accepted, but no complete inventory application is
  established. It requires at least one exact Submitted Inventory reference.
  Delta-only Update and already-reserved Stage can instead be STAGED.
- CONFIRMED/Info/Unknown is supported only for Shipments Sent when its owning
  command additionally confirms the requested processing/read-model refresh path
  finished. It requires at least one Submitted reference and still does not prove
  individual source application; only owning published evidence can establish that.
- FAILED/Error/Unknown is supported for every command when its owner reports
  failure or an uncertain/partial result. A true generic return with a known
  release, reservation-ledger or other required-step failure cannot be promoted
  to a clean STAGED/PENDING/CONFIRMED outcome. Keep fixed guidance to inspect the
  Shipping workflow before retrying; never infer rollback or parse report text.

Add, Update Row, Remove, To Shipments and Shipments Sent may reference Inventory
submissions. Retain every exact identity actually supplied by the owning submission
boundary for this ActivityId, including pending work and a possibly submitted ID
after an uncertain acknowledgment. Source references are per identity: a partial
action may have both Submitted and Unknown references in its FAILED result.
Never collapse these to one state, borrow earlier actions' IDs processed during
catch-up, include a preallocated-but-unsubmitted identity, or manufacture an ID.
Unknown references are allowed only with FAILED. REQUESTED, DENIED, REJECTED and
STAGED references remain empty; PENDING/CONFIRMED require only Submitted entries.
All existing exact four-field, matching warehouse, uniqueness, identity-text,
size, policy and non-authority constraints remain unchanged.

**Submission-entry evidence refinement:** Core's typed QueuePayloadEventServer
and QueuePayloadEventCurrent boundaries expose an optional ByRef Boolean
writeAttemptedOut. Each call initializes it False. Core sets it True only when
the Inventory inbox-row write or serialized local-row append is attempted;
identity allocation, context/permission checks, path resolution, read-only/schema
rejection, and preparation before that write do not establish a submission.
The existing Boolean acceptance result, allocated EventId, fallback identity reuse,
authorization and business writes remain unchanged. Shipping keeps the independent
server and fallback facts for the same identity, including exceptional returns.
Accepted submission supports Submitted; a failed result after either attempted
write supports Unknown. If neither route attempted a write and neither accepted,
the allocated identity remains available to its business owner but is excluded
from activity references. This implements the existing D18 exclusion of
preallocated-but-unsubmitted identities; it introduces no new stored reference
state, permission, actor, policy or business outcome. Protect it through the real
handler with both pre-write refusals, known writes and uncertain acknowledgments.

This is semantic inheritance within approved D18, not a change to Shipping's
business mutations, Core authorization or Domain application. No D8-A approval
is implied. Required tests include actual handlers, local and source-bearing
branches, partial/mixed failures, stale/denied actions, optional tracking failure,
older policies, and preserved accepted role/release behavior.

**4be.1 Receiving navigation/selection clarification:** Catalog 6 adds the
thirteen reserved page/selection controls in the maintained catalog, owned by
RECEIVING_NAVIGATION with existing RECEIVE_POST eligibility. Catalogs 1-5 retain
their definitions. These controls are Navigation class, default collection off;
an explicit current whole-policy Collect flag may enable them. The capture flag
alone does not collect outside an explicit recording. An older saved policy
cannot implicitly enable them. This refines the approved comprehensive coverage
and optional-navigation rules without adding permission or business authority.

Record one REQUESTED/Info/Unknown and SELECTED/Info/Unchanged pair for a
deliberate committed page or list/choice selection through the actual form's
mouse/keyboard interaction boundary. SELECTED describes only UI selection and
its existing local detail presentation, never staging, submission or inventory
completion. Use the stable ControlId plus underscore as the EventCode prefix,
fixed product captions and empty source references. Never include selected
values, list positions, item identities, input text or physical key/button data.
Programmatic Value/ListIndex changes, initialization, automatic sole-item choice,
refresh, dependent field fills and direct detail-loader calls are not user
selections. Focus, typing, scroll and window mechanics remain excluded.

The form validates its captured session/warehouse and live role workbook before
presenting newly selected business detail; stale forms require reopening and
cannot attribute observations to a new context. Optional tracking failure shows
Tracking unavailable while preserving an otherwise valid selection and the
owner's result. FAILED/Error/Unknown is permitted only when the existing local
selection/detail owner reports failure; the recorder does not infer success from
input delivery alone. Purchasing remains the non-operational stub. No input
surveillance, command replay or new selection-driven business write is added.

**Event Detail profile:**

- Admin > Settings > Event Tracking > Event Detail chooses an event family,
  allowlisted fields, enabled state and order, with synthetic preview and
  Save Detail Profile. Profile versions are append-only Core-owned Config
  commands; the scalar compatibility writer is not a profile writer.
- Header fields: ProfileVersion, SchemaVersion, CreatedAtUTC, CreatedByUserId.
  Rows: ProfileVersion, EventFamily, FieldId, Enabled, DisplayOrder. Versions
  are positive integers; reject unknown/duplicate fields, duplicate order
  positions, invalid types and stale-version saves before writing.
- Allowlist: source event/activity ID, EventCode, Severity, DataEffect, logical
  OwnerId, family/type, outcome, role/source kind,
  WarehouseId, invSys actor/station, occurred/applied time with provenance,
  reference/parent/undo event, SKU/item name, exact System_Key, quantity/UOM,
  location/condition, Recipe/Process identity/version, RunId, shipment/BOM
  reference/version, sanitized business reason/batch note. Source supplies values;
  unavailable fields are never fabricated. Activity collection excludes input
  values even when an existing business event exposes an allowed business field.
- Identity, action/outcome, source classification, time provenance, coverage
  and freshness always remain visible. Optional defaults: reference, item,
  quantity/UOM, location/condition, source role, actor, business reason. Exact
  keys and family correlations are available in selected-event detail, which
  retains every contributing line. Labels are fixed product wording in R1.
  Warning/Blocked/Error detail always retains its stable code, severity, owning
  operation, explanation, data-effect uncertainty and advisory next step.
- A profile affects rendering on explicit Refresh only and shows its version;
  it never rewrites payloads or changes collection/access policy. Missing profile
  uses a labelled built-in default. Malformed/unreadable profile reports failure
  and uses the same safe default without repairs. Raw payloads, arbitrary user
  columns, paths, secrets and security internals are never selectable fields.

**4be.2 profile schema/editor refinement:** The Admin editor presents Tracking,
Event Detail and Action Paths as section tabs within Settings > Event Tracking;
General remains separate. Profile metadata uses `tblEventDetailProfiles` and
field rows use `tblEventDetailFields`, with the header/row fields specified
above. A version is one complete display-profile snapshot across its registered
families. Both tables absent means labelled built-in defaults, version 0;
persisted versions start at 1. A partial pair or invalid latest version is an
error, with the safe display default and no repair or fallback to older data.
SchemaVersion 1 registers Receiving, Shipping, Boxing, Production, Inventory,
Designs, Admin, Session and Viewer as display families. Family membership is a
display classification; existing source identities and workflow ownership stay
binding. Each family has one row per registered field and a unique integer
DisplayOrder permutation from 1 through its field count. The serialized command
has SchemaVersion and Fields, with expected ProfileVersion supplied separately.

`modEventDetailCatalog` maps the allowlist above to fixed display FieldIds,
captions, required/default-enabled flags and synthetic preview examples. It
keeps source identity, exact System_Key, action/outcome, source/warehouse, time
provenance, coverage/freshness and safety explanation/context required. Severity,
data-effect uncertainty, owning operation, explanation and advisory next step
remain visible for every severity, preserving the mandatory severe-finding
minimum. Required fields cannot be disabled. Optional field values still come
only from permitted source evidence, with unavailable values labelled explicitly.
Preview uses fixed synthetic examples, and section/field selection stages no
warehouse write. These UI/schema choices implement and constrain the existing
D18 display contract under semantic inheritance; they grant no access or
collection capability and do not claim completed implementation or acceptance.

**4be.3 selected-event detail refinement:** The Operations-owned Event Detail
surface renders the selected source event and all of its contributing lines
from the same loaded projection. Matching uses the captured warehouse, owning
source and exact EventID; repeated System_Key values remain separate detail
lines. A transient list selection position is not an event or inventory identity.
The detail surface is read-only, reuses its owned instance, and closes with Viewer.
Its actions validate the captured context before rendering retained content.

**Horizontal field-value reachability:** The read-only caption/value list must make
each permitted single-line field's complete text reachable at the supported minimum,
larger, maximized and restored sizes. Size the columns for their rendered text;
use the list's horizontal scrolling when they exceed the visible width. Retain
the fixed captions, profile order, original values and contributing-line selection.
Scrolling is already excluded window mechanics under D18; it creates no activity,
authority read or workflow action. This constrains existing read-only detail
rendering under semantic inheritance and introduces no new selection contract.
This addresses horizontal overflow; it does not make horizontal scrolling alone
sufficient evidence for complete multiline-field rendering.

**Event Detail scrolling decision -- approved 2026-09-24:** A disposable
packaged-form comparison found that `lstEventFields.Locked=True` prevents native
horizontal scrollbar interaction; identical input with `Locked=False` reaches
the right edge without changing field values. This approved amendment replaces
the former locked-list requirement with a read-only list requirement and permits
`lstEventFields.Locked=False` solely for selection and scrolling. Its cells remain
non-editable ListBox projections: no text editor, persisted selection, authority
read/write, activity event or workflow action is introduced. Original captions,
values, ordering, context checks and full-text reachability remain required.
Packaged D13 must prove native scrolling and unchanged values/source bytes.
This is an explicit approved change to the lock requirement, not a Plan 022
override. Runtime implementation must follow the protecting packaged D13 RED;
approval alone does not establish successful scrolling. Multiline rendering requires
separate acceptance evidence.

**Multiline field rendering refinement:** Keep the existing contributing-line
selector and read-only caption/value list. Beneath the list, `lblDetailMultiline`
labels **Multiline fields for selected line** and `fraDetailMultiline` displays
each permitted field containing a CR or LF, in the same loaded-profile order,
using non-editable caption/value Labels. The area follows the existing selected
line automatically; no additional field selection or text editor is introduced.
Single-line fields retain their existing list presentation. An empty area states
**No multiline fields for this line.** Fixed captions and all field text, including
literal backslashes, ampersands, tabs and Unicode, remain intact; caption mnemonic
interpretation must not consume characters. Native scrolling makes every line
and its complete width reachable at minimum, larger, maximized and restored sizes.
The list, multiline area, status and Close must remain reachable without overlap.
CRLF, LF and CR each represent a visual line break. Office may normalize the
Label's display separators to CRLF; the exact original field string, including
its original separators, remains unchanged in the loaded projection and field
list. Display normalization must never be written back to source or authority.

Rebuild this area only from the already permitted field projection on existing
line selection or refresh; profile-disabled and unknown fields stay excluded.
Clear its retained values and scroll positions with existing context invalidation
and parent closure. Rendering and scrolling create no authority access, activity
or persisted selection. This names discovered display controls under D18 semantic
inheritance and implements the already required full-text reachability; it does
not relax the approved read-only scrolling decision. Packaged D13 must establish
missing rendering before implementation, then prove original-value preservation,
native scroll reachability, all size states and context/profile safety with visible
operator evidence. This refinement alone does not establish acceptance.

**Contributing-line labels:** `lblDetailLines` reads **Contributing lines - select
a line to inspect its fields**. A User activity line in `lstEventLines` displays
its original published fixed control caption and recorded outcome, separated by
` - `; an unavailable caption or outcome remains **Unavailable**. These labels
distinguish an attempt from its result without inventing an inventory key or
asserting Domain application. Other lines retain their exact System_Key labels,
including repeats and existing unavailable-identity handling. The identity/key
accessor, source grouping, selected line, published order and profile-permitted
fields remain unchanged. Labels are cached presentation only; they do not read
authority, reload policy, log actions or dispatch a workflow. This implements
D18's approved activity/business distinction under semantic inheritance and
requires actual published-activity selection RED/GREEN before implementation.

The existing Core string read envelope may carry a `DETAIL1` marker after its
four compatibility header fields, followed by verified load UTC. Its ten visible
fields retain their declared order; permitted Inventory line fields appended
to that same response are exact EventID, exact System_Key, source EventType,
item code, station, recorded occurred time, recorded applied time and the
owning source `Inventory`. UOM comes only from an explicit published UOM field
or the published line's existing UOM token. No current inventory lookup supplies
historical values. Raw Note and unknown columns are not ordinary detail fields.
This is a read-envelope refinement, not a canonical or snapshot-table schema
change. It does not create business events or infer completed outcomes.

An older supported envelope or current-state supplement without these source
fields has unavailable identities/detail metadata; do not group unrelated blank
IDs or invent identities. Unsupported markers fail with guidance. Legacy
publication time/coverage and unavailable owner outcome fields remain labelled
Unavailable; source UTC-named timestamps remain zone unavailable. The complete
publisher/coverage and source-outcome requirements above remain binding.

Core exposes the same validated detail-profile reader to a captured signed-in
Viewer without ADMIN_MAINT. Read access grants no profile write capability.
Viewer captures that profile on successful explicit Refresh, retaining the prior
profile and data on failed Refresh. Selection renders the cached version only.
Profile failure uses the already specified labelled safe default; invalid context
returns no retained content. The detail field list follows the profile's enabled
fields/order and fixed catalog captions; its line selector preserves every exact
key and never combines quantities. These details constrain existing D18 under
semantic inheritance and do not accept incomplete coverage or Action Paths.

**One Action Path, two useful presentations:**

- **How-To** selects tracked events/actions in intended order, adds a name,
  tags and human instructions, and may begin with a draft populated from a
  recorded sequence's actual fixed control captions. The author reviews and
  saves it; labels distinguish **Authored instruction**, **Observed control**
  and **Business outcome**. Reordering/omitting steps changes the guide only,
  never the original sequence. A guide cannot assert that an authored step ran.
  No hand-maintained event-type template is invented as observed evidence.
- **Diagnostic** shows the immutable observed sequence, repetitions, attempts,
  failures/cancellations, submissions and correlated outcomes in actual order.
  A guide may define an expected ordered set of registered actions/outcomes
  plus a terminal result; evaluation compares that expectation with one selected
  observed run. Diagnostic/Evaluate never executes controls and accepts no arbitrary
  predicates, VBA or SQL. Explicit Run is separate under D18-REPLAY-01.
  A click or saved instruction cannot establish business completion.
- An expectation contains ordered StepId/ControlId/required outcome and
  RetryAllowed (default True), plus a terminal StepId with either command
  completion or application of all source events emitted by that matched step.
  Bind expected steps to actual ActivityIds in the selected run, in order;
  repeated required steps require distinct occurrences. A permitted retry may
  match a later successful occurrence; extra actions remain visible. No match
  by SKU alone, inferred actor, wall-clock proximity or another run is allowed.
  Current-state supplements cannot satisfy historical completion. These fixed
  comparison rules are the R1 diagnostic contract, not a general rules engine.
- **Compare both** uses the same selected ActionPath/version and observed run,
  showing How-To instructions beside Diagnostic evidence with matched, missing,
  extra, failed and unavailable steps. Users can switch presentations without
  losing selection. Persisted comparison results identify their exact guide
  version, sequence, source identities and publication/evaluation timestamp.
- **Start Recording** begins an explicit sequence under the current actor and
  warehouse. The user then uses ordinary Operations/Admin controls for which
  they already have capability; the session sequence spans those forms and
  multiple submissions without merging their mutable role/workbook state.
  Submissions reference their exact resulting event IDs, including multi-event
  operations. Other actors' control streams are not silently joined; a later
  processor result may correlate through those business IDs with its own actor.
- **Stop Recording** freezes a record, with an optional expected conclusion
  chosen from supported outcomes: a registered command completed, or a specified
  set of related source events applied. The guide editor may save an expectation
  for future runs; captured success is still evaluated only from observed
  evidence. **Cancel Recording** closes it as cancelled; it does not undo work.
  A failed validation remains a recorded attempt. Recording never runs a task.
- Limit sequences to 256 actions across submissions, with a visible counter and
  1 MiB saved-record maximum. At the action bound, finish as **Partial: action
  limit reached**; continue ordinary work. Oversize records fail save explicitly
  without silent truncation. Form/workbook binding loss, sign-out, target change,
  policy change, Excel interruption and tracking failure cause incomplete
  evidence. Restart does not resume or reconstruct an unfinished recording.
  Persist accepted action records incrementally; an absent closing record is
  **Interrupted**, never a completed sequence.
- Evaluation statuses are **Conclusion observed**, **Awaiting published result**,
  **Failed**, **Cancelled**, and **Incomplete evidence**. Conclusion observed
  requires the required ordered steps plus every selected terminal result from
  its owning source, with no known relevant tracking gaps. Stop alone cannot
  satisfy it. A submitted-but-unapplied event awaits publication; missing,
  disabled, stale, clipped or corrupt required evidence is incomplete. Failed
  attempts followed by a successful retry remain visible and may satisfy an
  expectation that allows that retry; they are never erased.
- **Evaluate** reads the selected run and latest explicitly loaded permitted
  evidence. An unfinished run with no closing record is never silently resumed.
  Evaluation results are derived and identify their evidence versions/time;
  re-evaluation appends a new result rather than rewriting earlier conclusions.
  A signed-in user may evaluate permitted records; guide editing/publication
  still requires ACTION_PATH_MAINT. Saving their own recording/derived result
  cannot modify another actor's observations or publish an edited guide.
- Do not declare a domain effect from a command acknowledgement when application
  is asynchronous. A command-only conclusion explicitly says **Command completed;
  Domain application not asserted**. This is diagnostic evidence of a specific
  observed run, not a compliance audit or guarantee of future success.
  Imported examples remain **Origin evidence** and never count as local runs.

**4be.4 recording surface refinement:** The Operations-owned Viewer exposes the
approved Start Recording, Stop Recording and Cancel Recording controls with a
`lblRecordingStatus` status/counter. The status distinguishes capture disabled,
active recording, stopped, cancelled and incomplete evidence. A stopped label
describes capture lifecycle only; it never asserts a diagnostic conclusion.
Opening or repainting the surface creates no observed action. The controls use
the captured Viewer context and primitive/serialized headless Core boundaries;
ordinary role/Admin forms retain their own bindings and owning handlers. This
names the UI implementation of the existing D18 lifecycle under semantic
inheritance; all persistence, limits, interruption, policy and evaluation
requirements above remain binding.

**Library, permissions and integrity:**

**4be.4 recorded-run journal refinement:** A locally recorded run is an
append-only series at the approved ActionPaths warehouse root. Filenames are
generated `ActionPathId.Version.json` values; versions start at 1 and increment
without overwrite. The Start, Observation and Close entries share an immutable
ActionPathId and a distinct immutable SequenceId. Each entry has its own
RecordId, previous RecordId/hash (empty only at Start), and SHA-256 over its
exact ASCII-escaped UTF-8 JSON body, with final ContentSha256 as in Activity.
Every entry is at most 1 MiB and is atomically published from a same-directory
temporary file. Readers validate schema, warehouse, identity and the hash chain.

SchemaVersion 1 uses RecordKind `Recording`, RecordType Start/Observation/Close,
Version, Lifecycle Recording/Stopped/Cancelled/Incomplete, ReasonCode,
ActionCount, CreatedByUserId, CreatedAtUTC, WarehouseId, OriginWarehouseId,
PolicyVersion, CatalogVersion, PackageSetVersion and BuildIdentity. Name is
`Recorded sequence`; Tags and Instructions begin empty, Method is Diagnostic,
and Observations contain only validated original activity bodies (not input
values or newly inferred outcomes). Start has no observations; each Observation
entry adds one accepted attempt/result. Close retains all those observations,
in original journal order, for training. A size failure rejects the save with
an explicit incomplete notice; it never clips observations or rewrites entries.
Guide authoring and derived evaluations remain separate immutable records.

Start reports active only after its entry is durable. An absent Close means
Interrupted on a later read, regardless of the last Observation entry. Reading
never reconstructs a live recorder. Stop/Cancel/known interruption append Close;
if storage failure prevents Close, the prior journal remains interrupted.
Stopped is capture lifecycle only, not Conclusion observed. The journal reader
must retain current policy restrictions and identify missing/corrupt entries as
incomplete evidence. This is a storage refinement under D18 semantic inheritance;
it does not relax the full coverage, limits, evaluation or acceptance contract.

**D18 manual recording review (owner approved December 7, 2026).** The existing v1 diagnostic records and v2 expected-conclusion records retain their readers and semantics. New manual recordings use v3 on the same journal, identities, integrity chain, limits and expectation model. Replay-owned capture retains its automatic closure. During manual capture Stop freezes collection and opens an Operations review. Resume reuses the sequence, action ordinals and expectation. Recorder and review interactions never enter the observation stream.

Save requires a nonblank single-line title (Name, up to 100 characters) and accepts an optional single-line purpose (Instructions, up to 500 characters). The Start timestamp identifies the beginning of the recording. The saved Close timestamp identifies the final capture boundary. Only a successfully published stopped Close commits these fields and constitutes a saved manual recording. A failed Save retains the frozen draft and fields in the current Excel session. Retry uses the same recording identity and closure version. Confirmed Discard appends a Cancelled Close and excludes it from saved results. Closing Excel ends the live draft. An interrupted journal is diagnostic evidence and cannot resume after restart.

The saved list orders recordings newest first, searches the local snapshot including title and purpose, and provides a readable fallback for older recordings. Recording identity remains independent of title. Shipping open and close are distinct navigation actions owned by Operations. A saved policy predating these controls grants no implicit capture. The remaining recording stays available while the owner receives an update-policy notice. Guide creation, viewing and replay continue to use the original evidence and stable identifiers. Per-action annotation for manual How-Tos is governed by the following amendment.

**Manual How-To route and proof (owner approved December 8, 2026; implementation and acceptance pending).** A manual guide records the ordered visits to permitted invSys controls and the committed edits or selections made there. Clicking, Tab and Enter must cover the same transition. Commit the last edit before Stop; link the edit, selection or command to its visit without double-counting focus and command callbacks. Describe permitted choices or input roles sufficiently for a student to follow. Keep protected values, credentials, arbitrary entered business text and individual keystrokes out of the journal. Use the existing training input/profile mechanism for approved replay inputs. The existing capture policy, per-user suppression and captured session/workbook checks govern each step.

While recording, a floating recorder independent of Viewer lets the author attach an optional note to the action just performed. The note is authored instruction bound to that action, survives review/resume/save and guide export/import, and creates no recorded navigation or business action of its own. Discard follows the existing draft lifecycle.

A newly published manual How-To defaults to checking the captured ordered route and the endpoint achieved in the reference recording. Recording, publication and this route check require no hand-authored Expected Conclusion. This supersedes the non-None expected-conclusion prerequisite for this proof only. Existing diagnostic evaluations and optional stricter business-outcome checks retain their explicit definitions. Reaching the endpoint proves the demonstrated workflow; claims about applied business changes still require owner evidence. Compare control identity, displayed caption, type, workflow location and sequence against the recorded reference. Report the first divergence with the expected and observed step. An incomplete reference or an unsupported step cannot pass. Preserve existing guides, versioned import and safe Training replay boundaries. Imported guides require local binding before execution. Recorded actions and notes never authorize arbitrary dispatch. Across warehouses, compare the same field and kind of action. A different locally bound example value or carrier is acceptable. An author can name the intended example in a note. Only a fresh, fully automatic Training run may pass the portable manual How-To check. Student-performed steps, including a qualified operator-required Production Complete Run, cannot earn that automatic pass. Explain the first unsupported or operator-required step; its ordinary teaching and existing operator-assisted diagnostic remain available.

On successful Published Guides export, show the absolute destination in the form. Cancellation and failure retain distinct messages. Keep the local file path out of activity, guide data and transfer content.

**4be.4 saved-run read surface refinement:** The Events-only `btnActionPaths`
opens one reusable Operations-owned `frmActionPaths`, bound to the launching
Viewer context. Its window title is **Action Paths**, including packages that
construct the form at runtime. Its `txtPathSearch`, `lstActionPaths`, `btnPathRefresh`,
`txtPathEvidence` and `lblPathStatus` provide Search, selection, explicit Refresh,
read-only evidence and availability feedback. Selection validates the entire
selected journal, including contiguous versions, distinct record identities,
previous links, stable run/actor/warehouse/policy identity, ordered action
occurrences and exact closing observations. An unclosed journal is Interrupted;
a broken journal is Incomplete evidence. Neither is reconstructed or repaired.
Stopped remains capture lifecycle, not a diagnostic conclusion.
Its notice is **Stopped. Capture frozen.** before and after evaluation. It must
not claim whether evaluation has occurred; the separate saved-result surface
reports evaluation status and provenance. This clarifies the existing lifecycle
separation without changing any recording or result record.

Core returns only primitive/serialized permitted training projections. Every
library action checks the captured context and current policy; restricted
observations are omitted with explicit incomplete-evidence feedback. Previously
loaded content cannot bypass a later restriction. Open, Search, selection and
Refresh do not publish Events, open canonical inventory/designs workbooks, write
training files or resume recording. Reopening reuses the library for the same
Viewer; Viewer closure or binding loss clears/closes it. These discovered read
controls implement the approved library and integrity rules. Guide authoring,
expectations, evaluation, both presentations and import/export remain required
extensions of that library, not alternative records or a reduced R1 scope.

**Approved D18-SEARCH-INPUT-01, 2026-11-20:** Match the
existing Viewer search interaction: each change to `txtPathSearch` immediately
filters only the recording headers loaded by the last authorized Open or
Refresh. This is local presentation of an already loaded snapshot, not a Core
library read or a new authorization decision. It must not open Config, read
NAS journals, publish, record keystrokes or display new evidence. Each edit
checks the captured invSys session/warehouse locally; loss of binding clears
the list and evidence. Filtering clears the selected recording's evidence and
disables dependent guide/evaluation actions until the operator selects a row
again. That selection, Open, Refresh and every other Core-backed library
action still check the current policy and authority before returning evidence
or enabling a dependent action. `btnPathRefresh` reloads current headers from
Core under the current policy, then applies the existing search text. Headers
already loaded may remain locally filterable after an external policy change
until Refresh; they cannot reveal observations or authorize a new action.
This is an explicit, narrow exception to the per-action policy rule above for
local filtering only; the requirement that previously loaded evidence cannot
bypass a later restriction remains in force. No new control, ControlId or
displayed wording is proposed. D13 must prove native per-character filtering
and responsiveness, no per-key Config/NAS read, current-policy selection and
Refresh, stale session/warehouse refusal, and the retained reader/layout
regressions before visible NAS acceptance.

**Approved D18-SEARCH-INPUT-02, 2026-11-22 (Justin, this conversation):** Extend
the D18-SEARCH-INPUT-01 local-filter interaction to **Choose tracked actions**
Search actions and **Published guides** Search Subject, Title, Tags or ID.
Authorized picker Open or reopen, and published-guide Open or explicit Refresh,
obtain a validated, policy-permitted snapshot of action headers or guide
metadata from Core. Each text change filters only that snapshot in Operations after an in-memory check
of the exact captured invSys session and warehouse. Typing neither reads Config,
the NAS publication or guide files nor invokes a Core search. It never loads
new evidence, writes a source, starts recording or creates activity.

The picker keeps selected exact ActivityIds across filtering, including hidden
selected rows; list replacement neither replays selection commands nor treats
restoration as a new operator choice. A new selection, Create guide with the
complete selected set, and picker Open/reopen still perform the full current
Core permission, policy, publication and source-integrity checks. Stale
authority or source binding refuses creation without silently dropping hidden
selections. On every search text change,
the published-guide reader clears its selection and authored/observed content
and child bindings, suppresses incidental list-selection callbacks, and disables
dependent actions without selecting the first match. Selecting a guide and every other evidence-bearing
action recheck current policy, exact guide version/chain and captured context
in Core. Published-guide Refresh reloads authorized metadata and reapplies the
query; a failed authorized reload clears the prior snapshot and retained
evidence. Previously loaded metadata may remain locally searchable after an external policy or
publication change until Refresh, but stale metadata cannot reveal a newly
restricted observation/instruction, authorize selection or create/edit a guide.
Loss of local session/warehouse binding clears cached rows, selection and
content. New source data appears only after an authorized reload; a snapshot
cannot be retargeted to a new session or warehouse.
This explicitly replaces D18-COURSE-01's per-search-action Core policy check
and the earlier reader rule that included search among Core-checked actions;
those rules continue to apply to selection, Refresh and all evidence-bearing
actions. No guide schema, source identity, wording or recording rule changes.
D13 must prove prompt native per-character input through both actual form
handlers, zero per-key Core library/policy or NAS reads, picker identity
retention, current-policy
selection/Refresh, stale-context refusal, close/X behavior and retained
published-guide/picker layout and integrity regressions before visible NAS
operator acceptance.

**Proposed D18-RECORDING-LIST-01 (approval pending, 2026-11-21):** The
Operations **Saved recordings** list should identify runs using four labelled,
visible columns: **Started (UTC)** from the Start entry, **Recorded by** from
the bound invSys user, **Actions** as the distinct attempted-action count, and
**Capture state** as Stopped, Cancelled, Incomplete or Interrupted. Keep the
exact immutable ActionPathId hidden for selection and binding. Sort newest
Start first, with ActionPathId as a stable tie-breaker. The fixed journal Name
`Recorded sequence` remains unchanged but is not the primary visible label.
Search matches the displayed metadata and exact ID in the snapshot loaded by
authorized Open/Refresh. It must retain D18-SEARCH-INPUT-01's local,
per-character filtering and current-session check, with no per-key Config or
NAS access.

Core must validate the journal before presenting an action count or capture
state; missing or corrupt evidence shows **Incomplete evidence** in place of
the capture state and leaves the action count blank.
Open/Refresh may read the journal under current policy, but cached rows must
contain only permitted recording metadata. Do not put control captions,
observations, entered values, guide text or inferred business outcomes into
searchable headers: those require current-policy selection and can become
restricted after a policy change. Selection still revalidates the complete
journal and current policy. Existing recording entries, guide titles,
permissions, evaluation, and publication semantics do not change. D13 must
first show behavioral RED through the packaged Action Paths form on exact
column labels/data, ordering, filtering, invalid-evidence handling, layout and
retained Search responsiveness; then prove GREEN and visible NAS usability.
This proposal is not implementation authority until explicitly approved.

**Approved D18-COURSE-01, 2026-11-21:** Learning subjects group authored
Action Path guides; a guide's authored title tells a learner where that guide
fits in the progression. A subject is shared text, not a new course identity,
completion record or permission boundary. The author chooses the wording and
may include a lesson number in the title. The system does not infer task
completion or reorder authored steps from either field. Raw recording journals
remain immutable observed evidence and receive no course subject or title.
The separate proposed D18-RECORDING-LIST-01 concerns recording metadata only.

The guide editor labels the existing required `Name` as **Title** and adds a
separate **Subject** text field. Tags remain independent free-form tags; no tag
is silently promoted to Subject. New and revised guide saves require a
nonempty, trimmed Subject and Title. Text entry uses D18-GUIDE-INPUT-01's
local buffer, exact draft binding, focus-exit flush, Save flush and Cancel/X
discard rules. Core checks maintenance authority and the same captured
session, warehouse and policy on every flush/save. Unsaved subject/title edits
cannot change an existing published version. A new immutable version may
change either field without changing ActionPathId, StepIds, source observations,
expectation or predecessor linkage.

Guide schema 3 adds `Subject` to the existing guide fields and keeps `Name`
as the on-wire title for compatibility. New local guides and revisions use
schema 3. Schema 3 allows `TransferOrigin` only for imported guides; their
origin validation remains binding. Existing schema 1 native and schema 2
imported versions remain readable, unmodified and exportable. In their read
projection, Subject is **Unassigned** and Title is the original Name; editing
one publishes a schema 3 successor rather than migrating or rewriting the
old version. Importing an older transfer produces a local schema 3 guide with
an unassigned Subject; its next authored Save must assign a Subject. Transfer
v1 continues to carry one exact validated guide version and accepts schema
1, 2 or 3; export/import preserves any authored Subject and Title and all
existing provenance, integrity and size limits. It never imports a course
registry or business inventory.

**Published guides** displays labelled Subject, Title, Version and Tags
columns. Each immutable version remains separately selectable by its hidden
exact ID/version/hash. List ordering is case-insensitive Subject then Title,
with exact ID and numeric version as tie-breakers; Unassigned sorts last.
Search matches Subject, Title, Tags and exact guide ID. Approved
D18-SEARCH-INPUT-02 supersedes the former per-search-action Core policy check
for local filtering of an authorized metadata snapshot. D18-SEARCH-INPUT-01
continues to govern Saved recordings.
Selection and every Core-backed action recheck current policy, integrity and
exact binding; search never exposes restricted authored steps or observations.
Refresh reloads
under current policy, reapplies the query and retains only a still-valid exact
selection. How-To and provenance views label the authored Subject and Title
without treating them as observed actions or diagnostic conclusions.

D13 first exercises the packaged guide editor Save/Edit/Cancel and Published
guides Open/Search/Refresh/Export/Import handlers. Behavioral RED must show
missing Subject entry, list grouping/search and exact transfer round trip;
compile, fixture or adapter failures do not count. GREEN must include old
schema 1/2 reads and edits, immutable version and source identity, current
policy, buffered typing, list layout, native responsiveness and visible NAS
operator review before this course presentation is accepted.

**4be.5 guide draft entry refinement:** The recorded-run library exposes
`btnCreateGuide`, **Create guide**, for the selected permitted run. It is enabled
only with ACTION_PATH_MAINT and a validated selection. The command opens one
Operations-owned modeless `frmActionPathGuide`, caption **Action Path guide**,
bound to the launching Viewer, captured session/warehouse and exact selected
ActionPathId, SequenceId, journal version, RecordId and hash. Repeated entry for
that same binding reuses the draft. A changed run/version or invalid context
invalidates the prior draft; it must not be saved or retargeted to another run.

`txtGuideName`, `txtGuideTags` and `txtGuideInstructions` stage authored guide
content. `lstGuideSteps` contains one draft step for each distinct observed action,
in original action order, retaining the original fixed control caption. Each step
has a separate stable StepId and exact source ActivityId; source ordinals are not
new identities. `txtGuideStepInstruction` stages the selected authored instruction;
`btnGuideStepUp`, `btnGuideStepDown` and `btnRemoveGuideStep` alter only draft steps.
`txtGuideEvidence` is locked and distinguishes **Observed control** and original
outcomes from **Authored instruction**. It presents the source sequence's permitted
observations in recorded order, independently of authored step order or omissions.
All original attempt/result observations
remain in the source recording even when an author reorders or omits guide steps.
`lblGuideSource` identifies the exact source run/version and its lifecycle;
`lblGuideStatus` explains staging or unavailable evidence without claiming completion.
`btnCancelGuide`, **Cancel**, discards the draft and closes the editor.
The guide editor defaults to 900 by 650 points, with a 760 by 600 minimum;
controls remain inside the form without overlap through larger and restored sizes.
The step list's selected value is its stable StepId; displayed ordering never
becomes the identity. Context invalidation clears retained source evidence.

Core validates the captured source, current visibility, maintenance capability
and draft binding through primitive/serialized boundaries; Operations owns the
form. A single guarded `ReadEditor` call may return the complete display for one
synchronous refresh as primitive strings: step rows/selected StepId, source,
evidence, authored name/tags/instructions/selected-step instruction, expectation
summary and notice. It delegates to the existing guarded draft read, holds no
cross-action authorization cache and changes no source evidence. Later operator
actions retain their own guards. Opening uses the owning OpenDraft guard; a
duplicate CanCreate preflight is not authority. This is a D18 implementation
refinement of the existing boundary, not weaker authorization or a new user action.
Draft entry, editing, reordering and Cancel do not publish a guide, append
an evaluation, record user activity, change preference/policy or rewrite source
files. Authored text cannot become observed evidence. These discovered controls
implement the already approved How-To authoring contract under semantic inheritance;
they do not relax immutable save/version/publication, search, both presentations,
comparison, export/import, current-policy or incomplete-evidence requirements.
The initial draft-entry D13 gate does not accept those remaining behaviors.

**D18-GUIDE-INPUT-01 -- approved 2026-11-17:** Justin approved this
event-ordering contract for test-first implementation. Approval does not
establish packaged GREEN, operator usability or 4be-A acceptance.
The current guide editor calls guarded Core `WriteText` for each TextBox
`Change`. A 2026-11-16 packaged actual-handler RED preserved all three
authored fields but took 19.89 s for 20 guide-name characters, 26.36 s for
25 guide-instruction characters and 23.95 s for 22 step-instruction
characters. The following explicit exception to the preceding "later operator
actions retain their own guards" rule makes text entry usable.

Keystrokes in `txtGuideName`, `txtGuideTags`, `txtGuideInstructions` and
`txtGuideStepInstruction` update only an Operations-owned, unsaved form buffer.
A keystroke is not a Core write, policy decision, activity event or proof of an
action. Before loading a newly selected step, step reorder/removal, expectation
authoring, Save or any action that reads or replaces authored text, the editor
flushes each dirty field through the existing typed Core `WriteText` boundary
under its captured draft and, for step text, the exact StepId being edited.
The form retains that editing StepId separately from the list's current
selection. Because `mSteps_Change` observes the newly selected row, it must
flush dirty step text against the **previous editing StepId** before reading
the new step. Step reorder, removal and draft reload likewise flush the bound
old step before changing order, identity or displayed text; failure stops the
action without assigning the dirty text to another StepId and follows the
invalidation rule below.

Ordinary focus exit also flushes dirty text. Cancel and window close take
precedence over focus-exit flushing: a focus transition caused by Cancel or
the window X is not an ordinary edit completion, even if its event fires
before the Click or QueryClose handler. Those paths discard dirty form text
without calling Core `WriteText`, publishing or creating an activity event,
including when session, policy or capability is stale. Each attempted flush
and each later operator action
retains the current source, session/warehouse, policy and ACTION_PATH_MAINT
guard; Save performs its existing complete guard again. If any flush fails or
its binding is stale,
the editor refuses the dependent action and Save, invalidates the draft,
clears retained source evidence and reports the existing unavailable notice.
Reopening or refreshing an editor cannot overwrite dirty local text without a
successful guarded flush or explicit Cancel. No form buffer is persisted,
shared across sessions, exposed as observed evidence or treated as Domain/Core
authority. Step identity, immutable guide versions, activity recording,
source-data integrity and all other 4be.5 guards remain unchanged.

D13 must first retain the qualified three-field RED, then prove GREEN for
incremental input through the real form handlers, including tags. Tests must
cover dirty step switch/reorder/removal against the prior StepId, ordinary
focus exit, expectation entry/return, refresh/rebind, Save while a field is
still focused, and exact persisted guide text and step assignment. Actual
Cancel and window-X event sequences with dirty text and stale session,
policy or capability must prove zero `WriteText` calls and no publication.
Dependent actions and Save must refuse stale context, policy or capability.
Then require packaged XLAM/compile/layout and retained Release 1 gates. Separate
operator evidence must confirm that the action and step lists are usable; the
one-second local selection measurements did not reproduce the full NAS
complaint. No implementation or acceptance is claimed by this approval.

**4be.5 immutable guide-save refinement:** `frmActionPathGuide` adds
`btnSaveGuide`, **Save guide**. Visible wording explains that Save publishes a
version for permitted Viewers in this warehouse. It does not publish business
Events or evaluate a run. The existing editor sizes remain binding; Save and
Cancel fit together without overlapping the status or other controls. Cancel
discards unsaved changes and never removes an already saved version.

Core revalidates the captured source selection, session/target, current policy
and ACTION_PATH_MAINT at every save. A trimmed nonempty guide name and at least
one authored step are required. Instructions retain their authored text; comma-
separated tags become an ordered collection of trimmed nonempty strings.
The first successful save generates a new guide ActionPathId, distinct from its
source recording/sequence and authored step identities, and writes version 1.
Saving again from that editor appends the next immutable version of that guide,
with a new RecordId and exact previous RecordId/hash. Stable surviving StepIds
and original observations are preserved. No save overwrites a version or silently
rebases a stale editor onto another writer's version. A validation/storage failure
while the binding remains valid preserves unsaved edits and reports a reason.
Source/context/permission/policy binding loss still invalidates the draft and
clears retained evidence under the preceding rule. Success identifies the saved
guide ID/version.

This first Save gate starts from the captured recording draft above. D18's
separate selection of tracked events/actions remains required; it is not replaced
by a requirement to record every guide source first.

Guide records use the fixed `Guides` child of the approved ActionPaths warehouse
root: `Training\ActionPaths\<WarehouseId>\Guides\<ActionPathId>.<Version>.json`.
Readers never create the folder. Generated identifiers, allowed target checks,
reparse-point rejection, same-directory atomic publication, exact warehouse/
schema/hash validation and the existing 1 MiB whole-record bound apply. No content
is silently truncated. Guide versions are positive integers; the recording
journal's 514-entry limit does not apply to guide revisions. Version exhaustion
or a concurrent filename/version conflict fails explicitly without overwrite.

The initial guide schema is 1, RecordKind **Guide**, Lifecycle **Published**.
Its fields are `SchemaVersion`, `RecordKind`, `ActionPathId`, `Version`, `RecordId`,
`PreviousRecordId`, `PreviousSha256`, `WarehouseId`, `OriginWarehouseId`,
`CreatedByUserId`, `CreatedAtUTC`, `Lifecycle`, `Name`, `Tags`, `Instructions`,
`CatalogVersion`, `PackageSetVersion`, `BuildIdentity`, `PolicyVersion`, `Steps`,
`Observations`, `SourceRun`, `ExpectedConclusion`, then final `ContentSha256`.
The existing ASCII-escaped UTF-8 and final-hash convention applies. Unknown fields,
duplicate record or Step identities, unsupported values and invalid types are
rejected. Preserve the existing activity writer's REQUESTED relationship: that
attempt's RecordId is also its ActivityId. This shared source value is not a
duplicate observation or permission to reuse a guide/Step identity; guide and
Step identities remain distinct from source identities. Identity validation must
respect these existing namespaces rather than relabeling original observations.
Each authored step contains `StepId`, `Method` (**How-To**), `ControlId`, original
`Caption`, `Instruction`, and exact `SourceActivityId`. Observations retain the
existing allowlisted activity-record schema, in original order, independently
of authored step ordering or omissions; currently restricted observations are
excluded with an explicit restricted count, never fabricated or relabelled.

`SourceRun` preserves `ActionPathId`, `SequenceId`, `JournalVersion`, `RecordId`,
`ContentSha256`, `RecordedByUserId`, `EntryCreatedAtUTC`, `Lifecycle`, `ReasonCode`,
`ActionCount`, `CapturePolicyVersion`, `CatalogVersion`, `PackageSetVersion`,
`BuildIdentity`, and `RestrictedObservationCount`. These refer to the validated
selected source entry; they are not the new guide's identity or proof that its
authored instructions ran. `SourceRun` is empty when no recording applies; this
recorded-draft route requires the complete exact source object. An absent recording
must never be fabricated from selected events. `ExpectedConclusion` uses the existing D18 definition;
it is None until explicitly authored for the guide. Captured success is never
automatically promoted to an authored expectation or diagnostic conclusion.

This names the storage and control details of D18's already approved immutable
save/publication contract under semantic inheritance. It does not accept the
remaining guide discovery/editing, expectation authoring, presentation switching,
comparison, transfer, current-policy or full Release 1 acceptance gates.

**4be.5 direct tracked-action curation refinement:** Action Paths adds
`btnChooseGuideActions`, **Choose tracked actions**, independent of a selected
recording. With ACTION_PATH_MAINT and a current loaded Events publication it opens
one reusable Operations-owned `frmGuideActionPicker`, **Choose tracked actions**.
This is a source picker for authored How-To steps, not a recorder. Its
`lblGuideActionSource` identifies the exact publication ID/hash and loaded time;
`txtGuideActionSearch` filters the permitted loaded actions by caption/control ID;
`lstGuideActions` selects one or more exact ActivityIds. Each row shows the original
fixed caption, original occurrence time and available outcome labels. Search
preserves selected identities, including selections outside the current filter;
`lblGuideActionStatus` gives the selected count and explains unavailable/restricted
sources. `btnCreateSelectedGuide`, **Create guide**, opens the existing guide editor
from that reviewed selection; `btnCancelGuideActions`, **Cancel**, closes the picker
and any draft it owns without deleting published versions. The picker defaults to
900 by 650 points with a 760 by 600 minimum, with readable nonoverlapping controls
through larger and restored sizes. The existing library sizes remain unchanged.

Core resolves selected ActivityIds only from its acknowledged loaded publication,
validates each original activity body against the current warehouse/activity
schema and requires exactly one REQUESTED body per selected action. Published
activity lines carry the existing storage envelope's final ContentSha256: validate
that digest against its unchanged body before selection. Guide Observations retain
the existing 26-field body, not the envelope's digest field; removing the verified
wrapper from a detached copy changes neither source bytes nor observation values.
An invalid/missing digest or unexpected body field makes the action unavailable.
It retains
all published attempt/result bodies for those actions, their original identity,
ordinal, actor, time and source references. Missing or malformed selected evidence
fails explicitly; it is never read back from operational owner workbooks or
silently supplemented from another publication. Current-state supplements and
business-event rows cannot impersonate an observed control. They remain available
as separate Viewer evidence and through exact source references; inventing a
control caption from a business-event type is prohibited.

The initial authored order follows selected groups in loaded publication order;
the existing editor can reorder/remove steps and author instructions. Observation
bodies retain their publication group/line order independently of authored order.
Different groups do not constitute a single original execution sequence: both
picker and editor explicitly label them selected published actions, with **No
recorded sequence; authored order is not execution evidence**. New stable StepIds
refer to the exact original ActivityIds. `SourceRun` is empty on this route,
even when an individual selected activity originally had
a SequenceId. Its original body is preserved. No recording identity, lifecycle,
expectation or conclusion is inferred. ExpectedConclusion remains None until
explicitly authored, and use/evaluation still requires a separately selected run.
This source rule holds for new schema3 saves under D18-COURSE-01; historical
schema1 direct-curation guides remain unchanged.

Entry and every selection/draft/save action check captured context, current policy,
ACTION_PATH_MAINT and the exact loaded publication binding. Previously hidden
actions cannot be selected by identity injection. Restriction of any selected
action invalidates the selection/draft with a reason, without silently deleting
steps. A changed or stale loaded publication, changed selection, parent closure,
sign-out or target change invalidates owned editor/expectation staging. Repeated
entry with the same source and selected identities reuses the staged draft.
Selecting a recording does not retarget this direct-source draft. Opening a
different authoring source closes the prior editor under the existing single-editor
rule. Current permission/policy changes cannot be bypassed by cached source bodies.

Open, search, selection, editing and Cancel do not write source/training/config,
publish Events, append evaluation, start recording or create observed activity.
Only explicit Save publishes the existing immutable guide version with all its
normal identity, size, conflict and validation rules. Selected original bodies
remain unchanged even if their authored steps are omitted. This names the
approved direct event/action curation route under D18 semantic inheritance; it
does not change guide schema, identity/authority, execution or outcome rules and
does not approve the pending Event Detail or D8-A proposals. Transfer and full
human acceptance remain required.

**4be.5 published-guide reader refinement:** The recorded-run library adds
`btnPublishedGuides`, **Published guides**, opening one reusable Operations-owned
`frmActionPathLibrary`, caption **Published guides**, under its captured Viewer
context. This read surface is available to signed-in readers without
ACTION_PATH_MAINT. Closing the originating library/Viewer closes the reader;
context loss clears retained guide content rather than retargeting it.

`txtGuideSearch`, `lstPublishedGuides`, `btnRefreshGuides`, `txtPublishedInstructions`,
`txtPublishedObservations`, `lblPublishedGuideSource`, `lblPublishedGuideStatus`
and `btnCloseGuides` provide search, exact-version selection, explicit Refresh,
locked authored/observed text, provenance, availability and Close. Search matches
guide name, tags or exact ID, case-insensitively; D18-COURSE-01 also adds
Subject and displays the existing Name as Title. Each immutable version is a
separate selectable entry; its hidden value binds ID, version and hash, never a
list position or an implicit latest version. Refresh retains that exact selection
only while it remains available and valid. The original guide-ID/numeric-version
display order is superseded by D18-COURSE-01's Subject/Title order; exact ID
and numeric version remain tie-breakers, independently of filesystem order.

Core validates the selected guide and its complete predecessor chain, including
exact prior RecordId/hash and distinct revision identities. Invalid, missing or
cross-warehouse records show unavailable with a reason; reads never repair,
rewrite, create folders or silently choose an older/newer version. Changed bytes
under an already selected version invalidate that selection. Except for the
D18-SEARCH-INPUT-02 local Search presentation, current visibility is checked
on every reader action; hidden step instructions and observations are
withheld with **Hidden by policy** and incomplete-evidence feedback. Author name,
tags and general instructions remain authored metadata, never observed proof.

The reader labels **Authored instruction** and **Observed control** separately,
retains authored step order and original observation order independently, and
identifies exact guide ID/version/hash and source run provenance. It does not
assert **Business outcome** without owning-source evidence; an embedded attempt
or acknowledgement alone remains application not asserted. Original captions
and existing release-provenance labels remain binding. Both text panes are
read-only. Default/minimum/larger/restored geometry follows the guide editor's
900 by 650 default and 760 by 600 minimum, without overlap or clipping.

These discovered read controls implement D18's approved searchable versioned
library under semantic inheritance. They neither change the guide schema nor
replace required guide editing, direct event/action curation, explicit observed-
run selection, How-To/Diagnostic/Compare, expectations, import/export, preferences
or full acceptance. Reading a saved guide's source observations is not evaluation
of another run. No reader action records activity, publishes Events or evaluates.

**4be.5 guide-expectation authoring refinement:** `frmActionPathGuide` adds
`btnGuideExpectedConclusion`, **Expected conclusion**, and
`lblGuideExpectationSummary`. The summary distinguishes **Guide expectation:
None** from the number of explicitly authored expected steps. The existing
900 by 650 default and 760 by 600 minimum remain binding. Source provenance
shares the top area with these controls and stays readable without overlap.

The command reuses Operations' `frmActionPathExpectation` in an explicit
guide-draft scope. Its action is **Use for this guide**, and its help identifies
guide intent. The recording, selected-run evaluation and guide scopes must not
be inferred from each other or share staged definitions accidentally. The
originating guide draft ID, source/selection binding, captured session/warehouse,
current policy and ACTION_PATH_MAINT remain valid for every expectation action.
Opening again for the same valid guide draft reuses the editor; cancelling or
invalidating that guide closes/clears its expectation editor. A changed scope
cannot retain another recording, evaluation or guide's pending steps.

A new guide begins with the existing None definition even if the recorded run
succeeded or contains a captured expectation. The shared registered control/
outcome pickers, 256-step bound, RetryAllowed default True, stable expected StepIds
and terminal-kind rules apply unchanged. Expected-step identities belong to the
expectation definition; they do not replace authored instruction StepIds or
original ActivityIds, and list positions are not identities.

**Use for this guide** validates and stages the definition in the originating
guide draft. Cancel in the expectation editor discards only its pending edits;
it retains the previously staged guide definition. Neither action publishes,
evaluates, logs activity, changes a recording/evaluation expectation or executes
a workflow. Save guide atomically includes the last explicitly staged definition
in that immutable guide version using the existing ExpectedConclusion schema.
Later saves retain exact prior-version links and preserve earlier definitions,
authored instructions and original observations. Cancelling the guide discards
unsaved expectation changes while preserving all published versions. A fresh
guide draft never inherits another draft's definition.

This implements the already approved guide-expectation rule under D18 semantic
inheritance. It changes no schema or comparison semantics. Closed-guide editing,
explicit observed-run selection, guide-bound evaluation, both presentations and
Compare, direct event curation, transfer and full acceptance remain required.

**4be.5 explicit guide-to-run expectation binding:** An operator first selects a
permitted saved recording in Action Paths, then opens Published guides and selects
an exact immutable guide version. `lblGuideObservedRun` identifies the recording
ID and journal version captured by that explicit opening action;
`btnUseGuideForRun`, **Use for selected run**, stages that guide's explicit
ExpectedConclusion for that recording. The existing recording list is the observed-
run selector. The guide's source recording and embedded observations never select
or substitute for the observed run. No selected run means the action is disabled.

The command validates the displayed captured context, journal binding, exact guide
ID/version/hash and current visibility before staging. A changed recording or
journal version invalidates the pending reader action; reopen Published guides
from the intended recording to bind it explicitly. Reusing that explicit entry
updates the displayed binding; passive activation does not silently retarget it.
Browsing or refreshing guide versions does not replace previously staged intent.
Only **Use for selected run** applies another guide. The existing 900 by 650 default
and 760 by 600 minimum retain readable run provenance, status and action controls.

Applying a guide requires ordinary permitted read access, not ACTION_PATH_MAINT.
It closes any pending selected-run expectation edit, clears the displayed previous
evaluation selection, and stages **Guide expectation** with its exact version/hash.
It does not append an evaluation, publish, record activity, execute a task, change
the guide or alter captured observations. **Evaluate** remains a separate explicit
action. A None guide expectation remains None and cannot imply success. Explicit
analysis edits become **This evaluation** and clear the staged guide reference;
changing run/context clears both. Closing the guide browser alone does not discard
the explicitly staged definition.

Core keeps the validated definition and exact guide reference with the existing
selected-run continuity token. It revalidates guide integrity/current permitted
expectation before evaluation commit and saved-result display. Saved guide-bound
results retain the existing schema's Guide reference and match only original
ActivityIds from the explicitly selected journal. Missing, changed, corrupt or
restricted guide evidence cannot be silently replaced by captured intent, a newer
guide or the guide's successful source run. These discovered controls implement
the approved exact-guide/observed-run separation under semantic inheritance; they
do not redefine evaluation semantics or complete How-To/Diagnostic/Compare.

**4be.5 published-guide editing refinement:** The Published guides reader adds
`btnEditPublishedGuide`, **Edit guide**, for the exact selected guide ID/version/hash.
This implements the already approved capability-gated guide editing and immutable
revision contract. It does not require a selected diagnostic recording and never
substitutes that recording, its expectation or its observations for guide content.
Ordinary readers keep their existing read and Use for selected run access; only
ACTION_PATH_MAINT permits opening or saving an authored edit. Core rechecks the
captured session/warehouse, capability, current policy and exact predecessor chain
at entry and each draft action/save. Operations continues to own the modeless UI.

The existing **Action Path guide** editor restores the selected version's name,
ordered tags, general instructions, authored step order/text and stable StepIds,
and explicit ExpectedConclusion with its existing expected-step identities.
Original observation bodies/order, source action identities and SourceRun provenance
remain unchanged. Authored steps and expected steps remain different collections;
reordering or removing authored instructions never rewrites either observations or
an expectation automatically. The source label identifies the exact guide version
being edited and its original provenance. Opening does not generate a new guide
identity, reinterpret source success as a conclusion, evaluate, or publish.

The draft binds to that exact selection in the launching Published guides reader.
Repeated entry for that binding reuses staged edits. Selecting a different guide,
losing the selection's exact integrity, closing its reader/Viewer, or losing the
captured context invalidates/closes that draft and any child expectation editor.
It never retargets pending edits. Current visibility is enforced before exposing
editable content: if any retained authored control, observation or expected step
is restricted, editing is unavailable with a reason. Do not silently remove hidden
content to produce a different revision. A changed policy/capability invalidates
the draft and clears retained content under the existing draft rules.

**Save guide** appends the next immutable version of the same ActionPathId, with
a fresh RecordId and exact predecessor RecordId/hash, preserving surviving authored
and expected StepIds and source provenance. Subsequent saves from this editor append
from its own last successful version. It does not change the reader's selected
version or a separately selected observed run. Opening an older valid version is
allowed; attempting to save where the next version already exists reports a
version conflict and preserves unsaved edits. No overwrite, branch, silent latest
selection or rebase is introduced. Existing size/validation/storage failures also
preserve drafts while their binding remains valid. Cancel discards unsaved edits
and cannot remove a published version.

Existing editor and reader default/minimum sizes, current-policy reads, no activity
recursion, advisory-only behavior and D13 packaged handler gates remain required.
This discovered entry refines D18 under semantic inheritance; it does not authorize
direct-event source fabrication, transfer/import changes, or the pending D8-A and
Event Detail proposals. Direct curation, transfer and broader acceptance remain.

**4be.5 paired How-To/Diagnostic presentation refinement:** The Action Paths
recording library adds `btnViewActionPath`, **View guide and run**. After an
operator explicitly uses a published guide for the selected recording, this
opens one reusable Operations-owned `frmActionPathView`, caption **Action Path
view**. It captures that exact guide ID/version/hash, recording journal binding
and originating library context. No guide is inferred from a successful source
recording or chosen by filename/order. Without a staged guide/run pair the entry
is disabled. A guide with None expectation may still supply authored instructions;
it never supplies an inferred diagnostic conclusion.

`cboActionPathView` offers **How-To**, **Diagnostic**, and **Compare both**.
`txtActionPathHowTo` shows locked authored instructions; `txtActionPathDiagnostic`
shows the separately selected run's original observations and, when explicitly
available for that same pair, its validated saved diagnostic result. How-To shows
the authored pane, Diagnostic the observed/result pane, and Compare both places
them beside each other. Provenance labels distinguish the exact guide from the
observed recording and the guide's source. Authored order and expected comparison
steps are distinct: do not align them by list position or imply that an authored
instruction ran. Matched, missing, extra, failed and unavailable comparison states
retain the existing evaluator's meaning and original observed action identities.

The new view leaves the existing recording library and its observation/result
controls available. It has `lblActionPathPair`, `lblActionPathViewStatus`,
`btnRefreshActionPathView` and `btnCloseActionPathView`. Opening, switching, resizing,
refreshing and closing never evaluate, append records, publish, save preference,
replay a control or change selected intent. Evaluate remains the existing separate
explicit library action. A displayed saved result must identify the exact paired
guide and journal; an unrelated or absent result is not silently selected. Refresh
may display the library's explicitly selected result only after that validation.

At a fresh opening, use the effective personal/warehouse view from the existing
Core preference reader. Switching is local to this view instance; persistence
still requires **Save My Preference** in Settings. Refresh retains the chosen
method and pair while revalidating current policy and evidence. Reopening after
Close reads the saved effective preference again. Unavailable policy never invents
an effective choice or permission. Capture-off diagnostics show the existing
unavailable-evidence notice; historical observations retain their original identity
and current visibility, and disabling future collection never deletes them.

Changed context, recording/journal binding or explicitly staged guide invalidates
the pending view rather than retargeting it. Explicitly reopening establishes the
new pair. Current visibility and exact integrity apply on every view action and
activation; invalid content clears with a reason. Closing the originating library
or Viewer closes the view. Default 960 by 680 and minimum 840 by 600 points retain
readable pair/status/method controls and scrollable text at both sizes, larger,
maximized and restored. These advisory controls are excluded from activity capture
under the existing training-control rule. This names a compatible implementation
of the approved two presentations; it changes no evaluator, storage, authority or
preference-write contract and does not waive remaining curation/transfer/UAT gates.

**4be.4 expectation and evaluation refinement (2026-09-14):** This implements
the approved ordered-step and terminal-result rules above. It adds no workflow
execution, recovery, permission grant, source-identity inference or substitute
for How-To/Diagnostic/Compare. Guide expectations and run/evaluation expectations
use the same definition; their provenance and authoring permissions stay distinct.

An expectation definition has SchemaVersion 1, Steps, TerminalStepId and
TerminalKind. Each step has a nonempty, unique, stable StepId, a registered
ControlId, a registered RequiredOutcome and Boolean RetryAllowed. Steps are
ordered and bounded to 256. Reordering preserves StepId; repeating a ControlId
creates another StepId. A selected terminal references one of those steps and
uses CommandCompleted or SourceEventsApplied. TerminalKind None requires an empty step list
and empty TerminalStepId. It is the default, never an implicit expectation built
from whatever happened to succeed. Reject unknown/duplicate fields, invalid
types, unsupported controls/outcomes, missing terminal steps and oversize input;
there are no user expressions, predicates or executable names.

Operations provides one modeless `frmActionPathExpectation`, caption **Expected
steps and conclusion**. Its `lstExpectedSteps`, `cboExpectedControl`,
`cboExpectedOutcome`, `chkExpectedRetry`, `btnAddExpectedStep`,
`btnRemoveExpectedStep`, `btnExpectedStepUp`, `btnExpectedStepDown`,
`cboTerminalStep`, `cboTerminalKind`, `btnUseExpectation` and `btnCancelExpectation`
edit only that definition. Pickers show fixed registered role/control/outcome
captions; hidden IDs retain the exact definitions. No entered business values,
credentials, backend procedure names or arbitrary text enter the expectation.
The editor captures its originating Viewer/session/warehouse and recording or
selected run; Cancel discards its draft and never invokes a workflow.

Viewer's Events-only `btnRecordingExpectation`, **Expected conclusion**, opens
that editor for the active recording. **Use for this recording** stages a
validated definition in Core under that exact active context/SequenceId; it does
not append an observation, change policy or authorize an action. Stop retains its
immediate freeze behavior, including when no expectation was chosen. New recording
journals use SchemaVersion 2, which adds ExpectedConclusion to the existing
recording envelope. Start/Observation entries contain the None definition; Close
contains the last explicitly staged definition. No schema-1 entry is rewritten.
Readers support both complete schema-1 and schema-2 journals, reject mixed schemas
within one journal, and treat schema 1 as having no captured expectation. All
existing hash-chain, origin, actor, catalog, policy, size and completeness rules
remain binding. An expectation is authored intent, not proof that a step ran.

The selected-run library adds `btnExpectedConclusion`, **Expected conclusion**,
`lblExpectationSummary`, `btnEvaluatePath`, **Evaluate**, and a read-only
`txtPathEvaluation`/`lblEvaluationStatus` result surface. Observations remain
visible and unmodified. A captured expectation is identified as **Captured
expectation**. Editing for analysis stages **This evaluation**; it never changes
the captured definition or an authored guide. A guide supplies its exact immutable
ActionPathId/version/hash, identified as **Guide expectation**. Guide selection,
authoring and both presentations remain required in 4be.5. A signed-in user may
stage an evaluation expectation for any permitted selected run; this creates no
guide and grants no ACTION_PATH_MAINT or underlying workflow capability. Changing
run/context clears staged expectations and previous result selection. Editor and
library controls must fit the supported minimum/resized layouts. These training
authoring/evaluation controls are explicitly catalogued as excluded from user-
activity capture to avoid self-referential workflow evidence; their saved training
records provide their own provenance.

**Evaluation selection continuity:** Before an evaluation is appended, its captured
context, ActionPathId, journal RecordId/version/hash and staged expectation must
still match the library selection that authorized it. A selection or version change
invalidates that pending calculation; do not retarget it or append it under stale
intent. If selection changes after the immutable result was committed, preserve that
file but do not attach its result ID or text to the new selection. Refresh of the
same exact journal binding retains the selected saved result; discovering a newer
version clears that result selection and staged analysis intent. These constraints
implement the existing captured-selection and immutable-evidence rules, without
preventing ordinary activation of another workbook from retaining a valid captured
Viewer context. Saved reads must retain every source reference of a matched terminal
action even when the result is Incomplete. Evaluation and publication-load display
times use the verified UTC value rendered as `yyyy-mm-dd hh:mm:ss UTC`; the original
millisecond UTC wire values and hashes remain unchanged.

Evaluation consumes the selected validated journal and the last successfully,
explicitly loaded Events projection. Core retains that already validated model,
bound to captured context, PublicationId and verified LoadedAtUTC; callers supply
only that descriptor, never a purported authoritative payload. The existing
EVENTS1 identity/load-time fields supply the descriptor without changing their
meaning. A failed explicit Refresh marks retained evidence stale for evaluation;
a successful Refresh replaces it. Sign-out/context loss clears it. An unavailable
descriptor, legacy envelope without compatible evidence, stale load, integrity or
schema failure gives Incomplete evidence. Evaluate never reads a newer publication
behind the user's loaded view, publishes, processes an inbox, or opens canonical
inventory/design workbooks. Publication after a load changes no prior evaluation;
explicit Refresh and another Evaluate are required to observe the newer result.
Current visibility and required capture-policy evidence are checked through their
existing owning policy read boundary, without policy repair or mutation.

Match required steps from left to right against original action ordinals. Use the
earliest eligible occurrence after the preceding match. Different controls are
extra actions, retained visibly. With RetryAllowed=False, the first occurrence of
that ControlId must have the required outcome; a later success cannot erase it.
With RetryAllowed=True, later occurrences may match the required outcome while
earlier failed/mismatching occurrences remain visible. Repeated required steps
need distinct ActivityIds. A confirmed mismatch or missing required action in
complete, eligible capture is Failed; an absent action whose required capture or
visibility cannot be established is Incomplete evidence. Do not infer historical
collection eligibility from a changed current policy. A malformed/unreadable run
is incomplete; a valid cancelled run is Cancelled; interrupted or incomplete
capture cannot satisfy a conclusion. Missing/corrupt/restricted required evidence
takes precedence over a success claim. Matching an expected failure does not by
itself establish a completed terminal command.

CommandCompleted additionally requires the registered owner's positive command-
completion semantics for the matched outcome. Severity, nonempty result text,
DataEffect, handler return or mere submission is not a completion classifier.
Its successful display remains **Command completed; Domain application not
asserted**.

**Discovered UOM/Boxing terminal-map refinement (implemented; isolated candidate verified):**
The existing ADMIN_UOM_ADD, ADMIN_UOM_REMOVE and ADMIN_UOM_RESET owner outcomes
COMPLETED and UNCHANGED are positive command-completion facts for those exact
controls. BOXING_MAKE and BOXING_UNBOX use CONFIRMED only, meaning their owning
processing/refresh command finished; PENDING does not establish that completion.
These mappings must be explicit in the evaluator, alongside existing registered
controls. REQUESTED, DENIED, REJECTED, FAILED and Reset CANCELLED never become
positive completions. The original observations, catalog identity and complete
stopped-run requirements remain binding. Do not classify by severity, data effect,
Boolean return or a source's mere presence. CommandCompleted never asserts that
all Domain sources applied; SourceEventsApplied continues to require the full
exact-reference evidence below. Actual recorded owner actions and the packaged
expectation editor/Evaluate establish eight focused RED failures before the
explicit Core map correction; the isolated candidate then passes 460/460 checks.
This discovered map entry inherits the owner-completion rule above and changes
no owning workflow outcome. Applicable regressions, current release-chain retry
and visible evidence are verified separately in the maintained Plan 022
owner-command-completion result record; comprehensive release acceptance remains open.

SourceEventsApplied checks every exact source reference of the matched
terminal action, including repeated references across other actions. The set must
be nonempty and its owning source must supply supported applied evidence for
every ID. Preserve original Submitted/Unknown observations after later application;
do not rewrite them as applied. A complete, available loaded owner projection
with no relevant exclusions/omissions may show Awaiting published result for
submitted IDs whose application is not yet published, including partial application.
If missing IDs could instead reflect unavailable, restricted or clipped required
coverage, the result is Incomplete evidence. Present complete groups can establish
their own applied evidence despite omission of unrelated groups. Current-state
supplements, another warehouse/sequence, SKU matches, timestamps alone and imported
origin observations never substitute for owning application. Source-specific failure
requires an explicit supported owner result; absence alone is not failure.

Each Evaluate appends a new immutable SchemaVersion-1 RecordKind Evaluation under
the fixed `<ActionPaths warehouse root>\Evaluations` child directory. Core generates
EvaluationId and writes `<EvaluationId>.1.json` atomically with Version 1, the
existing ASCII-escaped UTF-8/final ContentSha256 convention and 1 MiB maximum. There
is no caller-supplied path, overwrite, silent truncation or durable local fallback.
The original journal remains at its existing root. Recording discovery does not
reinterpret evaluation files as journal versions. Failure to save is explicit;
an unsaved calculation must not be presented as a saved diagnostic result.

The result binds ActionPathId, exact closing/selected journal version, RecordId
and hash, SequenceId, recorded actor, evaluating actor/UTC, warehouse/origin,
catalog/package/build, capture and evaluation policy versions, expectation source
and complete definition/hash, and any exact guide ID/version/hash. It retains the
five-state result, fixed reason codes, StepId-to-ActivityId/ordinal matches,
missing/failed/unavailable steps, extra ActivityIds and every terminal source
reference with its supported owner status. Publication provenance includes its
identity/hash/schema/build, publication/load times and relevant coverage. Applied
group evidence retains source/ID, complete-line count/hash and exact contributing
System_Key values without inventing line identities or aggregating unlike units.
Do not serialize raw authority payloads, unknown columns, credentials, paths or
arbitrary exceptions. Re-evaluation uses a new EvaluationId, optionally naming the
previous selected result, and never rewrites its conclusion or evidence. A result
is derived evidence of that observation/version, not a guarantee about current or
future physical state. A read of saved results still applies current visibility;
it cannot disclose observations that a current read would restrict.

**Evaluation wire field names (D18 implementation refinement):** The schema-1
Evaluation object uses `SchemaVersion`, `RecordKind`, `EvaluationId`, `Version`,
`ActionPathId`, `SequenceId`, `JournalVersion`, `JournalRecordId`, `JournalSha256`,
`RecordedByUserId`, `EvaluatedByUserId`, `EvaluatedAtUTC`, `WarehouseId`,
`OriginWarehouseId`, `CatalogVersion`, `PackageSetVersion`, `BuildIdentity`,
`CapturePolicyVersion`, `EvaluationPolicyVersion`, `ExpectationSource`,
`ExpectedConclusion`, `ExpectationSha256`, `Guide`, `PreviousEvaluationId`,
`ResultState`, `ReasonCodes`, `Matches`, `MissingSteps`, `FailedSteps`,
`UnavailableSteps`, `ExtraActivityIds`, `TerminalSources`, and `Publication`,
followed by the final `ContentSha256`. These name the already required evidence;
they add no new authority or success criterion. ExpectationSource is
`No expectation`, `Captured expectation`, `This evaluation`, or `Guide expectation`.
Guide is empty when absent; otherwise it contains exact `ActionPathId`, `Version`
and `ContentSha256`. PreviousEvaluationId is empty when absent. ResultState is
`Concluded`, `Awaiting`, `Failed`, `Cancelled`, or `Incomplete`; the existing
five-state operator wording remains binding.

Matches contain `StepId`, `ActivityId`, `Ordinal`, `ControlId`, and `OutcomeCode`;
missing/failed/unavailable collections contain StepIds, and extras contain original
ActivityIds. Each TerminalSources entry preserves `WarehouseId`, `SourceKind`,
`EventId`, `SubmissionState`, `OwnerStatus`, `LineCount`, `LinesSha256`, and
`SystemKeys`. Supported owner status is `Applied`, `Awaiting`, or `Unavailable`;
unsupported owner-failure evidence remains unavailable, never inferred. Applied
evidence hashes the ASCII-escaped object `{"Lines": [...]}` containing every
original contributing line in its published order. SystemKeys preserves that same
line order, including repeated exact keys. Unavailable/pending sources use zero
lines, an empty hash and no keys; they never borrow another group's evidence.

Publication contains `Availability`, `WarehouseId`, `PublicationId`,
`ContentSha256`, `SchemaVersion`, `PackageSetVersion`, `BuildIdentity`,
`PublishedAtUTC`, `LoadedAtUTC`, `PolicyVersion`, and `Coverage`. Availability is
`Loaded`, `Stale`, or `Unavailable`. Unknown provenance uses empty strings/zero
versions and empty Coverage; it cannot satisfy a conclusion. Retained stale
provenance remains labelled Stale. Coverage is the validated loaded source-coverage
object, never a replacement authority payload. All objects reject unknown or
duplicate fields, invalid types and unsupported values under the existing 1 MiB
bound. Current policy still governs every read. Historical sequence eligibility
uses the saved capture policy: eligible navigation may be recorded during explicit
capture even with ordinary Collect off, exactly as the existing recorder allows.

**Release-provenance read constraint:** BuildIdentity is opaque and
PackageSetVersion identifies package compatibility; inequality alone does not
establish chronological age. A lower supported catalog version can identify an
Older release. Otherwise differing package/build identity is labelled
**Different release/build; relative age unavailable**, retaining the original
observations. This applies D18's truthful provenance/unavailable-evidence rule;
it does not infer that a GUID or package count orders releases.
The journal BuildIdentity belongs to Core's recorder; an observation's
BuildIdentity belongs to its producing Admin or Operations package. Preserve
both owning identities. An attempt and its result must agree on their owning
package/build/catalog; observations share the journal's catalog and package-set
compatibility version, but their build IDs need not equal Core's. This follows
the existing original-observation/owner-provenance rule, not a new build scheme.

- Store versioned records only at
  `<WarehouseRuntimeRoot>\Training\ActionPaths\<WarehouseId>`.
  Record immutable ActionPathId, warehouse/origin, name, version, lifecycle,
  author/time/tags/instructions, method-labelled steps, selected source refs,
  optional SequenceId/expectation/evaluation provenance, schema/package version
  and SHA-256. Use generated IDs, atomic writes, warehouse/schema/hash validation,
  and a 1 MiB per-record bound. No SharePoint dependency or authority rewrite.
- Any signed-in Viewer user may read/search permitted published paths and
  record their own allowed actions when policy enables recording. Core checks
  originating context when appending observations. ACTION_PATH_MAINT is required
  to publish/edit a guide version and export/import a training package; ordinary
  recording does not grant that maintenance capability.
- Save creates an immutable version; guide edits cannot overwrite evidence.
  Export is self-contained versioned JSON with allowlisted training content and
  integrity metadata, excluding secrets, paths and raw authority payloads.
  Import validates schema, hash, bounds and provenance, assigns a new local
  ActionPathId and treats embedded observations solely as origin evidence.
  It never imports inventory or claims the task occurred locally.
  D18-REPLAY-01 adds a separate versioned execution profile and optional transfer
  section with typed training inputs; logs remain redacted. Import never executes
  or provisions. Old guide-only files remain supported and show Execution not configured.
**Guide transfer wire v1 (4be-A implementation refinement):** This specifies the
already approved transfer boundary; it grants no new authority or execution rights.
The Published guides form adds **Export** (`btnExportGuide`) and **Import**
(`btnImportGuide`). Both require ACTION_PATH_MAINT in the captured current context.
Export additionally requires one exact selected, readable guide version. Core
checks current visibility for every retained step, observation and expectation;
restricted content is refused rather than silently removed from an exact version.
Import applies the receiving warehouse's current visibility/capability rules.
An empty destination library must still permit authorized Import.

Operations owns ordinary JSON file selection; cancellation changes no guide,
package or authority data. Eligible attempt/cancel activity retains D18 rules.
Core receives only primitive context/key/path arguments, validates again after
the dialog, and owns transfer validation and atomic writes. Export creates a new
file and refuses an existing destination; it never overwrites a guide, source or
authority file. Import reads the selected file without modifying it and appends
one new local guide. No inventory import, provisioning, snapshot publication, execution,
automatic profile installation or source-policy modification occurs.

| Record | Exact fields / interpretation |
|---|---|
| Transfer v1 | `SchemaVersion=1`, `RecordKind=GuideTransfer`, generated `TransferId`, verified `ExportedAtUTC`, `ExportedByUserId`, `SourceWarehouseId`, `Guide`, final `ContentSha256`. `Guide` is one complete validated schema1/2/3 guide version including its own hash, not a library/history dump. SourceWarehouseId equals that guide's local WarehouseId. |
| Imported guide v2 (legacy) and schema3 (D18-COURSE-01) | Existing guide fields plus `TransferOrigin`. Assign new local ActionPathId/RecordId, Version1, empty predecessor fields, receiving WarehouseId, importing actor/current UTC and current policy version. Preserve authored content, StepIds, expectation, original observations/source-run provenance and OriginWarehouseId. Legacy imported schema2 and native schema1 remain unchanged; new imports and new native guides use schema3, preserving or explicitly leaving Subject unassigned. |
| TransferOrigin | `TransferId`, `TransferSha256`, `SourceWarehouseId`, source guide `ActionPathId`, `Version`, `RecordId`, `ContentSha256`. This identifies the immediate imported artifact; original observation origin remains distinct on re-export. Retain this object unchanged in later local guide edits. |

Use existing ASCII-escaped JSON, trailing SHA-256 over the body, atomic publication
and 1 MiB limits for both transfer and resulting guide. Reject duplicate/unknown
fields, wrong types, unsupported versions, malformed hashes/identities/provenance,
more than 256 guide steps or 512 observations, and invalid nested guide content.
One version is self-contained: the source predecessor is provenance, not a remote
file dependency. Validate observation warehouse identities against retained origin,
never by rewriting them to the importing warehouse. Preserve source captions and
supported older catalog versions. Hashes prove content integrity, not external
authorship or current local workflow success. Do not include raw authority rows,
unknown inventory columns, credential fields, runtime paths or arbitrary files.

Readers/editors support both guide schemas. Imported content is labelled
**Imported origin evidence; not locally observed** with source warehouse and
guide/version/hash. Native and imported authored steps remain separate from the
selected local observed run. Imported observations cannot satisfy local application
proof; use only a fresh permitted local run. Editing appends a local version while
preserving foreign observations and transfer provenance. Repeated explicit imports
create distinct local identities; they never merge or replace guides.

**Reserved executable transfer v2 (shared interface; consumer is 4be-B):** Extend
the transfer envelope with `Execution`, an object empty when absent or containing
exactly `Profile`: one validated execution-profile-v1 record including its hash,
bound to the exported guide's exact identity/version/hash and stable steps. Retain
typed input/redaction/compatibility rules from D18-REPLAY-01. B's explicit import
must rebind a new local profile to the newly imported guide and require local input
compatibility before Run. A's v1 consumer refuses unsupported v2 clearly; it never
silently discards executable content. Guide-only v1 remains supported and has no
configured execution profile. This defines the shared wire before A closes without
moving B's executable-transfer implementation into A.

Protect actual Export/Import handlers with D13 RED/GREEN: exact-version round trip
between generated warehouses, old native reads, imported edit/re-export, long and
multiline authored text, malformed/oversize/unknown/duplicate content, source and
authority non-mutation, cancellation/existing destination, rights/visibility/context
loss, empty destination, native layout and visible foreign-origin labelling.
The new controls also require observation-census accounting under D18; this
refinement does not exempt them from comprehensive coverage.

**Transfer observation refinement (catalog30):** The existing explicit Export and
Import handlers are eligible Command controls `VIEWER_GUIDE_EXPORT` and
`VIEWER_GUIDE_IMPORT`, captions Export/Import, role Viewer, owner
`CORE_GUIDE_TRANSFER`, surface `Operations > Viewer > Published guides`, capability
ACTION_PATH_MAINT. This registers discovered controls under the approved comprehensive
recording rule; it grants no permission, replay adapter or automatic execution.
Older catalog versions retain their original definitions and policy behavior.

One eligible deliberate outer click records REQUESTED (Info/Unknown), then the
owner's fixed outcome: COMPLETED (Info/Changed) only after a new export file or
local guide is committed; CANCELLED (Notice/Unchanged) for file-picker cancellation;
DENIED (Blocked/Unchanged) for lost capability; REJECTED (Warning/Unchanged) for
pre-write validation refusal; FAILED (Error/Unknown) for an uncertain failure.
EventCode is the ControlId plus `_` and the outcome. Only COMPLETED establishes
CommandCompleted for these controls; it never establishes Domain application.
SourceEventRefs are empty. Record no selected paths, package/guide text, entered
values or arbitrary exception messages. Export's Changed effect refers only to
its new package, and Import's only to its new local training record.

Core returns primitive owner outcomes; Operations observes actual form actions.
Direct services, disabled controls, loading, nested entry and automatic rendering
do not invent user actions. Current per-action/per-user policy and explicit
recording eligibility apply. Optional recording failure must preserve the owner's
result and show tracking unavailability separately. Context/policy interruption
cannot fabricate a terminal result or retarget evidence. Existing records remain
immutable. D13 covers actual success/cancel/refusal, suppression, policy/storage
loss, preserved files and explicit recorded/evaluated transfer conclusions.

- Missing/corrupt/cross-warehouse evidence shows unavailable with a reason.
  Older release records retain original captions and show **Older release**;
  imported or stale instructions never claim controls still match. Saved paths
  retain enough sanitized observed controls/outcomes for training, but evaluation
  cannot invent missing application evidence or conceal current policy limits.
  D19 permits archive-first non-authoritative handling, with no deletion tools.

**D13 execution and acceptance:**

Before implementation, establish the current packaged GREEN baseline and create focused
tests through modInventoryViewer.OpenInventoryViewer, actual Viewer Refresh/
selection/Settings/guide/record/compare handlers, frmAdminSettings policy/profile
handlers, and the real Operations/Admin action handlers being tracked. Missing
behavior must fail before implementation; broken fixtures, absent test seams and
compile failures are not behavioral RED. Use generated disposable warehouses.

Require RED/GREEN for coverage by family/control, optional versus required
tracking, policy/capability/context gates, actual versus programmatic actions,
Admin stable identities, sequence/event/outcome correlation, both presentations
and comparison, personal preference restart/isolation, guide save/search/version/
export/import, source non-mutation, tracking-off/failure/overflow/interruption,
stale/corrupt/imported evidence and incomplete diagnostic conclusions. Include
multi-event submissions, repeated exact-key lines, unlike UOMs, local timestamps
under UTC-named columns, asynchronous application, retries, and policy changes.

Completion requires five-package build/explicit compile/initialization, layout
and header checks at default/minimum/maximize/restore, static maintenance with
no unexplained bloat/dynamic-call growth, all current GREEN role/Viewer/export/
launcher/inventory-management/reusable Production regressions, packaged live-role
and full Release 1 chain, saved-workbook restart/binding proof, and visible
operator comparison of How-To and Diagnostic for the same Operations task and
an Admin task, including an incomplete run. Record human acceptance separately.
For 4be-A, also require the approved shared interface and B0 Receiving replay GREEN
under D18-REPLAY-01. Broader replay and Admin result management close in 4be-B;
guide/source non-mutation does not prohibit the explicit runner's authorized owner writes.
Commit/push each completed subslice; approve any further contract change before
its implementation. No operational workbook modification or NAS rollout is
authorized merely by approving this specification.

### D19 -- Admin Event Projection Control and Archive-First Retention (R1 Locked)

**Decision:** `AdminViewerEventLoggingEnabled` is a warehouse-scoped Config
setting, default `True`, controlling only whether eligible non-inventory Admin
tool activity is included in the Viewer Events projection. It never suppresses
canonical processor events, security/audit entries, inventory/design changes,
authorization failures, or required operational evidence. The Admin Settings
surface must state that this is a Viewer-noise control, not an audit switch.

Release 1 retention is archive-first and disabled by default. An
`ADMIN_MAINT` Data Lifecycle tool may inspect counts/size/age and create a
hashed, manifest-backed archive package for selected derived Viewer snapshots,
Action Path versions, and other explicitly non-authoritative collected data.
No automatic or manual R1 tool may delete, compact, rewrite, or silently
truncate canonical inventory/event/design/config/auth authority. A future
canonical retention policy requires its own approved duration, legal hold,
restore, verification, and destructive-action contract. Archive operations are
audited and must preserve unknown user columns where applicable.

### D20 -- Save Feedback and Notification Ownership (R1 Locked)

**Decision:** invSys will not modify Windows notification policy, registry-wide
toast settings, NAS-client notification settings, or global Office settings as
a product behavior. Before changing feedback, D13 diagnosis must distinguish
an invSys `MsgBox`/form/status message from an operating-system or sync-client
notification. invSys-owned routine save-success feedback may be replaced by a
bounded form/status surface; errors, confirmations, and required warnings stay
explicit. External notifications are documented with their detected owner and
left under the workstation administrator's control.

---
## Progress Tracking (v4.11)
**Legend:** `[ ]` not started, `[x]` complete

### Release 1 Milestones
- [x] Phase 1 complete: Foundation
- [x] Phase 2 complete: Event Processing
- [x] Phase 3 complete: Role UI
- [x] Phase 4 complete: Admin Tooling
- [ ] Phase 5 complete: Multi-Warehouse Sync
- [ ] Phase 6 complete: User Systems and XLAM Hardening
- [ ] Phase 7 complete: Polish and Release

### Key Architecture Deliverables
- [x] Core.ItemSearch module implemented (shared normalization/query/filter logic)
- [x] Shared Core item-search form implemented with role-aware columns and filters
- [x] Processor idempotency verified with duplicate-event test
- [x] Schema self-heal validation verified across required workbooks

---
## Executive Summary
### Purpose
This document provides a single, coherent, Codex AI-ready specification for the invSys retcon project. It converts a legacy VBA inventory management application into a modern, event-sourced, multi-warehouse system. Release 1 is the only shippable specification.

### Key Architectural Principles
1. **Event Sourcing:** All domain state changes happen via inbox/outbox event streams.
2. **Offline-First:** Each warehouse operates autonomously on LAN; SharePoint is a convenience layer.
3. **Clear Boundaries:** Core (orchestration) / Domain (writes) / Role (UI) separation.
4. **Idempotent Processing:** Crash-safe, restart-safe event application.
5. **VBA-First:** R1 runtime is 100% VBA; external runtimes are out of scope.
6. **Stable Entity Identity:** Durable inventory entities use immutable
   system-wide `System_Key`; worksheet position and business labels are not
   identity.

### System Capabilities
- Multi-warehouse inventory tracking (receiving, shipping, production).
- Offline-capable operations with eventual consistency.
- Role-based access control with capability enforcement.
- Event-driven architecture with processor-based batch application.
- Greenfield managed schemas with extensible headers and rebuildable
  projections; no old-business-inventory import.

**Advisory-only global visibility:** The central aggregator's global snapshot is advisory only. Each warehouse's `WHx.invSys.Data.Inventory.xlsb` remains the only authoritative inventory store for that warehouse.

### Technology Stack (Release 1)
**Core System:**
- **Platform:** Microsoft Excel 2016+ (Windows)
- **Language:** VBA (Visual Basic for Applications)
- **Persistence:** Excel workbooks (.xlsb, .xlsm, .xlam)
- **Distribution:** SharePoint Online document library (team library)
- **Scheduling:** Windows Task Scheduler (opens Excel, runs VBA macros)
- **Version Control:** Git (via VBA source export scripts)

**No runtime dependencies:** R1 requires only Excel + SharePoint.

---
## Architecture Decisions
### D1 -- One Write Model Everywhere: Inbox/Outbox + Processor
**Decision:** All domain state changes happen by **appending events** into an **inbox** (and/or publishing **outbox** events). A **processor** is the only component that applies events to authoritative data stores.

**Rationale:**
- Enforces single-writer pattern (processor only)
- Enables offline operation (append-only inboxes do not block)
- Provides audit trail and idempotency
- Crash-safe: unapplied events remain in inbox

**VBA Implementation Details:**
```text
RULE: Each station writes to its OWN inbox file (e.g., invSys.Inbox.Receiving.S1.xlsb).
Processor reads ALL station inboxes sequentially in a single warehouse run.
This avoids VBA file-locking conflicts when multiple stations append simultaneously.
```

**SharePoint Sync Strategy:**
```text
RULE: Outbox files are written atomically to local disk, then copied to SharePoint
team library when online. HQ Aggregator copies outbox files to a local temp
folder before reading to avoid corruption from incomplete syncs.
```

---
### D2 -- Multi-Warehouse, LAN-First, SharePoint as Convenience Layer
**Decision:** Each warehouse has **local authoritative Excel workbooks** (inventory and optionally designs) and can operate when internet is down. Warehouses **publish outbox workbooks** (and periodic snapshot workbooks) to a **SharePoint team document library** when online. HQ aggregates events and produces a **global snapshot workbook** for cross-warehouse visibility.

**Visibility rule:** Global totals are advisory only. Cross-warehouse views must never be treated as more authoritative than the local warehouse store that produced them.

**Conflict Resolution:**
```text
RULE: Global snapshot aggregation is last-write-wins by AppliedAtUTC. Conflicts
are logged but not blocked. Each warehouse's authoritative store remains
independent; global snapshot is advisory only for cross-warehouse visibility.

Example: If WH1 and WH2 both receive SKU-123 at 10:05 AM, HQ snapshot shows both
transactions with their respective AppliedAtUTC timestamps. No merge/
reconciliation is performed.
```

**Consistency Model:**
- **Warehouse-local:** Strongly consistent (single processor per warehouse)
- **Cross-warehouse:** Eventually consistent (via periodic sync)
- **Global snapshot:** Point-in-time consistent (rebuilt from warehouse snapshots)

**Operational guarantees by deployment scope:**

| Scope | Consistency guarantee | Processor ownership | Snapshot freshness expectation |
|---|---|---|---|
| One-account local | Strong, single writer in one Excel/account context | Same account/session | Immediate or operator-triggered |
| LAN warehouse | Strong within warehouse, processor serialized by lock | Designated warehouse PC/session | Minutes |
| LAN + WAN | Strong local, eventually consistent cross-warehouse | One processor lane per warehouse | Hours / shift depending on connectivity |
| Central aggregation | Advisory only; global totals are not authoritative | HQ aggregator / scheduled Excel session | Per publish/sync cycle |

**LAN + WAN warehouse hub note (v4.8):** For Release 1, the preferred LAN + WAN model is a **single authoritative warehouse hub on a NAS**, with WAN stations acting as **relay-first event sources** rather than live editors of canonical warehouse workbooks over the internet.

**Operational interpretation:**
- WAN is **eventually consistent by design**. Remote stations may feel "live" only in advanced deployments such as VPN-to-LAN, and that is not the primary Phase 6 proving path.
- A Synology `DS920+` or equivalent NAS is the **authoritative file host** for its warehouse. It stores the canonical warehouse runtime, including `WHx.invSys.Data.Inventory.xlsb`, `WHx.invSys.Auth.xlsb`, `WHx.invSys.Config.xlsb`, `WHx.invSys.Snapshot.Inventory.xlsb`, and the warehouse inbox/outbox workbooks.
- The NAS is **not** the processor host. One designated Windows/Excel PC on that warehouse LAN remains the single processor lane and reads/writes the warehouse runtime over SMB.
- **SharePoint remains the WAN relay for R1.** Remote WAN stations publish event bundles and sync artifacts through the existing SharePoint path rather than becoming direct internet-connected editors of the canonical warehouse `.xlsb` files.
- LAN stations may work directly against the warehouse hub; WAN stations publish into the same warehouse processor lane on next sync. Totals reconcile because the processor is still the sole writer to the authoritative warehouse store.
- Internet connectivity is optional for warehouse availability. The non-negotiable availability guarantee is that a warehouse continues operating on **LAN + NAS + one processor PC** even when WAN/internet is unavailable.

---
### D-NAS -- Three-Layer Warehouse Connection Model
**Decision:** Runtime warehouse access is a three-layer connection model owned by Core and shared by the role modules inside `invSys.Operations.xlam` and by `invSys.Admin.xlam`:
1. **NAS / Windows credential layer:** establishes the current Windows/Excel session's SMB access to a warehouse root such as `\\100.84.136.19\invSysWH1`.
2. **Warehouse target layer:** selects the active warehouse runtime root, config workbook, auth workbook, inbox roots, processor identity, and HQ publication context.
3. **invSys user layer:** signs in the operator against the selected warehouse's auth workbook and enforces role/capability access.

**Rationale:**
- Receiving, Shipping, and Production operators may not have `invSys.Admin.xlam` loaded, so Admin cannot be the only place where NAS access is established. The Operations ribbon must expose the normal operator connection and sign-in path.
- A valid NAS login does not identify the invSys operator; it only proves the Excel session can reach the files.
- A valid invSys user login is scoped to a selected warehouse target and must be validated against that target's auth workbook.
- A local fallback such as `C:\invSys\WH1` must not silently override a deliberately selected NAS/server warehouse.

**Resolver priority rule:**
```text
RULE: Runtime resolution must prefer explicit and remembered operator intent over local defaults.

Priority:
1. Current in-session warehouse target override
2. Remembered warehouse target from the current Office/Windows profile
3. Remembered warehouse scan roots / NAS roots that still contain valid config/auth workbooks
4. Open workbook-local or active runtime config, when explicitly selected or unambiguous
5. Default local development root such as C:\invSys\WH1

If a higher-priority NAS/server target is unreachable, Operations/Admin must surface
a clear connect/reconnect prompt. They must not silently fall back to a local
warehouse with the same or similar WarehouseId.
```

**Operational rule:** Core owns the shared NAS connection UI/API, remembered warehouse target, current user state, and runtime resolver. Admin may expose richer management forms, but the shared Operations ribbon must expose enough UI for Receiving/Shipping/Production operators to connect to a NAS/server root, select a warehouse target, and sign in as an invSys user. The Admin ribbon mirrors the same Core-owned live warehouse selector and selection callback; selecting a target from either ribbon invalidates and refreshes both displays.

**Operator sign-in workflow:** `invSys.Operations.xlam` must allow a normal operator to work without loading `invSys.Admin.xlam`:
1. **Server Sign In** on the Operations ribbon revalidates the remembered/current warehouse storage target and refreshes visible server status. It does not open the warehouse storage credential/selection form in normal Receiving, Shipping, or Production workflows unless Windows has no usable credential for the saved server root, or this Windows profile has no remembered NAS root at all.
2. Storage credential/selection UI normally belongs in Admin/setup or Runtime Context troubleshooting. The first-use exception is an explicit Operations **Server Sign In** click with no remembered NAS root: it opens the same Core-owned connection form so a non-Admin operator can **Scan Roots**, select a discovered authorized UNC root, provide Windows/NAS credentials, connect, then select one validated warehouse runtime. A manually entered root is fallback only when Windows has no discoverable server/share. The form persists only the successful current-profile root/target through the existing Core API; it does not grant an invSys role, create or repair a warehouse, change another target, or treat a Windows/NAS identity as an invSys user. **Send To** remains available for an intentional later target change, and **invSys Sign In** remains separate. This is storage authority only.
3. **invSys Sign In** authenticates the operator as an invSys user against the selected warehouse auth workbook. If no live server session and usable target are selected, invSys Sign In tells the operator to use Server Sign In and select storage first; it must not revive a remembered target or show NAS credentials as an invSys login.
4. Ribbon labels show both server state (`Server: Connected ...` / `Server: Not connected`) and user state (`invSys Sign In` / `invSys Sign Out`). Windows, Office, and NAS account names must not be displayed as the invSys user.
5. **invSys Sign Out** clears only the invSys user session/capability cache. It retains the current NAS/server session so another invSys user can authenticate without reconnecting Windows storage.
6. **Server Sign Out** first clears the invSys user session, then clears the current warehouse target and disconnects the Windows SMB session established for that server root. Server and invSys controls return to their signed-out labels, server status changes immediately to `Server: Not connected`, and all capability-gated operator controls remain disabled until Server Sign In, warehouse selection, and invSys Sign In succeed again.
7. Operations write/send buttons require an allowed warehouse target, a signed-in invSys user, and the required capability. Admin remains the authority for creating invSys users and assigning capabilities, but Operations sign-in must not require Admin to be loaded.
8. A generated warehouse created before computer-name station identity may retain
   `S1` as a legacy placeholder. After, and only after, the submitted invSys
   secret validates for the exact user, Core may idempotently transition that
   same user's effective active `S1` capability rows to the selected station
   when the selected station exactly equals the current Windows computer name
   and `S1` remains configured in that warehouse. The transition preserves
   capability, warehouse scope, and validity dates; it does not overwrite any
   existing current-station row, does not override a current-station deny, and
   does not invent a capability absent from the user's effective `S1` scope.
   Authorization continues against exact current-station rows; `S1` is not a
   runtime wildcard or permanent alias.

**Procedure contract:** The binding VBA API, resolver behavior, ribbon callback rules, credential handling rules, and Phase 6 D-NAS tests are maintained in `D-NAS_Procedure_Contract.md`. This architecture section defines the model; the procedure contract defines the implementation surface.

---
### D3 -- Clear Ownership Boundaries
**Decision:**
- **Core:** Authorization gate, orchestration, config, lock manager, processor runner, shared utilities, NAS connection/session handling, warehouse target selection, current-user state, and runtime resolver
- **Domain XLAMs:** All writes to authoritative data stores + domain invariants
- **Operations XLAM:** Receiving, Production, and Shipping UI + event creation only; the three roles remain separate internal modules/forms
- **Admin XLAM:** Orchestration console only (invokes Core + domain routines; does not write domain tables directly)

**D-NAS implementation boundary:** Core-owned NAS connection, warehouse target, current-user, and capability-gate procedures must follow `D-NAS_Procedure_Contract.md`. Operations role modules and Admin consume that Core API; they must not implement independent NAS credential prompts, warehouse target resolvers, current-user caches, or direct capability checks.

**Packaging clarification:** Receiving, Production, and Shipping are packaged together in `invSys.Operations.xlam` per D12. Packaging them together does not permit one role module to mutate another role's local workflow state or bypass its event-creation contract.

**Boundary clarification:**
```text
RULE: `invSys.Inventory.Domain.xlam` is a domain engine. It contains code,
invariants, schema definitions, validators, and projection builders. It is NOT
an authoritative data store. All live inventory state is persisted in
`WHx.invSys.Data.Inventory.xlsb`, never inside the XLAM itself.

RULE: Operator workbooks own their local workflow/staging tables
(`ReceivedTally`, shipping staging, production staging, local workflow logs).
These are ephemeral work surfaces. They are not synced or aggregated as domain
truth. The domain only sees what the operator explicitly submits as an inbox
event.
```

**Clarification on Domain Reads:**
```text
RULE: Domain XLAMs expose READ-ONLY query functions (e.g., GetOnHandQty, GetBOM,
ListDesigns). Admin XLAM and Operations role modules may call these for UI display. WRITE
operations go through Core.Orchestrate only.

Example:
- OK: Admin calls InventoryDomain.GetOnHandQty(SKU) to display current inventory
- NO: Admin directly writes to tblInventoryLog (forbidden)
- OK: Admin calls Core.Orchestrate("ADJUST_INVENTORY", payload) (creates event in inbox)
```

**Inventory UI query clarification (Slice4be discovered blocker, 2026-09-30):**
The read-only rule includes the resolver and workbook lifetime used by a query.
Opening Production or populating an Inventory picker must not create an authority
store, ensure or repair its schema, remove blank rows or columns, unprotect its
sheets, refresh or recalculate it, or save it. Core's Inventory quantity,
location-balance, picker and available-entity query bridges must resolve an
existing source for the selected target without entering the write/create path.
They retain their existing result shapes and Domain query semantics.

A query may read a supplied workbook or reuse an already-open exact source;
it must not change its contents, protection, saved/dirty state or ownership, and
must not close that caller-owned workbook. A workbook opened solely for the
query opens read-only with external-link updating disabled and closes without
saving on success or failure. An unavailable source returns the existing
unavailable/empty result; it must not create a replacement store, borrow an
unrelated open warehouse, or invoke schema repair as a fallback. Explicit
write/bootstrap/processor operations retain their separately authorized paths.
This clarifies D3 and D9/D10; it grants no write-on-read exception and does not
replace the existing snapshot contract for operator read-model refreshes.

The protecting D13 evidence must use the packaged public Production launcher
and retain authority byte hashes from before launch through dismissal/reopen.
Supplemental query tests must protect nonempty results, unknown columns and
exact `System_Key` values, temporary-read cleanup, caller-owned dirty workbooks,
and the missing-store case. Resetting the preservation baseline after a query
is not a valid repair. Close observations and their acceptance remain separate.

---
### D4 -- Forms Strategy (Shared Search Form + Role Profiles)
**Decision:** Item search uses one runtime-built Core form, `frmItemSearch`, with role-aware profiles for Receiving, Shipping, Production, and Admin. The caller supplies the role profile; Core owns the shared form, normalization, query, filtering, and dynamic event wiring. Role packages must not carry empty role-named search forms or unused dynamic-form templates.

**Rationale:** Receiving, Shipping, Production, and Admin need different search priorities and defaults (vendor/PO focus vs available-to-pick focus vs BOM/WIP focus vs full diagnostics), but the Release 1 layouts are produced from one shared runtime builder. Role-aware profiles provide the required behavioral differences without retaining empty copied form shells or synchronizing duplicate designers.

**UI layout note (v4.8):** For complex VBA userforms, prefer the combined method of **Windows API resize plus Andy Pope's anchor-based layout**. The form receives native corner/edge drag resize behavior via Windows API, while controls resize or reposition declaratively through anchors (`Left`, `Top`, `Right`, `Bottom`) rather than per-form coordinate math. This is the preferred future pattern for Admin and other complex forms, and should be reused instead of introducing new one-off resize logic.

**Implementation Rules:**
```text
RULE: Core.ItemSearch contains:
  - Search normalization (trim, case normalization, synonym mapping)
  - Index query logic for tblItemSearchIndex (Scripting.Dictionary lookups)
  - Role-aware filtering (for example: RECEIVING includes expected receipts,
    SHIPPING defaults to available inventory, PRODUCTION includes BOM links/WIP)
  - The single runtime-built frmItemSearch and its dynamic event wiring

RULE: Each role module contains:
  - A role-profile selection for the shared item-search form
  - Role-specific entry-point behavior; business search rules and shared form
    event wiring stay in Core.ItemSearch

RULE: Empty role-named search forms and unused dynamic-form-template shells are
not Release 1 components and must not be packaged.

RULE: Packaging multiple role modules in invSys.Operations.xlam does not merge
their forms, staging state, event payloads, or capability requirements.
```

**Form Ownership Matrix:**
| Component | Receiving | Shipping | Production | Admin |
|---|---|---|---|---|
| `Core.ItemSearch` (module) | Shared | Shared | Shared | Shared |
| `frmItemSearch` (runtime-built Core form) | Shared profile | Shared profile | Shared profile | Shared profile |

---
### D5 -- Core.Config Contract (R1 Locked)
**Decision:** `WHx.invSys.Config.xlsb` is the single authoritative config source in R1 (no workbook-local overrides).

**Rules:**
- Precedence is fixed: `tblStationConfig` -> `tblWarehouseConfig` -> hardcoded defaults.
- Config is strongly typed and schema-validated at load; required missing keys fail validation.
- The `Core.Config` read API is read-only in R1 with explicit `Load`/`Reload`
  support. It must not create, repair, format, dirty, or save configuration while
  reading. Missing optional fields resolve to defaults in memory; missing required
  fields/identity fail validation. Explicit Generate Warehouse/station provisioning
  remains the separate authorized setup path.
- Missing optional keys use defaults and log warnings.
- Missing required keys or missing workbook fails closed for write operations.

**Public API Contract:**
- `Load(Optional whId, Optional stId) As Boolean`
- `Get(key) As Variant`
- `GetRequired(key) As Variant`
- `TryGet(key, ByRef outVal) As Boolean`
- `Reload() As Boolean`
- `Validate() As String`
- `GetWarehouseId() As String`, `GetStationId() As String`

**Approved 2026-09-06 -- configuration command service (Slice 4be D5 prerequisite):**
The user approved separating read access from a headless, authorized Core
configuration-write service, with Admin remaining UI/orchestration. This replaces
the proposed Admin-owned profile writer; it does not approve the separate D18
Action Path replacement proposal.

- `Core.modConfigCommands` owns ordinary configuration mutation. Its scalar
  `UpdateConfigValue` command requires an active invSys sign-in, current allowed
  warehouse target, and `ADMIN_MAINT`, checked at the command boundary even when
  an Admin form has already checked. An explicit expected warehouse/station must
  match that session target; a stale form must not redirect its save. The writer
  uses the target's exact ConfigPath, never ActiveWorkbook or an arbitrary cached
  workbook. It rejects identity-key changes, unknown keys, invalid values,
  missing/ambiguous target rows, locked/read-only or unrelated dirty workbooks,
  before writing. Managed headers are resolved by normalized name; unknown
  columns and other rows are preserved. Successful persistence refreshes the
  read cache; a failed save never reports success.
- Existing `modConfig.UpdateConfigValue` may remain as a compatibility entry
  forwarding directly to that command, with no independent mutation or bypass.
  New Admin Settings calls use the command service directly. These are typed
  calls through existing declared project references, not new Application.Run
  dispatch. Cross-package arguments/results remain primitives.
- The accepted Production UOM worksheet publication remains available to
  `PROD_POST` (or `ADMIN_MAINT`) through a separate validated UOM command. That
  command may change only the three declared UOM catalog/version settings after
  complete catalog validation, in one save. It cannot authorize a Production
  user to change arbitrary configuration. Admin UOM add/remove/reset retains its
  `ADMIN_MAINT` boundary. Existing UOM validation and version behavior remain.
- Profile persistence for a later approved Event Detail implementation uses
  this Core command ownership; no profile schema or Action Path model is newly
  approved by this D5 correction.
- D13 begins with packaged RED for direct unauthorized mutation, stale captured
  Settings context, and read-side schema mutation; GREEN must exercise the real
  Settings save handler, authorized/denied scalar and UOM routes, exact target
  binding, typed validation, read-only/reopen behavior, unknown-column preservation,
  and byte-for-byte read non-mutation. Generation, current Settings/UOM, packaged
  compile, layout, maintenance, live-role and full-chain regressions remain gates.

---
### D6 -- Locking Runtime Rules (R1 Locked)
**Decision:** Processor lock behavior is standardized across warehouses.

**Rules:**
- Lock order is always `INVENTORY` then `DESIGNS` (only when required).
- Heartbeat updates every 30 seconds while lock is held.
- `ExpiresAtUTC` is `Now + 3 minutes`, extended on heartbeat.
- If batch lock hold exceeds 2 minutes, log warning and tune batch size.
- Break-lock requires `ADMIN_MAINT` and an audit reason.

---
### D7 -- Poison Handling and Reissue (R1 Locked)
**Decision:** Poison rows are immutable audit history.

**Rules:**
- Failed rows are marked `POISON` with `ErrorCode`, `ErrorMessage`, `RetryCount`, `FailedAtUTC`.
- Admin reissue creates a new event row with a new `EventID`.
- Reissue links with `ParentEventId = <original EventID>`.
- Original poison row is never edited back to `NEW`.

---
### D8 -- Capability Enforcement and Audit (R1 Locked)
**Decision:** Core is the sole authorization authority for posting and processor actions.

**Rules:**
- Role UI gating is advisory; Core gate is authoritative.
- Gate decisions log: request/event id, user, capability, warehouse, station, result, timestamp, source.
- Capability cache uses TTL; if cache expires and cannot refresh, write operations fail closed.
- If TTL expires mid-processor-run, finish current run with current cache and refresh before next run.

**D8-A -- Auth read/provisioning separation (approved 2026-09-24):**
This is the operative runtime contract approved by the user. The Shipping access-interruption
test found that an ordinary permission check recreates a missing Auth workbook
through `modAuth.LoadAuth` -> `ResolveAuthWorkbook` ->
`modRuntimeWorkbooks.OpenOrCreateAuthWorkbookRuntime`. Shipping rejects the new
mutation, but the permission read also creates authority. D5's explicit read-only
rule governs Config, not Auth; the Phase 6 checked acceptance entry for Config/Auth
auto-bootstrap does not distinguish ordinary reads from explicit provisioning.
Removing ordinary Auth bootstrap is authorized by this explicit decision rather
than a Plan-only inference or treating the new test expectation as authority.

Ordinary Auth Load/Reload, sign-in reads and capability refreshes must
open and validate only the existing Auth workbook belonging to the selected trusted
warehouse. They must not create directories/workbooks, seed users or capabilities,
repair schema, format, dirty or save Auth authority. A missing, unreadable or invalid
Auth source must fail the attempted read/refresh closed; it must not fall back to
another warehouse or an arbitrary open lookalike. Existing D8 cache/processor-run
rules remain unchanged. Explicit Admin Generate Warehouse/Create Warehouse and
authorized station provisioning retain their separate creation/setup paths.
The Phase 6 auto-bootstrap entry is narrowed to those explicit setup
paths; this decision does not authorize recovery of lost credentials or inventory.

D13 must first prove the ordinary packaged caller's creation/repair failure,
then protect missing/invalid/unreadable Auth, exact target selection, unchanged
healthy bytes and unknown columns, denied mutation, explicit provisioning and
existing sign-in/capability/processor behavior. Shipping's stopped-owner probes
alone cannot establish that broader Core acceptance. Approval authorizes test-first
implementation; it does not turn the existing failures into passing evidence.

Users & Roles read-path follow-up, 2026-10-12: D8-A also governs the form's
ordinary Refresh and user-selection reads. Packaged RED (103 pass/8 expected
fail) proves writable opening, dirtying and invalid-schema maintenance. The
scoped correction passes 111 checks, retains the existing 82-check Auth suite
and explicit Save/Deactivate/Delete behavior, and changes only the Admin form.
This implements the approved separation; it does not settle the distinct write
authorization review or establish action-recording acceptance. Visible GREEN
retains 111 checks and shows the readable refusal; existing form clipping remains
open. Code receipt: `tests/integration/plan022_slice4be_admin_auth_read_results.md`.

**D8-USERS-01 — Users & Roles write authority (APPROVED,2026-10-12):**
The user explicitly approved this decision on2026-10-12. The command correction
is implemented and automatically qualified below; broader form/recording
acceptance remains separate.
The packaged write diagnostic retains111 existing checks and adds28 fixture/
measurement checks. Create/Update, Deactivate and Delete each persist after
sign-out, a change to Reader, and a change to another warehouse's Admin session,
although Core denies ADMIN_MAINT for the original warehouse in all nine cases.
The form directly opens/mutates/saves its selected Auth workbook. D8 names Core
authorization for posting/processor actions; the D8-A follow-up explicitly leaves
this separate write review unresolved. Diagnostic139 is not authorization GREEN.

Headless Core commands own these three Auth mutations; Admin retains
the existing form, staging, Delete confirmation and result presentation. Core must
check the live invSys user/session generation, warehouse/station and ADMIN_MAINT
against the context captured when the form opened, immediately before mutation
(after any confirmation). Sign-out, user/session/target change or lost capability
refuses the write. Reopen the form under the intended authorized warehouse; do
not silently rebind a stale form or substitute a Windows/Office identity.

The selected Auth path must equal the captured trusted target's exact Auth path;
typed/discovered paths and user scope fields are not authority to select another
write target. Preserve existing user/capability field semantics and unknown columns.
Reject missing/invalid/read-only authority and unrelated dirty borrowed workbooks
before mutation; never save unrelated edits. Normal user commands do not create
or repair Auth schema. This explicitly replaces the form's current write/opener
schema-ensure path; approved Generate Warehouse and station provisioning remain
separate. Borrowed workbook ownership, ordinary read behavior and headless
processor authorization stay unchanged. Failed persistence never reports success
or claims unproved rollback. No credentials/account payloads enter activity or logs.

Approval authorizes D13, not acceptance: first require denied writes through the
real packaged form handlers and direct Core boundary; then prove authorized writes,
post-confirmation context loss, exact target, dirty/read-only/missing/invalid Auth,
unknown columns, read/provisioning regressions and truthful results. Use typed calls
and primitive envelopes. New recording controls/results remain a later D18 step.
Plan022 and the controls catalog track this approved decision; no acceptance is claimed.

Implementation checkpoint,2026-10-12: actual-handler RED139/9 -> GREEN148 ->
expanded GREEN250 -> visible/data GREEN259 retains all earlier checks on
`validation-admin-users-authority-01`. Direct Core denial, stale cached grants,
confirmation-time sign-out, borrowed ownership, cancelled saves, unknown columns,
dates and fresh saved new-user scope pass. Four captures show the complete refusal;
ordinary modal launch and existing form clipping remain open. Five cold/instrumented
compiles, smoke86, chain32/live-role48/Create15, preservation and delayed native
audits pass. The chain closes without intervention. No Users recording ID or4be-A
acceptance is introduced; the code Auth-write receipt records the exact scope.

---
### D8-CREATE-01 — Create New Warehouse interactive authority (APPROVED,2026-10-13)

**Approved 4be-A guide-author onboarding, November 24, 2026.** Justin (justinwj)
approved proposal commit `52184a4` in conversation with the following requirements.
Implementation, packaged qualification and human acceptance are separate gates.
When an authorized administrator creates a warehouse with its initial Admin account,
Create Warehouse requires entry and confirmation of that account's invSys PIN
in masked fields before creating the destination. Core uses the existing
credential writer during explicit bootstrap. The source administrator
and destination account retain their distinct identities under D8-CREATE-01.
The two existing bootstrap roles remain the defaults. The new warehouse's
authorized signed-in administrator can explicitly grant or revoke the existing
`ACTION_PATH_MAINT` capability through Users & Roles for the selected
user, warehouse and station under D8-USERS-01. Omitted intent in an older six-choice
call preserves the exact existing grant. Core rechecks current administrative
authority at Save. Preserve other users, credentials, capability rows and scopes.
Authoring, protected edits and transfer retain their separate capability checks.
Ordinary reading keeps its existing permissions.

Validate both entries against existing credential rules and equality at the form
and typed Core boundary before destination creation. Clear transient fields on
completion and cancellation. Exclude both values from activity, saved drafts,
setup instructions, errors, reports, logs, test arguments in evidence, input
traces and captures. A credential-write failure must fail Create and follow
existing rollback/recovery. Any new partial-creation policy requires an owner
decision. Preserve source identity, existing credential format, current grants
and existing warehouse credentials.

Justin approved scoped recovery for a failed initial Admin write on November 24.
Create may remove only files and empty directories it can prove that attempt
created. Preserve pre-existing directories and their contents. A verified
cleanup permits ordinary retry. If cleanup or ownership is uncertain, report
failure and keep the incomplete destination ineligible for publication.

D13 starts with actual packaged-handler RED on unchanged packages. In a new
Training warehouse verify ordinary Create, destination Sign In, pre-grant
refusal, exact grant, Author/Edit/Transfer, revocation and cold reopen. Exercise
invalid/mismatched entry, cancel, writer failure, stale authority, warehouse
and station changes, both legacy grant states and unrelated-data preservation.
Revocation takes effect on an open form's next guarded flush, protected edit,
Save or transfer. Failed flush refuses dependent actions. Dirty Cancel/X discard
without WriteText or publication. Retain exact draft, source and StepId binding.
Use disposable private inputs and verify success/error redaction. Qualify
isolated packages, five compiles, lifecycle, restart, preservation and applicable
regressions. Record visible operator review and Justin's acceptance separately.

The user approved the revised contract below on2026-10-13, including reopened
publication, source authorization, post-confirmation checks and redaction.

Packaged diagnostic,2026-10-13: the real Admin Ribbon opens Create Warehouse
under a signed-in Admin. After sign-out, its actual Create handler still saves
a new runtime and reports completion (45 PASS/2 expected FAIL). Local creation,
Operational/Training purpose, duplicate/invalid/cancel refusal, exact generated
Receiving opening, initial publication and publication retry retain their checks.
See code `tests/integration/plan022_slice4be_admin_create_owner_results.md`.

The station-setup contract already requires a signed-in invSys administrator
with ADMIN_MAINT for Create New Warehouse. D8-A preserves explicit provisioning;
D8-USERS-01 settles Users writes only. The following captured-form/write-boundary
resolution is now approved for D13 implementation:

- Headless Core commands authorize interactive local creation and each initial
  publication/retry against the live invSys session/user generation and source
  warehouse/station captured when the Create form opened. Check ADMIN_MAINT
  against that **captured source warehouse**, never against the creation
  destination, which has no Auth store yet. Run the check **after any confirmation,
  immediately before mutation**. Sign-out, session/user/target change or lost
  capability refuses the next write. No Windows/Office identity or local user-ID
  hint substitutes for the invSys session. Never silently rebind a stale form.
- New warehouse fields select a creation destination, not an existing authority
  to impersonate. Preserve Operational/Training choice, Windows write permission,
  duplicate refusal, separate authorized headless bootstrap/station setup and
  captured generated Receiving workbook behavior. No existing Auth store is
  required at the new destination before explicit provisioning.
- Local bootstrap and publication are separate confirmed results. A failed or
  denied publish never undoes or hides successful local creation; retry never
  bootstraps again. Refusal claims no unproved rollback of earlier effects.
- Reopening under a newly authorized session exposes an explicit **Publish
  Existing Warehouse** action in the Create Warehouse form. The operator selects
  the existing local runtime and publication destination. Core resolves and
  validates that runtime and its saved warehouse identity read-only, binds the
  publish-only request to that exact runtime, and authorizes against the newly
  captured source context using the same rules above. Publish uses the saved
  warehouse identity, not new-warehouse entry fields or the discarded form's
  `mLocalBootstrapComplete`. Missing/invalid runtime refuses publication without
  creation or repair. This path publishes the existing initial artifacts only;
  it never re-bootstraps or rewrites local Config/Auth/inventory. Ordinary Create
  still rejects duplicates and never switches implicitly to publication.
- Admin retains form validation and presentation; Core owns authorization.
  Use direct typed calls within a project and declared primitive/serialized
  result envelopes at cross-XLAM boundaries. No credentials, entered paths or
  field values enter action recordings, activity, or logs, including diagnostics
  from downstream provisioning/publication helpers. Use fixed safe outcomes;
  do not forward raw error/report text into those channels. D18 observations
  remain a subsequent coverage step.

D13 first protects stale-form creation and publication/retry through packaged
handlers and direct Core commands. Retain the existing45 passing checks; add
RED for successful publish-only recovery after closing/reopening under a new
authorized session, duplicate Create refusal, missing/invalid existing runtime,
source-vs-destination authorization, lost rights/context (including after any
confirmation), no identity substitution, partial-result preservation and redaction
across recording/activity/logs. Verify zero bootstrap calls and unchanged local
Config/Auth/inventory during reopened publication; preserve authorized headless
provisioning. The initial45/2 diagnostic proved sign-out before Create only.
Implementation evidence records expanded RED63/23 and diagnostic-sink RED106/4
-> focused GREEN110 on create-authority-03. Purpose/layout36, five reviewed captures,
recording80, smoke86, chain32/live48/Create15 and compile/static/preservation gates
pass with normal native closure. See `plan022_slice4be_admin_create_owner_results.md`
for exact scope and exclusions. This qualifies D8-CREATE-01, not4be-A acceptance;
its subsequent recording/guide qualification is recorded under D18 Create Warehouse recording.

---
### D8-TESTER-01 — Tester Setup authority and disposable ownership (APPROVED,2026-10-13)

The user explicitly approved this contract on2026-10-13 Pacific, including all
six tightened identity, yield, outcome, open-file, conflict and phase requirements.
Approval authorizes D13 implementation, not acceptance; do not request it again.

The interactive owner is scoped-qualified on unpromoted tester-owner-08;
Controls1.578 and Plan022 track its evidence and the unchanged legacy headless
offline-publication discrepancy. Full4be-A/Release1 acceptance remains open.
The code receipt `plan022_slice4be_admin_tester_owner_results.md` holds the focused
RED/GREEN evidence. No Tester recording ID or replay eligibility is added here.

Packaged diagnostic,2026-10-13 Pacific:25 PASS/4 expected FAIL on unchanged
create-recording-02. The actual Delete Generated handler deletes a disposable
canary after sign-out, loss of Admin rights, switching warehouses and sign-out
during confirmation. A recognized filename is sufficient; generated ownership is
not checked. At that pre-change checkpoint, source audit found Setup provisioning/
seeding an entered existing runtime without a captured-source write boundary;
Setup was not yet runtime-proven.
See code `plan022_slice4be_admin_tester_owner_results.md` for scope and exclusions.
D8-A preserves station provisioning; D8-CREATE-01 does not settle these separate
interactive writes or cleanup eligibility. Approved resolution:

- Headless Core commands own interactive Setup and Delete Generated. Capture the
  live source invSys session/user generation, warehouse/station and workbook at
  form opening. Recheck source ADMIN_MAINT, exact target scope and ownership (or
  empty-destination eligibility before reservation) before each write phase and
  after yields: this includes Setup reservation, provisioning,
  rename, seed and publication, and cleanup deletion, post-cleanup verification
  and receipt finalization. Verification is read-only; lost authority/scope refuses
  further work and prevents a cleanup-success claim or receipt removal. No
  Windows/Office identity, entered destination or local user hint substitutes;
  stale forms never rebind. Admin retains input, confirmation and presentation;
  use typed calls and primitive/serialized cross-package envelopes.
- A yield is any return from cleanup confirmation, folder/container selection or
  resolve-container dialogs, other modal/modeless prompts or popups, DoEvents/event
  pumping, or an asynchronous/external wait that permits user/session/target changes.
  Recheck immediately on return, before further work, even if the selection is
  unchanged. This defines coverage for reachable sites; it adds no new dialog or
  container-combination feature.
- Setup creates an isolated disposable environment in an empty destination or
  resumes only an environment with verified Core provisioning ownership. Before any
  artifact write, Core durably reserves that destination with a versioned ownership
  receipt bound to its exact root, warehouse/station and allowlisted local/published
  artifacts, plus the provisioning Core session's source warehouse, user identity
  and user/session generation. This immutable creator provenance is not form
  ownership or a reusable authorization grant. Reopen/resume/delete requires fresh
  Core authorization against the receipt's recorded source warehouse using the
  current captured session/station, whose source warehouse must match the receipt.
  A different Admin must pass that source authority; destination Admin rights or
  possession of the receipt cannot substitute.
  Preserve partial ownership as work progresses. Without a valid matching receipt,
  Setup refuses conflicting, nonempty or already-published destinations outright;
  it never adopts/repairs an unmarked runtime or overwrites foreign files. A
  TEST/TESTER name proves no ownership. Existing authorized headless fixture
  provisioning remains a separate explicit path; it grants no interactive authority. This receipt does
  not designate D18 Training purpose or qualify a runtime for replay.
- Before reservation/resume or writing, Setup refuses a destination whose Config,
  resolved workbook/container, or any workbook it would write is already open in
  Excel outside the current Core command, whether clean or dirty. It never takes
  ownership of, closes or saves a borrowed workbook. Workbooks created/opened by
  this authorized command retain their explicit owner lifecycle. Recheck after
  each yield; nested/resolved destinations inherit this guard.
- Delete requires the matching receipt, exact validated targets and explicit
  confirmation. This replaces name-based cleanup eligibility. Reopened forms may
  clean a prior complete or partial generated environment under a newly captured
  authorized source session. Refuse missing/invalid/ambiguous ownership, paths
  escaping the captured roots, and any candidate artifact open in Excel; do not
  close/save borrowed workbooks. Delete only owned allowlisted artifacts and empty
  owned directories, preserving unknown files and unrelated columns/data. Keep
  sufficient ownership state for an honest retry after partial failure; remove the
  receipt only after confirmed cleanup. Never claim rollback or full success for
  unconfirmed effects. Legacy unmarked environments are not automatically adopted.
- Setup/deletion, container-resolution/combination, nested-container and stale-path
  ambiguity results, including refusal and partial results, use fixed outcomes.
  Container resolution grants no adoption or overwrite authority; unresolved scope
  refuses the operation. Apply the same treatment to optional later D18 observations.
  Form feedback uses fixed messages too; never forward raw nested/downstream reports.
  Credentials, entered paths/field values and raw downstream reports are excluded
  from activity and logs. Ordinary read/inspection performs no provisioning, repair
  or save. Preserve accepted Create/Seed/Receiving workflows and captured sources.

Approval authorizes D13 implementation, not acceptance. Expand packaged RED for
Setup, direct Core refusal, creator-generation binding and different-Admin source
authorization, every reachable yield/phase above, empty/owned/foreign/already-published
targets, partial/reopened cleanup, Setup/Delete open/dirty-file refusal, exact
containment, unknown-file preservation and fixed/redacted container/path results.
Map actual reachable yield sites to tests; identify absent sites as inapplicable,
not covered. A changed verification scope must preserve the receipt and avoid success.
Retain authorized provisioning, Cancel and independent owner-result evidence;
require focused GREEN and applicable regression gates before D18 recording coverage.
Implementation is authorized within this contract. No new recording control ID or
4be-A acceptance is implied; D18-REPLAY-01 and early B0 boundaries remain unchanged.

---
### D8-INV-01 — Add/Edit Inventory interactive authority and System_Key identity (APPROVED,2026-10-15)

The user explicitly approved the tightened proposal in docs98f63d7 on2026-10-15
Pacific, within Plan0224be-A. **This decision is operative and authorizes D13
test-first implementation, not acceptance.** Approval includes modal replacement
refusal, zero-quantity protecting tests without editing D14, and the required
cohort-bound Config diagnosis artifact. D14 already prohibits runtime/display/
payload `ROW`; retaining it is not an approved compatibility option.

**Catalog implementation refinement approved,2026-10-16:** plan all catalog
fields before mutation, perform one joint authority/input check, write the whole
synchronous batch without intervening yields, recheck, save, then confirm. Refuse
already-open workbooks with unsaved changes. Report saved-but-unconfirmed output
as a partial result; do not claim success or unproved rollback. The user requires
focused GREEN before any build or deployment. Packaged-action and remaining
acceptance gates still apply. This refines the approved implementation sequence
and changes no catalog business policy or identity rule.

**Observed problem and limits:** on unchanged source1c9bff87, the actual
`btnAdminAddInventoryItem` -> `RibbonOnActionAdmin` -> `Add_InventoryItem` ->
modal `mBtnOK_Click` diagnostic completes35 PASS/10 FAIL, without a harness
exception. Two authorized controls and the signed-out action each persist one
new exact entity at the submitted quantity, independently cold-read without a
diagnostic save. Two create payloads contain `ROW`; all five forms display it.
The other-warehouse Admin case does not mutate inventory. A replacement-session
case captures another workbook and persists a create; the rule expiring that
session is now approved below, but was not assumed by the earlier diagnostic.
Auth bytes remain unchanged; Config bytes change from the first authorized
control onward, with cause and semantic significance unresolved. These45 checks
are an Add-entry diagnostic, not an Edit/Delete/worksheet matrix or proof of
unrelated worksheet mutation. Exact evidence and provenance are in code
`tests/integration/plan022_slice4be_admin_inventory_entry_results.md`.

**Approved contract:**

1. **Captured interactive command.** Admin captures the original saved operator
   workbook before Config/Auth/catalog/source inspection can activate another
   workbook. Core captures an opaque transient interactive context bound to that
   exact workbook, source warehouse/station, signed-in invSys user/session
   generation and trusted Config/Auth/runtime identities. Source resolution and
   ADMIN_MAINT refer to that captured source. No ActiveWorkbook, saved user-ID,
   Windows/Office identity, selected destination or other warehouse's Admin can
   substitute. Invalid/missing/closed bindings refuse; the form never retargets.
   Ordinary inspection follows D5/D8-A and cannot provision or repair authority.
   Diagnose the observed Config byte change before classifying or changing it;
   a byte mismatch alone does not establish an unauthorized semantic mutation.
2. **One recheck schedule.** Immediately before every mutation, and immediately
   after each yield before further work, Core rechecks live ADMIN_MAINT, captured
   session/source continuity and the selected catalog/entity/table inputs together.
   The closed yield list is: form return; UOM, edit-reason or custom-field prompts;
   file/folder/connection/source/table pickers or inspection dialogs; confirmation
   and result dialogs; event pumping; and external/asynchronous waits. Map actual
   reachable sites to tests; do not count absent sites as coverage. This applies
   before catalog, inbox/event, quantity, retirement, staging/result or save writes,
   including automatic provisioning side effects. Sign-out, replacement session,
   user/station/warehouse change, lost capability or an observed invalid source
   expires the context. Changed trusted-source feed/root/Config binding requires
   reopening or refusal; restoring it cannot revive an expired context. Authorized
   in-command writes do not themselves expire the command's own verified results.
   For modal Add/Edit/Delete, this same schedule revalidates the captured catalog
   source, the selected catalog record when applicable, and any resolved affected
   entity set. An externally changed/deleted/replaced catalog source or selection,
   or a changed/replaced affected entity, refuses the pending action. Never silently
   reload and use a replacement, including a replacement under the same Item Code.
   Modal Add checks the captured catalog source even before an existing entity is
   selected or a new entity exists. Reopening with a fresh context is required to
   use a changed/replaced source or selection; switching back cannot revive it.
3. **Owning boundaries and separate headless path.** Admin retains controls,
   input/confirmation and presentation; Core owns interactive authorization and
   command coordination; Inventory Domain retains canonical application through
   events and its processor. Keep Core/Domain headless, typed calls within each
   project and declared primitive/serialized cross-XLAM envelopes. Preserve explicit
   provisioned headless/fixture authorization separately. A headless-capable queue
   helper's provisioned-user check cannot authorize a stale interactive form.
   D8's existing processor-run cache/TTL rule remains; recheck the interactive
   command on processor return before any later command phase or write.
4. **Identity and existing business scope.** Remove `ROW` from this runtime path's
   managed headers, display, payloads, validation and compatibility signatures;
   update callers rather than translating legacy rows. Generate System_Key once
   at the owning creation boundary and preserve it thereafter. Catalog selection
   and worksheet EDIT remain exact Item Code/SKU choices; catalog identity is not
   a physical entity key. Quantity/retirement events must resolve and revalidate
   their exact affected System_Key set before queueing. Preserve the existing
   all-active-entities retirement contract, required reasons, catalog history,
   non-counted modes, Condition, shared custom values by key and unknown columns.
   No new entity-allocation, conversion, catalog or bulk-delete policy is approved:
   an ambiguous quantity target refuses rather than inventing allocation. Keep
   greenfield Admin-created inventory; no migration or ROW-to-key mapping.
   The D13 assertions below protect existing zero-quantity creation. This decision
   authorizes no edit to D14's locked quantity wording.
5. **Worksheet ownership and joint preflight.** Create/Upload operate only on the
   captured saved operator workbook and exact selected invSys staging table.
   Refuse trusted authority, canonical inventory, published snapshots or foreign
   workbook overlap; never close/save a borrowed authority workbook or redirect
   structure changes. Keep worksheet catalog staging free of physical System_Key
   and ROW headers. Validate every pending row before the first authoritative
   write, and revalidate selected rows, resolved exact entities and source/session
   together on the schedule in item2. A changed/deleted/replaced table, invalid
   pending row or changed source cannot become a successful partial selection.
   Preserve unknown columns and skip only independently confirmed successful rows.
6. **Honest partial result and retry.** Preauthorization failure persists no new
   command output. Authority loss stops further writes, including cleanup and
   worksheet status/save writes. A failure after a confirmed earlier write reports
   the known partial outcome; it never claims atomic rollback or full success.
   Retain exact command/event/entity identifiers and confirmed/pending results in
   the existing authorized result/receipt boundary until reconciliation or confirmed
   cleanup. If no result could be durably recorded before authority loss, explicitly
   report that limitation; do not claim a durable receipt exists. Freshly authorized
   retry must reconcile already queued/applied events by their exact identities
   before resubmission, including when a worksheet result save failed, and must not
   duplicate a create or adjustment. A batch count alone is not saved application
   proof. Cancellation, queue success, exact saved application and publication
   remain distinct outcomes. No new general receipt store or cross-package object
   contract is implicitly authorized by this decision.

**D13 implementation and acceptance gates:** retain the45 diagnostic check
identities and expand RED before product edits through actual Ribbon/modal OK,
Edit/Delete and worksheet Create/Upload handlers, plus direct Core refusal tests.
Cover signed-out stale hints, other-warehouse Admin, replacement session, role/
capability loss, every reachable yield and write phase, changed/restored source
feed, workbook/table replacement and forbidden overlap. Modal Add/Edit/Delete
must additionally cover changed/replaced catalog sources/selections and affected
entities after each reachable yield, including same-Item-Code replacements; assert
refusal without retargeting or mutation. Modal Add includes source replacement
before its new entity exists. Authorized and denied controls require exact
independent persisted results. Explicitly assert zero-quantity creation remains
accepted through both the modal Add and worksheet ADD handlers, with its active
entity and exact saved quantity preserved; do not narrow it to positive-only
creation. This protects D14's existing explicit zero-quantity behavior and is not
an instruction to edit the earlier workbench wording. Also cover non-counted
creates, multi-entity same-SKU edits/retirement, unknown/custom-column preservation,
read-only/dirty borrowed workbooks, cancellation, partial application and failed
result saves/retry.

**Required Config diagnosis artifact:** maintain a written `Config diagnosis`
section in code `tests/integration/plan022_slice4be_admin_inventory_entry_results.md`
for each RED cohort. It must name that RED's exact product-source and test commits,
controller/worker IDs, observed Config/Auth preservation results, diagnostic evidence
and either an established cause with supporting evidence or an explicit unresolved
status with the remaining questions and next diagnostic. Keep values redacted and
inspection read-only. Evidence from a different source commit must be identified
as a separate comparison, never substituted for the RED cohort's diagnosis.
The artifact is a required D13 review deliverable alongside focused GREEN; passing
GREEN cannot silently close an unresolved Config finding or weaken inspection
guards. Carry unresolved status forward explicitly until cause/required correction
is independently established and verified.

Keep headless authorization, accepted Create/Seed/Receiving and Release1 workflows.
Require focused GREEN, relevant regression/layout/recording/guidance gates, five
cold compiles, regenerated static evidence and nonregressing growth/call metrics.
Approval authorizes this test-first implementation, not4be-A acceptance, new D18
ControlIds/replay adapters, package promotion or historical inventory import.

---
### D8-INV-CONFIG-01 — Inventory inbox preparation preserves Config formatting (APPROVED,2026-10-21)

**Approved with interactive catalog-only completion included.** The2026-10-21 packaged Upload diagnostic
traces Config worksheet/style changes to inbox preparation's `FormatConfigSurface`
call. Suppressing that call in an unsaved diagnostic package removes those changes;
the remaining two header-format references resolve to byte-identical format records.
This is an approved owning-behavior change, separate from D18's observation-only work.

**Approved scope:** add a distinct Core entry point,
`modConfig.EnsureStationInboxWithoutFormatting`, for the interactive branch of
`modAdmin.AddInventoryItemForWarehouse`. Its two callers are modal Add through
`frmAddInventoryItem.mBtnOK_Click` -> `modAdmin.Add_InventoryItem` and worksheet ADD through
`frmAddInventoryItem.mBtnUploadInventoryTable_Click` ->
`modAdmin.ApplyInventoryWorksheetRecordForWarehouse`. Include their authorized
retries and all three inbox roles. Also switch
`modAdminInventoryCreate.CompleteCatalogItem` when `interactiveContext` is not empty:
modal Edit reaches it through `SetInventoryQuantityForWarehouse`
-> `CreateFirstInventoryEntityForCatalogItemAdmin` when giving quantity to a
catalog-only item. Under approved D8-INV-EDIT-02, interactive worksheet EDIT stays
in Core's durable receipt sequence; only its authorized CREATE phase additionally
uses the no-formatting entry for all three inbox roles. A missing or expired interactive context must
not turn an interactive request into a headless fallback.

Preserve the signatures, defaults, formatting and save behavior of
`EnsureStationInbox`, `EnsureStationInboxForAutomation` and
`EnsureStationInboxPackedForAutomation`. Keep `modAdmin.EnsureDemoStationInboxes`
unchanged for its retained callers. The following retain the existing formatting
path, including when invoked from an inventory workflow:

- Separately authorized headless `modAdmin.AddInventoryItemForWarehouse`.
- Separately authorized headless `modAdminInventoryCreate.CompleteCatalogItem`
  (`interactiveContext` empty).
- Seed/repair: `frmSeedInventory.RepairStationInboxes`,
  `modAdminInventorySeed.EnsureDemoStationInboxes` and
  `modAdmin.SeedDemoInventoryForWarehouse` via `modAdmin.EnsureDemoStationInboxes`.
- Inventory retirement: `modInventoryRetirementCommands.RetireActiveEntities`.
- Tester provisioning: `modTesterProvisioning.SetupTesterStation`.
- Warehouse Bootstrap: `modWarehouseBootstrap.BootstrapWarehouseLocal`.
- Retire migration: `modWarehouseRetire.EnsureMigrationInboxReadyRetire`.

**New-path preservation and saves:** do not auto-fit columns, force row fonts or
apply other Config presentation formatting. Preserve effective formatting and
unknown user columns. Save Config only when this invocation actually changes
permitted schema, defaults or warehouse/station configuration. Already-correct
values must not be rewritten; inbox-only work is not a Config change. With no
Config change, perform no Config save, preserve its file bytes and leave no new
unsaved Config edits. Track actual permitted changes, not merely `Workbook.Saved`.
Keep existing permitted inbox work and D8-INV-01 authority, source, ownership and
yield checks; this grants no new repair/write authority or exception for borrowed,
dirty or read-only workbooks. Core stays headless; use typed calls and primitive
arguments at the declared boundaries.

**D13:** before implementation, use actual packaged modal Add and worksheet Upload
handlers, plus modal Edit and worksheet EDIT giving quantity to catalog-only
items, to show changed custom widths/fonts and unnecessary Config saves when
configuration is already correct. GREEN must prove unchanged presentation, zero
Config saves and identical Config bytes in that case, including retries; separately
prove permitted missing configuration persists correctly without reformatting.
Retain owning Inventory results and authority/receipt regressions. Add a retained-
caller regression matrix against the unchanged baseline: exercise the formatting
call sites above and both automation wrappers, verify auto-fit/header-bold behavior
and unchanged semantic outputs, using packaged operator handlers where available.
Source call-site checks supplement this runtime proof; they cannot replace it.

For necessary Config saves, diagnosis remains strict: a changed header-format
reference is serialization-only only if its exact referenced format bytes match
and every other changed part is independently explained. No serialization exception
applies to the no-change/no-save case. The diagnostic override is not production
GREEN. No new control ID or replay adapter. Approval authorizes D13 implementation,
not acceptance.

### D8-INV-EDIT-01 — Durable worksheet EDIT receipts (APPROVED,2026-10-19)

The user approved this decision with the four tightenings below: one confirmed
Inventory save before queueing, event-ID application proof, Inventory-only storage,
and reciprocal operator-row/receipt binding. Approval authorizes D13 implementation,
not acceptance; prior controller closure/native qualification precedes new Excel tests.

**Problem:** D8-INV-01 items5–6 require independent imported-row confirmation and
exact retry reconciliation. Worksheet EDIT currently skips an `IMPORTED` label
without verification. Quantity events prove adjustments, but do not prove the
catalog fields/reason submitted with an EDIT; catalog-only edits have no inventory
event. Current catalog values and human edit history are not exact command receipts.

**Approved decision:** introduce one narrowly scoped receipt table,
`tblInventoryEditReceipts`, in the captured canonical Inventory workbook. This is
an explicit extension to D8-INV-01's prohibition on implicitly adding a general
receipt store. It covers interactive worksheet EDIT only, not a general command
ledger, Action Path evidence, or a replacement for Domain inventory events.
Modal Edit remains unchanged; it already has live confirmation.

- Core authorizes and coordinates; Inventory Domain owns the stored receipts.
  Use typed calls and primitive/serialized envelopes. Retain D8-INV-01's live
  source/session/input rechecks before writes and after every listed yield.
- Core generates one immutable command ID, distinct from `System_Key`. Bind it
  to the exact source warehouse/station/user, Item Code, submitted catalog/custom
  values, reason and quantity intent. Retain exact planned quantity-event and
  entity identities when needed. A fingerprint alone is not application proof.
- Save the prepared command reference in the existing operator result boundary
  before canonical application. The staging row's command ID must match the
  receipt's command ID, source and bound inputs; verify the binding in both
  directions. A mismatch in either direction refuses the run.
  A single save of the captured Inventory workbook holds the catalog change,
  its catalog-phase receipt and, when required, the planned quantity-event ID
  stored in that receipt. Independently confirm this save before queueing.
  If queueing then fails, retry resumes only the quantity phase under that same
  event ID; it does not repeat the saved catalog application. Record catalog
  and quantity outcomes separately. Catalog-only/no-op quantity outcomes
  do not fabricate inventory events or physical entities.
  Receipt identity, input binding and planned identities are immutable; confirmed
  phases advance only on saved proof. R1 performs no automatic receipt pruning.
- A fresh session may reconcile only the receipt's original source/user with
  current ADMIN_MAINT. Confirm catalog application from its saved receipt and any
  quantity application by the planned event ID against `tblAppliedEvents` and
  `tblInventoryLog`, including its bound entity and intended effect. Payload
  equality is not application proof: `FindExact` matches payload text and skips
  APPLIED rows. Queue checks detect only pending events; two edits with identical
  payloads retain distinct event identities and cannot confirm each other. Never infer
  past application from current quantity or recalculate a new adjustment for an
  already-applied command. Resume only an unchanged, verified pending plan; a
  changed binding/input or ambiguous result refuses without resubmission.
- Skip an imported EDIT only after that independent confirmation. Missing, forged,
  changed, duplicate or wrong-action receipts refuse the whole pending selection
  before canonical writes. Preserve original identifiers and report the unresolved
  result. Do not invent receipts for earlier unproved EDIT labels.
- The owning explicit EDIT command may initialize only this absent receipt table
  after full preflight and authority checks. Inspection/preflight never creates it;
  an existing malformed table refuses. No Config/Auth repair, historical inventory
  conversion, borrowed-workbook save or unrelated schema repair is authorized.
  Resolve required headers by name and preserve unknown columns. User-submitted
  catalog/custom fields cannot create, overwrite or remove command receipts.
- `tblInventoryEditReceipts` is private to the canonical Inventory workbook.
  Exclude it from published snapshots, role workbooks, D8-AGG-01 and D17 aggregation.
  Its presence or absence never authorizes repair, migration or schema validation
  of another store.
- Authority loss stops all further writes, including receipt/status cleanup. Keep
  known partial outcomes and disclose any unconfirmed durability. A lost result
  save cannot cause a duplicate catalog application or quantity event on retry.

**D13 implementation gate:** retain the qualified baseline RED and expand it before
implementation. Tests must retain actual Upload controls and cover
genuine/forged/relabeled receipts,
catalog-only and no-op edits, altered inputs, duplicate/missing receipt identities,
failed catalog/receipt/operator saves, authority loss and fresh-session retry.
Cover failed queueing after the single confirmed Inventory save, unchanged event
identity on quantity-only retry, identical-payload/different-event separation,
both directions of row/receipt mismatch, and snapshot/role/aggregation exclusion.
Independent persisted checks must prove one catalog application and at most the
one intended quantity event, preserving exact entity identity and custom columns.
Existing accepted Add/Create, headless, Operations and Release1 gates still apply;
approval does not close4be-A or add a recording ControlId/replay adapter.

### D8-INV-EDIT-02 — Worksheet catalog-only completion and receipt routing (APPROVED,2026-11-03)

**Approved by the user in chat,2026-11-03**, following the
[review recommendation](https://github.com/soetrain/invSys_docs/pull/3#issuecomment-6612066530).
The review itself was not approval; the user's explicit approval authorizes D13
implementation, not merging, promotion or acceptance. D8-INV-CONFIG-01 explicitly includes
worksheet EDIT giving quantity to a catalog-only item, but its earlier wording incorrectly described
that action as reaching Admin `CompleteCatalogItem`. Interactive worksheet EDIT
now enters Core `modInventoryEditCommands`; its receipt planner requires an
existing entity. Packaged RED16/3 reaches the Upload handler but creates no entity
and cannot confirm IMPORTED. This decision resolves the routing conflict without
bypassing D8-INV-EDIT-01's durable receipt contract.

1. Preserve the approved explicit completion: an existing active catalog item,
   positive submitted quantity, required reason and no managed entity for that
   exact item may create its first entity. Retired or ambiguous entity histories
   do not qualify. Whole-selection preflight refuses conflicting completion rows
   for the same item before canonical writes.
2. Extend the existing private EDIT receipt with a `CREATE` quantity intent.
   The Admin creation boundary generates its fresh `System_Key`; Core binds it,
   the planned `INVENTORY_CREATE` event, command, source/user and exact inputs.
   Preserve reciprocal staging-reference/receipt binding without adding a
   `System_Key` worksheet header. One confirmed Inventory save holds the catalog
   change, receipt and planned identities before queueing. Once bound, identities
   never change on retry; missing or unprovable identity state refuses rather
   than regenerating an identity or inventing a receipt.
3. A fresh authorized retry resumes only the incomplete quantity phase. Prove
   application by that exact event in `tblAppliedEvents`/`tblInventoryLog`, including
   the bound new key and intended creation effect. Pending-queue inspection is
   separate; payload equality, present quantity or a batch count cannot prove it.
   Recheck absence of an intervening entity before dispatch; preserve and report
   any saved catalog phase if later completion is refused or unconfirmed.
4. Amend D8-INV-CONFIG-01's caller description: modal completion retains Admin
   `CompleteCatalogItem`; worksheet completion remains in Core's EDIT receipt
   sequence. Only its authorized `CREATE` phase additionally calls
   `EnsureStationInboxWithoutFormatting` for the three inbox roles, with the same
   captured-context/yield and ownership checks. Its permitted Config preparation
   is the narrow D8-INV-CONFIG-01 exception to EDIT's no-repair rule; ordinary
   EDIT/preflight gains no repair authority. Preserve zero saves/identical bytes
   when unchanged, presentation/unknown columns when changes are required, and
   all retained formatting callers. Modal Edit remains outside worksheet receipts.
5. D13 must expand the actual Upload RED before implementation: positive completion,
   invalid/retired/conflicting selections, source/session changes, failed saves,
   failed queue/application/result saves and reopened retry. Prove one catalog
   application and at most one exact creation, immutable bound identities, honest
   partial results, independent receipt proof and Config preservation. Retain
   existing EDIT/ADD/headless regressions and private-receipt exclusions.

No new receipt store, capability, recording ControlId, replay adapter, historical
inventory import, automatic repair or 4be-A acceptance is authorized by this decision.
This decision amends the earlier caller description while retaining both completion
and durable receipt requirements. Reconcile an already-applied creation before
testing for an intervening entity; its own created entity must not defeat retry.
Expanded D13 also covers lost identity bindings, queued-but-unapplied versus
applied-but-unreported outcomes, and retained NONE/NOOP/ADJUST receipt validation.

---
### D9 -- Operator Read Models and Refresh Contract (R1 Locked)
**Decision:** Operator-facing inventory tables are read models refreshed from published or local warehouse snapshots. They are not authoritative write targets.

**Rules:**
```text
RULE: Operator read model tables (for example, the visible `invSys` table in an
operator workbook) are refreshed by snapshot copy/import only.

RULE: Refresh must not modify local workflow/staging tables such as
`ReceivedTally`, shipping staging, production staging, or workbook-local logs.

RULE: R1 default refresh trigger is manual. Optional on-open refresh is allowed
only when explicitly enabled (for example via `FF_AutoSnapshot = true`).

RULE: Missing or stale snapshots do NOT block inbox event posting. The operator
may continue working against cached/local state, but the workbook must expose
that staleness visibly.
```

**Required metadata exposed on operator read models:**
- `LastRefreshUTC`
- `SnapshotId`
- `SourceType` (`LOCAL`, `SHAREPOINT`, `CACHED`)
- `IsStale`

---
### D10 -- Inventory Command/Read Split (R1 Locked)
**Decision:** Inventory uses one write path and many rebuildable read models.

**Rules:**
```text
RULE: All inventory writes flow through inbox events + processor application to
`tblInventoryLog` / `tblAppliedEvents` in `WHx.invSys.Data.Inventory.xlsb`.

RULE: Detailed `tblInventoryEntities` plus aggregate `tblSkuBalance` and
`tblLocationBalance` projections are derived views only. They may be dropped
and rebuilt at any time from the event log and applied-event ledger without
data loss. Detailed entity rows preserve `System_Key`; aggregate rows group by
their declared SKU/Location dimensions.

RULE: If a projection conflicts with the event log, the event log wins.
Operator-facing inventory views must be regenerated from authoritative log state.
```

---
### D11 -- Shipping System Inventory Boundary and A+B Event Loop (R1 Locked)
**Decision:** Shipping system inventory display has one hard boundary: `NAS Inv` is the server/read-model value produced by the transaction loop. Local actions queue or stage transaction events, the processor applies those events to the server inventory log/read model, and users fetch that updated read model back into the role UI. `NAS Inv` must not be overwritten, reduced, inflated, or repaired by local Shipments math, Box Maker math, `Projected Inv` overlays, sent overlays, or `Locked` reservation display.

**Projected Inv rule:**
```text
Projected Inv = NAS Inv - active Shipments list quantity for the same package System_Key and BOM version
```

`Projected Inv` is a local display calculator only. It does not write to `invSys`, does not repair `NAS Inv`, and does not use sent overlays, backend fallback inventory, local `invSys.TOTAL INV`, or reservation totals as its base.

**Locked rule:** `Locked` is a reservation/floor guard. It can prevent over-ordering and show inventory reserved by active shipment rows, but it never changes `NAS Inv`.

**A+B event loop model:**
```text
A = immediate local/UI staging, validation feedback, reservation rows, and SHIPMENTS lock quantity.
B = queued backend/server event processing and read-model catch-up.
```

A may predict local availability and reserve inventory for the operator experience. A must also queue/log the transaction for server processing. B applies those queued events to the server inventory log/read model, and role UIs fetch the resulting values back from that read model. B is the only authority for NAS inventory, but the UI may show explicit pending/local state while the A-to-B-to-fetch loop is incomplete. The Shipping system must display backend/read-model inventory as `NAS Inv` until B publishes new values.

**Shipping system display rules:**
- `NAS Inv` comes from the loaded shippables/read-model value only.
- `Projected Inv` subtracts the current active Shipments list quantity from `NAS Inv`.
- Pending/sent projected overlays must not drive Shipments form display.
- Local `invSys.TOTAL INV` must not be mutated by shipment Add, To Shipments, Remove, or Shipments Sent reservation handling.
- Local `SHIPMENTS` may track the lock/staging quantity used by validation and release.
- If an inventory floor/minimum column is present, shipment locking must leave available inventory above that floor.

**Shipment flow:**
- Add queues or records a reservation/lock immediately and leaves `NAS Inv` unchanged.
- Add validation uses available quantity after current locks: `TOTAL INV - SHIPMENTS`, then applies any item floor as an orderable lower bound.
- Displayed availability is allowed only as an explicit override for stale local read-model cases; it still cannot change `NAS Inv`.
- Remove releases the row's local lock contribution and leaves `NAS Inv` unchanged.
- To Shipments moves the row to the dock/shipping area; it does not locally change `NAS Inv`.
- Shipments Sent queues the final shipment event, clears completed rows/locks, and waits for backend/read-model catch-up to change `NAS Inv`.

---
### D12 -- Operations Packaging Consolidation (R1 Locked)
**Decision:** Receiving, Production, and Shipping ship in one deployed add-in, `invSys.Operations.xlam`. It exposes one Excel ribbon tab named **Operations**, with independently capability-gated Receiving, Production, and Shipping groups. `invSys.Admin.xlam` remains a separately installed add-in with a separate **Admin** ribbon tab for administrative setups. `invSys.Core.xlam`, `invSys.Inventory.Domain.xlam`, and `invSys.Designs.Domain.xlam` remain separate headless add-ins with no ribbon tabs.

**Package set:**
```text
invSys.Core.xlam
invSys.Inventory.Domain.xlam
invSys.Designs.Domain.xlam
invSys.Operations.xlam
invSys.Admin.xlam
```

**Boundary rule:** This is a packaging and operator-navigation change, not a domain or role-responsibility merge. D3 remains binding. Receiving, Production, and Shipping retain separate internal modules, forms, local workflow state, capability checks, event builders, and tests inside the Operations VBA project. Combining the binary must not produce a shared mutable role-state module or a single monolithic role form.

**Ribbon rules:**
- The Operations tab owns shared server connection, invSys sign-in/sign-out, current-user, warehouse, and runtime-status controls.
- Receiving, Production, and Shipping appear as distinct groups or launch surfaces on that tab.
- Each group and each write action remains gated by its existing capability (`RECEIVE_POST`, `PROD_POST`, `SHIP_POST`, and any more specific capability).
- A user lacking a role capability must not gain that role merely because its code is present in the same XLAM.
- Operations-only installations do not require `invSys.Admin.xlam`. Administrative installations may load Admin beside Operations, producing at most two invSys ribbon tabs.
- Core and Domain packages remain headless and must not create tabs, groups, or operator buttons.

**Source and build rules:**
- Source responsibilities remain separated by role even if the build project imports them into one XLAM.
- `build-xlam.ps1` must support selecting the complete Operations project as a build target, plus any changed Core/Domain dependency. VBA modules are not independently deployable build products; selecting one changed Operations module still rebuilds the complete `invSys.Operations.xlam`.
- Integration checkpoints build and validate the complete five-XLAM package.
- Published packages require a manifest or equivalent validation proving that exactly the five expected XLAM filenames are present and version-coherent.
- Temporary staging, candidate, hotfix, and validation packages are disposable build outputs and must not be committed as deployed products.

**Upgrade and coexistence rules:**
- Installation or upgrade to v4.11 must unregister and remove `invSys.Receiving.xlam`, `invSys.Production.xlam`, and `invSys.Shipping.xlam` from the account-scoped Excel add-in load list.
- The three legacy role XLAMs must not load in the same Excel session as `invSys.Operations.xlam`; simultaneous loading risks duplicate ribbon tabs, callback collisions, duplicate startup mutation, and ambiguous macro routing.
- Setup and diagnostics must detect stale standalone role add-ins and provide a clear remediation path.
- Role inbox workbook names, operator workbook names, event types, and capability names do not change solely because of this package consolidation.

**Failure-isolation rule:** Because a compile or startup failure in the combined Operations package can affect all three operator roles, packaged validation must compile and initialize every role module and open every role form before publication. A failure in one role blocks publication of that Operations build; runtime error handling must still isolate a role-form failure so an already loaded Operations tab can report the failing role clearly.

**Rationale:**
- Reduces operator-visible invSys ribbon tabs from four to one for normal operations, or two when Admin is also installed.
- Removes duplicate role bootstrap, connection, sign-in, status, and RibbonX wiring.
- Shortens normal development packaging from three role binaries to one Operations binary.
- Preserves the Core/Domain/Role boundaries and distinct operator workflows.

---
### D13 -- Test-First Development for Core, Domain, Service, and Form-Action Contracts (R1 Locked)
**Decision:** New behavior and defect corrections must be driven by a failing automated test before implementation wherever VBA can exercise the contract deterministically. The required sequence is **RED -> GREEN -> REFACTOR**. Manual observation may discover a defect or clarify expected behavior, but it is not completion evidence.

**Core, Domain, processor, and service-layer rule:**
```text
Before changing Core, Inventory Domain, Designs Domain, processor application,
typed run-session logic, completion services, event builders, projection
builders, or other non-visual contract code:

1. Write or select the automated test that expresses the intended contract.
2. Run it and record RED: it fails for the expected missing/incorrect behavior.
3. Implement the smallest contract-compliant change.
4. Run it and record GREEN.
5. Refactor only while the focused test and relevant regression set remain green.
```

The RED result must be meaningful. A failure caused only by an unrelated compile error, missing fixture, unavailable workbook, or broken test harness does not prove the target behavior.

**Form, RibbonX, and worksheet-event rule:** Strict unit-level TDD is not required for purely visual layout, native window behavior, or Excel event wiring that cannot be isolated reasonably. High-risk form actions are still test-first at the integration boundary:
- The packaged reusable-Process and two-batch Operations/Production form-action
  tests must be written and observed failing before the Production
  designer/run-session/completion UI refactor begins.
- Those tests must enter through `mProduction.BtnOpenProductionForm` and
  exercise the same Process save/release/obsolete, Recipe graph
  select/connect/order/save/release/obsolete, ingredient assignment, run
  selection, Apply, Check In, Complete Run, refresh, and Next Batch handlers
  used by an operator; calling a Designs query or completion service directly
  is supplemental evidence, not a substitute.
- Ribbon callbacks and worksheet-bound actions require a failing packaged callback/action test before their behavior is changed.
- Visual-only work requires acceptance geometry or screenshot criteria defined before implementation, followed by automated bounds/overlap checks where practical and visible inspection.

**Completion prohibition:** A Production/Operations, Core, Domain, processor, or service-layer change is not complete when its first relevant automated test was written only after the implementation had already been observed working manually. A retrospective regression test is valuable, but it does not satisfy D13 for that change. The slice must return to a reproducible RED condition—against the pre-fix code or an equivalent isolated seam—before GREEN completion is claimed.

**Session and drift-prevention rule:** At the start of a development session or slice:
1. Name the contract being changed and the test that currently protects it.
2. If no such test exists, create the failing test before editing implementation code.
3. Record the focused RED/GREEN commands or harness entry points in the slice result or generated implementation/baton artifact.
4. Treat absence of a pre-implementation failing test as a spec-process violation to resolve, not as an optional documentation concern.

**Evidence rule:** Test result artifacts must distinguish pre-implementation RED evidence from post-implementation GREEN/regression evidence. A generated report may maintain this evidence, but generated documentation does not replace the normative behavior and ordering requirements in this decision.

**Rationale:** VBA's manual harness works well for pure logic, payloads, schemas, event application, projections, and service contracts, but Excel UI automation is less deterministic. This scoped rule puts strict test-first discipline on the layers where it is reliable and requires test-first integration targets for the UI paths that have historically failed after manual-only development.

---
### D14 -- System-Wide Entity Identity and Extensible Headers (R1 Locked)
**Decision:** Every durable inventory entity uses the exact managed header
`System_Key` as its immutable, system-wide unique identifier. `System_Key`
replaces the legacy worksheet `ROW` concept. `ITEM_CODE`/SKU identifies what an
item is; it does not identify one entity. Location, quantity, `Condition`, and
custom fields are attributes and may change without changing `System_Key`.

**Identity rules:**
```text
RULE: System_Key is generated once at the owning creation/service boundary.
RULE: System_Key is globally unique across warehouses, stations, workbooks,
      events, and role surfaces.
RULE: System_Key is opaque and must not be derived from ROW, worksheet
      position, ITEM_CODE/SKU, item name, Location, or a mutable attribute.
RULE: Sorting, filtering, refresh, save/reopen, movement, condition changes,
      event application, snapshot publication, and projection rebuild preserve
      the same System_Key for the same durable entity.
RULE: New received inventory and each new Production output entity receive new
      System_Key values before their creation event is queued.
RULE: Shipping, Production consumption, reservations, custom attributes, and
      other entity relationships reference the exact System_Key.
RULE: ROW is not a managed runtime header, migration key, display key, or
      compatibility field in the new system.
```

Historical source-audit checkpoint,2026-10-12 (superseded by scoped GREEN below):
the packaged Admin Shipment Reconcile entry
still reaches SKU-based history/balance lookup, `ResolveRowForSku` reading `ROW`,
and `CreatePayloadItem` emitting Row/SKU. This is an implementation conflict with
D14, not an approved compatibility exception. The source/package map is code
`plan022_slice4be_admin_remaining_coverage.md`; obtain focused actual-handler
behavioral RED before correction. Do not infer new quantity-correction semantics,
remove the operator entry or weaken exact identity to make the test pass.

**D14-RECON-01 — Shipment Reconcile quantity scope (approved 2026-10-12).**
Select a negative SHIP history entry by its EventID and exact `System_Key` and
show that key in the choice/confirmation. Compare that entity's current quantity
with its history balance through the selected event's AppliedSeq, including all
lines for that key in that event. Repeated shipments use the selected event;
other keys, including the same SKU, never contribute. If current quantity is
higher, preview and queue only `after-event quantity - current quantity`, with
the selected event reference and required human narrative. Otherwise queue nothing.
This is an explicit operator correction, not automatic rollback or proof that
intervening activity was erroneous. Preserve the entity's current location,
condition and custom attributes. Refuse missing/ambiguous identity or history;
never infer a key from SKU/ROW. Inspection must not create, repair, save or dirty
canonical inventory or discard borrowed-workbook edits. Keep existing capability
checks and separate queue confirmation from Domain application. Before GREEN,
cover repeated/multi-entity events and enforce the exact event/key association at
the Domain boundary. The user explicitly approved this contract on2026-10-12;
implementation remains subject to focused D13 RED/GREEN and acceptance gates.

Focused packaged RED,2026-10-12:15 pass/3 fail through the actual callback with
generated two-entity training inventory: missing selected key, legacy Row payload,
and inventory dirtied. File bytes, quantities and unknown column are preserved;
five compiles and normal delayed shutdown pass. This is queue-side evidence, not
Domain application or native-dialog acceptance. Code receipt:
`tests/integration/plan022_slice4be_admin_reconcile_results.md`.

Expanded approved-contract RED, 2026-10-12:31 pass/24 expected fail, retaining
the original18 checks. Real owner-generated repeated/multi-entity/multiline
history exposes aggregate contamination, missing visible identity and current
attributes, and dirty inspection. Actual queued Domain application fails exact
entity quantity/custom-value preservation; wrong-key, non-SHIP and positive
corrections are accepted. Missing narrative and idempotency pass. Five compiles,
normal preserved closure and delayed native audit pass. These findings require
implementation corrections under D14/D14-RECON-01, not a compatibility exception.

Implemented scoped GREEN, 2026-10-12: candidate `validation-admin-reconcile-01`
passes all 55 retained checks and 86 packaged smoke checks. Admin captures the
warehouse/root and requests read-only Domain history through Core; Domain validates
the exact event/key and preserves current attributes. Projection rebuilding
preserves unknown column values by exact key. Five cold and five instrumented
compiles, normal shutdown, preservation and delayed native audits pass. All 28
module caps hold; dynamic/duplicate counts do not grow. Native presentation,
closed/missing/invalid authority, role and full-processor gates remain open;
this is not 4be-A acceptance. Exact evidence is in the code receipt above.
The same candidate also retains32 full-chain/48 live-role/15 Create Warehouse
checks, with unassisted closure, preservation and a clean delayed native audit.
The source harness import lists were repaired to include both new Domain modules;
the preceding compile interruption is not behavioral RED or accepted shutdown.

The declared Reconcile read bridge is
`Core.modInventoryDomainBridge.ReadShipmentReconcileBridge` to
`Inventory.Domain.modInventoryBridgeApi.ReadShipmentReconcileBridgeResult`.
Its tab-delimited primitive request is `LIST<TAB>limit` or
`STATE<TAB>EventID<TAB>System_Key`. LIST returns a one-based two-dimensional
primitive array of EventID, System_Key, SKU, QtyDelta, OccurredAtUTC and Location;
STATE returns a zero-based primitive array of current quantity, selected-event
balance, SKU, Location, Condition, AttributesJson and InventoryState. Empty means
unavailable/invalid authority or history. Core borrows an explicit workbook or
leases only the existing captured target file read-only; it closes only its own
lease without saving. No workbook is returned across this new boundary.

**D8-RECON-01 — Interactive Shipment Reconcile authentication (approved 2026-10-12).**
Pre-implementation authority tests retain the original55 GREEN checks and prove closed
read-only leases, missing/invalid authority, borrowed edits and reader denial.
The final130-check run is128 pass/2 fail: after sign-out, restoring only a local
user-ID hint naming a provisioned Admin allows the actual callback to queue an
event. The callback uses `ResolveCurrentUserId` and `QueuePayloadEvent`; that
headless-capable API checks provisioned capability without authenticating a live
interactive actor. No inventory is applied by this test.

D8 makes Core the authorization authority; D-NAS explicitly requires Operations
sign-in while permitting Admin local targets. This decision makes the interactive
Admin Reconcile rule explicit without extending Operations' NAS-only policy:
before queuing, Core must validate the same signed-in invSys session/user captured
when Reconcile opened, the captured warehouse/station, and ADMIN_MAINT. Sign-out,
session/user/target change or missing capability refuses the submission with no
queued event. Windows/Office identities and persisted user-ID hints cannot replace
authentication. Existing permitted Admin target modes, read-only inspection,
D14-RECON-01 quantity rules, required audit, and provisioned headless processor
authorization remain unchanged. The user explicitly approved this decision on
2026-10-12. Protect it through the actual packaged
callback and Core gate, including signed-out stale identity and mid-dialog changes.
Exact receipt: code `plan022_slice4be_admin_reconcile_results.md`.

Implementation boundary: Admin captures the opaque primitive context returned by
`Core.modAdminReconcileAccess.CaptureContext` when opening Reconcile. Its queue
helper calls `ValidateSubmission` with that context and the captured warehouse,
station, root and authenticated user before reading/queuing the correction.
Core checks live sign-in, session/target continuity and existing ADMIN_MAINT
authorization; it does not apply Operations' NAS-only prerequisite. Refusals say
"Current invSys user is not signed in." or "The invSys session or warehouse changed.
Reopen Shipment Reconcile." Existing capability-denial wording remains. Context
is transient, never persisted in the event or used as an inventory identity.

D8-RECON-01 focused GREEN,2026-10-12: candidate `validation-admin-reconcile-access-02`
passes all172 ordered identity/authority checks after160/12 RED. Sign-out during
selection/confirmation, re-sign-in and user/warehouse changes refuse without
queuing; signed-in local fallback still queues one correction. Core uses live
`modAuth.CanPerform`, retaining headless writer authorization. Five cold and
instrumented compiles and preserved normal closure pass. The combined native
run is179/2: readable dates and captured Cancel pass; long history truncation and
clipping remain RED. This is not4be-A acceptance; exact receipt is in code.
The same candidate retains86 smoke,32 full-chain,48 live-role and15 Create Warehouse
checks, normal preserved shutdown and clean delayed native audits. Static caps and
dynamic/duplicate counts hold; complete native history and recording remain open.

Native presentation RED, 2026-10-12: the same packaged callback with20 real
owner-applied SHIP entries passes134/139 checks, retaining the prior130 outcomes.
The native InputBox truncates its prompt to1023 characters before choice20,
clips visible text, and shows numeric date serials. Cancel queues nothing and
preserves inventory. This is a presentation defect under D14-RECON-01, not
permission to shorten exact keys or remove history choices. Five compiles and
normal preserved closure with a clean delayed native audit pass.

Presentation clarification under approved D14-RECON-01: an Admin-owned modal
selection form replaces the truncated InputBox. Keep all20 offered entries with
full EventID/System_Key in a locked, wrapped, vertically scrollable history view.
Retain numbered selection and existing whole-number validation; Inspect returns
that choice to the same callback, while Cancel/window-close returns no choice.
Resizing must keep history and actions reachable. This changes presentation only;
read ownership, confirmation/narrative, quantity and D8-RECON-01 rules remain.

Selection presentation GREEN,2026-10-12: `validation-admin-reconcile-selection-02`
passes191/191, retaining all181 prior checks and correcting both native history
failures. Native entry20/Inspect, Escape, exact Domain event/key lookup, unchanged
inventory and minimum/grow/maximize/restore captures pass. The native harness
requires a visible disposable operator workbook; hidden-host Excel crashes are
not accepted evidence. Five cold/instrumented compiles and86 smoke pass; static
caps/dynamic counts hold with one reviewed duplicate event-adapter exception.
Native confirmation/window-close coverage subsequently passes203/203 on the same
candidate, retaining the191-check prefix. Actual native narrative/Submit queues
one exact event/key correction; Cancel/window-close queue nothing. Readable full
identity/quantity previews, inventory preservation and normal closure pass.
This is added acceptance coverage, not a product/contract change or a new RED.
Comprehensive recording remains open.
Exact scope/receipts: code `plan022_slice4be_admin_reconcile_results.md`. No4be-A closure.
The same candidate retains32 full-chain/48 live-role/15 Create Warehouse checks,
normal preserved closure and a clean delayed native audit.

`EventID`, `RunId`, `DesignId`/`DesignVersion`, shipment IDs, and other
specialized identifiers remain when they identify a different record or
workflow concept. They do not replace the affected inventory entity's
`System_Key`.

**Aggregate projection rule:** SKU and SKU/Location balance tables are
rebuildable summaries and may group several entities. They do not impersonate
one contributing entity. Detailed inventory projections and operator inventory
rows carry `System_Key`; aggregate views use their declared grouping columns.
An operator stock-choice row may aggregate exact entities by managed SKU, UOM,
Location, and Condition when the row is explicitly a stock bucket rather than
an entity. Such a row exposes no invented `System_Key`; mutating execution must
expand the chosen bucket deterministically into its contributing exact keys
before events are queued.

**Header-extension rules:**
- Each managed table defines a required managed-header subset, not an exact
  closed list of columns.
- Code resolves managed fields by normalized header name and never by fixed
  ordinal column position.
- Unknown/end-user-added columns must not make validation fail.
- Refresh, table resize, snapshot hydration, and projection rebuild must not
  delete, clear, reorder, or overwrite unknown local columns.
- Local display/helper columns remain workbook-local.
- Shared custom fields persist by `System_Key` through a declared custom-field
  definition/value or event payload contract; a projection rebuild must be able
  to rematerialize them.
- Managed names and aliases are reserved so custom headers cannot silently
  replace a system field.
- Sensitive custom fields follow the same runtime-report redaction rules as
  managed sensitive data.

**Warehouse Directory enforcement clarification, 2026-10-12:** D14 also applies
to `tblWarehouseDirectory`. Refresh replaces its managed fields in discovery
order while retaining unknown headers, cells, formulas and column positions,
including local cells beyond the refreshed result count. Reuse existing table
rows and clear only managed fields; retained local cells must not prevent the
existing no-results message. This is workbook-local preservation, not a new
warehouse identity, annotation-association, or shared custom-field contract.
Discovery, deduplication, permissions and saved warehouse authority are unchanged.

**Condition rule:** `Condition` is a managed inventory header, not an
uncontrolled custom field. Seeded demo inventory defaults to `GOOD`. Condition
may change only through the declared event/service path, and partial condition
changes split the affected quantity into a separately keyed entity when needed.
Condition describes physical quality; operational availability/hold state
remains a separate field or projection rule.

**Receiving condition and inventory-disposition rule:** Receiving establishes
`Condition` for each new receipt line before the event is queued; the Inventory
Viewer remains read-only. A PO/BOL may contain lines with different conditions,
and those lines create distinct durable `System_Key` entities even when SKU,
location, and lot match. `Lot` is an independent provenance/traceability
grouping and must not be used as entity identity or as a substitute for
condition.

The Receiving **Returns** page is an outbound inventory-disposition workflow,
not an inbound receipt workflow. It requires a **Disposition** choice of
`RETURN` (goods leave the warehouse for a vendor or other external party) or
`DUMP` (goods are discarded). Both choices reduce on-hand quantity and require
a reference/reason. They do not create a new inventory entity. Each queued
event identifies an existing exact `System_Key`, preserves that entity's SKU,
location, lot, and Condition, and applies a negative quantity delta without
changing identity. The operator enters a positive action quantity; the domain
records the corresponding negative inventory delta. A disposition may not
exceed available quantity or cross item/location/Condition boundaries. When a
visible choice aggregates several entities, staging deterministically allocates
the requested quantity across those exact keys and queues one separately
auditable event per allocation. `RETURN` and `DUMP` remain distinct event/audit
types and use `RECEIVE_POST` because the workflow is owned by Receiving; they
do not impersonate Shipping or Admin adjustment actions.

**Receiving aggregate rule:** `ReceivedTally` retains the separately keyed
staged receipt lines and remains the submission-identity authority.
`AggregateReceived` is a read-only, complete, rebuildable summary. It groups
matching lines by receipt type, item code, UOM, location, lot, and condition;
different conditions never share an aggregate row. Quantity is summed and
distinct PO/BOL/return references are concatenated in first-seen order rather
than forming separate rows. Return reasons are likewise concatenated for the
display summary. Confirm queues and logs every separately keyed
`ReceivedTally` line, never the aggregate row, so display aggregation cannot
collapse `System_Key` or `EventId` identity. Rebuild/refresh must include every
staged line; it may not retain a stale or partial projection.

**Receiving interaction and persistence rule:** The Receiving item-result
projection includes `Condition`, including on the Returns page. When Returns is
selected, its three projections are titled **Return Entries History**,
**Return Tally**, and **Aggregate Returns**, and its action selector displays
`RETURN` or `DUMP`. Multi-line Confirm Writes/Confirm Dispositions batches inbox,
canonical inventory, outbox, and inbox-status persistence at safe artifact
boundaries rather than saving once per row. A healthy sign-in may read and
validate Config/Auth schemas but must not format, dirty, or save unchanged
Config/Auth workbooks.

Release 1 may show an inert **Capacity (coming later)** column in Receive Item
Results. It is a future location-capacity placeholder only: it is blank, does
not validate receipt quantity, and does not write inventory, location, or
configuration data until a later approved contract defines capacity units,
scope, and enforcement.

**Greenfield boundary:** R1 does not import, translate, reconcile, repair, or
map old business inventory into this identity model. No legacy `ROW`-to-
`System_Key` migration is built. Supported test and demonstration state begins
with Admin Generate Warehouse/Create Warehouse and optional bootstrap or Admin
`Seed Demo Inventory`. Old unmanaged inventory is left behind.

**Generate/demo-inventory lifecycle acceptance contract:**
- Fresh Inventory Domain, snapshot, and operator tables contain the required
  managed headers, including `System_Key` and `Condition`, and contain no `ROW`
  header.
- Every seeded durable inventory entity has a nonblank unique `System_Key`.
- The Admin demo-inventory form requires the operator to select either the
  built-in Release 1 workflow kit or an uploaded CSV data set. A validated
  upload is copied into the selected warehouse's managed data-set library and
  remains selectable on later launches. Uploading or selecting a definition
  does not mutate inventory; **Seed Demo Inventory** applies the selected set.
- Repeating a seed is idempotent for active demo groups identified by item
  code, location, and condition. Existing active groups are skipped rather
  than assigned additional durable keys; missing or fully depleted groups are
  created with new unique keys.
- **Delete Demo Inventory** confirms the destructive intent and depletes every
  active `DEMO-` entity through exact-`System_Key` adjustment events. It does
  not physically delete canonical entity or event history.
- The single-item **Add/Edit Inventory Items** form exposes **Delete Item** only
  in Edit mode after an exact catalog SKU is selected. The action requires a
  second confirmation and a nonblank reason, retires every currently active
  managed `System_Key` entity owned by that SKU through one audited
  `ADMIN_INVENTORY_ADJUST` payload, and never physically deletes catalog,
  entity, or event history. Each counted entity is reduced to zero by its own
  exact-key line; Utility, Service, and other non-counted zero-quantity
  entities receive an exact-key zero-delta retirement line. The durable entity
  projection records `InventoryState=RETIRED`, so retired entities are omitted
  from the managed inventory list, Inventory Viewer inventory levels, and
  Production managed-item pickers after processor publication and Refresh.
  Retirement is final for an existing key: later inventory of the same SKU is
  created under a new `System_Key`. The retained catalog record is marked
  retired and omitted from the form's ordinary Edit search while remaining
  available to canonical history and event labels.
- **Delete Data Set** is a separate confirmed action. It deletes only the
  selected uploaded CSV definition from the selected warehouse library and
  does not change inventory already seeded from it. The built-in Release 1
  workflow kit is immutable and cannot be deleted.
- Uploaded CSV data sets require `ITEM_CODE`, `ITEM`, `QTY`, `UOM`, and
  `LOCATION`; may supply `CONDITION`, `DESCRIPTION`, `CATEGORY`, and `VENDOR`;
  require positive quantities and `DEMO-` item codes; and are completely
  validated before any event is queued.
- Processor application, snapshot publication, operator refresh, and reopen
  preserve the key.
- Current Inventory Viewer and Receiving choice projections aggregate active
  entities by item code/UOM/location/condition and retain a zero-total group
  while its catalog/entity state remains active. Zero is visible managed state,
  not allocatable stock; negative totals and retired groups remain omitted.
- Added custom headers survive their declared local/shared persistence boundary.
- The supported greenfield generation/seed path does not call legacy inventory
  import or migration behavior.

**Demo Seed observation (D18 discovered-control refinement,2026-10-12; comprehensive acceptance pending):**
Catalog37 adds `ADMIN_DEMO_SEED`, caption Seed Demo Inventory, surface Admin > Demo
Inventory, class Command, owner `ADMIN_DEMO_INVENTORY`, capability ADMIN_MAINT.
It observes the existing public callback's built-in or selected uploaded Seed
owner; the legacy programmatic UPLOAD alias uses this same inventory-creation
observation, not the separate Upload Data Set definition command. Existing catalog36
definitions remain unchanged. This clarifies approved comprehensive D18 coverage;
it changes no authorization, processing limit, selection or replay capability.

Record REQUESTED/Unknown and exactly one owner-derived terminal: APPLIED/Changed
only for this command's saved Domain receipt; UNCHANGED/Unchanged for the owner's
successful no-op; PENDING/Unknown when its accepted event has no saved application
receipt; REJECTED/Unchanged for an established non-mutating owner validation refusal
before submission; FAILED/Unknown
for an exception or uncertain result. APPLIED/PENDING require exactly this command's
one Inventory SourceEventRef with SubmissionState Submitted. FAILED may retain its
one actually accepted reference; REQUESTED/UNCHANGED/REJECTED have none. Never infer
an EventId from the latest inbox row, processor count or another command. Only
APPLIED and UNCHANGED satisfy CommandCompleted; SourceEventsApplied still requires
the exact published Domain event evidence. Recording an APPLIED receipt does not
claim publication, operator refresh or replay support.

Use the captured signed-in actor/warehouse/session and current recording policy.
Never label a selected different warehouse/user as that captured context. Preserve
ordinary action semantics when optional recording is unavailable; disclose the
tracking failure without substituting it for the business result. Do not record
CSV contents, paths, selected names, inventory values, entered user text or error
details. Names/versions and source-reference envelopes use existing D18 validation.

The remaining reachable Demo Inventory controls stay open: launcher, warehouse and
data-set selectors, user entry, Delete Inventory, Upload/Delete Data Set, Repair
Inboxes and Close. Their form-level validation/cancellation and owner facts require
separate observation tests; registering Seed does not cover them or authorize
automatic replay. Native chooser behavior is unchanged by this mapping.

Test-only guide qualification, 2026-10-12: GREEN283 retains 181 prior Seed checks.
Three actual recordings and exact publication support four independent evaluations
against CommandCompleted and immutable SourceEventsApplied guide versions. Exact
published terminal identity/lines prove the successful source conclusion; published
business success cannot replace an interrupted recording's missing observation.
Eight reviewed captures, five instrumented compiles, preservation, static and
native audits pass. No runtime contract changes. Responsiveness remains open:
roughly 49-minute suites and a 149-second dispatch gap require focused profiling.
See `tests/integration/plan022_slice4be_admin_seed_guide_results.md` in code.
Remaining Demo controls/native/context acceptance and broader 4be-A are not closed.

Test-only boundary qualification,2026-10-12: GREEN181 retains114 prior Seed checks.
Four real attempt/outcome Open failures preserve one successful owner call, one
fixed notice and honest partial records. Entry/completion sign-out on no-op Seed
preserves inventory/inbox and avoids stale terminal attribution; reentrant optional
entry is quiet while the outer uploaded command applies once. Three fresh read-only
inventory checks prove exact saved entities/receipts without changing file bytes.
Five instrumented compiles, unchanged static metrics/caps, restoration and native
audit pass on the existing qualified package. See the code Seed boundaries receipt;
continuous capture/publication/independent guides, native notice presentation and
the remaining controls/context cases are not accepted by this checkpoint.

**Demo completion correction (D14/D18 implementation refinement,2026-10-12):**
Seed (built-in or uploaded) and Delete Demo Inventory may report applied success
only when Inventory Domain confirms the exact newly queued EventID in saved
`tblAppliedEvents` with status APPLIED. A processor batch count can include other
commands and is not that receipt. The existing batch limit/order and bounded retry
remain; do not drain extra batches to manufacture success. When application is
unconfirmed, retain the queued event and report "Demo inventory event was queued;
application was not confirmed." or "Delete event was queued; application was not
confirmed." Existing no-op/idempotent successes remain.

Core `modInventoryDomainBridge.InventoryEventAppliedBridge` uses the existing
read-only lease and explicit warehouse path; the declared Domain bridge returns
a Boolean for exact binary EventID matching. Missing/invalid/dirty authority,
duplicate receipts, an absent event or a read failure cannot establish success.
The read never ensures schemas, writes, saves or closes a borrowed workbook.
`RunBatch` captures this optional exact-event receipt immediately after canonical
persistence, before later publication can dirty the workbook; existing callers
retain their count/result behavior. The receipt starts False for each call.
Seed retains a confirmed receipt across its existing bounded retry. Later
unrelated publication work cannot erase a known saved application or turn an
unconfirmed one into success. A post-batch dirty-workbook check alone is inadequate:
candidate01's32/2 gate refused legitimate saved applications as well as pending ones.
This enforces the existing lifecycle/truthful-outcome requirements; it introduces
no new authorization, tracking policy, replay adapter or claim of publication.
Actual packaged callback RED27/2 proves both false-success cases with BatchSize1
and an earlier independently queued event. Candidate02 focused GREEN35 retains29
original checks plus six receipt protections; five cold compiles and smoke86 pass.
Native feedback43 retains35 and proves both complete result dialogs; chooser and
confirmation still use the automation seam. Ordinary full chain32/live-role48/
Create Warehouse15 pass with unassisted closure and restoration. Expanded gate70
retains35 and protects uploaded/no-op/cancellation paths, invalid receipts and
read-only ownership. This qualifies the completion correction; comprehensive Seed
recording and guides remain open.
This is not recording or4be-A acceptance; see the code Seed outcome receipt.

**Admin inventory worksheet workbench:**
- The Admin ribbon launcher is named **Add/Edit Inventory Items**. Its existing
  single-item Add/Edit form remains available and additionally exposes two
  independent actions: **Create Inventory Table** and **Upload Selected
  Inventory Table**.
- Create writes a uniquely named structured table to an **invSys Inventory
  Editor** sheet in the captured saved Admin/operator workbook, then returns
  control to the worksheet. Multiple invSys inventory tables may coexist so an
  operator can paste, reshape, and review exported CSV data before upload.
  `ActiveWorkbook` is not an authority fallback after the workbook is captured.
- The table is local staging only. It is never canonical inventory, never edits
  an `invSys` read-model table, and never supplies or preserves a physical
  inventory `System_Key`. Upload enters the same Admin catalog/event/processor
  authorities used by the single-item form. Each created counted inventory
  entity receives its new `System_Key` only at the owning creation boundary.
- Each business row declares **Action** (`ADD` or `EDIT`), **Item Code**, **Item
  Name**, **UOM**, **Qty Mode**, **Quantity**, **Default Location**, Category,
  Description, Vendor(s), Vendor Code, External Code, Picture Path/URL, and Edit
  Reason. `ADD` Item Code is blank on entry and is generated by invSys during
  upload, then written back as text. `EDIT` requires the exact existing catalog
  Item Code and a nonblank Edit Reason. Item Code identifies the catalog item,
  not one physical inventory entity.
- **UOM** uses the current warehouse UOM catalog. **Qty Mode** uses `COUNTED`,
  `UTILITY`, `SERVICE`, or `NOT COUNTED`. Counted ADD requires a positive
  starting quantity; counted EDIT may supply a nonnegative target quantity.
  Non-counted modes require no numeric quantity and emit the same `TRACK_QTY`
  and `ITEM_KIND` metadata as the form.
- Additional operator-created columns are tolerated and uploaded as custom
  catalog fields unless their normalized names collide with an invSys-managed
  or result column. Managed columns are resolved by normalized header name,
  never ordinal position. `ROW` and `System_Key` are prohibited headers.
- Upload resolves the table containing the current selection in the captured
  workbook, ignores completely blank and already-successful rows, and validates
  every remaining row before the first catalog/event write. Validation failure
  makes no authoritative change. Applied rows retain their generated Item Code
  and receive explicit Upload Status/Result text; a runtime failure stops later
  rows and leaves them available for correction/retry without treating the
  worksheet as authority.
- The single-item **Add Item** action and worksheet `ADD` action create each
  managed inventory item through `INVENTORY_CREATE`, generating one new
  immutable `System_Key` at the Admin creation boundary before queueing. A
  counted Starting Qty is required to be numeric and may be zero or greater;
  negative creation quantity is prohibited. Zero means the managed definition
  exists before stock arrives or is produced; it is not deletion or retirement.
  A successful processor run and snapshot publication keep that active zero-
  quantity entity visible in managed inventory, Inventory Viewer, Receiving
  choices, and the Production managed-item picker after Refresh. Later receipts
  or Production completion create their own new immutable physical entity keys.
  `MIGRATION_SEED`, blank-key ledger rows, and catalog-only quantity are
  prohibited for this operator path.
- A catalog item created by the superseded blank-key Add path may be completed
  only by an explicit Admin Edit/Save with a positive target quantity when no
  managed entity exists. That action creates the item's first new managed
  entity; it does not translate `ROW`, import old business inventory, or infer a
  quantity the operator did not submit.
- The single-item **Default location** and **Category** controls are editable
  dropdowns. They list distinct current catalog values; Default location also
  includes the configured warehouse default. Operators may enter a new value,
  which becomes available in later launches after it is saved.
- The single-item Edit surface includes **Delete Item**. Its real click handler
  binds the selected catalog SKU, confirms that all of that SKU's active exact
  entities will leave managed inventory, captures the required reason, and
  submits through the Admin event/processor authority. A successful action
  marks those exact entity projections `RETIRED`, marks the retained catalog
  definition `RETIRED`, reloads the form without the deleted item in ordinary
  Edit search, and instructs open role workbooks to Refresh. Worksheet tables
  do not gain a bulk delete verb in Release 1.

**D13 gate:** Before changing identity generation, schemas, Admin generation,
seeding, Inventory Domain application, snapshots, or role hydration, write and
observe meaningful RED for the applicable contract. At minimum, packaged tests
must cover Generate Warehouse, `Seed Demo Inventory`, uniqueness, absence of
`ROW`, `Condition=GOOD`, custom-header preservation, processor application, and
snapshot/operator round trip. The Admin inventory worksheet actions additionally
require test-first packaged proof through their real form-action handlers for
captured-workbook binding, table creation, dropdown/managed-header shape,
whole-table preflight, generated ADD Item Code, exact EDIT identity, Utility
metadata, and visible row status.

---
### D15 -- Reusable Production Processes and Recipe Graphs (R1 Locked)
**Decision:** Production design authority is split into reusable, versioned
**Processes** and versioned **Recipes**. A Process defines one executable unit
of work. A Recipe selects released Process versions and connects their outputs
to compatible downstream input requirements. The former single **Recipe
Builder** page is retired and replaced by two operator-visible top-level pages:
**Process Designer** and **Recipe Designer**. **Ingredients Assignment** and
**Production Run - List** remain separate pages. **Production Run - Tree**
remains experimental and outside Release 1 acceptance.

**Authority and lifecycle:**
- Processes and Recipes are Designs Domain definitions stored in
  `WHx.invSys.Data.Designs.xlsb` when `DesignsEnabled=True`. Operations owns
  editing and event creation; the headless Designs Domain owns validation,
  lifecycle invariants, application, projections, and read APIs.
- Logical identities are `ProcessId` + `ProcessVersion` and `RecipeId` +
  `RecipeVersion`. Saved versions are immutable event-sourced definitions.
  Editing and saving creates a new DRAFT version; it never rewrites an existing
  version. Release and Obsolete are explicit audited lifecycle events.
- Operator-visible Process, Recipe, Requirement, and Output IDs are generated by
  invSys, not typed by the operator. Each ID is exactly three uppercase Base-36
  characters (`001` through `ZZZ`; `000` is reserved). Process and Recipe IDs
  are collision-checked in their separate Designs Domain namespaces;
  Requirement and Output IDs share one collision-checked namespace within their
  Process draft. Process worksheet INPUT, OUTPUT, and INSTRUCTION rows likewise
  share one table-wide row-ID namespace; changing Record Type or entry order
  must never create or retain a duplicate row ID.
  ID controls are locked projections. Process version remains a locked,
  automatically proposed projection. Recipe Designer automatically supplies
  the next Recipe ID and version `1` for a new blank draft when the form opens,
  when **New Recipe** or **Clear** is used, and defensively before **Save Draft**
  or **Release** validation if either generated value is blank. The Recipe ID
  control is a locked projection; the Recipe version control is an editable
  operator field initialized by invSys. An operator may replace the proposed
  Recipe version with another positive whole-number version before saving or
  releasing. Saving never rewrites an existing immutable version. A concurrent
  lifecycle write or operator-entered version that makes a proposed
  identity/version unavailable is rejected and must be retried with an
  available version.
- A Recipe pins exact Process versions. The same released Process version may
  be reused by many Recipe versions. A Process version referenced by a released
  Recipe may not be obsoleted until dependent released Recipe versions are
  obsoleted or replaced. Obsolete definitions remain in history but cannot be
  selected for a new release or run.
- With `DesignsEnabled=True`, Production reads only released Designs Domain
  Process/Recipe projections. It must not silently fall back to legacy recipe
  tables. Explicit design-definition import may convert a legacy recipe into
  new Process and Recipe versions, but old business inventory is never imported
  or mapped.

**Process definition contract:**
```text
Each Process version declares:
  ProcessId, ProcessVersion, ProcessName, Description, Status
  one or more input requirements
  one or more output definitions
  ordered instructions

Each input requirement declares:
  RequirementId, RequirementName, Qty or Percent/BatchBasisQty, UOM
  zero or more acceptable managed ITEM_CODE/SKU alternatives

Each output definition declares:
  OutputId, OutputName, managed ITEM_CODE/SKU,
  generated DesignId/DesignVersion,
  Qty or Percent/YieldBasisQty, UOM,
  optional actual-output regulation: Enabled, FloorQty, CeilingQty
```
- Every Process has at least one output. Requirement IDs and output IDs are
  mutually unique within a Process version; quantities/yields are positive and
  UOMs are present in the warehouse catalog.
- Actual-output regulation is optional, is defined **per output** (never as a
  cross-UOM Process total), and defaults disabled. When enabled, FloorQty and
  CeilingQty use that output's UOM and are positive, FloorQty is not greater
  than CeilingQty, and normalized `EA` bounds are whole quantities. A Recipe
  version may retain the exact Process-output default or declare its own
  output-level override for one selected Process node. The override is pinned
  to its exact ProcessId/ProcessVersion/OutputId and is immutable after Recipe
  release. There is no mutable warehouse-global switch that can reinterpret a
  released Process, Recipe, or active run.
- **EA** is a discrete unit of measure. After UOM normalization, `EA` (including
  operator-entered `ea`) permits only whole quantities. No role, worksheet,
  event creator, imported definition, or Inventory Domain apply path may round,
  truncate, or silently convert a fractional EA quantity; it must reject it
  before queuing or applying the event. This applies to Process definitions,
  Recipe connection commitments, production actuals and allocations, Receiving,
  Shipping, Boxing, Admin inventory creation/adjustment, and every inventory
  event payload. Other catalog UOMs remain fractional unless their own later
  approved rule says otherwise.
- An output definition is design metadata, not a permanent inventory row and
  does not own a permanent `System_Key`. Each execution of that output creates
  a managed inventory entity with a new system-wide unique `System_Key`.
- Every Process output names a managed inventory item/SKU. The operator selects
  that managed item through the existing Core item-search interaction; the
  worksheet displays its item name and retains its `ITEM_CODE`/SKU in a hidden,
  invSys-managed **Output SKU** column. The operator does not type or maintain
  an output Item Code. This output catalog identity is distinct from the
  generated Design identity and never imports or allocates an existing physical
  inventory entity. Each execution still creates the output under its own new
  `System_Key`.
- Acceptable managed SKU alternatives belong to Ingredient Assignment records
  for input requirements. An output's one required managed SKU is output
  identity, not an acceptable-input alternative.
- Ingredients Assignment edits the acceptable SKU alternatives for each
  Process requirement. Those alternatives are versioned with the Process and
  are reused wherever that exact Process version is selected.
- Operator wording must not expose an unexplained field named only **Basis**.
  **Batch basis quantity** is the reference quantity for a percentage input;
  at 100% batch scale, `required quantity = Percent / 100 * BatchBasisQty`.
  **Yield basis quantity** is the corresponding reference for a percentage
  output. The run batch scale is applied after that base quantity is resolved.
- Process Designer presents the visible Output editor as one compact row in
  this order: **ID / Output / Design / Ver / Output Qty / Yield % / Yield
  basis / UOM**. Hidden output SKU state must not reserve a visible gap. Output
  UOM is selected from a dropdown backed by the current warehouse **Recipe UOM
  Catalog**; the form does not accept a new free-text Output UOM.

#### Slice 4ba -- variable Process quantities (approved)

This approved contract adds a versioned
`OutputQtyMode` field to every Process output, with the two values `FIXED` and
`ACTUAL`. Process Designer presents an **Output Qty mode** dropdown with
**Enter a number** (`FIXED`) and **Variable -- determined by Actual Output**
(`ACTUAL`), alongside the existing Output Qty entry.

- `FIXED` preserves the current contract: a positive Output Qty or
  Percent/Yield basis is required; quantity-defined outputs normalize to 100%
  and their Output Qty; and planned yield is batch-scaled.
- `ACTUAL` means the Process deliberately has no declared output yield. Qty,
  Yield %, and Yield basis are blank and read-only. The existing per-output
  **Actual Output** entered at completion remains required, is the sole
  quantity created under the new `System_Key`, and must be positive and whole
  for normalized `EA`.
- A variable output may have one or more fixed-quantity routed Recipe
  connections. A percentage connection is prohibited because a variable output
  has no yield basis. Recipe release does not compare its fixed routed total to
  a non-existent planned yield; completion instead retains the exact-key
  sufficiency rule: Actual Output must be at least the batch-scaled total
  routed commitment before a downstream Process can consume that key.
- Optional output regulation remains compatible with `ACTUAL`: its batch-scaled
  floor/ceiling applies to Actual Output and its ceiling must still cover any
  routed commitment. This remains a measured-output comparison, never a mass
  balance.
- Process-to-Sheet adds a **Qty Mode** dropdown carrying `FIXED` or `ACTUAL`.
  A FIXED row retains its numeric Qty/yield fields; an ACTUAL row shows the
  business text **Variable -- determined by Actual Output**, leaves numeric
  yield cells blank, and round-trips the explicit mode. Retrieval rejects an
  unrecognized mode or a variable row that carries Qty, Percent, or Yield
  basis.
- Legacy serialized outputs lacking `OutputQtyMode` are interpreted as
  `FIXED`; no released version is rewritten. New versions persist the explicit
  field.
- This proposal also adds versioned `RequirementQtyMode` to each input
  requirement, using the same `FIXED` and `ACTUAL` values and the same
  **Enter a number** / **Variable -- determined at Check In** choice in the
  Input Qty editor. `FIXED` preserves the current Qty or Percent/Batch basis
  requirement. `ACTUAL` leaves those three planning fields blank and requires
  the operator, at Check In, to select compatible external stock and commit a
  positive measured quantity across its expanded exact `System_Key` entities.
  `EA` remains whole-unit only. The committed amount is the input measurement
  recorded in the consumption event; it is not inferred from input/output
  totals or reverse-calculated from Actual Output.
- To preserve the existing directed-edge and read-only routed-input contracts,
  an `ACTUAL` requirement is external-only in Release 1: Recipe release rejects
  an incoming connection to it. A variable upstream output may still feed a
  fixed downstream requirement under the route-safe actual-output rule above.
  A future variable routed-input feature would require its own explicit
  exact-key quantity-commitment contract; it is not silently implied here.
- Process-to-Sheet's **Qty Mode** applies to both INPUT and OUTPUT rows. An
  ACTUAL INPUT row displays **Variable -- determined at Check In**, leaves Qty,
  Percent, and Batch basis blank, and round-trips its explicit mode. Retrieval
  rejects an unrecognized mode or an actual input that carries those fields.
  Legacy serialized requirements without `RequirementQtyMode` are `FIXED` and
  remain immutable.

#### Slice 4bb -- external-stock UOM conversion (approved)

This approved amendment permits a controlled equivalence conversion only when
allocating **external stock** to a Production requirement. It does not convert a
physical inventory entity, change a released Process or Recipe definition, or
relax routed Recipe-edge compatibility.

- The warehouse-owned **UOM Catalog** is a versioned configuration projection.
  Its captured-workbook workbench table has the managed columns `UOM`,
  `Dimension`, `Base UOM`, `Units Per Base UOM`, `Convertible`, `Enabled`, and
  `Notes`. The operator opens it with **Edit UOM Catalog on Sheet**, adds or
  edits rows, selects the table in the same captured workbook, then uses
  **Retrieve UOM Catalog**. The worksheet is staging only; retrieval validates
  the complete table and publishes a new catalog version rather than mutating
  historical definitions or events. No additional form is introduced.
**Approved UOM workbench preservation decision,2026-09-29:**
The existing header-extension rules remain normative. The previous packaged Send
deleted custom columns/formulas and unrelated worksheet content;
initial focused evidence was49 PASS/5 behavioral FAIL. The approved correction interprets
**Edit UOM Catalog on Sheet** as opening/reusing a draft: create from the saved
catalog only for a new empty workbench; reopen an existing table without rewriting
its cells. Successful Retrieve continues to unlist without clearing cells; the
next Edit reopens the identifiable managed region. Required columns are resolved
by normalized name, extra columns remain local, and ambiguous ownership/header
shapes are rejected before mutation. Reused drafts must not be represented as
automatically refreshed from later saved-catalog changes. Core publication and
authorization remain unchanged. The user explicitly approved reuse of existing
staging on2026-09-29, replacing current Send's managed-value reset behavior.
This decision does not waive preservation or establish implementation acceptance. See
[focused evidence](../../../invSys_fork/tests/integration/plan022_slice4be_production_uom_staging_results.md).

**Extent-preservation clarification,2026-09-29:** The complete draft includes
blank rows inside its table. Retrieve must retain that extent when it unlists;
the next Edit, including after an operator save/reopen, restores the complete
extent rather than inferring a shorter table from `CurrentRegion`. Store the
extent as a hidden worksheet-local `_invSysUomDraftExtent` name, with ownership
comment `invSys.UomDraftExtent.v1`, at successful retrieval. It is local staging
metadata, never catalog or Domain authority, and does not cause an implicit save.
Validate the marker's ownership, same-sheet rectangular reference and managed
headers before reuse; reject a conflicting or invalid marker before mutation
or publication. Never overwrite an unrelated name. Unmarked identifiable drafts
retain the existing fallback. This implements the approved preservation decision
under D18 semantic inheritance; no catalog refresh or authority change is approved.

- A convertible UOM declares a positive quantity of itself per one Base UOM in
  its declared Dimension. The current catalog is initialized as `MASS`:
  `LB=1`, `LBS=1`, `OZ=16`, `KG=2.2046226218`, `G=453.59237` per `LB`; and
  `VOLUME`: `GAL=1`, `QT=4`, `PT=8`, `L=3.785411784`, `ML=3785.411784` per
  `GAL`. Additional units become convertible only after a valid same-dimension
  row is published. The runtime factor is derived as
  `ToUnitsPerBase / FromUnitsPerBase`; no free-text factor is entered during
  Production allocation.
- `EA` remains discrete and nonconvertible; all `EA` quantities remain whole.
  `CS` is initially nonconvertible packaging stock, because a case-to-each
  factor varies by item/package and cannot safely be warehouse-global. No
  conversion rounds, truncates, or silently changes a quantity. A separate,
  approved SKU/package-conversion contract would be required for `CS <-> EA`.
- A released requirement and output retain their declared UOM. At Production
  allocation, compatible external stock in a different UOM is eligible only
  through enabled catalog rows sharing one Dimension. The palette visibly shows
  **Stock / Requirement UOM** and **Native / Requirement Available**, in that
  same native-first order. The operator enters Requirement UOM; invSys
  calculates native stock quantity without rounding before exact-key allocation.
- Each allocation/consumption event preserves the source entity's immutable
  `System_Key`, native consumed quantity/UOM, requested requirement
  quantity/UOM, and exact UOM Catalog version/derived Factor used. Remaining
  balance stays in native UOM. Historical events never recalculate from a later
  catalog change.
- Incoming and outgoing routed Recipe connections remain UOM-equal and retain
  the existing exact-produced-key rule. A routed intermediate needing a UOM
  transformation still requires an explicit conversion Process. This contract
  applies only to external stock in **Acceptable Inventory For Run**.
- A missing, disabled, cross-dimension, or non-exact conversion makes stock
  nonselectable with an explanatory status; compatible same-UOM stock is
  unchanged. Retrieval rejects duplicate UOM codes, blank Dimension/Base UOM,
  nonpositive Units Per Base UOM, a missing/disabled base row, dimensional base
  mismatches, or a convertible `EA`/`CS` row.

Before implementation, D13 must record a public Production handler RED/GREEN
that proves a fixed `OZ` requirement allocates an exact `LB` key only through
published `LB/OZ` catalog relationship, records both quantities/UOMs and the
catalog-version/factor evidence, preserves native-key balance through
Refresh/reopen, exercises the sheet Send/Retrieve public handlers for a new
same-dimension unit, and rejects missing/cross-dimension/EA/CS conversions.
This contract supersedes the former explicit-conversion-Process-only rule only
for the constrained external-stock allocation described here.

**Process worksheet workbench:**
- Process Designer exposes two independent actions: **Send Process to Sheet**
  (the existing Create Process Table action)
  and **Retrieve Selected Process**. Create writes the current or new draft to
  a uniquely named structured table in the captured saved
  `Production.Operator.xlsm`. Any number of invSys Process tables may coexist;
  each owns its adjacent Process metadata and is independently retrievable.
  Retrieve resolves the table containing the selected cell in that exact
  captured workbook. The current selection may identify a table but
  `ActiveWorkbook` is never an authority fallback.
- D14's header-extension rules apply to these managed Process tables, including
  formula/identity maintenance and retrieval validation. Resolve managed fields
  by normalized header name when columns are moved or custom columns are inserted;
  never use a logical field's default layout position as its runtime column index.
  Preserve unknown headers, values, formulas and positions in tables that remain,
  including when retrieval is rejected. Existing adjacent metadata coordinates,
  generated identity rules, formula ownership, all-selected-table validation and
  confirmed selected-table removal remain unchanged. This discovered D14
  enforcement clarification changes no save, import or authority contract.
- The worksheet is an operator editing/staging surface only. It is never
  Designs Domain authority, never receives a permanent inventory `System_Key`,
  and cannot save, release, obsolete, or execute a Process by itself.
- Each table supports pasted/reformatted CSV rows. **Record Type** cells use
  list validation for `INPUT`, `OUTPUT`, `INSTRUCTION`, and `ALTERNATIVE`.
  Process metadata identity, row identity, Requirement ID, Output ID, and
  generated Design identity are retained as text so Excel never removes the
  leading zeroes required by the locked three-character Base-36 contract.
  Every INPUT, OUTPUT, and INSTRUCTION row receives its generated ID
  automatically from one table-wide row-ID namespace. Existing valid unique
  IDs remain stable as other row types are entered; duplicates are corrected
  immediately through the worksheet change handler. Every INPUT row's
  Requirement ID mirrors its generated row ID; the operator does not type or
  maintain either value.
  Percent and basis columns are invSys-owned calculated columns. INPUT rows are
  partitioned by normalized UOM; each row calculates from the subtotal of its
  own UOM group, and formulas are restored before retrieval rather than accepted
  as operator-authored percentages. For
  example, 100 lb + 200 lb +
  11.2 lb + 300 lb has a 611.2 lb batch basis and displays approximately
  16.4%, 32.7%, 1.8%, and 49.1%, totaling 100.0% for the LB group. A Process may
  also contain other groups such as two EA packaging requirements; those rows
  use an EA basis of 2 and display 50.0% each. Every populated UOM group must
  total 100.0% independently. Retrieval must not add unlike UOM quantities,
  invent a mass/count conversion, or reject a valid mixed-UOM assembly Process.
  Recipe connections remain UOM-compatible and routed UOM transformation still
  requires an explicit conversion Process. The approved Slice 4bb external-stock
  allocation conversion is the narrow exception; it does not alter this
  worksheet calculation or Recipe-edge rule.
- OUTPUT rows expose a locked/generated Design ID and version derived from the
  owning Process/Output identities. **Name** remains the output definition's
  descriptive name. **Acceptable Managed Item 1** is the OUTPUT row's visible
  managed-item selector; for OUTPUT it represents the one produced managed
  item, not an input alternative. Production Item Search opens only from an
  **Acceptable Managed Item n** cell. For OUTPUT that means **Acceptable Managed
  Item 1**; entering it by mouse, Tab, or Enter invokes the same Core
  item-search interaction as INPUT and fills the visible managed item plus the
  hidden, system-managed **Output SKU** cell. Name, Qty, UOM, and every other
  Process cell never opens item search. A selected managed SKU is required on
  retrieval. The worksheet has no operator-authored Item Code column and does
  not retain a source inventory `System_Key`.
- INPUT rows expose Ingredient Assignment in the same Process table as numbered
  pairs: **Acceptable Managed Item 1** plus its hidden managed SKU, followed by
  **Acceptable Managed Item 2**, **3**, **4**, and further pairs added on
  demand. Existing assignments are exported horizontally against their owning
  generated Requirement ID. Entering any acceptable-item cell by mouse, Tab,
  or Enter invokes the existing Core item-search interaction and fills that
  exact numbered managed item/SKU pair without allocating a physical
  `System_Key`. D14's normalized-header rule also applies when Core identifies
  that selected pair during commit: changed header case or surrounding spaces
  must not leave the visible item and hidden paired SKU inconsistent, or redirect
  the commit to another pair. Other pairs and unknown columns remain unchanged.
  This clarifies the existing D4/D14/D15 selection contract; ownership, supported
  record types, inventory allocation and save behavior are unchanged.
  Historical vertical `ALTERNATIVE` rows remain import-compatible
  but are not the primary operator layout.
- UOM cells use an in-cell dropdown sourced from the current warehouse **Recipe
  UOM Catalog** maintained in Settings. Retrieval rejects a UOM absent from
  that catalog, in addition to the compatible-common-basis checks.
- Retrieve accepts one selected table or the distinct invSys Process tables
  intersected by a Ctrl+click multi-area selection in the captured workbook.
  It validates every selected table, imports each successful definition through
  the same public Process DRAFT-save authority used by the form, and removes
  only a table whose DRAFT save is confirmed. Failed and unselected tables
  remain for correction. Selection area order is not authority; imports run in
  deterministic worksheet/table order. A saved/released Process sent for
  editing becomes a new generated DRAFT version; no immutable version is
  rewritten. Release and obsolete remain explicit operator actions.

**Recipe graph contract:**
```text
Each Recipe version declares:
  RecipeId, RecipeVersion, RecipeName, Description, Status
  selected exact ProcessId/ProcessVersion nodes
  directed edges from Process OutputId to downstream RequirementId
  an explicit execution order consistent with the graph
```
- A requirement is resolved either by one compatible upstream output edge or,
  for an external inventory input, by at least one acceptable managed SKU
  alternative. It cannot consume both paths implicitly.
- One Process may expose multiple outputs. Any output may feed one or more later
  requirements. Unconnected output quantity remains finished/co-product
  inventory. The sum of quantities routed from one output may not exceed that
  output's scaled yield.
- Recipe Designer presents each connection output by its Process output name,
  which is the operator's business-facing identity. The generated `OutputId`
  remains hidden control/domain identity and is the exact value persisted on
  the Recipe edge; changing the display must never replace or regenerate that
  ID.
- Recipe Designer likewise presents selected Process nodes and downstream
  requirements by their operator-facing names. Generated Process, node,
  Output, and Requirement IDs remain hidden selection/persistence keys; they
  are not primary list or dropdown labels.
- The Released Processes and Recipe Process Nodes lists appear above one
  full-width Connections list. Each list has aligned column headers. The
  connection editor is labelled **Upstream Process / Output / Downstream
  Process / Input Requirement / Qty / % / UOM**, and the Connections
  projection displays those same names/values without exposing the generated
  edge keys. The upstream and downstream Process must be different Recipe
  nodes; a same-node connection is an invalid circular self-reference.
- A final or co-product output requires no terminal connection. Leaving it
  unconnected is the explicit instruction to create its unconsumed produced
  quantity as managed finished/co-product inventory; Recipe Designer must say
  this directly rather than imply that a final downstream requirement is
  missing.
- Recipe Designer is output-first. The operator selects a producing Process
  and one of its outputs; **Feeds Process** then offers only selected Recipe
  nodes having exactly one compatible unresolved requirement for that output.
  Compatibility requires matching UOM and an Ingredients Assignment
  alternative whose managed item/SKU identity matches the output item
  identity. invSys binds the matching `RequirementId` internally; Recipe
  Designer does not make the operator browse an arbitrary downstream
  ingredient list or default to the next Process node.
- The primary Recipe graph projection is **Output Flow**, not a raw edge table.
  It displays **Stage / Produced by / Output / Feeds Process / Output Qty /
  Yield % / UOM** and includes unconnected outputs as **Finished inventory**
  rows. Output Qty, Yield %, and UOM always come from the producing Process
  output definition; they never display the quantity or percentage consumed by
  the downstream requirement. The connection editor separately labels those
  edge values **Required Qty / Required % / UOM** and retains them as hidden
  output-to-requirement binding data. Two or more
  independent outputs may appear in the same stage and converge on different
  requirements of one later Process; that later Process output may then feed
  another stage. Multiple outgoing connections from one output remain valid.
- **Auto Order** derives deterministic topological execution order and visible
  stages from the output graph. Independent Processes may share one visible
  stage even though their persisted `ExecutionOrdinal` values remain unique
  for deterministic execution. Cycles, same-node edges, ambiguous compatible
  requirements, and backward dependencies remain invalid.
- Connection UOM is selected from the current warehouse **Recipe UOM Catalog**
  maintained in Settings. Recipe Designer does not accept a free-text UOM for
  a new or updated connection.
- A quantity-defined Process output with no explicit percentage is normalized
  as **Yield % = 100** and **Yield basis quantity = Output Qty**. Process
  Designer shows those defaults, preserves an explicitly entered percentage
  and positive yield basis through Update/save/reload, and never clears valid
  output-yield fields as a side effect of Update.
- Output/requirement connections validate item/design compatibility, UOM,
  quantity/yield basis, and execution order. Recipe release fails for an
  unresolved requirement, missing/obsolete/unreleased Process version,
  incompatible connection, nonpositive quantity, over-allocation, or circular
  dependency. The validated execution order is a deterministic topological
  order; a user order that contradicts the graph is rejected.

**Production Run - List contract:**
- A run selects one released Recipe version and a batch scale from `0.001%`
  through `1000%`, inclusive. Scaling applies consistently to every external
  input requirement, Process output yield, connection quantity, and
  finished/co-product balance.
- The primary run-plan projection shows the complete released multi-Process
  Recipe in validated execution order, with operator-facing Process and
  requirement/output names, line type, scaled quantity, percentage, UOM, and
  an explicit execution status. Status uses operator-visible wording such as
  **READY**, **NEEDS ALLOCATION**, **WAITING UPSTREAM**, **! INSUFFICIENT**, and
  **COMPLETE**; an insufficient line must remain conspicuous in the complete
  plan even when another Process is selected and runnable.
  Allocation controls may filter one Process, but the default plan view must
  not imply that a multi-Process Recipe is a single-Process run. External
  inventory choices identify their owning Process by name while retaining
  hidden node and requirement identities.
- Production Run executes one selected Process at a time. Check In validates
  only that Process's external exact-key allocations, run location, and routed
  upstream requirements. An unresolved or insufficient input belonging only
  to another Process remains visible in the complete run plan but does not
  block the selected Process. A Process with an incoming Recipe connection is
  runnable only after the producing upstream Process has completed and its
  exact output key retains enough quantity for the routed commitment.
  D13 verification,2026-10-01: the Complete Run handler's empty-selection
  whole-run fallback produced55 PASS/4 FAIL, including actual inventory consumption.
  The D15 correction refuses before note/output staging and removes that fallback;
  the packaged one-Process positive/unselected-refusal gate then passes59/59.
  The existing owner wording is `Choose one Process before Complete Run.`
  The new unpromoted complete-selection01 candidate passes cold startup/five
  compiles with only frmProduction changed among283 packaged components. Both
  RED/GREEN captures and normal shutdown/delayed zero native audits are verified.
  Static metrics retain procedures/dynamic calls with one fewer runtime line;
  three schemas/377 PowerShell parses and all28 non-growing module caps pass.
  This corrects implementation to D15; it introduces no whole-run alternative or
  Complete Run activity contract. Subsequent focused and broader verification is
  recorded below; full Release1 acceptance on the new candidate remains pending.
  Follow-up verification on the unchanged candidate retains all629 Check In
  checks and expands the completion gate to68/68, preserving its59 earlier
  checks. A two-Process fixture proves only the selected, allocated Process
  completes; the other remains visibly unallocated and the batch incomplete.
  Exact selected inputs/output, custom workbook values, five compiles, static
  limits, three reviewed captures and normal closure/delayed zero audits pass.
  The second output row is only partly visible in the populated capture;
  populated-list scrolling/usability remains unverified. Broader verification on
  the same pins passes smoke86/86, full-chain32/32, live-role48/48 and warehouse
  creation15/15, preserving prior ordered PASS results. Layout18 requested pairs/
  six activated pages/two actual sizes preserves geometry; six new empty Run List/
  Settings captures were reviewed. Settings/packages/tracked reports are preserved
  or restored, Excel closed and delayed native audits zero. These captures do not
  establish populated scrolling or multiline acceptance. Exact evidence is in
  `tests/integration/plan022_slice4be_production_complete_results.md`.
  Interruption/partial-submission, tracking and full human/NAS acceptance remain open.
- The selected Process's ordered instructions are visible on Production Run -
  List during allocation, Check In, and completion. The acceptable-inventory
  list shows at least eight ordinary rows at the default form size.
- Release 1 may expose a disabled **Scale from target output Qty (coming
  later)** option. It is an explicit future-work stub only: it must not alter
  the released Recipe, batch scale, allocations, or run quantities until a
  later approved contract and D13 implementation slice defines that solver.
- Before Check In or completion, the run resolves every external requirement's
  acceptable alternatives against the current inventory read model and
  presents one stock-choice row per compatible managed SKU/UOM/Location/
  Condition bucket, not one row per receipt entity. The stock row displays the
  bucket's summed available quantity and keeps contributing exact keys hidden.
  Applying a quantity deterministically expands that stock choice across the
  exact available `System_Key` entities in the bucket. Allocation may span
  several compatible entities but may not overdraw, cross Location/Condition,
  cross an undeclared SKU alternative, or queue an aggregate identity as an
  event key. Inventory Check and completion retain the expanded exact keys.
- The run plan also allocates one new `System_Key` for every Process output
  instance before its create event is queued. A routed intermediate output is
  first created under that key and later consumed from the same exact key by
  downstream Process execution. Any unconsumed balance remains managed
  finished/co-product inventory.
- **Acceptable Inventory For Run** remains an external-stock allocation surface:
  an incoming Recipe connection is never a selectable stock row. After Check
  In, **Inventory Check** also shows one read-only routed-input row for every
  incoming connection of the selected Process. That row identifies the
  downstream requirement, producing Process/output, exact produced
  `System_Key`, committed quantity, UOM, and current remaining balance. It is
  audit information, not an editable allocation; it survives Process selection,
  Refresh, and normal navigation while the same loaded Recipe version, RunId,
  and batch remain active.
- The released definition and batch scale calculate each output's planned
  quantity. Before completion, the operator-entered actual quantity must be positive
  for every output row through **Actual Output**. That operator-entered actual
  quantity, not the planned definition quantity, is the quantity created as managed
  inventory under the output's new `System_Key`. A routed output's actual
  quantity may not be smaller than its committed downstream quantity. After
  completion, Production Output retains a separate row for that Process output
  and batch instead of overwriting the prior batch. **Last Actual** displays the
  row's exact completed quantity, **Used Goods** displays the scaled input goods
  consumed by that Process for the batch as a deterministic, normalized-UOM
  grouped summary (for example, `5 LB; 12 EA`). It must never add unlike UOMs
  into a unitless numeric total; every output row of the same Process/batch
  displays the same grouped summary. **Process Total** displays cumulative actual output for the same Process/output/UOM
  across the retained rows. The active unfinished batch remains a separate
  selectable row for Actual Output staging; advancing clears only the new
  batch's staged quantities. Each retained row preserves its own recall and new
  output `System_Key`.
- **Actual Output is authoritative; Planned is comparative.** Release 1 does
  not derive, enforce, or reconcile an input-to-output mass balance: evaporation,
  dust/obliteration, measurement variation, water added during processing, and
  other physical factors are represented only by the operator's measured actual
  output. When effective output regulation is enabled, its FloorQty and
  CeilingQty scale with the batch. Completion requires the actual to be within
  that scaled interval and to satisfy every routed downstream commitment. The
  effective lower bound is `max(scaled FloorQty, total routed commitment)`;
  the effective upper bound is scaled CeilingQty. Recipe release rejects an
  enabled range whose ceiling is smaller than the output's total routed
  commitment, because no compliant actual could satisfy that route. A floor
  lower than a routed commitment is valid and merely becomes non-operative for
  that run; it never authorizes an implicit shortfall. With regulation disabled,
  the existing positive-actual and exact routed-commitment rules continue.
- Production inventory projections honor catalog quantity mode. When the exact
  managed item/SKU is marked `TRACK_QTY=FALSE` or `ITEM_KIND=UTILITY`, the Run
  palette **Inv** column and Inventory Check display **Utility**, never a stale
  or historical numeric balance. The required quantity continues to record
  measured usage, and the Inventory Domain applies the existing non-counted
  event rule rather than decrementing a finite on-hand balance.
- Execution follows the validated Recipe dependency order while allowing
  independent READY Processes in the same stage to be completed in either
  order. Completing the selected Process consumes only its allocated external
  inputs and completed upstream output commitments, then creates all outputs
  declared by that Process. The batch becomes complete only after every Recipe
  Process completes. Selected-Process completion is rejected when its own
  inventory is insufficient, an allocation is stale, an upstream output is
  missing/insufficient, an output key is missing/duplicated, or its actual
  quantities violate the released definition. Deficiencies belonging only to
  unselected Processes do not reject the selected Process.
- Correlated Production events preserve `RunId`, Recipe identity, Process
  identity/execution ordinal, exact input allocations, every output key,
  planned/scaled and operator-entered actual quantities, UOM, location,
  condition, persistence summary, and processor visibility. The processor
  remains the only canonical inventory writer.
- Each active Recipe version/RunId/batch has one optional **Batch Note**. The
  operator may set it before that batch's first Check In; the first Check In
  freezes the exact text for that batch. Every production input-consume and
  output-create event for the batch carries that frozen note as correlated
  audit detail. Refresh and Process navigation retain it; Next Batch and Clear
  Run begin a distinct blank note. The note neither changes quantities nor
  relaxes output-regulation, UOM, route, or exact-key rules.
- Published operator Events label the resulting inventory actions as
  **Production Input Consumed** and **Production Output Created**, with
  Recipe/Process/run references. Design save/release/obsolete history remains
  Designs Domain audit data and does not impersonate an inventory action.

**D13 gate:** Before changing Production forms, schemas, Designs Domain,
run-session/completion services, event builders, processor routing, or Inventory
Domain apply behavior, write and observe meaningful RED through the same public
launcher and form handlers used by operators. At minimum the focused range must
cover Process save/release/obsolete/reuse, mandatory multi-output validation,
Recipe graph connections and cycle/unresolved/quantity/order rejection,
ingredient alternatives, `0.001%`/`100%`/`1000%` scaling, exact-key sufficiency
and allocation, one fresh key per output, routed intermediate consumption,
finished/co-product balances, two consecutive batches, persistence summaries,
and published Production event visibility. Changes to generated design IDs or
the Process worksheet workbench additionally require RED/GREEN through
`mProduction.BtnOpenProductionForm` and the actual Process Designer
create/retrieve handlers, including multiple simultaneous tables, selected-
table binding, Record Type validation, calculated percentages, generated output
identity, text-safe generated Requirement IDs, catalog-backed UOM validation,
actual item-search form opening, numbered alternative projection, mixed-UOM
group calculation and retrieval, save/reopen discovery, Ctrl+click multi-table
DRAFT import, selected-table deletion, and failed-retrieve preservation.

---
## System Topology (Release 1: VBA-Only)
```mermaid
flowchart TB
  subgraph Warehouse1["Warehouse 1 (LAN-first)"]
    W1Stations["Receiving/Shipping/Production stations\ninvSys.Operations.xlam"]
    W1Inbox["Station inbox workbooks\ninvSys.Inbox.*.xlsb"]
    W1Proc["Processor (VBA)\nCore.Processor"]
    W1Auth[WH1.invSys.Auth.xlsb]
    W1Inv[WH1.invSys.Data.Inventory.xlsb]
    W1Des[WH1.invSys.Data.Designs.xlsb]
    W1Out[WH1.Outbox.Events.xlsb]
    W1Snap[WH1.invSys.Snapshot.Inventory.xlsb]

    W1Stations --> W1Inbox
    W1Inbox --> W1Proc
    W1Proc --> W1Auth
    W1Proc --> W1Inv
    W1Proc --> W1Des
    W1Proc --> W1Out
    W1Proc --> W1Snap
  end

  subgraph SharePoint["SharePoint team library"]
    SPEvents[Events]
    SPSnaps[Snapshots]
    SPGlobal[Global]
  end

  W1Out -. sync .-> SPEvents
  W1Snap -. sync .-> SPSnaps

  subgraph HQ["HQ Aggregation (VBA)"]
    HQAgg["invSys.HQ.Aggregator.xlsm"]
    HQGlobal["invSys.Global.InventorySnapshot.xlsb"]
  end

  SPSnaps --> HQAgg --> HQGlobal
  HQGlobal -. publish .-> SPGlobal
```
**Note:** Warehouses 2..N follow the same pattern as Warehouse 1.

---
## HQ Aggregation (Release 1)
**Purpose:** Provide cross-warehouse visibility by consolidating published warehouse snapshots into a global snapshot workbook.
**Implementation:** Excel workbook `invSys.HQ.Aggregator.xlsm` with VBA modules.
**Inputs:** `WHx.invSys.Snapshot.Inventory.xlsb` (and designs snapshot if enabled) from the SharePoint team document library.
**Output:** `invSys.Global.InventorySnapshot.xlsb` (read-only, for reporting).
**Execution:** Admin XLAM command or Windows Task Scheduler / `Application.OnTime` runs `RunHQAggregation` inside Excel.
**Safety:** Copy each snapshot to a local temp folder before opening to avoid partial-sync reads.
**Limitations:** Single-threaded VBA; runtime scales with number of warehouses and rows.

**VBA Outline:**
```vba
Sub RunHQAggregation()
    Dim whIds() As String
    whIds = LoadWarehouseIds()
    ClearGlobalSnapshot
    Dim whId As Variant
    For Each whId In whIds
        AppendWarehouseSnapshot CStr(whId)
    Next
    SaveGlobalSnapshot
End Sub
```

---
## Backup and Restore (Release 1)
**Goal:** Simple, reliable copies of critical workbooks using VBA and SharePoint storage.
**Backed up workbooks:** `WHx.invSys.Auth.xlsb`, `WHx.invSys.Config.xlsb`, `WHx.invSys.Data.Inventory.xlsb`, `WHx.invSys.Data.Designs.xlsb` (if enabled), `WHx.invSys.Snapshot.*.xlsb`.
**Method:** `Workbook.SaveCopyAs` to a timestamped folder in the SharePoint team document library (e.g., `/Backups/WH1/2026-02-03/`).
**Cadence:** Daily (or per shift) via Admin XLAM or Task Scheduler.

**Restore playbook:**
1. Close Excel and remove the damaged workbook.
2. Copy the latest backup into the warehouse root.
3. Open the workbook; on-open schema self-heal recreates missing tables/columns.
4. Run processor in validate-only mode; then resume normal processing.

**R1 requirement:** Workbooks must auto-regenerate required tables/columns on open so users can recover after accidental deletions.

---
## Schema Validation (Release 1)
**Goal:** Ensure required tables/columns exist and self-heal on open.
**Mechanism:** VBA schema manifest per workbook (stored in Config or embedded in domain XLAM) describing required tables, columns, types, and defaults.
**When:** On workbook open and before processor apply.

**Rules:**
- Missing tables/columns are recreated with defaults.
- Extra columns are preserved but not relied upon by the system.
- Required headers are color-coded and locked to prevent edits.

---
## Item Search (Release 1)
**Goal:** Fast, local search without external services.
**Strategy:** Build a cached index table (e.g., `tblItemSearchIndex`) from Inventory and Designs data at open and after processor apply. Load into a `Scripting.Dictionary` for instant lookup. Put normalization, index query, and role filtering in `Core.ItemSearch`.
**UI:** Core owns one runtime-built `frmItemSearch`. Receiving, Shipping, Production, and Admin select role-aware columns/default filters when opening it. Empty role-named form copies are prohibited. Search keys remain normalized (SKU, name, alt codes).
**Performance:** Target sub-second results for thousands of rows on standard warehouse PCs.

### Viewer (Release 1)
**Goal:** Give a signed-in operator an at-a-glance, read-only view of current local inventory levels without opening Receiving, Production, or Shipping.
**Authority:** The Operations Viewer is a projection only. It reads the current published warehouse inventory snapshot on explicit refresh, reports its freshness, and never writes, repairs, processes, or refreshes an authority workbook.
**UI:** The Operations ribbon exposes **Viewer** to every signed-in user. Its resizable modeless form supports local search and displays item code, item name, UOM, quantity, location, and condition. Repeated launch reuses the same form instance for the selected warehouse. Its Events headers use the same calculated column geometry as its list, so each heading is readable and exactly aligned with its displayed values.
**Current Events scope:** The R1 Viewer may expose a bounded, read-only Events page sourced from the published snapshot projection. Explicit Refresh must replace its visible rows with the newest published projection without processing or mutating authority data. The page reports meaningful operator control actions, not backend mechanics that merely occur while carrying out an action. Operator-facing **Shipment Held** rows represent actual Hold actions/currently held shipments only. The internal `SHIP_RESERVE` event written by an ordinary Shipping Add is staging/reservation machinery, not evidence that the operator used Hold, and must not be rendered as **Shipment Held**. Shipping **Remove** remains visible because it records an operator-requested release of locked inventory even though its inventory delta is zero.
Production inventory actions are visible as **Production Input Consumed** and
**Production Output Created**. Their details identify the correlated Recipe,
Process, run, and exact entity key without exposing design lifecycle events as
inventory mutations.
Audited `ADMIN_INVENTORY_ADJUST` retirement actions are visible as **Inventory
Adjustment**. Their reference/details retain the selected SKU, reason, and exact
entity evidence while the retired entities remain absent from active Inventory
levels and managed-item pickers.
**Current Events filters:** On first use, the R1 Events page defaults to **All** published dates. On explicit Refresh, an operator may apply a rolling **Day** (1-day), **Week** (7-day), **Month** (30-day), or typed positive whole-number-of-days window; the date window combines with the existing local text search and never applies to the Inventory page. Custom values are bounded to 1-36500 days. Each valid applied range is remembered per Windows user and restored when the Viewer is opened again, including after an Excel restart; an invalid persisted value falls back to **All**. The preference is local UI state and is never written to warehouse authority data. These convenience filters operate on the loaded read-only projection and do not add processing or write authority.
**Viewer list export:** The Viewer includes a **ListBox->Table** tab. The
operator enters the name of a currently open, declared list box and clicks
**Export ListBox to Table**. Viewer resolves that named visible list surface and
writes its currently loaded displayed rows, visible column headings, and values
to a new worksheet table. It never refreshes a projection, reads or writes
warehouse authority, includes hidden identity/internal columns, or implies that
an exported sheet is managed inventory. The entry may name a declared Viewer,
Receiving, Production, or Shipping/Boxing list surface, so it is not tied to
one operation. A declared Admin list surface resolves only for an authenticated
Administrator. The export is a user-requested copy of the existing operator
projection, not an Admin action or a history/archive facility.
**Comprehensive Events and Action Paths (R1 approved 2026-09-07):** D18
replaces the former after-R1 deferral with a bounded comprehensive Operations/
Admin projection, How-To/Diagnostic Action Paths and dedicated Event Tracking
Settings. The current accepted Viewer behaviors above remain protecting
regressions while that approved extension is implemented under D13. Contract
approval is distinct from implementation and visible acceptance.

---
## Monitoring and Alerts (Release 1)
**Goal:** Provide operational visibility using Excel-native tools.
**Dashboard:** Admin XLAM shows processor status, inbox backlog counts, last run timestamps, last error, lock status, and outbox sync health.
**Logging:** Append to log tables in the admin console workbook or a dedicated log sheet in warehouse data workbooks.
**Alerts:** Optional VBA email via Outlook (if available) for failures/threshold breaches; otherwise log-only.

---
## SharePoint Folder Structure
```mermaid
flowchart TB
  ROOT["SharePoint: /invSys"]
  ROOT --> ADDINS[Addins]
  ROOT --> EVENTS[Events]
  ROOT --> SNAP[Snapshots]
  ROOT --> GLOBAL[Global]
  ROOT --> CONFIG[Config]
  ROOT --> AUTH[Auth]
  ROOT --> BACKUPS[Backups]
  ROOT --> DOCS[Docs]

  ADDINS --> ADDINSCURRENT[Current]
  ADDINS --> ADDINSARCHIVE[Archive]
  ADDINSCURRENT --> XLAMCORE[invSys.Core.xlam]
  ADDINSCURRENT --> XLAMINV[invSys.Inventory.Domain.xlam]
  ADDINSCURRENT --> XLAMDES[invSys.Designs.Domain.xlam]
  ADDINSCURRENT --> XLAMOPS[invSys.Operations.xlam]
  ADDINSCURRENT --> XLAMADMIN[invSys.Admin.xlam]

  EVENTS --> EWH1[WH1.Outbox.Events.xlsb]
  EVENTS --> EWH2[WH2.Outbox.Events.xlsb]
  SNAP --> SWH1[WH1.invSys.Snapshot.Inventory.xlsb]
  SNAP --> SWH2[WH2.invSys.Snapshot.Inventory.xlsb]
  GLOBAL --> GINV[invSys.Global.InventorySnapshot.xlsb]
  GLOBAL --> GDES[invSys.Global.DesignsSnapshot.xlsb]
  CONFIG --> CWH1[WH1.invSys.Config.xlsb]
  AUTH --> AWH1[WH1.invSys.Auth.xlsb]
  BACKUPS --> BWH1[WH1/2026-02-03/...]
```
**Note:** Inbox workbooks live on local station PCs and are not stored in SharePoint.

---
## Repository Structure
```mermaid
flowchart TB
  ROOT["invSys repo root"]
  ROOT --> SRC[src]
  ROOT --> DOCS["0 plan docs"]
  ROOT --> TOOLS[tools]
  ROOT --> TESTS[tests]
  ROOT --> DEPLOY[deploy]
  ROOT --> ASSETS[assets]

  SRC --> CORE[Core]
  SRC --> INVDOM[InventoryDomain]
  SRC --> DESDOM[DesignsDomain]
  SRC --> OPS[Operations]
  SRC --> ADMIN[Admin]

  CORE --> COREM[Modules]
  CORE --> COREC[ClassModules]
  OPS --> OPSRECV[Receiving modules and forms]
  OPS --> OPSPROD[Production modules and forms]
  OPS --> OPSSHIP[Shipping modules and forms]
  OPS --> OPSR[Shared Operations Ribbon]
```
**Tools (R1):** `export-vba.ps1`, `build-xlam.ps1`.

**Build granularity:** `build-xlam.ps1` must support a project-selection mode. During role development it may build the complete `invSys.Operations.xlam` project plus any explicitly changed Core/Domain dependency. It must not claim to deploy an individual VBA module. Full integration and release validation always builds the five-package set defined by D12.

---
## Component Dependency Graph
```mermaid
graph TD
  Config["Core.Config - VBA"]
  Auth["Core.Auth - VBA"]
  Lock["Core.LockManager - VBA"]
  Proc["Core.Processor - VBA"]
  InvSchema["InventoryDomain.Schema - VBA"]
  InvApply["InventoryDomain.Apply - VBA"]
  DesSchema["DesignsDomain.Schema - VBA"]
  DesApply["DesignsDomain.Apply - VBA"]
  subgraph OpsXLAM["invSys.Operations.xlam"]
    RecvUI["Receiving.UI - VBA"]
    ProdUI["Production.UI - VBA"]
    ShipUI["Shipping.UI - VBA"]
    OpsRibbon["Operations RibbonX"]
  end
  AdminUI["Admin.UI - VBA"]
  HQVBA["HQ Aggregator - VBA"]

  Config --> Auth
  Config --> Lock
  Auth --> RecvUI
  Auth --> ShipUI
  Auth --> ProdUI
  OpsRibbon --> RecvUI
  OpsRibbon --> ShipUI
  OpsRibbon --> ProdUI
  RecvUI --> Proc
  ShipUI --> Proc
  ProdUI --> Proc
  Auth --> Proc
  Lock --> Proc
  InvSchema --> InvApply
  DesSchema --> DesApply
  InvApply --> Proc
  DesApply --> Proc
  Proc --> AdminUI
  Proc --> WHOut[WHx.Outbox.Events.xlsb]
  Proc --> WHSnap[WHx.invSys.Snapshot.Inventory.xlsb]
  WHSnap --> HQVBA

  style Config fill:#fbc02d,stroke:#f9a825,color:#000
  style Auth fill:#616161,stroke:#424242,color:#fff
  style Lock fill:#1f78b4,stroke:#0b4f6c,color:#fff
  style Proc fill:#424242,stroke:#1b1b1b,color:#fff
  style InvSchema fill:#00897b,stroke:#00695c,color:#fff
  style InvApply fill:#00897b,stroke:#00695c,color:#fff
  style DesSchema fill:#00897b,stroke:#00695c,color:#fff
  style DesApply fill:#00897b,stroke:#00695c,color:#fff
  style RecvUI fill:#6a1b9a,stroke:#4a148c,color:#fff
  style ShipUI fill:#6a1b9a,stroke:#4a148c,color:#fff
  style ProdUI fill:#6a1b9a,stroke:#4a148c,color:#fff
  style OpsRibbon fill:#6a1b9a,stroke:#4a148c,color:#fff
  style AdminUI fill:#6a1b9a,stroke:#4a148c,color:#fff
  style HQVBA fill:#424242,stroke:#1b1b1b,color:#fff
```

---
## Workflows and Sequences
### Workflow 1: Warehouse Processor Batch Application (VBA - Release 1)
```mermaid
sequenceDiagram
  participant Admin
  participant AdminUI as Admin UI
  participant Processor as Core.Processor
  participant LockMgr as Core.LockManager
  participant InboxWB as Inbox Workbooks
  participant InvDomain as InventoryDomain
  participant InvDB as WHx.invSys.Data.Inventory.xlsb
  participant OutboxWB as WHx.Outbox.Events.xlsb

  Admin->>AdminUI: Click Run Processor
  AdminUI->>Processor: RunBatch warehouseId, batchSize=500
  Processor->>LockMgr: AcquireLock INVENTORY warehouseId

  alt Lock Acquired
    LockMgr-->>Processor: TRUE (expires in 3 min)
    Processor->>LockMgr: UpdateHeartbeat INVENTORY
    Note over LockMgr: Set ExpiresAtUTC = Now + 3 min
    Processor->>InboxWB: Read events WHERE Status=NEW\nORDER BY CreatedAtUTC LIMIT 500

    loop For each event
      Processor->>InvDomain: ApplyEvent evt
      Note over Processor,InvDomain: EventType = RECEIVE | SHIP | PROD

      alt Already Applied
        InvDomain->>InvDB: Check tblAppliedEvents EventID
        InvDomain-->>Processor: SKIP_DUP
        Processor->>InboxWB: UPDATE Status = SKIP_DUP
      else Apply Success
        InvDomain->>InvDB: INSERT tblInventoryLog
        InvDomain->>InvDB: INSERT tblAppliedEvents
        InvDomain-->>Processor: APPLIED
        Processor->>OutboxWB: INSERT tblOutboxEvents
        Processor->>InboxWB: UPDATE Status = PROCESSED
      else Apply Failed
        InvDomain-->>Processor: POISON ErrorCode INVALID_SKU
        Processor->>InboxWB: UPDATE Status = POISON\nErrorMessage RetryCount++
      end
    end

    Processor->>LockMgr: ReleaseLock INVENTORY
    Processor->>Processor: GenerateWarehouseSnapshot (VBA)
    Note over Processor: Copy snapshot to SharePoint if online
    Processor-->>AdminUI: Batch complete
  else Lock Held by Another Processor
    LockMgr-->>Processor: FALSE
    Processor-->>AdminUI: Error: Processor already running
  end
```

---
## Development Roadmap (Release 1: VBA-Only)
### Phase 1: Foundation
**Goal:** Core infrastructure + basic domain schemas

**Tasks:**
- [x] Set up repository structure
- [x] Build Core.Config module
- [x] Build Core.Auth module (workbook-based, PIN deferred to Phase 2)
- [x] Build InventoryDomain.Schema with self-repair
- [x] Create sample `WH1.invSys.Auth.xlsb` and `WH1.invSys.Config.xlsb` workbooks

**Tests:**
- [x] Test: Core.Config precedence resolves `Station -> Warehouse -> Default` and required keys fail closed
- [x] Test: Core.Auth capability check returns ALLOW/DENY for scoped warehouse/station cases
- [x] Test: Inventory schema self-heal recreates missing required table/column definitions

**Deliverables:**
- [x] Core and InventoryDomain XLAMs load config and validate schemas

**Execution Evidence:** `tests/unit/phase1_test_results.md` (14 passed, 0 failed on 2026-03-08)

---
### Phase 2: Event Processing
**Goal:** Processor + domain event application for Receiving, Shipping, and Production

**Spec correction (3/8/26):** Phase 2 scope includes processor/domain handling for `RECEIVE`, `SHIP`, and `PROD`. This corrected scope is now implemented and validated in the phase 2.1 follow-through pass.

**Tasks:**
- [x] Build Core.LockManager module
- [x] Build Core.Processor batch loop
- [x] Build InventoryDomain.Apply (Receive events)
- [x] Build InventoryDomain.Apply (Shipping events)
- [x] Build InventoryDomain.Apply (Production events)
- [x] Create sample `invSys.Inbox.Receiving.S1.xlsb` workbook
- [x] Create sample `invSys.Inbox.Shipping.S1.xlsb` workbook
- [x] Create sample `invSys.Inbox.Production.S1.xlsb` workbook
- [x] Create sample `WH1.invSys.Data.Inventory.xlsb` workbook

**Tests:**
- [x] Test: AcquireLock/ReleaseLock + heartbeat lifecycle (`30s heartbeat`, `3 min expiry`)
- [x] Test: Receiving inbox row -> Run processor -> row appears in `tblInventoryLog` and `tblAppliedEvents`
- [x] Test: Duplicate EventID is marked `SKIP_DUP` and does not create duplicate inventory rows
- [x] Test: Shipping inbox row -> Run processor -> row appears in `tblInventoryLog` and `tblAppliedEvents`
- [x] Test: Production inbox row -> Run processor -> row appears in `tblInventoryLog` and `tblAppliedEvents`

**Deliverables:**
- [x] Working end-to-end event processing for Receiving, Shipping, and Production

**Execution Evidence:** `tests/unit/phase2_test_results.md` (28 passed, 0 failed at 2026-03-08 23:39:31 local time)

---
### Phase 3: Role UI
**Goal:** Receiving, Shipping, Production UIs

**Status note:** Phase 3 is complete for the intended incremental scope. Current implementation uses worksheet-driven role UI/buttons plus inbox event creation, capability gating, shared search logic with one role-profiled Core runtime form, isolated end-to-end role-flow coverage, and the consolidated Operations RibbonX surface plus Admin. Full workbook/table-backed user systems and XLAM operational hardening are deferred to Phase 6.

**Superseded packaging note (D12):** These completed tasks and their evidence describe the pre-v4.11 package layout. Receiving, Production, and Shipping now target one `invSys.Operations.xlam` package and one Operations ribbon; their separate internal UI and event-creator responsibilities remain valid.

**Tasks:**
- [x] Build RibbonX XML for all role XLAMs
- [x] Build Receiving.UI + EventCreator
- [x] Build Shipping.UI + EventCreator
- [x] Build Production.UI + EventCreator
- [x] Build role-specific item search forms for each role XLAM
- [x] Build shared `Core.ItemSearch` normalization/query/match logic
- [x] Build worksheet-button capability gating for role posting actions

**Tests:**
- [x] Test: Role buttons are disabled/hidden when required capability is missing
- [x] Test: Each role UI writes valid inbox events with required fields and normalized values
- [x] Test: UI -> Create events -> Process -> Verify domain logs for receiving/shipping/production

**Execution evidence:**
- [x] Phase 3 isolated Excel validation passed on March 9, 2026: `15 passed, 0 failed` in `tests/unit/phase3_test_results.md`
- [x] Ribbon tabs/buttons verified in visible Excel on March 15, 2026 for Receiving, Shipping, Production, and Admin XLAMs

**Deliverables:**
- [x] All role XLAMs functional with Ribbon controls

---
### Phase 4: Admin Tooling
**Goal:** Admin XLAM with orchestration console

**Status note:** Phase 4 is complete for the intended worksheet-based admin-console scope. Full workbook-backed admin operating surfaces and XLAM hardening remain in Phase 6.

**Tasks:**
- [x] Build Admin.UI main panel
- [x] Build break-lock functionality
- [x] Build poison queue viewer
- [x] Build manual reissue workflow
- [x] Build snapshot generation button

**Tests:**
- [x] Test: Break-lock requires `ADMIN_MAINT` and writes audit reason/timestamp
- [x] Test: Reissue from poison creates new `EventID` with `ParentEventId` link to original row
- [x] Test: Admin run + reissue + rerun completes without duplicate apply side effects

**Execution evidence:**
- [x] Phase 4 isolated Excel validation passed on March 15, 2026: `4 passed, 0 failed` in `tests/unit/phase4_test_results.md`

**Deliverables:**
- [x] Admin XLAM with full management capabilities

---
### Phase 5: Multi-Warehouse Sync
**Goal:** Outbox, VBA HQ aggregation, global snapshots

**Status note:** The workbook-driven multi-warehouse sync path is implemented and validated for manual publish/copy simulation. Windows Task Scheduler wiring is still pending, so the phase milestone remains open until scheduled execution is finished.

**Tasks:**
- [x] Build Outbox event writing in Processor (VBA)
- [x] Build VBA HQ aggregation macro (`invSys.HQ.Aggregator.xlsm`)
- [x] Build global snapshot generation logic (VBA)
- [ ] Configure Windows Task Scheduler for HQ aggregation

**Tests:**
- [x] Test: Outbox writes include applied metadata (`EventID`, `AppliedAtUTC`, `RunId`, source warehouse/station)
- [x] Test: SharePoint sync workflow (manual file copy simulation) publishes warehouse snapshots/events correctly
- [x] Test: WH1 + WH2 -> HQ aggregation -> Global snapshot preserves per-warehouse quantities

**Execution evidence:**
- [x] Phase 5 isolated Excel validation passed on March 16, 2026: `3 passed, 0 failed` in `tests/unit/phase5_test_results.md`

**Deliverables:**
- [x] Multi-warehouse sync with VBA-powered HQ Aggregator

---
### Phase 6: User Systems and XLAM Hardening
**Goal:** Full workbook-backed user systems and production-grade XLAM packaging

**Status note:** Phase 6 is in progress. The dependency-root bootstrap for canonical Core/Auth/Config runtime workbooks is implemented and validated, and packaged workflow automation is partially green, but the system is not yet operationally proven. Current evidence is still weighted toward controlled Excel automation. Single-account saved-workbook use is the minimum operator baseline; LAN, LAN + WAN, and central aggregation proving remain separate hardening gates. Phase 6 is also where D-NAS, D9, and D10 become operationally binding: Core must own shared NAS connection and warehouse target selection, operator `invSys` tables must prove themselves as snapshot-fed read models, and inventory projections must prove themselves as rebuildable non-authoritative views.

**v4.11 package gate:** All Phase 6 packaging, restart, ribbon, and role-workflow evidence produced before D12 is historical evidence for the underlying role behavior, not proof of the consolidated package. Phase 6 must be rerun against the five-XLAM package and the single Operations ribbon before v4.11 packaging can be marked complete.

**Phase 6 LAN operationalization note:** As of v4.7, the former standalone LAN addendum is merged into this Phase 6 section. The rules below are now part of the main authoritative spec and are binding for LAN user-system proving.

**Operational proving ladder (authoritative):**
1. **One-account use:** One Windows/Excel account with the applicable D12 package loaded: four XLAMs for operations-only use, or all five when Admin is under test. The operator works from saved `.xlsm` / `.xlsb` files.
2. **LAN use:** Multiple PCs within one warehouse share the same warehouse runtime path and processor model over the local network.
3. **LAN + WAN use:** Multiple warehouses and/or remote PCs operate with intermittent connectivity, SharePoint publication, and delayed synchronization.
4. **Central aggregation:** HQ aggregation and global snapshot production operate correctly against published warehouse artifacts.

**Phase 6 LAN operationalization requirements (binding):**
- LAN proving cannot be considered complete until NAS connection handling and warehouse target selection are moved into Core and exposed from the Operations ribbon (shared by Receiving, Production, and Shipping) and the Admin ribbon according to `D-NAS_Procedure_Contract.md`.
- Operations packaging is not complete until the three standalone role XLAMs are unregistered, absent from the deployed package, and proven unable to coexist accidentally with `invSys.Operations.xlam`.
- LAN station bootstrap is not complete until config, inbox, and shared-auth provisioning for the station user are complete.
- The operator-managed inventory list on each station is the local operator workbook's snapshot-fed `InventoryManagement!invSys` table, not a separate local catalog.
- When `FF_AutoSnapshot = true`, role workbooks must refresh on open, after successful post/write, and on the configured cadence without mutating local staging tables or workbook-local logs.
- `IsStale = True` must be surfaced visibly; operators must never be silently left on a stale read model.
- Role-visible inventory changes only appear through `post -> processor run -> canonical apply -> snapshot rebuild -> operator refresh`.
- LAN validation must prove both shell-level access and Excel/VBA workbook-open access to the snapshot path.
- `setup_lan_station.ps1` or its replacement bootstrap path must provision shared auth rows for the station user or fail clearly.
- Active-workbook refresh wrappers are not sufficient proof by themselves; deterministic validation must use workbook-targeted refresh paths.

**Phase 6 LAN operating model:**

### Shared warehouse runtime

One warehouse host owns the authoritative warehouse runtime path.

Example:
```text
X1-Pro-Ai
C:\invSys\WH1
\\X1-Pro-Ai\invSysWH1
\\192.168.1.5\invSysWH1
```

This shared warehouse runtime contains:
- `WH1.invSys.Config.xlsb`
- `WH1.invSys.Auth.xlsb`
- `WH1.invSys.Data.Inventory.xlsb`
- `WH1.invSys.Snapshot.Inventory.xlsb`
- `WH1.Outbox.Events.xlsb`
- other warehouse-authoritative runtime artifacts as needed

These files are warehouse-owned, not station-owned.

### Station-local operator context

Each LAN station owns:
- its local role operator workbook
- its own station inbox workbook
- optionally its own local config copy used for operator/runtime bootstrap

Example for Arctic-Raptor `S2`:
```text
Operator workbook:
C:\Users\justinwj\Documents\WH1_S2_Receiving_Operator.xlsb

Local station config copy:
C:\invSys\WH1\WH1.invSys.Config.xlsb

Station inbox root:
\\192.168.1.3\invSysStationS2

Station inbox workbook:
\\192.168.1.3\invSysStationS2\invSys.Inbox.Receiving.S2.xlsb
```

### Source-of-truth rule

The source of truth remains the canonical warehouse inventory workbook:
```text
WH1.invSys.Data.Inventory.xlsb
```

The snapshot workbook is not authoritative.

The operator `invSys` table is not authoritative.

The outbox is not authoritative.

### Managed inventory availability rule

The "managed inventory list" available to a role station is the local operator workbook's `InventoryManagement!invSys` table after snapshot refresh.

It is not a separate replicated catalog workbook.

It is not populated from local staging tables.

It is not station-private truth.

For a second station to have usable managed inventory:
1. the station must load the shared runtime config successfully
2. Excel on that station must be able to open the warehouse snapshot workbook
3. the operator workbook must refresh `InventoryManagement!invSys`
4. the operator workbook must be the active workbook if the active-workbook wrapper macro is used

Required validation:
```vb
?Application.Run("'invSys.Core.xlam'!modOperatorReadModel.RefreshInventoryReadModelForWorkbook", Workbooks("WH1_S2_Receiving_Operator.xlsb"), "WH1", "LOCAL")
True
```

```vb
?Workbooks("WH1_S2_Receiving_Operator.xlsb").Worksheets("InventoryManagement").ListObjects("invSys").ListRows.Count
```

Row count must be greater than zero for an inventory-populated warehouse.

### SMB and Excel access requirements

Windows shell access is not sufficient proof of Excel access.

The following all must be distinguished:
- PowerShell `Test-Path`
- File Explorer access
- VBA `FileSystemObject.FileExists`
- Excel `Workbooks.Open`

A station can pass shell checks and still fail Excel/VBA file opens.

SMB access must be authenticated with an explicit warehouse share account or another approved account with read/write permission.

Example:
```powershell
net use \\192.168.1.5\invSysWH1 /user:X1-PRO-AI\invsyslan * /persistent:yes
```

Validation ladder:

1. Shell-level
```powershell
Get-ChildItem "\\192.168.1.5\invSysWH1"
```

2. Excel/VBA file visibility
```vb
?CreateObject("Scripting.FileSystemObject").FileExists("\\192.168.1.5\invSysWH1\WH1.invSys.Snapshot.Inventory.xlsb")
```

3. Excel workbook open

Excel must be able to open the snapshot workbook without a 1004 open failure.

Mapped-drive fallback is allowed when Excel/VBA cannot reliably open the UNC path:
```powershell
net use W: \\192.168.1.5\invSysWH1 /user:X1-PRO-AI\invsyslan * /persistent:yes
```

Then station-local `PathDataRoot` may be:
```text
W:\
```

This is a station-local compatibility workaround, not a change to warehouse authority.

A mapped drive is not real until `net use` shows a `Local` drive letter mapping and File Explorer can browse it.

### Required end-user LAN bootstrap sequence

Warehouse host setup:
1. create and maintain the canonical warehouse runtime folder
2. share it over SMB
3. grant the designated LAN account the required read/write access
4. confirm the shared warehouse runtime contains config, auth, inventory, snapshot, and outbox files

Station setup:
1. install or copy the five rebuilt D12 `deploy/current` XLAMs locally
2. ensure access to the shared warehouse runtime via authenticated SMB
3. create and share the station inbox root if the processor must reach it over LAN
4. run station bootstrap to create:
   - local config copy
   - station inbox workbook
   - operator workbook
5. ensure shared auth grants the station user the required role capability
6. verify Excel can open the snapshot path
7. refresh the operator read model and confirm `invSys` row count is nonzero

Role-ready acceptance criteria:
- shared runtime reachable from station
- shared auth reachable from station
- station inbox reachable from warehouse processor
- operator workbook exists
- `invSys` refresh succeeds
- `invSys` shows rows
- current user has role capability

### Wrapper macro activation rule

`RefreshCurrentWorkbookInventoryReadModel` uses the active workbook context.

If the active workbook is:
- config
- auth
- snapshot
- any non-operator workbook

then the wrapper can correctly report:
```text
invSys table not found.
```

This is not necessarily a read-model failure.

For deterministic station operations:
- activate the operator workbook before using the active-workbook wrapper
- or use the workbook-targeted function directly

Preferred deterministic call:
```vb
?Application.Run("'invSys.Core.xlam'!modOperatorReadModel.RefreshInventoryReadModelForWorkbook", Workbooks("WH1_S2_Receiving_Operator.xlsb"), "WH1", "LOCAL")
```

### Role verb to event to `invSys` impact

The end-user-facing warehouse effect must be explicit. `invSys` does not change when the operator edits a local staging table. It changes only after:

```text
post -> processor run -> canonical apply -> snapshot rebuild -> operator refresh
```

| Role | Operator verb | Inbox/event path | Required capability | Expected `invSys` effect after successful refresh |
|---|---|---|---|---|
| Receiving | Add | `tblInboxReceive` / `RECEIVE` | `RECEIVE_POST` | quantity increases |
| Receiving | Return or Dump | `tblInboxReceive` / `RETURN` or `DUMP` against exact existing `System_Key` allocations | `RECEIVE_POST` | quantity decreases; identity, location, lot, and Condition are preserved |
| Shipping | Deduct | `tblInboxShip` / `SHIP` | `SHIP_POST` | quantity decreases |
| Production | Use | `tblInboxProd` / `PROD_CONSUME` | `PROD_POST` | exact allocated external or routed-intermediate entity quantity decreases |
| Production | Make | `tblInboxProd` / `PROD_COMPLETE` | `PROD_POST` | every declared Process output is created under its own new `System_Key`; unconsumed balances remain finished/co-product inventory |
| Admin or approved role | Adjust | warehouse event path / adjustment event | `ADJ_POST` | quantity increases or decreases with reason |

Role staging tables are not `invSys`.

Role staging is:
- local
- editable
- not authoritative

`invSys` is:
- snapshot-fed
- non-authoritative
- the operator-facing read model of current warehouse state

So the operator must understand:
- editing staging does not change `invSys`
- posting alone does not change `invSys`
- `invSys` changes only after processor + snapshot + refresh

### Operator workflow dependability requirements

Receiving, Production, and Shipping load from one version-coherent `invSys.Operations.xlam`. LAN acceptance therefore performs one Operations add-in load/version check while continuing to validate each role workflow, inbox, capability, and local staging surface independently.

Receiving is dependable on LAN only when:
- item picker loads from populated `InventoryManagement!invSys`
- `Confirm Writes` enqueues to the station inbox
- processor applies the event and rebuilds the snapshot
- both stations refresh to converged totals

Shipping is dependable on LAN only when:
- shipping staging remains local
- `invSys` refresh remains non-destructive
- `SHIP_POST` is granted to the station user
- shipment events serialize through the warehouse processor

Production is dependable on LAN only when:
- production staging remains local
- `invSys` refresh remains non-destructive
- `PROD_POST` is granted to the station user
- production events serialize through the warehouse processor

### Minimum LAN validation checklist

Station health:
- `modConfig.LoadConfig(warehouse, station)` returns `True`
- `PathDataRoot` resolves to an Excel-openable path
- `PathInboxRoot` resolves to the station inbox location
- `modAuth.LoadAuth(warehouse)` returns `True`
- `modAuth.CanPerform(roleCapability, currentUser, warehouse, station, ...)` returns `True`

Read-model health:
- snapshot workbook resolves
- snapshot table resolves
- snapshot row count is nonzero when warehouse has inventory
- `invSys` row count is nonzero

Write-path health:
- role post succeeds
- inbox row becomes `NEW`
- processor run marks it `PROCESSED`
- canonical inventory log records the event
- snapshot refresh exposes the change on both stations

Locking health:
- competing process attempts do not corrupt data
- one lane wins cleanly
- retry after release succeeds

### LAN troubleshooting matrix

Symptom: `invSys` table visually blank on second station
- Check `ListRows.Count`
- Check direct workbook-targeted refresh
- Check whether the operator workbook is active
- Likely causes: snapshot not reachable, wrapper targeting wrong workbook, or table populated but sheet focus/filters mislead the user

Symptom: `Snapshot workbook not found; operator read model marked stale.`
- Check station `PathDataRoot`
- Check shell access
- Check Excel/VBA `FileExists`
- Check Excel workbook open by path
- Likely causes: unauthenticated SMB session, mapped drive not real in Windows shell context, or Excel cannot open a UNC path even though PowerShell can

Symptom: `Current user lacks RECEIVE_POST capability.`
- Check `tblUsers`
- Check `tblCapabilities`
- Check current Windows user id
- Check whether station auth data was actually provisioned
- Likely cause: station user exists operationally but was never added to shared auth

Symptom: `invSys table not found.`
- Check which workbook is active
- Check whether the operator workbook is the current active workbook
- Likely cause: wrapper macro called while config, auth, or snapshot workbook is active

### LAN role-usage acceptance standard

LAN role usage is dependable only when all of the following are true:
1. Multiple stations can open role workbooks against one warehouse runtime.
2. Each station can refresh `invSys` from the warehouse snapshot without local workbook contamination.
3. Each station user has the required auth capability.
4. Each station posts only to its own inbox workbook.
5. Warehouse processor serializes canonical writes and snapshot rebuilds correctly.
6. Two stations converge to the same visible inventory totals after refresh.
7. The above works without Immediate Window intervention beyond diagnostics.

If any of those are false, LAN architecture may be partially proven, but LAN end-user operation is not yet dependable.

**Tasks:**
- [x] Bootstrap canonical Core/Auth/Config runtime workbook surfaces under the deployed runtime path
- [ ] Replace placeholder role/admin sheets with full workbook/table-backed operating surfaces
- [ ] Replace remaining stubbed forms with complete workbook-integrated user forms
- [x] Validate XLAM startup/load order, references, and deployment-path behavior in clean Excel sessions
- [x] Complete end-to-end ribbon-button testing against real role workbooks and tables
- [ ] Prove role/Admin workflows from saved operator workbooks (`.xlsm` / `.xlsb`) under one-account use
- [ ] Package Receiving, Production, and Shipping modules/forms into `invSys.Operations.xlam` with one Operations ribbon and independently capability-gated role groups
- [ ] Retire and unregister the standalone `invSys.Receiving.xlam`, `invSys.Production.xlam`, and `invSys.Shipping.xlam` packages; detect and reject stale coexistence
- [ ] Add selective complete-project builds for `invSys.Operations.xlam` and full five-package builds at integration checkpoints
- [ ] Add a package manifest/version-coherence check proving exactly the five D12 XLAMs are published
- [ ] Replace the single Recipe Builder contract with D15 Process Designer and
  Recipe Designer pages backed by released reusable Designs Domain versions
- [ ] Define the typed multi-Process/multi-output Production run-session and
  completion-service contracts with focused failing tests before implementation
  begins
- [ ] Write and record RED for packaged Process/Recipe lifecycle and two-batch
  Production form-action tests before refactoring the Production
  designer/run-session wiring
- [ ] Replace every managed runtime `ROW` identity/header with the D14
  `System_Key` contract; do not build legacy inventory import or key mapping
- [ ] Make Admin Generate Warehouse/Create Warehouse and `Seed Demo Inventory`
  produce the complete greenfield D14 schema and fake inventory
- [ ] Move NAS connection handling, remembered warehouse target selection, and runtime resolver priority into Core per `D-NAS_Procedure_Contract.md`; expose shared storage connection, invSys sign-in, sign-out, and current-user status controls from the Operations ribbon and the Admin ribbon
- [ ] Prove operator `invSys` tables refresh from snapshot copy/import without mutating local workflow/staging tables
- [ ] Expose and validate read-model freshness metadata (`LastRefreshUTC`, `SnapshotId`, `SourceType`, `IsStale`) in operator workbooks
- [ ] Operationalize `FF_AutoSnapshot` for dependable LAN role use: on-open refresh, post-write refresh, optional cadence refresh, and visible stale-state signaling
- [ ] Prove inventory projection tables (`tblSkuBalance`, `tblLocationBalance`) are rebuildable from log state and never treated as authoritative writes
- [ ] Prove Excel restart / reopen / resume behavior from saved operator workbooks with account-scoped XLAM loading
- [ ] Prove one-warehouse multi-PC LAN behavior with shared runtime artifacts and processor locking
- [ ] Prove multi-warehouse LAN + WAN publication / recovery behavior with delayed sync and stale artifact handling
- [ ] Prove central aggregator operation against real published warehouse snapshots / outboxes under the above scopes
- [ ] Prove operator-facing global totals remain visibly advisory and are not confused with warehouse-authoritative balances

**Tests:**
- [x] Historical test: Config/Auth bootstrap created and opened canonical `WHx.invSys.Config.xlsb` / `WHx.invSys.Auth.xlsb` runtime workbooks with seeded tables/default rows. Under approved D8-A, creation/setup is restricted to explicit authorized provisioning; this historical pass does not establish read/provisioning separation.
- [ ] Test: D8-A ordinary Auth reads validate existing exact-target authority without creation, repair or saves, while explicit authorized provisioning retains setup and existing sign-in/capability/processor behavior passes.
- [x] Test: Each pre-D12 role/Admin XLAM opens from deployment path with no VBA compile errors and expected workbook surfaces (historical package evidence)
- [x] Test: Ribbon controls execute against live workbook/table systems without missing-object/runtime failures
- [ ] Test: The full five-XLAM D12 package loads and remains stable across Excel restart/reopen scenarios
- [ ] Test: `invSys.Operations.xlam` compiles and initializes Receiving, Production, and Shipping modules/forms in one clean Excel session
- [ ] Test: An operations-only account shows one Operations ribbon tab; an administrative setup shows Operations and Admin; Core and Domain packages are headless
- [ ] Test: Operations role groups and write actions enforce their independent capabilities
- [ ] Test: Legacy standalone role XLAMs are absent after upgrade and diagnostics fail clearly if one is loaded beside `invSys.Operations.xlam`
- [ ] Test: Operations startup and RibbonX callbacks execute once without duplicate tabs, callback collisions, or duplicate startup mutation
- [ ] Test: D13 evidence records the focused Process/Recipe designer and
  Production run-session/completion tests failing for the expected reason
  before implementation and passing afterward
- [ ] Test: D13 RED/GREEN proves Generate Warehouse and `Seed Demo Inventory`
  create unique immutable `System_Key` values, default `Condition=GOOD`, preserve
  added headers, and create no `ROW` header
- [ ] Test: The packaged form-action path saves/releases/reuses a multi-output
  Process, saves/releases a Recipe graph through the actual connection and
  order handlers, rejects an unresolved/circular/incompatible graph, assigns
  acceptable ingredient alternatives, and completes two consecutive scaled
  batches through actual Apply, Check In, Complete Run, refresh, and Next Batch
  handlers
- [ ] Test: Each Process output receives a distinct new `System_Key`; a routed
  intermediate output is consumed by that exact key; unconnected output balance
  remains finished/co-product inventory; insufficiency and stale allocations
  fail before canonical application
- [ ] Test: Receiving/Shipping/Production/Admin workflows complete from saved `.xlsm` / `.xlsb` operator workbooks under one-account use
- [ ] Test: The Operations ribbon can connect to a NAS/server warehouse root, select the intended warehouse target, sign in/out as an invSys user without Admin loaded, show signed-out state without Windows/NAS fallback identity, and retain the selected target across form/ribbon refresh without silently falling back to a local runtime
- [ ] Test: Manual snapshot refresh updates the operator `invSys` read model without clearing `ReceivedTally`, shipping staging, production staging, or workbook-local logs
- [ ] Test: Missing/stale snapshot marks the operator workbook stale but does not block `Confirm Writes` / inbox posting
- [ ] Test: Operator `invSys` read model exposes `LastRefreshUTC`, `SnapshotId`, `SourceType`, and `IsStale`
- [ ] Test: `FF_AutoSnapshot = true` refreshes `invSys` on open and after successful post/write without mutating local staging or workbook-local logs
- [ ] Test: Auto-refresh visibly marks stale state when the snapshot is missing or unreadable
- [ ] Test: Deleting `tblInventoryEntities`, `tblSkuBalance`, and
  `tblLocationBalance` and rerunning processor rebuilds them from
  `tblInventoryLog` + `tblAppliedEvents` without data loss or `System_Key`
  changes
- [ ] Test: Saved operator workbook reopened on the same account resumes without runtime workbook pollution, stale-XLAM confusion, or workbook identity drift
- [ ] Test: Two or more LAN stations can append/process without lock corruption, inbox misrouting, or runtime workbook cross-contamination
- [ ] Test: `setup_lan_station.ps1` provisions shared auth rows for the station user and emits a role-ready validation report
- [ ] Test: LAN + WAN publication path tolerates delayed sync, stale local copies, and SharePoint / network interruptions without data loss
- [ ] Test: Central aggregator rebuilds the global snapshot correctly from published warehouse artifacts after staggered warehouse updates
- [ ] Test: Global snapshot remains clearly advisory in UI/output and never overrides warehouse-local authoritative balances

**Execution evidence:**
> Packaging note: evidence below dated before v4.11/D12 remains valid for the tested behavior but must be rerun against `invSys.Operations.xlam` and the five-package deployment before it satisfies the v4.11 package gate.

- [x] Phase 6 isolated Excel validation passed on March 22, 2026: `7 passed, 0 failed` in `tests/unit/phase6_test_results.md`
- [x] Phase 6 packaged XLAM smoke validation passed on March 22, 2026: `25 passed, 0 failed` in `tests/unit/phase6_packaged_xlam_results.md`
- [x] Phase 6 packaged ribbon baseline validation passed on March 22, 2026: `66 passed, 0 failed` in `tests/unit/phase6_packaged_ribbon_results.md` (RibbonX present, callback mappings verified, safe ribbon action targets executed in clean COM session)
- [x] Phase 6 reopen-style surface regeneration validation passed on March 22, 2026: `10 passed, 0 failed` in `tests/unit/phase6_test_results.md` (role workbook tables/sheets recreated after deletion when the surface init path is rerun)
- [x] Phase 6 visible packaged validation passed on March 22, 2026: `37 passed, 0 failed` in `tests/unit/phase6_visible_packaged_results.md` (packaged XLAMs opened in visible Excel, safe UI macros executed, expected role/admin sheets revealed and activated for inspection)
- [x] Phase 6 live packaged role workflow validation passed on March 22, 2026: `23 passed, 0 failed` in `tests/unit/phase6_live_role_workflow_results.md` (Receiving confirm writes, Shipping shipments-sent, and Production save-palette / to-total-inv ribbon paths executed against live workbook tables with queueing and processor completion)
- [x] Phase 6 blank-workbook role surface bootstrap layout validated on March 22, 2026: rebuilt `deploy/current` XLAMs generated Receiving/Shipping/Production operating sheets and placed their primary tables into fixed horizontal bands on a new workbook (`ReceivedTally=C3:F4`, `AggregateReceived=J3:S4`, `ShipmentsTally=K3:Q4`, `BoxBuilder=C3:G4`, `ProductionOutput=AJ4:AP5`)
- [ ] Single-account saved-workbook operator proving complete
- [ ] LAN operator proving complete
- [ ] LAN + WAN operator proving complete
- [ ] LAN Central aggregator operational proving complete
- [ ] LAN + WAN Central aggregator operational proving complete

**Deliverables:**
- [ ] User systems operational across Operations/Admin XLAMs, for one account use
- [ ] Full XLAM operational hardening complete, for one account use
- [ ] Snapshot-fed operator read models operational, with freshness metadata and non-destructive refresh, for one account use
- [ ] Rebuildable inventory projections operational and proven non-authoritative, for one account use
- [ ] User systems operational across Operations/Admin XLAMs, for LAN use
- [ ] Core-owned NAS connection and warehouse target selection operational across Operations/Admin XLAMs per `D-NAS_Procedure_Contract.md`, for LAN use
- [ ] Full XLAM operational hardening complete, for LAN use
- [ ] Snapshot-fed operator read models operational, with freshness metadata and non-destructive refresh, for LAN use
- [ ] Auto-refresh contract operational for LAN role workbooks, including visible stale-state signaling and post-write refresh
- [ ] Station bootstrap operational for LAN use, including shared auth provisioning and role-ready validation
- [ ] LAN Central aggregator fully working
- [ ] User systems operational across Operations/Admin XLAMs, for LAN + WAN use
- [ ] Full XLAM operational hardening complete, for LAN + WAN use
- [ ] Snapshot-fed operator read models operational, with freshness metadata and non-destructive refresh, for LAN + WAN use
- [ ] LAN + WAN Central aggregator fully working

---
### Phase 7: Polish and Release
**Goal:** Reliability hardening and production readiness

**Tasks:**
- [ ] Finalize error handling, logging, and operator documentation
- [ ] Build and run full regression test suite
- [ ] Execute production pilot with 1 warehouse

**Tests:**
- [ ] Test: Regression suite passes happy-path, duplicate-event, poison-reissue, and lock-contention scenarios
- [ ] Test: Backup/restore drill validates recovery playbook and schema self-heal on reopen
- [ ] Test: Pilot run meets baseline throughput and stability targets for one full shift

**Deliverables:**
- [ ] Release 1.0 ready for production

## Testing Strategy (Release 1: VBA)
### Development Order (D13)
Testing is part of implementation, not a retrospective explanation of manually discovered failures.

- Core, Domain, processor, projection, event-builder, typed run-session, and completion-service changes follow RED -> GREEN -> REFACTOR.
- The focused test must fail for the expected behavioral reason before implementation changes.
- Production/Operations form refactors begin only after the packaged two-batch form-action target is written and failing.
- Purely visual work defines geometry/screenshot acceptance criteria first and uses automated bounds/overlap checks where practical.
- Result artifacts identify the focused RED evidence, GREEN evidence, and relevant regression set.
- A test added only after the implementation is manually observed working is a regression test, not D13 test-first evidence.

### Unit Tests (VBA)
**Framework:** Manual VBA test harness

**Test Harness Pattern:**
```vba
' MODULE: TestRunner.bas in TestHarness.xlsm
Sub RunAllTests()
    Dim passed As Long, failed As Long

    ' Core.Auth tests
    passed = passed + TestCanPerform_UserHasCapability()
    passed = passed + TestCanPerform_UserLacksCapability()

    ' Core.LockManager tests
    passed = passed + TestAcquireLock_NotHeld()
    passed = passed + TestAcquireLock_AlreadyHeld()

    ' InventoryDomain.Apply tests
    passed = passed + TestApplyReceive_ValidEvent()
    passed = passed + TestApplyReceive_InvalidSKU()
    passed = passed + TestApplyReceive_Duplicate()

    Debug.Print "Tests passed: " & passed
    Debug.Print "Tests failed: " & failed
End Sub

Function TestCanPerform_UserHasCapability() As Long
    ' Setup: User1 has RECEIVE_POST for WH1
    Dim result As Boolean
    result = Core.Auth.CanPerform("RECEIVE_POST", "user1", "WH1")

    If result = True Then
        Debug.Print "OK TestCanPerform_UserHasCapability PASSED"
        TestCanPerform_UserHasCapability = 1
    Else
        Debug.Print "FAIL TestCanPerform_UserHasCapability FAILED"
        TestCanPerform_UserHasCapability = 0
    End If
End Function
```

**Test Coverage:**
| Module | Function | Test Case | Expected Result | Status |
|---|---|---|---|---|
| Core.Auth | CanPerform("RECEIVE_POST", "user1", "WH1") | User1 has RECEIVE_POST for WH1 | TRUE | [ ] |
| Core.Auth | CanPerform("SHIP_POST", "user2", "WH1") | User2 does NOT have SHIP_POST | FALSE | [ ] |
| Core.LockManager | AcquireLock("INVENTORY", "WH1") | Lock not held | Returns TRUE, lock row created | [ ] |
| Core.LockManager | AcquireLock("INVENTORY", "WH1") | Lock already held by S1 | Returns FALSE, error message | [ ] |
| InventoryDomain | ApplyReceiveEvent(evt) | Valid event, SKU exists | Row in tblInventoryLog, event marked APPLIED | [ ] |
| InventoryDomain | ApplyReceiveEvent(evt) | Invalid SKU | Event marked POISON, error logged | [ ] |

---
### Integration Tests (VBA)
**Test Scenarios:**

**Test 1: Happy Path (Receive -> Process -> Snapshot)**
**Steps:**
1. User logs in to Receiving station
2. Adds 5 items to receive
3. Clicks "Confirm Writes"
4. Admin runs processor
5. Verify: 5 rows in tblInventoryLog, 5 rows in tblAppliedEvents
6. Admin generates snapshot
7. Verify: Snapshot shows updated QtyOnHand

**Expected Duration:** 5 minutes

---
**Test 2: Duplicate Event (Idempotency)**
**Steps:**
1. Manually copy an applied event row back to inbox (Status=NEW)
2. Admin runs processor
3. Verify: Event marked SKIP_DUP, no duplicate inventory log entry

**Expected Duration:** 2 minutes

---
**Test 3: Poison Row Recovery**
**Steps:**
1. Insert event with invalid SKU
2. Admin runs processor
3. Verify: Event marked POISON, error message captured
4. Admin reissues with corrected SKU
5. Admin runs processor
6. Verify: New event applied successfully

**Expected Duration:** 5 minutes

---
**Test 4: Multi-Warehouse (Cross-Warehouse Snapshot)**
**Steps:**
1. WH1 receives 100 units of SKU-001
2. WH2 receives 50 units of SKU-001
3. Both warehouses run processor
4. Both warehouses copy snapshots to SharePoint (manual simulation)
5. HQ Aggregator runs (VBA macro)
6. Verify `invSys.Global.InventorySnapshot.xlsb` shows WH1: SKU-001 = 100 and WH2: SKU-001 = 50.

**Expected Duration:** 10 minutes

---
## Error Recovery Playbooks
### Scenario 1: Processor Crashes Mid-Batch
**Symptoms:** Lock held, some events marked PROCESSED, some still NEW

**Recovery Steps:**
1. Admin opens Admin XLAM
2. Click "Break Lock" for affected warehouse
3. Enter reason: "Processor crash recovery"
4. Click "Run Processor" again
5. Processor skips already-applied events (idempotent)
6. Verify no duplicate inventory log entries

---
### Scenario 2: Inbox Workbook Corrupted
**Symptoms:** "File is corrupted and cannot be opened"

**Recovery Steps:**
1. Close all Excel instances
2. Restore last backup: `C:\\invSys\\Backups\\WHx\\invSys.Inbox.Receiving.S1_YYYYMMDD.xlsb`
3. Re-enter any events created after backup timestamp (manual data entry)
4. Mark corrupted file with `.CORRUPT` suffix
5. Log incident in Admin audit log

---
### Scenario 3: SharePoint Sync Conflict
**Symptoms:** "This file has been modified by another user"

**Recovery Steps:**
1. Close Excel
2. Open SharePoint library in web browser
3. Check file version history for `WHx.Outbox.Events.xlsb`
4. Download latest version to local temp folder
5. Use HQ Aggregator (VBA) to reprocess from local copy
6. Manually resolve conflicted copy if needed
7. Restart the SharePoint sync client if using sync

---
## Schema Appendix
### Inbox Tables (Release 1)
**Workbook:** `invSys.Inbox.Receiving.S1.xlsb`

**tblInboxReceive:**
```text
EventID        (text, PK)
ParentEventId  (text, optional)
UndoOfEventId  (text, optional)
CreatedAtUTC   (datetime)
WarehouseId    (text)
StationId      (text)
UserId         (text)
System_Key     (text, globally unique immutable inventory entity key)
SKU            (text)
Qty            (number)
Location       (text)
Condition      (text)
AttributesJson (text, optional shared custom-field values)
Note           (text, optional)
Status         (text)   NEW | PROCESSED | SKIP_DUP | POISON
RetryCount     (number)
ErrorCode      (text, optional)
ErrorMessage   (text, optional)
FailedAtUTC    (datetime, optional)
```

---
### Inventory Domain Tables (Release 1)
**Workbook:** `WHx.invSys.Data.Inventory.xlsb`

**tblInventoryLog:**
```text
EventID        (text, PK)
UndoOfEventId  (text, optional)
AppliedSeq     (number)  global apply order
EventType      (text)
OccurredAtUTC  (datetime)
AppliedAtUTC   (datetime)
WarehouseId    (text)
StationId      (text)
UserId         (text)
System_Key     (text, globally unique immutable inventory entity key)
SKU            (text)
QtyDelta       (number)
Location       (text)
Condition      (text)
AttributesJson (text, optional shared custom-field values)
Note           (text, optional)
```

**tblAppliedEvents:**
```text
EventID        (text, PK)
UndoOfEventId  (text, optional)
AppliedSeq     (number)  global apply order
AppliedAtUTC   (datetime)
RunId          (text)
SourceInbox    (text)
Status         (text)   APPLIED | SKIP_DUP
```

**Projection tables (derived, rebuildable):**
```text
tblInventoryEntities
  System_Key      (text, PK)
  SKU             (text)
  QtyOnHand       (number)
  Location        (text)
  Condition       (text)
  InventoryState  (text)
  AttributesJson  (text, optional)
  LastAppliedUTC  (datetime)

tblSkuBalance
  SKU             (text, PK)
  QtyOnHand       (number)
  LastAppliedUTC  (datetime)

tblLocationBalance
  SKU             (text)
  Location        (text)
  Condition       (text)
  QtyOnHand       (number)
  LastAppliedUTC  (datetime)
```

**Projection contract:**
```text
Projection tables are derived read views rebuilt by the processor from
`tblInventoryLog` and `tblAppliedEvents`. They are not authoritative stores.
Any projection value may be recomputed by replaying the event log. Do not treat
projection values as ground truth if they conflict with the log.

`tblInventoryEntities` preserves the authoritative event-carried `System_Key`.
`tblSkuBalance` and `tblLocationBalance` are aggregates and do not substitute a
SKU or SKU/Location pair for entity identity.
```

---
### Designs Domain Tables (Release 1)
**Workbook:** `WHx.invSys.Data.Designs.xlsb` (when Designs is enabled)

**`tblDesignEvents` (authoritative design history):**
```text
EventID        (text, PK)
UndoOfEventId  (text, optional)
AppliedSeq     (number)
EventType      (text)   PROCESS_SAVE | PROCESS_RELEASE | PROCESS_OBSOLETE |
                        RECIPE_SAVE | RECIPE_RELEASE | RECIPE_OBSOLETE |
                        DESIGN_CREATE | DESIGN_RELEASE | DESIGN_OBSOLETE
OccurredAtUTC  (datetime)
AppliedAtUTC   (datetime)
WarehouseId    (text)
StationId      (text)
UserId         (text)
DefinitionType (text)   PROCESS | RECIPE | LEGACY_DESIGN
DefinitionId   (text)   ProcessId | RecipeId | imported DesignId
DefinitionVersion (text)
PayloadJson    (text)
Note           (text, optional)
```

**`tblAppliedDesignEvents`:**
```text
EventID        (text, PK)
UndoOfEventId  (text, optional)
AppliedSeq     (number)
AppliedAtUTC   (datetime)
RunId          (text)
SourceInbox    (text)
Status         (text)   APPLIED | SKIP_DUP
```

**Design projections (derived, rebuildable):**
```text
tblDesigns
  DesignId
  DesignVersion
  DesignType
  DesignName
  Description
  Status                 DRAFT | RELEASED | OBSOLETE
  EffectiveFromUTC
  EffectiveToUTC
  CreatedAtUTC
  CreatedByUserId
  ReleasedAtUTC
  ReleasedByUserId
  ObsoletedAtUTC
  ObsoletedByUserId
  SourceEventID

tblDesignLines
  DesignId
  DesignVersion
  LineNo
  Process
  IOType
  ComponentSKU
  ComponentDesignId
  ComponentDesignVersion
  Qty
  UOM
  Percent
  Instruction

tblProcesses
  ProcessId
  ProcessVersion
  ProcessName
  Description
  Status                 DRAFT | RELEASED | OBSOLETE
  CreatedAtUTC
  CreatedByUserId
  ReleasedAtUTC
  ReleasedByUserId
  ObsoletedAtUTC
  ObsoletedByUserId
  SourceEventID

tblProcessRequirements
  ProcessId
  ProcessVersion
  RequirementId
  RequirementName
  Qty
  Percent
  YieldBasis
  UOM
  InstructionOrdinal

  [Slice 4ba]
  RequirementQtyMode     FIXED | ACTUAL

tblProcessIngredientAlternatives
  ProcessId
  ProcessVersion
  RequirementId
  AlternativeOrdinal
  ITEM_CODE

tblProcessOutputs
  ProcessId
  ProcessVersion
  OutputId
  OutputName
  ITEM_CODE
  ComponentDesignId
  ComponentDesignVersion
  Qty
  Percent
  YieldBasis
  UOM

  [Slice 4ba]
  OutputQtyMode          FIXED | ACTUAL

tblProcessInstructions
  ProcessId
  ProcessVersion
  InstructionOrdinal
  Instruction

tblRecipes
  RecipeId
  RecipeVersion
  RecipeName
  Description
  Status                 DRAFT | RELEASED | OBSOLETE
  CreatedAtUTC
  CreatedByUserId
  ReleasedAtUTC
  ReleasedByUserId
  ObsoletedAtUTC
  ObsoletedByUserId
  SourceEventID

tblRecipeProcesses
  RecipeId
  RecipeVersion
  ProcessNodeId
  ProcessId
  ProcessVersion
  ExecutionOrdinal

tblRecipeConnections
  RecipeId
  RecipeVersion
  FromProcessNodeId
  FromOutputId
  ToProcessNodeId
  ToRequirementId
  Qty
  Percent
  UOM
```

**Designs contract:**
```text
`tblDesignEvents` plus `tblAppliedDesignEvents` are the replay/idempotency
history. `tblDesigns` and `tblDesignLines` are read projections and may be
rebuilt from that history.

Loading `invSys.Designs.Domain.xlam` must not inspect or mutate role/operator
workbooks. The XLAM owns schema, validators, lifecycle invariants, projection
builders, and read-only queries; live state is stored only in
`WHx.invSys.Data.Designs.xlsb`.

Role/Admin writes must be expressed as inbox events and applied by the
processor. Read APIs include `ListDesigns`, `GetBOM`, `ListProcesses`,
`GetProcessVersion`, `ListRecipes`, `GetRecipeGraph`, and
`ValidateReleasedRecipe`.
```

**Process/Recipe lifecycle payload contract (Release 1):**
```text
PROCESS_SAVE identifies ProcessId/ProcessVersion and serializes the Process
header, requirements, ingredient alternatives, outputs, and instructions.
PROCESS_RELEASE and PROCESS_OBSOLETE identify the exact Process version.

RECIPE_SAVE identifies RecipeId/RecipeVersion and serializes the Recipe header,
selected exact Process versions, directed output-to-requirement connections,
connection quantities, and execution order. RECIPE_RELEASE and
RECIPE_OBSOLETE identify the exact Recipe version.

All save payloads are fully validated before application. Lifecycle targets are
immutable version pairs. Saving an edit creates another version and never
rewrites a prior event/projection version.

The legacy generic DESIGN_CREATE envelope remains an explicit design-definition
import boundary only:

PayloadJson is an array of objects. The first object supplies the design
header and may also be the first BOM/recipe line:

  DesignType, DesignName, Description, EffectiveFromUTC, EffectiveToUTC

Each object that represents a line may supply:

  LineNo, Process, IOType, ComponentSKU, ComponentDesignId,
  ComponentDesignVersion, Qty, UOM, Percent, Instruction

`DESIGN_RELEASE` and `DESIGN_OBSOLETE` identify their target with DesignId and
DesignVersion and do not require a payload.

For a legacy generic event, `DefinitionId`/`DefinitionVersion` carry the former
`DesignId`/`DesignVersion` identity. That pair is immutable after
DESIGN_CREATE. Imported
legacy recipe definitions are not executable through silent fallback; an
explicit conversion must create valid Process and Recipe versions governed by
D15.
```

---
### Operator Workbook Tables (Release 1)
**Workbook:** Saved operator workbook (for example `FRODECO.inventory_management.xlsb`)

**`tblInvSys` / operator inventory read model:**
```text
System_Key      (text, PK)
SKU             (text)
ItemName        (text, optional)
QtyOnHand       (number)
QtyAvailable    (number, optional)
Location        (text)
Condition       (text)
InventoryState  (text, optional)
AttributesJson  (text, optional shared custom-field values)
LastAppliedUTC  (datetime, optional)
LastRefreshUTC  (datetime)
SnapshotId      (text)
SourceType      (text)   LOCAL | SHAREPOINT | CACHED
IsStale         (boolean)
```

**Schema note:**
```text
`tblInvSys` is the canonical operator-workbook inventory read model shape for R1.
Each row represents one durable inventory entity and carries its `System_Key`.
SKU/location summaries are separate derived views. Role workbooks may include
additional display/helper columns; these columns are the minimum managed
contract required for snapshot-fed inventory visibility and freshness
signaling. Snapshot hydration joins by `System_Key` and preserves unknown local
columns.
```

**Local workflow surfaces:**
```text
Examples include:
  ReceivedTally
  AggregateReceived
  ShipmentsTally
  BoxBuilder
  ProductionOutput
  workbook-local role logs / helper tables
```

**Contract:**
```text
These tables are workbook-local workflow/staging surfaces for in-progress user
work. They are not authoritative domain state, are not aggregated, and are not
replicated as central truth. Only explicit inbox events submitted from these
surfaces enter the inventory domain.

The visible `invSys` table in an operator workbook is a bottom-line read model.
It should be hydrated from the latest available snapshot, clearly labeled with
freshness metadata, and treated as read-only operational state rather than the
authoritative inventory ledger.
```

**Shipping BOM version contract:**
```text
Shipping shippables are identified by their inventory entity `System_Key`.
The bill of materials for that shippable is versioned separately.

Runtime authority:
  <WarehouseId>.invSys.Data.ShippingBOM.xlsb
  tblShippingBOM

Required version fields:
  BomVersion
  BomVersionLabel
  IsActive
  EffectiveFromUTC
  EffectiveToUTC
  RetiredAtUTC

Saving a changed BOM for an existing shippable must append a new BomVersion,
mark prior active rows inactive, and preserve prior rows for audit/history.
Normal BoxMaker and picker workflows load only the active version. A later UI
slice should expose a version/history table under the selected shippable when
more than one version exists, with explicit controls for phase-in, retire, or
delete policy.
```

---
### Auth Tables (Release 1)
**Workbook:** `WHx.invSys.Auth.xlsb`

**tblUsers:**
```text
UserId         (text, PK)
DisplayName    (text)
PinHash        (text)
# R1: store PIN as hash or plaintext (TBD)
Status         (text)   Active | Disabled
ValidFrom      (date, optional)
ValidTo        (date, optional)
```

**tblCapabilities:**
```text
UserId        (text)
Capability    (text)
WarehouseId   (text)   WH1 or *
StationId     (text)   S1 or *
Status        (text)   Active | Disabled
ValidFrom     (date, optional)
ValidTo       (date, optional)
```

### Config Tables (Release 1)
**Workbook:** `WHx.invSys.Config.xlsb`

**tblWarehouseConfig:**
```text
WarehouseId              (text, PK)
WarehouseName            (text)
Timezone                 (text)
DefaultLocation          (text)
UomCatalog               (text)   pipe-delimited warehouse UOM values used by role forms
BatchSize                (number)
LockTimeoutMinutes       (number)
HeartbeatIntervalSeconds (number)
MaxLockHoldMinutes       (number)
SnapshotCadence          (text)
BackupCadence            (text)
FF_AutoSnapshot          (boolean)
AutoRefreshIntervalSeconds (number)
PathDataRoot             (text)
PathBackupRoot           (text)
PathSharePointRoot       (text)
DesignsEnabled           (boolean)
PoisonRetryMax           (number)
AuthCacheTTLSeconds      (number)
```

**tblStationConfig:**
```text
StationId     (text, PK)
WarehouseId   (text)
StationName   (text)
PathInboxRoot (text, optional)   station-specific LAN inbox root / share
RoleDefault   (text)   RECEIVE | SHIP | PROD | ADMIN
```

Operational LAN bootstrap note:
- Each station may keep a local `WHx.invSys.Config.xlsb` for role/runtime bootstrap, but `PathDataRoot` must point at the shared warehouse runtime root.
- `PathInboxRoot` should point at the station inbox location the warehouse processor can actually reach, ideally a UNC/shared folder for that station.
- The end-user bootstrap path should create or update the station row and create the role inbox workbook without requiring VBE/test-harness steps.

---

## Appendix: Carried Forward from Archived v2 Docs
### Config MVP Keys (R1 baseline)
- Warehouse scope: `WarehouseId`, `WarehouseName`, `Timezone`, `DefaultLocation`, `UomCatalog`, `BatchSize`, `LockTimeoutMinutes`, `HeartbeatIntervalSeconds`, `MaxLockHoldMinutes`, `SnapshotCadence`, `BackupCadence`, `FF_AutoSnapshot`, `AutoRefreshIntervalSeconds`, `PathDataRoot`, `PathBackupRoot`, `PathSharePointRoot`, `DesignsEnabled`, `PoisonRetryMax`, `AuthCacheTTLSeconds`
- Station scope: `StationId`, `StationName`, `PathInboxRoot`, `RoleDefault`
- Feature flags: `FF_DesignsEnabled`, `FF_OutlookAlerts`, `FF_AutoSnapshot`

### Outbox Table (Release 1)
**Workbook:** `WHx.Outbox.Events.xlsb`

**tblOutboxEvents:**
```text
EventID        (text, PK)
UndoOfEventId  (text, optional)
EventType      (text)   RECEIVE | SHIP | PROD | UNDO
WarehouseId    (text)
StationId      (text)
OccurredAtUTC  (datetime)
AppliedAtUTC   (datetime)
AppliedByUserId (text)
RunId          (text)
DeltaJson      (text)   minimal delta payload (no before/after)
```

### Additional Inbox Tables (Release 1)
**Workbook:** `invSys.Inbox.Shipping.S1.xlsb`

**tblInboxShip:**
```text
EventID        (text, PK)
ParentEventId  (text, optional)
UndoOfEventId  (text, optional)
CreatedAtUTC   (datetime)
WarehouseId    (text)
StationId      (text)
UserId         (text)
System_Key     (text, exact inventory entity being shipped)
SKU            (text)
Qty            (number)
Location       (text)
Destination    (text, optional)
Note           (text, optional)
Status         (text)   NEW | PROCESSED | SKIP_DUP | POISON
RetryCount     (number)
ErrorCode      (text, optional)
ErrorMessage   (text, optional)
FailedAtUTC    (datetime, optional)
```

**Workbook:** `invSys.Inbox.Production.S1.xlsb`

**tblInboxProd:**
```text
EventID        (text, PK)
ParentEventId  (text, optional)
UndoOfEventId  (text, optional)
CreatedAtUTC   (datetime)
EventType      (text)   PROD_CONSUME | PROD_COMPLETE
WarehouseId    (text)
StationId      (text)
UserId         (text)
RunId          (text)
RecipeId       (text)
RecipeVersion  (text)
ProcessExecutionId (text)
ProcessId      (text)
ProcessVersion (text)
ExecutionOrdinal (number)
BatchScalePercent (number, 0.001 through 1000)
InputAllocationsJson (text, exact System_Key + quantity + requirement entries)
OutputAllocationsJson (text, one new System_Key + output identity + quantity + UOM + location + condition per declared output)
PayloadJson    (text, serialized primitive envelope for the event type)
Note           (text, optional)
Status         (text)   NEW | PROCESSED | SKIP_DUP | POISON
RetryCount     (number)
ErrorCode      (text, optional)
ErrorMessage   (text, optional)
FailedAtUTC    (datetime, optional)
```

One run may queue several correlated `PROD_CONSUME` / `PROD_COMPLETE` rows in
validated Process execution order. Every `PROD_COMPLETE` output entry carries
its own preallocated new `System_Key`; a routed intermediate allocation later
references that same key in `InputAllocationsJson`. The inbox stores serialized
envelopes and workflow correlation only; canonical authority remains the
Inventory and Designs Domain event histories.

### Lock Table (Release 1)
**Workbook:** `WHx.invSys.Data.Inventory.xlsb` and `WHx.invSys.Data.Designs.xlsb`

**tblLocks:**
```text
LockName       (text, PK)   INVENTORY | DESIGNS
OwnerStationId (text)
OwnerUserId    (text)
RunId          (text)
AcquiredAtUTC  (datetime)
ExpiresAtUTC   (datetime)
HeartbeatAtUTC (datetime)
Status         (text)       HELD | EXPIRED | BROKEN
```

---
