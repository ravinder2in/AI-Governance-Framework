# Practical AI Governance Framework

A configurable, business-led framework for adopting AI safely and at pace. It connects business outcomes to accountable decisions, proportionate controls, and continuous monitoring. It is designed to be tailored to an organization’s size, sector, risk appetite, and legal obligations.

> **Positioning:** This community starter is informed by the NIST AI Risk Management Framework (AI RMF 1.0) and its Playbook. It is not a NIST publication, certification, legal opinion, or substitute for applicable laws and standards. Crosswalks are practical references, not official NIST mappings. Validate current requirements with legal, privacy, security, compliance, and domain experts.

<img width="1672" height="941" alt="Executive AI Governance Framework" src="Images/Executive AI Governance Framework.png" />


## Framework at a glance

1. **Business direction:** Start with a measurable business objective and an accountable business owner.
2. **Governance:** Set policy, risk appetite, decision rights, escalation, and oversight.
3. **Lifecycle controls:** Apply risk-tiered requirements from idea and procurement through build, release, operation, change, and retirement.
4. **Assurance:** Gather evidence, test controls, monitor outcomes, respond to incidents, and improve.
5. **Enablement:** Offer reusable patterns, approved services, training, and fast review paths so teams can move safely without unnecessary friction.

The NIST AI RMF functions—**Govern, Map, Measure, Manage**—are continuous and mutually reinforcing. This framework places them across the lifecycle rather than treating them as a one-time approval gate.

## Repository map

- `framework/operating-model.md` — charter, decision rights, and governance body
- `framework/lifecycle-controls.md` — stage-by-stage tasks and evidence
- `framework/control-catalog.md` — practical control objectives and examples
- `framework/nist-ai-rmf-crosswalk.md` — informative alignment to NIST AI RMF 1.0
- `framework/adoption-model.md` — Greenfield, Brownfield, Bluefield, and Greyfield rollout
- `framework/implementation-roadmap.md` — phased implementation plan and measures
- `templates/` — reusable intake, assessment, decision, exception, readiness, and monitoring templates
- `examples/` — illustrative use case showing the framework in practice

## Start here (first 30 days)

1. Name an executive sponsor and a cross-functional governance lead.
2. Publish a short interim policy: register material AI use, name an owner, classify data, prohibit unapproved sensitive-data use, and route high-impact use for review.
3. Inventory known AI systems, vendors, embedded AI features, pilots, and employee use. Treat the inventory as an evolving view, not a claim of perfect discovery.
4. Select two or three business-priority use cases and pilot the intake, risk tiering, and fast review path.
5. Establish a decision log, escalation path, incident channel, and a small set of adoption and risk measures.
6. Use findings to set the next 90-day control roadmap.

## How to apply

Tailor controls based on impact, data sensitivity, autonomy, scale, affected people, reversibility, and applicable obligations. Use the least burdensome controls that credibly address the risk. Reuse existing security, privacy, procurement, model risk, and product governance where they already work. See [Adoption model](framework/adoption-model.md) for different estate conditions.

## Contributing

Community contributions are welcome. Please read [CONTRIBUTING.md](CONTRIBUTING.md) and [GOVERNANCE.md](GOVERNANCE.md). Open an issue for a proposed change and include its rationale, audience, sources, and potential impact.

## References

- NIST AI RMF 1.0: https://www.nist.gov/itl/ai-risk-management-framework
- NIST AI RMF Playbook: https://airc.nist.gov/AI_RMF_Knowledge_Base/Playbook
- NIST AI RMF Generative AI Profile (NIST AI 600-1): https://doi.org/10.6028/NIST.AI.600-1
- NIST AI RMF FAQ: https://www.nist.gov/itl/ai-risk-management-framework/ai-rmf-faqs

Check the NIST site for current publications and revisions before adopting or citing a version.
