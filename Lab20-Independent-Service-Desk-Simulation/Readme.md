# Lab 20 – Independent Service Desk Simulation

## 1. Objective

Manage a realistic IT incident independently using ServiceNow, from incident registration and investigation to escalation, resolution and closure.

## 2. Environment

- Platform: ServiceNow Personal Developer Instance
- Date: 17 December 2026
- Status: Completed
- Incident: INC0010007

## 3. Business Scenario

Five Finance users were unable to save ERP transactions.

The financial reporting deadline was 12:00 PM, creating a significant business impact and requiring urgent investigation.

## 4. Incident Registration

The incident was registered with the following details:

- Caller: John Carter
- Channel: Phone
- Category: Internal Applications
- Impact: 1 - High
- Urgency: 1 - High
- Priority: 1 - Critical
- Assignment group: Application Support
- Assigned to: Sarah Morgan

John Carter was used as an existing test user because the original scenario caller was unavailable in the ServiceNow instance.

<img width="1158" height="851" alt="image" src="https://github.com/user-attachments/assets/d8e0bac3-1ec8-4e6f-a721-6a084d3f389b" />

## 5. Initial Investigation

The following areas were investigated:

- Number of affected users
- Department-specific impact
- Device-related issues
- ERP authentication
- User roles and permissions
- Recent application updates

Simulated investigation results:

- Finance department: 8 users
- Affected users: 5
- Unaffected users: 3
- Purchasing users were unaffected.
- Testing another laptop produced the same error.
- All affected users could log in and view transactions.

The affected users had the Finance User role, while the unaffected users had the Finance Supervisor role.

## 6. Root Cause Identification

The Finance Manager confirmed that the affected users required permission to save transactions.

An ERP update had been implemented on Sunday evening.

The simulated investigation identified that the Finance User role had lost the Save Transactions permission following the update.

The issue was related to authorisation rather than authentication.

## 7. Escalation

Application Support was identified as the appropriate technical team.

Permission restoration required appropriate administrative authority and compliance with company procedures.

Investigation findings and escalation details were prepared for the incident work notes.

<img width="1127" height="960" alt="image" src="https://github.com/user-attachments/assets/e62a5d3e-6ee4-40d5-b317-2e7e98e75aea" />

## 8. Resolution and User Verification

Application Support confirmed that the Save Transactions permission had been restored.

All five affected users confirmed that they could successfully save transactions.

Resolution code:

Resolved - Permanent Fix Applied

Resolution notes:

The Save Transactions permission has been restored to the Finance User role by the Application Support team. All five affected Finance users confirmed that they can successfully save transactions.

## 9. SLA Verification and Incident Closure

The incident was initially moved to Resolved.

The resolution SLA entered the Paused stage.

Following incident closure, the SLA stage changed to Completed.

Final ServiceNow results:

- Incident state: Closed
- Resolution SLA target: 1 hour
- SLA stage: Completed
- Business elapsed time: 16 minutes
- Business time remaining: 43 minutes
- Business elapsed percentage: 27.81%
- SLA breached: No

<img width="1191" height="776" alt="image" src="https://github.com/user-attachments/assets/e935a9d9-3aa9-4677-b632-0686728caaa6" />

## 10. Skills Developed

- Incident registration and classification
- Impact and urgency assessment
- Incident prioritisation
- User communication
- Application troubleshooting
- Authentication and authorisation differentiation
- Role and permission investigation
- Functional escalation
- Resolution documentation
- User confirmation
- SLA monitoring
- Incident closure

## 11. Conclusion

This laboratory demonstrated the complete incident management lifecycle using ServiceNow.

A simulated ERP authorisation issue was investigated, escalated and resolved.

The incident was successfully closed within the configured resolution SLA target.

The exercise combined practical ServiceNow activities with simulated technical investigation and support team responses.

Lab Status: Completed.






