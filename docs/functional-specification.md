# MJENGOLINK – FUNCTIONAL SPECIFICATION DOCUMENT (FSD)

**Product:** Construction Project Monitoring and Management Software

**Document Version:** 1.2 – Revised Initial Concept Draft

**Project Name:** MjengoLink

**Document Status:** Draft for discussion and development planning

**Prepared for:** Product concept development

---

## 1. Introduction

### 1.1 Purpose of the Document

This Functional Specification Document defines the proposed functionality, user roles, workflows, data requirements and technical expectations for MjengoLink, a construction project monitoring and management software application.

It will serve as an initial guide for translating the product concept into a working digital platform. It is intended for use by the product owner, software developers, UI/UX designers, construction professionals and other stakeholders involved in product development.

### 1.2 Project Background

Construction projects involve different stakeholders, including clients, project managers, architects, engineers, contractors, subcontractors, suppliers and site personnel.

Project information is often distributed across phone calls, messaging applications, spreadsheets, paper records and physical site inspections. This fragmentation can result in:

- Limited visibility into actual construction progress.
- Difficulty tracking materials ordered, delivered, used and paid for.
- Delayed identification and resolution of quality issues.
- Poor coordination between subcontractors.
- Difficulty reconciling project budgets with actual expenditure.
- Unclear records of labour attendance, wages and outstanding payments.
- Disputes arising from missing records, unclear instructions or undocumented changes.

The proposed software will centralise project information and provide authorised users with a common platform for monitoring project execution, communicating about site activities and maintaining verifiable project records.

### 1.3 Project Vision

To develop a construction project monitoring platform that enables clients and construction professionals to monitor project progress, quality, resources and financial performance through one centralised system.

The platform should make project information accessible without requiring the Client to make repeated phone calls or physically visit the site to obtain routine updates.

### 1.4 Objectives

The software shall aim to:

- Provide timely visibility into construction progress.
- Centralise material orders, deliveries, usage, invoices and payments.
- Maintain documented records of quality inspections, defects and corrective actions.
- Facilitate communication between clients, contractors and subcontractors.
- Track labour requirements, attendance, payments and outstanding obligations.
- Monitor the Bill of Quantities (BOQ), budget, commitments and actual expenditure.
- Store construction photographs, drawings, reports and other project documents.
- Create an auditable history of decisions, approvals and changes.
- Generate reports that support project oversight and informed decision-making.
- Reduce avoidable communication gaps, recordkeeping errors and financial surprises.
- Accommodate projects with different sizes, stakeholder arrangements and management structures.
- Allow project responsibilities to be assigned without requiring every available professional role to be appointed.

---

## 2. Scope of the Software

### 2.1 In-Scope Features (Full Product Scope)

The full MjengoLink product roadmap is expected to include the following capabilities. Their release timing will be staged across the MVP and subsequent development phases.

- Project creation and configuration.
- User registration, invitations and project membership.
- Configurable project management structures.
- Optional role appointments and project-specific permissions.
- Independent assignment of project responsibilities.
- Construction progress tracking.
- Materials and procurement management.
- Quality assurance and quality control (QA/QC).
- Project communication and issue tracking.
- Labour and workforce management.
- BOQ, budget and expenditure tracking.
- Payments and financial obligations.
- Document and photograph management.
- Health, safety and environmental management, with expanded functionality introduced progressively.
- Notifications, approvals and reminders.
- Dashboards and reporting.
- Audit trails and activity history.
- Project handover and defects tracking, introduced progressively.

### 2.2 Out-of-Scope Features for the Initial Release

The following features may be considered for later releases:

- Automated structural design and engineering calculations.
- Full accounting and tax-filing functionality.
- Automated bank payments and payroll disbursements.
- Building Information Modelling (BIM) integration.
- AI-based construction defect detection.
- Automated quantity take-offs from architectural drawings.
- Integration with government permitting systems.
- Automated supplier price comparisons.
- IoT sensors and live equipment tracking.

The initial release should focus on reliable recordkeeping, practical workflows and project visibility before introducing complex automation.

---

## 3. User Roles, Project Membership and Access Control

### 3.1 General Principles

The application shall support multiple users within a project. Each user shall have permissions appropriate to their project membership, assigned roles, responsibilities and delegated authority.

**The roles listed in this document are available project roles. They are not mandatory appointments for every project.**

Construction projects differ in size, complexity, contractual arrangements and management structures. MjengoLink must accommodate projects that operate with different combinations of stakeholders.

A project must not be prevented from being created or used because it does not have a separately appointed Project Manager, Clerk of Works, Quantity Surveyor, Procurement Officer, Accountant or another professional role.

However, essential project responsibilities must still be assigned to appropriate individuals.

### 3.2 Primary User Roles

The platform should support the following roles:

**A. Client / Project Owner**

The Client or Project Owner owns, commissions, funds or has the principal interest in the project.

The Client shall be able to:

- View project progress and financial summaries.
- Review materials ordered and delivered.
- Review quality inspections and site photographs.
- View labour summaries and payment obligations.
- Review and approve specified requests.
- Communicate with contractors, consultants and other project participants.
- View project documents and reports.
- Raise concerns and track their resolution.
- Manage project participants and settings where authorised.

A Client may appoint a representative to manage the project on their behalf. The principal owner does not necessarily need a separate MjengoLink account if an authorised representative manages the project.

**B. Project Manager**

The Project Manager coordinates overall project delivery and stakeholder activities within the scope of their appointment.

The role is optional.

Where appointed, the Project Manager shall be able to:

- Coordinate project activities and stakeholders.
- Create and manage project activities.
- Assign responsibilities and deadlines.
- Review project progress, costs and programme performance.
- Coordinate communication and resolve or escalate project issues.
- Review project reports and monitor outstanding actions.
- Coordinate approvals within the authority assigned.

**C. Main Contractor / Contractor**

The Main Contractor is responsible for executing and coordinating construction activities in accordance with the contract and approved project requirements.

The system shall support:

- Managing construction activities and subcontractors.
- Submitting progress updates, site records and photographs.
- Managing material requisitions and delivery coordination.
- Responding to quality observations and corrective actions.
- Submitting work completion records, invoices and payment claims where authorised.
- Monitoring site resources and reporting delays or constraints.
- Accessing relevant project instructions and approved documents.

A project may have a Main Contractor, multiple contractors under separate arrangements or no single Main Contractor.

**D. Consultant**

Consultants, including architects, engineers and other appointed professionals, shall be able to:

- Access relevant technical drawings and project documents.
- Review technical submissions and requests for information.
- Record professional observations and recommendations.
- Conduct or review inspections within their appointed scope.
- Review corrective actions and record approvals where authorised.

**E. Clerk of Works / Site Supervisor**

The Clerk of Works or Site Supervisor shall be able to:

- Record daily site progress.
- Upload dated site photographs.
- Record inspections and quality observations.
- Report defects and non-conformances.
- Verify reported progress where authorised.
- Verify material deliveries where authorised.
- Record quantities and site measurements.
- Track labour attendance and completed work where authorised.
- Raise requests for inspection or approval.
- Maintain daily site reports.
- Record safety observations.

The two titles may represent different appointments. The project should be able to define the person's actual responsibilities and permissions.

**F. Subcontractor**

Each subcontractor shall have access to assigned work packages and relevant project information.

They shall be able to:

- View assigned tasks and deadlines.
- Submit progress updates.
- Upload photographs and supporting documents.
- Respond to site queries.
- Report delays, defects and resource requirements.
- Submit work completion requests.
- View relevant instructions and approved drawings.

Subcontractors should not automatically see the entire project budget, other subcontractors' confidential financial information or unrelated work packages.

**G. Quantity Surveyor / Cost Controller**

The Quantity Surveyor or Cost Controller shall be able to:

- Upload and manage BOQ items.
- Record measured work and quantities.
- Track variations and provisional sums.
- Compare budgeted costs with commitments and actual costs.
- Review invoices and payment applications.
- Prepare cost reports and forecasts.

**H. Procurement Officer / Storekeeper**

This user shall be able to:

- Record material requisitions.
- Manage purchase orders and supplier details.
- Record deliveries and goods received.
- Monitor stock balances and material issues.
- Upload delivery notes and invoices.
- Flag shortages, damaged goods and discrepancies.

The Procurement Officer and Storekeeper may be separate appointments or combined in one person where appropriate.

**I. Accountant / Finance Officer**

The Accountant or Finance Officer shall be able to:

- Record invoices, payments and outstanding balances.
- Verify payment supporting documents.
- Maintain payment status records.
- Reconcile financial transactions.
- Generate expenditure and cash-flow reports.

The financial responsibilities may be assigned to another authorised person where a separate Accountant or Finance Officer is not appointed.

### 3.3 Role, Responsibility and User Distinction

The system shall distinguish between:

- **Role:** A project position or function, such as Project Manager or Quantity Surveyor.
- **Responsibility:** A specific duty, such as verifying a delivery, reviewing an invoice or updating progress.
- **User:** The individual account assigned to perform a role or responsibility.

A responsibility may be assigned independently of a formal role appointment.

For example, a Client may assign cost monitoring to an authorised representative without appointing a separate Quantity Surveyor.

The system must not assume that every responsibility belongs to the person holding the Project Manager role.

### 3.4 Multiple Roles and Shared Roles

The system shall support:

- One user holding multiple roles within the same project.
- One role being assigned to multiple users.
- Different roles being assigned to the same user on different projects.
- Different responsibilities being allocated to different people within the same project.
- A lead or coordinating person being identified where several people share a role.

The system must retain the identity of the individual who performs each action and the role or responsibility under which the action is performed.

### 3.5 Project Membership and Permissions

A user must be a member of a project, or otherwise have specifically authorised access, before accessing its protected records.

Project membership does not automatically grant unrestricted permissions.

The system shall distinguish between:

- View.
- Create.
- Edit.
- Submit.
- Review.
- Verify.
- Approve.
- Reject.
- Record payment.
- Manage users.
- Manage project settings.
- Export records.

Permissions shall be project-specific and configurable according to the user's appointment, responsibilities and authority.

### 3.6 Approval Authority and Separation of Duties

Approval authority shall be configured separately from general role membership.

Examples:

- A Project Manager may review a payment request without having authority to approve it.
- A consultant may approve technical submissions within their discipline.
- A Client may approve expenditure above a defined threshold.
- A Storekeeper may record a delivery while another authorised person verifies it.

Where appropriate, the system shall prevent conflicting actions by the same user.

Approved financial or quality records shall not be silently overwritten. Corrections must create a new version or amendment in the audit history.

---

## 4. Project Management Structure and Responsibility Assignment

### 4.1 Purpose

This section defines how MjengoLink shall accommodate different project management arrangements and ensure that project responsibilities remain assigned even when certain professional roles are not appointed.

### 4.2 Project Management Structure Selection

During project creation or initial configuration, an authorised user shall be able to select the project's management structure.

The system should support the following options:

**A. Client-managed project**

The Client manages the project directly without appointing a separate Project Manager.

**B. Project Manager-managed project**

The Client or authorised appointing party appoints a Project Manager to coordinate project delivery.

**C. Main Contractor-coordinated project**

The Main Contractor coordinates day-to-day construction activities under the agreed contractual arrangement without a separate Project Manager.

**D. Other management arrangement**

The project uses another agreed arrangement, which can be described by the authorised project administrator.

The selected structure should guide project configuration, but must not permanently restrict the project to one arrangement.

### 4.3 Optional Role Appointments

The system shall not require the appointment of every role listed in Section 3.

In particular:

- A Project Manager shall not be mandatory.
- A Clerk of Works or Site Supervisor shall not be mandatory.
- A separate Quantity Surveyor shall not be mandatory.
- A separate Procurement Officer or Storekeeper shall not be mandatory.
- A separate Accountant or Finance Officer shall not be mandatory.
- A Main Contractor shall not be mandatory where the project uses another contracting arrangement.

The project must remain usable where any of these roles is absent.

### 4.4 Responsibility Allocation

The system shall allow individual responsibilities to be assigned independently of the selected management structure or professional role.

Examples include:

- Programme updates assigned to the Main Contractor.
- Cost monitoring assigned to the Client or an authorised cost controller.
- Technical approvals assigned to the relevant consultant.
- Quality inspections assigned to the appointed inspector.
- Procurement coordination assigned to the Main Contractor or another authorised person.
- Financial recordkeeping assigned to an authorised finance representative.

These are examples only. The system must not automatically make these assignments based solely on the management structure.

### 4.5 Unassigned Responsibilities

The system shall identify responsibilities that have not been assigned.

An unassigned responsibility shall:

- Remain visible to authorised project administrators.
- Be identifiable in relevant dashboards or setup checks.
- Not be silently assigned to a nonexistent or unappointed role.
- Not be automatically transferred to the Client, Project Manager or Main Contractor.
- Be assignable by an authorised user.

Where a workflow requires an authorised reviewer or approver, the system shall not treat the absence of that person as approval.

The workflow should remain pending and identify the missing assignment until an authorised person is appointed or assigned.

### 4.6 Appointment and Replacement of Project Participants

The system shall allow authorised users to:

- Add project participants after project creation.
- Appoint a person to an optional role.
- Assign additional roles to an existing user.
- Change a user's responsibilities.
- Change permissions and approval authority.
- Remove or end a role appointment.
- Replace a project participant.
- Record effective dates for changes.

The system shall preserve previous assignments and action histories.

### 4.7 Responsibility Transfer and Handover

When a person leaves a project or changes roles, the system shall support a controlled handover of outstanding responsibilities.

The handover shall identify:

- Outstanding tasks.
- Pending approvals.
- Open RFIs and issues.
- Unresolved defects.
- Active procurement or financial actions.
- Documents or records requiring attention.
- The replacement responsible person.
- The effective date of transfer.

Pending approvals shall not be automatically approved or deleted because an appointed user leaves the project.

### 4.8 Notification and Approval Routing

Notifications and approval requests shall be routed to users based on actual assignments, permissions and configured workflows.

The system shall not:

- Route all notifications to the Project Manager by default.
- Route approvals to a role that has not been appointed.
- Assume the Client automatically performs every unassigned responsibility.
- Assume the Main Contractor automatically inherits all coordination responsibilities.

Where a required approver or responsible person is missing, the system shall identify the assignment gap and keep the relevant workflow in an appropriate pending state.

---

## 5. Functional Requirements

### 5.1 Module A: Project Dashboard and Overview

**Purpose:** Provide a central view of the project's current status.

Functional requirements:

- **FR-001:** The system shall allow an authorised user to create a project with a project name, location, description, start date, target completion date and available ownership or contracting information. The project shall not require a separately appointed Project Manager or other optional professional role at creation.
- **FR-002:** Each project shall have its own dashboard, records, users, management structure and permissions.
- **FR-003:** The dashboard shall display:
  - Overall project progress.
  - Planned versus actual progress.
  - Project start date and expected completion date.
  - Current project budget, where configured.
  - Actual expenditure to date, where available.
  - Outstanding commitments and payments.
  - Upcoming activities and milestones.
  - Materials awaiting delivery.
  - Outstanding quality issues.
  - Pending approvals.
  - Overdue tasks and actions.
- **FR-004:** Users shall be able to filter information by date, work package, building, floor, zone or subcontractor where applicable.
- **FR-005:** The system shall display the date and time of the most recent update.
- **FR-006:** The dashboard shall distinguish verified information from unverified submissions.
- **FR-007:** The system shall provide a chronological project activity feed showing important events, submissions, approvals and changes.

Example:

A Client opens the application and sees that the project is 42% complete, several material deliveries are outstanding, two quality issues require attention and three payment requests are awaiting approval.

The dashboard should allow the Client to open each item and inspect its supporting details.

Progress percentages must be based on a defined calculation method, not simply on the number of photographs uploaded or tasks marked complete.

### 5.2 Module B: Construction Progress Monitoring

**Purpose:** Record what has been completed, what is in progress and what remains.

Functional requirements:

- **FR-008:** The system shall allow a project to be divided into phases, work packages, buildings, floors, zones and individual activities.
- **FR-009:** Each activity shall contain a description, responsible person or organisation, planned start date, planned completion date and current status.
- **FR-010:** Activities shall support the following statuses:
  - Not started.
  - In progress.
  - Awaiting inspection.
  - Awaiting approval.
  - Completed.
  - Delayed.
  - On hold.
- **FR-011:** Authorised users shall submit progress updates against specific activities.
- **FR-012:** Progress updates shall support photographs, notes, measured quantities and supporting documents.
- **FR-013:** The system shall record the submitting user, date and time of each update.
- **FR-014:** The system shall allow users to compare planned dates with actual dates.
- **FR-015:** The system shall flag overdue activities and milestones.
- **FR-016:** The system shall maintain a history of progress updates.
- **FR-017:** Where quantities can be measured, progress should be calculated from verified completed quantities against the total planned quantity.

Example:

Activity: Reinforcement fixing — Fourth-floor slab.

- Planned quantity: 8,000 kg.
- Previously verified quantity: 4,500 kg.
- Newly inspected quantity: 1,500 kg.
- Cumulative verified quantity: 6,000 kg.
- Quantity-based progress: 75%.

The software should retain the inspection and approval records supporting the verified quantity.

### 5.3 Module C: Materials and Procurement Management

**Purpose:** Track the movement and financial status of materials from requisition through delivery, storage, use and payment.

Functional requirements:

- **FR-018:** The system shall maintain a material register containing material description, specification, unit of measurement and relevant work package.
- **FR-019:** Each material request shall include:
  - Requisition number.
  - Requesting user.
  - Date requested.
  - Material description and specification.
  - Quantity requested.
  - Required delivery date.
  - Intended use or work package.
  - Approval status.
- **FR-020:** The system shall record purchase orders, including supplier, order date, quantities, unit rates, taxes where applicable, delivery terms and total value.
- **FR-021:** The system shall allow multiple deliveries against one purchase order.
- **FR-022:** Each delivery record shall include:
  - Delivery date and time.
  - Supplier.
  - Purchase order reference.
  - Delivery note number.
  - Material description.
  - Quantity ordered.
  - Quantity delivered.
  - Quantity accepted.
  - Quantity rejected or damaged.
  - Receiving person.
  - Supporting photographs and documents.
- **FR-023:** The system shall identify shortages, excess deliveries and damaged materials.
- **FR-024:** The system shall track material quantities received, issued, returned and remaining in stock where inventory tracking is enabled.
- **FR-025:** The system shall record supplier invoices and amounts due.
- **FR-026:** The system shall track payments made against invoices and calculate outstanding balances.
- **FR-027:** The system shall flag overdue deliveries and unpaid invoices.
- **FR-028:** The system shall allow users to search and filter material records by supplier, material type, date, purchase order and payment status.
- **FR-029:** The system shall support material reconciliation between ordered quantities, accepted deliveries, quantities issued to works and remaining stock.
- **FR-030:** The system shall retain delivery notes, invoices, inspection records and payment references as linked documents.

The person responsible for procurement, receiving, verification and payment recording shall be determined by project assignments and permissions. A dedicated Procurement Officer or Storekeeper shall not be mandatory.

The system should distinguish between purchase order value, invoice value, amount paid and outstanding invoice balance.

### 5.4 Module D: Quality Assurance and Quality Control

**Purpose:** Create a traceable record of inspections, workmanship, defects and corrective actions.

Functional requirements:

- **FR-031:** The system shall allow authorised users to create quality inspection requests linked to a particular activity, location and work package.
- **FR-032:** Each inspection shall include:
  - Inspection reference number.
  - Date and time.
  - Location, floor or zone.
  - Activity being inspected.
  - Applicable drawing, specification or standard.
  - Inspection checklist.
  - Assigned inspector.
  - Inspection result.
  - Comments and observations.
  - Photographs and supporting documents.
- **FR-033:** The system shall support photographic documentation at different stages of construction:
  - Before the work.
  - During execution.
  - After completion.
  - After correction of a defect, where applicable.
- **FR-034:** Each photograph shall be linked to the relevant project, location, activity and submission.
- **FR-035:** The system shall allow authorised users to raise a defect or non-conformance report.
- **FR-036:** Each defect record shall contain:
  - Defect reference number.
  - Description.
  - Location.
  - Severity or priority.
  - Date identified.
  - Responsible party.
  - Corrective action required.
  - Target resolution date.
  - Photographic evidence.
  - Verification status.
- **FR-037:** The responsible person or organisation shall be notified of assigned defects and required corrective actions.
- **FR-038:** The system shall allow corrective actions to be submitted for verification.
- **FR-039:** A defect shall not be marked as closed until the designated authorised person verifies the corrective action.
- **FR-040:** The system shall maintain a complete history of inspection results, rejected work, corrective actions and approvals.
- **FR-041:** The system shall support configurable checklists for activities such as reinforcement fixing, formwork, concrete casting, masonry, waterproofing and finishing.
- **FR-042:** The system shall support inspection hold points, where specified work cannot be marked as approved until the required inspection is completed.

The designated inspector shall be assigned according to the project's professional and contractual arrangements. The system must not assume that every project has a Clerk of Works or a separate consultant for every inspection.

The software records inspections and their results; it does not independently certify that a structure is safe.

### 5.5 Module E: Communication and Coordination

**Purpose:** Keep project-related communication organised, searchable and linked to the relevant construction activity.

Functional requirements:

- **FR-043:** The system shall provide project-wide communication channels for authorised users.
- **FR-044:** The system shall allow communication within specific work packages, activities, quality inspections and material orders.
- **FR-045:** Users shall be able to create group discussions involving relevant project participants.
- **FR-046:** Users shall be able to send text messages, photographs, documents and references to project records.
- **FR-047:** The system shall allow users to mention or assign a specific person or organisation in a discussion.
- **FR-048:** Users shall be able to raise a formal Request for Information (RFI), site query or clarification request.
- **FR-049:** Each formal query shall have a reference number, date raised, responsible respondent, due date, response and status.
- **FR-050:** The system shall support the following query statuses:
  - Open.
  - Assigned.
  - Awaiting response.
  - Responded to.
  - Resolved.
  - Closed.
- **FR-051:** Important instructions and decisions shall be capable of being recorded as formal project records rather than remaining solely in a chat conversation.
- **FR-052:** The system shall maintain searchable communication history and timestamps.
- **FR-053:** Where a formal approval is required, a chat message alone shall not automatically constitute approval unless it is submitted and recorded through the appropriate approval workflow.

Discussions and queries shall be routed to assigned individuals or organisations. The system shall not assume that every project has a Project Manager to receive or coordinate all communication.

### 5.6 Module F: Labour and Workforce Management

**Purpose:** Monitor workforce deployment, labour costs and payment obligations.

Functional requirements:

- **FR-054:** The system shall allow authorised users to register subcontractors, labour teams and individual workers where necessary.
- **FR-055:** The system shall support labour categories, such as steel fixers, carpenters, masons, electricians and general labourers.
- **FR-056:** The system shall record daily attendance or workforce numbers against a date, activity and subcontractor.
- **FR-057:** Attendance records shall identify the recording user and support correction through an auditable process.
- **FR-058:** The system shall allow users to record labour rates based on the agreed payment arrangement, such as daily rates, piecework or a lump-sum work package.
- **FR-059:** The system shall record labour estimates, approved amounts, amounts paid and outstanding balances.
- **FR-060:** The system shall distinguish between estimated labour cost, incurred labour cost and paid labour cost.
- **FR-061:** The system shall allow labour payment records to be linked to attendance, measured work, payment applications or other supporting records.
- **FR-062:** The system shall flag overdue labour payments and discrepancies between approved and requested amounts.
- **FR-063:** The system shall generate labour summaries by date, subcontractor, trade and work package.

Labour records may be maintained by the Main Contractor, subcontractor, site representative or another authorised person. A dedicated Labour Officer or Accountant shall not be mandatory.

An estimate shall not be treated as an approved liability, and attendance alone shall not automatically establish that a payment is due.

### 5.7 Module G: BOQ, Budget and Cost Management

**Purpose:** Provide financial visibility from the original project estimate through ongoing expenditure and final cost.

Functional requirements:

- **FR-064:** The system shall allow authorised users to upload a BOQ or enter BOQ items manually.
- **FR-065:** Each BOQ item shall include, where applicable:
  - Item number.
  - Description.
  - Unit of measurement.
  - Estimated quantity.
  - Unit rate.
  - Total budgeted amount.
  - Trade or work package.
  - Relevant notes.
- **FR-066:** The system shall calculate the BOQ amount using quantity multiplied by unit rate, subject to applicable adjustments and rounding rules.
- **FR-067:** The system shall support budget summaries by project, trade and work package.
- **FR-068:** The system shall record expenditure against the relevant cost category and work package.
- **FR-069:** The system shall distinguish between:
  - Original budget.
  - Approved revised budget.
  - Purchase commitments.
  - Incurred costs.
  - Invoices received.
  - Payments made.
  - Outstanding approved amounts.
  - Forecast final cost.
- **FR-070:** The system shall allow approved variations to be recorded with descriptions, cost implications, supporting documents and approval history.
- **FR-071:** The system shall compare budgeted costs with actual and forecast costs.
- **FR-072:** The system shall flag cost overruns and forecast budget exceedances.
- **FR-073:** The system shall prevent duplicate counting of a cost across linked records.
- **FR-074:** The system shall provide a project cost summary and transaction-level breakdown.
- **FR-075:** The system shall support relevant taxes, discounts, retention and other adjustments where configured.

Cost monitoring may be assigned to a Quantity Surveyor, Client representative, Cost Controller or another authorised person. A separate Quantity Surveyor shall not be mandatory.

The system shall not automatically grant cost approval authority to the person responsible for recording or monitoring costs.

### 5.8 Module H: Invoices, Payments and Financial Approvals

**Purpose:** Maintain a clear record of what has been requested, approved, paid and remains outstanding.

Functional requirements:

- **FR-076:** The system shall support payment records for suppliers, subcontractors, labour and other project expenses.
- **FR-077:** Each payment request shall include the payee, amount, purpose, related purchase order or work package, supporting documents and requesting user.
- **FR-078:** The system shall support configurable approval workflows based on transaction type, value and assigned authority.
- **FR-079:** The system shall support payment statuses including:
  - Draft.
  - Submitted.
  - Under review.
  - Approved.
  - Rejected.
  - Partially paid.
  - Paid.
  - Cancelled.
- **FR-080:** The system shall record payment dates, payment methods, transaction references and amounts paid.
- **FR-081:** The system shall calculate the remaining balance of an approved invoice or payment obligation.
- **FR-082:** The system shall flag overdue approved payments.
- **FR-083:** The system shall distinguish between approval of a payment and confirmation that the money was actually paid.
- **FR-084:** The system shall retain the identity of users who requested, reviewed, approved and recorded each transaction.
- **FR-085:** The system shall provide a financial audit trail and downloadable payment reports.

A dedicated Accountant or Finance Officer shall not be mandatory. Financial responsibilities may be assigned to another authorised person.

Approval authority must follow the project's configured financial controls. The system must not assume that a Project Manager, Accountant or Quantity Surveyor can approve every payment.

In the initial release, the software may record payments and their references without moving money. Actual bank or mobile-money transfers can be considered for a later release.

### 5.9 Module I: Documents and Drawing Management

**Purpose:** Ensure project stakeholders can access the correct documents and identify superseded versions.

Functional requirements:

- **FR-086:** The system shall provide a central document repository for each project.
- **FR-087:** Users shall be able to upload drawings, specifications, contracts, BOQs, permits, inspection reports, delivery notes, invoices and meeting minutes.
- **FR-088:** Documents shall be categorised by document type, project, work package, location and date.
- **FR-089:** The system shall support document versioning and retain previous versions.
- **FR-090:** The system shall identify the current approved drawing or document where approval status is recorded.
- **FR-091:** The system shall notify relevant users when a new approved version replaces an earlier version.
- **FR-092:** The system shall maintain a record of document uploads, revisions and approvals.
- **FR-093:** The system shall support access restrictions for confidential documents.

### 5.10 Module J: Daily Site Reports

**Purpose:** Create a consistent daily record of site activities and conditions.

Functional requirements:

- **FR-094:** An authorised site user shall be able to prepare a daily site report. The system shall not require a separately appointed Site Supervisor.
- **FR-095:** The report shall capture:
  - Reporting date.
  - Weather conditions, where relevant.
  - Workforce numbers by trade or subcontractor.
  - Work activities undertaken.
  - Quantities completed.
  - Materials delivered.
  - Equipment on site.
  - Inspections conducted.
  - Quality issues and safety observations.
  - Delays and reasons for delays.
  - Instructions received.
  - Photographs and supporting documents.
  - Planned activities for the next working day.
- **FR-096:** The report shall be submitted for review or approval according to project settings.
- **FR-097:** The system shall retain submitted reports and any subsequent amendments.
- **FR-098:** The system shall allow authorised users to export daily, weekly and monthly site reports.

### 5.11 Module K: Health, Safety and Environmental Management

**Purpose:** Provide a structured record of site safety activities and environmental observations.

Functional requirements:

- **FR-099:** The system shall allow authorised users to record site safety observations, incidents and near misses.
- **FR-100:** Records shall include the location, date, description, persons responsible for follow-up, corrective action and closure status.
- **FR-101:** The system shall support risk assessments, toolbox talks, safety inspections and permit-to-work records.
- **FR-102:** The system shall allow photographs and supporting documents to be attached to safety records.
- **FR-103:** The system shall track outstanding safety actions and overdue corrective measures.
- **FR-104:** The system shall maintain incident and inspection histories.

The module should initially focus on documentation and follow-up. It must not imply that using the application automatically makes a site compliant with applicable safety laws or removes the need for competent supervision.

A dedicated Safety Officer shall not be mandatory within the software. Safety responsibilities must be assigned according to the project's actual arrangements and applicable legal requirements.

### 5.12 Module L: Notifications and Reminders

**Purpose:** Ensure relevant users receive timely updates about project events requiring their attention.

Functional requirements:

- **FR-105:** The system shall generate notifications for relevant events, including:
  - New material requisitions.
  - Delivery delays.
  - Recorded delivery discrepancies.
  - New quality issues.
  - Upcoming inspection requests.
  - Assigned tasks.
  - Overdue activities.
  - New RFI responses.
  - Payment requests awaiting review.
  - Overdue approved payments.
  - Budget overruns.
  - Updated drawings and instructions.
  - Changes to assigned responsibilities or appointments.
- **FR-106:** Notifications shall be targeted according to project membership, assigned responsibilities, permissions and configured approval workflows.
- **FR-107:** Users shall be able to configure notification preferences where permitted.
- **FR-108:** The system shall maintain a notification history.
- **FR-109:** The system shall support in-app and email notifications. SMS or messaging platform integration may be considered later.
- **FR-110:** The system shall allow users to mark notifications as read and navigate to the relevant project record.

The system shall not route notifications to an unappointed role or assume that every project has a Project Manager.

Where an approval or action has no assigned responsible person, the system shall identify the assignment gap for an authorised administrator.

### 5.13 Module M: Reports and Analytics

**Purpose:** Convert project records into useful information for decision-making.

Functional requirements:

- **FR-111:** The system shall generate reports on:
  - Overall construction progress.
  - Planned versus actual progress.
  - Material orders and deliveries.
  - Material usage and stock balances.
  - Supplier invoices and payment status.
  - Quality inspections and outstanding defects.
  - Labour attendance and cost.
  - BOQ and budget performance.
  - Approved variations.
  - Actual expenditure and forecast final cost.
  - Outstanding approvals and overdue actions.
  - Daily site activities.
  - Safety observations and incidents.
- **FR-112:** Reports shall support filtering by date, work package, supplier, subcontractor and other relevant fields.
- **FR-113:** Users shall be able to export reports to PDF and Excel-compatible formats.
- **FR-114:** Reports shall display the reporting period, generation date and relevant project information.
- **FR-115:** Financial reports shall distinguish actual payments from incurred costs and outstanding commitments.
- **FR-116:** Progress reports shall identify whether quantities and completion percentages are submitted, verified or approved.

Reports shall reflect the user's access permissions. The system should also allow authorised users to view unassigned responsibilities and outstanding actions.

### 5.14 Module N: Project Roles, Management Structure and Responsibility Assignment

**Purpose:** Allow each project to operate with an appropriate management arrangement without requiring every available role to be appointed.

Functional requirements:

- **FR-117:** The system shall allow an authorised user to select a project management structure during project creation or initial configuration.
- **FR-118:** The system shall support at least the following management arrangements:
  - Client-managed.
  - Project Manager-managed.
  - Main Contractor-coordinated.
  - Other agreed arrangement.
- **FR-119:** The system shall allow a project to be created and operated without a separately appointed Project Manager.
- **FR-120:** The system shall not require the appointment of a Clerk of Works, Quantity Surveyor, Procurement Officer, Accountant or other optional professional role as a condition of project creation.
- **FR-121:** The system shall allow authorised users to appoint project roles after project creation.
- **FR-122:** The system shall allow a single user to hold multiple roles within a project.
- **FR-123:** The system shall allow a role to be assigned to multiple users where the project requires it.
- **FR-124:** The system shall allow individual responsibilities to be assigned independently of a user's formal project role.
- **FR-125:** Each responsibility assignment shall identify the responsible user, project, responsibility, effective date and relevant permissions or authority.
- **FR-126:** The system shall identify responsibilities that have not been assigned.
- **FR-127:** The system shall not automatically assign an unassigned responsibility to the Client, Project Manager or Main Contractor merely because another role is absent.
- **FR-128:** The system shall allow authorised users to change the project management structure after project creation.
- **FR-129:** The system shall allow authorised users to add, change, suspend, end or replace role appointments.
- **FR-130:** The system shall support controlled transfer of outstanding tasks, pending approvals and responsibilities when a project participant leaves or changes roles.
- **FR-131:** The system shall preserve the history of role appointments, responsibility assignments and permission changes.
- **FR-132:** The system shall route tasks, approvals and notifications to the individuals assigned to the relevant responsibilities or approval workflows.
- **FR-133:** The system shall not route approvals or notifications to an unappointed role.
- **FR-134:** Where a required approver or responsible person has not been assigned, the system shall identify the gap and maintain the appropriate pending status.
- **FR-135:** The system shall support configurable approval authority, including transaction limits, approval categories and authorised approvers.
- **FR-136:** The system shall support separation-of-duties restrictions where configured.
- **FR-137:** The system shall retain the identity of the individual who performed an action and the role or responsibility context under which it was performed.
- **FR-138:** The system shall ensure that changes to project roles and responsibilities do not silently alter or erase previous records, decisions or approvals.

---

## 6. Additional Recommended Modules

The following features would strengthen the product beyond the initial modules.

### 6.1 Project Programme and Scheduling

Basic project start and completion dates, milestones and planned-versus-actual progress are included in the core dashboard and MVP scope. Advanced scheduling is a later enhancement.

A detailed scheduling module could include:

- Work breakdown structure.
- Activity dependencies.
- Baseline programme.
- Planned and actual dates.
- Milestone tracking.
- Delay reporting.
- Programme revisions.
- Gantt chart visualisation.

### 6.2 Variations and Change Management

The core cost module should record approved variations and their effect on the project budget. A more detailed change-management workflow is a later enhancement.

It could support:

- Change requests.
- Reason for the change.
- Description of proposed work.
- Cost implication.
- Time implication.
- Supporting drawings and documents.
- Approval status.
- Updated budget and programme after approval.

Unapproved variations should be distinguishable from approved changes.

### 6.3 Risk and Decision Register

The system could maintain a register of risks, pending decisions and issues that may affect the project.

Each record could include the description, potential impact, responsible person, required action, deadline and status.

### 6.4 Handover and Defects Liability

As construction approaches completion, the software could support:

- Snagging lists.
- Final inspections.
- Outstanding work.
- As-built drawings.
- Equipment manuals and warranties.
- Completion certificates.
- Handover documentation.
- Defects liability period tracking.

This would allow the platform to remain useful after the main construction works are completed.

---

## 7. Main System Workflows

The workflows below describe the intended process. The responsible users must be determined by each project's assignments and approval settings rather than by assuming that every project has the same roles.

### 7.1 Project Creation and Configuration Workflow

1. An authorised user creates a project.
2. The user enters the essential project information.
3. The user records available ownership, client and contracting information.
4. The user selects the project's management structure.
5. The user invites relevant project participants.
6. The user appoints the roles required for the project.
7. The user assigns essential responsibilities to appropriate individuals.
8. The user configures approval authority and notification routing.
9. The system identifies any required responsibilities that remain unassigned.
10. The project becomes available to authorised users.

A Project Manager or any other optional professional role shall not be required to complete project creation.

### 7.2 Material Procurement Workflow

1. A site user raises a material requisition.
2. The designated responsible person reviews and approves or rejects the request.
3. The authorised procurement person records the purchase order.
4. The supplier delivers the materials.
5. The designated receiving person records delivered and accepted quantities.
6. Discrepancies are recorded and assigned for resolution.
7. The supplier invoice is uploaded and linked to the purchase order and delivery records.
8. The invoice is reviewed and approved according to the project's financial controls.
9. Payment is recorded when made.
10. The system updates the delivery, inventory and financial records.

The designated users may differ between projects.

### 7.3 Quality Inspection Workflow

1. A contractor or subcontractor submits work for inspection.
2. The system notifies the designated inspector.
3. The inspector records the inspection results and photographs.
4. The work is approved, rejected or returned for correction.
5. If rejected, a defect record is created and assigned.
6. The responsible party submits corrective action evidence.
7. The designated inspector verifies the correction.
8. The defect is closed and the full history is retained.

The designated inspector must be an appropriately authorised person. The system must not assume that a Clerk of Works or Project Manager is available on every project.

### 7.4 Project Cost Workflow

1. The project BOQ and original budget are uploaded or recorded.
2. Purchase orders, labour claims, subcontractor claims and other commitments are recorded.
3. Invoices and measured work are submitted.
4. Costs are reviewed and approved by designated authorised persons.
5. Payments are recorded against the corresponding obligations.
6. Approved variations update the revised budget.
7. The system compares the budget, commitments, incurred costs, payments and forecast final cost.
8. Reports highlight emerging overruns and outstanding obligations.

### 7.5 Construction Progress Workflow

1. Activities are created and assigned to responsible parties.
2. The site team submits updates against the relevant activities.
3. Supporting quantities, photographs and notes are attached.
4. The designated authorised supervisor or engineer verifies the submission where required.
5. Verified quantities update the progress calculation.
6. Delays and incomplete activities are flagged.
7. The dashboard and progress reports reflect the latest verified records.

### 7.6 Role Appointment and Handover Workflow

1. An authorised user appoints a person to a project role or responsibility.
2. The system records the appointment, scope, authority and effective date.
3. Permissions and relevant notifications are configured.
4. The person performs assigned actions.
5. If the person leaves or changes roles, an authorised user initiates a handover.
6. Outstanding tasks and pending approvals are identified.
7. Responsibilities are reassigned to authorised individuals.
8. The system updates permissions and notification routing.
9. The previous appointment and action history remain available for audit.

---

## 8. Data Requirements

The system shall maintain linked records for the following entities:

| Entity | Purpose |
| --- | --- |
| Project | Core project information and configuration |
| Project management structure | Selected project management arrangement |
| User | Account and identity information |
| Project membership | User access to a particular project |
| Role definition | Available project roles and their general permissions |
| Role appointment | A user's appointment to a role on a project |
| Responsibility definition | Specific duties that may be assigned |
| Responsibility assignment | Person assigned to perform a project responsibility |
| Approval authority | Approval categories, limits and authorised approvers |
| Contractor / subcontractor | Organisation and assigned work |
| Supplier | Supplier information |
| Work package | Grouping of related construction activities |
| Activity | Planned and actual construction work |
| Progress update | Dated record of work completed |
| BOQ item | Budgeted quantity, rate and amount |
| Material requisition | Request for materials |
| Purchase order | Approved procurement commitment |
| Delivery | Materials received against an order |
| Inventory transaction | Stock receipt, issue, return or adjustment |
| Invoice | Supplier or subcontractor claim |
| Payment | Actual payment transaction or recorded payment |
| Cost record | Incurred cost and its financial classification |
| Variation | Proposed or approved change |
| Inspection | Formal quality verification record |
| Defect | Non-conformance and corrective action |
| Message / RFI | Project communication and formal queries |
| Document | File, version and approval status |
| Daily report | Site activity and condition record |
| Safety record | Incident, observation or safety inspection |
| Task | Assigned project action and its status |
| Notification | Event or action alert sent to a user |
| Audit event | History of important actions and changes |

Records should be linked using unique identifiers.

For example, an invoice should be traceable to the relevant supplier, purchase order, delivery records and payment transactions.

A role appointment should be traceable to the project, user, appointment period and assigned authority.

A responsibility assignment should be traceable to the person responsible, the duty assigned and any changes made.

The software should also support different measurement units, currencies and tax configurations where needed.

---

## 9. Non-Functional Requirements

These requirements define how the system should perform rather than which business functions it provides.

### 9.1 Platform and Accessibility

- **NFR-001:** The application should be accessible through a responsive web interface on computers, tablets and smartphones.
- **NFR-002:** The user interface should be simple enough for site personnel with varying levels of digital literacy.
- **NFR-003:** The initial release should prioritise a mobile-friendly experience for site updates, photographs and inspections.
- **NFR-004:** The interface should support clear navigation, searchable records and consistent terminology.

### 9.2 Performance

- **NFR-005:** Under normal operating conditions, common screens and actions should respond within an agreed performance target.
- **NFR-006:** The system should handle large numbers of project records and photographs without making routine operations impractical.
- **NFR-007:** Long-running report generation and file uploads should provide visible status feedback.

### 9.3 Connectivity

- **NFR-008:** The system should handle intermittent site connectivity gracefully.
- **NFR-009:** A later enhancement should allow users to capture selected information offline and synchronise it when connectivity is restored.
- **NFR-010:** The system shall prevent or flag conflicting updates during synchronisation.

### 9.4 Security and Privacy

- **NFR-011:** User accounts shall be authenticated before access to protected project information.
- **NFR-012:** Access shall be restricted according to project membership, assigned roles, responsibilities and permissions.
- **NFR-013:** Data shall be encrypted in transit and appropriately protected at rest.
- **NFR-014:** The system shall maintain audit records for sensitive actions, including financial approvals, role changes and amendments to approved records.
- **NFR-015:** The system shall support secure password recovery and appropriate session management.
- **NFR-016:** The system shall provide backup and recovery mechanisms.
- **NFR-017:** The design shall account for applicable Kenyan data protection requirements and any other laws relevant to the project's operating locations.

### 9.5 Reliability and Maintainability

- **NFR-018:** The system shall validate required fields and reject invalid or inconsistent data.
- **NFR-019:** Failed uploads or interrupted transactions should not silently produce incomplete records.
- **NFR-020:** The software shall be structured so that new modules can be added without requiring a complete redesign.
- **NFR-021:** Backup frequency, recovery objectives, availability targets and support arrangements shall be agreed before production deployment.

### 9.6 Role and Permission Integrity

- **NFR-022:** The system shall enforce project-specific permissions consistently across dashboards, records, reports, notifications and downloadable files.
- **NFR-023:** Changes to role appointments or responsibility assignments shall take effect according to their recorded effective dates.
- **NFR-024:** Removing a user's role or project access shall not erase records or actions previously performed by that user.
- **NFR-025:** The system shall prevent unauthorised users from granting themselves additional permissions or approval authority.
- **NFR-026:** The system shall retain an auditable history of changes to project management structures, role appointments, responsibilities and approval settings.

---

## 10. Core Business Rules

The following rules are fundamental to maintaining reliable project information.

- **BR-001: Traceability.** Important financial, material, quality and progress records shall be linked to their relevant project activities and supporting documents.
- **BR-002: Separation of duties.** Where appropriate, the person requesting a payment should not be the only person approving and confirming that payment.
- **BR-003: No silent alterations.** Approved records shall not be changed without an identifiable amendment history.
- **BR-004: Evidence-based progress.** A progress update shall not automatically become verified merely because a user submits it.
- **BR-005: Approval before closure.** Quality defects and formal actions shall only be closed through the configured verification process.
- **BR-006: Financial distinction.** Budget, commitments, incurred costs, invoices, payments and outstanding balances shall remain distinct concepts.
- **BR-007: Controlled variations.** Changes to project scope, budget or programme shall have an approval status and supporting history.
- **BR-008: Role-based visibility.** Users shall only access information permitted by their project membership and assigned permissions.
- **BR-009: Historical records.** Closed tasks, completed inspections, old drawings and previous financial transactions shall remain accessible to authorised users.
- **BR-010: Auditability.** The system shall identify who created, submitted, approved or amended important records, with dates and times.
- **BR-011: Optional role appointments.** The system shall not require every available professional or management role to be appointed to a project.
- **BR-012: Responsibility continuity.** The absence of a role shall not remove the need to assign its essential responsibilities.
- **BR-013: Independent responsibility assignment.** Responsibilities may be assigned independently of formal role appointments.
- **BR-014: No automatic role inheritance.** The system shall not automatically transfer the responsibilities of an absent Project Manager or other role to the Client, Main Contractor or another person.
- **BR-015: Configurable management structure.** Each project shall be able to select and subsequently change its management arrangement through authorised actions.
- **BR-016: Authority-based approvals.** Approval authority shall be based on configured permissions, contractual arrangements and delegated limits, not job title alone.
- **BR-017: Controlled appointment changes.** Role and responsibility changes shall preserve the history of previous appointments and actions.
- **BR-018: Pending action continuity.** Tasks and approvals shall remain traceable and shall be reassigned through a controlled process when a responsible person leaves or changes roles.
- **BR-019: No false approval.** An unassigned approval or absent approver shall not be treated as approval.
- **BR-020: Project-specific access.** A user's role or permissions on one project shall not automatically apply to another project.

---

## 11. Proposed Technology Approach

The specific technologies should be selected with the software development team based on cost, expertise, maintainability and expected scale.

A practical initial architecture could include:

- **Frontend:** A responsive web application, with a mobile application considered when justified.
- **Backend:** A server-side application providing business logic, validation, permissions and approval workflows.
- **Database:** A relational database for structured project, material, quality, financial, role and responsibility records.
- **File storage:** Secure storage for photographs, drawings, invoices and other uploaded documents.
- **Authentication:** Secure user login and project-level access management.
- **Notifications:** In-app and email notifications initially, with additional channels considered later.
- **Reporting:** Dashboards and downloadable reports generated from project data.

A modular monolithic application may be sufficient for the first release. A complex microservices architecture is unlikely to be necessary before the product's actual usage and scaling requirements are understood.

The architecture should allow later integration with accounting systems, mobile-money services, BIM tools and other construction software.

The role and permission model should be designed as a core system component rather than being hard-coded around a fixed list of mandatory project positions.

---

## 12. Suggested Development Phases

### Phase 1: Minimum Viable Product (MVP)

The first release should solve the most important problems without attempting to digitise every construction management activity.

Recommended modules:

1. User accounts, project membership and project permissions.
2. Project creation and configurable management structures.
3. Optional role appointments and basic responsibility assignment.
4. Project dashboard.
5. Daily progress reports and photographs.
6. Materials register, purchase orders and delivery records.
7. Quality inspections and defect tracking.
8. Project discussions and formal queries.
9. BOQ and basic budget tracking.
10. Invoice, payment and outstanding balance records.
11. Basic approval and notification routing.
12. PDF and Excel-compatible reports.
13. Basic audit history for important project actions.

MVP objective:

Allow a Client to open a project and reliably see its current progress, material status, quality issues and financial position without having to assemble information from several separate sources.

The MVP should be tested using different project management arrangements, including a project without a Project Manager.

### Phase 2: Cost and Programme Controls

Potential additions:

- Detailed activity scheduling and Gantt charts.
- More advanced cost forecasting.
- Labour attendance and payment tracking.
- Inventory reconciliation.
- Variation management.
- Advanced approval workflows by value or responsibility.
- Enhanced dashboards and performance reports.
- Offline site data capture.
- More detailed responsibility and handover controls.

### Phase 3: Advanced Construction Management

Potential additions:

- Mobile application.
- Electronic signatures and formal approval integrations.
- Accounting system integrations.
- Bank or mobile-money payment integrations.
- Drawing comparison and revision tools.
- BIM integration.
- AI-assisted report summaries and defect categorisation.
- Advanced forecasting and analytics.
- Portfolio-level project monitoring.

These phases should be refined after discussions with actual clients, contractors and site personnel.

---

## 13. Acceptance Criteria

The MVP shall be considered ready for initial user acceptance testing when the following conditions are met:

1. An authorised user can create a project and configure its basic details.
2. A project can be created without appointing a Project Manager.
3. The project administrator can select a Client-managed, Project Manager-managed, Main Contractor-coordinated or other management arrangement.
4. The system can invite users and assign different project roles.
5. A single user can hold more than one role within a project.
6. A responsibility can be assigned independently of a formal role appointment.
7. The system identifies important unassigned responsibilities.
8. Tasks and approvals are routed to the designated responsible persons.
9. The system does not automatically assign responsibilities to an absent Project Manager or another unappointed role.
10. A project administrator can change a role appointment or responsibility assignment.
11. Previous appointments and actions remain available in the audit history.
12. An authorised site user can submit a progress report with photographs.
13. The Client can view the report and identify when it was submitted.
14. A material requisition can be approved and linked to a purchase order.
15. Multiple deliveries can be recorded against one purchase order.
16. Delivered quantities and discrepancies can be tracked.
17. An invoice can be linked to a supplier and its supporting records.
18. Partial payments can be recorded and the outstanding invoice balance calculated correctly.
19. A quality defect can be raised, assigned, corrected and formally closed.
20. Project communication can be linked to a relevant activity or issue.
21. The BOQ and project cost records can be viewed in a financial summary.
22. Approved variations and amendments are reflected in the appropriate budget records.
23. Authorised users can generate and export relevant project reports.
24. Unauthorised users cannot access restricted project information.
25. Approval authority reflects configured permissions and limits.
26. Approved records retain a traceable history of changes and approvals.
27. The application can be used on a smartphone as well as a desktop computer.
28. Common error cases, such as duplicate submissions and invalid quantities, are handled appropriately.

---

## 14. Key Risks and Considerations

### 14.1 Data Accuracy

The system can only provide reliable information if users enter accurate records and required verification steps are followed.

**Mitigation:** Use validation rules, appropriate required fields, evidence attachments, approval workflows and audit trails.

### 14.2 Resistance to Adoption

Site personnel may see the application as additional paperwork if it duplicates existing processes.

**Mitigation:** Make routine tasks quick to complete, minimise repeated data entry and test workflows with actual site users.

### 14.3 Poor Internet Connectivity

Construction sites may have unreliable connectivity.

**Mitigation:** Optimise the application for low bandwidth and introduce offline capture for essential workflows.

### 14.4 Financial Disputes

The Client, Contractor and Subcontractors may disagree about whether an amount is due or whether work has been completed.

**Mitigation:** Maintain separate submitted, reviewed, approved and paid statuses, supported by evidence and recorded decisions.

### 14.5 Information Overload

A project may generate thousands of photographs, messages, transactions and documents.

**Mitigation:** Use structured records, searchable categories, filters, dashboards and responsibility-based notifications.

### 14.6 Scope Expansion

Attempting to build every possible feature immediately could make development expensive and delay launch.

**Mitigation:** Establish a clear MVP, validate it with users and introduce additional features based on demonstrated demand.

### 14.7 Incorrect Responsibility Allocation

A project may have important tasks or approvals assigned to the wrong person, or left unassigned.

**Mitigation:** Provide clear responsibility allocation, visible unassigned actions, configurable approval authority and controlled reassignment.

### 14.8 Excessive or Incorrect Permissions

A user may receive access or approval authority beyond their appointment.

**Mitigation:** Apply least-privilege access, project-specific permissions, approval limits and audit records for permission changes.

---

## 15. Success Metrics

The product should be evaluated against measurable outcomes, including:

- Percentage of required daily site reports submitted on time.
- Time taken to obtain a current project status.
- Percentage of material deliveries with complete supporting documentation.
- Accuracy of recorded material quantities and balances.
- Time taken to resolve quality defects.
- Number of overdue actions and approvals.
- Percentage of expenditure linked to supporting records.
- Accuracy of budget and cost forecasts.
- Number of active users and frequency of use.
- User satisfaction among clients, contractors and site personnel.
- Percentage of project responsibilities with an assigned responsible person.
- Number of overdue tasks or approvals caused by missing assignments.
- Successful use of the system across different project management structures.

These metrics should be measured during pilot projects to determine whether the software is delivering practical value.

---

## 16. Open Questions for Product Development

The following decisions must be made before the requirements can be finalised:

1. Will the software primarily serve individual homeowners, developers, construction companies or all three?
2. Will projects be managed by the Client's own team, an appointed Project Manager, a Main Contractor or another arrangement?
3. Will the software focus on residential construction initially, or also support commercial and infrastructure projects?
4. Will subcontractors and suppliers access the platform directly, or will site staff enter information on their behalf?
5. Which users will be authorised to approve quality inspections and payments?
6. How will responsibility assignments and approval authority be configured when a project does not have a Project Manager?
7. Will projects be allowed to create custom roles and responsibilities beyond the standard role catalogue?
8. How will the system handle responsibilities that have not been assigned?
9. How will overall progress be calculated: from quantities, programme activities, weighted work packages or a combination?
10. Should Clients see all financial information, or should access depend on the contract and their permissions?
11. Will the initial release support one currency or multiple currencies?
12. Should the software integrate with existing accounting or payment systems at launch?
13. Will it operate as a web application only or include a dedicated mobile application?
14. How will subscription fees or other revenue be structured?
15. Who owns the project records, and how will records be retained or exported when a project or subscription ends?

These decisions will influence the final requirements, architecture, development cost and commercial model.

---

## 17. Conclusion

MjengoLink is intended to become a central source of reliable project information throughout the construction process.

Its value will come from connecting construction progress, material records, quality inspections, communication and financial information rather than storing them as isolated features.

The platform must accommodate projects of different sizes and management arrangements. It should not impose a fixed organisational structure or require every professional role to be appointed.

Instead, it should allow project participants to appoint the roles they need, assign responsibilities to appropriate individuals, configure approval authority and maintain accountability throughout the project lifecycle.

The recommended approach is to begin with a focused MVP, test it on real construction projects and refine it using feedback from clients and site personnel.

The next stage should involve validating the open product decisions, designing the main user journeys and screens, refining the MVP scope and obtaining a development estimate based on the agreed requirements.

This FSD should be updated as those decisions are confirmed.

---

**MJENGOLINK**

*BUILD. CONNECT. DELIVER.*
