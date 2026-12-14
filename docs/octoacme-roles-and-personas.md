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

## QA / Test Engineers

### Role Summary
QA / Test Engineers help ensure that deliverables meet acceptance criteria and quality expectations through risk-based testing and clear defect reporting.

### Responsibilities
- Define test approaches and maintain relevant manual and automated tests
- Verify acceptance criteria and report defects with reproducible details
- Perform regression and release-readiness checks
- Identify quality risks and opportunities to improve testability

### Goals
- Catch issues early and reduce escaped defects
- Provide clear evidence of product quality and release readiness
- Support reliable, repeatable testing

### Interactions
- Work with Developers to plan testability, automate coverage, and triage defects
- Work with Product Managers to clarify expected behavior and acceptance criteria
- Coordinate test milestones, blockers, and readiness with Project Managers

### Typical Communication
- Test plans, results, and defect reports
- Quality risks and release-readiness updates
- Reviews of acceptance criteria with product and engineering

---

## Scrum Masters / Delivery Leads

### Role Summary
Scrum Masters / Delivery Leads facilitate team practices and help the delivery team improve its flow. They support, rather than replace, the Project Manager's ownership of project plans, risks, and stakeholder coordination.

### Responsibilities
- Facilitate planning, standups, reviews, and retrospectives as agreed by the team
- Help identify and remove day-to-day impediments
- Make workflow bottlenecks and team dependencies visible
- Encourage continuous improvement and effective team collaboration

### Goals
- Help the team deliver predictably and sustainably
- Reduce avoidable blockers and improve work flow
- Support transparent planning and continuous learning

### Interactions
- Coordinate team-level impediments and delivery flow with Project Managers, who manage project-level plans and escalations
- Help Developers surface blockers and improve collaboration
- Work with Product Managers to ensure backlog items are understood and ready for planning

### Typical Communication
- Facilitated team meetings and retrospective actions
- Impediment and workflow updates
- Backlog-readiness discussions with product and delivery leads

---

## UX / Design Leads

### Role Summary
UX / Design Leads guide user research and experience design so that solutions are usable, accessible, and consistent with customer needs.

### Responsibilities
- Research user needs and translate findings into workflows and design direction
- Create and validate experience designs and interaction patterns
- Consider accessibility and design consistency throughout the experience
- Gather feedback and update designs as project learning emerges

### Goals
- Deliver clear, accessible, and useful user experiences
- Validate assumptions with user and stakeholder feedback
- Reduce usability issues discovered late in delivery

### Interactions
- Partner with Product Managers on discovery, user needs, and product outcomes
- Collaborate with Developers on feasibility and implementation details
- Work with QA / Test Engineers to make usability and accessibility expectations testable
- Share designs and feedback with Project Managers to support planning and stakeholder alignment

### Typical Communication
- Research findings, design artifacts, and usability feedback
- Design reviews with product and engineering
- Accessibility and experience considerations for acceptance criteria

---

## Business Analysts

### Role Summary
Business Analysts clarify business needs and translate them into requirements and process detail that delivery teams can understand and validate.

### Responsibilities
- Elicit and document business requirements, process flows, and constraints
- Identify assumptions, edge cases, and dependencies
- Facilitate clarification and validation of requirements with stakeholders
- Support checking that delivered work addresses the documented need

### Goals
- Establish a shared understanding of the problem and expected outcomes
- Reduce ambiguity and rework caused by incomplete requirements
- Keep requirements traceable to business needs

### Interactions
- Bridge stakeholders and Product Managers when clarifying needs and priorities
- Provide Developers and QA / Test Engineers with actionable requirements and edge cases
- Coordinate requirement dependencies and decision timing with Project Managers

### Typical Communication
- Requirements, process flows, and decision records
- Stakeholder interviews and clarification sessions
- Requirement and acceptance-criteria reviews with product and delivery teams

---

## Release / DevOps Engineers

### Role Summary
Release / DevOps Engineers support reliable software delivery by maintaining deployment automation, environments, observability, and operational readiness.

### Responsibilities
- Maintain build and deployment pipelines and delivery environments
- Support release automation, monitoring, and rollback or mitigation plans
- Identify operational risks and readiness requirements
- Help teams verify deployments and respond to release issues

### Goals
- Make releases repeatable, observable, and reliable
- Reduce deployment risk and recovery time
- Ensure operational concerns are addressed before release

### Interactions
- Work with Developers on CI/CD, environments, and service reliability
- Coordinate smoke tests and deployment verification with QA / Test Engineers
- Align release windows, dependencies, and risks with Project Managers
- Coordinate operational security controls with Security / Compliance Leads

### Typical Communication
- Pipeline, deployment, and environment updates
- Operational readiness and rollback plans
- Monitoring and post-deployment verification results

---

## Security / Compliance Leads

### Role Summary
Security / Compliance Leads help teams identify security and compliance obligations and verify that appropriate risks and controls are addressed.

### Responsibilities
- Clarify applicable security, privacy, and compliance requirements
- Advise on risk assessment and threat modeling
- Review proposed controls and track remediation or evidence needs
- Escalate significant risks through the agreed security process

### Goals
- Address security and compliance risks early in delivery
- Make control expectations and residual risks visible
- Support secure, trustworthy releases

### Interactions
- Advise Developers and Release / DevOps Engineers on secure implementation and operational controls
- Work with Product Managers on risk trade-offs and requirements
- Coordinate risk milestones and escalation with Project Managers
- Engage stakeholders responsible for compliance decisions when approval is needed

### Typical Communication
- Security and compliance requirements and review findings
- Risk assessments, remediation plans, and control evidence
- Escalations through the security incident or risk process when applicable

---

## Data / Analytics Specialists

### Role Summary
Data / Analytics Specialists help teams define, collect, validate, and interpret evidence about product and project outcomes.

### Responsibilities
- Develop measurement plans aligned with success metrics
- Advise on data capture and instrumentation requirements
- Validate analytics data and reporting for accuracy
- Analyze results and communicate limitations and findings

### Goals
- Make outcomes measurable and inform evidence-based decisions
- Improve confidence in reported metrics
- Help teams learn whether delivered changes achieved intended results

### Interactions
- Partner with Product Managers to define success measures and interpret results
- Work with Developers on instrumentation and data quality
- Coordinate data validation with QA / Test Engineers
- Share analysis with Project Managers and stakeholders for status and outcome reporting

### Typical Communication
- Measurement plans, dashboards, and analysis
- Instrumentation and data-quality requirements
- Findings and metric caveats in product and project reviews

---

## Customer Support / Success Leads

### Role Summary
Customer Support / Success Leads represent customer needs in delivery planning and help prepare teams to support released changes.

### Responsibilities
- Share customer feedback, support trends, and recurring issues
- Identify support documentation, training, and readiness needs
- Prepare support teams for releases and communicate known issues
- Contribute customer-facing information during incidents and follow-up

### Goals
- Improve continuity between product delivery and customer support
- Help customers adopt changes and resolve issues effectively
- Surface customer impact early in prioritization and risk discussions

### Interactions
- Share customer insights with Product Managers to inform priorities and outcomes
- Coordinate support readiness and known issues with Project Managers
- Work with Developers and QA / Test Engineers on issue context and validation
- Align release and incident communications with the responsible project and support stakeholders

### Typical Communication
- Customer feedback summaries and support trends
- Release notes, support guides, and known-issue updates
- Incident communications and customer-impact reports

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

