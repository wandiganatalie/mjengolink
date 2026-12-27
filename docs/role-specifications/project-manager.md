# Project Manager Role Specification

**Product:** MjengoLink  
**Document type:** Role Specification  
**Version:** 1.0  
**Status:** Draft for product development

---

## 1. Role Overview

### 1.1 Role Definition

The Project Manager is a person appointed by the Client or another authorised project authority to coordinate and manage the planning, execution, monitoring and control of a construction project.

The Project Manager acts as a central coordination point between the Client, Main Contractor, consultants, subcontractors, suppliers and other project stakeholders.

The role is responsible for helping ensure that project activities are coordinated in line with the agreed scope, programme, budget, quality requirements, contractual arrangements and project objectives.

### 1.2 Optional Appointment

The Project Manager is an **optional project role in MjengoLink**. Not every construction project requires a separately appointed Project Manager.

Smaller projects may be managed directly by the Client, coordinated by the Main Contractor, or operated under another agreed management arrangement.

MjengoLink must therefore distinguish between:

- A project role: a defined set of responsibilities and permissions.
- A responsibility: a specific activity or decision that must be handled.
- An assigned person: the individual authorised to perform that responsibility.

A project must not be considered incomplete merely because it has no appointed Project Manager.

However, essential project responsibilities must still be assigned to appropriate people. The absence of a Project Manager must not leave important activities without an accountable person.

### 1.3 Purpose of the Role

When appointed, the Project Manager provides structured coordination and oversight across the project.

The role aims to:

- Coordinate the different parties involved in the project.
- Monitor progress against the approved programme.
- Support control of project costs and resources.
- Coordinate quality assurance and quality control processes.
- Monitor procurement, materials and deliveries.
- Facilitate timely decisions and approvals.
- Identify risks, delays and issues.
- Maintain clear communication and accountability.
- Provide the Client with reliable project information.

### 1.4 Role Boundaries

The Project Manager's authority must be based on the appointment, contract and permissions configured for the project.

Being assigned the Project Manager role must not automatically give a person authority to:

- Approve every payment or certify an invoice.
- Approve all technical designs or engineering changes.
- Sign off every inspection or quality-control activity.
- Authorise variations beyond their delegated authority.
- Change contractual obligations unilaterally.
- Override the professional judgement of appointed consultants.
- Perform duties reserved for another appointed professional.

---

## 2. Project Management Structure

### 2.1 Project Setup

During project creation or initial configuration, MjengoLink should allow the authorised project creator to select the project's management arrangement.

The available arrangements should include:

**A. Client-managed project**

The Client manages the project directly without appointing a separate Project Manager. The Client may assign individual coordination and management responsibilities to other project participants.

**B. Project Manager-managed project**

The Client or authorised appointing party appoints a Project Manager to coordinate the project within the authority granted to that person.

**C. Main Contractor-coordinated project**

The Main Contractor coordinates day-to-day project activities under the agreed contractual and management arrangements. A separate Project Manager may not be appointed.

**D. Other management arrangement**

The project uses another agreed structure. The authorised project administrator should be able to describe the arrangement and assign responsibilities accordingly.

### 2.2 Configurable Structure

The selected management structure should guide project setup, responsibility allocation, access permissions and notification routing.

It must not permanently lock the project into one arrangement.

An authorised user should be able to change the structure when circumstances change, subject to the project's permission and approval rules.

### 2.3 No Mandatory Project Manager

MjengoLink must not:

- Require a Project Manager to be selected before a project can be created.
- Treat the absence of a Project Manager as an incomplete project setup.
- Automatically assign all project coordination responsibilities to the Client when no Project Manager exists.
- Automatically assign all project coordination responsibilities to the Main Contractor when no Project Manager exists.
- Route all approvals, tasks and notifications to a Project Manager by default.
- Display a missing Project Manager as an error where the project has an agreed alternative management structure.

### 2.4 Responsibility Allocation

The system should allow individual responsibilities to be assigned independently of the overall management structure.

For example:

- Programme updates may be assigned to the Main Contractor.
- Budget monitoring may be assigned to the Client or Quantity Surveyor.
- Technical approvals may be assigned to the relevant consultant.
- Quality inspections may be assigned to the Clerk of Works or appointed consultant.
- Procurement coordination may be assigned to a Procurement Officer or another authorised person.

These are examples, not automatic assignments. The actual allocation must be configured for each project.

---

## 3. Appointment and Role Assignment

### 3.1 Appointment

Where a Project Manager is required, an authorised project user should be able to appoint one or more individuals to the role.

The appointment record should capture:

- Project Manager's name and account.
- Organisation or company represented.
- Appointment date.
- Effective date of appointment.
- Scope of responsibility.
- Delegated authority.
- Approval limits, where applicable.
- Appointment status.
- Supporting appointment documents, where required.

### 3.2 Multiple Project Managers

MjengoLink should support more than one Project Manager where the project requires it.

For example, a large or complex project may have a lead Project Manager and additional Project Managers responsible for particular sections, packages or workstreams.

The system should allow the project to identify a lead or coordinating Project Manager where appropriate.

The existence of multiple Project Managers must not create uncertainty about responsibility. Each person's assigned duties, scope and authority should be visible.

### 3.3 One Person Holding Multiple Roles

A person may hold more than one role on a project.

For example:

- The Client may also act as Project Manager.
- A Main Contractor's representative may coordinate certain project management activities.
- A person may be responsible for both procurement coordination and project administration.

MjengoLink should support multiple role assignments for the same account while keeping each role's permissions and actions identifiable.

Where separation of duties is required, the system must enforce the applicable restrictions even if one person holds multiple roles.

### 3.4 Appointment Changes

The system must support:

- Appointment of a Project Manager after project commencement.
- Replacement of an existing Project Manager.
- Addition or removal of Project Managers.
- Changes to delegated responsibilities.
- Suspension or termination of an appointment.

Changes must preserve previous appointment records and the history of actions performed under earlier appointments.

---

## 4. Project Planning and Coordination

When appointed, the Project Manager should coordinate the planning and organisation of project activities.

Responsibilities include:

- Reviewing the project scope and objectives.
- Coordinating development of the project programme.
- Confirming key milestones and target dates.
- Coordinating work packages and activity dependencies.
- Monitoring the availability of labour, materials, equipment and other resources.
- Identifying potential programme conflicts.
- Coordinating communication between project participants.
- Monitoring outstanding decisions and actions.
- Escalating issues that may affect project delivery.

The Project Manager should be able to view and coordinate the project programme, subject to the permissions assigned.

The system should support the recording of planned dates, actual dates, responsible parties, progress status and delays.

---

## 5. Construction Progress Monitoring

The Project Manager should have access to project progress information and be able to monitor performance against the approved programme.

Responsibilities include:

- Reviewing daily and periodic progress updates.
- Monitoring completed, ongoing and outstanding activities.
- Comparing actual progress against planned progress.
- Identifying delayed activities.
- Reviewing progress photographs and supporting evidence.
- Following up on incomplete or overdue activities.
- Coordinating corrective actions with responsible parties.
- Monitoring milestone achievement.
- Reporting significant progress deviations to the Client.

The Project Manager should be able to request clarification or supporting evidence where submitted progress information is incomplete or inconsistent.

The system must preserve the original submission and any subsequent review, correction or approval history.

### 5.1 Progress Reporting

The Project Manager should be able to generate or review reports showing:

- Overall project progress.
- Progress by work package or construction activity.
- Planned versus actual progress.
- Completed and outstanding milestones.
- Delayed activities.
- Progress submitted by contractors and subcontractors.
- Supporting photographs and records.
- Outstanding actions requiring attention.

Progress must not be automatically marked as verified or approved merely because a Project Manager has viewed it.

---

## 6. Materials and Procurement Coordination

The Project Manager should monitor procurement and material availability to identify potential disruptions to construction activities.

Responsibilities include:

- Reviewing material requirements and procurement schedules.
- Monitoring material requests and purchase orders.
- Tracking expected delivery dates.
- Reviewing delivery records.
- Monitoring shortages and delayed deliveries.
- Coordinating with the Client, Main Contractor and Procurement Officer.
- Identifying materials that may affect critical project activities.
- Following up on outstanding procurement actions.

The Project Manager may be allowed to initiate, review or approve procurement requests depending on the project's configured approval structure.

The role must not automatically grant authority to place orders, receive materials, certify deliveries or approve supplier payments.

Where a separate Procurement Officer or Storekeeper is appointed, their responsibilities should remain distinguishable.

---

## 7. Quality Assurance and Quality Control Coordination

The Project Manager should monitor the project's quality management process and ensure that quality-related issues receive appropriate attention.

Responsibilities include:

- Reviewing quality inspection records.
- Monitoring inspection schedules.
- Following up on failed inspections and defects.
- Coordinating corrective actions with responsible contractors.
- Monitoring outstanding non-conformance reports.
- Reviewing quality-related photographs and supporting documents.
- Tracking closure of defects.
- Escalating recurring or serious quality concerns.

The Project Manager should be able to view inspection requests, inspection outcomes, defect records and corrective action updates.

However, the Project Manager must not automatically be treated as the technical inspector or approving consultant.

Technical inspections and approvals must remain with the professionals or authorised personnel designated by the project.

---

## 8. Cost and Budget Monitoring

The Project Manager should monitor the financial performance of the project within the access and authority granted.

Responsibilities may include:

- Reviewing the approved project budget.
- Monitoring actual and committed project costs.
- Reviewing cost reports.
- Tracking expenditure against budget.
- Monitoring cost implications of delays and variations.
- Identifying potential budget overruns.
- Coordinating cost-related discussions with the Client and Quantity Surveyor.
- Reporting significant cost deviations.

MjengoLink should distinguish between:

- Original approved budget.
- Approved variations.
- Revised project budget.
- Committed costs.
- Incurred costs.
- Submitted invoices.
- Certified amounts.
- Approved payments.
- Actual recorded payments.
- Outstanding balances.

These figures must not be treated as interchangeable.

The Project Manager's ability to approve costs, invoices or payments must depend on the project's configured authority limits and approval workflow.

---

## 9. Variations and Change Management

The Project Manager should coordinate the review and tracking of proposed project changes.

Responsibilities include:

- Recording proposed variations.
- Coordinating review by relevant consultants and the Quantity Surveyor.
- Monitoring cost and programme implications.
- Tracking variation status.
- Communicating decisions to relevant stakeholders.
- Ensuring approved changes are reflected in the appropriate project records.
- Monitoring implementation of approved variations.

A variation should have a clear status, such as:

- Draft.
- Submitted.
- Under review.
- Awaiting clarification.
- Approved.
- Rejected.
- Withdrawn.
- Implemented.
- Closed.

The Project Manager must not automatically have authority to approve every variation.

Approval authority must follow the contract, the Client's delegation arrangements and the project's configured approval workflow.

The system should preserve the original scope and variation history.

---

## 10. Communication and Stakeholder Coordination

The Project Manager should act as a coordination point between project stakeholders.

Responsibilities include:

- Facilitating project communication.
- Coordinating meetings.
- Recording meeting minutes and action points.
- Assigning follow-up actions.
- Monitoring outstanding decisions.
- Coordinating responses to Requests for Information (RFIs).
- Escalating unresolved issues.
- Sharing relevant project updates.
- Ensuring that important decisions are documented.

MjengoLink should provide communication features that allow authorised participants to communicate within the relevant project, work package or issue.

The Project Manager should be able to see relevant project discussions without automatically receiving access to confidential information outside their assigned permissions.

### 10.1 Meeting Management

The system should support recording:

- Meeting title and type.
- Date and time.
- Participants.
- Agenda.
- Discussion points.
- Decisions.
- Action items.
- Responsible persons.
- Due dates.
- Supporting documents.
- Meeting status.

The Project Manager should be able to monitor whether meeting actions have been completed.

---

## 11. Risk, Issues and Delay Management

The Project Manager should coordinate the identification, monitoring and escalation of project risks and issues.

Responsibilities include:

- Recording identified risks.
- Assessing potential impact on cost, time, quality and safety.
- Assigning risk owners.
- Monitoring mitigation actions.
- Tracking emerging issues.
- Recording delays and their causes.
- Coordinating recovery or corrective actions.
- Escalating significant risks to the Client.
- Monitoring unresolved issues until closure.

The system should support a risk and issue register with fields for:

- Description.
- Category.
- Date identified.
- Likelihood.
- Potential impact.
- Responsible person.
- Mitigation or corrective action.
- Target resolution date.
- Current status.
- Supporting evidence.
- Closure details.

The Project Manager should not be assumed to be the owner of every risk. Each risk should have an assigned responsible person.

---

## 12. Health, Safety and Environmental Monitoring

The Project Manager should monitor the project's health, safety and environmental management records within the scope of their appointment.

Responsibilities may include:

- Reviewing safety reports.
- Monitoring reported incidents and near misses.
- Following up on corrective actions.
- Monitoring outstanding safety concerns.
- Coordinating safety-related discussions.
- Reviewing relevant environmental issues.
- Escalating serious or unresolved safety matters.

The Project Manager should not automatically be treated as the appointed Safety Officer or competent person responsible for specialist safety inspections.

Statutory duties, professional responsibilities and site-specific safety authority must remain with the persons legally and contractually responsible.

---

## 13. Document and Drawing Management

The Project Manager should have access to project documentation relevant to their responsibilities.

This may include:

- Contracts and appointment documents.
- Approved project programme.
- Drawings and specifications.
- Meeting minutes.
- Progress reports.
- Inspection records.
- Material records.
- Procurement documents.
- Variation records.
- Cost reports.
- Correspondence.
- Handover documents.

The Project Manager should be able to upload, review, share or approve documents where authorised.

MjengoLink should support document version control and clear identification of superseded documents.

A document must not be silently replaced where its previous version is relevant to project history or decision-making.

---

## 14. Task Assignment and Follow-up

The Project Manager should be able to coordinate project tasks and monitor their completion.

Tasks should contain:

- Task description.
- Project or work package.
- Assigned person.
- Priority.
- Start date, where applicable.
- Due date.
- Status.
- Supporting documents or photographs.
- Comments and updates.
- Completion evidence.
- Closure record.

The Project Manager should be able to:

- Create tasks within their authority.
- Assign tasks to authorised project participants.
- Monitor task progress.
- Request updates.
- Escalate overdue tasks.
- Review completion evidence.
- Close tasks where authorised.

Task assignment must respect the permissions and responsibilities of other project participants.

---

## 15. Dashboards, Reports and Notifications

### 15.1 Project Dashboard

When appointed, the Project Manager should have access to a dashboard showing relevant project information, including:

- Overall progress.
- Planned versus actual progress.
- Upcoming milestones.
- Delayed activities.
- Outstanding tasks.
- Material procurement and delivery status.
- Open quality issues.
- Pending inspections.
- Outstanding RFIs and decisions.
- Budget and cost position.
- Pending approvals within their authority.
- Recent project updates.

The dashboard should reflect the Project Manager's actual permissions and assigned responsibilities.

### 15.2 Reports

The Project Manager should be able to generate or access reports such as:

- Daily, weekly and monthly progress reports.
- Programme performance reports.
- Material procurement and delivery reports.
- Quality and defect reports.
- Risk and issue reports.
- Variation reports.
- Cost monitoring reports.
- Meeting action reports.
- Outstanding task reports.

Reports should clearly distinguish submitted, reviewed, verified, approved and closed information.

### 15.3 Notifications

The Project Manager may receive notifications for:

- New project updates.
- Delayed activities.
- Overdue tasks assigned to them.
- New material requests requiring their attention.
- Outstanding quality issues.
- New variations requiring review.
- RFIs requiring a response.
- Meetings and action deadlines.
- Approvals assigned to them.
- Significant project risks or issues.

Notifications must be based on actual assignments, permissions and project rules.

The system must not send notifications to a nonexistent or unappointed Project Manager.

---

## 16. Permissions and Access Control

The Project Manager should receive permissions based on their appointment and delegated authority.

Possible permissions include:

- View relevant project information.
- View project progress and reports.
- Create and assign tasks.
- Review progress submissions.
- Coordinate procurement activities.
- Review quality records.
- Create and monitor risks and issues.
- Coordinate RFIs and discussions.
- Review cost information.
- Initiate or review variations.
- Upload and manage project documents.
- Generate project reports.
- Participate in configured approval workflows.

Not all permissions should be granted automatically.

The Client or authorised project administrator should be able to configure access according to the appointment and contractual arrangement.

### 16.1 Approval Authority

Approval permissions must be separately configurable.

For example, a Project Manager may be authorised to approve routine operational requests but not major variations or payments above a specified limit.

The system should record:

- The approval category.
- The authorised approver.
- The applicable limit or condition.
- The date of approval.
- The decision.
- Any comments or supporting documents.

### 16.2 Separation of Duties

MjengoLink should support separation of duties where required.

For example, the person who records a delivery should not automatically be the only person authorised to verify and approve that delivery.

The same principle may apply to inspections, invoices, payments and other controlled activities.

The project should be able to configure these controls based on its contractual and operational requirements.

---

## 17. Projects Without an Appointed Project Manager

This section defines how MjengoLink should operate when a project does not have a separately appointed Project Manager.

### 17.1 No Project Manager Account Required

A project without a Project Manager must remain fully usable.

The system must not require the Client to appoint someone simply to satisfy a software requirement.

### 17.2 Responsibilities Must Still Be Assigned

The absence of a Project Manager does not remove the need for project coordination.

The authorised project administrator should be able to assign responsibilities to the appropriate individuals.

For example:

- The Client may manage project decisions and budget oversight.
- The Main Contractor may coordinate construction activities and programme updates.
- The Clerk of Works may monitor site progress and quality observations.
- The Quantity Surveyor may manage cost assessments.
- The Procurement Officer may coordinate procurement records.

These assignments must be configurable and must not be assumed by the system.

### 17.3 Task and Approval Routing

Where no Project Manager is appointed:

- Tasks should be assigned to the designated responsible person.
- Approvals should be routed to the authorised approver.
- Notifications should follow the configured responsibility and approval structure.
- Reports should remain accessible to users with the appropriate permissions.
- Outstanding tasks must remain visible and must not become inactive because a Project Manager is absent.

If no responsible person has been assigned to an activity, the system should identify it as unassigned and allow an authorised user to allocate responsibility.

### 17.4 Appointment of a Project Manager Later

If the Client later appoints a Project Manager, an authorised user should be able to add the role without recreating the project.

The system should allow the project to:

- Record the new appointment.
- Define its effective date.
- Assign responsibilities.
- Configure permissions.
- Transfer selected outstanding tasks.
- Update approval routing.
- Update notification settings.

Previous records and decisions must remain attributed to the people who originally performed them.

### 17.5 Project Manager Leaves or Is Replaced

When a Project Manager leaves or is replaced, the system should support a controlled handover.

This should include:

- Recording the end date of the appointment.
- Identifying outstanding tasks.
- Identifying pending approvals.
- Reassigning responsibilities.
- Updating permissions.
- Updating notification routing.
- Preserving the previous Project Manager's action history.

Pending approvals must not be automatically approved or deleted because the previous Project Manager is no longer appointed.

---

## 18. Audit Trail and Accountability

All significant actions performed by the Project Manager must be recorded in the project audit trail.

The audit trail should capture:

- User identity.
- Role under which the action was performed.
- Project.
- Action performed.
- Date and time.
- Previous value, where applicable.
- New value, where applicable.
- Related record.
- Approval or decision details, where relevant.

Where one person holds multiple roles, the system should retain the role context under which each action was performed.

The system must preserve accountability when responsibilities are transferred between people.

Records should not be silently overwritten or deleted in a way that removes the history of important project decisions.

---

## 19. Exceptional Scenarios

MjengoLink should account for the following situations:

**No Project Manager appointed:** The project operates under its selected alternative management structure.

**Project Manager appointed after commencement:** The new appointment is recorded with an effective date, permissions and assigned responsibilities.

**Project Manager replaced:** Outstanding responsibilities and approvals are transferred through a controlled handover.

**Project Manager temporarily unavailable:** An authorised person may reassign urgent responsibilities or approvals without changing the original action history.

**Multiple Project Managers:** Responsibilities and authority are defined for each appointed person, with a lead coordinator where required.

**Client also acts as Project Manager:** The same account may hold both roles, but the role context and permissions remain identifiable.

**Main Contractor coordinates the project:** The system supports the agreed coordination responsibilities without automatically treating the Main Contractor as the Client's Project Manager.

**Disagreement between stakeholders:** Decisions, comments, supporting documents and escalation records remain traceable.

**Change in project management structure:** An authorised user can update the structure and responsibility assignments while preserving previous arrangements and records.

---

## 20. Data Requirements

The Project Manager role should be supported by the following information and records:

- Project management structure.
- Project Manager appointment record.
- Appointment start and end dates.
- Organisation represented.
- Role and responsibility assignments.
- Delegated authority.
- Approval limits.
- Assigned tasks.
- Project programme and milestones.
- Progress updates.
- Procurement and material records.
- Quality records.
- Cost and budget records.
- Variation records.
- Risk and issue records.
- Meeting minutes and action items.
- RFIs and communication records.
- Project documents.
- Notifications.
- Audit events.

The system should retain the history of appointment and responsibility changes.

---

## 21. Acceptance Criteria

The Project Manager functionality will be considered adequately specified when:

- A project can be created without appointing a Project Manager.
- The project creator can select an appropriate management structure.
- A Project Manager can be appointed where required.
- Multiple Project Managers can be supported where necessary.
- A single person can hold multiple project roles without losing role-level accountability.
- Responsibilities can be assigned independently of the Project Manager role.
- Tasks and approvals are routed to designated responsible persons.
- The system does not send default notifications to an unappointed Project Manager.
- Project management structure can be changed after project creation.
- A Project Manager can be replaced without losing previous records.
- Pending tasks and approvals can be reassigned.
- Permissions reflect the person's actual appointment and authority.
- Approval limits can be configured.
- Audit records identify the person and role responsible for each action.
- The system preserves the history of project decisions and responsibility changes.

---

## 22. Future Enhancements

Potential future functionality includes:

- Advanced programme management and Gantt charts.
- Resource allocation and forecasting.
- Automated delay and milestone alerts.
- Advanced cost forecasting.
- Project performance analytics.
- Portfolio-level management dashboards.
- Integration with accounting and procurement systems.
- AI-assisted project reporting and risk identification.
- Automated meeting summaries and action tracking.

These enhancements should be considered after the core project coordination, responsibility allocation and reporting workflows have been established.

---

**End of Project Manager Role Specification**
