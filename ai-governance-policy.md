# AI Governance Policy

## 1. Scope

Applies to all AI and ML systems built, fine-tuned, or operated by the organization, including third-party and generative / LLM systems used in products or internal decisions.

## 2. Principles

1. **Accountability** - every model has a single accountable owner.
2. **Proportionality** - governance rigor scales with risk tier.
3. **Transparency** - decisions, data sources, and limitations are documented.
4. **Human oversight** - consequential decisions keep a human in the loop.
5. **Auditability** - every governance decision is recorded.
6. **Monitoring** - models are monitored for drift, performance, cost, and abuse.

## 3. Requirements by tier

### Tier 1 (High risk)
- Mandatory intake, design review, and pre-deployment gates
- Bias and subgroup analysis with documented mitigation
- Risk/Compliance accountable sign-off before deployment
- Monitoring with defined thresholds; monthly review
- Tested rollback and kill-switch

### Tier 2 (Medium risk)
- Intake and pre-deployment gates
- Evaluation against agreed thresholds with baseline comparison
- Model owner sign-off; Governance Lead consulted
- Monitoring; quarterly review

### Tier 3 (Low risk)
- Self-service intake checklist, logged
- Basic evaluation appropriate to the use case
- Periodic spot check

## 4. Roles and decisions

See `governance-operating-model.md` for roles, forums, and the RACI.

## 5. Exceptions

Exceptions require the accountable Risk owner to record the deviation, rationale, compensating controls, and an expiry date in the audit log.

## 6. Review

This policy is reviewed at least annually and after any significant AI incident.
