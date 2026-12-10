# **Lab 07 – Service Request Management**

## **1. Objective**

Develop practical Service Request Management skills in ServiceNow, including request creation, approval processing, automatic task generation, fulfilment and workflow troubleshooting.

**Environment:** ServiceNow Personal Developer Instance\
**Release:** Brazil\
**Date:** 10 December 2026\
**Framework:** ITIL / ITSM\
**Status:** Completed – Workflow recovery verification deferred to Lab 08

## **2. Existing Service Request Review**

The Service Request Management module was accessed through:

`All → Service Catalog → Open Records → Requests`

Two active demonstration requests were identified.

The existing request `REQ0000001` was opened to examine its structure.

| Field           | Value      |
| --------------- | ---------- |
| Request Number  | REQ0000001 |
| Approval        | Approved   |
| Request State   | Approved   |
| Total Price     | $600       |
| Requested Items | 5          |

The activity history indicated that the request had been automatically approved because its total price did not exceed $1,000.

### **Evidence – Existing Service Request**

<img width="1420" height="957" alt="image" src="https://github.com/user-attachments/assets/6903b7b2-6c6f-49de-8fee-3d943a7e5d3b" />

## **3. Requested Item Review**

The Standard Laptop requested item was opened to examine the relationship between the parent request and its associated tasks.

| Field          | Value               |
| -------------- | ------------------- |
| Requested Item | RITM0000005         |
| Parent Request | REQ0000001          |
| Item           | Standard Laptop     |
| Stage          | Dept. Head Approval |
| State          | Work in Progress    |
| Catalog Tasks  | 0                   |

No Catalog Tasks were associated with this requested item at the time of inspection.

### **Evidence – Requested Item**

<img width="1252" height="908" alt="image" src="https://github.com/user-attachments/assets/fbb2d394-80e4-4dcf-8ed2-09d0d8d8415c" />

## **4. Creating a Service Request**

### **Business Scenario**

John Carter, an Application Support Analyst created during Lab 06, requires a standard laptop for his daily business activities.

The Service Catalog was accessed through:

`All → Self-Service → Service Catalog`

The catalog search functionality was used to locate the Standard Laptop.

### **Catalog Item Details**

| Field               | Value            |
| ------------------- | ---------------- |
| Product             | Standard Laptop  |
| Model               | Lenovo Carbon X1 |
| Quantity            | 1                |
| Price               | $1,100           |
| Recurring Cost      | $100 annually    |
| Delivery Time       | 9 days           |
| Additional Software | None             |

### **Evidence – Standard Laptop Catalog Item**

<img width="916" height="935" alt="image" src="https://github.com/user-attachments/assets/deef46fd-9af8-48c8-bf5b-fd2f4b1aa94d" />

### **Request Submission**

The Order Now action was selected, followed by the configuration of the order confirmation form.

| Field                | Value                                                     |
| -------------------- | --------------------------------------------------------- |
| Requested for        | John Carter                                               |
| Special Instructions | Laptop required for daily Application Support activities. |
| Estimated Delivery   | 19 December 2026                                          |
| Generated Request    | REQ0010001                                                |

The request was successfully submitted through the Checkout action.

### **Evidence – Service Request Confirmation**

<img width="1011" height="540" alt="image" src="https://github.com/user-attachments/assets/c42c11ea-48f1-469c-a8df-08924d168f7a" />

## **5. Automatic Request and Approval Generation**

ServiceNow automatically generated a Request, a Requested Item and associated approval records.

| Field                | Value            |
| -------------------- | ---------------- |
| Request              | REQ0010001       |
| Requested Item       | RITM0010001      |
| Approval             | Requested        |
| Request State        | Pending Approval |
| Individual Approvals | 1                |
| Group Approvals      | 1                |

### **Evidence – Request Pending Approval**

<img width="1215" height="881" alt="image" src="https://github.com/user-attachments/assets/531c7a26-eb2a-42e3-a878-3f259a3ec793" />

## **6. Approval Management**

The Approvers section was accessed to identify the person responsible for approving the request.

| Field                  | Value          |
| ---------------------- | -------------- |
| Approver               | Eric Schroeder |
| Initial Approval State | Requested      |
| Request Value          | $1,100         |

### **Evidence – Request Approver**

<img width="1246" height="877" alt="image" src="https://github.com/user-attachments/assets/dd89101b-a98f-4aa7-b75e-b99e49f84961" />

The approval record was opened to identify the reason for the required approval.

### **Approval Reason**

`Request Total Price is more than $1000.`

The configured business rule required approval because the request exceeded the $1,000 threshold.

### **Evidence – Approval Reason**

<img width="1237" height="583" alt="image" src="https://github.com/user-attachments/assets/949b74ff-95f6-4e91-8aae-0099b168b234" />

### **Approval Execution**

The approval was simulated using the administrator account within the non-production environment.

The following approval comment was entered:

> Approved. Laptop required for Application Support activities.

After selecting Approve and refreshing the parent request, ServiceNow automatically updated the approval records.

| Field               | Final Status                      |
| ------------------- | --------------------------------- |
| Individual Approval | Approved                          |
| Group Approval      | Approved                          |
| Request Approval    | Approved                          |
| Request State       | Approved                          |
| Approval Group      | Catalog Request Approvers > $1000 |

No manual changes were made to the parent request approval fields.

### **Evidence – Request Approved**

<img width="1276" height="871" alt="image" src="https://github.com/user-attachments/assets/a31398ea-6a3b-4365-9e42-e2282489ba06" />

## **7. Automatic Catalog Task Generation**

Following approval, the requested item automatically progressed to the Order Fulfillment stage.

ServiceNow generated a Catalog Task and assigned it to the Procurement group.

| Field             | Value                     |
| ----------------- | ------------------------- |
| Requested Item    | RITM0010001               |
| Stage             | Order Fulfillment         |
| State             | Open                      |
| Catalog Task      | SCTASK0010001             |
| Assignment Group  | Procurement               |
| Short Description | Please fulfill this order |

This demonstrated the automatic transition from request approval to fulfilment.

### **Evidence – Automatic Catalog Task**

<img width="1264" height="954" alt="image" src="https://github.com/user-attachments/assets/38b6a9b0-abfc-43b6-8c62-d834d13eeb00" />

## **8. Catalog Task Fulfilment**

The Catalog Task was opened to simulate equipment preparation and delivery.

The Assigned to lookup returned no available users. Therefore, the task was processed without assigning an individual specialist.

No changes were made to the Procurement group configuration.

### **Work Note**

> Laptop prepared and delivered to John Carter. User confirmed receipt.

The equipment delivery and user confirmation were simulated.

The Catalog Task was updated to Closed Complete, and an Actual End timestamp was recorded.

However, the parent Requested Item remained in the Open state at the Order Fulfillment stage.

## **9. Workflow Troubleshooting**

### **Problem Identification**

Following the completion of the Catalog Task, the expected automatic progression of the Requested Item did not occur.

The following navigation path was used to investigate the issue:

`RITM0010001 → Related Links → Flow Context`

The workflow execution was inspected within ServiceNow Workflow Studio.

### **Identified Error**

| Field           | Value                                             |
| --------------- | ------------------------------------------------- |
| Flow            | Service Catalog item request                      |
| Execution State | Error                                             |
| Failed Action   | Requested Item Email Notification                 |
| Error Message   | Email validation failed: Email has no recipients. |

The workflow could not continue normally because the email notification action failed.

### **Evidence – Workflow Execution Error**

<img width="1913" height="962" alt="image" src="https://github.com/user-attachments/assets/9b7c6cb6-aa98-409b-b453-14fa4fc28fd1" />

## **10. User Profile Investigation**

The user profile associated with the request was investigated to determine whether the required recipient information was available.

The ServiceNow user table was accessed using:

`sys_user_list.do`

### **Investigation Findings**

| Field         | Value                       |
| ------------- | --------------------------- |
| User          | John Carter                 |
| User ID       | john.carter                 |
| Account State | Active                      |
| Job Title     | Application Support Analyst |
| Email         | Missing                     |

The missing email address was identified as the likely cause of the notification failure.

### **Evidence – Missing User Email**

<img width="1309" height="949" alt="image" src="https://github.com/user-attachments/assets/8d4e637a-8f1d-4999-bc38-5f3c544d3021" />

### **Corrective Action**

A fictional email address was introduced into the user profile for testing purposes:

`john.carter@example.com`

The workflow execution was inspected again, but the original execution remained in the Error state.

The corrective action addressed the suspected missing user data but did not automatically recover the failed workflow execution.

A new request will be used in Lab 08 to verify whether the corrective action resolves the notification error.

## **11. Final Request Status**

| Component                      | Status         |
| ------------------------------ | -------------- |
| Request Creation               | Successful     |
| Requested Item Generation      | Successful     |
| Individual Approval            | Approved       |
| Group Approval                 | Approved       |
| Catalog Task Generation        | Successful     |
| Catalog Task Fulfilment        | Simulated      |
| Catalog Task Completion        | Recorded       |
| Workflow Execution             | Error          |
| Requested Item Closure         | Not completed  |
| Request Closure                | Not completed  |
| Corrective Action Verification | Pending Lab 08 |

The parent Request and Requested Item were not manually closed, as doing so would not demonstrate successful recovery of the automated workflow.

## **12. Skills Developed**

- Service Request Management
- Service Catalog navigation
- Catalog Item selection
- Request submission
- REQ, RITM and SCTASK relationships
- Individual and group approval management
- Conditional approval rules
- Automatic Catalog Task generation
- Request fulfilment
- Workflow Studio navigation
- Flow execution monitoring
- Workflow error investigation
- Missing user data identification
- Basic Application Support troubleshooting

## **13. Lessons Learned**

- A single Request can contain multiple Requested Items.
- Requested Items can generate multiple Catalog Tasks.
- Approval requirements can depend on configured financial thresholds.
- ServiceNow can automatically update approval states and generate fulfilment tasks.
- Missing user information can prevent automated workflows from completing.
- Completing an individual task does not guarantee completion of the entire request.
- Correcting missing data does not necessarily restart a failed workflow execution.
- Workflow recovery should be verified before declaring an issue resolved.

## **14. Conclusion**

This laboratory demonstrated Service Request Management within a real ServiceNow Personal Developer Instance.

A laptop request was successfully created, submitted and approved. ServiceNow automatically generated the associated Requested Item, approval records and Procurement Catalog Task.

During fulfilment, a workflow notification error prevented automatic progression of the request. The workflow execution was investigated, and a missing email address was identified as the likely contributing factor.

The laboratory provided practical experience in both Service Request Management and workflow troubleshooting.

The remaining recovery and closure verification will be incorporated into Lab 08.

All purchasing, delivery and approval activities were simulated within a non-production learning environment.

**Lab Status:** Completed – Follow-up verification pending\





















