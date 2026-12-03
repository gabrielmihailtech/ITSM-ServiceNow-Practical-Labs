
# **Lab 02 – Incident Lifecycle**

## **1. Objective**

Develop practical IT Service Management skills by managing an incident throughout its lifecycle, from initial registration to service restoration and closure.

**Environment:** Simulated IT Service Desk\
**Role:** Level 1 Service Desk Analyst\
**Framework:** ITIL / ITSM\
**Status:** Completed

## **2. Scenario**

An employee from the Purchasing Department reports an error when attempting to save purchase orders in the company's ERP system.

The incident must be registered, classified, prioritised, assigned, monitored and closed following appropriate ITSM procedures.

## **3. Incident Registration**

| Field             | Details                   |
| ----------------- | ------------------------- |
| Incident Number   | INC0001001                |
| Caller            | Emma Wilson               |
| Department        | Purchasing                |
| Reported Time     | 09:10                     |
| Contact Channel   | Phone                     |
| Short Description | ERP – PO saving error     |
| Ticket Type       | Incident                  |
| Category          | Business Applications     |
| Subcategory       | ERP                       |
| Affected Service  | Purchase Order Processing |
| Initial Status    | New                       |

### **Description**

Emma reports an error when saving a purchase order in the ERP system. Several purchase orders must be sent to suppliers today.

## **4. Information Gathering**

Additional information was collected to determine the scope, business impact and urgency of the incident.

### **Findings**

- Users could access the ERP system normally.
- Existing purchase orders remained accessible.
- The error occurred when attempting to save new purchase orders.
- Three purchasing employees were affected.
- Five purchase orders had to be sent before 12:00.
- No workaround was available.
- The Service Desk had no ERP administrative permissions.

### **Error Message**

`Transaction failed. Unable to save purchase order.`

The technical root cause could not be determined during the initial investigation.

## **5. Prioritisation and Assignment**

| Field                   | Decision            |
| ----------------------- | ------------------- |
| Impact                  | High                |
| Urgency                 | High                |
| Priority                | P1 – Critical       |
| Assignment Group        | Application Support |
| Functional Escalation   | Required            |
| Hierarchical Escalation | Required            |
| Status                  | In Progress         |

The incident was treated as P1 within the simulated environment due to the interruption of purchasing operations, the approaching deadline and the absence of a workaround.

In a real organisation, the final priority would depend on the company's priority matrix and confirmed business consequences.

### **Functional Escalation**

The incident was assigned directly to Application Support because the Service Desk did not have the administrative permissions required to investigate and resolve the ERP issue.

### **Hierarchical Escalation**

Management notification was included in the simulated process due to the assigned priority and potential business disruption.

### **User Communication**

> The issue has been escalated to Application Support. We will keep you updated on the progress.

## **6. SLA Management**

The following simulated Service Level Agreement was used during the exercise.

| Priority      | Response Time | Resolution Time |
| ------------- | ------------- | --------------- |
| P1 – Critical | 15 minutes    | 2 hours         |
| P2 – High     | 30 minutes    | 4 hours         |
| P3 – Moderate | 2 hours       | 8 hours         |
| P4 – Low      | 4 hours       | 24 hours        |
| P5 – Planning | 8 hours       | 48 hours        |

### **Incident Timeline**

| Time  | Activity                                               |
| ----- | ------------------------------------------------------ |
| 09:10 | Incident reported                                      |
| 09:20 | Initial response and assignment to Application Support |
| 09:45 | Application Support confirms ongoing investigation     |
| 10:40 | Resolution SLA breach risk identified                  |
| 10:55 | Technical resolution confirmed                         |
| 11:00 | User confirms successful service restoration           |
| 11:10 | Resolution SLA deadline                                |

### **SLA Performance**

| Metric          | Target      | Actual      | Result |
| --------------- | ----------- | ----------- | ------ |
| Response Time   | 15 minutes  | 10 minutes  | Met    |
| Resolution Time | 120 minutes | 105 minutes | Met    |

At 10:40, only 30 minutes remained before a potential Resolution SLA breach.

### **Service Desk Responsibilities**

During the technical investigation, the Service Desk remained responsible for:

- Monitoring incident progress.
- Requesting updates from Application Support.
- Monitoring SLA compliance.
- Communicating with affected users.
- Informing management of potential SLA breaches.
- Maintaining incident documentation.

## **7. Incident Resolution**

At 10:55, Application Support identified a database transaction service failure as the cause of the incident.

The affected service was restarted, and internal testing confirmed that purchase orders could be saved successfully.

### **Work Note**

> Application Support identified a database transaction service failure. The service was restarted and internal testing was successful. Awaiting user confirmation.

### **User Communication**

> Hi Emma, please check whether you can now save purchase orders. If you experience any further issues, please let me know. Once normal functionality is confirmed, the ticket can proceed to closure.

### **Resolution Summary**

| Field                              | Details                              |
| ---------------------------------- | ------------------------------------ |
| Identified Cause                   | Database transaction service failure |
| Resolution                         | Service restart                      |
| Resolved By                        | Application Support                  |
| Technical Restoration Time         | 10:55                                |
| Recorded Incident Duration         | 105 minutes                          |
| Resolution SLA Breach              | No                                   |
| Time Remaining Before SLA Deadline | 15 minutes                           |

The recorded duration was calculated from the initial incident report to confirmed technical restoration.

## **8. Incident Closure**

At 11:00, Emma confirmed that all three affected employees could successfully create and save purchase orders.

Application Support confirmed that no additional technical actions were required.

### **Closure Checklist**

- Service functionality restored.
- Technical resolution documented.
- User confirmation received.
- SLA compliance verified.
- No outstanding technical actions.
- Incident eligible for closure.

The transition from Resolved to Closed depends on the organisation's incident management procedures.

## **9. Recurring Incident Management**

If the same incident occurs repeatedly, Problem Management should be initiated to investigate the underlying cause and identify a permanent solution.

New incidents should continue to be managed through Incident Management and linked to the relevant Problem Record where appropriate.

Restoring a service does not necessarily eliminate the underlying cause of an incident.

## **10. Skills Developed**

- Incident lifecycle management
- Incident registration and documentation
- Information gathering
- Business impact assessment
- Incident classification and prioritisation
- Assignment Group selection
- Functional and Hierarchical Escalation
- SLA monitoring
- SLA breach risk identification
- Professional user communication
- Incident resolution and closure
- Introduction to Problem Management

## **11. Conclusion**

This laboratory simulated the complete lifecycle of an ERP-related incident within a manufacturing organisation.

The exercise demonstrated how a Service Desk Analyst manages an incident, coordinates with specialist support teams, monitors SLA compliance and communicates with affected users.

The ERP service was successfully restored within the simulated SLA targets, and all affected users confirmed normal functionality.

The laboratory focused on service management responsibilities rather than technical database troubleshooting.

All activities were performed in a simulated environment without using a live ServiceNow instance.

