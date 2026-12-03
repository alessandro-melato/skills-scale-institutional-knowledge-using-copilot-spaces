# OctoAcme Personas

This document defines typical roles and responsibilities used in OctoAcme project docs and exercises.

---

## Developers

### Role Summary
Developers design, build, test, and deliver software components. They collaborate with product and project leads to implement features that meet acceptance criteria and quality standards.

### Responsibilities
- Implement features and fixes to meet acceptance criteria
- Write and maintain tests and documentation
- Participate in design and code reviews
- Assist in estimating and planning work
- Help identify technical risks and propose mitigations

### Goals
- Deliver reliable, maintainable code
- Reduce cycle time from idea to production
- Maintain high test coverage and observability

### Typical Communication
- Daily standups and sprint planning
- PR descriptions and code review comments
- Technical design docs when needed

---

## Product Managers

### Role Summary
Product Managers define what should be built to deliver customer and business value. They own the product vision, prioritize the backlog, and measure outcomes.

### Responsibilities
- Define problem statements and success metrics
- Prioritize the roadmap and backlog
- Collaborate with stakeholders and engineering on trade-offs
- Validate solutions through user research and metrics

### Goals
- Maximize customer value and impact
- Make clear, data-driven prioritization decisions
- Ensure product-market fit and usability

### Typical Communication
- Weekly alignment with PM and engineering leads
- Roadmap updates and stakeholder briefings
- Acceptance criteria and feature specs

---

## Project Managers

### Role Summary
Project Managers coordinate delivery activities, manage schedules, risks, and communications. They enable the team to deliver on commitments efficiently.

### Responsibilities
- Create and maintain project plans and timelines
- Manage risks, dependencies, and resource constraints
- Facilitate meetings (kickoff, planning, retrospectives)
- Ensure consistent project documentation and status reporting
- Coordinate cross-team and stakeholder communication

### Goals
- Deliver projects on time and within scope
- Minimize unplanned work and escalations
- Maintain transparency and alignment across stakeholders

### Typical Communication
- Weekly status updates and stakeholder reports
- Risk registers and decision logs
- Coordination via project boards and meeting facilitation

---

## Engineering / Technical Lead

### Role Summary
The Engineering / Technical Lead owns the technical approach and guides engineering decisions across the project. This role provides decision clarity for architecture, estimates, technical risks, and engineering readiness.

### Responsibilities
- Define and communicate the technical approach and architecture
- Lead technical estimates and identify engineering dependencies
- Identify technical risks and coordinate mitigations
- Set and review engineering quality and readiness criteria
- Resolve technical trade-offs with delivery and business constraints

### Goals
- Deliver a scalable, secure, and maintainable solution
- Keep technical decisions aligned with project scope and timelines
- Reduce technical uncertainty and delivery risk

### Typical Communication
- Technical design and architecture reviews
- Planning discussions with Project Managers and Product Managers
- Engineering risk and readiness updates

### Interactions with Existing Roles
- Partners with **Developers** on implementation, code reviews, and technical improvements.
- Works with the **Project Manager** on estimates, milestones, dependencies, and risk status.
- Aligns scope and trade-offs with the **Product Manager**, especially where technical constraints affect outcomes.
- Coordinates with **QA/Testing**, **Security / Privacy**, and **Operations / SRE** on quality and release readiness.

---

## UX / Product Designer

### Role Summary
The UX / Product Designer represents customers throughout discovery and delivery. This role owns user research, interaction design, and usability validation.

### Responsibilities
- Conduct or contribute to user research and usability testing
- Create interaction designs, prototypes, and design specifications
- Define and validate usability acceptance criteria
- Identify customer-experience risks and unresolved design assumptions
- Keep designs aligned with product outcomes and technical constraints

### Goals
- Improve task success and overall usability
- Reduce rework caused by unclear or unvalidated requirements
- Create a consistent and accessible customer experience

### Typical Communication
- Design reviews and usability feedback sessions
- UX specifications and prototypes linked to backlog items
- Research findings and design-risk updates

### Interactions with Existing Roles
- Collaborates with the **Product Manager** on customer needs, success measures, and prioritization.
- Works with **Developers** and the **Technical Lead** to ensure designs are feasible and technically accurate.
- Provides usability and accessibility criteria to **QA/Testing**.
- Highlights design dependencies and milestones to the **Project Manager** and Stakeholders.

---

## Data / Analytics Lead

### Role Summary
The Data / Analytics Lead ensures that project success and customer behavior are measurable. This role owns metric definitions, instrumentation requirements, data quality, and outcome reporting.

### Responsibilities
- Define metric and event specifications tied to success criteria
- Review instrumentation plans and data-quality requirements
- Build or validate dashboards and reporting expectations
- Analyze outcomes and communicate findings and limitations
- Identify measurement risks and gaps

### Goals
- Provide trustworthy evidence for product decisions
- Ensure releases capture the data needed to evaluate outcomes
- Turn project data into clear learning and recommendations

### Typical Communication
- Metric definitions and instrumentation specifications
- Dashboard reviews and experiment or rollout reports
- Data-quality and measurement-risk updates

### Interactions with Existing Roles
- Works with the **Product Manager** to translate product outcomes into measurable criteria.
- Partners with **Developers** to implement tracking and with the **Technical Lead** to address instrumentation dependencies.
- Supports the **Project Manager** with progress and outcome reporting.
- Shares findings with Stakeholders and incorporates feedback into future planning.

---

## Security / Privacy Partner

### Role Summary
The Security / Privacy Partner provides specialist guidance on security, privacy, and compliance requirements. This role identifies risks and advises on controls and mitigations without replacing established incident or security teams.

### Responsibilities
- Identify relevant security, privacy, and compliance requirements
- Review designs and implementations for security and privacy risks
- Recommend controls, mitigations, and evidence needed for approval
- Support threat modeling and security readiness reviews
- Escalate unresolved or high-impact concerns through the security process

### Goals
- Prevent avoidable security and privacy exposure
- Make compliance and security readiness explicit
- Enable timely resolution of identified risks

### Typical Communication
- Security and privacy reviews
- Risk assessments and mitigation plans
- Release-readiness and escalation updates

### Interactions with Existing Roles
- Advises the **Technical Lead** and **Developers** on control design and implementation.
- Coordinates with the **Project Manager** so requirements and unresolved risks appear in the plan and risk register.
- Partners with **QA/Testing** on security and privacy validation.
- Works with **Operations / SRE** on monitoring, incident response, and operational controls.
- Follows the organization’s Security on-call and incident processes when needed.

---

## Operations / SRE

### Role Summary
The Operations / SRE persona owns operational-readiness concerns such as reliability, observability, capacity, maintenance, and incident handoff.

### Responsibilities
- Define service-level, monitoring, alerting, and capacity requirements
- Review failure modes and operational runbooks
- Support deployment, rollback, and recovery planning
- Assess operational readiness before release
- Coordinate incident response and post-incident learning

### Goals
- Improve reliability and recovery time
- Ensure services are observable and supportable in production
- Reduce operational surprises during and after release

### Typical Communication
- Operational-readiness reviews
- Dashboards and alert criteria
- Runbooks, rollback plans, and incident updates

### Interactions with Existing Roles
- Partners with **Developers** and the **Technical Lead** on service health, observability, and recovery.
- Coordinates with **QA/Testing** on operational and smoke testing.
- Alerts the **Project Manager** to release risks and dependencies.
- Works with **Security / Privacy** on incident and operational controls.
- Supports Customer Support / Customer Success during customer-impacting incidents.

---

## Customer Support / Customer Success Representative

### Role Summary
The Customer Support / Customer Success Representative brings customer-impact and operational-support needs into project planning and delivery. This role helps ensure the team has clear escalation and support paths.

### Responsibilities
- Communicate customer pain points, support trends, and adoption concerns
- Validate help content, training, and support readiness
- Identify likely support impacts and escalation requirements
- Provide feedback on known issues and customer behavior
- Participate in release and incident communications

### Goals
- Reduce avoidable customer friction
- Improve the quality and speed of customer support
- Ensure customers receive clear, accurate release information

### Typical Communication
- Customer-impact briefings and support-readiness reviews
- Release notes and help-content feedback
- Incident updates and escalation summaries

### Interactions with Existing Roles
- Shares customer needs and impact with the **Product Manager** and Stakeholders.
- Coordinates release and incident communications with the **Project Manager**.
- Works with **Developers**, the **UX / Product Designer**, and **Operations / SRE** on known issues and customer-facing remedies.
- Gives **QA/Testing** representative feedback on realistic support scenarios.

---

## Responsibility and Interaction Guide

Personas can be combined or shared on smaller projects, but all responsibilities should remain assigned to a named person or clearly documented role. The Project Manager should identify role assignments during initiation and planning, and the team should update them when ownership changes.

| Responsibility area | Accountable role | Key collaborators |
|---|---|---|
| Project outcomes and prioritization | Product Manager | Project Manager, Stakeholders, Technical Lead |
| Schedule, risks, and communications | Project Manager | Product Manager, Technical Lead, Stakeholders |
| Implementation and technical quality | Technical Lead / Developers | Product Manager, QA/Testing, Operations / SRE |
| Customer experience and usability | UX / Product Designer | Product Manager, Developers, QA/Testing |
| Success measurement and reporting | Data / Analytics Lead | Product Manager, Developers, Project Manager |
| Security and privacy readiness | Security / Privacy Partner | Technical Lead, Developers, QA/Testing, Operations / SRE |
| Operational readiness and incident response | Operations / SRE | Technical Lead, Developers, QA/Testing, Security / Privacy |
| Customer support and adoption readiness | Customer Support / Customer Success | Product Manager, Project Manager, Operations / SRE |
| Acceptance and quality validation | QA/Testing | Product Manager, Developers, UX / Product Designer |

This guide applies across initiation, planning, execution, release, and retrospectives. At project kickoff, confirm whether each persona is staffed separately and record the person accountable for every responsibility. During delivery, raise unclear ownership or conflicting decisions through the project’s normal risk and escalation process.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

