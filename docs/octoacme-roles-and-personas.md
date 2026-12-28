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

## Scrum Masters / Delivery Facilitators

### Role Summary
Scrum Masters or delivery facilitators help the delivery team work effectively by facilitating agreed team practices and addressing impediments. They support delivery flow without replacing the Project Manager's accountability for the overall plan.

### Responsibilities
- Facilitate standups, iteration planning, reviews, and retrospectives when the team uses them
- Help the team identify and resolve impediments, escalating cross-team blockers
- Coach the team on its agreed delivery practices and continuous improvement
- Make workflow issues visible and help the team improve flow

### Goals
- Enable predictable, sustainable delivery
- Reduce avoidable blockers and improve team collaboration

### Typical Communication
- Team ceremonies, project board updates, and impediment tracking
- Regular coordination with the Project Manager on schedule risks and dependencies

### Interactions
- Work with Developers to surface impediments and improve delivery practices.
- Coordinate with the Project Manager, who owns overall plans, risks, and stakeholder reporting; the facilitator focuses on team flow and ceremonies.
- Partner with Product Managers to keep iteration goals aligned with product priorities.

---

## Business Analysts

### Role Summary
Business Analysts clarify business and user needs and translate them into requirements the delivery team can understand and validate.

### Responsibilities
- Elicit and document stakeholder needs, workflows, and constraints
- Refine requirements and acceptance criteria with the Product Manager and delivery team
- Maintain traceability between needs, backlog items, and agreed outcomes
- Identify requirement gaps, assumptions, and process impacts

### Goals
- Ensure the team shares a clear understanding of the problem and expected outcome
- Reduce rework caused by unclear or conflicting requirements

### Typical Communication
- Requirements workshops, backlog refinement, and stakeholder interviews
- Written user stories, process notes, and acceptance criteria

### Interactions
- Work with Product Managers to clarify scope and keep requirements connected to product outcomes.
- Collaborate with Stakeholders to understand needs, and with Developers and QA Leads to make requirements testable.
- Coordinate with Project Managers when requirement changes affect scope, dependencies, or timelines.

---

## UX Researchers / Designers

### Role Summary
UX Researchers and Designers help teams understand users and design usable, accessible experiences that address validated needs.

### Responsibilities
- Plan and conduct user research or usability evaluation appropriate to the project
- Create and validate user flows, prototypes, and interaction designs
- Apply accessibility and usability practices throughout design
- Share research findings and design decisions with the delivery team

### Goals
- Deliver experiences that are useful, usable, and accessible
- Reduce the risk of building solutions that do not meet user needs

### Typical Communication
- Research sessions, design reviews, prototypes, and usability findings
- Collaboration during discovery, backlog refinement, and implementation

### Interactions
- Partner with Product Managers and Stakeholders to frame user problems and evaluate solution options.
- Work with Business Analysts to connect user needs to requirements, and with Developers to ensure designs are feasible and implemented as intended.
- Coordinate usability validation with QA Leads where it complements functional testing.

---

## Technical Leads / Architects

### Role Summary
Technical Leads or Architects guide technical design and help the team make maintainable choices that meet product, security, and operational needs.

### Responsibilities
- Set or communicate technical direction, design constraints, and relevant standards
- Identify architectural risks, technical dependencies, and integration concerns
- Support Developers with design decisions and technical problem-solving
- Review significant technical changes and communicate trade-offs

### Goals
- Enable reliable, secure, and maintainable solutions
- Address technical risks and integration needs early

### Typical Communication
- Technical designs, architecture discussions, code reviews, and risk updates
- Coordination with delivery, security, quality, and operations roles

### Interactions
- Guide Developers while leaving implementation ownership with the team.
- Coordinate with Project Managers on technical dependencies and delivery risks, and with Product Managers on technical trade-offs affecting scope or outcomes.
- Work with Security Leads and Operations / SRE roles to incorporate security and production-readiness requirements.
- Align testability and quality risks with QA Leads.

---

## Release / Change Managers

### Role Summary
Release or Change Managers coordinate release readiness and change communication so that approved changes can be deployed and supported safely.

### Responsibilities
- Coordinate release scope, readiness reviews, approvals, and deployment communications
- Confirm that release notes, verification steps, and rollback or mitigation plans are prepared
- Track release dependencies and readiness actions across participating teams
- Coordinate post-release handoffs and capture release follow-ups

### Goals
- Make releases predictable, well communicated, and recoverable
- Ensure release decisions are based on clear readiness information

### Typical Communication
- Release plans, readiness checklists, change notices, and deployment coordination
- Status updates with delivery teams, support, and stakeholders

### Interactions
- Coordinate with Project Managers on milestone timing and stakeholder updates.
- Gather verification and readiness evidence from Developers and QA Leads; confirm operational readiness with Operations / SRE and security input with Security Leads when relevant.
- Work with Technical Leads on deployment dependencies and rollback options, and communicate approved changes to Stakeholders.

---

## Security Leads / Security Engineers

### Role Summary
Security Leads or Security Engineers help teams identify and manage security risks and meet applicable security requirements throughout delivery.

### Responsibilities
- Advise on security requirements, threat modeling, and risk mitigation
- Coordinate or perform security reviews and testing appropriate to the change
- Communicate findings, required actions, and escalation paths
- Support incident response and security-related release decisions when needed

### Goals
- Reduce security risk without delaying discovery of important issues
- Make security expectations and ownership clear to the delivery team

### Typical Communication
- Threat models, security review findings, remediation tracking, and incident channels
- Design and release-readiness reviews for changes with relevant security impact

### Interactions
- Work with Technical Leads and Developers to incorporate secure design and address findings.
- Coordinate with Project Managers when security risks or mitigations affect scope or schedule.
- Provide relevant security readiness input to Release Managers and Operations / SRE roles; follow the security incident runbook for incidents.

---

## Operations / SRE / On-call Owners

### Role Summary
Operations, Site Reliability Engineering (SRE), or on-call owners ensure services can be deployed, observed, and supported reliably in production.

### Responsibilities
- Define operational readiness needs, including monitoring, alerting, and support ownership
- Review reliability and capacity risks and advise on mitigations
- Support deployment verification and production incident response
- Feed operational findings and recurring issues back into the backlog

### Goals
- Maintain reliable, observable services and clear production support
- Detect and resolve production issues effectively

### Typical Communication
- Operational readiness reviews, dashboards, runbooks, on-call handoffs, and incident channels
- Post-deployment verification and incident follow-up

### Interactions
- Partner with Developers and Technical Leads on observability, reliability, and supportability.
- Coordinate with Release Managers on deployment plans and verification, and with QA Leads on production-like test needs.
- Keep Project Managers informed of operational risks and incidents; work with Security Leads on security-related operational controls and incidents.

---

## QA Leads / Test Managers

### Role Summary
QA Leads or Test Managers coordinate the quality strategy and provide clear evidence about whether changes meet acceptance criteria and release quality expectations.

### Responsibilities
- Define test strategy, coverage, and quality gates with the delivery team
- Coordinate appropriate automated, integration, end-to-end, and manual testing
- Track defects, test risks, and readiness against acceptance criteria
- Identify test environment and data needs, and improve test practices with the team

### Goals
- Detect issues early and provide transparent quality information
- Ensure testing is proportionate to project and release risk

### Typical Communication
- Test plans, defect tracking, quality reports, and release-readiness reviews
- Collaboration during backlog refinement, implementation, and release preparation

### Interactions
- Work with Developers to build testability and resolve defects.
- Collaborate with Product Managers and Business Analysts to make acceptance criteria verifiable.
- Coordinate quality evidence with Release Managers and communicate test risks to Project Managers and Stakeholders.

---

## Applying the Personas

- Assign roles according to project size, risk, and complexity; one person may cover multiple roles when appropriate.
- Make ownership explicit for each responsibility, even when a dedicated persona is not assigned.
- Involve specialist roles early when work has material user experience, technical, security, quality, release, or operational impacts.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

