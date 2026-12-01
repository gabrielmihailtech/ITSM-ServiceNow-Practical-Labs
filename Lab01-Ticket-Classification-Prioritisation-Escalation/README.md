# **Lab 01 – Ticket Classification, Prioritisation and Escalation**

## **1. Objective**

Develop practical IT Service Management (ITSM) skills by classifying, prioritising, assigning and escalating realistic IT support tickets.

**Environment:** Simulated IT Service Desk\
**Role:** Level 1 Service Desk Analyst\
**Framework:** ITIL / ITSM\
**Status:** Completed

## **2. Scenario**

A manufacturing company with approximately 150 employees operates an internal IT Service Desk responsible for supporting business applications, user accounts, network infrastructure and Microsoft services.

The objective was to evaluate incoming tickets, determine their business impact and ensure that they were assigned to the appropriate support teams.

## **3. Part 1 – Ticket Classification**

### **Requested Tasks**

- Identify the correct ticket type.
- Explain the reasoning behind each classification.

### **Results**

| Ticket | Description                                              | Classification  |
| ------ | -------------------------------------------------------- | --------------- |
| 001    | User unable to access the ERP system                     | Incident        |
| 002    | Microsoft 365 and ERP access required for a new employee | Service Request |
| 003    | Investigation of recurring network disconnections        | Problem         |
| 004    | Planned firmware update on a core network switch         | Change          |
| 005    | Outlook crashes when opening attachments                 | Incident        |

### **Key Findings**

- An Incident is an unplanned interruption or degradation of an IT service.
- A Service Request is a request for access, information or a predefined service.
- A Problem represents the actual or potential cause of one or more incidents.
- A Change represents a modification that may affect IT services.
- An Incident does not automatically become a Problem. A separate Problem Record may be created to investigate its underlying cause.

**Assessment result:** 4/5 correct classifications on the first attempt. The planned firmware update was initially classified as a Service Request and subsequently corrected to Change.

## **4. Part 2 – Impact, Urgency and Priority**

### **Requested Tasks**

- Determine the business impact of each incident.
- Determine its urgency.
- Assign an appropriate priority.
- Establish the order in which incidents should be addressed.

### **Priority Matrix**

| Impact / Urgency | High | Medium | Low |
| ---------------- | ---- | ------ | --- |
| High             | P1   | P2     | P3  |
| Medium           | P2   | P3     | P4  |
| Low              | P3   | P4     | P5  |

The matrix used in this laboratory is simulated. Priority definitions may vary between organisations.

### **Results**

| Ticket | Description                                                | Impact | Urgency | Priority |
| ------ | ---------------------------------------------------------- | ------ | ------- | -------- |
| 006    | Company-wide ERP outage                                    | High   | High    | P1       |
| 007    | Individual printer issue with an available alternative     | Low    | Low     | P5       |
| 008    | Payroll application unavailable before a critical deadline | High   | High    | P1       |

### **Business Impact Analysis**

**Ticket 006:** The ERP outage affected production, purchasing and goods receiving operations across the organisation.

**Ticket 007:** Only one employee was directly affected, and an alternative printer was available.

**Ticket 008:** Although only the Finance Department was directly affected, failure to process payroll within two hours could result in delayed salary payments for all employees. A P1 classification was therefore considered justified, assuming no suitable workaround was available.

### **Recommended Order of Intervention**

1. Ticket 006 – ERP System Outage
2. Ticket 008 – Payroll Application
3. Ticket 007 – Printer Issue

Both P1 incidents should be addressed promptly, with parallel investigation where resources permit.

**Assessment result:** 3/3 accepted classifications following business impact analysis.

## **5. Part 3 – Ticket Assignment and Escalation**

### **Requested Tasks**

- Identify the appropriate Assignment Group.
- Determine whether Functional Escalation is required.
- Determine whether Hierarchical Escalation is required.

### **Results**

| Ticket | Description                   | Assignment Group    | Functional Escalation | Hierarchical Escalation |
| ------ | ----------------------------- | ------------------- | --------------------- | ----------------------- |
| 009    | Locked Windows domain account | Service Desk – L1   | No                    | No                      |
| 010    | ERP database connection error | Application Support | Yes                   | Not necessarily         |
| 011    | Company-wide network outage   | Network Support     | Yes                   | Yes                     |

### **Escalation Principles**

**Functional Escalation**

Transferring an incident directly to a support team with the appropriate technical knowledge, permissions or resources when the current support team cannot resolve it.

**Hierarchical Escalation**

Involving management when business impact, operational risks, resource requirements or potential SLA breaches require management attention.

Both escalation types can occur simultaneously.

An incident does not need to pass through every IT department before reaching the appropriate support team.

### **Assessment Findings**

All three Assignment Groups were correctly identified during the initial assessment.

The distinction between technical incidents and Functional Escalation required further clarification. A technical incident does not require escalation when the Service Desk has sufficient permissions and capabilities to resolve it independently.

## **6. Part 4 – Independent Practical Assessment**

### **Ticket 012 – Warehouse Operations**

**Time reported:** 09:15

Warehouse employees reported that they could not record incoming goods in the ERP system. Three delivery trucks were waiting to be unloaded.

Restarting the application did not resolve the issue. Other ERP functions remained operational, and the Service Desk had no administrative access to the ERP system.

### **Ticket Assessment**

| Field                   | Assessment                  |
| ----------------------- | --------------------------- |
| Ticket Type             | Incident                    |
| Category                | Business Applications – ERP |
| Affected Service        | Goods Receiving             |
| Impact                  | High                        |
| Urgency                 | High                        |
| Priority                | P1                          |
| Assignment Group        | Application Support         |
| Functional Escalation   | Yes                         |
| Hierarchical Escalation | Yes                         |

### **Business Impact**

The incident prevented warehouse employees from completing goods receiving operations, resulting in delivery delays and potential disruption to other business processes.

A P1 priority was considered justifiable due to the operational impact and urgency. In a real organisation, the final priority would depend on the internal priority matrix, business criticality and availability of alternative procedures.

### **Proposed Actions**

1. Record the incident and its business impact.
2. Document the unsuccessful application restart.
3. Assign the incident directly to Application Support.
4. Inform the appropriate management personnel.
5. Provide regular updates to the affected employees.
6. Monitor incident progress until service restoration.
7. Confirm functionality with the affected users before closing the ticket.

### **User Communication Example**

> We are aware of the issue affecting the goods receiving function in the ERP system. The incident has been escalated to the Application Support team for further investigation. We understand the impact on warehouse operations and are treating this issue as a high-priority incident. We will provide further updates as soon as additional information becomes available.

### **Outcome**

The incident was successfully classified, prioritised and assigned within the simulated environment.

Technical resolution was outside the scope of this exercise.

## **7. Skills Developed**

- ITIL and ITSM fundamentals
- Ticket classification
- Incident prioritisation
- Business impact assessment
- Impact and urgency evaluation
- Assignment Group selection
- Functional Escalation
- Hierarchical Escalation
- Professional user communication
- Service Desk decision-making

## **8. Lessons Learned**

- Business impact must consider both directly and indirectly affected employees.
- Impact and urgency must be evaluated independently.
- A planned infrastructure modification is a Change rather than a Service Request.
- Incident Management focuses on restoring service, while Problem Management investigates underlying causes.
- Technical incidents do not automatically require escalation.
- Tickets should be transferred directly to the appropriate support team.
- Management involvement may be necessary when incidents significantly affect business operations.
- User communication should provide clear information without promising unconfirmed resolution times.

## **9. Conclusion**

This laboratory provided practical experience in fundamental IT Service Management processes through twelve simulated Service Desk tickets.

The exercises demonstrated the importance of accurate classification, business impact analysis, prioritisation, appropriate ticket assignment and escalation.

The laboratory was completed successfully in a simulated environment without using a live ServiceNow instance.



