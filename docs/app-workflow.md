# Movie Recommendation Platform — Application Workflow

> This document describes the target application, not features already implemented.
> Keep it updated as the team agrees on requirements and implementation decisions.

## 1. Application goal

Help users discover movies they are likely to enjoy and understand **why** each movie is recommended.

The platform combines:
- **Deep learning:** learns patterns from user–movie interactions.
- **Semantic knowledge:** uses movie characteristics, relationships and user preferences from the knowledge graph.
- **Hybrid recommendations:** combines both sources of information to rank movies and provide understandable explanations.

The main objective is a working end-to-end recommendation experience, not simply a trained model or a movie catalog.

## 2. User workflows

### A. New user — first recommendations

1. The user creates an account or signs in.
2. The user selects preferred genres and/or rates a few familiar movies.
3. The backend saves these preferences and ratings in PostgreSQL.
4. The application generates initial recommendations using the available preferences and semantic information.
5. The user sees a ranked list of movies, with an explanation for each recommendation.

A new user has little or no interaction history. This is the **cold-start problem**. Use available preferences and a simple fallback (such as popular movies) when personalized model predictions are not available. Do not describe a fallback as a fully personalized result.

### B. Returning user — personalized recommendations

1. The user signs in and opens the recommendation page.
2. The backend retrieves the user's latest preferences and interactions.
3. The inference service uses the approved deep learning model and the knowledge graph to generate ranked recommendations.
4. The backend returns movie details, rankings and explanations to the frontend.
5. The user discovers movies, opens their details and can rate them.

### C. Movie discovery and feedback

1. The user browses or searches the movie catalog and opens a movie's details.
2. The user rates a movie, updates preferences or submits feedback on a recommendation.
3. The backend validates and saves the interaction in PostgreSQL.
4. Future recommendation requests use updated information where supported by the engine.
5. Collected feedback becomes available for later model monitoring and retraining.

A rating does not automatically trigger model training. New information can affect recommendations through the semantic component before the deep learning model is retrained.

## 3. Online recommendation workflow

```mermaid
flowchart TD
    User["User"] <--> Web["Web frontend"]
    Web <-->|REST requests and responses| API["Python backend API"]
    API <-->|Catalog, preferences, ratings, feedback| DB[("PostgreSQL")]
    API -->|User context and candidate constraints| Inference["Python inference API"]
    Inference --> Hybrid["Hybrid recommendation engine"]
    Hybrid <-->|Predicted scores if available| Model["Approved deep learning model"]
    Hybrid <-->|Semantic evidence and preferences| KG[("Knowledge graph - Jena Fuseki")]
    Hybrid --> Rank["Rank movies and build evidence-based explanations"]
    Rank --> Inference
    Inference -->|Movie IDs, rankings, explanations| API
```

### How recommendations are generated

1. **Load context:** retrieve current preferences and relevant user interactions.
2. **Score candidates:** use the deep learning model where it supports the user and movie identifiers.
3. **Enrich:** query the knowledge graph for relevant genres, actors, directors and other relationships; apply validated reasoning and fuzzy preference rules.
4. **Rank:** combine or re-rank candidates using model predictions and semantic relevance. Use a defined fallback when needed.
5. **Explain:** generate reasons from evidence actually used by the recommendation engine.
6. **Return:** send the top recommended movies and their explanations to the frontend.

The exact hybrid scoring method and number of recommendations will be decided during model evaluation and integration.

### Example

A user prefers science fiction and highly rates a movie by a particular director. The hybrid engine identifies another science fiction movie by the same director and uses both relationships in its ranking.

A possible explanation is:

> Recommended because it matches your interest in science fiction and shares a director with a movie you rated highly.

Only display those reasons if the relationships are verified and contributed to the recommendation.

## 4. Offline data, training and improvement workflow

```mermaid
flowchart TD
    Sources["MovieLens / TMDB / IMDb"] --> Data["PySpark pipeline: ingest, clean, enrich, validate"]
    Data --> Gold["Versioned curated Parquet datasets - DVC"]
    Gold --> Train["Train and evaluate model"]
    Gold --> Map["Ontology and RDF mapping"]
    Train --> Registry["MLflow: register validated model"]
    Map --> KG["Validated knowledge graph - Fuseki"]
    Registry --> Engine["Hybrid inference service"]
    KG --> Engine
    Engine --> App["Web application"]
    App --> Feedback[("PostgreSQL user feedback")]
    Feedback --> Review["Monitor and validate new data"]
    Review -->|On-demand retraining| Data
```

- Keep the data pipeline and model training separate from live application requests.
- Maintain consistent movie identifiers across the catalog, training datasets and knowledge graph.
- Compare the hybrid engine with the non-hybrid model using the same evaluation protocol.
- Approve new model versions only after evaluation; retain a previous version for rollback.

## 5. Component responsibilities

| Component | Responsibility |
| --- | --- |
| Frontend | Movie discovery, preferences, ratings, recommendation lists and explanations. |
| Backend API | User management, validation, business logic, persistence and communication with inference. |
| PostgreSQL | Application users, movie references, preferences, ratings, interactions and feedback. |
| Inference API | Serve the hybrid engine and return ranked movies with explanations. |
| Deep learning model | Predict recommendation scores using learned interaction patterns. |
| Knowledge graph | Represent and query semantic relationships and support reasoning and explanations. |
| Data pipeline / MLflow / DVC | Prepare and version datasets, track training, evaluate and manage model versions. |

The frontend communicates with the backend rather than accessing the database or inference service directly. The backend applies user authorization and validates inputs before forwarding requests. Never expose secrets or private user data in explanations or logs.

## 6. Minimum successful application (MVP)

An MVP is the smallest usable version that demonstrates the core project objective.

- [ ] A user can create/access an account and express or update preferences.
- [ ] A user can browse/search movies, open details and submit a rating.
- [ ] The backend persists preferences, ratings and feedback.
- [ ] New users receive useful initial recommendations even without historical interactions.
- [ ] Returning users receive ranked hybrid recommendations.
- [ ] Each hybrid recommendation has a clear, verified explanation; any fallback is identified honestly.
- [ ] Empty results and service failures are handled with clear feedback rather than invented recommendations or explanations.
- [ ] The complete workflow passes an end-to-end smoke test (a quick check of essential functionality).
- [ ] The delivered application uses a validated, versioned model and knowledge graph, with a reproducible improvement workflow.

## 7. Development priorities

Use these workflows to guide Jira tasks and acceptance criteria. Build the data, model and knowledge components before integrating the complete hybrid engine. Test each component progressively, then validate the complete user journey.

The project is a movie discovery and recommendation platform, not a streaming service. Payments, social networking and other nonessential features are outside the initial scope. The exact UI, authentication mechanism and recommendation algorithm can be refined during requirements analysis.
