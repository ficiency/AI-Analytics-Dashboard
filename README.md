AI-Powered Restaurant Analytics Dashboard

Production-grade analytics system that consolidates multi-source restaurant data and enables safe, cost-efficient AI-driven insights via natural language queries.

Focus: data integrity, scalable schemas, and AI-friendly analytics design.

Live Demo
https://clave-take-home.vercel.app

Credentials
Email: challenge@tryclave.ai

Password: 123

Overview

Restaurants operate across multiple platforms (POS systems, delivery apps, payment providers), each with inconsistent schemas and noisy data.

This project demonstrates how to:

Normalize heterogeneous data sources

Design scalable, AI-friendly database schemas

Safely translate natural language into SQL

Generate deterministic, type-safe visualizations

Built end-to-end: ETL → Database → AI Agent → Web App.

Architecture (TL;DR)

Medallion Architecture on Supabase (Postgres)

Raw → Silver → Gold

Raw: immutable source data (reprocessable)

Silver: cleaned, normalized, analytics-ready tables

Gold: AI-optimized views (pre-joined, flattened, low-token SQL)

This design prioritizes correctness, performance, and LLM cost efficiency.

Database Design

Key decisions:

UUIDs for all primary keys (cross-source safety)

Monetary values stored as integers (cents)

Status normalization across providers

Source-specific fields stored in JSONB metadata

Gold views:

ai_orders: orders + location context + flattened metadata

ai_order_items: items + order + location context

Gold views eliminate runtime joins and JSON parsing for AI-generated SQL.

ETL Pipeline (Python)

Extract
Raw JSON is ingested as-is with no transformations.

Transform

Normalize shared fields across sources

Product catalog mapping (raw_item_id → clean name + category)

Preserve source-specific fields in JSONB

Load

Pydantic validation before database insertion

Fully re-runnable pipeline

Unit-tested transformers using pytest

Efficiency considerations:

O(1) dictionary lookups

Dependency-ordered transformations

Set-based validation and deduplication

AI Agent

Built with LangChain.

Capabilities:

Interprets user intent

Generates validated SQL queries

Produces structured chart configurations

Safety:

SELECT-only SQL validation

Whitelisted tables

Destructive keywords blocked

Charts:

Deterministic, type-safe React components (Recharts)

Bar, line, pie, KPI cards, and tables

Zod-validated chart configs

Web Application

Built with:

Next.js (App Router)

TypeScript

shadcn/ui

Features:

Authentication

Conversation-based AI chat

Chart rendering

Saved conversations

Responsive and mobile-friendly.
Deployed on Vercel with CI/CD via GitHub.

Tech Stack

Backend / Data
Python, Pydantic, Pytest
Supabase (Postgres)
SQL Views, JSONB

AI
LangChain
GPT-5-2

Frontend
Next.js
TypeScript
Recharts
shadcn/ui

Project Structure

clave-take-home/
etl/ — Python ETL pipeline
my-dashboard/ — Next.js web app
docs/ — Architecture and examples

Future Improvements

AI observability (LangSmith)

ETL as a service (FastAPI + Redis)

Real-time business alerts

Export charts to PDF / XLSX

Advanced dashboard customization

Why This Project

This repository reflects how I design production-grade, AI-enabled systems:

Data correctness first

Schemas that evolve safely

AI that is constrained, observable, and cost-aware

Built intentionally beyond demo-level.

Author: Luis Chapa 🚀
