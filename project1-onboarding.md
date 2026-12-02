# Project 1: Employee Onboarding Automation (ServiceNow)

Simulated client: Brightwave Technologies. Platform: ServiceNow Personal Developer Instance (free at developer.servicenow.com).
All results, scores and dates are blank until you run the work. Claim only what you ran.

## 1. Discovery

### Interview notes (fictional, write-up)
Interviewee: Priya Nair, HR Manager. Interviewer: Rashmi B.
- Onboarding starts when HR emails the hiring manager; the manager then emails IT and Facilities separately.
- Pain points: lost emails, laptops not ready on day one, no way to see status, HR chases people manually.
- Volume: roughly 15 to 20 new hires a month.
- Wants: one request form, manager approval, automatic tasks, and a notification when everything is done.
- Concern: personal email and national ID of the new hire should not be visible to everyone.

### Current state
HR email -> Manager email -> IT email -> Facilities email -> HR follows up by phone/email.

### Future state
HR submits one catalog request -> Manager approves in ServiceNow -> IT task and (if needed) Facilities task created automatically -> HR is notified on completion or rejection.
(Draw both in draw.io and add images to screenshots/.)

### Gap analysis
| Current | Desired | Gap | Solution |
|---|---|---|---|
| Email chains | Single request | No central intake | Catalog item |
| Manual approval by email | Tracked approval | No audit trail | Flow approval |
| Manual task assignment | Automatic tasks | Delays | Catalog tasks by group |
| No visibility | Status visible | No tracking | Request / task states |
| Everyone sees personal data | Restricted fields | Privacy risk | Field restrictions (see escalation) |

### Requirements
- REQ-01 HR can submit a new hire request.
- REQ-02 The form captures name, department, job title, start date, manager, laptop type and building access.
- REQ-03 Start date cannot be in the past.
- REQ-04 The hiring manager must approve the request.
- REQ-05 After approval, IT Support gets a task.
- REQ-06 Facilities gets a task only if building access is Yes.
- REQ-07 HR is notified when onboarding is complete.
- REQ-08 If rejected, HR is notified and no tasks are created.
- REQ-09 Only HR can order the item.
- REQ-10 Sensitive fields are restricted from fulfillers.

## 2. Build steps

### Step A: Users and groups (15 min)
1. User Administration > Groups > New: create `IT Support` and `Facilities`.
2. Users > New: create HR Manager, Hiring Manager, IT Fulfiller, Facilities Fulfiller. Add fulfillers to their groups.
3. Give HR Manager a role or group used for User Criteria (e.g. group `HR`).
4. Concept: user = person, group = team that receives tasks, role = permission.

### Step B: Catalog item (35 min)
1. Service Catalog > Catalog Definitions > Maintain Items > New. Name: `BW_New Hire Onboarding`. Add to a catalog and category.
2. Variables (prefix BW_ for custom artifacts):
   - Employee Name (Single Line Text, mandatory)
   - Personal Email (Email)
   - Department (Single Line Text)
   - Job Title (Single Line Text)
   - Start Date (Date, mandatory)
   - Manager (Reference > User, mandatory)
   - Laptop Type (Select Box: Windows, Mac)
   - Needs Building Access (Checkbox)
   - Badge Notes (Single Line Text)
3. UI Policy (Catalog UI Policies, applies to this item): when Needs Building Access is true, show Badge Notes; reverse if false; enable "Applies on Catalog Item view".
4. Catalog Client Script (type onSubmit, applies to this item). Replace variable names with yours:

```javascript
function onSubmit() {
    var start = g_form.getValue('start_date');
    if (!start) return true;
    var today = new Date();
    today.setHours(0, 0, 0, 0);
    var chosen = new Date(start);
    if (chosen < today) {
        g_form.addErrorMessage('Start date cannot be in the past.');
        return false;
    }
    return true;
}
```
5. Available For: add User Criteria so only the HR group can see/order the item.

### Step C: Flow (40 min)
Flow Designer > New > Flow. Name: `BW_Onboarding Flow`. Add a description.
1. Trigger: Service Catalog (select the catalog item).
2. Action: Ask for Approval. Approver = the Manager variable (do not hard-code a user). Rule: approved by the approver.
3. If approved:
   - Create Catalog Task: assignment group = IT Support; short description "Provision laptop, email and software for {Employee Name}".
   - If Needs Building Access is true: Create Catalog Task, assignment group = Facilities (badge and desk).
   - Wait for tasks to complete, then update the request to Closed Complete and send email to HR.
4. If rejected: Send Email to HR ("Onboarding request rejected") and end.
5. Save, Activate.

### Step D: Notifications (15 min)
System Notifications > Email > Notifications > New. Create three: approval requested, task assigned, onboarding complete. Use variables for names/dates and the instance's email preview to check content. Note: PDIs may not deliver external email; verify in System Mail > Outbox.

### Step E: Run it (20 min)
Impersonate HR Manager and order the item. Impersonate the manager and approve. Check tasks, then close them and confirm the completion email in the Outbox. Run once with building access Yes and once with No. Screenshot each step.

## 3. Test cases
| ID | Req | Type | Steps | Expected | Result |
|---|---|---|---|---|---|
| TC-01 | REQ-01 | Positive | HR orders item with valid data | Request created | |
| TC-02 | REQ-02 | Negative | Submit with name empty | Blocked | |
| TC-03 | REQ-02 | Edge | Very long name / special characters | Accepted or clean error | |
| TC-04 | REQ-03 | Negative | Past start date | Error message | |
| TC-05 | REQ-03 | Edge | Start date = today | Accepted | |
| TC-06 | REQ-04 | Positive | Submit valid request | Approval sent to manager | |
| TC-07 | REQ-05 | Positive | Manager approves | IT task created | |
| TC-08 | REQ-06 | Positive | Access = Yes, approve | Facilities task created | |
| TC-09 | REQ-06 | Negative | Access = No, approve | No Facilities task | |
| TC-10 | REQ-07 | Positive | Close all tasks | Request complete, HR emailed | |
| TC-11 | REQ-08 | Negative | Manager rejects | HR emailed, no tasks | |
| TC-12 | REQ-09 | Security | Non-HR user opens item | Not available | |
| TC-13 | REQ-10 | Security | Fulfiller views task | Sensitive fields hidden | |

## 4. Build quality scorecard (score yourself honestly)
| # | Criterion | Score (0-10) | Follow-up action |
|---|---|---|---|
| 1 | Naming standards (BW_ prefix) | | |
| 2 | No hard-coded values | | |
| 3 | Role-based access applied | | |
| 4 | Flow documented and commented | | |
| 5 | Error handling (rejection path) | | |
| 6 | Notifications tested | | |
| 7 | Variables validated | | |
| 8 | Update set / scoped app clean | | |
| 9 | Performance (no unnecessary queries) | | |
| 10 | Requirements traced | | |

Total: [ ] / 100. Log a follow-up for anything below 10 and close it out.

## 5. Escalation notes

### Escalation 1: Scope creep (payroll integration)
- Issue: the client asked for a live integration with their payroll system.
- Impact: out of the agreed scope; adds effort, risk and dependency on the client's payroll vendor.
- Options: (a) decline; (b) raise a change request with estimate; (c) deliver a manual export as a stopgap.
- Recommendation: raise a change request with an estimate and keep the current release on schedule.

### Escalation 2: Data privacy risk
- Issue: the form collects personal email and national ID, and all fulfillers can see them.
- Impact: privacy and compliance exposure for the client.
- Options: (a) remove the fields; (b) restrict field read access to HR; (c) mask the values on tasks.
- Recommendation: restrict fields to HR with field-level access control and mask values on tasks.

## 6. Interview prep
1. Request vs requested item vs catalog task: the request is the order, the requested item is the specific item in it, and the catalog task is the fulfillment work assigned to a group.
2. Why groups, not named users: people change; groups keep assignment stable.
3. How approval and rejection branch in the flow.
4. What a UI Policy does (shows/hides fields without code) vs a client script (runs in the browser).
5. How you scored quality and what you fixed.
6. One escalation and why.
7. What you would add: dashboard, more tests, ATF automation.

## 7. Resume bullet (use real numbers)
Built an onboarding workflow in ServiceNow for a simulated client with a catalog item, manager approval, conditional task creation and email notifications; executed [X] test cases and logged [X] defects.
