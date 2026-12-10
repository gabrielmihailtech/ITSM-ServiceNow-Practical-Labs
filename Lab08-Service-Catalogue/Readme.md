
# **Lab 08 – Service Catalogue & Workflow Recovery Verification**

## **1. Objective**

Examine Service Catalogue configuration, understand catalogue item variables and process automation, and verify the corrective action for the workflow failure identified during Lab 07.

**Environment:** ServiceNow Personal Developer Instance\
**Release:** Brazil\
**Date:** 10 December 2026\
**Framework:** ITIL / ITSM\
**Status:** Completed

## **2. Service Catalogue Configuration**

The administrative section of the Service Catalogue was accessed through:

`All → Service Catalog → Catalog Definitions → Maintain Items`

The catalogue contained existing hardware, software, peripherals and service items.

Available configuration fields included item names, descriptions, categories, prices and active status.

### **Evidence – Catalog Items List**

<img width="1903" height="644" alt="image" src="https://github.com/user-attachments/assets/c50af625-6dc7-4330-a14b-620b4fbcbcf4" />

## **3. Catalog Item Configuration**

The Standard Laptop catalogue item was selected to examine its configuration.

| Field             | Value              |
| ----------------- | ------------------ |
| Name              | Standard Laptop    |
| Short Description | Lenovo – Carbon X1 |
| Catalog           | Service Catalog    |
| Category          | Hardware           |
| Application       | Global             |
| Active            | True               |

The existing catalogue configuration was reviewed without modification.

### **Evidence – Catalog Item Configuration**

<img width="1337" height="953" alt="image" src="https://github.com/user-attachments/assets/921b98a9-b7fc-47e9-a10a-a135488e8506" />

## **4. Catalog Item Variables**

The Variables section was inspected to identify the options available to users when submitting a laptop request.

| Variable                         | Type            |
| -------------------------------- | --------------- |
| Optional Software                | Label           |
| Adobe Acrobat                    | CheckBox        |
| Adobe Photoshop                  | CheckBox        |
| Additional software requirements | Multi Line Text |

These variables corresponded to the options displayed during the ordering process in Lab 07.

### **Evidence – Catalog Item Variables**

<img width="1388" height="663" alt="image" src="https://github.com/user-attachments/assets/0243276b-d5d9-45a1-aa19-a94d7c6ebc50" />

## **5. Process Engine Configuration**

The Process Engine tab was accessed to identify the automation associated with the Standard Laptop catalogue item.

| Field          | Value                        |
| -------------- | ---------------------------- |
| Flow           | Service Catalog item request |
| Workflow       | Not configured               |
| Execution Plan | Not configured               |

The configured flow was the same automation process investigated during Lab 07.

No changes were made to the original flow.

### **Evidence – Catalog Item Process Engine**

<img width="1323" height="918" alt="image" src="https://github.com/user-attachments/assets/1daa00a8-2cc6-4dd3-b1f5-d65ccef60aa5" />

## **6. Workflow Retest**

### **Previous Issue**

During Lab 07, the workflow execution failed at the Requested Item Email Notification stage.

**Error message:**

`Email validation failed: Email has no recipients.`

The John Carter user profile was found to have no configured email address.

A fictional email address was subsequently added:

`john.carter@example.com`

A new request was created to verify whether this corrective action prevented the same workflow error.

### **Retest Configuration**

| Field          | Value           |
| -------------- | --------------- |
| Requested for  | John Carter     |
| Item           | Standard Laptop |
| Quantity       | 1               |
| Price          | $1,100          |
| Request        | REQ0010002      |
| Requested Item | RITM0010002     |

### **Special Instructions**

> Lab 08 – Workflow recovery verification after user email configuration.

The new request was successfully submitted.

### **Evidence – Workflow Retest Request**

<img width="978" height="512" alt="image" src="https://github.com/user-attachments/assets/80775da7-d82c-45d2-9c0a-7acba2c4084a" />

## **7. Request Approval and Procurement**

The request was approved through the existing approval process.

ServiceNow automatically generated a Procurement Catalog Task.

| Field            | Value           |
| ---------------- | --------------- |
| Catalog Task     | SCTASK0010002   |
| Assignment Group | Procurement     |
| Requested Item   | RITM0010002     |
| Requested for    | John Carter     |
| Final State      | Closed Complete |

### **Work Note**

> Laptop available in stock and ready for deployment.

Following completion of the Procurement task, the workflow successfully progressed beyond the notification stage that had failed during Lab 07.

ServiceNow automatically generated a second Catalog Task for Field Services.

### **Evidence – Successful Workflow Progression**

<img width="1246" height="946" alt="image" src="https://github.com/user-attachments/assets/652c31b4-d9aa-4ad2-9d1b-a544faf335f0" />

## **8. Deployment and Automatic RITM Closure**

The automatically generated Deployment task was opened and processed.

| Field             | Value                          |
| ----------------- | ------------------------------ |
| Catalog Task      | SCTASK0010003                  |
| Assignment Group  | Field Services                 |
| Short Description | Please deploy item to the user |
| Final State       | Closed Complete                |

### **Work Note**

> Laptop configured and delivered to John Carter. User confirmed receipt and functionality.

The equipment preparation, delivery and user confirmation were simulated.

Following completion of the Deployment task, ServiceNow automatically updated the Requested Item.

| Field            | Final Status    |
| ---------------- | --------------- |
| Requested Item   | RITM0010002     |
| Stage            | Completed       |
| State            | Closed Complete |
| State Updated By | System          |

No manual changes were made to the Requested Item state.

### **Evidence – Automatic RITM Closure**

<img width="1307" height="372" alt="image" src="https://github.com/user-attachments/assets/a94d9053-183c-4c6f-a9b0-a2dda6e9e400" />

### **Completed Catalog Tasks**

| Task          | Assignment Group | Activity             |
| ------------- | ---------------- | -------------------- |
| SCTASK0010002 | Procurement      | Order fulfilment     |
| SCTASK0010003 | Field Services   | Equipment deployment |

Both tasks had recorded completion timestamps.

### **Evidence – Completed Catalog Tasks**

<img width="1899" height="939" alt="image" src="https://github.com/user-attachments/assets/45c6bce5-8127-422e-9edb-aecbffc26287" />

## **9. Flow Execution Verification**

The flow execution was accessed through:

`RITM0010002 → Related Links → Flow Context`

Workflow Studio confirmed that the flow had completed successfully.

| Field                       | Value                        |
| --------------------------- | ---------------------------- |
| Flow                        | Service Catalog item request |
| Execution State             | Completed                    |
| Previous Notification Error | Not reproduced               |
| Deployment Task Generation  | Successful                   |

The new workflow execution completed without reproducing the missing-recipient error encountered during Lab 07.

### **Evidence – Successful Flow Execution**

<img width="1206" height="1004" alt="image" src="https://github.com/user-attachments/assets/33bd2058-abf2-4623-b61e-b346551066fd" />

## **10. Automatic Request Closure**

The parent request was accessed to verify its final status.

| Field          | Value           |
| -------------- | --------------- |
| Request        | REQ0010002      |
| Requested for  | John Carter     |
| Approval       | Approved        |
| Request State  | Closed Complete |
| Closure Method | Automatic       |

ServiceNow recorded the following system-generated comment:

> Request Automatically Closed as all Line Items were complete

This confirmed that the parent request was automatically closed after its associated Requested Item had been completed.

### **Evidence – Final Request Closure**

<img width="1217" height="943" alt="image" src="https://github.com/user-attachments/assets/a2148fde-268c-4bd0-9ce0-01c8bf1e7dcc" />

## **11. Workflow Execution Comparison**

| Verification       | Lab 07        | Lab 08              |
| ------------------ | ------------- | ------------------- |
| Request            | REQ0010001    | REQ0010002          |
| Requested Item     | RITM0010001   | RITM0010002         |
| User Email         | Missing       | Configured          |
| Request Approval   | Successful    | Successful          |
| Procurement Task   | Completed     | Completed           |
| Notification Stage | Error         | Successfully passed |
| Deployment Task    | Not generated | Completed           |
| RITM State         | Open          | Closed Complete     |
| Flow Execution     | Error         | Completed           |
| REQ Closure        | Not completed | Closed Complete     |

The corrective action was successfully validated through a new request.

The original failed workflow execution from Lab 07 was not recovered or restarted.

## **12. Skills Developed**

- Service Catalogue administration
- Catalog Item configuration review
- Catalog Item variables
- Process Engine identification
- Service Request retesting
- Workflow troubleshooting
- Automatic task generation
- Procurement and deployment processes
- Flow execution verification
- Automatic request closure
- Corrective action validation

## **13. Lessons Learned**

- Catalogue variables define the information and options presented to users.
- Catalogue items can be connected to automated fulfilment flows.
- Missing user information can interrupt automated business processes.
- Corrective actions should be validated through controlled retesting.
- Completing all associated tasks can trigger automatic Requested Item and Request closure.
- Successful retesting does not automatically recover a previously failed execution.

## **14. Conclusion**

This laboratory examined the configuration of an existing Service Catalogue item and its associated automation.

The workflow failure identified during Lab 07 was investigated and retested following the configuration of the requested user's email address.

The new request successfully progressed through approval, procurement, notification and deployment.

ServiceNow automatically completed the Requested Item and parent Request, and Workflow Studio confirmed successful flow execution.

The corrective action was validated without modifying the original flow configuration.

All activities were performed within a non-production ServiceNow Personal Developer Instance using fictional users and simulated fulfilment activities.

**Lab Status:** Completed\





















