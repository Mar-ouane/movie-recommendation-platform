# Movie Recommendation Platform

**A hybrid and explainable movie recommendation system**

**Hybrid and explainable movie recommendation platform using:** 
- **Deep Learning**
- **Big Data**
- **Knowledge Graphs**
- **DevOps/MLOps.**

Multidisciplinary project · ENSA Khouribga · Academic year 2026–2027

> Project status: planning and implementation roadmap. The architecture, services and workflows below describe the intended system, not features already deployed.

## Overview

The platform helps users discover movies based on their preferences and previous interactions. It combines a deep learning recommender with a semantic knowledge graph to produce personalized recommendations and explain why each movie is suggested.

Rather than relying on rating predictions alone, the hybrid engine uses relationships between movies, genres, directors, actors and user preferences to enrich recommendations with relevant semantic evidence.

### Core features

- Browse and search movies, view details and express preferences.
- Rate movies and receive personalized, ranked recommendations.
- View human-readable explanations grounded in the knowledge graph.
- Collect user interactions and feedback to support future model improvement.
- Reproduce data processing, model training and controlled application deployments.

## System architecture

```mermaid
flowchart TD
    Sources["MovieLens / TMDB / IMDb"] --> Data["Python + PySpark data pipeline"]
    Data --> Store["Versioned Parquet datasets (DVC)"]
    Store --> DL["Deep learning training"]
    DL --> Registry["MLflow model registry"]
    Store --> Mapping["Ontology and RDF mapping"]
    Mapping --> KG["Jena Fuseki / TDB2 knowledge graph"]
    Registry --> Hybrid["Hybrid recommendation engine"]
    KG --> Hybrid
    Hybrid --> Inference["Python model inference API"]
    Web["Web frontend"] <--> API["Python backend API"]
    API <--> Inference
    API <--> DB["PostgreSQL: users, movies, ratings, feedback"]
    DB --> Retrain["On-demand retraining workflow"]
    Retrain --> Data
```

The backend manages application data and business logic; the model inference API serves the hybrid engine independently. The graph provides semantic evidence for recommendations. User feedback is collected by the backend and reused by the retraining workflow after validation.

## Technology stack

| Area | Tools and approach |
| --- | --- |
| Data sources | MovieLens, TMDB, IMDb |
| Data engineering | Python, Apache Spark / PySpark, Spark SQL, Jupyter, Parquet, DVC |
| Deep learning | Python, PyTorch or TensorFlow (final choice during requirements analysis), MLflow for experiment tracking and model versioning |
| Knowledge engineering | Protégé, RDF/OWL, RDFLib, Apache Jena Fuseki with TDB2, SPARQL, configured Jena reasoning and Python fuzzy logic |
| Application | Python backend and separate Python inference service; FastAPI recommended for both; PostgreSQL; JavaScript/TypeScript frontend (React recommended) |
| Code quality and testing | Pytest, Ruff/pre-commit (recommended), essential automated checks and application smoke test |
| DevSecOps | Git, GitHub, GitHub Actions, Docker, Docker Compose, GHCR, GitHub Secrets, basic dependency and secret scanning |
| Monitoring and scaling | Python logging, Prometheus, Grafana, Locust, Kubernetes (local Minikube cluster) |
| MLOps | Existing MLflow and DVC setup, feedback analysis, on-demand retraining, controlled model updates and rollback |

Optional tools should be introduced only when needed: Optuna for tuning, scikit-fuzzy for fuzzy rules, Evidently for drift monitoring, and Redis for an identified caching bottleneck. No Airflow, Neo4j or Node.js backend is planned. The final deep learning framework and frontend framework remain to be confirmed.

## Project workflow

### 1. Data preparation

Collect source datasets and keep raw data unchanged. Use Spark for exploration, cleaning, deduplication, transformation, cross-source joins and metadata enrichment. Validate schema, completeness, uniqueness, valid ranges and referential integrity before publishing versioned Parquet datasets.

Organize data into raw (Bronze), cleaned (Silver) and curated (Gold) layers. Implement a modular Python/PySpark pipeline runnable on demand. Document source versions and follow the data providers' terms; do not commit credentials, private interactions or restricted raw datasets to Git.

### 2. Recommendation and semantic knowledge

- Prepare leakage-free train, validation and test datasets; prefer temporal splitting when appropriate.
- Train a baseline and a deep learning model, tune on validation data, compare on held-out test data and track experiments in MLflow.
- Design the film ontology in Protégé and generate the knowledge graph automatically from curated data. Use SPARQL, configured reasoning and fuzzy preferences to retrieve semantic evidence.
- Combine deep learning predictions and semantic knowledge; compare the hybrid approach with the non-hybrid model using the same evaluation protocol.
- Generate explanations based on actual evidence used by the system, not fabricated reasons. Evaluate ranking with metrics such as Precision@K, Recall@K and NDCG@K; use RMSE/MAE only for rating prediction when relevant.

### 3. Application and model lifecycle

Build the PostgreSQL database, Python backend, Python model inference API and web frontend. The backend stores ratings, preferences and feedback. The inference service returns ranked recommendations and corresponding explanations. Validate the integrated flow with a quick smoke test.

Reuse MLflow and DVC for on-demand retraining. Analyze available feedback and monitoring signals, prepare updated data, retrain, evaluate candidate models and register approved versions. Promote a model only after validation and retain a previous version for rollback. Monitoring real recommendation quality requires sufficient feedback.

### 4. Delivery and performance

Run the initial application using Docker Compose and extend the existing CI/CD pipeline to publish and deploy service images to a reachable environment. Monitor application health, latency, errors, logs and resources separately from model quality and drift.

Use simple load tests to identify actual bottlenecks; optimize where justified, then demonstrate basic service replication and scaling on a local Kubernetes cluster. Reassess performance against the baseline. A local cluster demonstrates orchestration and scaling behavior within available machine resources, not production-scale capacity.

## Development workflow

Jira tracks the requirements and the delivery backlog. GitHub tracks code and collaboration.

1. Select a Task from the Jira backlog and agree on its scope and acceptance criteria.
2. Create a short-lived feature or fix branch from the latest `main`.
3. Implement the change, essential tests and relevant documentation together.
4. Open a pull request referencing the Jira task (for example, the task key in the PR title).
5. Run GitHub Actions checks: linting, formatting, relevant tests and security checks. Resolve failures and review the change.
6. Merge only after required checks and review pass; update the Jira task.

```mermaid
flowchart LR
    Jira["Jira task"] --> Branch["Git branch"]
    Branch --> Develop["Code + tests + docs"]
    Develop --> PR["Pull request"]
    PR --> CI["CI checks + review"]
    CI --> Merge["Merge to main"]
    Merge --> CD["Build / publish / deploy"]
```

### Definition of Done

- Implementation meets the task acceptance criteria.
- Essential tests and code-quality checks pass, where applicable.
- Secrets are not committed and relevant documentation is updated.
- Required CI checks and pull request review pass before merging.
- Relevant datasets, models or knowledge artifacts are versioned when changed.
- The corresponding Jira task is updated.

The initial DevSecOps epic prepares the test structure and CI checks only. Actual component tests are written progressively during development, not as a separate testing phase.

## Project roadmap

| Epic | Focus | Tasks | Expected outcome |
| --- | --- | ---: | --- |
| 1 — Requirements Analysis and Project Planning | Requirements, data sources, stack, architecture | 6 | Agreed project scope and design |
| 2 — Foundation and DevSecOps | Git, environment, quality, security and CI/CD | 6 | Reproducible development foundation |
| 3 — Big Data Processing and Data Preparation | Ingestion, EDA, cleaning, joins, quality, versioning | 7 | Validated, versioned datasets and pipeline |
| 4 — Deep Learning and Recommendation System | Baseline, training, tuning, evaluation | 6 | Versioned inference-ready model |
| 5 — Ontology and Knowledge Graph | OWL, RDF, reasoning, fuzzy logic, queries | 6 | Validated queryable knowledge base |
| 6 — Application Development and Integration | Hybrid engine, explanation, DB, APIs, UI | 7 | Integrated functional web application |
| 7 — MLOps and Model Lifecycle Management | Monitoring, feedback analysis, retraining, rollback | 3 | Reproducible model lifecycle |
| 8 — Deployment and Application Monitoring | Deployment, CI/CD, logging, monitoring | 3 | Deployable and observable application |
| 9 — Scalability and Performance Optimization | Load testing, targeted optimization, local Kubernetes | 3 | Basic demonstrated service scalability |
| 10 — Project Finalization and Documentation | Guides, runbooks, validation, report and demo | 3 | Completed academic and technical delivery |
| | **Total** | **50** | **10 epics** |

Epics 4 and 5 can progress in parallel after validated datasets are available. Both must be ready before hybrid integration. Detailed documentation and CI/CD are maintained across the entire project.

## Getting started

The intended prerequisites are Git, Python, a compatible Java runtime for Spark/Jena, Docker with Compose, and the selected frontend build tooling. Minikube and kubectl are needed only for the final scaling demonstration.

The first setup task will establish the repository structure, dependency files, environment variable template and Docker Compose configuration. Exact installation commands, supported versions and how to start each service will be added once those files exist. Keep local secrets in ignored environment files and CI secrets in GitHub Secrets. Never commit API keys or dataset access credentials.

## Documentation and deliverables

Maintain the technical architecture, API and data documentation, installation and user guides, and operational runbooks throughout development. Runbooks should cover starting and deploying services, troubleshooting, recovery, retraining and model rollback.

Final deliverables: source code and configuration, versioned data/model/knowledge artifacts or reproducible access instructions, evaluation evidence, technical report, user guide and project demonstration.

### Scope and constraints

This is a local-first academic project. Permanent cloud infrastructure, distributed production clusters, advanced autoscaling and orchestration platforms are not required. The project deliberately chooses Python for backend services instead of Node.js as mentioned in the original academic specification; confirm this change with the supervisor during requirements analysis. JavaScript/TypeScript is retained for the web interface.
