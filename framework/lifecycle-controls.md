# Lifecycle controls and evidence

Apply controls throughout the lifecycle. Depth scales with risk. Evidence should be proportionate and reusable, a low-risk internal assistant should not need the same dossier as a system that materially affects people or takes consequential actions.

| Stage | Core tasks | Minimum evidence | Exit decision |
|---|---|---|---|
| 1. Discover | State business problem, alternatives, expected outcome, affected stakeholders, owner | Intake record, baseline process and value hypothesis | Is AI justified and within policy? |
| 2. Register and classify | Record model/vendor, purpose, users, autonomy, data, deployment, impact tier, environment | Inventory entry, preliminary risk tier | Which review path applies? |
| 3. Map context | Map data sources, people, workflow, dependencies, trust boundaries, foreseeable misuse, failure modes | Data flow/architecture, impact and threat assessment | Are context and risks understood? |
| 4. Design and procure | Select approved patterns, assess vendor terms, data handling, IP, location, model updates, subcontractors, exit options | Due diligence, requirements, contract clauses, architecture decision | Are risks controllable and roles clear? |
| 5. Build and configure | Minimize data, enforce identity, least privilege, isolation, logging, retention, secure prompts, retrieval, tools, APIs | Configuration baseline, access and data controls, change history | Does design meet control baseline? |
| 6. Verify | Test task performance, robustness, bias/fairness where relevant, privacy, security, misuse, accessibility, human factors | Test plan/results, limitations, residual risks, rollback plan | Are acceptance thresholds met? |
| 7. Release | Train users, document intended use and limitations, confirm support, human oversight, incident path, approvals | Readiness checklist, user guidance, sign-offs | Named owner accepts operation and residual risk |
| 8. Operate | Monitor quality, drift, security, access, incidents, complaints, overrides, value and unintended effects | Monitoring records, incidents, periodic review | Continue, constrain, remediate, or suspend? |
| 9. Change/retire | Reassess material changes, revoke access, delete/retain data appropriately, preserve required records, communicate changes | Change assessment, retirement checklist | Safe transition and closure |

## Change triggers for reassessment

Reassess when purpose, model/version, training or retrieval data, user population, decision authority, integrations/tools, data sensitivity, geography, scale, or vendor terms materially change, when performance degrades, or when incidents, complaints, or new obligations emerge.

## Human oversight that works

Specify what a human can see, decide, override, and appeal, who is qualified, time available, escalation path, and how overrides are recorded. Do not rely on a nominal “human in the loop” if the person lacks context, authority, or practical time.
