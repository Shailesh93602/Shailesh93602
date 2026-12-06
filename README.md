# Shailesh Chaudhari

Software engineer: **AI agents and backend systems**. I build LLM agents that take real actions,
and the reliable multi-tenant backends under them. 2+ years full-time, TypeScript and Node.js first.

At **ContextQA**, an AI-native test-automation startup, I built and own the multi-tenant
integrations service (GitHub App, GitLab and Linear OAuth, Slack bot, webhooks) and work on the
session control plane that runs browser test sessions on Kubernetes. I use AI coding agents every
day and own every line they ship.

**Portfolio:** [shaileshchaudhari.vercel.app](https://shaileshchaudhari.vercel.app) ·
**How I verify:** [/engineering](https://shaileshchaudhari.vercel.app/engineering): real defects
from my own code, each with *why the wrong version looked correct*.

## Selected work

| Project | What it is |
|---|---|
| [KhataGO](https://khatago.vercel.app) | AI bookkeeping agent on WhatsApp for Indian small businesses. An LLM agent with 10 function-calling tools turns text, voice notes and bill photos into ledger entries, GST reports and Tally exports, in English, Hindi and Gujarati. Meta delivers webhooks at least once, so exactly-once effects come from a unique constraint, not a lock: 8 simultaneous deliveries of one message store one row, tested against real PostgreSQL. *The repository is private; happy to walk through it.* |
| [EduScale](https://github.com/Shailesh93602/DevScale) | Learning platform with real-time quiz battles, designed to run across several Node.js instances: Socket.io Redis adapter, a Redlock battle-start lock, Elo matchmaking, Prometheus metrics. AI code review, a tutor and pgvector recommendations share one LLM layer with per-key circuit breakers. The site and API are live; real-time battles run locally until a realtime host is deployed. |
| [promptproof](https://github.com/Shailesh93602/promptproof) | Zero-dependency LLM eval and regression-diff kit: define cases, grade outputs, save a baseline, fail CI on any pass-to-fail change. |
| [grounded](https://github.com/Shailesh93602/grounded) | RAG starter with cited answers, idempotent ingestion, an "I don't know" guardrail and an eval harness that runs offline. |
| [idempotency-kit](https://github.com/Shailesh93602/idempotency-kit) | The Stripe `Idempotency-Key` pattern as a zero-dependency wrapper, including the guard against a key reused for a different request, plus a sliding-window rate limiter. |
| [BALLAST](https://github.com/Shailesh93602/ballast) | An experiment: a deterministic simulation of a multi-tenant session control plane (per-tenant caps, a credit window, leases over an unreliable substrate). One seed in, one byte-identical decision log out, checked by invariants and a reference model. |

## Reach me

[LinkedIn](https://www.linkedin.com/in/shaileshbhaichaudhari) ·
[shailesh93602@gmail.com](mailto:shailesh93602@gmail.com) ·
[LeetCode](https://leetcode.com/u/Shaileshbhai/)
