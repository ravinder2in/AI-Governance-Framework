# Control objectives catalog

This catalog gives control outcomes and example evidence. Organizations should map these to existing policies and technical standards. It is not an exhaustive checklist or a claim of regulatory compliance.

| Area | Control objective | Example implementation/evidence |
|---|---|---|
| Strategy and value | Each AI asset serves an approved business objective with measurable outcomes | Sponsor and owner, value hypothesis, baseline, outcome review |
| Accountability | A named owner is responsible for purpose, operation, and lifecycle decisions | Inventory record, RACI, delegated approval and escalation path |
| Inventory and transparency | Material AI use and dependencies can be identified and described | Central register, model/vendor/version, intended use, user notice as appropriate |
| Data governance | Data is authorized, minimized, fit for purpose, protected, and handled under retention rules | Provenance, access, quality, privacy review, retention and deletion evidence |
| Third-party and supply chain | Provider capability, terms, updates, dependencies, and exit risks are assessed | Vendor due diligence, contract review, model/software provenance, change notice |
| Security and resilience | AI components and connected systems resist misuse and recover safely | Threat model, least privilege, secrets management, isolation, backup/rollback, incident playbook |
| Performance and reliability | System meets context-specific acceptance thresholds and limitations are understood | Representative tests, failure analysis, confidence/uncertainty behavior, fallback path |
| Fairness and rights | Potential disparate impacts and affected stakeholder rights are identified and addressed where relevant | Impact assessment, representative evaluation, accessible process, contest/appeal route |
| Human oversight | Humans can meaningfully review or intervene in consequential workflows | Defined authority, training, override and escalation records, usability checks |
| Compliance | Applicable legal, regulatory, contractual, and records requirements are identified | Applicability assessment, notices, approvals, retention and audit records |
| Monitoring and incidents | Harm, drift, security issues, complaints, and value are measured and acted on | Thresholds, dashboards, owner, incident intake, response and corrective actions |
| Change and retirement | Material changes trigger reassessment, retirement is controlled | Change log, reassessment, access revocation, data disposition, archive |

## Generative AI and agentic extensions

For generative and agentic systems, consider prompt injection, unsafe output, hallucinated claims, sensitive-data disclosure, retrieval poisoning, model extraction, tool misuse, excessive autonomy, identity/delegation chains, untrusted MCP/tool servers, cross-agent trust, output provenance, and content rights. Bound tools and permissions, validate inputs/outputs at enforcement points, require confirmation for consequential actions, log tool calls and principal context, test adversarial and misuse cases, maintain a disable/rollback path.

## Risk acceptance

Record the risk, affected parties, evidence, compensating controls, accountable approver, expiry/review date, and conditions. Acceptance must follow delegated authority and applicable law, an exception cannot waive legal requirements.
