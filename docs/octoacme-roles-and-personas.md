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

## Technical Leads

### Role Summary
Technical Leads set technical direction, guide design decisions, and promote maintainable, secure, and operable solutions across the delivery lifecycle.

### Responsibilities
- Define architecture and technical guardrails with the delivery team
- Lead solution and design discussions
- Identify system-level technical risks and dependencies
- Guide estimates, implementation approaches, and testability
- Review significant changes and support incident analysis

### Goals
- Deliver reliable, maintainable, and scalable solutions
- Make technical trade-offs explicit and aligned with product outcomes
- Reduce preventable integration, operational, and security issues

### Typical Communication
- Technical design reviews with Developers and Product Managers
- Planning sessions with Project Managers to clarify estimates and dependencies
- Architecture and risk updates for stakeholders

### Interaction with Existing Roles
Technical Leads partner with Developers on implementation choices and code quality, with Product Managers on technical feasibility and sequencing, and with Project Managers on estimates, dependencies, delivery risks, and escalation. They support QA with testability and technical risk coverage.

---

## QA / Test Leads

### Role Summary
QA and Test Leads own the quality strategy and coordinate testing activities that verify acceptance criteria and release readiness.

### Responsibilities
- Define test scope, levels, and automation priorities
- Coordinate functional, integration, performance, and security testing
- Review acceptance criteria for testability
- Track defects and quality risks
- Recommend go/no-go decisions within the team's release process

### Goals
- Prevent defects from reaching production
- Provide timely, evidence-based quality signals
- Improve automated coverage and feedback loops

### Typical Communication
- Test planning and defect triage with Developers
- Acceptance clarification with Product Managers
- Quality and release-readiness updates with Project Managers

### Interaction with Existing Roles
QA/Test Leads work with Developers to improve testability and address defects, with Product Managers to ensure tests reflect customer outcomes and acceptance criteria, and with Project Managers to communicate quality risks and release gates. They may coordinate security testing with a Security Lead and deployment verification with a Release Manager.

---

## UX / Product Designers

### Role Summary
UX and Product Designers turn customer needs and product problems into usable, coherent experiences and validate solutions with evidence.

### Responsibilities
- Plan and conduct user research and usability validation
- Create workflows, prototypes, and interaction specifications
- Establish and apply design patterns and accessibility expectations
- Evaluate implementation fidelity and usability
- Communicate customer evidence to delivery and leadership audiences

### Goals
- Improve usability, accessibility, and customer value
- Reduce uncertainty before large implementation investments
- Deliver consistent experiences across product surfaces

### Typical Communication
- Discovery and prioritization workshops with Product Managers
- Design reviews and implementation guidance with Developers and Technical Leads
- Usability findings and risk updates with Project Managers and stakeholders

### Interaction with Existing Roles
UX/Product Designers partner with Product Managers to prioritize customer problems and define solution options, with Developers and Technical Leads to ensure feasibility and implementation quality, and with Project Managers to plan research and design dependencies. QA/Test Leads validate usability and accessibility criteria; Customer Success representatives provide post-release feedback.

---

## Scrum Masters / Agile Delivery Facilitators

### Role Summary
Scrum Masters and Agile Delivery Facilitators improve the team's delivery system by facilitating ceremonies, removing process impediments, and promoting continuous improvement.

### Responsibilities
- Facilitate backlog, planning, standup, review, and retrospective activities
- Surface and help resolve team-level impediments
- Encourage transparent metrics and healthy team practices
- Promote agreed ways of working and iterative improvement
- Support coaching for clear ownership and effective collaboration

### Goals
- Improve predictability, flow, and team effectiveness
- Reduce avoidable meetings and process friction
- Build a culture of inspection and adaptation

### Typical Communication
- Daily facilitation and impediment follow-up with Developers and QA
- Backlog-readiness discussions with Product Managers
- Delivery-health updates with Project Managers

### Interaction with Existing Roles
Scrum Masters/Agile Delivery Facilitators support Product Managers and the team in preparing actionable backlog items, coordinate delivery impediments and process risks with Project Managers, and help Developers and QA use team agreements consistently. They do not replace Product or Project Manager accountability for prioritization or delivery commitments.

---

## Release Managers / Deployment Leads

### Role Summary
Release Managers or Deployment Leads coordinate the activities and evidence required to deploy changes safely and communicate outcomes.

### Responsibilities
- Plan release windows, sequencing, dependencies, and approvals
- Coordinate release notes and stakeholder announcements
- Maintain rollback and contingency procedures
- Verify deployment and post-deployment health
- Track unresolved release risks and follow-up actions

### Goals
- Deliver reliable releases with minimal customer disruption
- Make rollback and recovery decisions clear
- Improve deployment automation and repeatability

### Typical Communication
- Deployment and rollback planning with Technical Leads and Developers
- Release-gate discussions with QA/Test Leads and Product Managers
- Scheduling and stakeholder communications with Project Managers

### Interaction with Existing Roles
Release Managers/Deployment Leads work with Technical Leads and Developers on deployment design, with QA/Test Leads on verification gates, and with Product Managers on release scope and customer impact. They partner with Project Managers to schedule work, document risks, and announce releases; Security Leads may be consulted for exceptional or high-risk deployments.

---

## Security Leads

### Role Summary
Security Leads establish security expectations, advise on risk treatment, and coordinate security reviews across delivery and operations.

### Responsibilities
- Define applicable security requirements and controls
- Facilitate threat modeling and security risk reviews
- Coordinate vulnerability assessment and remediation
- Support incident response and security escalation
- Advise on secure design, implementation, and release decisions

### Goals
- Reduce exploitable risk and compliance gaps
- Make security risks visible and owned
- Integrate preventive and detective controls into delivery

### Typical Communication
- Threat and remediation reviews with Technical Leads and Developers
- Security test planning with QA/Test Leads
- Risk and escalation updates with Project Managers and stakeholders

### Interaction with Existing Roles
Security Leads collaborate with Technical Leads and Developers on secure architecture and remediation, with QA/Test Leads on security verification, and with Project Managers on dependencies, timing, and escalation. They advise Product Managers on customer and business risk and coordinate with Release Managers when deployments require additional safeguards.

---

## Customer Success / Support Representatives

### Role Summary
Customer Success and Support Representatives represent customer and operational feedback during planning and after release.

### Responsibilities
- Share support trends, adoption signals, and customer needs
- Identify likely migration, training, documentation, or support impacts
- Validate communications and enablement materials
- Coordinate customer-facing issue response
- Feed qualitative and operational evidence into backlog planning

### Goals
- Improve adoption and customer confidence
- Reduce support friction and avoidable escalations
- Provide timely feedback about real-world outcomes

### Typical Communication
- Customer-impact reviews with Product Managers and UX/Product Designers
- Launch-readiness and support coordination with Release Managers
- Status and risk updates with Project Managers and stakeholders

### Interaction with Existing Roles
Customer Success/Support Representatives provide evidence to Product Managers for prioritization and to UX/Product Designers for usability improvements. They coordinate launch readiness and customer communications with Release Managers, surface post-release risks to Project Managers, and help Developers and QA understand support scenarios and regression concerns.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

