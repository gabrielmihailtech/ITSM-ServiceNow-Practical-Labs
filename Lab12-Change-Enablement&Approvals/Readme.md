Lab 12 – Change Enablement & Approvals
1. Objective
Develop practical Change Enablement skills in ServiceNow, including change classification, implementation planning, risk assessment, approval management, scheduling, implementation tracking, testing and closure.

Environment: ServiceNow Personal Developer Instance
Release: Brazil
Date: 14 December 2026
Framework: ITIL / ITSM
Status: Completed
2. Change Enablement Concepts
Concept	Description
Standard Change	A low-risk, repeatable and pre-approved change.
Normal Change	A change requiring assessment, planning and authorisation.
Emergency Change	An urgent change requiring an accelerated assessment and authorisation process.
CAB	Change Advisory Board.
Backout Plan	A plan to restore the previous working configuration if implementation fails.
Maintenance Window	An approved period during which a change can be implemented.

3. Change Classification Exercise
Three simulated scenarios were evaluated.
Scenario	Change Type
Routine pre-approved monthly software update	Standard
Planned ERP application fix	Normal
Critical security vulnerability requiring immediate patching	Emergency

All three scenarios were classified correctly.

The exercise also demonstrated the importance of backout planning and obtaining the required approval before implementing a Normal Change.
4. Business Scenario
The ERP application repeatedly experienced purchase order saving failures due to incorrect database connection management.

The underlying cause was previously identified during Lab 11 – Problem Management.

A Normal Change was required to demonstrate how the permanent solution could be implemented through a controlled and authorised process.
Related Records
Record Type	Reference
Incident	INC0010001
Problem	PRB0040001
Change Request	CHG0030001

The Problem Record was referenced in the Change Request description. A formal system relationship was not verified.
5. Change Request Creation
The Change Request table was accessed directly using:

change_request.list

A Normal Change model was selected.
Field	Value
Change Number	CHG0030001
Model	Normal
Type	Normal
Short Description	ERP database connection management fix
Assignment Group	Application Support
Priority	4 – Low
Risk	Moderate
Impact	3 – Low
Initial State	New

Description
Deploy a permanent fix to prevent recurring database connection failures identified in PRB0040001.

6. Change Planning
Five planning fields were completed before submitting the Change Request for approval.
Justification
Prevent recurring ERP purchase order saving failures and reduce business disruption.
Implementation Plan
Back up the current application configuration, deploy the tested ERP fix during the approved maintenance window, and verify service functionality.
Risk and Impact Analysis
Temporary ERP unavailability during deployment. A failed implementation could affect purchasing operations.
Backout Plan
Restore the previous application version and configuration if the deployment fails. Verify that normal ERP functionality is restored.
Test Plan
Create and save multiple purchase orders, verify that database connections are released correctly, and monitor the ERP system for seven days.
Evidence – Normal Change Planning
<img width="1269" height="897" alt="image" src="https://github.com/user-attachments/assets/20caef3b-0755-43cd-a558-7cf7f07c0305" />
7. Change Scheduling
A simulated maintenance window was configured to minimise business disruption.
Field	Value
Planned Start	19 December 2026 – 18:00
Planned End	19 December 2026 – 20:00
Planned Duration	2 hours
Conflict Status	Not Run

The maintenance window was selected for Saturday evening to reduce the potential impact on normal business operations.

Conflict detection was not performed during this laboratory.
8. Change Assessment and Approval
The Request Approval action was selected, moving the Change Request from New to Assess.

ServiceNow automatically generated approval requests for the members of the Application Support group.
First Approval Level – Application Support
Approver	Final Status
John Carter	Approved
Sarah Morgan	No Longer Required

Following John Carter's simulated approval, ServiceNow automatically moved the Change Request to Authorize.
Second Approval Level – CAB
Six additional approval requests were automatically generated for the CAB Approval group.
Approver	Final Status
Howard Johnson	Approved
cab approver	No Longer Required
Luke Wilson	No Longer Required
Bernard Laboy	No Longer Required
Ron Kettering	No Longer Required
Christen Mitchell	No Longer Required

Following Howard Johnson's simulated approval, the Change Request automatically progressed to Scheduled.

The exercise demonstrated that the configured approval process required one approval from each group rather than approval from every individual group member.

All approvals were simulated using the administrator account within the training environment.
Evidence – Normal Change Approval
<img width="1212" height="976" alt="image" src="https://github.com/user-attachments/assets/23d3ffb7-c7e7-4468-b332-62873a330d71" />
9. Change Implementation
The Implement action was selected.

ServiceNow automatically generated two Change Tasks.
Task Number	Description	Type
CTASK0010002	Implement	Implementation
CTASK0010001	Post implementation testing	Testing

The implementation task was processed before the testing task.
Implementation Task
The following simulated implementation result was documented:
ERP application fix successfully deployed. Database connection management has been corrected.

During task closure, ServiceNow required two mandatory fields:
- Close Code
- Close Notes
The required closure information was completed, and the task was successfully closed.
Post-Implementation Testing Task
The following simulated testing result was documented:
Simulated testing confirmed that purchase orders can be saved and database connections are released correctly.

The testing task was subsequently closed.

Both technical activities were simulated. No actual ERP application, database or production infrastructure was modified.
10. Post-Implementation Review
Following completion of the implementation and testing tasks, the Change Request reached the Review stage.
Task	Final State
Implementation	Closed
Post-Implementation Testing	Closed

The simulated review confirmed that the proposed solution had been implemented successfully and that no rollback was required.

ServiceNow recorded the actual implementation date as 14 December 2026, although the planned maintenance window was 19 December 2026.

This discrepancy was accepted solely for the laboratory simulation. In a production environment, implementation must respect the authorised maintenance window or receive appropriate additional authorisation.
11. Change Closure
The Closure Information section was completed.
Field	Final Value
Change Number	CHG0030001
State	Closed
Close Code	Successful
Risk	Moderate
Assignment Group	Application Support
Implementation Task	Closed
Testing Task	Closed

Close Notes
Simulated ERP fix implemented and tested successfully. Purchase order saving functionality restored. No rollback required.

Evidence – Normal Change Closure
<img width="1216" height="882" alt="image" src="https://github.com/user-attachments/assets/68cacdd0-1ba3-4a43-9d2f-45fd3a29d4ac" />
12. Normal Change Lifecycle
Stage	Purpose
New	Register and document the proposed change.
Assess	Evaluate the change and its potential impact.
Authorize	Obtain the required authorisation.
Scheduled	Confirm the approved implementation window.
Implement	Perform the approved modification.
Review	Evaluate implementation and testing results.
Closed	Complete the Change Request.

All seven lifecycle stages were successfully completed in ServiceNow.
13. Skills Developed
- Change classification
- Change Request creation
- Change planning
- Risk and impact assessment
- Implementation planning
- Backout planning
- Test planning
- Maintenance window scheduling
- Approval workflow management
- CAB approval process
- Change Task management
- Post-implementation review
- Change closure
14. Lessons Learned
- Normal Changes require appropriate assessment and authorisation.
- Emergency Changes follow an accelerated approval process rather than automatically bypassing authorisation.
- Risk, impact and priority represent different aspects of change assessment.
- An approved change is not necessarily a successfully implemented change.
- A backout plan must be prepared before implementation.
- Implementation and testing should be managed as separate activities.
- ServiceNow can automatically generate approval records and implementation tasks.
- Approval requirements depend on the configured workflow.
- Mandatory closure fields ensure that implementation outcomes are documented.
- Production changes must respect approved maintenance windows.
15. Conclusion
This laboratory demonstrated the complete Normal Change lifecycle within a real ServiceNow Personal Developer Instance.

A Change Request was created to address the recurring ERP database connection issue investigated during Lab 11.

The change was planned, assessed, authorised, scheduled, implemented, tested, reviewed and successfully closed.

The exercise demonstrated how Change Enablement supports controlled modifications while reducing business disruption and operational risk.

The technical implementation and testing were simulated. Change Request management, approval processing, task management and lifecycle transitions were performed practically in ServiceNow.

Conflict detection and actual production validation were outside the scope of this exercise.

Lab Status: Completed







