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

## UX/Design Lead

### Role Summary
The UX/Design Lead translates user needs and product goals into accessible, usable experiences and design guidance.

### Responsibilities
- Lead user research, journey mapping, interaction design, and usability validation as appropriate
- Document design decisions, prototypes, and accessibility requirements
- Identify experience risks and bring them into planning early

### Goals
- Make the product useful, understandable, and accessible to its intended users
- Reduce usability gaps through early feedback and iteration

### Typical Communication
- Design reviews and research readouts
- Prototypes, design specifications, and accessibility notes

### Interactions with Existing Roles
- Partners with Product Managers to connect user needs, product outcomes, and backlog priorities
- Works with Developers to assess feasibility and ensure designs are implemented as intended
- Shares research and usability risks with the Project Manager for plans and stakeholders
- Incorporates stakeholder input while keeping user needs explicit

---

## QA/Quality Engineering Lead

### Role Summary
The QA/Quality Engineering Lead coordinates the quality strategy and helps teams build testability and verification into delivery.

### Responsibilities
- Define test approach, coverage expectations, and quality risks with the team
- Coordinate integration, end-to-end, and acceptance testing where applicable
- Track defects and communicate release readiness evidence

### Goals
- Detect important issues early and provide confidence that acceptance criteria are met
- Make quality practices repeatable throughout development and release

### Typical Communication
- Test plans, defect reports, and quality/readiness summaries
- Test reviews with Developers and delivery planning discussions

### Interactions with Existing Roles
- Collaborates with Developers on testability, automated tests, and defect resolution
- Works with Product Managers to clarify acceptance criteria and expected behavior
- Coordinates test milestones and escalates quality risks to the Project Manager
- Provides Stakeholders with validation findings and acceptance evidence as needed

---

## Release/Deployment Manager

### Role Summary
The Release/Deployment Manager coordinates release readiness and deployment activities across the teams involved.

### Responsibilities
- Coordinate release scope, schedule, readiness checks, and stakeholder communications
- Confirm rollback or mitigation plans, monitoring, and post-deployment verification are prepared
- Track deployment dependencies and unresolved release risks

### Goals
- Deliver predictable releases with clear ownership and reduced operational risk
- Ensure teams can detect and respond to deployment issues

### Typical Communication
- Release plans, readiness checklists, deployment updates, and release notes

### Interactions with Existing Roles
- Coordinates with Developers and the QA/Quality Engineering Lead on build, test, and deployment readiness
- Works with the Project Manager to align release timing, dependencies, and escalations
- Confirms product scope and release communications with Product Managers
- Keeps Stakeholders informed of timing, impact, and outcomes

---

## Engineering Lead/Technical Lead

### Role Summary
The Engineering Lead/Technical Lead guides technical decisions and helps the team deliver an implementable, maintainable solution.

### Responsibilities
- Guide architecture, technical design, and integration decisions
- Surface technical dependencies, estimates, and delivery risks
- Support code/design reviews and technical alignment across Developers

### Goals
- Enable reliable implementation while managing technical risk and maintainability
- Make technical trade-offs clear to delivery and product decision-makers

### Typical Communication
- Technical designs, architecture decisions, and engineering risk updates
- Design/code reviews and planning discussions

### Interactions with Existing Roles
- Supports Developers with technical direction, reviews, and problem-solving while preserving their implementation ownership
- Explains options and trade-offs to Product Managers so product priorities reflect technical constraints
- Shares dependencies and risks with the Project Manager for plans and escalation
- Consults Stakeholders when technical decisions affect commitments or operational expectations

---

## Scrum Master/Delivery Facilitator

### Role Summary
The Scrum Master/Delivery Facilitator helps the team use its agreed delivery practices effectively and address impediments.

### Responsibilities
- Facilitate planning, standups, reviews, and retrospectives when the team uses these practices
- Help identify and remove impediments and improve team workflows
- Encourage clear work items, collaboration, and continuous improvement

### Goals
- Help the team make progress transparently and sustainably
- Turn process feedback into practical improvements

### Typical Communication
- Ceremony facilitation, impediment tracking, and retrospective actions

### Interactions with Existing Roles
- Works with Developers to surface blockers and improve day-to-day collaboration
- Partners with Product Managers on backlog readiness and with the Project Manager on dependencies and delivery risks
- Helps Stakeholders participate in reviews and understand progress without taking over the Project Manager's accountability for project coordination

---

## Security Lead

### Role Summary
The Security Lead advises the team on security risks, controls, and escalation practices relevant to the project.

### Responsibilities
- Guide threat modeling and identify security requirements and risks
- Review high-risk designs or changes and advise on appropriate controls
- Ensure security findings and incident escalation paths are understood

### Goals
- Integrate security into delivery and reduce avoidable exposure
- Make security decisions, risks, and required mitigations visible

### Typical Communication
- Threat models, security review findings, and security risk updates

### Interactions with Existing Roles
- Advises Developers on secure implementation and remediation
- Works with Product Managers to clarify security requirements and with the Project Manager to track risks and mitigations
- Coordinates with the Release/Deployment Manager on security readiness and escalates security incidents through the established security runbook
- Informs Stakeholders of material security impacts through appropriate channels

---

## Data/Analytics Specialist

### Role Summary
The Data/Analytics Specialist helps define and interpret the data needed to measure product outcomes and project success.

### Responsibilities
- Recommend instrumentation and data collection needed for agreed success metrics
- Validate metric definitions, dashboards, and analysis quality
- Support experiments and post-release outcome analysis where applicable

### Goals
- Make outcome measurement trustworthy, actionable, and aligned with project goals
- Help teams use evidence to learn and adjust

### Typical Communication
- Metric definitions, instrumentation requirements, dashboards, and analysis summaries

### Interactions with Existing Roles
- Partners with Product Managers to translate success metrics into measurable events and interpret results
- Works with Developers on instrumentation and data quality
- Coordinates with the Project Manager to include measurement dependencies in plans and reports progress to Stakeholders as appropriate

---

## Support/Customer Operations Representative

### Role Summary
The Support/Customer Operations Representative brings customer-facing and operational support needs into project decisions and release preparation.

### Responsibilities
- Identify support impacts, common customer needs, and operational readiness requirements
- Review support documentation, escalation paths, and customer communications for changes
- Share recurring issues and post-release feedback with the delivery team

### Goals
- Prepare support teams and customers for changes
- Shorten feedback loops between customer experience and product improvement

### Typical Communication
- Support-readiness reviews, knowledge-base updates, and customer issue trends

### Interactions with Existing Roles
- Shares customer and operational insights with Product Managers to inform priorities and acceptance expectations
- Works with Developers and the QA/Quality Engineering Lead to communicate known issues and support needs
- Coordinates readiness and release communications with the Project Manager and Release/Deployment Manager
- Keeps Stakeholders informed of support impacts and emerging customer feedback

---

## Change/Training Manager

### Role Summary
The Change/Training Manager plans communication, learning, and adoption activities when a project introduces significant changes for users or internal teams.

### Responsibilities
- Identify audiences affected by a change and assess training and communication needs
- Coordinate training materials, enablement, and adoption activities
- Gather adoption feedback and surface readiness gaps

### Goals
- Help affected users understand and adopt changes successfully
- Reduce disruption and confusion during transitions

### Typical Communication
- Change impact assessments, training plans, user guidance, and adoption updates

### Interactions with Existing Roles
- Aligns with Product Managers on user impact, launch goals, and adoption measures
- Coordinates timing and content with the Project Manager and Release/Deployment Manager
- Partners with the Support/Customer Operations Representative on support materials and customer questions
- Consults Developers and Stakeholders to ensure guidance is accurate and reaches the right audiences

---

## Applying These Personas

These personas describe responsibilities, not mandatory separate positions. Depending on project size and team structure, one person may cover multiple roles, or a role may be shared or consulted on only when needed. Teams should explicitly assign ownership for applicable responsibilities and clarify handoffs, especially for quality, security, release readiness, and customer adoption. The Project Manager remains responsible for coordinating delivery, while Product Managers remain accountable for product outcomes and prioritization.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.


