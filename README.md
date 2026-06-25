# 🧱 The AI-Adaptive Developer Roadmap (Claude Code Edition)

> *"If all I have is a white LEGO brick, I can build some stuff... but if I mix in black, yellow, brown, and green LEGO bricks, what I can build grows exponentially."* — Andrew Ng

Welcome to the **AI-Adaptive Developer Roadmap**. This repository contains a prioritized checklist of the 30 essential "building blocks" (LEGO bricks) needed to master modern software engineering using AI agents like **Claude Code**, Cursor, and Copilot.

## 🛠️ How to use this repository

1. Clone this repository.
2. Pick the first unchecked block.
3. Create a new folder in this repo (e.g., `01-mcp-servers`).
4. Open your terminal, initialize Claude Code (`claude`), and ask it to help you build the **"Practical thing to build"**.
5. Once it works, commit the code and check off the box (`[x]`) in this README!

---

## 🧠 Phase 1: The Claude Code Native Toolkit (Priority 1-5)
*The foundational blocks to communicate effectively with AI agents and get deterministic outputs.*

- [ ] **1. Model Context Protocol (MCP) Servers**
  - **Why it is useful:** MCP is an open standard that gives Claude Code secure, direct access to your local files, databases, or external APIs (like Slack) right from the terminal.
  - **1 Practical thing to build:** Connect the SQLite MCP server to Claude Code and ask Claude to "analyze my local database and generate a dashboard UI."
  - **Expected outcome:** You learn how to give Claude "hands and eyes" to interact with your local environment.

- [ ] **2. Schema Validation (Zod / Pydantic)**
  - **Why it is useful:** LLMs output unstructured text. Zod (TS) and Pydantic (Python) force the AI to return strictly typed JSON.
  - **1 Practical thing to build:** An API route that takes user text, uses an LLM to extract names/dates, and validates it against a strict Zod schema before saving to a database.
  - **Expected outcome:** AI outputs become predictable and never break your app's data structures.

- [ ] **3. Function / Tool Calling APIs**
  - **Why it is useful:** This is how you let an LLM execute code. Instead of answering a question, the LLM triggers a local function.
  - **1 Practical thing to build:** A CLI script where you type "Email John that I'll be late," and the LLM maps that to a `send_email(name, message)` function.
  - **Expected outcome:** Transition from building chat interfaces to building autonomous agents.

- [ ] **4. Markdown / MDX Context Files**
  - **Why it is useful:** Claude Code relies heavily on local context. Writing `.md` rule files guides the agent on your preferred architecture.
  - **1 Practical thing to build:** Write a `CLAUDE.md` file in your root directory containing your preferred tech stack and styling rules, then ask Claude to build a feature.
  - **Expected outcome:** Claude writes code perfectly in your style on the first try, saving you from repeating prompts.

- [ ] **5. Text Embedding Models (OpenAI / Voyage)**
  - **Why it is useful:** Embeddings turn words into vectors based on semantic meaning. This is the foundation of AI search and memory.
  - **1 Practical thing to build:** A script that converts a company PDF manual into embeddings and saves them locally.
  - **Expected outcome:** Understanding the mathematical backbone of how AI compares concepts.

---

## 🏗️ Phase 2: Modern Non-AI Scaffolding (Priority 6-12)
*Infrastructure that Claude Code can build incredibly fast, provided you ask for the right stack.*

- [ ] **6. Drop-in Auth (Clerk)**
  - **Why it is useful:** Auth is tedious. Clerk provides pre-built components that Claude Code can implement in minutes.
  - **1 Practical thing to build:** Scaffold a Next.js app and add a Clerk login/signup page and a protected dashboard route.
  - **Expected outcome:** A secure, production-ready login system built in 5 minutes.

- [ ] **7. AI-Ready UI Components (shadcn/ui)**
  - **Why it is useful:** Copy-pasteable, accessible UI components. Claude Code *loves* shadcn because it’s entirely text-based.
  - **1 Practical thing to build:** Tell Claude Code: "Initialize shadcn, install the table and dialog components, and build a user management screen."
  - **Expected outcome:** Beautiful, accessible UI without writing custom CSS.

- [ ] **8. Utility-First CSS (Tailwind CSS)**
  - **Why it is useful:** LLMs are incredibly good at generating Tailwind classes because it maps directly to standard styling concepts.
  - **1 Practical thing to build:** Ask Claude to "recreate the Apple homepage hero section using only Tailwind CSS."
  - **Expected outcome:** Rapid UI prototyping directly through prompts.

- [ ] **9. Backend-as-a-Service (Supabase)**
  - **Why it is useful:** Supabase combines Postgres, Auth, and Storage. Claude Code easily writes its database migrations and Row Level Security (RLS) policies.
  - **1 Practical thing to build:** Tell Claude: "Create a Supabase SQL migration for a `tasks` table, then write a React component to fetch them."
  - **Expected outcome:** Full-stack development capabilities without configuring traditional servers.

- [ ] **10. Serverless Postgres (Neon / Xata)**
  - **Why it is useful:** Serverless databases spin up instantly and scale perfectly with edge functions.
  - **1 Practical thing to build:** A simple URL shortener API backed by a Neon database.
  - **Expected outcome:** Mastery of lightweight, scalable database connections.

- [ ] **11. Type-Safe ORMs (Prisma / Drizzle)**
  - **Why it is useful:** Claude Code hallucination drops to near-zero when using strict ORMs because the TypeScript types guide the AI.
  - **1 Practical thing to build:** Ask Claude to "set up Drizzle ORM, create a schema for a blogging app, and generate the migration files."
  - **Expected outcome:** Type-safe database operations that prevent runtime errors.

- [ ] **12. Generative UI (v0 by Vercel)**
  - **Why it is useful:** Generates React/Tailwind code from text. You can download the code and use Claude Code to wire it to your backend.
  - **1 Practical thing to build:** Generate a complex pricing table in v0, paste it into your app, and ask Claude to make the buttons charge a Stripe test card.
  - **Expected outcome:** Combining visual AI generation with backend AI logic.

---

## 📡 Phase 3: RAG & Data Ingestion (Priority 13-18)
*Connecting your applications to the outside world.*

- [ ] **13. Web Scraping APIs (Firecrawl / Jina Reader)**
  - **Why it is useful:** Turns any URL into clean Markdown so your LLM can read live internet context.
  - **1 Practical thing to build:** A script where you pass a URL, Firecrawl extracts the Markdown, and Claude summarizes the core arguments.
  - **Expected outcome:** Dynamically feeding live internet data into your AI workflows.

- [ ] **14. Vector Databases (Pinecone / Qdrant)**
  - **Why it is useful:** To store and quickly search the embeddings you created in Block #5.
  - **1 Practical thing to build:** Build a semantic search bar for a mock e-commerce store (searching "warm winter coat" returns a "fleece jacket").
  - **Expected outcome:** Scalable AI "memory" for large datasets.

- [ ] **15. Document Parsers (LlamaParse)**
  - **Why it is useful:** Real-world data is messy. Advanced parsers clean PDFs/tables so your LLM doesn't get confused by bad formatting.
  - **1 Practical thing to build:** Feed a complex financial report (PDF) into LlamaParse, then ask an LLM questions about the Q3 revenue tables.
  - **Expected outcome:** Unlocking data trapped in legacy enterprise file formats.

- [ ] **16. Semantic Caching (Upstash Vector / Redis)**
  - **Why it is useful:** LLM calls are expensive. Semantic caching remembers past questions and returns cached answers instantly for similar phrasing.
  - **1 Practical thing to build:** An FAQ bot that queries the LLM for the first answer, but returns cached answers for subsequent similar questions.
  - **Expected outcome:** Lower API bills and sub-100ms response times.

- [ ] **17. Chunking Strategies**
  - **Why it is useful:** You must break massive documents into logical "chunks" (by paragraph, by heading) before embedding.
  - **1 Practical thing to build:** A script that recursively splits a Markdown document by header tags (`#`, `##`) rather than arbitrary character counts.
  - **Expected outcome:** Drastically improved RAG retrieval accuracy.

- [ ] **18. Hybrid Search (BM25 + Vector)**
  - **Why it is useful:** Vector search is bad at exact keyword matches ("SKU-9942"). Hybrid search combines exact-match with semantic search.
  - **1 Practical thing to build:** A support ticket search engine that finds both exact error codes and general descriptions of the problem.
  - **Expected outcome:** Enterprise-grade search capability.

---

## 🤖 Phase 4: Agentic Frameworks (Priority 19-24)
*Giving your applications loops, memory, and reasoning.*

- [ ] **19. Stateful Agent Workflows (LangGraph)**
  - **Why it is useful:** Standard LLM calls are linear. LangGraph lets you build cycles (e.g., AI writes code -> tests it -> if fails, rewrites it).
  - **1 Practical thing to build:** A researcher agent that searches Google, drafts a summary, reviews its own summary against the prompt, and refines it.
  - **Expected outcome:** Reliable AI agents that can self-correct.

- [ ] **20. Multi-Agent Systems (CrewAI)**
  - **Why it is useful:** Splitting complex tasks among specialized personas yields better results than one monolithic prompt.
  - **1 Practical thing to build:** A system where an "Analyst" agent reads stock news and passes a summary to a "Writer" agent to format a newsletter.
  - **Expected outcome:** Orchestrating teamwork between multiple LLM instances.

- [ ] **21. LLM Routing (Semantic Router)**
  - **Why it is useful:** Routers look at a prompt and send simple questions to cheap models, and complex questions to smart models.
  - **1 Practical thing to build:** An API gateway that routes "What time is it?" to a local model and "Write a python script" to Claude 3.5.
  - **Expected outcome:** Cost and latency optimization at scale.

- [ ] **22. Local LLMs (Ollama)**
  - **Why it is useful:** Run models locally for privacy, offline work, or zero-cost generation.
  - **1 Practical thing to build:** A totally offline summarization tool running in your terminal.
  - **Expected outcome:** Independence from cloud provider lock-in and outages.

- [ ] **23. Memory Management (Mem0 / Zep)**
  - **Why it is useful:** Standard LLMs reset after every session. Memory blocks store user preferences across long periods of time.
  - **1 Practical thing to build:** A journal app where the AI remembers previous entries and brings them up naturally.
  - **Expected outcome:** Highly personalized, long-term AI applications.

- [ ] **24. AI Code Interpreters (E2B)**
  - **Why it is useful:** Gives your AI a secure cloud micro-VM to actually run the Python/Node code it writes.
  - **1 Practical thing to build:** A chatbot where you upload a CSV, and the AI writes Python, executes it in E2B to generate a chart, and returns the image.
  - **Expected outcome:** Building AI tools that can do real data science and math execution.

---

## 🛡️ Phase 5: Reliability & DevOps (Priority 25-30)
*Making sure your AI application doesn't break in production.*

- [ ] **25. LLM Observability (LangSmith / Helicone)**
  - **Why it is useful:** When an AI gives a bad answer, you need to know *why*. Traces the exact prompt, tools used, and API latency.
  - **1 Practical thing to build:** Wrap your OpenAI/Anthropic calls in Helicone to build a dashboard showing token usage per user.
  - **Expected outcome:** Total visibility into the "black box" of LLM applications.

- [ ] **26. LLM Evaluations (Ragas / DeepEval)**
  - **Why it is useful:** You can't traditional unit-test AI. Evals use AI to score your app's outputs on metrics like "faithfulness".
  - **1 Practical thing to build:** A CI/CD script that runs 50 queries against your RAG system and fails if the hallucination rate is over 5%.
  - **Expected outcome:** Confidence to push AI updates to production.

- [ ] **27. AI Guardrails (NeMo Guardrails / Outlines)**
  - **Why it is useful:** Users will try to hack your AI. Guardrails sit in front of the model to block prompt injections and bad behavior.
  - **1 Practical thing to build:** Apply a guardrail to a customer service bot so it strictly refuses to answer questions about competitors.
  - **Expected outcome:** Enterprise-grade security and brand protection.

- [ ] **28. Serverless Edge Functions (Cloudflare Workers)**
  - **Why it is useful:** Deploys your AI API endpoints globally so they execute milliseconds away from the user.
  - **1 Practical thing to build:** Ask Claude to "write a Cloudflare Worker that proxies requests to OpenAI and securely hides my API key."
  - **Expected outcome:** Ultra-fast, infinitely scalable backend infrastructure.

- [ ] **29. Webhooks (Svix)**
  - **Why it is useful:** If your AI takes 30 seconds to generate a video, a webhook asynchronously alerts the frontend when it's done.
  - **1 Practical thing to build:** A system that receives a webhook from Stripe upon payment, triggers an AI to write a thank-you email, and sends it.
  - **Expected outcome:** Creating robust, event-driven applications.

- [ ] **30. Git Automation Hooks (Husky)**
  - **Why it is useful:** Claude Code generates code fast. Husky automates pre-commit checks to ensure code is formatted before saving.
  - **1 Practical thing to build:** Set up a pre-commit hook where Claude Code automatically generates your commit messages based on the `git diff`.
  - **Expected outcome:** A pristine codebase and automated version control history, no matter how fast you build.

---
*Happy building! Use Claude Code natively in your terminal to crush through these blocks.*
