# Lab 18 – Service Value System & Continual Improvement

## 1. Objective

Apply ITIL Service Value System, Service Value Chain and Continual Improvement concepts to SLA monitoring and incident management in ServiceNow.

## 2. Environment

- Platform: ServiceNow Personal Developer Instance
- Date: 17 December 2026
- Status: Completed

## 3. Business Scenario

The Service Desk Manager wants to identify breached SLAs, investigate critical incidents and improve incident ownership.

## 4. Establish the Current Situation

The Task SLA table was accessed using:

task_sla.list

The following filter was applied:

- Has breached = true

The results displayed breached service-level records, including SLAs, OLAs and underpinning contracts.


<img width="1902" height="528" alt="image" src="https://github.com/user-attachments/assets/4dce77cb-51ef-4da3-9cd5-f68a71fc8d15" />

## 5. Identify Critical SLA Breaches

Additional filter conditions were applied:

- Has breached = true
- SLA definition = Priority 1 resolution (1 hour)
- Stage = In progress

Initial findings:

- Total breached P1 resolution SLAs: 7
- Cancelled: 1
- In progress: 6

The final filter displayed six ongoing P1 resolution SLA breaches.

<img width="1912" height="290" alt="image" src="https://github.com/user-attachments/assets/27563941-73eb-4527-9082-a3d25b40d207" />

## 6. Incident Investigation

Incident INC0010006 was selected for investigation.

Initial incident details:

- Category: Internal Applications
- Priority: 1 - Critical
- State: New
- Assignment group: Application Support
- Assigned to: Empty
- Response SLA: Breached
- Resolution SLA: Breached

The incident had been assigned to a support group but remained without an individual analyst.

This indicated a potential ownership and follow-up issue. The exact cause of the SLA breaches was not independently established.

<img width="1162" height="929" alt="image" src="https://github.com/user-attachments/assets/dc91b39f-e695-48c1-8e9f-4333eabd608f" />

## 7. Improvement Action

The following corrective actions were performed:

- Assigned to: John Carter
- State changed from New to In Progress
- Work notes added

Work notes:

SLA breach identified during continual improvement review. Incident assigned to an analyst for investigation.

The incident was updated and reopened to verify the changes.

<img width="1264" height="963" alt="image" src="https://github.com/user-attachments/assets/3ee9ff6e-417c-4dde-a161-6987cede7e76" />

## 8. Results

Before the improvement:

- State: New
- Individual ownership: Missing

After the improvement:

- State: In Progress
- Individual ownership: Established
- Work notes: Recorded

The existing SLA breaches were not reversed.

The incident remained open because no technical investigation or resolution had been completed.

## 9. ITIL Concepts Applied

### Service Value System (SVS)

Existing ITSM practices, technology and support resources were used to support service improvement.

### Service Value Chain (SVC)

Relevant activities included:

- Plan: Identify improvement priorities.
- Deliver and Support: Establish incident ownership.
- Improve: Review SLA performance and verify corrective actions.

### Continual Improvement

The following activities were demonstrated:

- Assess the current situation.
- Identify an improvement opportunity.
- Implement a corrective action.
- Verify the result.

## 10. Recommendations

- Regularly monitor breached SLAs.
- Review critical incidents without assigned analysts.
- Establish clear incident ownership.
- Escalate critical incidents before SLA deadlines.
- Measure future SLA performance.

## 11. Skills Developed

- Task SLA navigation
- Advanced filtering
- SLA breach identification
- Critical incident investigation
- Incident ownership management
- Continual improvement
- Corrective action verification

## 12. Conclusion

This laboratory demonstrated how ServiceNow can support continual improvement through SLA monitoring, incident investigation and corrective actions.

Incident ownership was improved and the changes were successfully verified.

Long-term SLA performance improvement requires further monitoring and measurement.

All activities were performed in a simulated ServiceNow environment.

Lab Status: Completed.







