# DukaanOS 🏪⚡
**Permission-First Multimodal Operating System for Local Indian Shops**

> Proposed for **Build with Gemini: Pune Metro Edition** | Track: **Local Business and Creator Tools**

## Current Status: Ideation & Architecture Stage
We are currently in the **Stage 1 ideation phase**. The full application, Gemini integrations, and Google Cloud Run deployment will be built live during the **Saturday, December 5, 2026** sprint aboard the Pune Metro.

## Overview
**DukaanOS** is a proposed AI operating system designed to connect a local Indian shopkeeper's physical shelves and supplier bills directly with inbound home customer inquiries and distributor restocking—with zero manual typing and a strict **human-in-the-loop (permission-first)** approval guardrail.

## Planned Core Capabilities
1. **Customer-to-Counter Triage:** Will parse inbound WhatsApp texts, Marathi/Hindi voice notes, and photos of handwritten grocery lists—checking live inventory, suggesting in-stock substitutes, and drafting regional-language replies.
2. **Vision Stock & Invoice Auditor:** Will extract items, quantities, and unit prices from photos of messy supplier bills and store shelves—updating live stock and flagging silent price hikes or missing free-scheme items.
3. **Approval-Gated Distributor Restocking & Weekly Pulse:** Will detect low-stock thresholds, draft supplier-specific WhatsApp restock POs, track distributor invoice payables, and generate a weekly vernacular profit & stockout summary.
4. **Permission-First Guardrail:** Every outbound customer quote, substitute offer, and distributor order will sit in an **`Awaiting Owner Approval`** queue (`Approve & Send` / `Edit` / `Reject`)—nothing is ever sent without explicit owner consent.

## Planned Architecture & Tech Stack
- **AI Engine:** Google AI Studio / Gemini API (Multimodal Vision, Audio, Structured JSON Outputs)
- **Frontend:** Next.js (TypeScript) + Tailwind CSS
- **Backend:** FastAPI (Python)
- **Deployment:** Google Cloud Run
