# OctoAcme Personas

This document defines typical roles and responsibilities used in OctoAcme project docs and exercises. A person may hold more than one role on a small team; the responsibilities and decision boundaries should still be explicit.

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

## Additional Project Personas

These roles make ownership for quality, technical direction, release operations, user experience, security, analytics, and support explicit. They may be assigned to existing team members when a dedicated specialist is not available. The Project Manager coordinates delivery and dependencies across these roles; the Product Manager remains accountable for product outcomes and backlog priority.

### Technical Lead / Architect

#### Role Summary
Provides technical direction and helps the team make coherent, maintainable architecture and implementation decisions.

#### Responsibilities
- Facilitate technical design and document significant decisions and trade-offs
- Identify architecture, integration, and cross-team dependencies
- Promote engineering standards, maintainability, and technical risk mitigation
- Support estimation by surfacing technical complexity and sequencing needs

#### Interactions with Existing Roles
- Partners with Developers on design, implementation approaches, and code quality without replacing their ownership of delivered code
- Advises the Product Manager on feasibility and technical trade-offs
- Coordinates sequencing and dependency risks with the Project Manager
- Explains material technical decisions and risks to Stakeholders in accessible terms

### UX / Design Lead

#### Role Summary
Owns the experience design approach and helps ensure that delivered work is understandable, accessible, and usable for intended customers.

#### Responsibilities
- Translate user research and product goals into flows, prototypes, and design guidance
- Define usability and accessibility considerations for acceptance
- Validate designs with users or other appropriate feedback methods
- Keep design decisions and open questions visible to the delivery team

#### Interactions with Existing Roles
- Works with the Product Manager to connect user needs, product outcomes, and scope
- Collaborates with Developers on implementation feasibility and design handoff
- Partners with QA on usability and accessibility scenarios
- Shares research findings and design decisions with Stakeholders and the Project Manager

### QA Lead / Test Engineer

#### Role Summary
Coordinates quality strategy and provides evidence that work meets acceptance criteria and release quality expectations.

#### Responsibilities
- Define appropriate test coverage across unit, integration, end-to-end, and manual testing
- Identify test data, environments, and automation needs
- Report defects with reproducible details and verify fixes
- Summarize quality risks and test results for release decisions

#### Interactions with Existing Roles
- Works with the Product Manager to make acceptance criteria testable
- Partners with Developers on testability, automation, and defect resolution; testing is a shared quality responsibility
- Coordinates test timing and readiness risks with the Project Manager
- Works with the Release Manager on smoke tests and go/no-go evidence

### Security Lead

#### Role Summary
Guides security requirements and helps the team identify, assess, and address security risks throughout delivery.

#### Responsibilities
- Identify applicable security requirements, threat considerations, and review needs
- Coordinate security scanning and specialist reviews where appropriate
- Track findings, remediation owners, and residual risks
- Escalate security incidents through the established security incident process

#### Interactions with Existing Roles
- Advises Developers on secure implementation and remediation; implementation remains with the delivery team
- Coordinates security risks and mitigations with the Project Manager's risk register
- Helps the Product Manager understand security-related scope and trade-offs
- Escalates material risks to the appropriate security owner and Sponsor/Stakeholders; follows the security incident runbook for incidents

### Release Manager / DevOps

#### Role Summary
Coordinates the operational readiness and execution of releases, including deployment, observability, and rollback preparedness.

#### Responsibilities
- Confirm environments, deployment steps, release windows, and operational dependencies
- Coordinate release readiness checks, rollback or mitigation plans, and post-deployment verification
- Ensure monitoring, alerting, and relevant runbooks are available
- Capture deployment outcomes and operational follow-up actions

#### Interactions with Existing Roles
- Works with Developers on build, deployment, configuration, and operational readiness
- Coordinates smoke tests and release evidence with QA
- Aligns deployment timing, dependencies, and communications with the Project Manager
- Confirms that the release meets product acceptance expectations with the Product Manager and communicates relevant updates to Support and Stakeholders

### Data / Analytics Lead

#### Role Summary
Ensures that product outcomes can be measured through appropriate metrics, instrumentation, and reliable reporting.

#### Responsibilities
- Translate success metrics into measurement definitions and instrumentation requirements
- Coordinate data quality checks, dashboards, and analysis plans
- Communicate metric limitations and findings clearly
- Protect appropriate data handling and privacy practices in measurement work

#### Interactions with Existing Roles
- Partners with the Product Manager to define outcome measures and interpret results
- Works with Developers on instrumentation and data quality
- Coordinates measurement milestones with the Project Manager
- Provides evidence and caveats to Stakeholders through agreed reporting channels

### Customer / Support Lead

#### Role Summary
Represents customer-facing support and operational needs before and after release, and connects customer feedback to the delivery process.

#### Responsibilities
- Identify support readiness needs, known issues, and customer-impact scenarios
- Prepare support guidance and coordinate frontline communications for releases
- Share recurring customer feedback and incident patterns with the delivery team
- Help ensure support handoffs and escalation routes are clear

#### Interactions with Existing Roles
- Works with the Product Manager to bring customer feedback into discovery and backlog prioritization
- Coordinates operational handoffs and incident information with Developers and the Release Manager
- Partners with QA on customer-impacting scenarios and acceptance coverage
- Aligns release messaging and escalations with the Project Manager and relevant Stakeholders

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.
- Assignments may vary by project; document who owns each responsibility and decision when roles are combined or a specialist is unavailable.
