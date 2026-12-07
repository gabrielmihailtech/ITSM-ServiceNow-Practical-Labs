Lab 04 – ServiceNow Navigation
1. Objective
Develop practical navigation skills within ServiceNow, including incident filtering, record inspection and activity history review.

Environment: ServiceNow Personal Developer Instance
Release: Brazil
Date: 7 December 2026
Framework: ITIL / ITSM
Status: Completed
2. Incident List Navigation
The ServiceNow environment was accessed through the Developer Portal.

The Incident Management module was accessed using the following navigation path:

All → Service Desk → Incidents

The incident list contained 40 active demonstration records with different priorities, categories, assignment groups and states.
3. Incident Search and Filtering
The filtering functionality was used to identify critical incidents currently under investigation.

The following conditions were applied:
Field	Operator	Value
Priority	is	1 – Critical
State	is	In Progress
Logical Operator	AND	

The filter returned 11 matching incident records.

This functionality allows Service Desk analysts to identify and monitor critical incidents without manually reviewing every record.
Evidence – Filtering Critical Incidents
<img width="1896" height="528" alt="image" src="https://github.com/user-attachments/assets/71b00c2f-ed12-4b47-8852-6792219341c7" />
4. Existing Incident Review
An existing SAP Financial Accounting incident was selected for inspection.
Incident Details
Field	Value
Incident Number	INC0000052
Caller	Bud Richman
Channel	Phone
Category	Software
Configuration Item	SAP Financial Accounting
Impact	1 – High
Urgency	1 – High
Priority	1 – Critical
State	In Progress
Assignment Group	Software
Assigned to	Fred Luddy

Incident Description
The main menu does not load when the user opens the SAP Financial Accounting application.

The incident was reviewed without modifying any existing information.
Evidence – Existing Incident Record
<img width="1271" height="659" alt="image" src="https://github.com/user-attachments/assets/1ac5dca2-eeaa-4493-b6ac-e1a8e29cea4b" />
5. Activity History Review
The Activities section was reviewed to understand how ServiceNow maintains an incident history.

The following record types were identified:
- Work Notes
- User Comments
- Field Changes
- Assignment History
- Activity Timestamps
The activity history provides traceability of incident updates, communication and actions performed by support personnel.
Evidence – Incident Activity History
<img width="1214" height="661" alt="image" src="https://github.com/user-attachments/assets/3654b05f-a92d-43f1-ba9a-573856e7e819" />
6. Task SLA Section
The Task SLAs section was inspected to identify where Service Level Agreement information is displayed.

Available fields included:
- SLA Definition
- SLA Type
- Target
- Stage
- Business Time Left
- Business Elapsed Time
- Business Elapsed Percentage
- Start Time
- Stop Time
No SLA records were associated with the selected demonstration incident at the time of inspection.
Evidence – Task SLA Section
<img width="1726" height="707" alt="image" src="https://github.com/user-attachments/assets/2e55a178-9137-4acc-9594-2fd67a9ca485" />
7. Skills Developed
- ServiceNow interface navigation
- Incident list filtering
- Multiple filter conditions using AND
- Existing incident record inspection
- Incident field identification
- Activity history review
- Task SLA navigation
8. Conclusion
This laboratory demonstrated how ServiceNow can be used to navigate, filter and review existing incident records.

Critical incidents were successfully identified using multiple filtering conditions. An existing SAP incident was inspected to understand its classification, assignment, activity history and SLA-related sections.

All activities were performed in a real ServiceNow Personal Developer Instance without modifying existing demonstration incidents.









