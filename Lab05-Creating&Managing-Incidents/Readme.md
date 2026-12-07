Lab 05 – Creating and Managing Incidents
1. Objective
Develop practical Incident Management skills by creating, classifying, prioritising, assigning, documenting, resolving and closing an incident directly in ServiceNow.

Environment: ServiceNow Personal Developer Instance
Release: Brazil
Date: 7 December 2026
Role: Service Desk Analyst – Simulated Role
Framework: ITIL / ITSM
Status: Completed
2. Business Scenario
An employee from the Purchasing Department reports an issue with the company's ERP system.

The employee can access the application and enter purchase order information but cannot save new purchase orders.

Two additional purchasing employees are experiencing the same issue.

Purchase orders must be sent to suppliers within two hours, and no alternative workaround is available.

The objective is to manage the complete incident lifecycle using ServiceNow.
3. Incident Registration
A new incident was created through:

All → Service Desk → Incidents → New
Incident Details
Field	Value
Incident Number	INC0010001
Caller	David Miller
Channel	Phone
Category	Internal Applications
Subcategory	ERP
Impact	1 – High
Urgency	1 – High
Priority	1 – Critical
Assignment Group	Software
Initial State	New

Short Description
ERP – Unable to save purchase order
Description
Three purchasing employees are unable to save purchase orders in the ERP system. Purchase orders must be sent to suppliers within two hours, and no workaround is available.
Automatic Priority Calculation
ServiceNow automatically calculated the incident priority based on the selected Impact and Urgency values.
Parameter	Value
Impact	High
Urgency	High
Calculated Priority	P1 – Critical

The incident was classified as P1 for the simulated business scenario, assuming critical operational consequences.

In a production environment, the priority would depend on the organisation's priority matrix and confirmed business impact.
Evidence – New Incident Registration
<img width="1913" height="959" alt="image" src="https://github.com/user-attachments/assets/28c18347-d732-4a28-827f-2b2d2682f8ec" />
4. Assignment Group Selection
The available Assignment Groups were reviewed using the lookup functionality.

The ServiceNow instance contained 46 available groups. A dedicated Application Support group was not available.

The Software group was selected as the most appropriate available support team for the ERP-related incident.
Assignment Details
Field	Value
Assignment Group	Software
Assigned to	David Loo
State	In Progress

The incident was transferred to the Software team for further investigation.
5. Investigation and Work Notes
An internal Work Note was added to document the assignment and business impact.
Work Note
Incident assigned to the Software team for further investigation. Three users are affected and no workaround is available.

The incident state was changed from New to In Progress.

ServiceNow recorded the assignment, state change and Work Note within the Activities section.
Evidence – Incident Assignment and Investigation
<img width="1907" height="952" alt="image" src="https://github.com/user-attachments/assets/c201788c-82de-4a0e-bd49-8ffa9dde6948" />
6. Incident Resolution
Simulated Technical Investigation
The Software team identified a database transaction service failure affecting the purchase order saving functionality.

The database transaction service was restarted, and all three affected users confirmed that purchase orders could be saved successfully.
Resolution Work Note
Software team restarted the database transaction service. All affected users confirmed normal ERP functionality.

The Resolve action was selected.

ServiceNow required the completion of two mandatory fields before the incident could be successfully resolved:
- Resolution Code
- Resolution Notes
Resolution Information
Field	Value
Identified Cause	Database transaction service failure
Resolution Action	Service restart
Resolution Code	Resolved – Permanent Fix Applied
User Confirmation	Received within the simulated scenario
State	Resolved

Resolution Notes
Database transaction service restarted successfully. All three affected users confirmed that purchase orders can now be saved.

The Permanent Fix Applied resolution code was selected for the exercise. In a real incident, a service restart alone would not necessarily demonstrate that the underlying cause had been permanently eliminated.
Evidence – Incident Resolution
<img width="1899" height="945" alt="image" src="https://github.com/user-attachments/assets/d7baad0e-2020-4eab-ab98-a79ef7df3c28" />
7. Incident Closure
Following the simulated confirmation of normal service functionality, the incident was closed using the Close action.

The incident record was reopened to verify its final state.
Closure Verification
- [x] Incident registered successfully.
- [x] Impact and urgency established.
- [x] Priority calculated automatically.
- [x] Assignment Group selected.
- [x] Specialist assigned.
- [x] Investigation documented.
- [x] Resolution information completed.
- [x] Simulated user confirmation recorded.
- [x] Incident closed successfully.
Incident Lifecycle
New → In Progress → Resolved → Closed
Evidence – Incident Closure
<img width="1906" height="949" alt="image" src="https://github.com/user-attachments/assets/34adf3d8-7d1f-419d-97f1-f7c06b50ad28" />
8. SLA Monitoring and Verification
ServiceNow automatically generated two SLA records associated with the P1 incident.
SLA Performance
Metric	Response SLA	Resolution SLA
Target	15 minutes	1 hour
Business Time Elapsed	2 minutes	5 minutes
Business Time Left	12 minutes	54 minutes
Business Elapsed Percentage	15.33%	9.17%
Final Stage	Completed	Completed
SLA Breach	No	No

The elapsed and remaining business times are presented as displayed by ServiceNow.
Incident Timeline
Platform Time	Activity
03:40:53	Incident created
03:43:01	Assignment Work Note recorded
03:43:11	Specialist assigned and state changed to In Progress
03:44:59	Technical resolution Work Note recorded
03:46:23	Incident marked as Resolved
03:47:44	Incident marked as Closed

The timestamps are presented as displayed in the ServiceNow activity history.

Both SLA records were completed within their configured targets.

The laboratory demonstrated that SLA targets depend on the organisation's ServiceNow configuration rather than a universal ITIL time limit.
Evidence – SLA Completion
<img width="1661" height="906" alt="image" src="https://github.com/user-attachments/assets/f1d44d99-0ce1-4579-936e-7bcd42b92010" />
9. Skills Developed
- ServiceNow incident creation
- Incident classification and categorisation
- Impact and urgency assessment
- Automatic priority calculation
- Assignment Group lookup and selection
- Specialist assignment
- Incident state management
- Internal Work Notes
- Incident activity history
- Resolution Code and Resolution Notes
- Incident closure
- Automatic SLA generation
- SLA performance verification
10. Lessons Learned
- ServiceNow calculates incident priority based on Impact and Urgency.
- Assignment Groups vary according to organisational configuration.
- Work Notes provide an internal record of investigation and support activities.
- Mandatory resolution fields must be completed before an incident can be resolved.
- Resolved and Closed represent different incident lifecycle stages.
- SLA records allow support teams to monitor service performance and compliance.
- SLA targets depend on organisational configuration.
11. Conclusion
This laboratory demonstrated the complete Incident Management lifecycle within a real ServiceNow Personal Developer Instance.

An ERP-related incident was successfully created, classified, prioritised, assigned, documented, resolved and closed.

Both automatically generated SLA records were completed within their configured targets.

The technical investigation and user confirmation were simulated, while all incident management activities were performed directly within the ServiceNow platform.

The laboratory provided practical experience in the operational responsibilities of a Service Desk Analyst.













