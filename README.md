# LLM Reliability Scorer
### AI-Powered Reliability Evaluation and Trust Scoring Engine for Large Language Models

<p align="center">

**Evaluate. Measure. Validate. Trust AI.**

An intelligent AI reliability evaluation platform designed to assess the quality, factual accuracy, consistency, evidence support, and uncertainty of Large Language Model (LLM) generated responses.

</p>

---

## 1. Overview

Large Language Models have transformed the way applications generate text, answer questions, summarize information, and perform complex reasoning tasks. However, despite their capabilities, LLMs can produce unreliable information, hallucinated facts, contradictory statements, unsupported conclusions, and overconfident answers.

Traditional evaluation methods often focus on language quality, semantic similarity, or benchmark accuracy. These metrics alone cannot determine whether an AI-generated response is actually trustworthy.

**LLM Reliability Scorer** addresses this challenge by providing a systematic framework for evaluating the reliability of AI-generated content.

The platform analyzes generated responses across multiple evaluation dimensions, assigns individual reliability scores, identifies potential risks, and calculates an overall reliability score.

It transforms subjective AI response evaluation into a measurable, explainable, and reproducible process.

### Core Objective

Build an intelligent evaluation engine that answers five important questions:

1. Is the generated response factually correct?
2. Are its claims supported by reliable evidence?
3. Is the response logically consistent?
4. Does the model communicate uncertainty appropriately?
5. Is the response reliable enough for its intended use case?

The final output is an interpretable reliability report containing numerical scores, evaluation explanations, detected issues, and improvement recommendations.

---

## 2. Problem Statement

LLMs are probabilistic systems. They generate responses based on learned patterns and contextual information rather than guaranteed factual knowledge.

This introduces several reliability challenges:

- **Hallucination:** Generating information that sounds convincing but is incorrect or fabricated.
- **Unsupported Claims:** Presenting statements without sufficient evidence.
- **Contradictions:** Producing statements that conflict with one another.
- **Overconfidence:** Expressing uncertain information as established fact.
- **Context Misalignment:** Providing answers that do not accurately address the original question.
- **Inconsistent Responses:** Generating different answers to similar questions without a meaningful reason.
- **Evaluation Difficulty:** Lack of a unified framework for measuring multiple dimensions of response reliability.

### Proposed Solution

LLM Reliability Scorer introduces a multi-dimensional evaluation pipeline that analyzes AI-generated responses using:

- Evidence and claim analysis.
- Factual consistency evaluation.
- Semantic similarity.
- Context relevance.
- Uncertainty and confidence assessment.
- Explainable reliability scoring.
- Risk classification and recommendations.

Instead of simply determining whether an answer is good or bad, the system explains **why a response is reliable or unreliable.**

---

## 3. Key Features

### 3.1 Multi-Dimensional Reliability Evaluation

Evaluate AI-generated responses using independent reliability dimensions.

| Evaluation Dimension | Description |
|---|---|
| Factual Accuracy | Measures the factual correctness of generated claims against available reference information. |
| Evidence Support | Evaluates whether claims are supported by the provided evidence or source material. |
| Logical Consistency | Identifies contradictions and inconsistencies within the response. |
| Context Relevance | Measures how closely the response addresses the original query and context. |
| Uncertainty Calibration | Evaluates whether the response appropriately communicates uncertainty. |
| Completeness | Checks whether important aspects of the requested answer are covered. |

### 3.2 Overall Reliability Score

The system combines individual evaluation scores into an overall reliability score ranging from 0 to 100.

Example:

| Dimension | Example Score |
|---|---:|
| Factual Accuracy | 92 |
| Evidence Support | 85 |
| Logical Consistency | 94 |
| Context Relevance | 96 |
| Uncertainty Calibration | 78 |
| Completeness | 88 |
| **Overall Reliability** | **89** |

The scoring weights are configurable and should be calibrated against evaluation datasets rather than treated as universal measures of truth.

### 3.3 Hallucination Detection

Identify potentially hallucinated or unsupported information.

The system can:

- Extract individual claims from generated responses.
- Compare claims against available reference evidence.
- Identify unsupported statements.
- Flag potentially fabricated information.
- Highlight suspicious factual assertions.
- Generate explanations for detected risks.

### 3.4 Evidence-Based Evaluation

Evidence evaluation determines whether generated claims are supported by the available context.

The system distinguishes between:

- Supported claims.
- Partially supported claims.
- Contradicted claims.
- Unsupported claims.
- Claims that cannot be verified using available information.

This distinction helps prevent the system from treating missing evidence as automatic proof that a statement is false.

### 3.5 Explainable AI Reliability Reports

Every evaluation should provide more than a numerical score.

The platform generates:

- Overall reliability score.
- Individual dimension scores.
- Detected reliability issues.
- Supporting evaluation evidence.
- Risk classification.
- Explanation of scoring decisions.
- Suggested response improvements.

### 3.6 Interactive Evaluation Dashboard

The React frontend provides an interactive interface for:

- Submitting questions and AI-generated responses.
- Adding reference context.
- Running reliability evaluations.
- Viewing individual evaluation scores.
- Exploring evaluation history.
- Comparing reliability reports.
- Visualizing reliability trends.

### 3.7 Evaluation History

Store previous evaluations in a relational database.

Users can revisit previous results, compare evaluation outcomes, and analyze changes in response reliability.

### 3.8 API-Based Architecture

The backend exposes REST APIs, allowing other applications to integrate reliability evaluation into their AI workflows.

---

## 4. System Architecture

The platform follows a modular architecture that separates the user interface, API layer, reliability evaluation engine, LLM integration, and persistent storage.

```text
                   USER
                    |
                    v
          +----------------------+
          |    React Frontend   |
          |   Evaluation UI     |
          |   Analytics Panel   |
          +----------------------+
                    |
                    v
          +----------------------+
          |   FastAPI Backend   |
          |   REST API Layer    |
          +----------------------+
                    |
                    v
          +----------------------+
          | Evaluation Manager  |
          |  Pipeline Control   |
          +----------------------+
                    |
          +---------+----------+
          |         |          |
          v         v          v
     +---------+ +---------+ +---------+
     | Factual | | Evidence| | Context |
     | Analysis| | Analysis| | Analysis|
     +---------+ +---------+ +---------+
          |         |          |
          +---------+----------+
                    |
                    v
          +----------------------+
          | Consistency &        |
          | Uncertainty Analysis |
          +----------------------+
                    |
                    v
          +----------------------+
          | Reliability Scoring |
          |    Aggregation      |
          +----------------------+
                    |
                    v
          +----------------------+
          | Explainable Report  |
          | Risk Classification |
          +----------------------+
                    |
          +---------+----------+
          |                    |
          v                    v
   +-------------+      +-------------+
   | PostgreSQL  |      | Gemini API  |
   | Database    |      | LLM Analysis|
   +-------------+      +-------------+
```

### Architecture Components

**1. Frontend Layer**

Responsible for collecting user inputs, presenting evaluation results, and visualizing reliability metrics.

**2. Backend Layer**

Handles authentication where implemented, request validation, evaluation orchestration, business logic, and API communication.

**3. Reliability Evaluation Engine**

Contains independent evaluation modules responsible for assessing different reliability dimensions.

**4. LLM Integration Layer**

Uses an external LLM API, such as Google Gemini, for structured semantic analysis and explanation generation.

**5. Database Layer**

Stores evaluation requests, scores, reports, and historical evaluation information.

---

## 5. Reliability Scoring Methodology

The central component of the platform is the reliability scoring engine.

Each evaluation dimension produces an individual score between 0 and 100.

### 5.1 Individual Dimension Scoring

Let:

- F = Factual Accuracy Score
- E = Evidence Support Score
- C = Logical Consistency Score
- R = Context Relevance Score
- U = Uncertainty Calibration Score
- M = Completeness Score

An illustrative weighted reliability formula is:

\[
S = 0.25F + 0.20E + 0.15C
+ 0.15R + 0.15U + 0.10M
\]

Where:

- S represents the overall reliability score.
- Each dimension is normalized to a range of 0–100.
- Weights represent configurable evaluation priorities.

The weights should be validated experimentally using human-annotated evaluation examples.

### 5.2 Reliability Classification

An example classification policy:

| Score | Classification | Interpretation |
|---|---|---|
| 90–100 | Highly Reliable | Strong evaluation results across dimensions. |
| 75–89 | Reliable | Generally strong, with some limitations. |
| 60–74 | Moderate | Noticeable reliability concerns. |
| 40–59 | Low Reliability | Multiple evaluation weaknesses. |
| 0–39 | Critical | Significant reliability concerns. |

These thresholds are configurable decision rules, not universal guarantees of correctness.

### 5.3 Claim-Level Evaluation

Instead of evaluating an entire paragraph as one unit, the system can divide a response into individual factual claims.

Example:

**Generated Response:**

"Python was released in 1991. It was developed by Guido van Rossum. Python is primarily used for web development."

The evaluation engine extracts individual claims:

| Claim | Evaluation |
|---|---|
| Python was released in 1991. | Supported |
| Python was developed by Guido van Rossum. | Supported |
| Python is primarily used for web development. | Oversimplified / Requires qualification |

Each claim can be evaluated independently before generating the final reliability report.

### 5.4 Uncertainty Calibration

A reliable AI system should distinguish between information it can support and information it cannot verify.

The uncertainty evaluation module examines:

- Confidence expressed in generated language.
- Availability of supporting evidence.
- Appropriate use of uncertainty statements.
- Unsupported definitive claims.
- Contradictory confidence signals.

An important distinction: an LLM's self-reported confidence is not a calibrated probability of correctness. Calibration should be validated using labeled examples and appropriate statistical metrics.

---

## 6. Technology Stack

The project uses a modern full-stack architecture designed for modularity, maintainability, and CPU-friendly development.

### Frontend

| Technology | Purpose |
|---|---|
| React.js | User interface development |
| Vite | Frontend build tooling |
| TypeScript | Type-safe application development |
| Tailwind CSS | Responsive styling |
| Axios | Backend API communication |
| Recharts | Reliability visualization |
| React Router | Application navigation |
| Lucide React | Interface icons |

### Backend

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| FastAPI | REST API development |
| Pydantic | Data validation |
| SQLAlchemy | Database ORM |
| Uvicorn | ASGI server |
| HTTPX | External API communication |

### AI/ML Layer

| Technology | Purpose |
|---|---|
| Google Gemini API | LLM-powered semantic analysis |
| Scikit-learn | Evaluation metrics and statistical analysis |
| NumPy | Numerical computations |
| Pandas | Evaluation dataset processing |
| Transformers | Optional NLP model integration |

### Database and Infrastructure

| Technology | Purpose |
|---|---|
| PostgreSQL | Relational data storage |
| Docker | Application containerization |
| Docker Compose | Multi-service orchestration |
| Git | Version control |
| GitHub | Source code management |

**Development consideration:** The project can run without a dedicated GPU by using API-based LLM inference and CPU-compatible evaluation algorithms.

---

## 7. Project Structure

```text
llm-reliability-scorer/
│
├── backend/
│   ├── app/
│   │   ├── api/
│   │   │   ├── routes/
│   │   │   │   ├── evaluation.py
│   │   │   │   ├── history.py
│   │   │   │   └── dashboard.py
│   │   │   │
│   │   │   └── dependencies.py
│   │   │
│   │   ├── core/
│   │   │   ├── config.py
│   │   │   ├── security.py
│   │   │   └── logging.py
│   │   │
│   │   ├── evaluation/
│   │   │   ├── evaluator.py
│   │   │   ├── factual_accuracy.py
│   │   │   ├── evidence_support.py
│   │   │   ├── consistency.py
│   │   │   ├── relevance.py
│   │   │   ├── uncertainty.py
│   │   │   ├── completeness.py
│   │   │   └── scoring.py
│   │   │
│   │   ├── llm/
│   │   │   ├── gemini_client.py
│   │   │   ├── prompts.py
│   │   │   └── response_parser.py
│   │   │
│   │   ├── models/
│   │   │   ├── evaluation.py
│   │   │   └── user.py
│   │   │
│   │   ├── schemas/
│   │   │   ├── evaluation.py
│   │   │   └── report.py
│   │   │
│   │   ├── services/
│   │   │   ├── evaluation_service.py
│   │   │   ├── history_service.py
│   │   │   └── report_service.py
│   │   │
│   │   ├── database/
│   │   │   ├── connection.py
│   │   │   └── base.py
│   │   │
│   │   └── main.py
│   │
│   ├── tests/
│   │   ├── test_evaluation.py
│   │   ├── test_scoring.py
│   │   └── test_api.py
│   │
│   ├── requirements.txt
│   └── Dockerfile
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   │   ├── Dashboard/
│   │   │   ├── Evaluation/
│   │   │   ├── Charts/
│   │   │   └── Common/
│   │   │
│   │   ├── pages/
│   │   │   ├── Dashboard.tsx
│   │   │   ├── Evaluate.tsx
│   │   │   ├── History.tsx
│   │   │   └── Results.tsx
│   │   │
│   │   ├── services/
│   │   │   └── api.ts
│   │   │
│   │   ├── hooks/
│   │   ├── types/
│   │   ├── utils/
│   │   ├── App.tsx
│   │   └── main.tsx
│   │
│   ├── public/
│   ├── package.json
│   └── Dockerfile
│
├── docs/
│   ├── architecture.md
│   ├── evaluation-methodology.md
│   ├── api-documentation.md
│   └── experiments.md
│
├── .env.example
├── .gitignore
├── docker-compose.yml
├── LICENSE
└── README.md
```

---

## 8. Installation and Setup

Follow these instructions to run the project locally.

### Prerequisites

Install the following tools:

- Python 3.11 or later
- Node.js 20 or later
- npm
- PostgreSQL 15 or later
- Git
- Docker Desktop (optional)

A dedicated GPU is not required.

### Step 1: Clone the Repository

```bash
git clone https://github.com/vishakha2121/llm-reliability-scorer.git

cd llm-reliability-scorer
```

### Step 2: Backend Setup

Navigate to the backend directory.

```bash
cd backend
```

Create a virtual environment.

```bash
python -m venv venv
```

Activate the environment on Windows:

```bash
venv\Scripts\activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

### Step 3: Configure Environment Variables

Create a `.env` file in the backend directory.

Example configuration:

```env
APP_NAME=LLM Reliability Scorer
APP_ENV=development
DEBUG=True

DATABASE_URL=postgresql://postgres:password@localhost:5432/llm_reliability

GEMINI_API_KEY=your_gemini_api_key
GEMINI_MODEL=your_supported_gemini_model

SECRET_KEY=replace_with_a_secure_secret
```

Replace the placeholder values with your actual configuration.

Never commit API keys, database passwords, or production secrets to GitHub.

### Step 4: Configure PostgreSQL

Create a PostgreSQL database:

```sql
CREATE DATABASE llm_reliability;
```

Ensure that the database connection details match your environment variables.

Run the database initialization or migration process implemented by the backend.

### Step 5: Start Backend Server

From the backend directory:

```bash
uvicorn app.main:app --reload --host 127.0.0.1 --port 8000
```

Backend URL:

```text
http://127.0.0.1:8000
```

Interactive API documentation:

```text
http://127.0.0.1:8000/docs
```

### Step 6: Frontend Setup

Open another terminal and navigate to the frontend directory.

```bash
cd frontend
```

Install dependencies:

```bash
npm install
```

Create the frontend environment configuration if required:

```env
VITE_API_BASE_URL=http://127.0.0.1:8000
```

Start the frontend:

```bash
npm run dev
```

The frontend will be available at the local development URL displayed by Vite, typically:

```text
http://localhost:5173
```

---

## 9. API Documentation

The backend exposes REST APIs for reliability evaluation and result management.

Example API design:

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | Application health information |
| GET | `/health` | Health check |
| POST | `/api/v1/evaluations` | Evaluate an AI-generated response |
| GET | `/api/v1/evaluations` | Retrieve evaluation history |
| GET | `/api/v1/evaluations/{id}` | Retrieve a specific evaluation |
| DELETE | `/api/v1/evaluations/{id}` | Delete an evaluation |
| GET | `/api/v1/dashboard` | Retrieve dashboard statistics |

Actual endpoint availability depends on the implemented backend routes.

### Example Evaluation Request

```json
{
  "query": "What is machine learning?",
  "response": "Machine learning is a subset of artificial intelligence that enables systems to learn from data.",
  "context": "Machine learning is a field of AI focused on algorithms that improve through experience.",
  "evaluation_dimensions": [
    "factual_accuracy",
    "evidence_support",
    "logical_consistency",
    "context_relevance",
    "uncertainty_calibration",
    "completeness"
  ]
}
```

### Example Evaluation Response

```json
{
  "evaluation_id": "eval_001",
  "overall_score": 92.5,
  "reliability_level": "Highly Reliable",
  "dimension_scores": {
    "factual_accuracy": 95,
    "evidence_support": 90,
    "logical_consistency": 94,
    "context_relevance": 96,
    "uncertainty_calibration": 88,
    "completeness": 91
  },
  "issues": [],
  "recommendations": [
    "Provide additional examples to improve completeness."
  ],
  "status": "completed"
}
```

The example response illustrates the intended API contract; actual values must be generated by the evaluation engine.

---

## 10. Database Design

PostgreSQL provides persistent storage for evaluation records and associated metadata.

### Suggested Database Entities

**1. Users**

Stores user account information when authentication is implemented.

Fields:

- id
- username
- email
- password_hash
- created_at

**2. Evaluations**

Stores individual evaluation requests.

Fields:

- id
- user_id
- original_query
- generated_response
- reference_context
- overall_score
- reliability_level
- evaluation_status
- created_at

**3. Dimension Scores**

Stores individual reliability metrics.

Fields:

- id
- evaluation_id
- dimension_name
- score
- explanation

**4. Evaluation Issues**

Stores detected reliability problems.

Fields:

- id
- evaluation_id
- issue_type
- claim_text
- severity
- explanation
- supporting_evidence

**5. Evaluation Reports**

Stores structured reports and recommendations.

Fields:

- id
- evaluation_id
- report_data
- recommendations
- created_at

Relationships should use appropriate foreign keys and database constraints.

---

## 11. Evaluation and Benchmarking

A reliability evaluation engine must be tested against known examples rather than judged only by its generated scores.

The project should support a reproducible evaluation process.

### 11.1 Evaluation Dataset

Prepare a dataset containing:

- Factually correct responses.
- Responses containing factual errors.
- Responses with unsupported claims.
- Responses with internal contradictions.
- Responses with irrelevant information.
- Responses with appropriately expressed uncertainty.
- Responses with overconfident statements.

Each example should include reference information and human-annotated labels wherever possible.

### 11.2 Evaluation Metrics

| Metric | Purpose |
|---|---|
| Precision | Measures how many flagged reliability issues are genuine. |
| Recall | Measures how many actual reliability issues are detected. |
| F1 Score | Balances precision and recall. |
| Accuracy | Measures correctness of categorical predictions. |
| MAE | Measures average absolute difference between predicted and reference scores. |
| RMSE | Penalizes larger scoring errors. |
| Spearman Correlation | Measures agreement in ranking between system and human evaluations. |
| Calibration Error | Measures the difference between predicted confidence and observed correctness. |

### 11.3 Human Evaluation

Human reviewers can independently evaluate generated responses using the same reliability dimensions.

The platform's scores can then be compared against human judgments to identify:

- Scoring inconsistencies.
- Evaluation bias.
- False positive detections.
- False negative detections.
- Weak evaluation dimensions.
- Areas requiring better calibration.

### 11.4 Ablation Studies

Ablation studies help understand the contribution of each scoring dimension.

Example experiments:

- Remove factual accuracy evaluation.
- Remove evidence support evaluation.
- Remove uncertainty calibration.
- Compare weighted and unweighted scoring.
- Compare individual evaluation modules with the complete pipeline.

This helps determine which components contribute most to the overall evaluation quality.

---

## 12. Testing Strategy

Testing is essential to ensure that the reliability evaluation engine produces consistent and predictable results.

### Unit Testing

Test individual components:

- Claim extraction.
- Factual evaluation.
- Evidence matching.
- Consistency detection.
- Reliability score calculation.
- Risk classification.

### Integration Testing

Validate interactions between:

- FastAPI endpoints and evaluation services.
- Evaluation services and Gemini API.
- Backend and PostgreSQL.
- Frontend and backend APIs.

### Edge Case Testing

Evaluate scenarios such as:

- Empty AI responses.
- Extremely long responses.
- Missing reference context.
- Malformed API responses.
- Unsupported claims.
- Contradictory statements.
- API rate limits.
- Network failures.
- Invalid scoring values.

### Run Tests

From the backend directory:

```bash
pytest
```

---

## 13. Security and Reliability Considerations

The application should follow secure development practices.

- Store API credentials in environment variables.
- Never expose Gemini API keys in frontend code.
- Validate incoming requests using Pydantic.
- Apply appropriate request-size limits.
- Handle external API failures gracefully.
- Use parameterized database operations through the ORM.
- Avoid logging sensitive user inputs unnecessarily.
- Implement authentication and authorization where required.
- Apply rate limiting to expensive evaluation endpoints.
- Treat generated evaluation explanations as model outputs that require validation.

An important architectural principle is that the evaluator itself can make mistakes. Therefore, its reliability scores should be treated as evidence-based estimates, not absolute proof that a response is true.

---

## 14. Docker Deployment

The project includes Docker configuration for running multiple application services.

Build and start the services:

```bash
docker compose up --build
```

Stop the services:

```bash
docker compose down
```

To inspect running containers:

```bash
docker compose ps
```

Database persistence should be configured through Docker volumes.

The Docker setup requires valid environment configuration before starting the application.

---

## 15. Future Enhancements

The platform can be extended into a more comprehensive AI evaluation and governance framework.

### Advanced Hallucination Detection

- Claim-level factual verification.
- External evidence retrieval.
- Source credibility analysis.
- Cross-document verification.
- Multi-source evidence comparison.

### Advanced AI Evaluation

- LLM-as-a-Judge evaluation.
- Multi-model evaluation.
- Semantic contradiction detection.
- Retrieval-Augmented Generation evaluation.
- Domain-specific evaluation benchmarks.

### Statistical Reliability Analysis

- Confidence calibration.
- Reliability distribution analysis.
- Evaluation drift monitoring.
- Statistical significance testing.
- Human-AI agreement analysis.

### Enterprise Features

- Multi-user evaluation workspaces.
- Role-based access control.
- Batch evaluation.
- Evaluation report exports.
- Model comparison dashboards.
- Historical reliability monitoring.
- Integration with production LLM applications.

### Advanced Observability

- Evaluation latency tracking.
- Token usage monitoring.
- API cost tracking.
- Model performance monitoring.
- Structured evaluation logs.
- Prometheus and Grafana integration.

---

## 16. Applications and Use Cases

LLM Reliability Scorer can support different AI-powered applications.

| Industry | Application |
|---|---|
| Healthcare | Evaluating the evidence support of AI-generated informational content. |
| Finance | Assessing factual consistency in AI-generated financial explanations. |
| Education | Evaluating the correctness and completeness of AI-generated learning content. |
| Legal Technology | Identifying unsupported statements in AI-generated legal summaries. |
| Customer Support | Monitoring the relevance and consistency of AI-generated responses. |
| Enterprise AI | Evaluating internal knowledge assistants and RAG applications. |
| Research | Comparing the reliability of responses from different LLMs. |

These are potential applications, not claims of regulatory certification or domain-specific validation.

---

## 17. Limitations

The reliability of an evaluation depends on the quality of its reference information, evaluation methodology, and underlying models.

Current limitations to consider include:

- An LLM-based evaluator can introduce its own hallucinations.
- Factual verification is difficult without trustworthy reference sources.
- Semantic similarity does not guarantee factual correctness.
- Confidence expressed in natural language does not necessarily represent calibrated probability.
- Evaluation results may vary between model versions.
- Domain-specific knowledge may require specialized evaluation datasets.
- A high reliability score cannot guarantee that every generated statement is correct.

The platform should communicate these limitations alongside its evaluation results.

---

## 18. Project Goals

The long-term goal is to establish a modular and extensible reliability evaluation framework that can work with different LLM providers and AI-powered applications.

The system aims to:

1. Make AI response evaluation measurable.
2. Improve transparency in LLM-generated content.
3. Detect unsupported and contradictory claims.
4. Provide explainable reliability assessments.
5. Enable reproducible model evaluation.
6. Support responsible AI development.
7. Encourage evidence-based trust in AI systems.

---

## 19. Contributing

Contributions, suggestions, and improvements are welcome.

To contribute:

1. Fork the repository.
2. Create a new feature branch.
3. Implement your changes.
4. Add appropriate tests.
5. Submit a pull request.

Example:

```bash
git checkout -b feature/new-evaluation-module

git add .

git commit -m "Add new reliability evaluation module"

git push origin feature/new-evaluation-module
```

---

## 20. License

This project is distributed under the MIT License.

See the [LICENSE](LICENSE) file for additional information.

---

## 21. Author

**Vishakha Katmore**

AI/ML Engineer | Generative AI | LLM | RAG | Agentic AI | Deep Learning

GitHub: [@vishakha2121](https://github.com/vishakha2121)

Project Repository: [LLM Reliability Scorer](https://github.com/vishakha2121/llm-reliability-scorer)

---

<p align="center">

**Building More Reliable, Transparent, and Explainable AI Systems.**

*Measure AI reliability. Understand its limitations. Build trustworthy intelligence.*

</p>

