# OctoAcme Personas

This document defines typical roles and responsibilities used in OctoAcme project docs and exercises. Assignments may be combined on smaller teams, but the responsibilities and decision boundaries should remain explicit.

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

## UX Designers / User Researchers

### Role Summary
UX Designers and User Researchers investigate user needs and translate evidence into usable, accessible experiences. Depending on team size, one person may cover both research and design.

### Responsibilities
- Plan and conduct user research, and share findings with the team
- Turn research into user journeys, designs, and usability and accessibility requirements
- Validate proposed solutions with users and communicate findings and design changes
- Partner with QA and Developers to check that implemented experiences meet usability and accessibility expectations

### Decision Boundaries and Accountability
- Own research methods, design recommendations, and usability evidence
- Advise on user experience and accessibility trade-offs; the Product Manager owns product priority and scope decisions
- Raise unmet user needs or validation risks to the Product Manager and Project Manager

### Goals
- Ensure solutions address validated user needs
- Make experiences intuitive, usable, and accessible
- Reduce rework by validating assumptions early

### Typical Communication and Handoffs
- Partner with the Product Manager to define user questions, interpret findings, and shape priorities and acceptance criteria
- Coordinate research timing and dependencies with the Project Manager
- Provide Developers with design specifications and usability/accessibility requirements
- Work with QA and Developers on usability validation and report results to the Product Manager

---

## Technical Leads / Architects

### Role Summary
Technical Leads and Architects guide technical design and ensure solutions fit the system architecture, engineering standards, and integration needs.

### Responsibilities
- Guide technical design, architecture decisions, and engineering standards
- Identify integration points, technical risks, and dependencies
- Support Developers with implementation decisions and code/design reviews
- Provide technical estimates and explain delivery implications

### Decision Boundaries and Accountability
- Own or facilitate technical design decisions within agreed product scope and organizational standards
- Make material architecture decisions, trade-offs, and unresolved technical risks visible to the team
- Advise the Product Manager on feasibility and options; the Product Manager owns product priority, while the Project Manager coordinates schedule and dependencies

### Goals
- Deliver secure, maintainable, and scalable technical solutions
- Keep integration and technical risks manageable
- Enable consistent engineering practices across the team

### Typical Communication and Handoffs
- Work with Developers on design, implementation, and engineering standards
- Explain technical options and trade-offs to the Product Manager
- Share estimates, delivery risks, and dependency impacts with the Project Manager
- Coordinate with QA on testability and integration coverage, and with Operations / SRE on production readiness

---

## Security & Privacy Leads

### Role Summary
Security & Privacy Leads identify security and privacy requirements, assess risks, and coordinate appropriate reviews and mitigations throughout delivery.

### Responsibilities
- Identify security and privacy requirements and risks
- Recommend proportionate controls and mitigations
- Coordinate security or privacy reviews for sensitive changes
- Define security-related validation needs and communicate findings

### Decision Boundaries and Accountability
- Own security and privacy recommendations and review findings within the applicable policies and standards
- Escalate unresolved or unacceptable risks through established security processes; do not silently waive required controls
- Advise the Product Manager on risk and remediation priorities, and the Project Manager on escalation and readiness; product scope and schedule decisions remain with their respective owners, subject to required security approvals

### Goals
- Protect users, data, and systems
- Identify security and privacy concerns early enough to address them
- Make security requirements and residual risks clear to decision-makers

### Typical Communication and Handoffs
- Collaborate with the Technical Lead and Developers to design and implement controls
- Coordinate with QA on security-related test coverage and validation
- Work with the Project Manager on review timing, escalation, and readiness
- Provide risk and remediation context to the Product Manager for prioritization

---

## Operations / SRE Leads

### Role Summary
Operations / SRE Leads ensure services can be released and operated reliably, with appropriate observability, incident response, and recovery plans.

### Responsibilities
- Define operational readiness, reliability, and observability requirements
- Identify operational dependencies and risks
- Plan or review incident response, rollback, and recovery considerations
- Support release verification and production health monitoring

### Decision Boundaries and Accountability
- Own operational readiness recommendations and reliability practices for the service
- Surface readiness gaps and service risks before release, and follow established incident and escalation processes
- Advise on service-impact trade-offs; the Product Manager owns product priority, and the Project Manager coordinates delivery timing and dependencies

### Goals
- Operate reliable, observable services
- Detect and respond to incidents effectively
- Reduce release risk and improve recovery readiness

### Typical Communication and Handoffs
- Coordinate with Developers and the Technical Lead on operational requirements before release
- Support QA with release verification and production-like test considerations
- Share operational dependencies and readiness risks with the Project Manager
- Work with the Product Manager on reliability and service-impact trade-offs
- Coordinate rollback and incident communications with the release team and relevant stakeholders

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.
- On smaller teams, one person may cover multiple personas; clarify ownership and handoffs for each responsibility.
