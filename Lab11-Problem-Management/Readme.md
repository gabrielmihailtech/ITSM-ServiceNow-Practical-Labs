
# **Lab 11 – Problem Management**

## **1. Objective**

Develop practical Problem Management skills in ServiceNow, including recurring incident identification, problem registration, assessment, root cause analysis, workaround documentation, resolution and closure.

**Environment:** ServiceNow Personal Developer Instance\
**Release:** Brazil\
**Date:** 12 December 2026\
**Framework:** ITIL / ITSM\
**Status:** Completed

## **2. Business Scenario**

Over three weeks, the Purchasing Department reported four incidents involving recurring ERP purchase order saving failures.

Restarting the database transaction service temporarily restored normal functionality. However, the issue continued to occur.

A Problem Record was required to investigate the underlying cause and identify a permanent solution.

The scenario was based on the ERP incident `INC0010001`, previously created during Lab 05. The additional recurring incidents were simulated.

## **3. Problem Management Concepts**

| Concept             | Description                                                 |
| ------------------- | ----------------------------------------------------------- |
| Incident Management | Restores normal service operation.                          |
| Problem Management  | Identifies and manages the causes of incidents.             |
| Root Cause Analysis | Identifies the underlying cause of a problem.               |
| Workaround          | Temporarily reduces or eliminates the impact of an issue.   |
| Known Error         | A problem that has been analysed but has not been resolved. |
| Permanent Fix       | Eliminates the underlying cause of the problem.             |

## **4. Problem Record Creation**

The Problem Management module was not available through the application navigator.

The Problem table was accessed directly using:

`problem.list`

A new Problem Record was created with the following information:

| Field                    | Value                                        |
| ------------------------ | -------------------------------------------- |
| Problem Number           | PRB0040001                                   |
| Model                    | General                                      |
| Problem Statement        | Recurring ERP purchase order saving failures |
| Impact                   | 3 – Low                                      |
| Urgency                  | 3 – Low                                      |
| Priority                 | 5 – Planning                                 |
| Initial Assignment Group | Application Support                          |
| Initial State            | New                                          |

### **Description**

> Four incidents reported over three weeks. Restarting the database transaction service temporarily restores functionality, but the issue continues to occur.

Low Impact and Low Urgency were selected for this exercise because the ERP service was currently operational. ServiceNow displayed Priority 5, which differed from the Low–Low priority observed in Incident Management.

In a production environment, the priority would also need to reflect the risk and business consequences of future occurrences.

### **Evidence – Problem Record Creation**

<img width="1300" height="955" alt="image" src="https://github.com/user-attachments/assets/5b9193a4-2731-460d-82de-4bef5ec9e9d5" />

## **5. Incident Reference**

An attempt was made to associate the previously closed ERP incident with the Problem Record.

However, the incident was not available through the Origin Task lookup, and the Problem field was not displayed in the incident's Related Records section.

The following Work Note was recorded instead:

> Related incident reference: INC0010001. Recurring ERP purchase order saving failures require further investigation.

The original incident remained closed.

A formal relationship between the Incident and Problem records was not established because of the limitations encountered in the available forms.

## **6. Problem Assessment and Assignment**

ServiceNow required an individual assignee before the Problem Record could progress to the Assess stage.

The intended Application Support user, Sarah Morgan, was not available for selection.

The assignment group was temporarily removed, allowing an existing Problem Management user to be selected.

| Field            | Final Value           |
| ---------------- | --------------------- |
| Assigned to      | Problem Coordinator A |
| Assignment Group | Empty                 |
| State            | Assess                |

A session token error was also encountered during the initial assessment attempt.

The Problem Record was reopened, the assignment was selected again, and the changes were successfully saved.

No security settings were disabled, and no additional user roles were granted.

The exact cause of the assignment restriction was not confirmed.

## **7. Root Cause Analysis**

The Problem Record was moved from Assess to Root Cause Analysis using the Confirm action.

### **Simulated Investigation Findings**

The ERP application failed to release unused database connections. Over time, the available connections became exhausted, preventing users from saving purchase orders.

| Analysis      | Finding                                                           |
| ------------- | ----------------------------------------------------------------- |
| Symptom       | All available database connections become occupied.               |
| Root Cause    | The ERP application fails to release unused database connections. |
| Workaround    | Restart the database transaction service.                         |
| Permanent Fix | Correct the application's database connection management.         |

### **Workaround**

> Restart the database transaction service to temporarily restore ERP functionality.

### **Cause Notes**

> The ERP application fails to release unused database connections, eventually exhausting all available connections.

The findings were documented in the Analysis Information section.

### **Evidence – Root Cause Analysis**

<img width="1228" height="961" alt="image" src="https://github.com/user-attachments/assets/dbd7d0e8-b5f1-450c-890e-c857b0f1f9de" />

## **8. Permanent Fix**

The Fix action was selected to move the Problem Record to Fix in Progress.

ServiceNow required the completion of the Cause Notes and Fix Notes fields.

### **Fix Notes**

> Update the ERP application to correctly release unused database connections. Test the fix before deploying it to production.

The permanent solution focused on eliminating the underlying cause rather than repeatedly restarting the affected service.

### **Simulated Implementation and Validation**

The following activities were simulated:

- Correction of the ERP application's database connection management.
- Testing the permanent fix.
- Successful deployment.
- Seven days of post-implementation monitoring.
- Confirmation that no further purchase order saving failures were reported.

No actual ERP application or database was modified during this laboratory.

## **9. Problem Resolution and Closure**

Following the simulated implementation and validation, the Problem Record was moved to Resolved using the Resolve action.

The Complete action was subsequently selected to close the Problem Record.

| Field           | Final Value           |
| --------------- | --------------------- |
| Problem Number  | PRB0040001            |
| State           | Closed                |
| Resolution Code | Fix Applied           |
| Assigned to     | Problem Coordinator A |
| Resolved by     | System Administrator  |
| Priority        | 5 – Planning          |

All six stages of the Problem Management lifecycle were completed in ServiceNow.

### **Evidence – Problem Closure**

<img width="1265" height="965" alt="image" src="https://github.com/user-attachments/assets/e0148fc8-fc17-4828-92df-ed9654d6c741" />

## **10. Problem Management Lifecycle**

| Stage               | Activity                                                |
| ------------------- | ------------------------------------------------------- |
| New                 | Register the recurring problem.                         |
| Assess              | Evaluate and assign the problem.                        |
| Root Cause Analysis | Investigate the underlying cause.                       |
| Fix in Progress     | Document and implement the proposed permanent solution. |
| Resolved            | Confirm that the solution has been applied.             |
| Closed              | Complete the record following validation.               |

## **11. Skills Developed**

- Problem Management
- Recurring incident identification
- Problem Record creation
- Problem assessment and prioritisation
- Problem ownership and assignment
- Root Cause Analysis
- Symptom and root cause differentiation
- Workaround documentation
- Permanent fix identification
- Post-implementation monitoring
- Problem resolution and closure
- Basic ServiceNow troubleshooting

## **12. Lessons Learned**

- Resolving an incident does not necessarily eliminate its underlying cause.
- Multiple recurring incidents may originate from the same problem.
- A Problem Record can be created after a single significant incident or following repeated incidents.
- Previously resolved incidents do not need to be reopened simply to investigate a recurring problem.
- A workaround restores functionality temporarily, while a permanent fix addresses the underlying cause.
- Problem prioritisation should consider current business impact and future recurrence risk.
- Monitoring after implementation is necessary to validate the effectiveness of a permanent fix.
- ServiceNow assignment restrictions and mandatory fields can affect progression through the Problem Management lifecycle.

## **13. Conclusion**

This laboratory demonstrated the complete Problem Management lifecycle within a real ServiceNow Personal Developer Instance.

A Problem Record was created to investigate recurring ERP purchase order saving failures. The underlying cause, temporary workaround and proposed permanent fix were documented.

Despite encountering assignment restrictions and a session token error, the Problem Record successfully progressed through all six lifecycle stages and reached the Closed state.

The exercise reinforced the distinction between restoring a service through Incident Management and eliminating the underlying cause through Problem Management.

The technical investigation, fix implementation and monitoring were simulated. Problem Record creation, documentation, state transitions and closure were performed practically in ServiceNow.

**Lab Status:** Completed\







