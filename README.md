# SOC 2 Audit Evidence & Request Tracker

## Target role
Junior GRC Analyst / SOC 2 Analyst / IT Audit Associate / Audit Coordinator.

## Requirement this project demonstrates
Responding to auditor requests, coordinating internal and external audit evidence, tracking owners and deadlines, checking evidence quality before submission, and escalating late or rejected items.

## What I built
A fictional mid-audit workflow for **Northstar Cloud**, a fictional 40-person B2B SaaS company:
- A 40-item auditor request register with indicative SOC 2 Trust Services Criteria mapping, evidence owner, evidence type, due date, status and notes.
- A dashboard summarizing total, ready, in-progress, not-started, late and rejected requests.
- Status dropdowns, filters, conditional formatting and a status chart.
- An evidence QA checklist with 15 checks applied to three sample requests.
- A Read Me tab explaining the simulation and operating assumptions.

## Mid-audit snapshot
Snapshot date: **5 December 2026**. The workbook includes deliberately mixed statuses so a reviewer can see ready, late and rejected work immediately. QA examples:
- **AR-001**: all five checks pass.
- **AR-008**: fails because approval timing is unclear.
- **AR-015**: fails because testing evidence is missing and the evidence package is incomplete.

"Ready" means internally assembled and ready for auditor review. It does not mean the auditor has accepted the evidence.

## How to run
1. Download `tracker/soc2_audit_tracker.xlsx`.
2. Open it in Microsoft Excel, or upload it to Google Drive and open with Google Sheets.
3. Start on the **Dashboard** tab.
4. Use **Audit Tracker** to filter by status, owner or due date.
5. Use **Evidence QA** to record checks. A failed check should be remediated and reviewed again before submission.
6. Replace fictional evidence references with approved internal links only in a real, access-controlled environment.

## What I would do differently in production
- Connect the tracker to a controlled evidence repository with role-based access, immutable audit logs, version history and retention rules.
- Use automated reminders and escalation paths based on due dates, owner workload and audit milestones.
- Separate request status, evidence review status and auditor disposition instead of overloading one status field.
- Add evidence metadata: source system, collection timestamp, period covered, control owner, reviewer, hash/checksum and expiration/revalidation date.
- Add approval workflows and prevent submission when mandatory QA checks fail.
- Integrate with ticketing, identity, cloud logging and GRC systems through least-privilege service accounts.
- Define a controlled change process for SOC 2 criteria mappings and maintain mapping rationale.
- Use a real date-driven overdue formula and distinguish paused, waived, not applicable and blocked requests.

## What I learned
An audit tracker is not just a to-do list. It is a coordination and quality-control mechanism. A request can be marked complete while still containing weak evidence: the wrong period, missing approval, incomplete population, unclear ownership or an unsupported control mapping. The QA gate makes those weaknesses visible before submission. I also learned that "ready for auditor review" and "accepted by the auditor" are different states and should never be conflated.

## Data and scope disclaimer
All company, people, dates, requests, statuses and evidence examples in this repository are fictional and created for portfolio demonstration. This is not an audit opinion, legal advice, or a determination of SOC 2 compliance. Criteria mappings are indicative and should be validated against the applicable Trust Services Criteria, system description and examination scope.

## Repository structure
```text
soc2-audit-evidence-tracker/
├── README.md
├── tracker/
│   └── soc2_audit_tracker.xlsx
├── documentation/
│   ├── auditor_request_list.md
│   ├── evidence_qa_checklist.md
│   └── control_mapping.md
├── dashboard/
│   └── dashboard_preview.png
└── screenshots/
    └── audit_snapshot.png
```
