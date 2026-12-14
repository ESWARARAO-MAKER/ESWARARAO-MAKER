# Eswararao Balaga

**AI engineer.** I build LLM agents and the systems around them: tool calling, retrieval over documents, evaluation and cost control. Based in India, open to relocation.

## Featured project

### [Market Research Agent](https://github.com/ESWARARAO-MAKER/market-research-agent)

A research agent for NSE-listed companies. Every claim in an answer carries a numbered source, and when it can't find one it says so. It does not give investment advice.

- Five tools: company lookup, exchange announcements, end-of-day prices, news, and search over annual reports
- Hybrid search (pgvector similarity plus full text, merged with reciprocal rank fusion) over five FY2026 annual reports, 4,031 passages, linking to the exact PDF page
- A citation checker that rejects unknown sources and asks the model to repair its answer once
- Hard limits per question on model calls, tokens, time and cost; every step is traced
- Local dashboard and an MCP server so Claude Desktop can use the same tools
- 114 automated tests that run without network access

**Not done yet:** the 50-question evaluation set, so I claim no accuracy figure.

## Also built

### [turbo-starter](https://github.com/ESWARARAO-MAKER/turbo-starter)

A pnpm and Turborepo template for new web products, with a responsive todo app as the worked example. One command makes a new project with or without the example.

- Next.js, Fastify, Postgres through Drizzle, Redis rate limiting, Zod schemas shared by the web app and the API
- Playwright browser tests at phone and desktop sizes, and axe accessibility checks on every screen in light and dark themes (0 violations; automated checks catch only part of real problems)
- CI also builds and tests a freshly made project on every push

## Experience, in short

- **AI4Invest** (2026): multi-agent market intelligence for Indian indexes, a live market-data platform and a news engine; led a four-person team
- **Bookingjini** (2024 to 2026): multi-agent assistants with tool calling and MCP, RAG and voice workflows, and a hospitality SaaS platform
- **O2Ten** (2026, freelance): full-stack work on a job-search platform

I describe this work in words only; the code belongs to the companies.

## Tools I use

| | |
|---|---|
| **AI** | Claude and OpenAI APIs, LangChain, LangGraph, Mastra, RAG, MCP |
| **Languages** | Python, TypeScript, JavaScript, Go, Java, SQL |
| **Backend** | Node.js, Express, FastAPI, WebSockets, REST |
| **Frontend** | React, React Native |
| **Data** | PostgreSQL (pgvector), MongoDB, MySQL, Redis |
| **Ops** | Docker (local development), AWS EC2, Nginx |

## Find me

- [LinkedIn](https://www.linkedin.com/in/eswararao-balaga-03911723b/)
- Open to AI engineer roles (Hyderabad, Bengaluru, remote)
