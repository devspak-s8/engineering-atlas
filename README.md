# AI Engineering Library

> A production-focused, opinionated, and practical reference for software engineers, system architects, backend engineers, AI engineers, full-stack engineers, and AI-assisted ("vibe") developers.

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![Documents](https://img.shields.io/badge/Documents-30%2B-blue.svg)](./README.md)
[![Architecture Guides](https://img.shields.io/badge/Architecture-10%20deep%20dives-success.svg)](./architecture/README.md)
[![Prompts](https://img.shields.io/badge/AI%20Prompts-10%20templates-purple.svg)](./prompts/README.md)
[![Checklists](https://img.shields.io/badge/Production%20Checklists-5-orange.svg)](./production-checklists/README.md)
[![Last Updated](https://img.shields.io/badge/Updated-2026--07-brightgreen.svg)](./CHANGELOG.md)

---

## What Is This?

The **AI Engineering Library** is a curated, GitHub-ready knowledge base that explains how production software systems are actually designed, built, secured, and operated. It combines three complementary layers:

1. **Architecture deep-dives** — end-to-end system designs for real product categories (payments, chat, search, AI systems, etc.).
2. **AI prompt templates** — battle-tested prompts for security audits, code review, API design, debugging, and more.
3. **Production checklists** — practical pre-flight and operational checklists you can drop into any CI pipeline or sprint.

Every document follows a consistent structure: *what it is, why it exists, when to use it (and when not to), trade-offs, diagrams, code, security, performance, scaling, and references.*

## Why This Repository Exists

Most engineering documentation falls into one of two buckets:

- **Academic** — correct, but detached from the messy reality of shipping software under deadlines, with partial outages, and a pager that goes off at 3 a.m.
- **Marketing** — polished, but optimized for clicks rather than truth.

This library sits in the third bucket: **engineering-grade documentation written the way teams at Stripe, Netflix, Google, and Cloudflare write for each other.** It favors first principles, honest trade-offs, and concrete examples over generic advice.

It also acknowledges the new reality: a large and growing share of code is written with AI assistance. The `prompts/` folder exists so that "vibe developers" can get senior-engineer-quality output from their tools instead of confidently wrong code.

## Who It Is For

| Audience | How to use this repo |
| --- | --- |
| Junior engineers | Start with the roadmap, then read architecture docs top-to-bottom. |
| Senior engineers | Use checklists before launches; steal prompt templates for your team. |
| Architects | Skim the trade-off tables; adapt the Mermaid diagrams to your context. |
| AI / "vibe" developers | Use `prompts/` to produce safer, more correct code and reviews. |
| Engineering managers | Hand the checklists to teams; use them as interview and onboarding material. |
| Students | Treat it as a free, opinionated systems-design textbook. |

## Repository Structure

```
AI-Engineering-Library/
├── README.md                      # You are here
├── prompts/                       # AI prompt templates
│   ├── security.md
│   ├── code-review.md
│   ├── api-design.md
│   ├── database-design.md
│   ├── refactoring.md
│   ├── debugging.md
│   ├── testing.md
│   ├── performance.md
│   ├── architecture.md
│   └── documentation.md
├── architecture/                  # Deep-dive system designs
│   ├── authentication.md
│   ├── payments.md
│   ├── chat-systems.md
│   ├── ai-systems.md
│   ├── marketplaces.md
│   ├── social-media.md
│   ├── search-engines.md
│   ├── file-storage.md
│   ├── notification-systems.md
│   └── streaming.md
├── production-checklists/         # Operational checklists
│   ├── pre-deployment.md
│   ├── security.md
│   ├── monitoring.md
│   ├── docker.md
│   └── ci-cd.md
└── resources/                     # Curated learning resources
    ├── books.md
    ├── blogs.md
    ├── papers.md
    ├── youtube.md
    └── github.md
```

## Learning Roadmap

Follow this path if you are building your fundamentals:

1. **Foundations** — Read [`architecture/authentication.md`](./architecture/authentication.md) and [`architecture/payments.md`](./architecture/payments.md). These teach you the two hardest problems in distributed systems: "who are you?" and "who pays?".
2. **Communication** — Read [`architecture/chat-systems.md`](./architecture/chat-systems.md) and [`architecture/streaming.md`](./architecture/streaming.md) to understand real-time transport.
3. **Data at scale** — Read [`architecture/search-engines.md`](./architecture/search-engines.md), [`architecture/file-storage.md`](./architecture/file-storage.md), and [`architecture/notification-systems.md`](./architecture/notification-systems.md).
4. **Product-shaped systems** — Read [`architecture/marketplaces.md`](./architecture/marketplaces.md) and [`architecture/social-media.md`](./architecture/social-media.md).
5. **AI-native systems** — Read [`architecture/ai-systems.md`](./architecture/ai-systems.md).
6. **Operate it** — Work through the [`production-checklists/`](./production-checklists/) before every launch.
7. **Augment yourself** — Use the [`prompts/`](./prompts/) templates and study [`resources/`](./resources/).

## Table of Contents

### Prompts
- [Security Auditing](./prompts/security.md)
- [Code Review](./prompts/code-review.md)
- [API Design](./prompts/api-design.md)
- [Database Design](./prompts/database-design.md)
- [Refactoring](./prompts/refactoring.md)
- [Debugging](./prompts/debugging.md)
- [Testing](./prompts/testing.md)
- [Performance](./prompts/performance.md)
- [Architecture](./prompts/architecture.md)
- [Documentation](./prompts/documentation.md)

### Architecture
- [Authentication Systems](./architecture/authentication.md)
- [Payment Systems](./architecture/payments.md)
- [Chat Systems](./architecture/chat-systems.md)
- [AI Systems](./architecture/ai-systems.md)
- [Marketplaces](./architecture/marketplaces.md)
- [Social Media](./architecture/social-media.md)
- [Search Engines](./architecture/search-engines.md)
- [File Storage](./architecture/file-storage.md)
- [Notification Systems](./architecture/notification-systems.md)
- [Streaming](./architecture/streaming.md)

### Production Checklists
- [Pre-Deployment](./production-checklists/pre-deployment.md)
- [Security](./production-checklists/security.md)
- [Monitoring](./production-checklists/monitoring.md)
- [Docker](./production-checklists/docker.md)
- [CI/CD](./production-checklists/ci-cd.md)

### Resources
- [Books](./resources/books.md)
- [Blogs](./resources/blogs.md)
- [Papers](./resources/papers.md)
- [YouTube](./resources/youtube.md)
- [GitHub](./resources/github.md)

## How to Contribute

This is a community resource. Contributions are welcome.

1. **File an issue** describing the gap or error.
2. **Fork** and create a branch: `git checkout -b fix/auth-mfa-clarification`.
3. **Follow the document template** used across the repo:
   - A table of contents at the top.
   - Consistent section headings (Overview, Problem, Requirements, Architecture, Trade-offs, Security, Performance, Scaling, References).
   - At least one Mermaid diagram where a system is described.
   - Internal links to related documents.
   - A "Further Reading" and "References" section.
   - Prev/Next navigation at the bottom.
4. **Run the link checker** (see `scripts/check-links.md` if present) before opening a PR.
5. **Open a PR** with a clear description of the change and the motivation.

### Style rules
- Write for a senior engineer audience, but explain first principles.
- No fluff, no AI clichés ("In today's fast-paced world…").
- Prefer tables and diagrams over prose walls.
- Cite official documentation; do not invent APIs.

## License

This work is licensed under a [Creative Commons Attribution 4.0 International License](https://creativecommons.org/licenses/by/4.0/). Code snippets are provided under the MIT License unless otherwise noted. You are free to reuse, adapt, and redistribute with attribution.

## Acknowledgements

Inspired by the publicly published engineering practices of Google, Stripe, Netflix, Cloudflare, Uber, GitHub, AWS, and Meta, and by the systems-design teaching of Martin Fowler, Sam Newman, and the ByteByteGo community.

---

<p align="center">
  <sub>Built as a public good. If this helped you ship better software, consider sharing it.</sub>
</p>
