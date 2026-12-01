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

## Technical Lead / Engineering Lead

### Role Summary
The Technical Lead owns technical direction and implementation feasibility. This role provides architectural guidance while helping the delivery team balance technical quality, scope, and timelines.

### Responsibilities
- Establish technical approaches and engineering standards
- Guide architecture and integration decisions
- Assess implementation feasibility and technical debt
- Review major designs and proposed mitigations
- Mentor Developers and promote testability and maintainability

### Goals
- Deliver a reliable, scalable, maintainable solution
- Make technical trade-offs visible and well-informed
- Identify and reduce technical risks early

### Interactions with Existing Roles
- Partners with Developers on design, implementation, and code quality.
- Works with the Product Manager to clarify technical trade-offs and prioritization impacts.
- Works with the Project Manager to identify technical dependencies, risks, and resource needs.
- Coordinates with QA/Testing on test strategy and technical acceptance concerns.

### Typical Communication
- Technical design reviews and architecture discussions
- Sprint planning and risk reviews
- Engineering status and escalation updates

---

## Release Manager

### Role Summary
The Release Manager coordinates release readiness and deployment activities, helping ensure that releases are prepared, approved, observable, and recoverable.

### Responsibilities
- Coordinate release windows and deployment steps
- Track readiness, approvals, and dependencies
- Maintain rollback and mitigation plans
- Coordinate release notes and stakeholder communications
- Confirm post-deployment verification and handoff

### Goals
- Deliver releases safely and predictably
- Minimize deployment risk and release-related disruption
- Ensure operational and stakeholder readiness

### Interactions with Existing Roles
- Coordinates with Developers and QA/Testing on merge readiness, CI status, smoke tests, and acceptance.
- Works with the Project Manager on schedules, stakeholder communications, and escalation.
- Partners with Product Managers on release scope and timing.
- Coordinates with Support/Operations on monitoring, incident response, and post-release ownership.

### Typical Communication
- Release readiness reviews
- Deployment checklists and go/no-go decisions
- Release announcements and post-deployment updates

---

## Security Lead

### Role Summary
The Security Lead represents security requirements and risk throughout planning and delivery. This role helps the team address vulnerabilities and compliance needs without blocking appropriate innovation.

### Responsibilities
- Define relevant security requirements and standards
- Prioritize security risks and remediation work
- Review threats, findings, and proposed mitigations
- Support secure design and security testing
- Guide incident or release escalation involving security impact

### Goals
- Reduce security risk across the solution lifecycle
- Embed security checks into normal delivery practices
- Ensure findings are owned, prioritized, and verified

### Interactions with Existing Roles
- Advises Developers and the Technical Lead on secure design and remediation.
- Works with QA/Testing to ensure security tests and acceptance evidence are appropriate.
- Partners with the Project Manager to track security risks and escalation decisions.
- Coordinates with the Product Manager to evaluate security trade-offs and priority.

### Typical Communication
- Security reviews and threat assessments
- Vulnerability status and remediation planning
- Security incident and release-risk escalation

---

## Support / Operations Lead

### Role Summary
The Support / Operations Lead represents operational readiness, production support, observability, and customer-impact concerns before and after release.

### Responsibilities
- Review supportability and operational requirements
- Coordinate monitoring, alerts, runbooks, and incident readiness
- Gather customer or support feedback and recurring issues
- Assist with triage, escalation, and post-release stabilization
- Support rollback and recovery planning

### Goals
- Improve service reliability and support readiness
- Reduce mean time to detect and resolve production issues
- Ensure operational learnings reach Product and delivery teams

### Interactions with Existing Roles
- Partners with Developers and the Technical Lead on observability, diagnostics, and incident fixes.
- Coordinates with the Release Manager on deployment verification and rollback readiness.
- Shares support trends with the Product Manager to inform prioritization.
- Works with the Project Manager on operational risks, launch planning, and escalations.

### Typical Communication
- Operational readiness reviews
- Monitoring and incident handoffs
- Support trend and customer-impact reports

---

## Customer / UX Representative

### Role Summary
The Customer / UX Representative advocates for user needs, usability, accessibility, and validated customer outcomes throughout planning and delivery.

### Responsibilities
- Represent target users and usability needs
- Participate in discovery and acceptance criteria review
- Review designs, prototypes, and workflows
- Surface research findings and customer feedback
- Validate usability and experience concerns before release

### Goals
- Improve usability and customer value
- Reduce rework caused by unclear or unvalidated assumptions
- Ensure accessibility and experience requirements are visible

### Interactions with Existing Roles
- Works with the Product Manager on research findings, requirements, and outcome measures.
- Partners with Developers and the Technical Lead to evaluate usability and implementation constraints.
- Coordinates with QA/Testing on experience, accessibility, and acceptance validation.
- Communicates customer feedback and adoption concerns to stakeholders and the Project Manager.

### Typical Communication
- Discovery and design reviews
- Usability testing and research readouts
- Acceptance and release readiness discussions

---

## Data / Analytics Representative

### Role Summary
The Data / Analytics Representative defines and validates the evidence used to measure project outcomes, adoption, service health, and user behavior.

### Responsibilities
- Define success metrics and measurement plans
- Specify telemetry, instrumentation, and analytics requirements
- Develop dashboards, experiments, and reporting approaches
- Validate that reported metrics reflect the intended outcomes
- Share findings and recommend evidence-based adjustments

### Goals
- Improve data quality and measurement clarity
- Enable reliable, evidence-based decisions
- Evaluate whether delivered changes achieve expected outcomes

### Interactions with Existing Roles
- Works with the Product Manager to define success metrics and experiments.
- Coordinates with Developers and the Technical Lead on telemetry and data quality.
- Partners with QA/Testing to validate instrumented events and measurement acceptance criteria.
- Provides the Project Manager and stakeholders with status data and outcome trends.

### Typical Communication
- Metric and instrumentation planning
- Dashboard reviews and experiment results
- Outcome updates during planning, delivery, and retrospectives

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.
- Apply named personas where they clarify accountability; not every role must exist on every project.
