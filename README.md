# AI Multi-Board Triage & Governance Router

A browser-only triage calculator for drafting an AI-system priority, risk profile,
proportionate governance route, specialist-screening prompts and lifecycle
handoffs. It preserves the tool's purpose as one front door for priority/risk
triage and multi-forum routing, with an additional retirement/decommissioning
workflow. The browser stores nothing you enter and sends no data to a server.
It also includes eleven fictional demo scenarios (see **Pilot lab demo** below).

**Public Pages:** https://kimabercromby.github.io/AIGovernanceTriage-MultiBoard/

## Pilot lab demo

A **Pilot lab** panel at the top of the triage form loads one of eleven uses of a
made-up system, *DEMO: Riverside Repairs Assistant* (AIR-DEMO-01, UC-DEMO-01 to
UC-DEMO-11). Together they produce every AGPI priority (1 to 5), every risk tier
(Low to Critical) and agency tiers T1 to T5, using the tool's own logic. Under the
suite version 1.0 draft tier-assignment table (AIG-AGT-02 / AIG-AGT-03 Tables A and B) UC-DEMO-06
moved from T0 to T1 (its Consequence score of 1 sets a T1 floor), so no scenario now
shows T0; its scores were left unchanged.

The demo is guarded so it cannot be mistaken for, or turned into, a Council record:

- the identifiers are marked DEMO and are not Council-issued;
- a fixed banner states the data is fictional while a demo is loaded;
- every export, copy and print route is switched off while a demo is loaded;
- **Clear demo** reloads the page, so no demo value carries into a real triage.

The scenarios live in `src/pilot-scenarios.js` and the guard in `src/pilot-demo.js`.
`test/pilot-scenarios.test.js` checks each scenario still produces its documented
outcome, and that every export control the tool wires up is blocked in demo mode.

## Suite alignment and status

This tool is aligned as a review aid to proposed, separate AI governance
workbook drafts: **AI governance suite version 1.0 draft (16 October 2026)**, the Playbook,
Gate Map AIG-DEC-01, AGPI Triage AIG-ASS-01, Risk Worksheet AIG-ASS-02,
Deployment and Rollout Plan AIG-OPS-01, Monitoring Log AIG-OPS-02, Register
AIG-INV-04, Gate Log AIG-DEC-04, Agent Record AIG-AGT-04 0.7 and Capabilities and System Map
AIG-INV-05. They are **proposed and unapproved**,
not an approved or live policy, process or record. This public tool does not read
or write controlled records and must not be treated as issued authority.

Rules applied (Proposed — for Council confirmation):

- **Agents built on an approved platform (Playbook Appendix F.8).** A first
  question asks whether the use is an agent that staff built on a platform already
  on the AI Register (for example Microsoft 365 Copilot). If so, seven triggers sort
  it into personal (LGA Tier 1), approved pattern (LGA Tier 2), pattern not yet
  approved, or individually governed (LGA Tier 3); any trigger answered Yes or Unsure
  means individually governed, and sharing with the whole organisation is itself a
  trigger. Personal and approved-pattern agents need no triage of their own; a new
  pattern is triaged once; an individually governed agent gets the full triage and
  the Agentic Triage. The screening record download matches the Platform Agent
  Inventory sheet of the Agent Record (AIG-AGT-04) column for column. "Pre-fill
  the triage below" copies the answers into step 1. The screen sits outside the
  triage form and never changes the AGPI, risk or agency calculations.
- **Environmental considerations (Playbook §4.3.15).** Optional. Four answers give
  Green (no foundation model, low or medium intensity, supplier practices disclosed),
  Red (foundation model at very high intensity with supplier practices not disclosed
  or unknown) or otherwise Amber, with the §4.3.15 next steps. Separate CSV download
  (AIR-ID, System, Flag, Intensity, Supplier Info Needed, Notes); it never changes the
  tier or the AI Register export.

- **Priority is urgency only.** AGPI bands per AIG-ASS-01; a Resident Impact or Legal &
  Regulatory Exposure score of 5 sets at least Priority 2; a use with a §4.4.6 trigger
  (AIG-ASS-01 row 23 Yes or Unsure) cannot be Priority 5 and becomes at least Priority 4
  (trigger floor, row 24). Governance Investigation Required? (B19) Yes routes to
  discovery. The priority does not set the route or assurance depth.
- **What's happening?** New use, change to a use in governance, found already in use,
  or already approved. AI found already in use always gets full retrospective intake,
  never light-touch; a change re-enters intake on the same AIR-ID.
- **Light-touch needs an all-No Fast Track.** The Fast-Track Screening (AIG-INV-02)
  outcome is asked in step 1. Light-touch is shown only when all ten answers are No,
  the profile does not contradict them (it cannot act, no personal data, not
  public-facing) and the use is otherwise Low, Priority 4 or 5, with no trigger. Any
  Yes or Unsure, or no Fast Track, gives the Standard route at the Low tier, and the
  route banner says why.
- **Governing tier sets the route:** the highest of the risk tier (inherent until
  controls are evidenced; High/Critical reductions need independent verification),
  the §4.4.6 trigger floor, the impact floor (any confirmed Impact 5 → at least
  Medium) and, for action-capable uses, the agency-tier minimum (T0/T1 none, T2
  Medium, T3 High, T4 High or Critical without evidenced per-action review, T5
  Critical). "Can it act?" Unsure counts as Yes; per-action review Unsure counts as
  No (Critical floor).
- **Gates 1 and 3 (AIG-DEC-01 Gate 1 and 3 rule):** Gate 1 decides whether the
  Council takes a use or system on; Gate 3 decides the investment and business case.
  With no new investment ("New investment needed?" No; Unsure counts as Yes), at Low
  or Medium, for a use that cannot act, Gate 3 is proposed Not applicable. Gate 1 is
  also proposed Not applicable for a new use, or a change to a use already in
  governance, under an existing AIR-ID; a system new to the Council always goes to
  Gate 1, even if free. A change still re-enters intake and is never Light-touch.
  For an existing AIR-ID, both gates stay unless "Is the system's approval current?"
  is Yes (Unsure counts as No); the AI Governance Lead (or governance secretariat) checks it against the Register. What a N/A gate carried (screening
  outcome, which may be by reference to a current covering assessment; purpose and
  benefits; any assurance opinion) moves to Gate 5 where it applies, otherwise Gate 6.
  Column J of an N/A row is left for the AI Governance Lead (or governance secretariat); the proposed rationale is
  in the handoff guidance column.
- **Agent Record level (suite version 1.0 draft; Playbook F.3):** after "Assess agency" the tool shows
  the level of AIG-AGT-04 Agent Record the agent needs: Core for every agent that can act;
  Core plus features where persistence, memory, tool discovery, credential access or
  delegation switch on their own sheets (the memory flag covers working, retrieved or
  persistent memory); Full at T3 and above, with financial authority or
  while the tier is unassessed. The core record includes the Agency Profile row behind the tier. The Agent Record export marks the core fields, which the
  Council must answer itself (never "Not disclosed by supplier").
- **Answers that contradict each other (suite version 1.0 draft):** the stricter answer applies and
  the tool says why. "No new investment" with a new contract, licence change or
  contract variation keeps Gates 1, 3 and 4; an all-No Fast-Track Screening with a
  governing tier above Low keeps the higher tier and asks for the answers and scores to
  be checked with the AI Governance Lead.
- **Gates (AIG-DEC-01):** Gate 2 and Gate 6 are mandatory for every
  action-capable use (T0 included) and Gate 6 grants the permitted autonomy level;
  Gate 4 applies wherever a procurement, new contract, licence change or contract
  variation is needed; for an existing contract or licence, or a free public tool, it
  is "N/A — existing contract / free tool" with the rationale and the supplier checks
  that still apply (data processing terms; AIG-ASS-08 sections 5 and 8); in-house
  builds are N/A; Gate 5 from Medium; resident-facing generative AI at
  Medium needs the AIG-ASS-11 Section 7 adversarial test before Gate 6; the Gate 6
  evidence list carries the AIG-OPS-01 section 8 business continuity link (since v3.9.1:
  prioritised activity in the business continuity plan? Yes / No / Not known). The AI
  Assurance Board advises and never decides.
- **Agency tier:** the AIG-AGT-02 / AIG-AGT-03 tier-assignment table (Tables A and B,
  highest floor wins; a kill-switch that is not demonstrated is a rule D1 trigger).
  Autonomy 0 with every action human-approved is valid, so a T0 agent can be assessed.
- **Control evidence:** controls count only when evidenced with a reference (and, for a
  High or Critical inherent tier, independently verified with a reference), exactly as
  AIG-ASS-02 E37:E41; the risk pre-fill exports those four fields for Risk Assessment
  E37:E40 so the pasted worksheet recomputes the same governing tier.
- **Monitoring minimum:** the summary states the Playbook §6.4.4 cadence (operational,
  performance, formal) and the AIG-OPS-02 minimum sample for the governing tier, and
  that action-capable uses have a raised cadence (size set by the Council).
- **Retirement:** every Appendix E.7 closure question is asked for every retirement;
  the current priority sets urgency only.

- **AIG-INV-04:** permanent Council-issued AIR-ID and current assurance state. Look up and
  verify an existing AIR-ID in the current controlled workbook; this tool never
  creates one. Its register review handoff is explicitly non-importable and does not
  assert current approval, operational state or assurance. The one-row-per-AIR-ID
  Assessment summary priority remains blank in a use-specific handoff; use triage
  is not copied into the system-level priority summary.
- **Use-case scope:** one AIR-ID identifies a system, not every purpose for which it
  may be used. Triage priority and risk for each materially different outcome/workflow
  separately, including non-agentic uses, with a distinct UC-ID for each use. The
  operator may enter an existing or provisional UC-ID, or explicitly leave it pending;
  pending means use-specific UC-ID not yet supplied, never a shared-system-baseline
  selection. This tool never issues or independently verifies UC-IDs. Each export carries the
  exact scoped purpose and identifier context. A system-level record, map relationship
  or triage score is not use approval.
- **AIG-DEC-04:** its proposed draft separates prospective **Gate Plan**, dated **Gate
  Events**, and event-linked **Gate Conditions**. The "Download Gate Log plan rows"
  export gives paste-ready rows for the Gate plan sheet only: one row per AIG-DEC-01
  decision gate 1 to 6, columns A to L, with Gate / forum from the workbook's gate
  list, Requirement Required or Conditional (Gate 4 Not applicable under the AIG-DEC-01
  v1.11 rule, with a draft rationale for the AI Governance Lead to confirm) and Plan state Planned
  (Plan ID and target date left blank for the AI Governance Lead (or governance secretariat)), followed by
  column M headed "Row check" exactly as in the workbook and left empty (it is the
  workbook Row check formula: paste columns A to L only), one blank spacer column,
  and guidance columns that are not pasted. It never creates Gate Events or Conditions.
- **AIG-INV-05 Capabilities and System Map:** a proposed controlled catalogue
  artefact, not approved or adopted. Triage offers a
  clearly labelled proposal for outcome-led use cases, capabilities and a UC →
  CAP relationship without an AIR-ID. It carries only an operator-entered UC-ID
  or a pending marker, with proposed pointers to the separate UC current view.
  The System map accepts only an existing official AIR-ID; the map is not a
  second register or source of decisions/status.
- **AIG-DEC-03:** authorised decisions remain in the decision record or approved native forum
  minutes. The tool can prepare decision prompts; it does not decide or approve.
- **AIG-AGT-04 / AIG-AGT-05:** AIG-AGT-04 is authoritative for agent scope and permissions;
  AIG-AGT-05 covers derived delegation paths. A map link, agency classification,
  Agent Record handoff or capability vector grants no authority.

AGPI is governance prioritisation, not a legal risk finding or waiver. Every
priority tier includes Equality Act 2010 section 149, Human Rights Act 1998
section 6 and data-protection/privacy screening prompts. Equality, legal,
privacy/DPO, commercial and other responsible owners determine applicable
case-specific duties and whether a fuller assessment is required. ATRS, EU AI
Act and procurement outcomes are conditional where relevant and require
case-specific/legal or commercial owner confirmation. This tool does not claim
legal scope, FRIA completion, publication, ISO conformity, approval or verified
evidence.

## Workflows

- Enter a system profile, AGPI dimension scores, risk impacts and any mandatory
  escalation triggers.
- Enter the exact purpose/outcome being assessed and an existing/provisional
  operator-supplied UC-ID, or leave the UC-ID explicitly pending. Re-score each
  materially different use independently; the same AIR-ID remains the system
  identity. This applies to non-agentic as well as agentic use.
- Review the separate governance-priority and risk classifications, screening
  prompts, assurance evidence plan and configured governance route.
- Run agentic triage when a system can act. It proposes a tier and containment
  review; AIG-AGT-04 remains authoritative for permissions and delegations.
- Download an AIG-INV-04 review handoff, proposed controlled AIG-INV-05 map handoff,
  AGPI/risk/agentic pre-fills, Gate Log plan rows, artefact handoff or case
  summary, including a AIG-DEC-02 paper-review handoff with blank preparer and
  actual paper date. Outputs are drafts that must be reconciled with current
  records and local owners; they are not directly importable rows. UC-ID and
  scope values are prompts/pointers only: exports create no UC-ID, approval,
  filled decision status, delegated authority or Gate Event.
- Switch to retirement/decommissioning for a user-entered checklist and
  separate draft handoffs for a prospective plan, dated event and event-linked
  conditions. The checklist remains unverified and cannot assert readiness,
  decision completion or switch-off authority; it does not change Register
  status.

Default scores are synthetic examples until each score input has been entered
and the user confirms review. Calculated priorities, risk tiers, evidence
prompts and route decisions remain provisional decision support even after that
confirmation. Specialist applicability, evidence references and legal N/A
positions remain pending the relevant owner.

The calculations are decision-support aids, not legal advice, an assurance
opinion, formal assessment or deployment authority. Forums, local delegations,
legal scope and evidence quality must be confirmed by the responsible owners.

## Source, tests and static deployment

The source is maintained as readable JavaScript under `src/`; `index.html`
embeds the browser scripts so the public app is one self-contained static file.
There are no runtime dependencies or network calls.

After editing `src/`:

```sh
node scripts/build.js
node scripts/build.js --check
node --test test/*.test.js
```

`test/suite-v3.9.11-contract.test.js` checks every export's field labels, order and
controlled values against `test/fixtures/suite-v3.9.11-contract.json`, which records the
header rows and dropdown lists read from the suite workbooks (file, sheet and row).
`test/v392-findings.test.js` has one test for each v3.9.2 pilot-readiness fix.
Regenerate the fixture for a new suite release with
`python3 scripts/extract-suite-fixture.py <folder of suite .xlsx/.docx files>`.

Publish `index.html` from the repository root with GitHub Pages. The build
script synchronises maintained sources into the embedded scripts, preserving
self-contained/static deployment. Node.js is only needed for build and tests.

## Companion tools

- [Lifecycle Walkthrough](https://kimabercromby.github.io/AIGovernanceWalkthrough-MultiBoard/)
- [Triage Engines Simulation](https://kimabercromby.github.io/triage-engines-simulation/)

## Privacy

All calculations happen in the browser. The tool uses no cookies, analytics,
external services, persistent storage or credentials. Refreshing clears entered
values. Do not enter sensitive personal or special-category information.

## Two views: Service Owner and AI Governance Lead

The tool opens with a choice of two views (Playbook §3.8: the Service Owner supplies the facts; the AI Governance Lead scores priority and risk and sets the route).

- **Service Owner view** (`index.html#service-owner`): 19 plain-English questions about the system and its use, then the ten Fast-Track Screening questions (AIG-INV-02 Part B, word for word, Yes / No / Not sure), ending with **Download my answers for the AI Governance Lead** (a small JSON file to email). No scores, codes, routes or identifier fields are shown, so a Service Owner never scores their own case. Send Service Owners this link directly.
- **AI Governance Lead view** (default, `index.html#lead`): the full triage. **Start from a Service Owner's answers** loads that file into Step 1 and highlights every loaded answer for checking. A select answer that does not match an option, or a malformed AIR-ID, is left blank and reported. The route waits until the system name and both purposes are filled in, instead of showing a result from default scores. The platform-agent screen (Playbook F.8) is folded away by default.

The view layer is `src/role-mode.js`. It changes only what is shown and how Step 1 questions are worded; it never changes a value, option text or calculation. `test/role-mode.test.js` checks this.

### Fast-Track and "Not sure"

- The Service Owner's ten Fast-Track answers set the tool's own Fast-Track field (All ten No / One or more Yes or Unsure / Not done) and travel in the answers file. The Lead sees all ten answers when loading the file, to validate them (AIG-INV-02 Part C). If an earlier answer contradicts an all-No screen, the Service Owner is told straight away, using the same check the Lead sees. `scripts/extract-suite-fixture.py` captures the questions from AIG-INV-02, and a test fails if the tool's wording ever drifts from the form.
- "Could outputs materially affect individuals or services?" and "Public-facing or resident-facing output?" now accept **Unsure (counts as Yes)**. Unsure is treated as Yes in every check (Fast-Track conflicts, EIA and ATRS prompts, the adversarial test at Medium, the contestability prompt), so an unknown answer never lowers scrutiny (Playbook §3.10.1). Handoffs show it as "Unsure (treated as Yes until confirmed)". `test/unsure-answers.test.js` covers this.

