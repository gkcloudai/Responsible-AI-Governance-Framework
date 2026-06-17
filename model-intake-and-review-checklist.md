# Model Intake and Review Checklist

## Part A: Intake questionnaire

- [ ] Model name and one-line description
- [ ] Business use case and decision it informs
- [ ] Model owner (accountable) and ML/data lead
- [ ] Model type (classification, regression, ranking, generative / LLM, other)
- [ ] Build vs buy vs fine-tune; if external, vendor and model version
- [ ] Data sources and rights to use them
- [ ] Does it use personal or sensitive data? If yes, which categories
- [ ] Does it make or materially influence a consequential decision? (credit, employment, access, safety)
- [ ] Proposed risk tier (see risk-taxonomy.md)

## Part B: Pre-deployment review checklist

### Data
- [ ] Data lineage documented and rights confirmed
- [ ] Training/eval split defined; no leakage
- [ ] Representativeness assessed for the deployment population

### Performance and evaluation
- [ ] Offline evaluation completed against agreed metrics and thresholds
- [ ] Baseline comparison and regression check passed
- [ ] For LLM features: quality, safety, latency, and cost evaluated (see LLM-Platform-Program eval rubric)

### Fairness and bias
- [ ] Subgroup performance analyzed for relevant protected or sensitive groups
- [ ] Disparities documented with mitigation or accepted-risk rationale

### Safety and robustness
- [ ] Failure modes identified; degraded behavior defined
- [ ] Adversarial / prompt-injection considerations addressed (where applicable)
- [ ] Human-in-the-loop defined for consequential decisions

### Security and privacy
- [ ] Access controls and secrets reviewed
- [ ] PII handling and retention reviewed
- [ ] Supply-chain / third-party model risk reviewed

### Operations
- [ ] Monitoring plan: drift, performance, cost, abuse
- [ ] Alert thresholds and owners defined
- [ ] Rollback and kill-switch tested
- [ ] Runbook published

### Sign-off
- [ ] Tier 1: Risk/Compliance accountable sign-off recorded
- [ ] Tier 2: Model owner sign-off with Governance Lead consulted
- [ ] Decision and rationale recorded in the audit log
