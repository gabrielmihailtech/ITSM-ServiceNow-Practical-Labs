# Lab 17 – ITIL Guiding Principles in Practice

## 1. Objective

Apply ITIL guiding principles to incident management using existing ServiceNow functionality.

## 2. Environment

- Platform: ServiceNow Personal Developer Instance
- Date: 17 December 2026
- Status: Completed

## 3. Start Where You Are

Existing incident records were reviewed using the following filter conditions:

- Active = true
- Assignment group is empty

This identified active incidents without an assigned support group.

<img width="1904" height="596" alt="image" src="https://github.com/user-attachments/assets/a7232f75-1942-42d4-948c-124dc5c28432" />

## 4. Focus on Value

An additional filter condition was applied:

- Priority = 1 - Critical

Five critical incidents without an assignment group were identified.

<img width="1913" height="284" alt="image" src="https://github.com/user-attachments/assets/03caf5ae-6398-411f-9b95-be0ab9e78959" />

## 5. Keep It Simple and Practical

A reusable filter named Critical Unassigned Incidents was prepared to simplify future incident reviews.

## 6. Collaborate and Promote Visibility

Incident INC0009005 - Email server is down was selected for initial investigation.

The incident was assigned to Service Desk, with instructions to investigate and escalate if required.

Work notes were used to communicate the purpose of the assignment.

## 7. Progress Iteratively with Feedback

The filtered incident list was reviewed after the update.

- Initial critical incidents without an assignment group: 5
- Remaining critical incidents without an assignment group: 4
- Reduction: 20%

<img width="1919" height="243" alt="image" src="https://github.com/user-attachments/assets/db63f4d1-f901-439c-9732-789482ba618a" />

## 8. Results

The exercise demonstrated how existing ServiceNow functionality can support incident prioritisation, team coordination and incremental process improvement.

Five ITIL guiding principles were applied through practical activities.

The remaining two principles were covered theoretically.

## 9. Conclusion

ITIL guiding principles provide practical guidance for improving IT service management.

This laboratory demonstrated how simple filtering, prioritisation, assignment and verification can improve incident management without introducing unnecessary complexity.

Lab Status: Completed.






