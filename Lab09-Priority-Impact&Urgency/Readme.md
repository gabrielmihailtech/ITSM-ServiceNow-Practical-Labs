Lab 09 – Priority, Impact & Urgency
1. Objective
Develop practical incident prioritisation skills by verifying automatic priority calculation in ServiceNow and evaluating realistic business scenarios.

Environment: ServiceNow Personal Developer Instance
Release: Brazil
Date: 11 December 2026
Framework: ITIL / ITSM
Status: Completed
2. Incident Prioritisation Concepts
Incident priority is determined by evaluating the business impact and urgency of an incident.
Concept	Description
Impact	The extent to which business operations are affected.
Urgency	How quickly the service needs to be restored.
Priority	The relative importance of an incident based on impact and urgency.

ServiceNow automatically calculates incident priority according to its configured priority matrix.
3. Automatic Priority Calculation
A new incident form was accessed through:

All → Service Desk → Incidents → New

Different combinations of Impact and Urgency were tested to verify automatic priority calculation.
Test Results
Test	Impact	Urgency	Calculated Priority
1	1 – High	1 – High	P1 – Critical
2	1 – High	2 – Medium	P2 – High
3	2 – Medium	1 – High	P2 – High
4	2 – Medium	2 – Medium	P3 – Moderate
5	3 – Low	3 – Low	P4 – Low

All five combinations were successfully tested.

No incident was submitted because the objective was to verify priority calculation rather than register a new incident.
4. Independent Incident Prioritisation
Four simulated business scenarios were evaluated to determine appropriate incident priorities.
Scenario 1 – ERP System Outage
The ERP system is unavailable across the entire company. Production and purchasing operations have stopped, and no workaround is available.
Parameter	Decision
Impact	High
Urgency	High
Priority	P1 – Critical

Justification: Critical business operations are interrupted across the organisation.
Scenario 2 – Printer Issue
One employee cannot print documents, but another printer is available in the same office.
Parameter	Decision
Impact	Low
Urgency	Low
Priority	P4 – Low

Justification: Only one employee is directly affected, and an alternative solution is available.
Scenario 3 – Payroll Application Outage
The payroll application is unavailable for the Finance Department. Employee salaries must be processed within one hour.
Parameter	Decision
Impact	High
Urgency	High
Priority	P1 – Critical

Justification: Although the technical issue directly affects the Finance Department, failure to process payroll on time could affect employees across the organisation.

This scenario demonstrates the importance of considering wider business consequences rather than only the number of directly affected users.
Scenario 4 – SharePoint Performance Issue
Ten employees are experiencing slow SharePoint performance. However, they can continue their daily activities, and no critical deadlines are affected.
Parameter	Decision
Impact	Medium
Urgency	Low
Priority	P3 – Moderate

Justification: Multiple employees are affected, but business activities remain operational and immediate service restoration is not critical.

The initial assessment used Low Impact and Medium Urgency. Following further evaluation, Medium Impact and Low Urgency were considered more representative of the business situation.
5. Lessons Learned
- Impact and urgency represent different aspects of incident assessment.
- ServiceNow calculates priority automatically using configured rules.
- Business consequences can extend beyond directly affected users.
- Available workarounds can reduce incident urgency.
- The number of affected users should not be the only factor in determining business impact.
- Different impact and urgency combinations may produce the same priority.
- Priority definitions depend on organisational policies and configuration.
6. Skills Developed
- Incident prioritisation
- Business impact assessment
- Urgency assessment
- Automatic priority calculation
- ServiceNow priority matrix verification
- Business process analysis
- Independent incident classification
7. Conclusion
This laboratory demonstrated how incident priorities are calculated within a real ServiceNow Personal Developer Instance.

Five combinations of Impact and Urgency were successfully tested. Four additional business scenarios were evaluated to develop independent incident prioritisation skills.

The exercise highlighted the importance of assessing operational disruption, business deadlines, available workarounds and wider organisational consequences.

Lab Status: Completed
