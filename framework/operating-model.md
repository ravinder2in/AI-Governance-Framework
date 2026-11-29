# AI Governance operating model

## Purpose

Enable AI use that advances approved business goals while making accountability, compliance, and risk visible and manageable. Governance should create clear paths to responsible use, not become a universal pre-approval bottleneck.

## Executive mandate

The CEO/COO or delegated executive committee sets strategic intent and risk appetite. A named senior sponsor gives the governance body authority, resources, and access to decision-makers. The board or a delegated committee receives periodic reporting on material exposure, value, incidents, and unresolved risk. Oversight does not transfer accountability away from business and system owners.

## AI Governance Council

A standing, cross-functional body typically includes business/product, technology, data, security, privacy, legal, compliance, risk, procurement, HR/workforce, accessibility, and relevant domain experts. Membership scales to organizational size. The council owns the framework and policy, not every implementation task.

### Council responsibilities

- Align AI priorities with business strategy, risk appetite, and approved outcomes.
- Approve policy, risk tiers, minimum control baselines, and exception criteria.
- Resolve cross-functional decisions and escalate material residual risk.
- Review portfolio-level value, risk, incidents, drift, and remediation.
- Fund common capabilities, training, inventories, testing, and monitoring.
- Refresh governance when technology, use, regulation, or threat conditions change.

## Roles and decision rights

| Role | Accountable for | Typical decisions/evidence |
|---|---|---|
| Executive sponsor | Mandate, resources, risk appetite, escalation | Charter, accepted enterprise-level residual risk, board reporting |
| Business/use-case owner | Need, expected benefit, affected stakeholders, operational adoption | Use-case record, outcome metrics, human workflow, go/no-go recommendation |
| AI system owner | End-to-end system operation and lifecycle | System inventory, architecture, testing, monitoring, change and retirement |
| Data owner/steward | Data authorization, quality, lineage, retention | Data approval, source/consent constraints, quality evidence |
| Engineering/platform | Secure design, implementation, integration, release | Architecture, access controls, testing, deployment and rollback evidence |
| Security | Threat assessment, security requirements, incident readiness | Threat model, security review, vulnerability and incident controls |
| Privacy/legal/compliance | Applicable obligations, rights, contracts, notices | Assessments, legal basis, terms, disclosures, records |
| Independent risk/assurance | Challenge and evidence-based review | Testing, control assessment, independent findings |
| Governance lead/secretariat | Intake, triage, decisions, reporting, framework upkeep | Risk register, decision log, metrics, actions |

For small organizations, individuals may hold multiple roles; conflicts and decision authority should still be explicit. Reviewers advise or approve within delegated authority. Business owners remain accountable for purpose and outcome; technical owners remain accountable for operation.

## Risk-tiered decision path

Use impact and context—not the novelty of the model—to determine review depth. Consider: people affected; consequence and reversibility; autonomy and external actions; data sensitivity; scale; exposure; reliance on outputs; third-party dependencies; and legal/sector obligations. Define locally named tiers (for example, low, moderate, high, prohibited) and objective entry criteria. A high-impact or legally restricted use receives specialist and executive review. No numerical score should override a clear red flag.

### Fast paths

- **Pre-approved pattern:** Use an approved model, data class, architecture, and bounded task; record owner and purpose; inherit tested controls.
- **Standard review:** New integration or moderate impact; parallel reviews and reusable evidence.
- **Enhanced review:** High-impact, sensitive, autonomous, externally exposed, or legally complex; deeper assessment and explicit residual-risk decision.
- **Stop/escalate:** Unlawful purpose, prohibited data use, uncontrolled consequential action, or no accountable owner.

## Governance cadence

- Weekly/biweekly: intake triage and time-bound decisions.
- Monthly: exceptions, overdue remediation, incidents, and higher-risk launches.
- Quarterly: portfolio value, risk trends, control performance, policy gaps, and executive reporting.
- Event-driven: material model/data/purpose change, incident, new obligation, or emerging vulnerability.
