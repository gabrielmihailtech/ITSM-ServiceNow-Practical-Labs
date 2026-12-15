
# **Lab 14 – CMDB & Configuration Items**

## **1. Objective**

Develop practical Configuration Management skills in ServiceNow, including CMDB navigation, Configuration Item identification, CI creation, technical attribute documentation, dependency management and relationship verification.

**Environment:** ServiceNow Personal Developer Instance\
**Release:** Brazil\
**Date:** 15 December 2026\
**Framework:** ITIL / ITSM\
**Status:** Completed

## **2. Fundamental Concepts**

| Concept                 | Definition                                                                                                  |
| ----------------------- | ----------------------------------------------------------------------------------------------------------- |
| CMDB                    | Configuration Management Database containing information about Configuration Items and their relationships. |
| Configuration Item (CI) | A component that needs to be managed to deliver an IT service.                                              |
| Asset                   | A resource that has value to an organisation.                                                               |
| Configuration           | The technical settings of a component.                                                                      |
| CI Class                | A classification that defines the type and relevant attributes of a Configuration Item.                     |
| CI Attributes           | Technical and operational characteristics of a Configuration Item.                                          |
| CI Relationship         | A documented relationship between Configuration Items.                                                      |
| Dependency              | A relationship indicating that one component relies on another to function.                                 |
| Impact Analysis         | Identification of components and services potentially affected by a failure or change.                      |

## **3. Asset vs. Configuration Item**

The exercise explored the difference between financial asset management and technical configuration management.

The same physical component can be managed as both an Asset and a Configuration Item.

| Asset Management | Configuration Management |
| ---------------- | ------------------------ |
| Purchase price   | Operating system         |
| Purchase date    | RAM and CPU              |
| Warranty         | IP address               |
| Ownership        | Technical configuration  |
| Supplier         | Component dependencies   |

Not all Assets are Configuration Items, and not all Configuration Items are Assets.

For example, an office chair can be an Asset without being an IT Configuration Item, while an IT service can be a Configuration Item without having a corresponding financial Asset Record.

## **4. CMDB Navigation**

The Configuration Items table was accessed directly using:

`cmdb_ci.list`

The existing CMDB contained multiple types of Configuration Items, including computers and software.

An existing computer record, `ANNIE-IBM`, was opened and examined.

| Attribute        | Value                   |
| ---------------- | ----------------------- |
| Name             | ANNIE-IBM               |
| Manufacturer     | Lenovo                  |
| Model            | ThinkStation S20        |
| Operating System | Windows XP Professional |
| RAM              | 1,534 MB                |
| Disk Space       | 51 GB                   |
| Asset Tag        | P1000226                |
| Assigned To      | Annie Approver          |

The record also contained a reference to an associated Asset Record.

Additional technical information sections were examined, including network adapters, storage devices, installed software, running processes, IP addresses, memory modules and TCP connections.

No existing Configuration Items were modified.

## **5. Business Scenario**

A company operates an ERP application that supports purchasing, inventory management and other business operations.

The application depends on a database server to function correctly.

The objective was to register both components in the CMDB and document their dependency.

This configuration would help IT Support teams identify potentially affected components during incident investigations and planned infrastructure changes.

## **6. Server Configuration Item Creation**

The initial Configuration Item creation form displayed only generic fields.

To access server-specific technical attributes, the dedicated Server table was opened using:

`cmdb_ci_server.list`

A new Server CI was created.

| Field            | Value               |
| ---------------- | ------------------- |
| Name             | ERP-DB-SERVER01     |
| CI Class         | Server              |
| Asset Tag        | SRV-001             |
| Operating System | Windows             |
| OS Version       | Windows Server 2022 |
| RAM              | 32,768 MB           |
| Disk Space       | 1,000 GB            |
| CPU Count        | 1                   |
| CPU Core Count   | 8                   |
| CPU Speed        | 3,200 MHz           |

### **Description**

> Database server supporting the ERP application and purchasing operations.

Windows Server 2022 was not available as a dedicated Operating System option. Windows was therefore selected, and the specific version was documented separately in the OS Version field.

The server record was successfully saved and reopened for verification.

Although an Asset Tag was entered, no associated Asset Record was created or linked.

### **Evidence – Server CI Creation**

<img width="1225" height="830" alt="image" src="https://github.com/user-attachments/assets/c2e42a21-4a37-432a-bcad-60c9e7cbcc5c" />

## **7. Application Configuration Item Creation**

The Application table was accessed using:

`cmdb_ci_appl.list`

A new Application CI was created.

| Field              | Value             |
| ------------------ | ----------------- |
| Name               | ERP-APPLICATION01 |
| CI Class           | Application       |
| Version            | 1.0               |
| Operational Status | Operational       |
| Category           | Resource          |

### **Description**

> ERP application supporting purchasing, inventory management and business operations.

The application record was successfully saved.

This step demonstrated that different CI Classes contain different attributes based on the type of component being managed.

The technical specifications and operational status were manually entered as simulated laboratory data.

## **8. CI Relationship Creation**

The Relationship Editor was opened through the Related Items section of the ERP application record.

Initially, the suggested relationship options restricted the displayed Configuration Items.

The **Use suggested relationships** option was disabled to access a wider selection of Configuration Items.

The server was located using the following filter:

| Filter   | Value           |
| -------- | --------------- |
| Field    | Name            |
| Operator | is              |
| Value    | ERP-DB-SERVER01 |

The server was selected and added to the Downstream Relationship section.

### **Relationship Configuration**

| Field             | Value                           |
| ----------------- | ------------------------------- |
| Parent CI         | ERP-APPLICATION01               |
| Relationship Type | Depends on::Used by             |
| Child CI          | ERP-DB-SERVER01                 |
| Direction         | Downstream from the application |

The relationship was saved using the Save and Exit action.

### **Dependency Model**

```
ERP-APPLICATION01
        |
        | Depends on
        v
ERP-DB-SERVER01
```

The ERP application depends on the database server, while the database server is used by the ERP application.

### **Evidence – Application CI Relationship**

<img width="1201" height="396" alt="image" src="https://github.com/user-attachments/assets/783a04e8-179e-45c9-b0bc-72d40ebd7ad4" />

## **9. Reverse Relationship Verification**

Following relationship creation, the server Configuration Item was opened directly from the application's Related Items section.

The server record displayed the ERP application as a related Configuration Item.

| Verification                    | Result     |
| ------------------------------- | ---------- |
| Application CI created          | Successful |
| Server CI created               | Successful |
| Dependency relationship created | Successful |
| Application-side verification   | Successful |
| Server-side verification        | Successful |

The exercise confirmed that a single CI relationship could be viewed from both Configuration Items.

There was no requirement to create a second relationship manually.

### **Evidence – Server Reverse Relationship**

<img width="1158" height="888" alt="image" src="https://github.com/user-attachments/assets/1d5217d1-4304-4601-abc4-f3954124ce58" />

## **10. CMDB Integration with ITSM Practices**

| ITSM Practice        | CMDB Usage                                                                         |
| -------------------- | ---------------------------------------------------------------------------------- |
| Incident Management  | Identify affected technical components and services.                               |
| Problem Management   | Investigate recurring failures and component dependencies.                         |
| Change Enablement    | Identify components potentially affected by planned changes.                       |
| Asset Management     | Associate technical components with corresponding Asset Records where applicable.  |
| Knowledge Management | Support technical documentation with configuration and infrastructure information. |

Accurate Configuration Items and documented dependencies can improve troubleshooting, risk assessment and operational decision-making.

## **11. Impact Analysis Exercise**

### **Scenario**

The IT department plans to restart `ERP-DB-SERVER01` for maintenance.

Before approving the change, the IT team checks the CMDB to identify potentially affected components.

### **Findings**

| Component             | Potential Impact                 |
| --------------------- | -------------------------------- |
| ERP-DB-SERVER01       | Directly affected by the restart |
| ERP-APPLICATION01     | Potential service interruption   |
| Purchasing operations | Potential business disruption    |
| Inventory operations  | Potential business disruption    |

### **Recommended Actions**

- Review the server's CI relationships.
- Identify potentially affected applications and business operations.
- Inform relevant stakeholders.
- Schedule an appropriate maintenance window.
- Verify application functionality after the restart.

The impact analysis was conceptual. No actual server restart or service interruption was performed.

## **12. Final Knowledge Check**

| Question                                                                            | Answer                                                          |
| ----------------------------------------------------------------------------------- | --------------------------------------------------------------- |
| Which other Configuration Item could be affected by restarting the database server? | ERP-APPLICATION01                                               |
| Why should the IT team check the CMDB before approving the change?                  | To identify other components and services that may be affected. |

**Result: 2/2 – 100%**

## **13. Skills Developed**

- CMDB navigation
- Configuration Item identification
- Asset and CI differentiation
- CI Class identification
- Technical attribute documentation
- Server CI creation
- Application CI creation
- Relationship Editor navigation
- CI filtering
- Dependency relationship creation
- Parent and Child CI identification
- Upstream and Downstream relationship interpretation
- Reverse relationship verification
- Basic impact analysis

## **14. Lessons Learned**

- A Configuration Item is a managed component, not a configuration setting.
- An Asset and a Configuration Item can represent the same physical equipment.
- Different CI Classes contain different technical attributes.
- An Asset Tag does not automatically establish an associated Asset Record.
- A CMDB stores Configuration Item information and relationships.
- Dependency relationships help identify the potential impact of infrastructure failures.
- A single relationship can be viewed from both connected Configuration Items.
- CMDB information supports Incident Management, Problem Management and Change Enablement.
- Configuration information must be accurate and maintained to support reliable decision-making.

## **15. Conclusion**

This laboratory demonstrated practical Configuration Management within a real ServiceNow Personal Developer Instance.

An existing computer Configuration Item was examined to understand the difference between Asset Management and Configuration Management.

Two new Configuration Items were successfully created: a database server and an ERP application.

A dependency relationship was established between them using the Relationship Editor and verified from both component records.

The exercise demonstrated how documented dependencies can help IT Support teams assess the potential impact of infrastructure failures and planned changes.

The server specifications, application details and business scenario were simulated. Configuration Item creation, relationship management and relationship verification were performed practically in ServiceNow.

No actual infrastructure was deployed, discovered, configured or restarted. An associated Asset Record and formal links to previous Incident, Problem and Change records were not created during this exercise.

**Lab Status:** Completed\





