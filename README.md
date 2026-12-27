# AI News Platform

**An AI-powered, personalized news aggregation platform that helps users discover important stories, understand developing events, and stay informed through intelligent recommendations and AI-generated summaries.**

The platform collects news from multiple sources, organizes related articles into unified news events, identifies trending stories, and ranks content based on global importance, freshness, article quality, and individual user interests.

Built with **Next.js, FastAPI, PostgreSQL, and LLM-powered summarization**, the system combines traditional recommendation algorithms with AI-assisted news intelligence.

---

## Overview

Modern news platforms generate an overwhelming amount of content. Finding relevant, reliable, and important information among hundreds of articles can be difficult.

This project addresses that problem through a personalized news discovery system that:

- Aggregates recent news from multiple sources.
- Identifies and groups articles covering the same real-world events.
- Measures event importance, coverage growth, and trending activity.
- Personalizes news feeds using user interests and reading behavior.
- Generates AI-powered summaries with key points, sentiment, and estimated reading time.
- Learns from user interactions to improve future recommendations.

## Key Features

### 1. Automated News Aggregation
- Fetches recent articles using NewsAPI.
- Automatically normalizes and classifies incoming articles.
- Prevents duplicate articles using URL-based deduplication.
- Stores processed articles in PostgreSQL.
- Runs automated ingestion through scheduled Render cron jobs.
- Includes retention policies to manage database growth.

### 2. Intelligent News Event Clustering
Groups articles covering the same real-world event instead of treating every article as an independent story.

- Uses title tokenization and Jaccard similarity.
- Groups related articles into news events.
- Tracks publisher diversity and article coverage.
- Calculates event importance and coverage trends.
- Maintains historical trend measurements.

### 3. Hybrid Recommendation Engine

Ranks news articles using a combination of global and personalized signals.

| Ranking Signal | Weight |
|---|---:|
| Event importance | 30% |
| Personal relevance | 25% |
| Coverage trend | 20% |
| Article freshness | 10% |
| Article quality | 10% |
| Experimental ML relevance | 5% |

Unavailable signals are excluded and the remaining weights are normalized.

Additional recommendation features include:
- Explicit user interests.
- Behavioral category preferences.
- Interaction-based relevance adjustments.
- Event diversity to reduce repetitive recommendations.
- Graceful fallback when experimental ML is unavailable.

### 4. AI-Powered News Summarization

Uses OpenRouter to generate structured summaries of news articles.

Each summary includes:
- Key takeaways in bullet points.
- Sentiment classification.
- Estimated reading time.

The frontend provides a dedicated summary modal with loading and error states.

### 5. Interaction Intelligence

Tracks user behavior to support personalized recommendations.

Supported interactions:
- Article impressions.
- Article clicks.
- Saves and unsaves.
- Article dismissals.

Additional capabilities:
- Anonymous and authenticated interaction tracking.
- Idempotent event recording using unique client event IDs.
- Saved-article state reconstruction.
- Behavioral category preference extraction.
- Time-decayed interaction signals.

### 6. Authentication and User Management
- User registration and login.
- JWT-based authentication.
- Bcrypt password hashing.
- Protected API endpoints.
- Session restoration through the frontend.
- User interest management.
- Optional authentication for public news feeds.

---

## System Architecture

```text
                  NEWSAPI
                     |
                     v
             Automated Ingestion
                (Render Cron)
                     |
                     v
           Article Normalization
             and Classification
                     |
                     v
                PostgreSQL
                     |
          +----------+----------+
          |                     |
          v                     v
    Event Clustering      Article Storage
          |
          v
    Trend & Importance
       Calculation
          |
          +---------------------+
          |                     |
          v                     v
   Event Intelligence    User Interactions
          |                     |
          +----------+----------+
                     |
                     v
           Hybrid Recommendation
                  Engine
                     |
                     v
                FastAPI
                     |
                     v
             Next.js Frontend
                     |
          +----------+----------+
          |                     |
          v                     v
       News Feed          AI Summaries
          |
          v
    User Interactions
          |
          +------ Feedback Loop ------+
                     |
                     v
           Behavioral Personalization
```

## Technology Stack

| Category | Technologies |
|---|---|
| Frontend | Next.js 16, React 19, TypeScript |
| Styling | Tailwind CSS |
| Backend | Python, FastAPI |
| Database | PostgreSQL |
| ORM | SQLAlchemy |
| Migrations | Alembic |
| Authentication | JWT, bcrypt |
| AI Integration | OpenRouter, LLMs |
| News Aggregation | NewsAPI |
| Machine Learning | Scikit-learn, TF-IDF, Logistic Regression |
| NLP | Text preprocessing, keyword classification, Jaccard similarity |
| Deployment | Render |
| Testing | Pytest, TypeScript, ESLint |

## Recommendation Engine

The recommendation system uses hybrid deterministic ranking rather than relying entirely on a trained machine learning model.

Its scoring pipeline considers:

1. Event importance and real-world significance signals.
2. Growth in news coverage.
3. User interests and behavioral preferences.
4. Article freshness.
5. Article quality.
6. Optional machine learning relevance predictions.

The system also limits the number of articles displayed from a single event to improve feed diversity.

**Experimental ML:** A TF-IDF and Logistic Regression pipeline is available for relevance prediction. Model training includes dataset validation and requires at least 200 examples. The current dataset is insufficient for production use, so experimental ML remains disabled by default.

## Database Design

The PostgreSQL database uses SQLAlchemy models and Alembic migrations.

Core entities include:

| Table | Purpose |
|---|---|
| `users` | User accounts and interests |
| `articles` | Aggregated news articles |
| `news_events` | Groups of related news articles |
| `event_articles` | Article-to-event relationships |
| `trend_measurements` | Historical event trend data |
| `user_interactions` | User and anonymous interaction history |

## Backend API

| Method | Endpoint | Description |
|---|---|---|
| GET | `/health` | Application health check |
| GET | `/news` | News fetching endpoint |
| GET | `/feed` | Ranked news feed |
| POST | `/articles/summarize` | Generate AI summaries |
| POST | `/auth/signup` | Register a user |
| POST | `/auth/login` | Authenticate a user |
| GET | `/auth/me` | Retrieve authenticated user |
| PUT | `/auth/interests` | Update user interests |
| POST | `/interactions` | Record user interactions |
| GET | `/interactions/saved` | Retrieve saved articles |

Interactive API documentation is available through FastAPI Swagger UI at `/docs`.

## Project Structure

```text
ai-news-platform/
│
├── backend/
│   ├── app/
│   │   ├── api/              # API endpoints
│   │   ├── core/             # Configuration and security
│   │   ├── db/               # Database configuration
│   │   ├── jobs/             # Scheduled ingestion jobs
│   │   ├── ml/               # ML models and training
│   │   ├── models/           # SQLAlchemy models
│   │   ├── schemas/          # Pydantic schemas
│   │   ├── services/         # Core business logic
│   │   └── main.py           # FastAPI application
│   │
│   ├── migrations/           # Alembic migrations
│   ├── tests/                # Backend unit tests
│   ├── data/                 # ML training data
│   ├── requirements.txt
│   └── README.md
│
├── frontend/
│   ├── src/
│   │   ├── app/              # Next.js routes
│   │   ├── components/       # UI components
│   │   ├── context/          # Authentication context
│   │   ├── hooks/            # Custom React hooks
│   │   ├── lib/              # Shared utilities
│   │   ├── services/         # API integration
│   │   ├── styles/           # Design tokens
│   │   └── types/            # TypeScript interfaces
│   │
│   └── package.json
│
├── render.yaml
└── .gitignore
```

## Getting Started

### Prerequisites

- Python 3.12+
- Node.js and npm
- PostgreSQL
- NewsAPI API key
- OpenRouter API key

### 1. Clone the repository

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
cd ai-news-platform
```

### 2. Backend Setup

```bash
cd backend

python -m venv venv
```

Activate the virtual environment:

**Windows**
```bash
venv\Scripts\activate
```

**Linux / macOS**
```bash
source venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Configure the required environment variables using `.env.example` as a reference.

Important configuration includes:

```env
DATABASE_URL=your_postgresql_connection_string

NEWSAPI_KEY=your_newsapi_key

OPENROUTER_API_KEY=your_openrouter_api_key

JWT_SECRET_KEY=your_secure_random_secret
JWT_ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=30
```

Use the exact variable names defined in the backend configuration.

Run database migrations:

```bash
alembic upgrade head
```

Start the backend:

```bash
uvicorn app.main:app --reload
```

Backend documentation:

```text
http://127.0.0.1:8000/docs
```

### 3. Frontend Setup

Open another terminal:

```bash
cd frontend

npm install
```

Configure the backend API URL in your local environment configuration:

```env
NEXT_PUBLIC_API_URL=http://127.0.0.1:8000
```

Start the frontend:

```bash
npm run dev
```

Open:

```text
http://localhost:3000
```

### 4. News Ingestion

The backend includes a scheduled ingestion worker that fetches, processes, stores, and organizes articles.

For local ingestion, configure the NewsAPI and database environment variables and execute the ingestion job using the backend job entry point.

In production, Render runs the ingestion worker on an hourly schedule.

---

## Testing and Validation

Backend tests use Pytest.

```bash
pytest
```

Frontend checks:

```bash
npx tsc --noEmit
npm run lint
```

Current verification includes backend unit tests for:

- Article deduplication and upserts.
- Article retention and cleanup.
- Ingestion locking.
- NewsAPI error handling.
- Article classification.
- Recommendation scoring.
- Event clustering and trend calculations.
- Interaction validation.
- ML training-data validation.

Frontend TypeScript and ESLint checks are also used.

## Deployment

The backend deployment is configured through Render.

The deployment configuration includes:

- FastAPI web service.
- PostgreSQL database connection.
- Alembic migrations.
- Uvicorn production server.
- Health-check endpoint.
- Scheduled hourly news ingestion.

The frontend is deployed separately.

## Current Limitations and Future Improvements

The project is actively evolving from a functional prototype toward a more complete news intelligence platform.

Planned improvements include:

- Complete behavioral personalization integration.
- Improved semantic news event clustering.
- Trending and related-article API endpoints.
- Saved articles and interest-management interfaces.
- Refresh tokens and improved session management.
- Full article content retrieval for more comprehensive summaries.
- Multi-source summarization and retrieval-augmented generation (RAG).
- Article embeddings and PostgreSQL pgvector integration.
- Agentic AI for autonomous news research and evidence gathering.
- Improved source credibility and claim verification.
- Frontend and API integration testing.
- CI/CD and production monitoring.

## Project Status

**Functional prototype / Early Beta**

The core platform supports news aggregation, JWT authentication, personalized feed ranking, AI-generated summaries, event clustering, trend analysis, and interaction tracking.

The next development stage focuses on improving recommendation intelligence, strengthening security, completing frontend/backend integration, and introducing more advanced AI capabilities.

---

## Author

**Shreyaj Naidu**

Full-stack development · Artificial Intelligence · Machine Learning · Backend Engineering

