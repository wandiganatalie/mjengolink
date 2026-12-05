# MJENGOLINK – FUNCTIONAL SPECIFICATION DOCUMENT (FSD)

Construction Project Monitoring and Management Software

Document Version: 1.1 — Revised Initial Concept Draft

Project Name: MjengoLink

Document Status: Draft for discussion and development planning

Prepared for: Product concept development

## 1. Introduction

### 1.1 Purpose of the Document

This Functional Specifications Document defines the proposed functionality, user roles, workflows, data requirements and technical expectations for a construction project monitoring and management software application.

The document will serve as an initial guide for translating the concept into a working digital product. It is intended for use by the product owner, software developers, UI/UX designers, construction professionals and other stakeholders involved in developing the application.

### 1.2 Project Background

Construction projects involve several stakeholders, including clients, project managers, architects, engineers, contractors, subcontractors, suppliers and site supervisors.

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

The platform should make project information accessible without requiring the client to make repeated phone calls or physically visit the site to obtain routine updates.

### 1.4 Objectives

The software shall aim to:

1. Provide timely visibility into construction progress.

2. Centralise material orders, deliveries, usage, invoices and payments.

3. Maintain a documented record of quality inspections, defects and corrective actions.

4. Facilitate communication between clients, contractors and subcontractors.

5. Track labour requirements, attendance, payments and outstanding obligations.

6. Monitor the Bill of Quantities (BOQ), budget, commitments and actual expenditure.

7. Store construction photographs, drawings, reports and other project documents.

8. Create an auditable history of decisions, approvals and changes.

9. Generate reports that support project oversight and informed decision-making.

10. Reduce avoidable communication gaps, recordkeeping errors and financial surprises.

## 2. Scope of the Software

### 2.1 In-Scope Features (Full Product Scope)

The full MjengoLink product roadmap is expected to include the following capabilities. Their release timing will be staged across the MVP and subsequent development phases:

- Project creation and configuration.

- User registration, invitations and role-based permissions.

- Construction progress tracking.

- Materials and procurement management.

- Quality assurance and quality control (QA/QC).

- Project communication and issue tracking.

- labour and workforce management.

- BOQ, budget and expenditure tracking.

- Payments and financial obligations.

- Document and photograph management.

- Health, safety and environmental management (with expanded functionality introduced progressively).

- Notifications, approvals and reminders.

- Dashboards and reporting.

- Audit trails and activity history.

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

## 3. User Roles and Access Control

The application shall support multiple users within a project. Each user shall have permissions appropriate to their responsibilities.

### 3.1 Primary User Roles

#### A. Client / Project Owner

The client shall be able to:

- View project progress and financial summaries.

- Review materials ordered and delivered.

- Review quality inspections and site photographs.

- View labour summaries and payment obligations.

- Review and approve specified requests.

- Communicate with subcontractors and project management.

- View project documents and reports.

- Raise concerns and track their resolution.

The client should not automatically have access to every confidential record or be able to edit technical records without authorisation.

#### B. Project Manager

The project manager shall be able to:

- Coordinate overall project delivery and stakeholder activities.

- Create and manage project activities.

- Assign responsibilities and deadlines.

- Review project progress, costs and programme performance.

- Coordinate communication and resolve or escalate project issues.

- Review project reports and monitor outstanding actions.

- Coordinate approvals within the authority assigned to the role.

#### C. Main Contractor / Contractor

The main contractor shall be able to:

- Manage and coordinate construction activities and subcontractors.

- Submit progress updates, site records and supporting photographs.

- Manage material requisitions, procurement records and delivery coordination.

- Respond to quality observations and corrective actions.

- Submit work completion records, invoices and payment claims where authorised.

- Monitor site resources and report delays or constraints.

- Access relevant project instructions and approved documents.

#### D. Consultant

Consultants, including architects, engineers and other appointed professionals, shall be able to:

- Access relevant technical drawings and project documents.

- Review technical submissions and requests for information.

- Record professional observations and recommendations.

- Conduct or review inspections within their appointed scope.

- Review corrective actions and record approvals where authorised.

#### E. Clerk of Works / Site Supervisor

The site supervisor shall be able to:

- Record daily site progress.

- Upload dated site photographs.

- Record inspections and quality observations.

- Report defects and non-conformances.

- Verify material deliveries.

- Record quantities and site measurements.

- Track labour attendance and completed work.

- Raise requests for inspection or approval.

- Maintain daily site reports.

#### F. Subcontractor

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

#### G. Quantity Surveyor / Cost Controller

The quantity surveyor or cost controller shall be able to:

- Upload and manage BOQ items.

- Record measured work and quantities.

- Track variations and provisional sums.

- Compare budgeted costs with commitments and actual costs.

- Review invoices and payment applications.

- Prepare cost reports and forecasts.

#### H. Procurement Officer / Storekeeper

This user shall be able to:

- Record material requisitions.

- Manage purchase orders and supplier details.

- Record deliveries and goods received.

- Monitor stock balances and material issues.

- Upload delivery notes and invoices.

- Flag shortages, damaged goods and discrepancies.

#### I. Accountant / Finance Officer

This user shall be able to:

- Record invoices, payments and outstanding balances.

- Verify payment supporting documents.

- Maintain payment status records.

- Reconcile financial transactions.

- Generate expenditure and cash-flow reports.

### 3.2 Permissions

The system shall implement role-based access control.

Permissions shall distinguish between:

- Viewing records.

- Creating records.

- Editing records.

- Submitting records for approval.

- Approving or rejecting records.

- Recording payments.

- Managing users and project settings.

- Accessing confidential financial information.

Approved financial or quality records should not be silently overwritten. Corrections should create a new version or an amendment in the audit history.

## 4. Functional Requirements

### 4.1 Module A: Project Dashboard and Overview

Purpose: Provide a central view of the project's current status.

Functional requirements

FR-001: The system shall allow authorised users to create a project with a name, location, client, contractor, start date, target completion date and project description.

FR-002: Each project shall have its own dashboard, records, users and permissions.

FR-003: The dashboard shall display:

- Overall project progress.

- Planned versus actual progress.

- Project start date and expected completion date.

- Current project budget.

- Actual expenditure to date.

- Outstanding commitments and payments.

- Upcoming activities and milestones.

- Materials awaiting delivery.

- Outstanding quality issues.

- Pending approvals.

- Overdue tasks and actions.

FR-004: Users shall be able to filter information by date, work package, building, floor, zone or subcontractor where applicable.

FR-005: The system shall display the date and time of the most recent update.

FR-006: The dashboard shall distinguish verified information from unverified submissions.

FR-007: The system shall provide a chronological project activity feed showing important events, submissions, approvals and changes.

Example

A client opens the application and sees that the project is 42% complete, several material deliveries are outstanding, two quality issues require attention, and three payment requests are awaiting approval.

The dashboard should allow the client to open each item and inspect the supporting details.

Note: Progress percentages must be based on a defined calculation method, not simply on the number of photographs uploaded or tasks marked complete.

### 4.2 Module B: Construction Progress Monitoring

Purpose: Record what has been completed, what is in progress and what remains.

Functional requirements

FR-008: The system shall allow a project to be divided into phases, work packages, buildings, floors, zones and individual activities.

FR-009: Each activity shall contain a description, responsible party, planned start date, planned completion date and current status.

FR-010: Activities shall support the following statuses:

- Not started.

- In progress.

- Awaiting inspection.

- Awaiting approval.

- Completed.

- Delayed.

- On hold.

FR-011: Authorised users shall submit progress updates against specific activities.

FR-012: Progress updates shall support photographs, notes, measured quantities and supporting documents.

FR-013: The system shall record the submitting user, date and time of each update.

FR-014: The system shall allow users to compare planned dates with actual dates.

FR-015: The system shall flag overdue activities and milestones.

FR-016: The system shall maintain a history of progress updates.

FR-017: Where quantities can be measured, progress should be calculated from verified completed quantities against the total planned quantity.

Example

Activity: Reinforcement fixing — Fourth-floor slab.

- Planned quantity: 8,000 kg.

- Previously verified quantity: 4,500 kg.

- Newly inspected quantity: 1,500 kg.

- Cumulative verified quantity: 6,000 kg.

- Quantity-based progress: 75%.

The software should retain the inspection and approval records supporting the verified quantity.

### 4.3 Module C: Materials and Procurement Management

Purpose: Track the movement and financial status of materials from requisition through delivery, storage, use and payment.

Functional requirements

FR-018: The system shall maintain a material register containing material description, specification, unit of measurement and relevant work package.

FR-019: Each material request shall include:

- Requisition number.

- Requesting user.

- Date requested.

- Material description and specification.

- Quantity requested.

- Required delivery date.

- Intended use or work package.

- Approval status.

FR-020: The system shall record purchase orders, including supplier, order date, quantities, unit rates, taxes where applicable, delivery terms and total value.

FR-021: The system shall allow multiple deliveries against one purchase order.

FR-022: Each delivery record shall include:

- Delivery date and time.

- Supplier.

- Purchase order reference.

- Delivery note number.

- Material description.

- Quantity ordered.

- Quantity delivered.

- Quantity accepted.

- Quantity rejected or damaged.

- Receiving officer.

- Supporting photographs and documents.

FR-023: The system shall identify shortages, excess deliveries and damaged materials.

FR-024: The system shall track material quantities received, issued, returned and remaining in stock where inventory tracking is enabled.

FR-025: The system shall record supplier invoices and amounts due.

FR-026: The system shall track payments made against invoices and calculate outstanding balances.

FR-027: The system shall flag overdue deliveries and unpaid invoices.

FR-028: The system shall allow users to search and filter material records by supplier, material type, date, purchase order and payment status.

FR-029: The system shall support material reconciliation between ordered quantities, accepted deliveries, quantities issued to works and remaining stock.

FR-030: The system shall retain delivery notes, invoices, inspection records and payment references as linked documents.

Example material record

| Field | Example |
| --- | --- |
| Material | Y12 reinforcement bars |
| Supplier | Supplier A |
| Quantity ordered | 5,000 kg |
| Quantity delivered | 3,000 kg |
| Quantity accepted | 2,950 kg |
| Quantity rejected | 50 kg |
| Purchase order value | KSh 650,000 |
| Invoice value | KSh 390,000 |
| Amount paid | KSh 200,000 |
| Invoice balance | KSh 190,000 |
| Delivery status | Partially delivered |
| Payment status | Partially paid |

The figures are illustrative.

The system should distinguish between the purchase order value, invoice value, amount paid and outstanding invoice balance. These values may differ because of partial deliveries, price adjustments or rejected goods.

### 4.4 Module D: Quality Assurance and Quality Control

Purpose: Create a traceable record of inspections, workmanship, defects and corrective actions.

Functional requirements

FR-031: The system shall allow users to create quality inspection requests linked to a particular activity, location and work package.

FR-032: Each inspection shall include:

- Inspection reference number.

- Date and time.

- Location, floor or zone.

- Activity being inspected.

- Applicable drawing, specification or standard.

- Inspection checklist.

- Inspector.

- Inspection result.

- Comments and observations.

- Photographs and supporting documents.

FR-033: The system shall support photographic documentation at different stages of construction:

1. Before the work.

2. During execution.

3. After completion.

4. After correction of a defect, where applicable.

FR-034: Each photograph shall be linked to the relevant project, location, activity and submission.

FR-035: The system shall allow authorised users to raise a defect or non-conformance report.

FR-036: Each defect record shall contain:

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

FR-037: The responsible subcontractor shall be notified of assigned defects and required corrective actions.

FR-038: The system shall allow corrective actions to be submitted for verification.

FR-039: A defect shall not be marked as closed until the designated authorised user verifies the corrective action.

FR-040: The system shall maintain a complete history of inspection results, rejected work, corrective actions and approvals.

FR-041: The system shall support configurable checklists for activities such as reinforcement fixing, formwork, concrete casting, masonry, waterproofing and finishing.

FR-042: The system shall support inspection hold points, where specified work cannot be marked as approved until the required inspection is completed.

Example: Concrete slab inspection

For a slab casting activity, the checklist might include:

- Reinforcement diameter and spacing.

- Reinforcement cover.

- Bar laps and anchorage.

- Formwork dimensions and stability.

- Embedded services and openings.

- Levels and slab thickness.

- Approval status before concrete placement.

- Concrete delivery and test records, where applicable.

The responsible engineer or inspector shall determine the applicable technical requirements. The software will record the checks and their results; it will not independently certify that the structure is safe.

### 4.5 Module E: Communication and Coordination

Purpose: Keep project-related communication organised, searchable and linked to the relevant construction activity.

Functional requirements

FR-043: The system shall provide project-wide communication channels for authorised users.

FR-044: The system shall allow communication within specific work packages, activities, quality inspections and material orders.

FR-045: Users shall be able to create group discussions involving the client, contractor, relevant subcontractors and consultants.

FR-046: Users shall be able to send text messages, photographs, documents and references to project records.

FR-047: The system shall allow users to mention or assign a specific person or organisation in a discussion.

FR-048: Users shall be able to raise a formal request for information (RFI), site query or clarification request.

FR-049: Each formal query shall have a reference number, date raised, responsible respondent, due date, response and status.

FR-050: The system shall support the following query statuses:

- Open.

- Assigned.

- Awaiting response.

- Responded to.

- Resolved.

- Closed.

FR-051: Important instructions and decisions shall be capable of being recorded as formal project records rather than remaining solely in a chat conversation.

FR-052: The system shall maintain searchable communication history and timestamps.

FR-053: Where a formal approval is required, a chat message alone shall not automatically constitute approval unless it is submitted and recorded through the appropriate approval workflow.

Example

The site supervisor uploads a photograph showing a discrepancy in reinforcement spacing.

The structural engineer, contractor and relevant subcontractor are included in the discussion. The engineer provides clarification, the subcontractor acknowledges the instruction, and the supervisor uploads a follow-up photograph after the correction.

All the records remain linked to the same issue.

### 4.6 Module F: Labour and Workforce Management

Purpose: Monitor workforce deployment, labour costs and payment obligations.

Functional requirements

FR-054: The system shall allow authorised users to register subcontractors, labour teams and individual workers where necessary.

FR-055: The system shall support labour categories, such as steel fixers, carpenters, masons, electricians and general labourers.

FR-056: The system shall record daily attendance or workforce numbers against a date, activity and subcontractor.

FR-057: Attendance records shall identify the recording user and support correction through an auditable process.

FR-058: The system shall allow users to record labour rates based on the agreed payment arrangement, such as daily rates, piecework or a lump-sum work package.

FR-059: The system shall record labour estimates, approved amounts, amounts paid and outstanding balances.

FR-060: The system shall distinguish between estimated labour cost, incurred labour cost and paid labour cost.

FR-061: The system shall allow labour payment records to be linked to attendance, measured work, payment applications or other supporting records.

FR-062: The system shall flag overdue labour payments and discrepancies between approved and requested amounts.

FR-063: The system shall generate labour summaries by date, subcontractor, trade and work package.

Example

| Item | Amount |
| --- | --- |
| Estimated labour cost | KSh 180,000 |
| Approved labour claim | KSh 165,000 |
| Amount paid | KSh 100,000 |
| Outstanding approved balance | KSh 65,000 |

The system shall not treat an estimate as an approved liability or treat attendance alone as proof that a payment is due.

### 4.7 Module G: BOQ, Budget and Cost Management

Purpose: Provide financial visibility from the original project estimate through ongoing expenditure and final cost.

Functional requirements

FR-064: The system shall allow authorised users to upload a BOQ or enter BOQ items manually.

FR-065: Each BOQ item shall include, where applicable:

- Item number.

- Description.

- Unit of measurement.

- Estimated quantity.

- Unit rate.

- Total budgeted amount.

- Trade or work package.

- Relevant notes.

FR-066: The system shall calculate the BOQ amount using quantity multiplied by unit rate, subject to applicable adjustments and rounding rules.

FR-067: The system shall support budget summaries by project, trade and work package.

FR-068: The system shall record expenditure against the relevant cost category and work package.

FR-069: The system shall distinguish between:

- Original budget.

- Approved revised budget.

- Purchase commitments.

- Incurred costs.

- Invoices received.

- Payments made.

- Outstanding approved amounts.

- Forecast final cost.

FR-070: The system shall allow approved variations to be recorded with descriptions, cost implications, supporting documents and approval history.

FR-071: The system shall compare budgeted costs with actual and forecast costs.

FR-072: The system shall flag cost overruns and forecast budget exceedances.

FR-073: The system shall prevent duplicate counting of a cost across linked records. For example, recording an invoice against a purchase order shall not create a second independent expense for the same transaction.

FR-074: The system shall provide a project cost summary and transaction-level breakdown.

FR-075: The system shall support relevant taxes, discounts, retention and other adjustments where configured.

Example budget summary

| Cost category | Original budget | Actual cost to date | Forecast final cost |
| --- | --- | --- | --- |
| Materials | KSh 8,000,000 | KSh 3,200,000 | KSh 8,400,000 |
| Labour | KSh 3,000,000 | KSh 1,400,000 | KSh 3,100,000 |
| Subcontract works | KSh 5,000,000 | KSh 2,100,000 | KSh 5,200,000 |
| Plant and equipment | KSh 1,000,000 | KSh 350,000 | KSh 950,000 |
| Total | KSh 17,000,000 | KSh 7,050,000 | KSh 17,650,000 |

The figures are illustrative. The cost model must define how taxes, retention, variations, advances, accruals and commitments are handled before implementation.

### 4.8 Module H: Invoices, Payments and Financial Approvals

Purpose: Maintain a clear record of what has been requested, approved, paid and remains outstanding.

Functional requirements

FR-076: The system shall support payment records for suppliers, subcontractors, labour and other project expenses.

FR-077: Each payment request shall include the payee, amount, purpose, related purchase order or work package, supporting documents and requesting user.

FR-078: The system shall support configurable approval workflows based on the type and value of the transaction.

FR-079: The system shall support payment statuses including:

- Draft.

- Submitted.

- Under review.

- Approved.

- Rejected.

- Partially paid.

- Paid.

- Cancelled.

FR-080: The system shall record payment dates, payment methods, transaction references and amounts paid.

FR-081: The system shall calculate the remaining balance of an approved invoice or payment obligation.

FR-082: The system shall flag overdue approved payments.

FR-083: The system shall distinguish between approval of a payment and confirmation that the money was actually paid.

FR-084: The system shall retain the identity of users who requested, reviewed, approved and recorded each transaction.

FR-085: The system shall provide a financial audit trail and downloadable payment reports.

Important limitation: In the initial release, the software may record payments and their references without moving money. Actual bank or mobile-money transfers can be considered for a later release.

### 4.9 Module I: Documents and Drawing Management

Purpose: Ensure project stakeholders can access the correct documents and identify superseded versions.

Functional requirements

FR-086: The system shall provide a central document repository for each project.

FR-087: Users shall be able to upload drawings, specifications, contracts, BOQs, permits, inspection reports, delivery notes, invoices and meeting minutes.

FR-088: Documents shall be categorised by document type, project, work package, location and date.

FR-089: The system shall support document versioning and retain previous versions.

FR-090: The system shall identify the current approved drawing or document where approval status is recorded.

FR-091: The system shall notify relevant users when a new approved version replaces an earlier version.

FR-092: The system shall maintain a record of document uploads, revisions and approvals.

FR-093: The system shall support access restrictions for confidential documents.

### 4.10 Module J: Daily Site Reports

Purpose: Create a consistent daily record of site activities and conditions.

Functional requirements

FR-094: The site supervisor shall be able to prepare a daily site report.

FR-095: The report shall capture:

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

FR-096: The report shall be submitted for review or approval according to project settings.

FR-097: The system shall retain submitted reports and any subsequent amendments.

FR-098: The system shall allow authorised users to export daily, weekly and monthly site reports.

### 4.11 Module K: Health, Safety and Environmental Management

Purpose: Provide a structured record of site safety activities and environmental observations.

Functional requirements

FR-099: The system shall allow authorised users to record site safety observations, incidents and near misses.

FR-100: Records shall include the location, date, description, persons responsible for follow-up, corrective action and closure status.

FR-101: The system shall support risk assessments, toolbox talks, safety inspections and permit-to-work records.

FR-102: The system shall allow photographs and supporting documents to be attached to safety records.

FR-103: The system shall track outstanding safety actions and overdue corrective measures.

FR-104: The system shall maintain incident and inspection histories.

This module should initially focus on documentation and follow-up. It must not imply that using the application automatically makes a site compliant with applicable safety laws or removes the need for competent supervision.

### 4.12 Module L: Notifications and Reminders

Purpose: Ensure relevant users receive timely updates about project events requiring their attention.

Functional requirements

FR-105: The system shall generate notifications for relevant events, including:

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

FR-106: Notifications shall be targeted according to user roles, project membership and assigned responsibilities.

FR-107: Users shall be able to configure notification preferences where permitted.

FR-108: The system shall maintain a notification history.

FR-109: The system shall support in-app notifications and email notifications. SMS or messaging platform integration may be considered later.

FR-110: The system shall allow users to mark notifications as read and navigate to the relevant project record.

### 4.13 Module M: Reports and Analytics

Purpose: Convert project records into useful information for decision-making.

Functional requirements

FR-111: The system shall generate reports on:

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

FR-112: Reports shall support filtering by date, work package, supplier, subcontractor and other relevant fields.

FR-113: Users shall be able to export reports to PDF and Excel-compatible formats.

FR-114: Reports shall display the reporting period, generation date and relevant project information.

FR-115: Financial reports shall distinguish actual payments from incurred costs and outstanding commitments.

FR-116: Progress reports shall identify whether quantities and completion percentages are submitted, verified or approved.

## 5. Additional Recommended Modules

The following features would strengthen the product beyond the initial modules.

### 5.1 Project Programme and Scheduling

Basic project start and completion dates, milestones and planned-versus-actual progress are included in the core dashboard and MVP scope. Advanced scheduling is a later enhancement. A detailed scheduling module could include:

- Work breakdown structure.

- Activity dependencies.

- Baseline programme.

- Planned and actual dates.

- Milestone tracking.

- Delay reporting.

- Programme revisions.

- Gantt chart visualisation.

This would allow the client to understand not only how much work has been completed, but whether the project is on schedule.

### 5.2 Variations and Change Management

The core cost module should record approved variations and their effect on the project budget. A more detailed change-management workflow is a later enhancement. It could support:

- Change requests.

- Reason for the change.

- Description of the proposed work.

- Cost implication.

- Time implication.

- Supporting drawings and documents.

- Approval status.

- Updated budget and programme after approval.

Unapproved variations should be distinguishable from approved changes.

### 5.3 Risk and Decision Register

The system could maintain a register of risks, pending decisions and issues that may affect the project.

Each record could include the description, potential impact, responsible person, required action, deadline and status.

### 5.4 Handover and Defects Liability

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

## 6. Main System Workflows

### 6.1 Material Procurement Workflow

1. A site user raises a material requisition.

2. The responsible person reviews and approves or rejects the request.

3. Procurement records the purchase order.

4. The supplier delivers the materials.

5. The receiving officer records delivered and accepted quantities.

6. Discrepancies are recorded and assigned for resolution.

7. The supplier invoice is uploaded and linked to the purchase order and delivery records.

8. The invoice is reviewed and approved according to the project's financial controls.

9. Payment is recorded when made.

10. The system updates the delivery, inventory and financial records.

### 6.2 Quality Inspection Workflow

1. A contractor or subcontractor submits work for inspection.

2. The system notifies the designated inspector.

3. The inspector records the inspection results and photographs.

4. The work is approved, rejected or returned for correction.

5. If rejected, a defect record is created and assigned.

6. The responsible party submits corrective action evidence.

7. The inspector verifies the correction.

8. The defect is closed and the full history is retained.

### 6.3 Project Cost Workflow

1. The project BOQ and original budget are uploaded.

2. Purchase orders, labour claims, subcontractor claims and other commitments are recorded.

3. Invoices and measured work are submitted.

4. Costs are reviewed and approved.

5. Payments are recorded against the corresponding obligations.

6. Approved variations update the revised budget.

7. The system compares the budget, commitments, incurred costs, payments and forecast final cost.

8. Reports highlight emerging overruns and outstanding obligations.

### 6.4 Construction Progress Workflow

1. Activities are created and assigned to responsible parties.

2. The site team submits updates against the relevant activities.

3. Supporting quantities, photographs and notes are attached.

4. The authorised supervisor or engineer verifies the submission where required.

5. Verified quantities update the progress calculation.

6. Delays and incomplete activities are flagged.

7. The dashboard and progress reports reflect the latest verified records.

## 7. Data Requirements

The system shall maintain linked records for the following entities:

| Entity | Purpose |
| --- | --- |
| Project | Core project information and configuration |
| User | Account and identity information |
| Project membership | User role and access permissions per project |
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
| Audit event | History of important actions and changes |

Records should be linked using unique identifiers. For example, an invoice should be traceable to the relevant supplier, purchase order, delivery records and payment transactions.

The software should also support different measurement units, currencies and tax configurations where needed.

## 8. Non-Functional Requirements

These requirements define how the system should perform, rather than which business functions it provides.

### 8.1 Platform and Accessibility

NFR-001: The application should be accessible through a responsive web interface on computers, tablets and smartphones.

NFR-002: The user interface should be simple enough for site personnel with varying levels of digital literacy.

NFR-003: The initial release should prioritise a mobile-friendly experience for site updates, photographs and inspections.

NFR-004: The interface should support clear navigation, searchable records and consistent terminology.

### 8.2 Performance

NFR-005: Under normal operating conditions, common screens and actions should respond within an agreed performance target.

NFR-006: The system should handle large numbers of project records and photographs without making routine operations impractical.

NFR-007: Long-running report generation and file uploads should provide visible status feedback.

### 8.3 Connectivity

NFR-008: The system should handle intermittent site connectivity gracefully.

NFR-009: A later enhancement should allow users to capture selected information offline and synchronise it when connectivity is restored.

NFR-010: The system shall prevent or flag conflicting updates during synchronisation.

### 8.4 Security and Privacy

NFR-011: User accounts shall be authenticated before access to protected project information.

NFR-012: Access shall be restricted according to project membership and assigned permissions.

NFR-013: Data shall be encrypted in transit and appropriately protected at rest.

NFR-014: The system shall maintain audit records for sensitive actions, including financial approvals and changes to approved records.

NFR-015: The system shall support secure password recovery and appropriate session management.

NFR-016: The system shall provide backup and recovery mechanisms.

NFR-017: The design shall account for applicable Kenyan data protection requirements and any other laws relevant to the project's operating locations.

### 8.5 Reliability and Maintainability

NFR-018: The system shall validate required fields and reject invalid or inconsistent data.

NFR-019: Failed uploads or interrupted transactions should not silently produce incomplete records.

NFR-020: The software shall be structured so that new modules can be added without requiring a complete redesign.

NFR-021: Backup frequency, recovery objectives, availability targets and support arrangements shall be agreed before production deployment.

## 9. Core Business Rules

The following rules are fundamental to maintaining reliable project information.

BR-001: Traceability. Important financial, material, quality and progress records shall be linked to their relevant project activities and supporting documents.

BR-002: Separation of duties. Where appropriate, the person requesting a payment should not be the only person approving and confirming that payment.

BR-003: No silent alterations. Approved records shall not be changed without an identifiable amendment history.

BR-004: Evidence-based progress. A progress update shall not automatically become verified merely because a user submits it.

BR-005: Approval before closure. Quality defects and formal actions shall only be closed through the configured verification process.

BR-006: Financial distinction. Budget, commitments, incurred costs, invoices, payments and outstanding balances shall remain distinct concepts.

BR-007: Controlled variations. Changes to the project scope, budget or programme shall have an approval status and supporting history.

BR-008: Role-based visibility. Users shall only access information permitted by their role and project membership.

BR-009: Historical records. Closed tasks, completed inspections, old drawings and previous financial transactions shall remain accessible to authorised users.

BR-010: Auditability. The system shall identify who created, submitted, approved or amended important records, with dates and times.

## 10. Proposed Technology Approach

The specific technologies should be selected with the software development team based on cost, expertise, maintainability and expected scale.

A practical initial architecture could include:

- Frontend: A responsive web application, with a mobile application considered when justified.

- Backend: A server-side application providing business logic, validation, permissions and approval workflows.

- Database: A relational database for structured project, material, quality and financial records.

- File storage: Secure storage for photographs, drawings, invoices and other uploaded documents.

- Authentication: Secure user login and project-level access management.

- Notifications: In-app and email notifications initially, with additional channels considered later.

- Reporting: Dashboards and downloadable reports generated from verified project data.

A modular monolithic application may be sufficient for the first release. A complex microservices architecture is unlikely to be necessary before the product's actual usage and scaling requirements are understood.

The architecture should allow later integration with accounting systems, mobile-money services, BIM tools and other construction software.

## 11. Suggested Development Phases

Phase 1: Minimum Viable Product (MVP)

The first release should solve the most important problems without attempting to digitise every construction management activity.

Recommended modules:

1. User accounts and project permissions.

2. Project dashboard.

3. Daily progress reports and photographs.

4. Materials register, purchase orders and delivery records.

5. Quality inspections and defect tracking.

6. Project discussions and formal queries.

7. BOQ and basic budget tracking.

8. Invoice, payment and outstanding balance records.

9. Basic notifications.

10. PDF and Excel-compatible reports.

MVP objective: Allow a client to open a project and reliably see its current progress, material status, quality issues and financial position without having to assemble information from several separate sources.

Phase 2: Cost and Programme Controls

Potential additions:

- Detailed activity scheduling and Gantt charts.

- More advanced cost forecasting.

- Labour attendance and payment tracking.

- Inventory reconciliation.

- Variation management.

- Approval workflows by value or responsibility.

- Enhanced dashboards and performance reports.

- Offline site data capture.

Phase 3: Advanced Construction Management

Potential additions:

- Mobile application.

- Electronic signatures and formal approval integrations.

- Accounting system integrations.

- Bank or mobile-money payment integrations.

- Drawing comparison and revision tools.

- BIM integration.

- AI-assisted report summaries and defect categorisation.

- Advanced forecasting and analytics.

These phases should be refined after discussions with actual clients, contractors and site personnel.

## 12. Acceptance Criteria

The MVP shall be considered ready for initial user acceptance testing when the following conditions are met.

1. A project administrator can create a project and invite users with different roles.

2. An authorised site user can submit a progress report with photographs.

3. The client can view the report and identify when it was submitted.

4. A material requisition can be approved and linked to a purchase order.

5. Multiple deliveries can be recorded against one purchase order.

6. Delivered quantities and discrepancies can be tracked.

7. An invoice can be linked to a supplier and its supporting records.

8. Partial payments can be recorded and the outstanding invoice balance calculated correctly.

9. A quality defect can be raised, assigned, corrected and formally closed.

10. Project communication can be linked to a relevant activity or issue.

11. The BOQ and project cost records can be viewed in a financial summary.

12. Approved variations and amendments are reflected in the appropriate budget records.

13. Authorised users can generate and export relevant project reports.

14. Unauthorised users cannot access restricted project information.

15. Approved records retain a traceable history of changes and approvals.

16. The application can be used on a smartphone as well as a desktop computer.

17. Common error cases, such as duplicate submissions and invalid quantities, are handled appropriately.

## 13. Key Risks and Considerations

### 13.1 Data Accuracy

The system can only provide reliable information if users enter accurate records and required verification steps are followed.

Mitigation: Use validation rules, mandatory fields, evidence attachments, approval workflows and audit trails.

### 13.2 Resistance to Adoption

Site personnel may see the application as additional paperwork if it duplicates existing processes.

Mitigation: Make routine tasks quick to complete, minimise repeated data entry and test the workflows with actual site users.

### 13.3 Poor Internet Connectivity

Construction sites may have unreliable connectivity.

Mitigation: Optimise the application for low bandwidth and introduce offline capture for essential workflows.

### 13.4 Financial Disputes

The client, contractor and subcontractors may disagree about whether an amount is due or whether work has been completed.

Mitigation: Maintain separate submitted, reviewed, approved and paid statuses, supported by evidence and recorded decisions.

### 13.5 Information Overload

A project may generate thousands of photographs, messages, transactions and documents.

Mitigation: Use structured records, searchable categories, filters, dashboards and role-specific notifications.

### 13.6 Scope Expansion

Attempting to build every possible feature immediately could make development expensive and delay launch.

Mitigation: Establish a clear MVP, validate it with users and introduce additional features based on demonstrated demand.

## 14. Success Metrics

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

These metrics should be measured during pilot projects to determine whether the software is delivering practical value.

## 15. Open Questions for Product Development

The following decisions must be made before the requirements can be finalised:

## 1. Will the software primarily serve individual homeowners, developers, construction companies or all three?

## 2. Will projects be managed by the client's own team, an appointed project manager or a main contractor?

## 3. Will the software focus on residential construction initially, or also support commercial and infrastructure projects?

## 4. Will subcontractors and suppliers access the platform directly, or will site staff enter information on their behalf?

## 5. Which users will be authorised to approve quality inspections and payments?

## 6. Will the system calculate overall progress from quantities, programme activities, weighted work packages or a combination?

## 7. Should clients see all financial information, or should access depend on the contract and their permissions?

## 8. Will the initial release support one currency or multiple currencies?

## 9. Should the software integrate with existing accounting or payment systems at launch?

## 10. Will it operate as a web application only or include a dedicated mobile application?

## 11. How will subscription fees or other revenue be structured?

## 12. Who owns the project records, and how will records be retained or exported when a project or subscription ends?

These decisions will influence the final requirements, architecture, development cost and commercial model.

## 16. Conclusion

The proposed application is intended to become a central source of reliable project information throughout the construction process.

Its value will come from connecting construction progress, material records, quality inspections, communication and financial information rather than storing them as isolated features.

The recommended approach is to begin with a focused MVP, test it on a real construction project and refine it using feedback from clients and site personnel.

The next stage should involve validating the open product decisions, designing the main user journeys and screens, refining the MVP scope and obtaining a development estimate based on the agreed requirements. This FSD should be updated as those decisions are confirmed.

