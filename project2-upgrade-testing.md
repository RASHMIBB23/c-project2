# Project 2: Release Upgrade Testing & Defect Management (ServiceNow)

Simulated client: Brightwave Technologies. This project tests and upgrades the Project 1 "New Hire Onboarding" solution.
Status: TEMPLATE. Every Result / Actual / Date cell is blank until you run it yourself. Only claim what you ran.

---

## 1. Scope and approach

- Goal: confirm the onboarding solution still works after a platform release upgrade, log defects, and communicate changes to the client.
- Method: (1) read release notes, (2) rate impact, (3) run regression tests, (4) log and fix defects, (5) raise change requests, (6) notify the client, (7) write a test summary.
- Tool: your ServiceNow PDI. A PDI upgrades to the newest release when you request it or when it is re-provisioned. If your instance is already on the latest release, review the latest release notes and run the tests as a "post-release regression" instead.

## 2. Upgrade impact analysis

Open docs.servicenow.com, search "release notes" for the family release (e.g. the latest one), and read: Upgrade and migration notes, Deprecated features, Changes to existing behavior. For each item that touches your build, add a row. Do not copy items you did not find.

| # | Release note item (your finding) | Affects (component) | Risk (H/M/L) | Likelihood | Remediation | Retest case |
|---|---|---|---|---|---|---|
| 1 | | Catalog item / variables | | | | TC-01 |
| 2 | | Catalog Client Script | | | | TC-05 |
| 3 | | Flow Designer actions | | | | TC-07 |
| 4 | | Approvals | | | | TC-08 |
| 5 | | Email notifications | | | | TC-11 |
| 6 | | ACL / User Criteria | | | | TC-13 |

Risk rule: High = a core step (submit, approve, task creation) could fail. Medium = works but behaves differently. Low = cosmetic.

Upgrade readiness checklist (tick as you do):
- [ ] Update set of the Project 1 build exported and saved (backup)
- [ ] Release notes reviewed, impact table filled
- [ ] Test data (users, groups) present
- [ ] Baseline test run done BEFORE upgrade
- [ ] Post-upgrade run done and compared

## 3. Test plan

- Objective: verify REQ-01 to REQ-10 (use the numbers from your Project 1 requirements list) before and after the upgrade.
- Types: functional, negative, edge, security (role access), regression.
- Environment: PDI. Users: HR Manager, Hiring Manager, IT Fulfiller, Facilities Fulfiller, plus one non-HR user.
- Entry criteria: Project 1 build complete. Exit criteria: all High-risk tests pass; open defects documented.
- Run each test twice: baseline (pre-upgrade) and post-upgrade.

## 4. Test cases and traceability

| ID | Req | Type | Steps | Expected | Baseline | Post-upgrade | Notes |
|---|---|---|---|---|---|---|---|
| TC-01 | REQ-01 | Positive | HR opens catalog, orders New Hire Onboarding with all fields | Request created | | | |
| TC-02 | REQ-02 | Negative | Submit with Employee Name empty | Form blocks submit, mandatory message | | | |
| TC-03 | REQ-02 | Edge | Employee name with 100+ characters / special characters | Accepted or clean error, no crash | | | |
| TC-04 | REQ-02 | Edge | Manager field left empty | Blocked | | | |
| TC-05 | REQ-03 | Negative | Start date in the past | Client script blocks | | | |
| TC-06 | REQ-03 | Edge | Start date = today | Behaves as per requirement | | | |
| TC-07 | REQ-04 | Positive | Submit valid request | Approval created for manager | | | |
| TC-08 | REQ-04 | Positive | Manager approves | IT task created for IT Support | | | |
| TC-09 | REQ-05 | Positive | Approve with Building Access = Yes | Facilities task created | | | |
| TC-10 | REQ-05 | Negative | Approve with Building Access = No | No Facilities task | | | |
| TC-11 | REQ-06 | Positive | Close all tasks | Request Complete, HR email sent | | | |
| TC-12 | REQ-07 | Negative | Manager rejects | HR rejection email, no tasks | | | |
| TC-13 | REQ-08 | Security | Non-HR user opens the catalog item | Item not visible / not orderable | | | |
| TC-14 | REQ-09 | Security | Facilities user opens the request | Sensitive fields hidden (if implemented) | | | |
| TC-15 | REQ-10 | Regression | Re-run TC-01 to TC-12 after upgrade | Same results as baseline | | | |

Traceability matrix (fill after execution): REQ-01 -> TC-01 | REQ-02 -> TC-02, 03, 04 | REQ-03 -> TC-05, 06 | REQ-04 -> TC-07, 08 | REQ-05 -> TC-09, 10 | REQ-06 -> TC-11 | REQ-07 -> TC-12 | REQ-08 -> TC-13 | REQ-09 -> TC-14 | REQ-10 -> TC-15.
Adjust to match your real requirement wording.

## 5. Defect register

You need real defects. Either log what you actually find, or deliberately introduce the ones below in a copy of your build, and mark them "seeded" in the register. Each has repro steps, retest steps, root cause and fix.

| ID | Title | Severity | Priority | Status |
|---|---|---|---|---|
| DEF-01 | Rejection email not sent to HR | Medium | High | |
| DEF-02 | Facilities task created even when Building Access = No | High | High | |
| DEF-03 | Past start date accepted | Medium | Medium | |
| DEF-04 | Non-HR user can order the item | High | High | |
| DEF-05 | Approval goes to wrong user (hard-coded approver) | High | High | |
| DEF-06 | Completion email shows blank manager name | Low | Low | |
| DEF-07 | UI Policy does not hide Badge notes field | Low | Medium | |
| DEF-08 | Flow fails silently when manager is inactive | Medium | Medium | |

### DEF-01 Rejection email not sent
- Repro: order item, manager rejects, check HR inbox / System Mail > Outbox.
- Expected: HR gets rejection email. Actual: none.
- Root cause (seed): rejection branch notification action disabled or condition wrong.
- Fix: re-enable the Send Email action on the rejected branch; verify the condition.
- Retest: repeat repro; email appears in Outbox. Re-run TC-12.

### DEF-02 Facilities task when no access needed
- Repro: order with Needs Building Access = No, approve, open Tasks.
- Root cause (seed): If condition removed or checks the wrong variable.
- Fix: restore the condition "Needs Building Access is true".
- Retest: TC-09 and TC-10.

### DEF-03 Past start date accepted
- Root cause: Catalog Client Script not applied to the catalog item, or wrong variable name.
- Fix: set Applies to = catalog item, correct the variable name, retest TC-05.

### DEF-04 Non-HR user can order
- Root cause: User Criteria missing or "Available for" not set.
- Fix: add HR role/group User Criteria under Available For; retest TC-13 with impersonation.

### DEF-05 Hard-coded approver
- Root cause: approver set to a fixed user instead of the Manager variable.
- Fix: map approver to the Manager variable; this also fixes a Project 1 scorecard item (no hard-coded values).

### DEF-06 Blank manager name in email
- Root cause: wrong variable reference in the email script/template.
- Fix: correct the reference to the Manager variable display value.

### DEF-07 UI Policy not hiding field
- Root cause: UI Policy not set to "Applies on Catalog Item view" / reverse-if-false off.
- Fix: enable both options.

### DEF-08 Inactive manager
- Root cause: no condition handling when approver inactive.
- Fix: add a check before the approval and notify HR instead.

## 6. Change requests (draft two)

### CR-001: Hide sensitive fields from fulfillers (from DEF-risk / REQ-09)
- Requested by: Brightwave HR. Prepared by: Rashmi B.
- Description: restrict personal email and ID fields so only HR can see them.
- Business reason: data privacy.
- Impact: end users (fulfillers) will no longer see these fields on tasks.
- Effort estimate: 2 hours. Risk: Low. Rollback: revert the update set.
- Test plan: TC-14 plus one fulfiller walkthrough.
- Approval: ______ Date: ______

### CR-002: Replace hard-coded approver with Manager variable (DEF-05)
- Description: approvals route to the manager named on the request.
- Impact: approvals reach the correct person; no user-visible UI change.
- Effort: 1 hour. Risk: Low. Rollback: revert update set.
- Test plan: TC-07, TC-08.
- Approval: ______ Date: ______

## 7. Troubleshooting write-ups (3)

For each, write what you really saw. Template, with the likely scenarios:

**Case 1: Notification not received.** Symptom: no email. Diagnosis: System Mail > Outbox / Email Logs, check notification active, conditions, recipients, event queue, and whether the instance sends email at all (PDIs often don't deliver real email, so verify in the Outbox). Root cause, fix, prevention.

**Case 2: Flow did not run.** Symptom: request created but no approval. Diagnosis: Flow Designer > Executions, read the error and the failed action. Root cause (e.g. flow inactive, trigger condition wrong). Fix, prevention.

**Case 3: User cannot see the item.** Symptom: HR cannot order. Diagnosis: impersonate, check User Criteria, roles, catalog category access. Root cause, fix, prevention.

Resources to cite (only the ones you actually used): ServiceNow product docs, Developer Community forums, instance logs (System Logs), Flow execution details.

## 8. Escalation (if needed)

If a High defect cannot be fixed in the time, escalate to the engagement lead: Issue, Impact, Options, Recommendation (same format as Project 1).

## 9. Client communication

### Email 1: Defect notification
Subject: Brightwave Onboarding: defect DEF-02 identified and resolved

Hi [Client name],

During regression testing we found that the Facilities task was created even when building access was not requested (DEF-02, severity High).
Impact: unnecessary Facilities tasks for some requests.
Resolution: we corrected the flow condition and retested; the issue no longer occurs.
No action is needed from your team.

Regards,
Rashmi B

### Email 2: Change request notice
Subject: Change request CR-001 for approval

Hi [Client name],

We propose restricting the personal email and ID fields to HR only (CR-001). Fulfillers will no longer see these fields on their tasks. Estimated effort is 2 hours with low risk. Please reply to approve so we can schedule it.

Regards,
Rashmi B

## 10. Test summary report (fill with real numbers)

- Release tested: [family name / version]
- Test cases executed: [X of 15]
- Passed: [ ] Failed: [ ] Blocked: [ ]
- Pass rate: [ ]% (passed / executed)
- Defects logged: [ ] (High [ ], Medium [ ], Low [ ])
- Defects fixed and retested: [ ]
- Open defects: [ ] with owner and plan
- Changes in end-user functionality: [list, e.g. none / sensitive fields now hidden]
- Risks and recommendation: [go / go with conditions / no-go]

## 11. Resume bullets (use only real numbers)

- Assessed upgrade impact of a ServiceNow release on a simulated onboarding solution; rated [X] changes by risk and defined remediation.
- Wrote and executed [X] test cases with a requirements traceability matrix; achieved [X]% pass rate after fixes.
- Logged and resolved [X] defects with reproduction steps, root cause and retest steps; drafted [2] change requests and client notifications.
- Documented [3] troubleshooting cases using logs, vendor docs and community forums.

## 12. Interview points

1. Difference between regression testing and functional testing.
2. How you rated risk and why.
3. Walk through one defect: repro, root cause, fix, retest.
4. Why a change request was needed instead of just fixing it.
5. How you would communicate a High defect to a client.
6. What you would automate next (ATF, ServiceNow Automated Test Framework).
