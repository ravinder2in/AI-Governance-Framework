# Illustrative use case: customer-support assistant

This example is fictional and for demonstration only. It does not establish a universal risk tier.

## Business goal

Reduce time agents spend searching approved support material while maintaining answer quality and customer trust. Baseline average handling time, resolution rate, escalation rate, and customer satisfaction before pilot.

## Scope and boundaries

The assistant retrieves from approved support documentation and drafts responses for a human agent. It does not autonomously issue refunds, change accounts, or make eligibility decisions. Customer-specific data is limited to what is necessary and authorized.

## Governance work

1. Business owner records the objective, baseline, target, users, and affected customers.
2. System owner registers model/provider, retrieval corpus, integrations, data classes, and version.
3. Security/privacy/legal assess data handling, vendor terms, access paths, retention, and disclosure needs.
4. Team tests answer grounding, unsupported claims, prompt injection in retrieved content, data leakage, access control, and escalation behavior.
5. Release requires citations or source display, agent review/edit, feedback capture, fallback to existing process, monitoring, and incident response.
6. Any addition of autonomous account actions triggers reassessment and new authorization, safety, and human confirmation controls.

## Example measures

Track handling time and quality together; unsupported answer rate; agent edits/overrides; escalation rate; privacy/security events; usage; user feedback; and whether service outcomes improve without harming customer experience. Set thresholds locally and define who acts when crossed.
