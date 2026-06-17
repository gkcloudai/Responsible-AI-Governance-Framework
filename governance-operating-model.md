# AI Governance Operating Model

## Roles

| Role | Responsibility |
|---|---|
| Model Owner | Accountable for one model end to end: performance, risk, lifecycle |
| Governance Lead (TPM) | Runs the governance process, gates, cadence, and audit trail |
| ML / Data Lead | Technical correctness, data quality, evaluation rigor |
| Risk and Compliance | Regulatory alignment, model-risk policy, sign-off on high-risk tiers |
| Security | Data protection, access, adversarial and supply-chain risk |
| Business Sponsor | Owns the use case and accepts residual risk |

## Governance forums

- **Model Review Board** (biweekly): reviews intake and pre-deployment submissions for Tier 1 and Tier 2 models; issues go / no-go / conditional decisions.
- **Risk Triage** (weekly, async): tiers new models, routes Tier 3 for lightweight self-service approval.
- **Post-Incident Review** (as needed): reviews model incidents and updates controls.

## Lifecycle gates

```mermaid
flowchart LR
    I[Intake gate<br/>use case + tiering] --> D[Design review<br/>data + approach]
    D --> P[Pre-deployment gate<br/>eval + safety + rollback]
    P --> M[Monitoring<br/>drift + performance + incidents]
    M --> R[Periodic re-review<br/>or retire]
    M -. incident .-> P
```

1. **Intake gate** - register the model, define the use case, assign owner, tier the risk.
2. **Design review** - data sourcing and rights, approach, bias considerations, evaluation plan.
3. **Pre-deployment gate** - evaluation results, safety and bias checks, monitoring plan, rollback plan, sign-offs by tier.
4. **Monitoring** - drift, performance, cost, and incident tracking against thresholds.
5. **Periodic re-review or retire** - re-tier on material change; retire when superseded.

## Governance RACI

R = Responsible, A = Accountable, C = Consulted, I = Informed.

| Activity | Model Owner | Governance Lead | ML/Data Lead | Risk/Compliance | Security | Sponsor |
|---|---|---|---|---|---|---|
| Risk tiering | C | A/R | C | C | C | I |
| Intake submission | A/R | C | C | I | I | C |
| Design review | A | C | R | C | C | I |
| Evaluation and bias testing | A | I | R | C | C | I |
| Pre-deployment sign-off (Tier 1) | R | C | C | A | C | C |
| Pre-deployment sign-off (Tier 2) | A/R | C | C | C | C | I |
| Monitoring and drift response | A/R | C | C | I | I | I |
| Incident review | A | R | C | C | C | I |
| Retire decision | A/R | C | C | C | I | C |

## Cadence

- Risk triage: weekly, async
- Model Review Board: biweekly, 45 minutes
- Tier 1 monitoring review: monthly
- Full portfolio re-review: quarterly
