Lab 10 – SLA Monitoring & Escalation
1. Objective
Develop practical Service Level Agreement monitoring skills and understand the responsibilities of a Service Desk Analyst when an incident is approaching an SLA breach.

Environment: ServiceNow Personal Developer Instance
Release: Brazil
Date: 11 December 2026
Framework: ITIL / ITSM
Status: Completed
2. SLA Fundamentals
A Service Level Agreement defines agreed service performance targets between a service provider and its customers.
Term	Description
Response SLA	The agreed time allowed to provide an initial response.
Resolution SLA	The agreed time allowed to resolve an incident according to configured conditions.
Business Time Elapsed	Business time consumed since the SLA started.
Business Time Left	Remaining business time before the SLA target is exceeded.
SLA Met	The agreed SLA target has been achieved.
SLA Breach	The agreed SLA target has been exceeded.

3. Existing Incident Review
The incident created during Lab 05 was accessed to review its SLA performance.

Navigation:

All → Service Desk → Incidents → INC0010001 → Task SLAs

The Active filter was removed to locate the closed incident.
Incident Details
Field	Value
Incident Number	INC0010001
Short Description	ERP – Unable to save purchase order
Priority	P1 – Critical
Assignment Group	Software
Assigned to	David Loo
State	Closed

The incident contained two automatically generated SLA records.
4. SLA Performance Verification
Recorded SLA Results
Metric	Response SLA	Resolution SLA
Target	15 minutes	60 minutes
Business Time Elapsed	2 minutes	5 minutes
Business Time Left	12 minutes	54 minutes
Business Elapsed Percentage	15.33%	9.17%
Stage	Completed	Completed
SLA Breach	No	No

The business time values are recorded as displayed by ServiceNow.

Both SLA targets were successfully achieved.

The exercise also demonstrated the difference between elapsed business time and remaining business time.
Evidence – SLA Performance Verification

<img width="1396" height="921" alt="image" src="https://github.com/user-attachments/assets/2ef5bb53-8844-4226-93fb-5a236ca39b5e" />

5. SLA Monitoring Scenario
A simulated P1 incident affecting the ERP system was evaluated to identify the appropriate actions when approaching an SLA deadline.
Incident Configuration
Field	Value
Incident	ERP System Unavailable
Priority	P1 – Critical
Assignment Group	Application Support
State	In Progress

SLA Status
Metric	Response SLA	Resolution SLA
Target	15 minutes	60 minutes
Elapsed Time	8 minutes	50 minutes
Remaining Time at Assessment	Not applicable – Completed	10 minutes
Stage	Completed	In Progress
SLA Breach	No	No

The Response SLA had been successfully met.

The Resolution SLA had not yet been breached. However, only ten minutes remained before the deadline.

The incident therefore required immediate follow-up and SLA breach risk monitoring.
6. Service Desk Responsibilities
Although the incident had already been assigned to Application Support, the Service Desk retained service management responsibilities.

The following actions were identified:
- Request a progress update from Application Support.
- Obtain an estimated resolution time.
- Monitor the remaining SLA time.
- Communicate the imminent SLA breach risk to management.
- Keep affected users informed.
- Maintain accurate incident documentation.
The Service Desk Analyst was not expected to perform technical repairs outside their responsibilities or permissions.
7. Functional and Hierarchical Escalation
Functional Escalation
Functional escalation occurs when an incident requires additional technical knowledge, permissions or specialist resources.

The initial transfer from Service Desk to Application Support represents functional escalation.

Additional functional escalation may be required if Application Support identifies that another specialist team is needed.

Example:

Service Desk → Application Support → Database Support

Each transfer can represent functional escalation when justified by technical requirements.
Hierarchical Escalation
Hierarchical escalation involves informing or involving management when additional authority, resources or coordination are required.

In the simulated scenario, the risk of an imminent SLA breach justified informing management according to organisational procedures.
Escalation Decisions
Action	Classification
Service Desk transfers the incident to Application Support	Functional Escalation
Management is informed of the SLA breach risk	Hierarchical Escalation
Service Desk requests an investigation update	Monitoring and Follow-up
Application Support involves Database Support if required	Further Functional Escalation

Further functional escalation is not automatically required simply because an SLA deadline is approaching.
8. Lessons Learned
- Response and Resolution SLAs measure different service objectives.
- Business elapsed time represents consumed time.
- Business time left represents the remaining available time.
- Meeting an SLA means achieving the agreed target.
- An approaching SLA deadline represents a breach risk, not an actual breach.
- Service Desk responsibilities continue after technical assignment.
- Functional escalation may occur multiple times during an incident lifecycle.
- Hierarchical escalation supports management awareness and resource coordination.
- Further escalation should be based on operational requirements rather than unnecessary ticket transfers.
9. Skills Developed
- ServiceNow Task SLA navigation
- SLA performance interpretation
- Response SLA monitoring
- Resolution SLA monitoring
- Business time interpretation
- SLA breach risk identification
- Functional escalation
- Hierarchical escalation
- Incident progress monitoring
- Service Desk coordination
10. Conclusion
This laboratory demonstrated SLA monitoring and escalation management through a combination of real ServiceNow records and simulated business scenarios.

The SLA records associated with a previously completed ERP incident were successfully inspected. Both Response and Resolution SLAs had been achieved within their configured targets.

An additional simulated scenario was evaluated to identify the responsibilities of a Service Desk Analyst when an incident approaches its resolution deadline.

The exercise reinforced the importance of communication, monitoring, appropriate escalation and coordination between technical support teams and management.

No existing incident records were modified during this laboratory.

Lab Status: Completed


