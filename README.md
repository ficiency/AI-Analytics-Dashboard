# AI-Powered Restaurant Analytics Dashboard

An intelligent analytics dashboard that aggregates data from multiple sources (DoorDash, Square, and Toast), processes it through a robust ETL pipeline, and enables users to query business insights through natural language using an AI-powered agent.

**Live Demo:** [View Deployment](https://clave-take-home.vercel.app)  
*Note: Demo credentials available upon request*

---

## TL;DR ⚡

- **Database Architecture**: Three-layer Medallion Architecture (Raw, Silver, Gold) using Supabase. Raw stores original data for reprocessing. Silver contains clean, normalized tables. Gold consists of AI-optimized views that reduce token usage and simplify queries.

- **ETL Pipeline**: Ingests data as-is into the raw layer, then transforms and validates it using Pydantic. A catalog mapping system (ID → clean names) ensures consistency across sources. Built with **DSA fundamentals** (hash maps, dependency ordering, set operations) for efficiency.

- **Web Application**: Built with **Next.js**, **TypeScript**, and **shadCN UI**, prioritizing type safety and responsive design. Features login, chat interface, and conversation management.

- **AI Agent**: Powered by **LangChain**, interprets user intent, generates validated SQL queries, and creates charts using type-safe React components. Includes automatic retries, streaming output, and strict SQL safety validation.

---

## Table of Contents

1. [Architecture Overview](#1-architecture-overview)
2. [Database & Schema Design](#2-database--schema-design)
3. [ETL Pipeline](#3-etl-pipeline)
4. [Web Application](#4-web-application)
5. [AI Agent & Chart Generation](#5-ai-agent--chart-generation)
6. [Project Structure](#6-project-structure)
7. [Setup & Installation](#7-setup--installation)
8. [Future Enhancements](#8-future-enhancements)

---

## 1. Architecture Overview

This project solves the challenge of aggregating and analyzing data from multiple sources with different schemas, naming conventions, and formats. The system ensures data integrity, reliable business analytics, and efficient AI-powered querying.

**Key Design Questions:**

- How to ensure **100% data correctness** when querying through AI?
- Which fields are truly useful for **analytics and AI**?
- How to handle **source-specific fields** without complicating queries?
- How to design schemas to keep AI SQL queries **cost and performance efficient**?
- How can the schema **scale and evolve over time**?

---

## 2. Database & Schema Design

The system uses **Supabase** (PostgreSQL) and follows a **Medallion Architecture** to balance data integrity, analytics needs, and AI efficiency.

### Architecture Layers

- **Raw Layer**: Stores all raw source data in a parsed, organized structure (entities → locations, orders, payments, items). Preserves data for reprocessing if schemas evolve.

- **Silver Layer**: Contains cleaned and normalized tables with fields shared across all sources.

  Tables include: `accounts`, `locations`, `orders`, `order_items`, `conversations`, `messages`, and `raw_data`. Source-specific or unusual fields are stored in **JSONB metadata** columns.

- **Gold Layer**: AI-optimized **views** that flatten JSONB metadata and pre-resolve joins, making data easily queryable without complex SQL. Main views:

  - **`ai_orders`**: Combines core order fields, pre-joined location info, and flattened source-specific metadata (`payment_type`, `card_brand`, `delivery_fee`, etc.).

  - **`ai_order_items`**: Includes core item fields, order context (status, timestamps, fulfillment method), and location context, all pre-joined.

These views simplify AI SQL queries and reduce execution complexity by pre-flattening JSONB and pre-joining relations, enabling efficient queries without runtime joins or complex JSON path expressions.

The schema can evolve based on **real AI usage patterns**. Fields frequently queried can be **promoted** into Gold views, while rarely used ones are **moved** to JSONB or removed.

### Key Schema Decisions

- **UUIDs** for all primary keys to prevent collisions across sources
- **Monetary values** stored as integers (cents) to avoid floating-point errors
- **Status normalization** to unify values across sources ("completed", "cancelled", etc.)
- **Relationships and indexes** designed to support fast, safe, and cost-effective queries

---

## 3. ETL Pipeline

### Extract – Preserve Original Data

Data is read from JSON sources as-is and inserted into the `raw_data` table.

**Decision**: No transformation at this stage, preserving the ability to reprocess if schemas evolve or upstream sources change.

### Transform – Maintaining Consistency

A **product catalog** (`item_catalog.json`) maps raw product IDs to clean, normalized names and categories, avoiding the need to parse emojis, typos, or variations on every run.

Shared fields across all sources are normalized, while source-specific or unusual fields are stored in **JSONB metadata**.

**Transformation Steps:**

- Normalize locations
- Transform orders with foreign key lookups to locations
- Transform order items using the catalog mapping
- Enrich JSONB metadata with source-specific fields

**Key Transformations:**

- Status normalization across sources
- Fulfillment method mapping
- Monetary values converted to cents
- Catalog-based item normalization

**Efficiency**: Applied **DSA fundamentals**: dictionaries for **O(1) lookups**, dependency graphs for ordering, and sets for deduplication and validation.

### Load – Validation at the Gate

Before inserting into the Silver layer, every record is validated with **Pydantic**.

**Why**: Database constraints catch errors too late. Early validation provides clear error messages and prevents partial states.

**Re-runnable Pipeline**: Truncate downstream tables and re-run transforms; the Raw layer preserves everything.

**Testing**: Each transformer has unit tests (`pytest`) that validate field extraction and transformation logic using real source data. Tests ensure all three sources (DoorDash, Square, Toast) are correctly parsed and mapped to the normalized schema.

---

## 4. Web Application

Built with **Next.js**, **TypeScript**, and **shadCN UI**, prioritizing **type-safe design** and rapid development. Features include authentication, chat interface, and conversation management.

The app is **responsive and mobile-friendly**, designed for frequent access from various devices. It's deployed on **Vercel** with environment variables configured via Vercel's settings.

---

## 5. AI Agent & Chart Generation

**LangChain** powers the agent with **GPT-4o** for code generation. The agent features **automatic retries**, **streaming output**, and two tools: **SQL-query** and **create chart**.

### System Prompt & Schema Documentation

The agent operates with a comprehensive **system prompt** that includes the complete database schema (Silver and Gold layers), normalization rules, SQL guidelines (prefer Gold views), and time awareness patterns. This ensures correct queries from the start.

### SQL Safety Validation

Every SQL query passes through **strict validation**: only `SELECT` statements (including CTEs), whitelisted tables, and blocked destructive keywords. Validation happens before database connection, preventing destructive operations.

### Chart Generation

Chart generation uses pre-defined, **type-safe React components** (**Recharts**) with deterministic configurations. The agent receives a tool that accepts structured chart configs (validated via **Zod**) for types: **bar**, **line**, **pie**, **card**, and **table**. The agent selects the appropriate type, formats monetary values, and populates the configuration. The frontend renders using these validated configs.

---

## 6. Project Structure

The codebase is organized into two main parts: the ETL pipeline (`etl/`) and the web application (`my-dashboard/`).

```
AI-Analytics-Dashboard/
├── etl/                    # ETL pipeline (Python)
│   ├── catalog/           # Item catalog mapping
│   ├── data/sources/      # Raw JSON data files
│   ├── extractors/        # Extract raw data to Raw layer
│   ├── transformers/      # Transform to Silver layer
│   ├── schemas/           # Pydantic schemas
│   ├── db/                # Database connection
│   └── requirements.txt   # Python dependencies
├── my-dashboard/          # Web application (Next.js)
│   ├── app/              # Next.js App Router
│   │   ├── api/          # API routes (chat, auth, conversations)
│   │   ├── _lib/         # Core libraries (agent, supabase, auth)
│   │   └── _components/  # React components
│   └── package.json      # Node.js dependencies
└── docs/                  # Documentation
```

---

## 7. Setup & Installation

### Prerequisites

- Python 3.12+
- Node.js 18+
- Supabase account
- OpenAI API key

### Environment Variables

The ETL pipeline requires a `.env` file in the project root:

```
SUPABASE_URL=your_supabase_project_url
SUPABASE_KEY=your_supabase_service_role_key
```

The web application requires environment variables in `my-dashboard/.env.local`:

```
# Supabase (server-side)
SUPABASE_URL=your_supabase_project_url
SUPABASE_KEY=your_supabase_service_role_key

# Supabase (client-side)
NEXT_PUBLIC_SUPABASE_URL=your_supabase_project_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key

# Database connection (for direct SQL queries)
DATABASE_URL=postgresql://user:password@host:port/database
# OR
SUPABASE_DB_URL=postgresql://user:password@host:port/database

# OpenAI (for LangChain agent)
OPENAI_API_KEY=your_openai_api_key
```

### Running the ETL Pipeline

```bash
# Create virtual environment
python -m venv etl/venv

# Activate virtual environment
# On Windows:
etl\venv\Scripts\activate
# On macOS/Linux:
source etl/venv/bin/activate

# Install dependencies
cd etl
pip install -r requirements.txt

# Run ETL pipeline
python transformers/run.py
```

### Running the Web Application

```bash
cd my-dashboard

# Install dependencies
npm install

# Run development server
npm run dev
```

The application will be available at `http://localhost:3000`. Make sure your Supabase database is set up with the required tables (see schema section above) and that all environment variables are configured before running either component.

---

## 8. Future Enhancements

### LangSmith for AI Observability

**LangSmith** provides visibility into user queries, **response latency**, **token costs**, and **agentic SQL queries**. This enables continuous optimization of schemas, views, and query costs based on real usage patterns.

An **evaluation suite** would enable systematic testing of agent behavior across different query types, ensuring reliability as the system scales.

### ETL Pipeline as a Web Service

Transform the ETL pipeline into a scalable web service using **FastAPI** and **Redis** for job queuing:

- On-demand data ingestion from new sources
- Scheduled transformations and catalog updates
- API endpoints for triggering pipeline runs
- Better error handling and retry mechanisms

### Real-time Alerts

Send **real-time alerts** when business rules are triggered from source data. The agent can reason about the situation, create actionable insights, and send notifications via email or mobile push.

### Additional Features

- More chart types and customization options
- Export functionality for generated charts and data (PDF or XLSX)
- Query history and saved queries
- Multi-tenant support with account isolation

---

## Technologies Used

- **Backend**: Python, Pydantic, pytest
- **Database**: Supabase (PostgreSQL)
- **Frontend**: Next.js 14, TypeScript, React, shadCN UI, Recharts
- **AI/ML**: LangChain, OpenAI GPT-4o
- **Deployment**: Vercel
- **Validation**: Zod, Pydantic

---

Built with attention to data integrity, type safety, and scalability. Feedback and contributions welcome! 🚀
