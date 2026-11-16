# Chapter 14 - See What Your Product Does and What It Costs

Resources for the first English edition of *AI Writes Code. You Build the Product.*

## Public examples

### Worked observability task

[Public sample issue #4](https://github.com/Sasan-Yavari/ContractForge-BookEdition/issues/4)

The issue contains the fictional signal map, setup inputs, open decisions, proposed outputs, checks and investigation handoff. It also carries the worked query and investigation material.

It is an unexecuted teaching task and grants no initial authorization. As a live issue, its contents may change.

### Implementation references

- [Processing-failure diagnostics](https://github.com/Sasan-Yavari/ContractForge-BookEdition/blob/book-example-v1/backend/src/main/java/io/contractforge/backend/application/processing/ProcessingFailureDiagnostics.java)
- [Request correlation filter](https://github.com/Sasan-Yavari/ContractForge-BookEdition/blob/book-example-v1/backend/src/main/java/io/contractforge/backend/api/CorrelationIdFilter.java)
- [Data flow](https://github.com/Sasan-Yavari/ContractForge-BookEdition/blob/book-example-v1/docs/architecture/DATA-FLOW.md)
- [Data model](https://github.com/Sasan-Yavari/ContractForge-BookEdition/blob/book-example-v1/docs/architecture/DATA-MODEL.md)

These files are pinned to `book-example-v1`. Request correlation is not a complete distributed trace. Accounting records and emitted metrics are separate evidence.

The invoice setup, disappearing-draft investigation, queries and resolution are fictional teaching examples, not executed monitoring or incident results.

## Sources

The numbers below match the chapter. Access dates are those recorded in the book.

### [1] OpenTelemetry — Signals

[Signals](https://opentelemetry.io/docs/concepts/signals/)

Accessed 11 November 2026.

### [2] OWASP — Logging Cheat Sheet

[Logging Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html)

Accessed 11 November 2026.

### [3] OpenTelemetry — Context propagation

[Context propagation](https://opentelemetry.io/docs/concepts/context-propagation/)

Accessed 11 November 2026.

### [4] Private Development-environment evidence

Private October 2026 records support bounded observations about health, routing and cost.

They do not establish a complete trace or human receipt of the operational alarm. The checks were not rerun for this chapter.

### [5] AWS — Budgets

[Managing your costs with AWS Budgets](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html)

A budget notification is not a spending cap.

Accessed 11 November 2026.

### [6] Prometheus — Metric labels

[Metric and label naming](https://prometheus.io/docs/practices/naming/#labels)

Relevant to keeping labels bounded rather than adding user, draft or request identifiers.

Accessed 11 November 2026.

### [7] Google SRE — Monitoring

[Monitoring distributed systems](https://sre.google/sre-book/monitoring-distributed-systems/)

Supports checking meaningful outcomes and keeping alerts actionable with low noise.

Accessed 11 November 2026.

### [8] Grafana — Visualization, hosted service and alerting

- [Grafana introduction](https://grafana.com/docs/grafana/latest/introduction/)
- [Getting started with Grafana Cloud](https://grafana.com/docs/grafana-cloud/learn-and-build/get-started/learn/)
- [Loki alerting](https://grafana.com/docs/grafana/latest/datasources/loki/alerting/)
- [Alert contact points](https://grafana.com/docs/grafana/latest/alerting/configure-notifications/manage-contact-points/)

Accessed 12 November 2026.

### [9] Datadog — Logs, metrics and monitors

- [Log Explorer](https://docs.datadoghq.com/logs/explorer/)
- [Metrics Explorer](https://docs.datadoghq.com/metrics/explorer/)
- [Log monitors](https://docs.datadoghq.com/monitors/types/log/)
- [Pricing](https://www.datadoghq.com/pricing/)

Accessed 12 November 2026.

### [10] Prometheus — Overview

[Prometheus overview](https://prometheus.io/docs/introduction/overview/)

Accessed 12 November 2026.

### [11] Grafana Loki — LogQL

- [Log queries](https://grafana.com/docs/loki/latest/query/log_queries/)
- [Metric queries](https://grafana.com/docs/loki/latest/query/metric_queries/)

The chapter's query examples are teaching material, not results from a connected Loki instance.

Accessed 12 November 2026.

Tool capabilities, plans and prices can change. These references do not imply that a tool is installed, connected or authorized for the reader's project.

---

[Previous: Chapter 13](https://github.com/Sasan-Yavari/ContractForge-BookEdition/wiki/Chapter%E2%80%9013%E2%80%90v1) | [All chapters](https://github.com/Sasan-Yavari/ContractForge-BookEdition/wiki/Home) | [Next: Chapter 15](https://github.com/Sasan-Yavari/ContractForge-BookEdition/wiki/Chapter%E2%80%9015%E2%80%90v1)