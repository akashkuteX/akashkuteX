# Akash Kute

**I build backend systems, data-intensive applications, and applied AI tools.**  
M.S. Information Systems, Syracuse University · Previously at Mazecare and S2K Technologies.  
Open to Software Engineer, Backend Engineer, and Applied AI Engineer roles.

[Portfolio](https://www.akashkute.com) · [LinkedIn](https://www.linkedin.com/in/akash-kute) · [Email](mailto:kuteakash51@gmail.com)

- Reduced PostgreSQL query latency from **3.2 s to 280 ms** on a 500K+ row table through indexing.
- Built healthcare SaaS features and APIs supporting **11 clinics**, with tenant isolation and idempotent payment processing.
- Reduced warm code-completion latency by **91.4%** in CodePilot, a local-first AI coding assistant.
- Reduced duplicate payment incidents from approximately **10/month to near zero** across 3K+ monthly transactions.

## Tech stack

<p>
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/python/python-original.svg" alt="Python" title="Python" height="36" width="36" /> &nbsp; &nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/java/java-original.svg" alt="Java" title="Java" height="36" width="36" /> &nbsp; &nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/typescript/typescript-original.svg" alt="TypeScript" title="TypeScript" height="36" width="36" /> &nbsp; &nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/go/go-original-wordmark.svg" alt="Go" title="Go" height="36" width="36" /> &nbsp; &nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/fastapi/fastapi-original.svg" alt="FastAPI" title="FastAPI" height="36" width="36" /> &nbsp; &nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/spring/spring-original.svg" alt="Spring Boot" title="Spring Boot" height="36" width="36" /> &nbsp; &nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/nodejs/nodejs-original.svg" alt="Node.js" title="Node.js" height="36" width="36" /> &nbsp; &nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/postgresql/postgresql-original.svg" alt="PostgreSQL" title="PostgreSQL" height="36" width="36" />
  <br>
  <sub>Python · Java · TypeScript · Go &nbsp; | &nbsp; FastAPI · Spring Boot · Node.js · PostgreSQL</sub>
</p>

<p>
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/redis/redis-original.svg" alt="Redis" title="Redis" height="36" width="36" /> &nbsp; &nbsp;
  <img src="https://cdn.simpleicons.org/apachekafka/9CA3AF" alt="Kafka" title="Kafka" height="36" width="36" /> &nbsp; &nbsp;
  <img src="https://cdn.simpleicons.org/opensearch/6AC1FE" alt="OpenSearch" title="OpenSearch" height="36" width="36" /> &nbsp; &nbsp;
  <img src="https://cdn.simpleicons.org/clickhouse/FFCC01" alt="ClickHouse" title="ClickHouse" height="36" width="36" /> &nbsp; &nbsp;
  <img src="https://cdn.simpleicons.org/ollama/9CA3AF" alt="Ollama" title="Ollama" height="36" width="36" /> &nbsp; &nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/amazonwebservices/amazonwebservices-original-wordmark.svg" alt="AWS" title="AWS" height="36" width="36" /> &nbsp; &nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/docker/docker-original.svg" alt="Docker" title="Docker" height="36" width="36" /> &nbsp; &nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/kubernetes/kubernetes-original.svg" alt="Kubernetes" title="Kubernetes" height="36" width="36" /> &nbsp; &nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/githubactions/githubactions-original.svg" alt="GitHub Actions" title="GitHub Actions" height="36" width="36" />
  <br>
  <sub>Redis · Kafka · OpenSearch · ClickHouse · Ollama · AWS · Docker · Kubernetes · GitHub Actions</sub>
</p>

<sub>Also working with SQL, pgvector, RAG, embeddings, tool calling, and evaluation pipelines.</sub>

## Experience

**Syracuse University — Software Developer, AI Research** · Jun 2026–Present

- Built a Python evaluation pipeline that reduced scoring turnaround by approximately 60% across 25+ runs.

**Mazecare — Software Engineer** · Apr 2023–Jun 2024

- Developed multi-tenant web applications and 15+ REST APIs, reducing clinic onboarding from weeks to days.
- Reduced regression defects by 45% through expanded CI test coverage.

**S2K Technologies — Software Engineer** · Apr 2022–Apr 2023

- Improved P95 latency by 25% on paths serving 10K+ daily requests by resolving an N+1 query pattern.
- Reduced CI/CD pipeline duration by 30% through parallel builds and incremental deployments.

## Open source

| Project | Contribution | Status |
| --- | --- | --- |
| [KubeStellar Console](https://github.com/kubestellar/console) | [#25927](https://github.com/kubestellar/console/pull/25927) — Authored the Hardware Health dashboard card technical reference and changelog fragment. | Merged |
| [Apache Airflow](https://github.com/apache/airflow) | [#79729](https://github.com/apache/airflow/pull/79729) — Migrated task asset validation to asynchronous database sessions, with compatibility and database tests across SQLite, PostgreSQL, and MySQL. | Open |

## Selected projects

### [CodePilot](https://github.com/akashkuteX/CodePilot) — Local AI coding assistant

Local-first AI coding assistant with hybrid code retrieval, source citations, incremental indexing, and controlled agentic edits.

**91.4% reduction in code-completion latency** — 2.58 s to 223.2 ms (warm).

![CodePilot architecture](./codepilot-architecture.png)



### [SmartSearch](https://github.com/akashkuteX/SmartSearch) — AI-powered search and recommendation engine

E-commerce search engine combining lexical and vector retrieval, personalized recommendations, and optional AI-powered query enrichment.

**166.84 ms P95 hybrid search latency** in local benchmarks.

![SmartSearch architecture](./smartsearch-architecture.png)



### [LedgerFlow](https://github.com/akashkuteX/LedgerFlow) — Transaction-safe ledger service

*Python · FastAPI · PostgreSQL · Docker · pytest · Locust*

A double-entry ledger with idempotent transfers, row-level locking, reconciliation, and fault-injection tests.

## Also building

- [TimeTrace](https://github.com/akashkuteX/timetrace) — Distributed event tracing and replay, load-tested at the equivalent of **5M+ events/day**.
- [Schemantic](https://github.com/akashkuteX/Schemantic) — Multi-agent database intelligence for natural-language queries, schema retrieval, SQL validation, and reporting (in development).
