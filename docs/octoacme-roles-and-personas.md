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

## QA/Test Leads

### Role Summary
QA/Test Leads own the test strategy and quality gates that determine whether work is ready for release.

### Responsibilities
- Define test plans, coverage targets, and quality gates
- Coordinate functional, integration, and end-to-end testing
- Maintain test automation and report defect trends
- Participate in release readiness and smoke test reviews

### Goals
- Prevent defects from reaching production
- Provide clear, repeatable evidence that acceptance criteria are met
- Reduce cycle time by identifying quality issues early

### Typical Communication
- Work with Developers on testability, reproducible defects, and fixes
- Align acceptance criteria and quality expectations with Product Managers
- Surface quality risks, open defects, and testing dependencies to Project Managers
- Provide release recommendations to Release/DevOps Leads and Stakeholders

---

## UX/Design Leads

### Role Summary
UX/Design Leads represent users throughout discovery and delivery, ensuring solutions are understandable, usable, and consistent.

### Responsibilities
- Lead user research and translate insights into design requirements
- Create interaction flows, prototypes, and interface specifications
- Define usability and accessibility expectations
- Review implementations and validate the final experience

### Goals
- Improve customer usability and adoption
- Resolve design risks before costly implementation
- Maintain consistent experience and accessibility standards

### Typical Communication
- Partner with Product Managers to frame problems and validate proposed solutions
- Collaborate with Developers on feasibility and implementation details
- Define usability expectations for QA/Test Leads
- Consult Stakeholders during discovery and design reviews

---

## Release/DevOps Leads

### Role Summary
Release/DevOps Leads coordinate safe, observable deployments and maintain the operational readiness of delivery pipelines and environments.

### Responsibilities
- Plan deployment and rollback procedures
- Maintain release pipelines and environment readiness
- Coordinate release windows and production smoke tests
- Monitor releases and escalate operational issues

### Goals
- Deliver changes reliably with minimal customer impact
- Reduce deployment lead time and recovery time
- Make release readiness and rollback decisions explicit

### Typical Communication
- Coordinate release candidates and deployment constraints with Developers
- Execute smoke testing and release checks with QA/Test Leads
- Align schedules, risks, and stakeholder notices with Project Managers
- Prepare runbooks and operational handoffs with Support/Operations Leads

---

## Security Leads

### Role Summary
Security Leads ensure that security requirements, threat models, controls, and remediation are addressed throughout the project lifecycle.

### Responsibilities
- Identify security risks and recommend mitigations
- Define security requirements and review sensitive designs
- Coordinate security scanning, findings, and remediation
- Support incident response and security escalation

### Goals
- Reduce exploitable risk and security debt
- Make security tradeoffs visible and time-bound
- Ensure delivery teams and operational owners follow incident practices

### Typical Communication
- Review designs and remediation work with Developers and Release/DevOps Leads
- Explain security tradeoffs and constraints to Product Managers
- Raise release-blocking risks and remediation dependencies to Project Managers
- Coordinate incidents and customer impact with Support/Operations Leads

---

## Support/Operations Leads

### Role Summary
Support/Operations Leads connect delivery work to production operations and customer experience. They prepare teams to support, monitor, and respond to changes.

### Responsibilities
- Create and maintain support procedures and runbooks
- Prepare support teams for launches and known issues
- Coordinate monitoring, incident triage, and escalation
- Feed customer and operational feedback into future planning

### Goals
- Reduce operational surprise and mean time to recovery
- Keep support teams prepared for releases and incidents
- Ensure customer impact informs prioritization and rollout decisions

### Typical Communication
- Coordinate deployment readiness and rollback procedures with Release/DevOps Leads
- Provide customer-impact information and incident feedback to Product Managers
- Communicate rollout risks, support needs, and escalation plans to Project Managers
- Validate known issues and resolution steps with QA/Test Leads and Developers

---

## Data/Analytics Leads

### Role Summary
Data/Analytics Leads ensure that project outcomes are measurable, instrumentation is appropriate, and results are interpreted consistently.

### Responsibilities
- Define measurement plans and success-metric definitions
- Validate event tracking and data quality requirements
- Analyze results and report outcomes, trends, and limitations
- Recommend follow-up experiments or improvements

### Goals
- Produce reliable evidence of customer and business impact
- Make success criteria measurable before implementation
- Improve decisions through timely, understandable analysis

### Typical Communication
- Partner with Product Managers to define and interpret success metrics
- Work with Developers on instrumentation, telemetry, and data availability
- Provide reporting plans and progress updates to Project Managers
- Share findings and implications with Stakeholders

---

## Responsibility Summary

The following matrix provides a starting point for clarifying ownership. The Project Manager and Product Manager should confirm role assignments at project initiation and update them when scope or team structure changes.

| Activity | Accountable role | Responsible roles | Consulted roles | Informed roles |
|---|---|---|---|---|
| Backlog and acceptance criteria | Product Manager | Product Manager, UX/Design Lead | Developers, QA/Test Lead, Stakeholders | Project Manager |
| Architecture and technical decisions | Developers | Developers | Product Manager, Security Lead, Release/DevOps Lead | Project Manager, QA/Test Lead |
| Test strategy and quality gates | QA/Test Lead | QA/Test Lead, Developers | Product Manager, UX/Design Lead | Project Manager, Release/DevOps Lead |
| UX and usability validation | UX/Design Lead | UX/Design Lead | Product Manager, Developers, QA/Test Lead | Stakeholders |
| Security review and remediation | Security Lead | Developers, Release/DevOps Lead | Product Manager, Project Manager | Support/Operations Lead |
| Release planning and deployment | Release/DevOps Lead | Release/DevOps Lead, Developers | QA/Test Lead, Project Manager | Support/Operations Lead, Stakeholders |
| Operational readiness and support | Support/Operations Lead | Support/Operations Lead, Release/DevOps Lead | Developers, QA/Test Lead | Product Manager, Project Manager |
| Success metrics and outcome reporting | Product Manager | Data/Analytics Lead | UX/Design Lead, Stakeholders | Project Manager, Developers |

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

