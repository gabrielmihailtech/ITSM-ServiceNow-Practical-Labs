Lab 15 – Reporting & Dashboards
1. Objective
Develop practical reporting and dashboard management skills in ServiceNow, including report creation, data aggregation, filtering, incident analysis and dashboard configuration.

Environment: ServiceNow Personal Developer Instance
Release: Brazil
Date: 16 December 2026
Framework: ITIL / ITSM
Status: Completed
2. Fundamental Concepts
Concept	Definition
Report	An organised presentation of data used to analyse specific information.
Dashboard	A centralised view containing multiple reports, visualizations and performance indicators.
KPI	Key Performance Indicator used to evaluate performance against an objective.
Metric	A measurable value used to monitor an activity or process.
Backlog	Outstanding work that has not yet been completed.
SLA Compliance	The percentage of applicable SLA targets successfully met.
MTTR	Mean Time to Resolve incidents.
Data Source	The origin of the information used for analysis.
Aggregation	A method used to calculate or summarise data.
Data Quality	The accuracy, completeness and consistency of recorded data.
3. Business Scenario
The Service Desk Manager requires a centralised overview of incident distribution, ticket status and outstanding workload.

The objective is to identify the most frequent incident categories, monitor incident progress and identify critical incidents requiring attention.

Two reports and a dashboard were created using existing incident records within ServiceNow.
4. Report Creation – Incidents by Category
The reporting interface was accessed through:

All → Platform Analytics Administration → Core UI artifacts → Reports

The first report was configured using the following settings:
Field	Value
Report Name	Incidents by Category
Source Type	Table
Source Table	Incident [incident]
Chart Type	Bar
Group By	Category
Aggregation	Count
Display Data Table	Enabled
Filter	All incidents
The report was executed using the existing Incident table containing 68 records.
Report Results
Category	Incident Count	Percentage
Inquiry	31	45.59%
Software	12	17.65%
Hardware	10	14.71%
Network	5	7.35%
Empty	4	5.88%
Collaboration Tools	3	4.41%
Database	2	2.94%
Internal Applications	1	1.47%
Total	68	100%
Findings
Inquiry was the largest incident category, representing 45.59% of all incidents.

Four incidents did not have an assigned category, indicating a data completeness issue.

Accurate incident categorisation is important for reliable reporting and resource allocation.
Evidence – Incidents by Category

<img width="1915" height="955" alt="image" src="https://github.com/user-attachments/assets/f0cf5f7c-99b2-4fe7-9023-773ed853a0a8" />

5. Independent Report Creation – Incident Distribution
The second report was configured independently, applying the knowledge acquired during the first reporting exercise.
Field	Value
Report Name	Incident Distribution
Source Table	Incident [incident]
Chart Type	Donut
Group By	State
Aggregation	Count
Display Data Table	Enabled
Filter	All incidents
Report Results
Incident State	Count	Percentage
Closed	28	41.18%
In Progress	20	29.41%
New	13	19.12%
On Hold	6	8.82%
Resolved	1	1.47%
Total	68	100%
Findings
- 28 incidents were closed.
- 20 incidents were in progress.
- 13 incidents were awaiting initial processing.
- 6 incidents were on hold.
- 1 incident was resolved.
- 39 incidents remained unresolved.
The report provided an overview of incident progress and outstanding workload.
Evidence – Incidents by State

<img width="1918" height="955" alt="image" src="https://github.com/user-attachments/assets/c1b082a0-30bc-4f61-80a9-9b6e9ce4cbd6" />

6. Report Filtering
A temporary filter was applied to the Incident Distribution report to identify critical incidents.
Filter Configuration
Field	Value
Filter Field	Priority
Operator	is
Value	1 – Critical
Group By	State
Aggregation	Count
Filtered Results
Incident State	Critical Incidents
In Progress	11
Closed	11
On Hold	4
New	2
Total	28
The filtered report identified 28 critical incidents, of which 17 remained unresolved.

The exercise demonstrated how filtering can help Service Desk Managers identify high-priority outstanding work.

The temporary filter was subsequently cleared to restore the original report configuration.
7. Filter Operators
The exercise introduced the following filtering operators:
Operator	Description
is	Matches a specific field value.
AND	Requires both conditions to be satisfied.
OR	Requires at least one condition to be satisfied.
Example
Priority is 1 – Critical AND State is In Progress

This condition displays only critical incidents that are currently in progress.

The exercise also reinforced the difference between Priority and State.
8. Dashboard Creation
The initial Core UI Dashboards administration page did not provide an available dashboard creation option.

The Platform Analytics dashboard interface was therefore accessed.

A new dashboard was created using the following configuration:
Field	Value
Dashboard Name	IT Service Desk Overview
Editor	In-line editor
Platform	Platform Analytics
Description
Dashboard for monitoring incident categories, incident states and Service Desk workload.

The In-line editor was selected because it supports visual dashboard configuration without requiring programming.
9. Dashboard Visualization Configuration
The previously created Core UI reports were not found in the Platform Analytics Saved Visualization library.

To continue the exercise, two new visualizations were configured directly within the dashboard.
Visualization 01 – Incidents by Category
Setting	Value
Visualization Type	Vertical bar
Data Source	Incident
Metric	Count
Group By	Category
Visualization 02 – Incident Distribution
Setting	Value
Visualization Type	Donut
Data Source	Incident
Metric	Count
Group By	State
Both visualizations successfully displayed the incident data and were positioned within the same dashboard.

The displayed distributions were consistent with the previously created reports.
Evidence – IT Service Desk Dashboard

<img width="1909" height="948" alt="image" src="https://github.com/user-attachments/assets/e4ffcba8-3c2d-46ca-b718-939c8b210da0" />

10. Core UI Reporting vs. Platform Analytics
During the laboratory, two ServiceNow reporting interfaces were explored.
Core UI Reporting	Platform Analytics
Traditional reporting interface	Newer analytics interface
Report configuration	Data visualization configuration
Aggregation	Metric
Report-based analysis	Dashboard-based analysis
Traditional report management	Visualization library
The exercise demonstrated that similar reporting objectives can be achieved through different interfaces.

Direct reuse of the Core UI reports within the Platform Analytics visualization library was not achieved.
11. Service Desk Performance Analysis
The collected incident data provided the following operational measurements:
Metric	Result
Total Incidents	68
Closed Incidents	28
Resolved Incidents	1
Unresolved Incidents	39
Critical Incidents	28
Unresolved Critical Incidents	17
Incidents Without Category	4
These measurements can support workload management, incident prioritisation and data quality improvement.

SLA Compliance and MTTR were discussed as fundamental concepts but were not calculated using the laboratory data.
12. Skills Developed
- ServiceNow reporting navigation
- Report creation and configuration
- Data source selection
- Bar chart creation
- Donut chart creation
- Data aggregation
- Record grouping
- Report filtering
- AND and OR condition interpretation
- Incident workload analysis
- Data quality identification
- Platform Analytics navigation
- Dashboard creation
- Data visualization configuration
- Independent report creation
13. Lessons Learned
- Reports provide focused information about specific business or operational questions.
- Dashboards combine multiple visualizations into a centralised overview.
- Group By determines how records are categorised.
- Count calculates the number of records within each group.
- Filters allow users to focus on specific records without modifying the underlying incident data.
- Incident State and Priority represent different attributes.
- Missing incident categories can reduce reporting accuracy.
- ServiceNow provides different interfaces for reporting and analytics.
- Independent platform navigation requires repeated practical experience.
- Accurate reporting can support operational decision-making and workload prioritisation.
14. Conclusion
This laboratory demonstrated practical reporting and dashboard configuration within a real ServiceNow Personal Developer Instance.

Two reports were created to analyse incident categories and incident states. Filtering was applied to identify critical incidents and outstanding critical workload.

A dashboard was subsequently created using Platform Analytics, containing two independently configured data visualizations.

The exercise also highlighted differences between traditional Core UI Reporting and the newer Platform Analytics interface.

Both dashboard visualizations were successfully configured and displayed. Final dashboard persistence after exiting editing mode was not independently verified.

The laboratory used existing training data rather than production business records.

Lab Status: Completed





