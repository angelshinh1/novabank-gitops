# NovaBank GitOps Platform (PRO690 Final PoC)

Desired state for NovaBank's secure GitOps platform on Kubernetes.

| Folder | What it holds | Applied by |
|---|---|---|
| `apps/accounts`, `apps/payments` | Account and payment services | Argo CD |
| `policies` | Kyverno security baseline (privileged, limits, labels) | kubectl (platform team) |
| `policy-tests` | Fraud-detection service: two violating versions and a fixed one | kubectl (demo) |
| `rollouts` | Canary (payments) and Blue/Green (accounts) Argo Rollouts | kubectl |
| `monitoring` | Prometheus scrape config, alert + recording rules, Grafana dashboards | Helm / kubectl |
