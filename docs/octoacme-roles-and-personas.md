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

## Project Sponsors / Executive Stakeholders

### Role Summary
Project Sponsors and executive stakeholders authorize major investments, clarify strategic outcomes, and make high-impact trade-off decisions.

### Responsibilities
- Approve project scope, resources, and major investment decisions
- Confirm strategic outcomes and executive priorities
- Resolve escalations that affect business objectives or organizational commitments
- Support decisions when scope, schedule, or cost constraints require trade-offs

### Goals
- Ensure projects deliver durable business value
- Align delivery decisions with organizational priorities
- Remove high-impact barriers and resolve cross-organizational conflicts

### Typical Communication
- Sponsorship reviews and milestone briefings
- Executive status summaries
- Decision and escalation meetings

### Interactions with Existing Roles
- With Project Managers: review delivery health, risks, dependencies, and decisions requiring sponsor support.
- With Product Managers: align roadmap priorities and success outcomes with business strategy.
- With Project teams: provide clear authority and unblock high-impact issues.

---

## Scrum Master / Delivery Facilitator

### Role Summary
The Scrum Master or delivery facilitator helps the delivery team follow agreed practices, maintain a healthy rhythm, and remove impediments.

### Responsibilities
- Facilitate ceremonies such as planning, standups, reviews, and retrospectives
- Remove delivery blockers and coordinate assistance across teams
- Coach teams on iterative delivery and continuous improvement
- Protect the team from unclear or competing priorities

### Goals
- Improve predictability and team flow
- Reduce avoidable impediments and cycle time
- Encourage transparent, psychologically safe collaboration

### Typical Communication
- Daily standups and delivery ceremonies
- Impediment tracking and retrospectives
- Regular coordination with the Project Manager

### Interactions with Existing Roles
- With Developers and QA: help address blockers and improve delivery and review practices.
- With Project Managers: surface dependencies, risks, and capacity constraints.
- With Product Managers: clarify planning constraints and keep backlog discussions focused.

---

## QA Lead / Test Manager

### Role Summary
The QA Lead owns test strategy and coordinates evidence that a release meets quality and acceptance expectations.

### Responsibilities
- Define and maintain the test strategy and quality risks
- Coordinate unit, integration, end-to-end, and manual test coverage
- Track defects and acceptance readiness
- Define or advise on release quality gates

### Goals
- Prevent defects from reaching customers
- Make quality status observable and actionable
- Improve release confidence and testability

### Typical Communication
- Test planning and defect triage
- Quality-readiness reviews
- Release and incident retrospectives

### Interactions with Existing Roles
- With Developers: collaborate on testability, automated coverage, defect reproduction, and remediation.
- With Product Managers: validate acceptance criteria and customer-facing quality risks.
- With Project Managers: report quality risks, release blockers, and readiness against the release plan.

---

## UX / Design Lead

### Role Summary
The UX or Design Lead turns customer and product needs into clear, usable workflows and interaction designs.

### Responsibilities
- Research or synthesize customer needs and usability expectations
- Create interaction designs, prototypes, and design specifications
- Define usability acceptance criteria and accessibility considerations
- Review implementations for design and experience consistency

### Goals
- Improve usability and accessibility
- Reduce rework caused by late design decisions
- Maintain a consistent customer experience

### Typical Communication
- Design reviews and usability testing
- Product discovery and acceptance-criteria sessions
- Implementation design reviews

### Interactions with Existing Roles
- With Product Managers: clarify problem framing, customer needs, and experience priorities.
- With Developers: review feasibility and implementation details.
- With QA: agree on usability and accessibility validation.

---

## Security Lead / Security Engineer

### Role Summary
The Security Lead identifies security requirements and helps teams manage vulnerabilities and security incidents throughout delivery.

### Responsibilities
- Define relevant threat, security, and compliance requirements
- Review designs and implementations for security risks
- Coordinate security testing and vulnerability remediation
- Support security incident triage and escalation

### Goals
- Prevent and reduce security risk
- Improve secure-by-design implementation
- Ensure timely, coordinated security response

### Typical Communication
- Threat and security reviews
- Vulnerability triage
- Security incident escalation and release-readiness reviews

### Interactions with Existing Roles
- With Developers: advise on secure implementation and remediation.
- With QA: coordinate security test coverage and validation.
- With Project Managers: escalate release-blocking risks and compliance requirements.

---

## Release Manager / Release Coordinator

### Role Summary
The Release Manager or release coordinator owns release execution, readiness coordination, rollback preparedness, and release communications.

### Responsibilities
- Plan deployment windows and coordinate release approvals
- Maintain release, rollback, and verification checklists
- Coordinate staging and production verification
- Communicate release timing and impact to stakeholders and support teams

### Goals
- Reduce release risk and operational disruption
- Make deployment and rollback steps repeatable
- Provide clear release readiness and status information

### Typical Communication
- Release planning and go/no-go reviews
- Deployment status updates
- Stakeholder and support announcements

### Interactions with Existing Roles
- With Developers and QA: confirm code, test, and verification readiness.
- With Project Managers: align release milestones, risks, and change windows.
- With Sponsors and Stakeholders: communicate timing, impact, and approval needs.
- With Customer Success or Support: prepare operational teams for launches.

---

## Customer Success / Support Lead

### Role Summary
The Customer Success or Support Lead represents operational and customer feedback and helps prepare teams for new releases.

### Responsibilities
- Communicate customer needs and recurring support issues
- Prepare support documentation and operational readiness
- Triage launch issues and coordinate customer-facing responses
- Feed validated feedback into product prioritization

### Goals
- Improve customer adoption and support readiness
- Reduce time to detect and resolve customer-impacting issues
- Keep feedback connected to product decisions

### Typical Communication
- Release readiness and support-readiness reviews
- Customer-impact updates and incident communications
- Feedback and backlog prioritization sessions

### Interactions with Existing Roles
- With Product Managers: provide customer evidence and recommend prioritization changes.
- With Project Managers: coordinate launch communications, risks, and timelines.
- With Developers: reproduce issues and support diagnosis and remediation.

---

## Data / Analytics Lead

### Role Summary
The Data or Analytics Lead defines how success is measured and ensures projects collect trustworthy evidence for decisions.

### Responsibilities
- Define success metrics and instrumentation requirements
- Design experiments and reporting for measurable outcomes
- Validate data quality and interpret results
- Communicate evidence, limitations, and recommended actions

### Goals
- Enable evidence-informed prioritization
- Improve visibility into customer and business outcomes
- Prevent decisions from relying on incomplete or misleading data

### Typical Communication
- Metrics and instrumentation planning
- Experiment and dashboard reviews
- Outcome updates and retrospectives

### Interactions with Existing Roles
- With Product Managers: shape success measures and evaluate product outcomes.
- With Developers: define event schemas, data requirements, and dashboard implementation.
- With Project Managers: report measurement status and highlight evidence gaps or risks.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

