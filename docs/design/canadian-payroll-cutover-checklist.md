> **Draft template—not cutover authorization or evidence of supported Canadian payroll.** Canadian payroll implementation remains in progress and is not release-ready. This checklist does not replace legal, tax, payroll, or product review. Do not use it for a real cutover until the approved launch scope, reviewer acceptance, recovery/release evidence, and named approvals are complete. Every identity, date, amount, evidence item, approval, and outcome in the tabletop below is fictional.

# K7 payroll cutover and rollback checklist

## Blank master

Copy this section for each authorized Canadian payroll cutover to SlowBooks Pro on Windows. Fill in bracketed fields. Store employee-level details, logs and financial evidence in restricted storage and reference them here.

### Scope and ownership

- Cutover ID [ ], date [ ], employer [ ], payroll groups [ ], tax year [ ], currency [ ], approved jurisdictions and scenarios [ ], exclusions and their approved payroll path [ ].
- Authoritative legacy system/environment and version [ ], candidate build and artifact identity [ ], Windows version and target environment [ ], isolated restore environment [ ], approved install/import/recovery procedure references [ ].
- Applicable provider and output channels [ ], approved submission/status/correction procedures [ ], contingency plan [ ], restricted evidence location and access owner [ ].
- Fill in a person and a backup or escalation route for each role. Identify the actual executor and verifier in each gate record. Balance and live-release executors and approvers must be different people.

| Role | Named owner | Backup or escalation route |
|---|---|---|
| Cutover lead | [ ] | [ ] |
| Payroll operator | [ ] | [ ] |
| Payroll approver | [ ] | [ ] |
| Finance and ledger reviewer | [ ] | [ ] |
| Windows and data recovery owner | [ ] | [ ] |
| Provider liaison | [ ] | [ ] |
| Canadian payroll reviewer | [ ] | [ ] |
| Contingency decision owner | [ ] | [ ] |

### Timeline

Enter full dates, times and zones. Convert deadlines to one comparison zone. Work backward from the first live pay date and obtain actual cutoffs from their owners.

| Event or deadline | Planned time and zone | Owner / source |
|---|---|---|
| Pay period start/end and first live pay date | [ ] | [ ] |
| Last legacy pay date and final included run | [ ] | [ ] |
| Recovery rehearsal and source freeze | [ ] | [ ] |
| Go/no-go and final release checkpoint | [ ] | [ ] |
| Target funding and submission cutoffs | [ ] | [ ] |
| Earliest binding fallback cutoff, including funding/submission | [ ] | [ ] |
| Latest safe fallback start | [ ] | [ ] |
| Acknowledgement due and settlement check | [ ] | [ ] |
| Applicable remittance/reporting deadlines and closeout | [ ] | [ ] |

Latest safe fallback start = earliest binding fallback cutoff [ ] minus rehearsed recovery [ ], approval [ ], submission [ ] and buffer [ ]. Cutover lead or named deadline delegate [ ] verifies the arithmetic and owns the timer. Set a decision checkpoint at or before that start while fallback is still needed. If any deadline or duration changes, recompute and get payroll approval for the revised plan.

### Gate records

Use one row per gate or branch decision. Cite evidence keyed to the cutover ID, candidate build and authoritative snapshot. For release and incident records also cite the batch or item IDs. Record signatures and timestamps in the row or linked evidence. Status is Pending, Pass, Fail or signed N/A with reason for inapplicable branches only. A missing or stale mandatory Pass puts the cutover on hold.

| Gate / decision | Cutover / build / snapshot | Executor | Verifier / approval | Criterion | Expected / actual time and zone | Status | Evidence / exceptions |
|---|---|---|---|---|---|---|---|
| [ ] | [ ] | [ ] | [ ] | [ ] | [ ] / [ ] | [ ] | [ ] |

### Readiness to go/no-go

- [ ] **K3 (#80)** — Recovery owner presents applicable install, upgrade and recovery results for the exact candidate and Windows environment. Record build provenance from K2 (#79), scope and approval.
- [ ] **K6 (#83)** — Canadian reviewer provides written acceptance for the candidate, scenarios, jurisdictions and exclusions. Reference applicable K5 shadow results. Record K1 (#78) reconciled migration rehearsal evidence and resolve any gaps affecting this run.
- [ ] **Freeze and inventory** — Payroll operator confirms employer, group, year, last included run, snapshot/report IDs, currency and timestamp/zone. Verify the legacy boundary, disable concurrent writers and outbound automation, and log changes arriving during the freeze with an ID, owner and disposition. Identify the active system of record at each handoff.
- [ ] **Backup and restore** — Inventory every affected mutable component, including applicable legacy and target data and configuration. For each, record recovery point/artifact [ ], compatible build [ ], protected location/access owner [ ], integrity evidence [ ], acceptable data loss [ ] and maximum recovery duration [ ]. Restore the actual cutover artifacts in isolation with outbound channels disabled. Verify artifact identity, startup, authorized access, payroll history and reports, balance and ledger controls, actual data loss and elapsed time against limits. Record evidence and verifier before proceeding.
- [ ] **Stage and commit** — Payroll operator uses the approved procedure and records import IDs and provenance. Validate staged data before committing. Confirm actual committed state before any retry after a partial or uncertain import. Hold writes, preserve evidence and resume only from a verified supported checkpoint or a verified pre-import reset. Reconcile again after either path.
- [ ] **Approve opening balances** — Independent verifier signs the worksheet after checking source, staged and committed values and coverage. Require zero unexplained variance. Record any deterministic transformation and its approval against expected values.
- [ ] **Go/no-go** — Cutover lead and payroll approver confirm all mandatory gates passed for this build and snapshot, rollback can meet its deadline, queued changes are accounted for and externally effective output remains gated. Record authority, decision time and target writer handoff. Keep legacy writes and outbound channels disabled for the cohort.

### Opening-balance worksheet

Use one row per employee and applicable category before aggregating by employer, group and tax year. Include all in-scope employees with balances, including historical-only records. Verify unique matches, counts, same-employer provenance and currency. Capture applicable YTD earnings, pensionable and insurable bases and hours, taxes and other employee deductions, employer contributions and carry-forwards. Expected normally equals legacy. Record staged and committed deltas separately against expected.

| Employee or grouping | Category | Legacy | Staged | Committed | Expected | Delta (staged / committed) | Disposition and evidence |
|---|---|---|---|---|---|---|---|
| [employee reference] | [category] | [ ] | [ ] | [ ] | [ ] | [ ] / [ ] | [ ] |
| [unmatched, extra or duplicate reference] | [reason / affected category] | [ ] | [ ] | [ ] | [ ] | [ ] / [ ] | [resolve identity/coverage before passing] |
| [employer/group/year] | [category control total] | [ ] | [ ] | [ ] | [ ] | [ ] / [ ] | [ ] |
| [historical ledger] | [expense and liability counts and amounts, with entry IDs] | [pre-import] | [expected posting impact] | [post-import] | [approved baseline] | [ ] / [ ] | [verify no duplicate historical postings] |

### First live pay and close

- [ ] **Release gate** — Compare the first register with approved inputs and applicable shadow evidence. Verify pay period/date, headcount, gross, employee deductions, employer amounts, net, funding, output item count and amount, and unique batch ID. Record sole sender [ ] and confirm competing senders and scheduled outputs are disabled. Obtain independent payroll approval immediately before external release. Apply the same authorization control to applicable remittance, filing, employee distribution and integration postings.
- [ ] **Send and track** — Sole sender records channel, batch ID, approved output reference, transmission time and evidence. Track acknowledgement, item status, returns and settlement separately. Hold further release on timeout, ambiguous or partial status, or unexpected side effects.
- [ ] **Reconcile and close** — Finance compares approved register, provider item dispositions, funding/bank settlement and ledger. For each exception record amount or impact, owner, approved action and next check time. Record remittance/reporting handoff and deadlines, verify sole writer/sender, and obtain signed cutover lead and payroll closeout after reconciliation or approved exception handoff.

### Holds and decision routing

Any operator may call a hold. Stop affected writes and outbound work, disable automatic retries and record the trigger, time, evidence, affected scope, external exposure and next decision time. The cutover lead and payroll approver own routing. At the latest safe fallback start, stop routine troubleshooting and decide on fallback or contingency while alternate payroll is still needed.

| Trigger | Route and decision evidence | Restart condition |
|---|---|---|
| Missing K3/K6, owner or mandatory evidence, unsupported scope, failed restore, balance/coverage/ledger variance, uncertain import or invalid register | Lead and payroll approver hold. Verify external state and remaining time. Correct within the safe window or use eligible rollback below. | Evidence of correction and repeated affected gates, or verified legacy restart. |
| Target cannot continue, with affirmative evidence of zero external effect and time for verified recovery | Lead and payroll approver authorize pre-release rollback. Record channel checks and the deadline calculation. | Complete legacy restart gates below. |
| Attempted submission with unknown status, partial acceptance, settlement or any unexpected external action | Lead and payroll approver route to external incident, with liaison and finance evidence. | Approved item-level disposition and release eligibility below. |
| Fallback start missed, recovery fails or timely pay is at risk | Lead escalates to contingency owner and liaison immediately. Record time, impacted cohort, authority, next decision and approved procedure. Continue incident checks wherever exposure exists. | Contingency owner authorizes the path after external-state checks and required payroll approvals. |

#### Pre-release rollback

1. [ ] Confirm zero external effect with affirmative evidence covering payments, postings, remittances, filings and distributions as applicable. Check transmission logs, scheduled jobs, queues and downstream records. Route uncertainty or external activity to incident handling.
2. [ ] Lock target writes and outputs. Quarantine artifacts and capture import, register and incident evidence. Pin the authoritative recovery point and account for any changes after it.
3. [ ] Validate intact legacy state or restore with the rehearsed compatible build and approved procedure. Verify access, history, employee counts, balances, ledger and time remaining. Escalate failed or late recovery.
4. [ ] Reconcile frozen changes and apply approved items exactly once using queue IDs and recorded dispositions. Verify historical ledger postings and approve the recovered register and funding. Payroll and finance sign recovery and release eligibility. Designate legacy the sole writer and sender and keep target quarantined.
5. [ ] Send the authorized legacy batch once and verify acknowledgement, settlement and ledger reconciliation. Record signed rollback closeout. For re-entry set a new cutover date, validate the candidate and refresh affected snapshot, recovery, reconciliation and approval evidence. Require a renewed go/no-go and independent release approval.

#### External incident

1. [ ] Hold both senders, including scheduled work and retries. Preserve original batch/item IDs, times, logs, receipts and all external evidence.
2. [ ] Liaison verifies authoritative per-item status across applicable payment and other channels. Use the incident worksheet below. Unknown or pending stays held. Keep accepted or settled items out of replay. Track returns or cancellations and their evidence through final disposition.
3. [ ] Record provider-authorized action and final disposition. Finance reconciles original and proposed effects and approves ledger, funding, remittance and reporting treatment. A local restore leaves downstream effects in place. Preserve those effects in any software recovery plan.
4. [ ] Independently approve only confirmed eligible replacement items after duplicate screening and new register/funding checks. Assign a unique replacement ID linked to the original, authorize one sender for that release, and verify settlement and ledger. Keep other outputs held pending their own authorization. Record closure or approved handoff with next check time.

| Original batch / item or external action | State and authoritative evidence | Authorized disposition / replacement ID | Finance treatment / approval | Owner / next check |
|---|---|---|---|---|
| [ ] | [unknown/pending/rejected/cancelled/accepted/settled/returned] | [ ] | [ ] | [ ] |

## Synthetic tabletop

All names, identifiers, evidence, approvals, dates, cutoffs and amounts below are fictional. This exercise models operational decisions only. Production approvals and compliance evidence are separate inputs to the blank master.

### Shared baseline

**SIM-K7** covers employer SIM-CO, Canadian group SIM-A, Ontario regular pay only, tax year 2031, CAD. Other scenarios remain on the simulated legacy path. SIM-LEGACY 1.8 is the source, SlowBooks Pro SIM-2.4 is the target on Windows SIM-W1, and SIM-ISOLATED has all outbound channels disabled. All evidence IDs below are scoped to SIM-K7 / SIM-2.4 / SIM-S1. The simulated archive is SIM-VAULT.

- Operator A executes payroll, import, delivery and recovery. Reviewer B independently approves payroll, verifies finance and recovery, leads cutover, and owns escalation to the simulated provider and contingency desk. The fictional Canadian review is recorded by B as written prerequisite evidence. A can call a hold and invokes the contingency desk if B is unavailable. The normal case and alternatives each reset to this baseline.
- The period is March 10–23, 2031. The last legacy pay and final included run SIM-L0 were March 14. The first live pay is March 28. All exercise times are UTC in 2031.
- March 25 rehearsal at 13:00. March 26 freeze at 11:00, restore proof by 11:45, go/no-go at 12:30 and release checkpoint at 13:00. Target funding and submission cutoffs are 14:00 and 14:30. Acknowledgement is due at 13:10. The March 28 settlement check is at 14:00. Simulated remittance/reporting handoff is March 28 at 15:00 with fictional due date April 4 at 16:00.
- Fallback funding is due March 26 at 15:00 and fallback submission at 15:30. The earlier cutoff is 15:00. Subtract 45 minutes for recovery, 15 for approval, 15 for submission and 30 for buffer. Latest safe fallback start is **13:15 UTC**. B owns the deadline. A normal acknowledged release moves the cohort to settlement monitoring. A timeout or partial acknowledgement calls for incident controls immediately.

| Gate | Executor / verifier | Planned / actual UTC | Baseline evidence and result |
|---|---|---|---|
| K3 and build identity | A / B | Mar 25 13:00 / 13:00 | SIM-K3 and SIM-K2 pass for SIM-2.4 on SIM-W1. |
| K6 written acceptance | A / B | Mar 25 13:00 / 13:00 | SIM-K6 passes for Ontario regular pay, with SIM-K5 shadow and SIM-K1 reconciliation evidence. |
| Freeze and inventory | A / B | Mar 26 11:00 / 11:00 | SIM-S1 ties to SIM-L0 and two employees. SIM-Q has one approved time correction. Legacy writer and automatic outputs are disabled for this group. |
| Restore | A / B | Mar 26 11:45 / 11:40 | SIM-R1 covers legacy and target data/configuration in compatible builds. Artifact and access checks pass. Isolated restore reproduces history, counts and ledger at the freeze with zero data loss and takes 40 minutes against a 45-minute limit. |
| Stage, commit and balances | A / B | Mar 26 12:15 / 12:15 | SIM-I1 validates both phases against SIM-S1. B signs SIM-BAL independently. |

Amounts below are CAD except for counts and hours. Each amount in the middle column is identical in legacy, staged, committed and expected for the baseline. Both deltas are zero.

| Opening control | SIM-E1 / SIM-E2 | Group total |
|---|---|---|
| Gross YTD | 1,000 / 2,000 | 3,000 |
| Pensionable and insurable earnings (each) | 1,000 / 2,000 | 3,000 each |
| Insurable hours | 40 / 80 | 120 |
| Tax withheld | 100 / 200 | 300 |
| Other employee deductions | 60 / 120 | 180 |
| Employer contributions | 70 / 140 | 210 |
| Employees / unmatched or duplicate records | 2 / 0 across all stages | 2 employees |
| Historical ledger | Same 2 expense entries, CAD 3,000, and 2 liability entries, CAD 690, before and after import | Zero new historical entries |

| Approved first register SIM-P1 | SIM-E1 | SIM-E2 | Total |
|---|---|---|---|
| Gross | 500 | 700 | 1,200 |
| Employee deductions | 100 | 140 | 240 |
| Net | 400 | 560 | 960 |
| Employer contributions | 35 | 49 | 84 |

### Normal cutover

1. On March 26 at 12:30, B signs SIM-GO after A and B confirm the baseline gates, available fallback time and single target writer. A applies SIM-Q once and records its disposition in the approved inputs for SIM-P1.
2. At 13:00 B signs SIM-REL against SIM-P1, two items, March 28 pay date and CAD 960 payment funding. A is the sole sender and submits SIM-B1 at 13:01. SIM-ACK confirms both items at 13:05. Legacy and scheduled alternate outputs remain disabled.
3. On March 28 at 14:00 B checks SIM-SET. Two items settled at CAD 400 and 560. Bank outflow and ledger payment clear CAD 960, and payroll liabilities reconcile to CAD 324 including employer contributions. At 15:00 B signs SIM-CLOSE and records the remittance/reporting handoff. The settled cohort has no outstanding exception.

### Offsetting error and pre-release fallback

1. Replace the baseline staged gross results in SIM-I1 with CAD 1,010 and 1,990 at 12:15. The total stays CAD 3,000. Deltas of +10 and −10 fail SIM-BAL. A holds before commit and B records no-go.
2. At 12:20 SIM-ZERO captures affirmative evidence that logs, jobs, queues and downstream records show zero external effect across applicable channels. B authorizes rollback while 55 minutes remain before the latest safe start. A locks and quarantines the target.
3. A validates the recovered legacy state by 13:05 against SIM-R1, including history, balances and ledger. A applies SIM-Q once to legacy and records its disposition. B signs the recovered register, funding and sole-legacy-sender authorization at 13:20. A submits the single legacy batch SIM-L1 by 13:35 and stores acknowledgement. B verifies settlement of both items at CAD 960 and the ledger on March 28, signs SIM-RB, and requires fresh evidence and renewed approvals for the next attempt.

### Timeout and partial acceptance

1. Use the baseline through SIM-REL and transmission of SIM-B1. At 13:10 the acknowledgement timer expires. A disables both senders and retries and preserves SIM-B1 evidence. B opens SIM-INC with a 13:12 status check. Neither item is eligible while status is unknown.
2. At 13:12 authoritative SIM-STATUS reports SIM-E1 accepted for CAD 400 and SIM-E2 rejected for CAD 560. B keeps SIM-E1 excluded from replay and verifies other channels have zero effects. B records provider authorization SIM-DISP for a replacement of SIM-E2 only, reconciles the CAD 400 original and CAD 560 replacement funding/ledger treatment, confirms the CAD 324 liability remains attributable once to SIM-P1, and independently approves SIM-B2 at 13:14. The provider confirms that the approved replacement can meet the target cutoff. Routine fallback is ineligible.
3. A is authorized to submit only SIM-B2 at 13:16. B monitors both batches and records SIM-INC-CLOSE on March 28 after CAD 400 original plus CAD 560 replacement settles and reconciles to the CAD 960 register. No full-batch replay or second payment for SIM-E1 occurs.

### Additional hard stops

| Injected condition | Tabletop decision and evidence |
|---|---|
| SIM-K6 missing | B logs SIM-H1 at the prerequisite review. Go/no-go remains held until applicable written acceptance is verified. |
| Actual backup fails isolated restore | B logs SIM-H2 at the restore checkpoint. Go/no-go remains held until the actual recovery artifact passes. |
| Unresolved failure at 13:16 with fallback needed | B logs SIM-H3 and escalates to the contingency desk with the affected cohort, proof of deadline and next check at 13:20. Both senders remain held until external state and contingency authorization are verified. |

### Verification record

- Reviewed the blank master offline against the required scope, named gate roles, time fields, worksheets and closeout records.
- Walked the success, rollback and partial acceptance routes from the shared baseline. Verified independent approval, sole-sender handoffs, scope of replacement and the three additional hard stops.
- Recomputed CAD 3,000 opening gross in both staging scenarios, the +10 and −10 employee variances, CAD 960 net and settlement, CAD 324 first-run liabilities and the 13:15 UTC fallback start. Checked the normal and recovery event order against cutoff times.
- Verified the exercise uses fictional inputs. Live evidence, approval signatures and provider procedures are operator inputs.
- A Python 3 check independently recalculated the opening and first-pay controls and deadline ordering, and checked required headings, Markdown table widths and offline readability.