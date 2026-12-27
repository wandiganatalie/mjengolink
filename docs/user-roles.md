# MjengoLink – User Roles and Responsibilities

## 1. Introduction

MjengoLink is designed to support the different people and organisations involved in the planning, execution, supervision and management of construction projects.

The platform will provide authorised users with access to project information and functionality according to their assigned roles, responsibilities, project membership and permissions.

Construction projects differ in size, complexity, contractual arrangements and management structures. A small residential project may be managed directly by its owner, while a larger project may involve a Project Manager, consultants, a Main Contractor, a Clerk of Works, a Quantity Surveyor and other specialists.

MjengoLink must accommodate these different arrangements.

**The roles described in this document are available project roles, not mandatory positions that every project must appoint.**

A project should be able to use only the roles it requires. The absence of a particular role must not prevent the project from being created or managed through MjengoLink.

However, the responsibilities necessary for project operations must still be assigned to appropriate and authorised individuals.

## 2. Role and Responsibility Principles

### 2.1 Optional Role Appointments

A project does not need to appoint every role listed in this document.

For example:

- A small project may not have a separately appointed Project Manager.
- A project may not employ a dedicated Clerk of Works.
- The Client may manage costs without appointing a separate Quantity Surveyor.
- The Main Contractor may handle procurement without a dedicated Procurement Officer.
- The Client or an authorised representative may maintain financial records without a separate Accountant.
- Some projects may not have a Main Contractor if the Client engages different contractors directly.

MjengoLink must allow projects to operate under these arrangements.

### 2.2 Roles, Responsibilities and Assigned Individuals

The system must distinguish between three related concepts:

**Role:** A defined project position or function, such as Project Manager, Consultant or Quantity Surveyor.

**Responsibility:** A specific duty or activity that must be performed, such as verifying a delivery, reviewing an invoice, updating progress or approving a variation.

**Assigned individual:** The person authorised and responsible for performing a particular role or responsibility.

A responsibility may be assigned to a person who does not hold a separate professional role for that project, provided the person has the appropriate competence, authority and permissions.

The absence of a separately appointed role must not automatically remove the associated responsibility from the project.

### 2.3 Project-Specific Role Assignment

Roles and permissions must be assigned separately for each project.

A person may hold one role on one project and a different role on another project.

For example, an individual may act as a Project Manager on one project and as a Client representative on another.

A user's access to one project must not automatically grant access to another project.

### 2.4 Multiple Roles for One Person

A single person may hold more than one role within the same project where the project's arrangements allow it.

For example:

- The Client may also act as Project Manager.
- The Main Contractor's representative may coordinate project management activities.
- The Client may handle financial administration and procurement.
- A consultant may also be assigned a specific inspection responsibility.

MjengoLink must support multiple role assignments without creating duplicate user accounts.

Each action must retain the identity of the person who performed it and, where relevant, the role under which the action was performed.

### 2.5 Multiple People Sharing a Role

A project may assign the same role to more than one person where appropriate.

For example, a large project may have several Project Managers, consultants from different disciplines or multiple site supervisors.

The system should allow responsibilities and access permissions to be allocated to each person according to their assigned scope.

### 2.6 Accountability for Every Responsibility

Although roles are optional, important project responsibilities must not be left without an accountable person.

The project administrator should be able to identify:

- The responsibility.
- The assigned individual.
- The applicable authority or permission.
- The effective date of the assignment.
- The current status.
- Any relevant approval or verification requirement.

Where a responsibility has not yet been assigned, MjengoLink should identify it as unassigned rather than silently allocating it to another role.

### 2.7 Authority and Professional Boundaries

A role assignment does not automatically grant unlimited authority.

Permissions must reflect the person's actual appointment, contractual authority, professional scope and the project's approval arrangements.

For example:

- A Project Manager must not automatically approve every payment.
- A Clerk of Works must not automatically approve engineering designs.
- A Quantity Surveyor must not automatically authorise payment.
- A Procurement Officer must not automatically approve their own purchase requests.
- A Client representative must not automatically override technical approvals reserved for appointed consultants.

The project should be able to configure approval authority and separation of duties.

---

## 3. Project Management Structures

During project setup, MjengoLink should allow an authorised user to select the project's management arrangement.

The available arrangements should include:

### 3.1 Client-Managed Project

The Client manages the project directly without appointing a separate Project Manager.

The Client may assign specific responsibilities to consultants, contractors, site personnel or other authorised individuals.

### 3.2 Project Manager-Managed Project

The Client or authorised appointing party appoints a Project Manager to coordinate project delivery within the authority granted.

Other project roles may still be appointed independently.

### 3.3 Main Contractor-Coordinated Project

The Main Contractor coordinates day-to-day construction activities under the agreed contractual arrangements.

A separate Project Manager may not be appointed.

### 3.4 Other Management Arrangement

The project may use another agreed arrangement.

The authorised project administrator should be able to describe the arrangement and allocate responsibilities accordingly.

### 3.5 Changing the Management Structure

The selected structure must not permanently lock the project into one arrangement.

An authorised user should be able to change it as the project develops.

Changes must preserve previous assignments, permissions, decisions and audit history.

---

## 4. Proposed Project Roles

The following are the principal roles that MjengoLink should support. Their appointment depends on the needs and arrangements of each project.

### 4.1 Client / Project Owner / Developer

The Client or Project Owner is the individual or organisation that owns, commissions, funds or otherwise has the principal interest in the construction project.

The Client may appoint representatives to manage the project on their behalf.

Expected capabilities, depending on assigned permissions:

- View overall project progress and performance.
- Access progress photographs and site reports.
- Monitor project milestones and outstanding activities.
- View approved materials and expenditure records where authorised.
- Review quality reports and outstanding issues.
- Receive important project notifications.
- Access relevant project documents.
- Raise concerns and track their resolution.
- Review and approve specified requests within delegated authority.
- Appoint project participants and configure project access where authorised.
- Configure the project's management structure and approval arrangements where authorised.

The Client should not automatically have access to every confidential record or be able to alter technical records without authorisation.

The Client remains the principal project authority only to the extent provided by the relevant contractual and project arrangements.

A Client representative may be assigned the relevant permissions without requiring the owner or organisation's principal representative to maintain a separate account.

### 4.2 Project Manager

The Project Manager coordinates project delivery and oversees implementation within the scope of their appointment.

This is an optional role. A project may operate without a separately appointed Project Manager.

Expected capabilities, where appointed and authorised:

- Monitor overall project performance.
- Review construction progress updates.
- Coordinate activities between project stakeholders.
- Assign and monitor tasks.
- Track outstanding issues and decisions.
- Review project reports and dashboards.
- Monitor project schedules, costs and risks.
- Coordinate approvals according to assigned authority.
- Monitor procurement and material requirements.
- Coordinate quality-related follow-up.
- Facilitate meetings and stakeholder communication.
- Escalate delays, risks and unresolved issues.

The Project Manager must not automatically receive approval authority over all project activities or financial transactions.

### 4.3 Main Contractor / Contractor

The Main Contractor is responsible for executing and coordinating construction works in accordance with the contract and approved project requirements.

A project may appoint one Main Contractor, several contractors under separate arrangements, or no single Main Contractor.

Expected capabilities, depending on the contractual arrangement and assigned permissions:

- Update construction activities and work progress.
- Submit progress reports and photographs.
- Coordinate subcontractors and site personnel.
- Manage material requisitions and delivery records.
- Respond to site observations and quality concerns.
- Submit work completion updates for verification.
- Access relevant project instructions and documents.
- Submit invoices and payment claims where applicable.
- Report delays, constraints and resource requirements.
- Update assigned construction programme activities.
- Record site workforce and equipment information where authorised.

A Contractor's access should be limited to the project areas, activities and records relevant to their appointment.

### 4.4 Consultant

The Consultant provides professional technical services, review and oversight within their appointed area of expertise.

This may include architects, structural engineers, civil engineers, mechanical and electrical engineers, quantity-related specialists and other appointed professionals.

Expected capabilities, depending on professional scope and authority:

- Access relevant technical drawings and documents.
- Review technical submissions.
- Conduct or review inspections within their professional scope.
- Record technical observations and recommendations.
- Review and respond to Requests for Information.
- Track corrective actions.
- Record technical reviews and approvals where authorised.
- Review proposed changes affecting their discipline.
- Provide technical clarifications and supporting documents.

The system must not grant a consultant authority outside their appointed discipline or contractual scope.

### 4.5 Clerk of Works / Site Supervisor

The Clerk of Works or Site Supervisor monitors site activities, workmanship, quality and compliance with project requirements within their appointment.

The two titles may represent different appointments depending on the project. MjengoLink should allow the project to use the appropriate title and define the person's actual responsibilities.

Expected capabilities, where authorised:

- Record daily site observations.
- Upload progress photographs.
- Conduct and record site inspections.
- Raise quality concerns and non-conformance records.
- Monitor corrective actions.
- Verify reported construction progress.
- Record material deliveries where authorised.
- Submit daily and periodic site reports.
- Record safety observations.
- Record quantities and site measurements.
- Raise inspection requests.
- Monitor site activities against approved drawings and specifications.

A Clerk of Works or Site Supervisor should not automatically be granted authority to approve design changes, payments or matters reserved for other professionals.

### 4.6 Subcontractor

The Subcontractor is responsible for executing specific portions of construction works under the Main Contractor or another agreed contractual arrangement.

Expected capabilities:

- View assigned work activities.
- Receive relevant project instructions.
- Update assigned task progress.
- Submit photographs and completion updates.
- Respond to assigned site observations.
- Submit work records or claims where authorised.
- Report delays, defects and resource requirements.
- Access relevant approved drawings and documents.

Subcontractors should not automatically see the entire project budget, other subcontractors' confidential financial information or unrelated work packages.

A project may appoint several subcontractors or none, depending on how the works are organised.

### 4.7 Quantity Surveyor / Cost Controller

The Quantity Surveyor or Cost Controller monitors project quantities, contractual costs, budgets and financial performance.

This is an optional appointment. The relevant cost responsibilities may be assigned to another appropriately authorised person where a separate Quantity Surveyor is not appointed.

Expected capabilities:

- Access and manage relevant BOQ records.
- Monitor project budgets and cost categories.
- Review material and subcontractor costs.
- Measure or assess completed work.
- Assess payment claims and valuations.
- Monitor approved variations.
- Track financial commitments and expenditure.
- Prepare cost reports and forecasts.
- Review outstanding financial obligations.
- Provide cost-related recommendations.

The role must not automatically grant authority to release payments or approve expenditure beyond the person's delegated authority.

### 4.8 Procurement Officer / Storekeeper

The Procurement Officer or Storekeeper manages material procurement, delivery records and stock information within their appointment.

These may be separate roles or combined in smaller projects.

Expected capabilities:

- Record material requisitions.
- Prepare or manage purchase order records where authorised.
- Maintain supplier information.
- Record material deliveries and received quantities.
- Record accepted, rejected and returned materials.
- Monitor stock balances and material usage.
- Maintain goods received records.
- Track outstanding material orders and deliveries.
- Upload delivery notes and supporting documents.
- Report shortages, damaged materials and discrepancies.

The person recording a delivery should not automatically be the only person authorised to verify or approve it where separation of duties is required.

### 4.9 Accountant / Finance Officer

The Accountant or Finance Officer manages project financial records and supports payment processing and financial reporting.

This is an optional appointment. Financial recordkeeping responsibilities may be assigned to another authorised person where a separate Accountant or Finance Officer is not appointed.

Expected capabilities:

- Record supplier and subcontractor invoices.
- Maintain payment records.
- Track paid and outstanding amounts.
- Review financial documents.
- Record authorised payments.
- Monitor project financial obligations.
- Prepare financial summaries and reports.
- Maintain accurate and traceable financial records.
- Reconcile financial transactions where authorised.

Recording a payment must be distinguished from approving a payment and from actually transferring money.

---

## 5. User Access and Permissions

Access to MjengoLink shall be controlled according to each user's project membership, assigned roles, responsibilities and permissions.

### 5.1 Permission Levels

The platform should distinguish between the following permission levels:

- **View:** Access permitted project information.
- **Create:** Add new records or submissions.
- **Edit:** Modify records within the user's authority.
- **Submit:** Send records for review or approval.
- **Review:** Examine submitted records and provide feedback.
- **Verify:** Confirm that submitted information or completed work has been checked.
- **Approve:** Authorise records or activities where formally permitted.
- **Reject:** Reject a submission or request with a recorded reason.
- **Record Payment:** Enter payment information where authorised.
- **Manage Users:** Invite, assign or manage project access and permissions where authorised.
- **Manage Project Settings:** Configure project details, management structure and workflows where authorised.
- **Export:** Generate or download permitted project information and reports.

Not every user should be able to view, edit, approve or manage every project record.

### 5.2 Permission Assignment

Permissions should be assigned according to:

- The user's project role.
- Their specific responsibilities.
- Their contractual or professional authority.
- The information they need to perform their duties.
- The project's approval and separation-of-duties rules.

The system should support additional restrictions for sensitive financial information, contractual records, personal information and confidential project documents.

### 5.3 Approval Authority

Approval authority must be configurable separately from general role membership.

For example, a Project Manager may be authorised to review a payment request but not approve payment. A Client may approve expenditure above a specified threshold, while a consultant may approve a technical submission within their discipline.

The system should record the applicable approval authority, limits, conditions and decision history.

### 5.4 Separation of Duties

Where appropriate, the system should prevent one person from performing conflicting actions.

Examples include:

- Requesting and solely approving the same payment.
- Recording and solely verifying the same material delivery.
- Submitting and solely approving a technical inspection.
- Preparing and solely approving a controlled financial transaction.

The project administrator should be able to configure these controls according to the project's requirements.

### 5.5 Unassigned Responsibilities

Where a responsibility has not been assigned, MjengoLink should identify it as unassigned.

The system must not automatically transfer the responsibility to the Project Manager, Client or Main Contractor merely because another role is absent.

An authorised user should be able to assign the responsibility to an appropriate person.

---

## 6. Role Appointment and Changes

### 6.1 Appointment Records

When a role is assigned, the system should record:

- Project.
- Assigned user.
- Role or responsibility.
- Organisation represented, where applicable.
- Appointment or assignment date.
- Effective date.
- Scope of responsibility.
- Delegated authority and approval limits, where applicable.
- Appointment status.
- Supporting appointment documents, where required.

### 6.2 Changing or Removing an Appointment

An authorised user should be able to:

- Add a new project participant.
- Assign an additional role.
- Change an existing role.
- Change assigned responsibilities.
- Update permissions.
- Remove a role assignment.
- End an appointment.
- Replace a project participant.

The system should preserve previous assignments and the history of actions performed under them.

### 6.3 Handover

When a person leaves a project or changes roles, the system should support a controlled handover.

This should include:

- Identifying outstanding tasks.
- Identifying pending approvals.
- Reassigning responsibilities.
- Updating access permissions.
- Updating notification routing.
- Recording the effective date of the change.
- Preserving the previous person's action history.

Pending approvals must not be automatically approved, deleted or attributed to the replacement person.

---

## 7. Notifications and Communication

Notifications should be based on actual project membership, assigned responsibilities, permissions and configured workflows.

The system should notify relevant users about:

- Tasks assigned to them.
- Progress updates requiring review.
- Material requisitions requiring action.
- Delivery discrepancies.
- Inspection requests.
- Defects assigned to them.
- RFIs requiring a response.
- Payment requests requiring review or approval.
- Upcoming deadlines.
- Overdue activities.
- Meetings and action items.
- Important project decisions.

A user should not receive notifications merely because a role exists in the role catalogue.

Where no Project Manager, Procurement Officer, Clerk of Works or other role has been appointed, notifications must be directed to the actual assigned responsible person.

---

## 8. Accountability and Record Management

MjengoLink should maintain a traceable record of important user activities.

The platform should:

- Record who created or submitted a project record.
- Record important edits and approval actions.
- Record the project role or responsibility under which an action was performed.
- Maintain the history of approved records.
- Prevent approved records from being silently overwritten.
- Restrict financial and approval actions to authorised users.
- Maintain accountability for project decisions and submissions.
- Preserve the history of role appointments and responsibility changes.
- Record when permissions are granted, changed or withdrawn.

Where one person holds multiple roles, the system should retain the role context relevant to each action.

---

## 9. General Design Requirements

The role and permission system should:

- Support projects of different sizes and management arrangements.
- Avoid mandatory appointments for professional roles.
- Allow multiple roles to be assigned to one user.
- Allow a role to be shared by multiple users.
- Allow responsibilities to be assigned independently of roles.
- Support project-specific permissions.
- Support configurable approval authority.
- Support controlled appointment changes and handovers.
- Preserve audit history.
- Avoid assigning responsibilities to nonexistent or unappointed roles.
- Support future custom roles and project-specific role variations.

The final permission matrix and detailed workflows will be refined during system design and development.

---

**MJENGOLINK**

*BUILD. CONNECT. DELIVER.*
