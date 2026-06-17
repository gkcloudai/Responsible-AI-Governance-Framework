# AI Risk Taxonomy

Use this to tier models and to make sure reviews cover the right categories.

## Risk categories

| Category | Examples |
|---|---|
| Data risk | Poor quality, biased or non-representative data, missing rights, leakage |
| Model risk | Inaccuracy, instability, overfitting, hallucination in generative systems |
| Operational risk | Drift, silent failure, scaling and latency issues, cost runaway |
| Compliance and legal | Regulatory non-compliance, lack of explainability where required, IP and licensing |
| Security risk | Data exfiltration, prompt injection, model theft, adversarial inputs, supply chain |
| Ethical and societal | Unfair outcomes, lack of transparency, harmful or unsafe outputs |

## Risk tiering

| Tier | Definition | Governance |
|---|---|---|
| Tier 1 (High) | Consequential decisions about people (credit, employment, access, safety), or sensitive data at scale | Full review; Model Review Board; Risk/Compliance sign-off; monthly monitoring |
| Tier 2 (Medium) | Material business impact, limited personal-data exposure, human in the loop | Standard review; owner sign-off; Governance Lead consulted; quarterly monitoring |
| Tier 3 (Low) | Internal productivity, low impact, no sensitive data, easily reversible | Lightweight self-service checklist; logged; periodic spot check |

## Severity guidance

Rate likelihood and impact for each relevant category (Low / Medium / High). Any High-impact category on a person-affecting use case pushes the model to Tier 1 regardless of the proposed tier.
