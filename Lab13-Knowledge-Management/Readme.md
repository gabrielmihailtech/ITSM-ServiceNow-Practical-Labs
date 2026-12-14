Lab 13 – Knowledge Management
1. Objective
Develop practical Knowledge Management skills in ServiceNow by creating, documenting, submitting, approving and publishing a technical Knowledge Article.

Environment: ServiceNow Personal Developer Instance
Release: Brazil
Date: 14 December 2026
Framework: ITIL / ITSM
Status: Completed
2. Knowledge Management Concepts
Concept	Description
Knowledge Management	The creation, maintenance and sharing of organisational knowledge.
Knowledge Base	A collection of knowledge articles.
Knowledge Article	Documented information describing an issue, solution or procedure.
Draft	An article that is being prepared.
In Review	An article awaiting review or approval.
Published	An article made available according to its configured access permissions.
Retired	An article withdrawn from active use.

Knowledge Management helps support teams reuse existing solutions, reduce repeated investigations and improve incident resolution efficiency.
3. Business Scenario
The recurring ERP purchase order saving issue had previously been investigated through Incident Management, Problem Management and Change Enablement exercises.

The Application Support team required documentation describing the symptoms, underlying cause, temporary workaround and permanent solution.

A Knowledge Article was created to make this information available for future reference.
Related Records
Record Type	Reference	Laboratory
Incident	INC0010001	Lab 05
Problem	PRB0040001	Lab 11
Change Request	CHG0030001	Lab 12

These references were included in the article content.
4. Knowledge Article Creation
The Knowledge table was accessed directly using:

kb_knowledge.list

The New action opened the Knowledge Center article creation interface.

Four Knowledge Bases were available:
Knowledge Base	Purpose
KCS Knowledge Base	Knowledge-centred support documentation.
Known Error	Documentation of known problems and workarounds.
IT	Technical IT documentation and solutions.
Knowledge	General knowledge documentation.

The IT Knowledge Base was selected because the article described an ERP technical issue and its solution.
Article Configuration
Field	Value
Article Number	KB0010003
Short Description	ERP – Unable to save purchase orders
Knowledge Base	IT
Article Type	HTML
Initial Workflow	Draft
Initial Saved Version	0.01
Valid To	1 January 2100

5. Knowledge Article Content
A Text component was added to the Knowledge Article editor.

The article was structured into six sections.
ERP – Unable to save purchase orders
1. Symptoms

Users can create purchase orders in the ERP system but are unable to save them. The issue may affect multiple users and interrupt purchasing operations.

2. Root Cause

The ERP application fails to release unused database connections, eventually exhausting all available connections.

3. Workaround

Contact Application Support to investigate the issue. An authorised technical specialist can restart the database transaction service to temporarily restore functionality.

4. Permanent Solution

Update the ERP application to correctly release unused database connections. Implement the fix through an approved Change Request.

5. Verification
- Create and save multiple purchase orders.
- Verify that database connections are released correctly.
- Monitor the ERP system for recurring failures.
6. Related Records

Incident: INC0010001

Problem: PRB0040001

Change Request: CHG0030001

Note: This article is based on a simulated technical investigation performed within a ServiceNow Personal Developer Instance.
6. Article Editing and Validation
During the initial saving attempt, the article record was created, but the article body remained empty.

The editor displayed a word count of zero.

The Text component was added again, and the article content was successfully inserted.

The default placeholder text was removed, resulting in a final displayed word count of 143 words.

ServiceNow displayed an Article Optimization recommendation suggesting that the article should contain more than 300 words.

This recommendation was not a mandatory publication requirement and was not addressed during the laboratory.

The article was saved successfully.
7. Article Submission for Approval
The Publish action was selected to initiate the publication workflow.

ServiceNow automatically moved the article into the review stage and generated an approval request.
Field	Value
Article Number	KB0010003
Version	0.02
Workflow	In Review
Approvals Generated	1
Word Count	143

ServiceNow displayed the following confirmation:
This knowledge item is in review.

The article was awaiting approval and was not yet published.
Evidence – Knowledge Article Creation

<img width="1904" height="572" alt="image" src="https://github.com/user-attachments/assets/5c7bcf20-2cef-4e1b-be1d-1ac021c2995f" />

8. Knowledge Article Approval
The Approvals tab was opened to identify the assigned approver.
Field	Value
Approver	Bernard Laboy
Initial Approval State	Requested
Final Approval State	Approved

The approval was simulated using the administrator account within the training environment.

Following approval, ServiceNow automatically updated the article workflow and version.
9. Knowledge Article Publication
The article approval record was reviewed to verify the final publication status.
Field	Final Value
Article Number	KB0010003
Version	1.0
Knowledge Base	IT
Article Type	HTML
Approver	Bernard Laboy
Approval State	Approved
Workflow	Published
Publication Date	14 December 2026

The Published workflow state and version 1.0 confirmed successful publication.

Article discoverability through search and access from a standard end-user account were not independently tested.
Evidence – Knowledge Article Published

<img width="1896" height="966" alt="image" src="https://github.com/user-attachments/assets/a52d848a-9346-42e9-a698-67109aafcba0" />

10. Knowledge Article Lifecycle
Stage	Activity
Draft	Create and document the article.
In Review	Submit the article for review and approval.
Approved	Obtain the required publication approval.
Published	Make the article available according to configured permissions.
Retired	Withdraw outdated or unnecessary documentation.

The creation, review, approval and publication stages were completed successfully.

Article retirement was not performed.
11. Integration with Other ITSM Processes
This laboratory demonstrated how Knowledge Management supports other ITSM practices.
ITSM Practice	Activity
Incident Management	Restore ERP functionality.
Problem Management	Identify the underlying database connection issue.
Change Enablement	Manage the controlled implementation of the permanent fix.
Knowledge Management	Document the findings and solutions for future reference.

The documented knowledge can support future incident investigations and reduce repeated troubleshooting activities.
12. Skills Developed
- Knowledge Base navigation
- Knowledge Article creation
- Technical documentation
- Knowledge Article editing
- Symptom and root cause documentation
- Workaround documentation
- Permanent solution documentation
- Article version management
- Knowledge approval workflows
- Article publication
- Publication status verification
- Integration of ITSM practices
13. Lessons Learned
- Knowledge Management reduces repeated investigations.
- Technical documentation should clearly distinguish symptoms, causes, workarounds and permanent solutions.
- Knowledge Articles can reference related Incident, Problem and Change records.
- Saving an article does not automatically publish it.
- Publication may require approval depending on the Knowledge Base configuration.
- Article version numbers help track documentation changes.
- A published article should contain accurate, relevant and validated information.
- Knowledge publication and end-user accessibility are separate verification activities.
- Article optimisation recommendations are not necessarily mandatory publication requirements.
14. Conclusion
This laboratory demonstrated practical Knowledge Management within a real ServiceNow Personal Developer Instance.

A technical Knowledge Article was created to document the recurring ERP purchase order saving issue investigated during previous laboratories.

The article included symptoms, root cause, temporary workaround, permanent solution, verification steps and related ITSM record references.

Following submission and simulated approval, the article successfully reached the Published state with version 1.0.

The exercise reinforced the importance of documenting and sharing technical knowledge to improve future support activities and reduce repeated investigations.

The ERP technical findings were simulated, while Knowledge Article creation, editing, approval processing and publication were performed practically in ServiceNow.

Lab Status: Completed



