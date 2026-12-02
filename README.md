<p align="center">
  <img src="docs/images/banner.svg" width="100%" alt="Nikos Atsaros, Solutions Architect and Tech Lead">
</p>

<p align="center">
  <b>Solutions Architect & Tech Lead</b> · 13 years of Java and distributed systems · Athens, Greece
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/nikosatsaros/"><img src="https://img.shields.io/badge/LinkedIn-nikosatsaros-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:natsaros@gmail.com"><img src="https://img.shields.io/badge/Email-natsaros%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="Email"></a>
</p>

### About me

I'm a Solutions Architect and Tech Lead at [Accenture](https://www.accenture.com/). I lead the architecture of a reference-data platform for an EU agency's large-scale interoperability systems. The platform serves central systems and the national systems of 27 Member States. I took over the architecture in October 2025, and the team has shipped 10 releases in the 12 months since.

Before that, I spent 7.5 years on a major automotive OEM's production vehicle security-token platform. I joined as a developer and left as co-lead of a 9-person backend team. That platform had 134 releases while I was on it.

Most of that work lives in client repositories, so you won't find it here. Some of what I've built:

### What I've built

* I split a monolith into modules while releases kept shipping. I added API modules per domain, removed dependencies that pointed the wrong way, and split a shared domain library over 11 iterations, with the build green after each one.
* I restructured transaction boundaries across 8 domains. Before each step I pinned the current behaviour with regression tests, and along the way we found and fixed 17 latent defects, such as events sent before their transaction committed.
* I baselined performance against the client's NFRs. An 8-hour soak test ran with zero errors and a p95 of 133 ms against a 1 s target; I then designed the full-volume benchmark.
* I added distributed tracing across gRPC and Kafka, and moved audit events to a direct, buffered pipeline into the client's SIEM, running both paths in parallel before the cutover.
* I restructured the tests for a suite that grew past 10,900 tests: shared test-data builders, and system tests separated from integration tests.

### How I work

I measure before I change anything, add regression tests before I touch behaviour, and keep the build green at every step. I record decisions in ADRs, so the reason stays with the code.

I also use AI coding agents every day, through a spec-first workflow. The strongest model plans, a cheaper model builds, and deterministic checks plus an independent reviewer agent run before anything merges. [Specter](https://github.com/natsaros7/specter) is the public part of that workflow.

### Open source

| Project | Description |
|---------|-------------|
| [**Specter**](https://github.com/natsaros7/specter) | Specs that don't go stale. A spec-first workflow for any AI coding agent: clone it, paste one line, and your agent sets it up. |
| [**Purge**](https://github.com/natsaros7/purge) | A HUD-style system health monitor for macOS, in TypeScript. |
| [**Order placement over JMS**](https://github.com/natsaros7/orderplacementwithqueue) | Proof of concept: order placement across Spring Boot services over ActiveMQ. |
| [**Order placement with events**](https://github.com/natsaros7/orderplacementwithevents) | The same flow with Spring application events, for comparison. |

### Tech I use

**Core:** Java 17/21, Spring Boot, Jakarta EE, Hibernate/JPA, gRPC, Kafka, JMS<br>
**Data:** PostgreSQL, Redis, Oracle, OpenSearch, Flyway/Liquibase<br>
**Platform:** OpenShift, Kubernetes, Helm, Istio, Argo CD, Jenkins<br>
**Observability and identity:** OpenTelemetry, Grafana, Prometheus, Loki, Tempo, Keycloak<br>
**Also:** TypeScript, React, Next.js

### Get in touch

Ask me about refactoring large legacy Java systems, gRPC and Kafka integration design, or running OpenShift in regulated environments. The best way to reach me is [LinkedIn](https://www.linkedin.com/in/nikosatsaros/).
