# Adoption model for different environments

Greenfield, Brownfield, Bluefield, and Greyfield describe implementation conditions—not risk ratings. Apply the same business-led intake and impact-based risk tiering in each, then adapt the rollout method.

| Environment | Typical condition | Governance approach | Low-friction first moves |
|---|---|---|---|
| **Greenfield** | New AI product, workflow, or platform | Build controls into architecture and delivery from the start, select approved patterns | Standard intake in product discovery, secure reference architecture, test gates in CI/CD, owner and monitoring before launch |
| **Brownfield** | Existing systems with known owners and documentation | Extend current SDLC, security, privacy, procurement, and change controls, identify AI-specific gaps | Add AI fields to existing asset/service records, reuse threat models and vendor reviews, prioritize material change and high-impact systems |
| **Bluefield** | Transformation or modernization where old and new operate together | Set migration guardrails and shared accountability across legacy/new components | Map data and decision flow end-to-end, maintain transition inventory, test fallback and rollback, define cutover and legacy retirement criteria |
| **Greyfield** | Shadow use, unknown AI features, fragmented ownership, or limited documentation | Discover, contain, and establish visibility before broad rollout, avoid assuming every unknown use is high impact | Cloud/SaaS and procurement discovery, employee reporting, vendor feature inventory, safe interim rules, triage by data, impact, and autonomy |

## Controls that reduce friction

- Publish a small set of pre-approved architectures, data classes, vendors/models, and low-risk patterns.
- Offer one intake form, one inventory, transparent service targets, and a named point of contact.
- Review privacy, security, legal, and risk in parallel where possible.
- Allow evidence reuse and risk-based sampling for unchanged, low-impact deployments.
- Automate policy checks for identity, data access, logging, model/version, and deployment configuration.
- Give teams clear stop conditions and fast escalation when a use case is outside the pattern.
- Track cycle time and rework alongside risk reduction, simplify controls that add effort without reducing risk.

## Suggested staged path

1. Establish interim visibility and safe-use requirements.
2. Triage unknown or existing uses by potential impact, contain clear unacceptable exposure.
3. Prioritize business-critical and high-impact systems for deeper review.
4. Embed reusable controls into platforms and procurement.
5. Expand approved patterns and monitoring as evidence and capability mature.
