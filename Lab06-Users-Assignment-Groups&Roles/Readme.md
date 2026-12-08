# **Lab 06 – Users, Assignment Groups & Roles**

## **1. Objective**

Develop practical ServiceNow administration skills by creating user accounts, configuring assignment groups, assigning roles and verifying role inheritance and incident assignment functionality.

**Environment:** ServiceNow Personal Developer Instance\
**Release:** Brazil\
**Date:** 8 December 2026\
**Framework:** ITIL / ITSM\
**Status:** Completed

## **2. Assignment Group Creation**

During Lab 05, a dedicated Application Support group was not available. A new group was therefore created to support ERP systems and internal business applications.

**Navigation:**

`All → User Administration → Groups → New`

### **Group Configuration**

| Field       | Value                                                                                                                       |
| ----------- | --------------------------------------------------------------------------------------------------------------------------- |
| Name        | Application Support                                                                                                         |
| Description | Responsible for supporting ERP systems and internal business applications, including incident investigation and resolution. |
| Manager     | Not assigned                                                                                                                |
| Group Email | Not configured                                                                                                              |
| Parent      | None                                                                                                                        |

The group was successfully created and saved.

### **Evidence – Application Support Group**

<img width="1706" height="627" alt="image" src="https://github.com/user-attachments/assets/e090b79e-3732-4ad5-84db-56ef63ab3b64" />

## **3. User Account Creation**

Two fictional user accounts were created to represent employees within the Application Support team.

**Navigation:**

`All → System Security → Users and Groups → Users → New`

### **User Configuration**

| Field      | User 1                      | User 2              |
| ---------- | --------------------------- | ------------------- |
| User ID    | john.carter                 | sarah.morgan        |
| First Name | John                        | Sarah               |
| Last Name  | Carter                      | Morgan              |
| Job Title  | Application Support Analyst | ERP Support Analyst |
| Active     | Yes                         | Yes                 |

No passwords or individual roles were configured during account creation.

## **4. Group Membership Configuration**

The newly created users were added to the Application Support group.

**Navigation:**

`Application Support → Group Members → Edit`

Both users were selected from the available user collection and transferred to the Group Members List.

### **Group Membership**

| User         | Group               |
| ------------ | ------------------- |
| John Carter  | Application Support |
| Sarah Morgan | Application Support |

The group membership configuration was successfully saved.

### **Evidence – Application Support Group Members**

<img width="838" height="612" alt="image" src="https://github.com/user-attachments/assets/d0695540-c098-472d-9df2-5098e6346949" />

## **5. Group Role Assignment**

The `itil` role was assigned directly to the Application Support group rather than individually to each user.

**Navigation:**

`Application Support → Roles → Edit`

### **Role Configuration**

| Field         | Value               |
| ------------- | ------------------- |
| Group         | Application Support |
| Role          | itil                |
| Inherits      | True                |
| Group Members | 2                   |

ServiceNow queued the process responsible for applying the role to the group members.

The `itil` role provides access to ITSM functionalities, including incident management, subject to the platform's access control configuration.

The `admin` role was not assigned because the users did not require administrative privileges.

This approach supports the Principle of Least Privilege and simplifies permission management through group-based role assignment.

### **Evidence – Application Support Group Roles**

<img width="1331" height="522" alt="image" src="https://github.com/user-attachments/assets/4467df5c-0eb8-4166-a3c6-3fcfbad8b7a9" />

## **6. Role Inheritance Verification**

The John Carter user record was accessed to verify that the role had been successfully inherited.

### **Verification Details**

| Field                 | Value       |
| --------------------- | ----------- |
| User                  | John Carter |
| Role                  | itil        |
| State                 | Active      |
| Inherited             | True        |
| Inheritance Count     | 1           |
| Total Roles Displayed | 46          |

The verification confirmed that John Carter had inherited the `itil` role.

Additional inherited roles were also displayed within the user record, demonstrating the hierarchical nature of ServiceNow role relationships.

Role inheritance was directly verified for John Carter. Sarah Morgan's individual role list was not separately inspected during this exercise.

### **Evidence – Inherited ITIL Role**

<img width="1341" height="909" alt="image" src="https://github.com/user-attachments/assets/7a60802a-1ac8-446e-800b-4b30059f77bb" />

## **7. Incident Assignment Verification**

A new incident form was opened to verify whether the Application Support group and its members were available for incident assignment.

**Navigation:**

`All → Service Desk → Incidents → New`

The Application Support group was selected in the Assignment Group field.

The lookup functionality within the Assigned to field was then used to identify available group members.

### **Verification Details**

| Parameter                  | Value               |
| -------------------------- | ------------------- |
| Assignment Group           | Application Support |
| Available Users            | 2                   |
| John Carter                | Available           |
| Sarah Morgan               | Available           |
| Group-Based User Filtering | Verified            |
| Incident Submitted         | No                  |

ServiceNow automatically filtered the available users according to the selected Assignment Group.

The incident was not submitted because the purpose of this exercise was to verify the assignment configuration rather than create another incident.

### **Evidence – Assignment Group Verification**

<img width="1150" height="884" alt="image" src="https://github.com/user-attachments/assets/a614a87d-503f-4766-9a82-403254017afd" />

## **8. Skills Developed**

- ServiceNow user administration
- Assignment Group creation
- User account creation
- Group membership management
- Group-based role assignment
- ITIL role configuration
- Role inheritance verification
- Role-Based Access Control (RBAC)
- Principle of Least Privilege
- Incident assignment configuration
- Group-based user filtering

## **9. Lessons Learned**

- Assignment Groups represent teams responsible for handling IT support activities.
- Roles determine the permissions available to users within ServiceNow.
- Assigning roles through groups simplifies permission management.
- Users can inherit permissions through group membership and role relationships.
- Assignment Group membership determines which users are available for incident assignment in the tested configuration.
- Administrative privileges should not be granted when standard ITSM permissions are sufficient.
- Assignment availability and actual access permissions should be verified separately.

## **10. Conclusion**

This laboratory demonstrated how users, assignment groups and roles can be configured within a real ServiceNow Personal Developer Instance.

A dedicated Application Support group was successfully created, and two fictional user accounts were added to the group.

The `itil` role was assigned at group level, and role inheritance was verified through an individual user record.

The incident assignment functionality was also verified, confirming that both group members were available for selection when the Application Support group was assigned to an incident.

The laboratory provided practical experience in ServiceNow user administration, group-based permission management and ITSM support team configuration.

All activities were performed in a non-production learning environment.

**Lab Status:** Completed\
