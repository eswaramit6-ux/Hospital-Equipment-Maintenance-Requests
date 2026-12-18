# HOSPITAL EQUIPMENT MAINTENANCE REQUESTS

**Salesforce CRM Project – Problem Statement**

**Client:** Northbridge Health Network  
**Domain:** Healthcare & Life Sciences  
**Technology:** Salesforce CRM

---

## 1. Project Overview

Northbridge Health Network is a healthcare organization that relies on medical equipment such as ECG machines, patient monitors, infusion pumps and ventilators for its daily operations.

The organization requires an efficient system to manage equipment breakdowns, maintenance requests, technician assignments and repair activities.

The proposed Hospital Equipment Maintenance Requests system is a Salesforce-based application that centralizes maintenance operations and enables hospital employees to report equipment issues, maintenance teams to manage repair requests and administrators to monitor maintenance performance.

## 2. Problem Statement

Hospitals depend on medical equipment for continuous healthcare operations. However, managing equipment breakdowns through manual communication methods such as phone calls, registers and informal messages can result in delayed repairs, missed requests and poor accountability.

Additionally, the absence of a centralized tracking mechanism makes it difficult to identify critical equipment failures, assign technicians, monitor repair progress and maintain equipment maintenance history.

This project aims to solve these problems by developing a Salesforce CRM application that automates maintenance request management, prioritization, technician assignment, status tracking and performance reporting.

## 3. Objectives

1. Develop a centralized platform for managing hospital equipment.
2. Enable hospital employees to submit equipment maintenance requests.
3. Automate request categorization and priority assignment.
4. Assign maintenance requests to appropriate technicians.
5. Track maintenance activities from submission to resolution.
6. Implement notifications and escalation mechanisms.
7. Maintain historical maintenance records.
8. Generate reports and dashboards for management.

## 4. Proposed Solution

The proposed application will use Salesforce CRM to manage hospital equipment and maintenance requests.

Hospital employees will create maintenance requests by selecting the affected equipment and describing the issue. The system will determine request priority based on equipment criticality and issue severity.

Maintenance administrators will assign requests to technicians, who can update repair progress and record resolution details. Automated Salesforce Flows will manage notifications, assignment and escalation.

Managers will use reports and dashboards to monitor pending requests, completed repairs, equipment breakdown trends and maintenance performance.

## 5. Scope

### 5.1 In Scope

- Medical equipment registration.
- Equipment categorization and department management.
- Maintenance request submission.
- Automatic request prioritization.
- Technician assignment.
- Maintenance status tracking.
- Repair and resolution details.
- Approval workflows.
- Automated notifications.
- Overdue request escalation.
- Role-based security.
- Reports and dashboards.

### 5.2 Out of Scope

- Patient diagnosis and treatment.
- Real-time IoT equipment monitoring.
- Integration with external hospital management systems.
- Automated procurement of replacement equipment.
- Medical device firmware management.

## 6. Project Epics and User Stories

### Epic A – Data Modelling and Relational Database Design

**US-01:** As a hospital administrator, I want to register medical equipment so that every device has a unique identification record.

**US-02:** As a hospital employee, I want to associate a maintenance request with a specific equipment record so that technicians can identify the affected device.

**US-03:** As a maintenance manager, I want to view maintenance history associated with equipment so that recurring equipment failures can be identified.

### Epic B – Solution Configuration and Data Management

**US-04:** As a hospital employee, I want a dedicated Salesforce application so that I can easily access equipment and maintenance records.

**US-05:** As an administrator, I want to categorize equipment by department and equipment type so that inventory remains organized.

**US-06:** As an administrator, I want duplicate equipment records prevented so that equipment information remains accurate.

### Epic C – Multi-tier Security Model

**US-07:** As a hospital employee, I want access to be restricted according to my role so that unauthorized users cannot access sensitive maintenance information.

**US-08:** As a technician, I want to access my assigned maintenance requests so that I can manage my repair activities.

**US-09:** As a maintenance manager, I want access to all maintenance requests so that I can supervise department operations.

### Epic D – Business Logic Automation

**US-10:** As a requester, I want the system to automatically determine request priority based on equipment criticality and issue severity.

**US-11:** As a maintenance administrator, I want critical equipment failures routed to the appropriate maintenance queue so that urgent repairs receive attention.

**US-12:** As a maintenance manager, I want overdue requests escalated so that repair delays can be addressed.

**US-13:** As a maintenance manager, I want selected repair requests to require approval before closure so that completed work can be verified.

### Epic E – Apex Programming and Platform Fundamentals

**US-14:** As a maintenance administrator, I want maintenance statistics calculated efficiently so that I can monitor repair activities.

**US-15:** As a maintenance manager, I want business rules applied consistently when multiple requests are processed so that bulk operations remain reliable.

**US-16:** As a system administrator, I want maintenance thresholds configurable so that business rules can be changed without modifying source code.

### Epic F – Testing and Analytical Problem Solving

**US-17:** As an administrator, I want invalid maintenance requests rejected so that incomplete information does not enter the system.

**US-18:** As a developer, I want automated tests for request creation, assignment and escalation so that application functionality remains reliable.

**US-19:** As a maintenance manager, I want bulk maintenance requests processed correctly so that large volumes of requests do not cause data inconsistencies.

### Epic G – Web UI, Lightning Web Components and MVC

**US-20:** As a maintenance manager, I want a custom dashboard displaying requests by status and priority so that I can monitor maintenance activities.

**US-21:** As a technician, I want to view my assigned requests in an organized interface so that I can manage my workload.

**US-22:** As a user, I want clear success and error notifications so that I understand the result of my actions.

### Epic H – Custom Reporting and Analytics

**US-23:** As a hospital administrator, I want to view pending, assigned and completed requests so that I can evaluate maintenance performance.

**US-24:** As a maintenance manager, I want to identify equipment with frequent breakdowns so that recurring problems can be investigated.

**US-25:** As a facilities manager, I want to analyze repair times and overdue requests so that maintenance efficiency can be improved.

### Epic I – Documentation, Presentation and Communication

**US-26:** As a project reviewer, I want complete implementation documentation so that I can understand the system architecture and configuration.

**US-27:** As a project reviewer, I want access to the GitHub repository so that I can inspect the project implementation.

**US-28:** As a project reviewer, I want a live demonstration so that I can verify the application's functionality.

## 7. Expected Outcomes

The proposed application is expected to:

- Improve maintenance request tracking.
- Reduce delays in technician assignment.
- Improve accountability among maintenance teams.
- Maintain accurate equipment maintenance history.
- Provide better visibility into critical equipment issues.
- Help management make informed maintenance decisions.

## 8. Technologies Used

| Technology | Purpose |
|---|---|
| Salesforce CRM | Main application platform |
| Custom Objects | Equipment and maintenance records |
| Salesforce Flow | Business process automation |
| Apex | Advanced business logic |
| SOQL | Data retrieval |
| Lightning Web Components | Custom user interface |
| Reports & Dashboards | Analytics |
| GitHub | Version control and source management |

## 9. Conclusion

The Hospital Equipment Maintenance Requests project aims to provide a centralized and efficient solution for managing medical equipment maintenance operations using Salesforce CRM.

By combining Salesforce declarative automation, Apex programming, Lightning Web Components and reporting capabilities, the application will improve maintenance tracking, operational accountability and management visibility.

The project will demonstrate practical Salesforce development concepts through a real-world healthcare business scenario.
