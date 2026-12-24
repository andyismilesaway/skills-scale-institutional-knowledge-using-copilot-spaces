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

## Release Managers

### Role Summary
Release Managers coordinate release readiness and ensure deployments are planned, communicated, and recoverable. They provide a clear point of accountability for coordinating the activities that lead to a production release.

### Responsibilities
- Confirm that release criteria, approvals, rollback plans, and release notes are complete
- Schedule deployment windows and coordinate implementation steps
- Monitor deployment readiness and post-release verification
- Communicate release status, risks, and timing to delivery teams and stakeholders

### Goals
- Deliver predictable releases with minimal disruption
- Make rollback and mitigation steps actionable
- Improve readiness and handoff discipline across teams

### Decision and Escalation Boundaries
- Coordinate the release decision based on the agreed Definition of Done and pre-release requirements
- Escalate unresolved deployment, acceptance, or rollback risks to the Project Manager and Product Manager
- Treat security or critical operational incidents as exceptions to the normal release process

### Typical Communication
- Release planning and go/no-go meetings
- Deployment checklists and release notes
- Status updates during deployment and post-release verification

### Interactions with Existing Roles
- Developers prepare deployable changes and provide rollback or migration considerations
- QA/Testing confirms acceptance and smoke-test evidence
- Project Managers coordinate schedules, dependencies, risks, and stakeholder communication
- Product Managers confirm that the released scope meets product priorities and customer outcomes

---

## Support and Customer Success

### Role Summary
Support and Customer Success represent customer needs and operational experience. They bring real-world feedback into planning and help teams understand the impact of incidents and product changes.

### Responsibilities
- Triage and summarize customer-reported issues and recurring needs
- Share customer context for prioritization, acceptance criteria, and release communications
- Coordinate known issues and support readiness before and after release
- Track feedback and outcomes after product changes

### Goals
- Improve customer satisfaction and time to resolution
- Ensure customer impact informs product and delivery decisions
- Provide consistent support guidance for new releases

### Decision and Escalation Boundaries
- Set support severity and route operational escalations based on agreed service criteria
- Escalate cross-team or business-impacting issues to the Project Manager, Product Manager, or Sponsor
- Coordinate incident communications; do not independently change delivery scope or commitments

### Typical Communication
- Customer feedback summaries and issue triage
- Release readiness and support handoff meetings
- Status updates for affected customers and internal stakeholders

### Interactions with Existing Roles
- Product Managers use customer evidence to prioritize backlog and shape outcomes
- Developers investigate issues and implement fixes with operational context
- QA/Testing validates reproductions and regression coverage
- Project Managers incorporate support dependencies and escalation status into delivery plans

---

## Security and Compliance Leads

### Role Summary
Security and Compliance Leads identify control, risk, and regulatory requirements and advise delivery teams on acceptable mitigations. They help ensure that project decisions account for security and compliance obligations.

### Responsibilities
- Define applicable security and compliance requirements
- Review designs, implementation risks, and release readiness
- Coordinate threat, vulnerability, privacy, and audit considerations
- Recommend mitigations, exceptions, or additional verification

### Goals
- Reduce preventable security and compliance exposure
- Make control requirements clear and testable
- Enable timely escalation and documented risk decisions

### Decision and Escalation Boundaries
- Approve or reject work according to the organization's delegated security or compliance authority
- Escalate unresolved critical risks to the Sponsor and relevant incident or security response owners
- Document accepted risks and any exception requirements for future review

### Typical Communication
- Security and compliance reviews
- Risk registers and exception records
- Security findings, remediation status, and release approvals

### Interactions with Existing Roles
- Developers address security findings and implement controls with expert guidance
- QA/Testing verifies security and compliance acceptance criteria
- Project Managers track remediation, dependencies, and escalation deadlines
- Product Managers balance control requirements with product scope and customer outcomes

---

## Data and Analytics Leads

### Role Summary
Data and Analytics Leads define how project outcomes will be measured and ensure teams have reliable evidence for decisions. They connect product hypotheses to instrumentation, data quality, and analysis.

### Responsibilities
- Define success metrics and measurement plans
- Identify required events, reports, and data-quality checks
- Analyze results and explain limitations or uncertainty
- Recommend follow-up experiments or product adjustments

### Goals
- Produce trusted evidence for data-informed decisions
- Ensure success metrics are measurable and aligned with customer outcomes
- Improve learning velocity after releases

### Decision and Escalation Boundaries
- Define metric definitions and establish data-quality expectations
- Escalate conflicting success measures or unreliable reporting to the Product Manager and Project Manager
- Provide evidence and tradeoffs; leave routine scope and investment decisions to accountable product and project leaders, while Sponsors retain authority for major decisions

### Typical Communication
- Measurement plans and metric dashboards
- Experiment and release outcome reviews
- Data-quality findings and analysis readouts

### Interactions with Existing Roles
- Product Managers align metrics with customer and business outcomes
- Developers implement instrumentation and make data availability a delivery requirement
- QA/Testing verifies event behavior and measurement acceptance criteria
- Project Managers ensure analytics work and validation are included in plans and milestones

---

## Business Stakeholders and Sponsors

### Role Summary
Business Stakeholders and Sponsors provide strategic direction, business context, and authority for significant decisions. They confirm alignment and help resolve cross-functional or high-impact escalations.

### Responsibilities
- Confirm strategic priorities and business outcomes
- Provide decision authority for scope, funding, and high-impact tradeoffs
- Resolve escalations that exceed delivery-team authority
- Maintain alignment among sponsor groups and other stakeholders

### Goals
- Keep work aligned with organizational strategy
- Resolve consequential blockers promptly
- Ensure measurable business outcomes receive appropriate investment

### Decision and Escalation Boundaries
- Approve or reject major scope, funding, timeline, or risk changes within delegated authority
- Escalate unresolved cross-organizational or policy issues through the appropriate executive or governance path
- Delegate routine delivery decisions to Project Managers and Product Managers

### Typical Communication
- Milestone and executive status updates
- Decision forums and sponsorship reviews
- Business-impact incident escalations

### Interactions with Existing Roles
- Project Managers provide plans, risks, dependencies, and decision options
- Product Managers explain customer and market evidence for proposed priorities
- Developers and QA/Testing provide delivery feasibility and quality context when requested
- Support and Customer Success, Analytics, Security, and Release functions provide specialized evidence for sponsor decisions

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

