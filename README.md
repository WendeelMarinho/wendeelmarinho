# Hi, I'm Wendeel

I'm a software engineer from São Paulo, Brazil. I've been shipping production software since 2017: backends, APIs and the platforms underneath them, mostly in PHP/Laravel, TypeScript and Python. I founded [AIUBY](https://aiuby.com), a software engineering platform with governed AI, and [RemédiosJÁ](https://remediosja.com.br), a pharmacy delivery marketplace. I'm also CTO of [Ordanis](https://ordanis.com.br), a modular multi-tenant B2B SaaS.

## What I'm working on

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/request-path-dark.svg">
  <img src="assets/request-path-light.svg" alt="Lyren request path: endpoint, principal, quota and spend cap, provider router, OCI or local llama.cpp, metering" width="300" align="right">
</picture>

Most of my time goes into the plumbing behind AI products. That means routing model calls across providers, tying every token to the person who spent it and to what it cost, and keeping agents on a short leash.

I do that work in the open in **[Lyren](https://github.com/WendeelMarinho/lyren)**, an AI platform on Oracle Cloud Infrastructure that serves a small group of named people. It has:

- an OpenAI-compatible API with streaming
- per-person keys and quotas
- spend caps that fail closed when a price is unknown
- a record/replay cache for model calls
- an evaluation harness with frozen task sets

The README says exactly what works and what doesn't yet.

I write down every non-obvious decision as an ADR. They're the closest thing I have to a blog:

<!-- NOTES:START -->
| # | Decision |
| --- | --- |
| 0010 | [**Direct password sign-up, restricted to declared addresses**](https://github.com/WendeelMarinho/lyren/blob/main/docs/decisions/0010-direct-password-sign-up.md) |
| 0009 | [**Google sign-in exchanges an identity for a principal-bound token**](https://github.com/WendeelMarinho/lyren/blob/main/docs/decisions/0009-google-sign-in.md) |
| 0008 | [**Streaming: what a started response can and cannot do**](https://github.com/WendeelMarinho/lyren/blob/main/docs/decisions/0008-streaming.md) |
| 0007 | [**A provider router, and local inference as a privacy boundary**](https://github.com/WendeelMarinho/lyren/blob/main/docs/decisions/0007-provider-router-and-local-boundary.md) |
| 0006 | [**An API key identifies a person, not merely access**](https://github.com/WendeelMarinho/lyren/blob/main/docs/decisions/0006-principals-not-api-keys.md) |
| 0005 | [**The hard spend cap lives in Lyren, not in an OCI budget**](https://github.com/WendeelMarinho/lyren/blob/main/docs/decisions/0005-spend-control-in-process.md) |
| 0004 | [**Record/replay of model calls is infrastructure, not optimisation**](https://github.com/WendeelMarinho/lyren/blob/main/docs/decisions/0004-record-replay-cache.md) |
| 0003 | [**Model availability is empirical, never read from the catalog**](https://github.com/WendeelMarinho/lyren/blob/main/docs/decisions/0003-empirical-model-availability.md) |
| 0002 | [**One durable runtime (LangGraph), not LangGraph plus Temporal**](https://github.com/WendeelMarinho/lyren/blob/main/docs/decisions/0002-single-durable-runtime.md) |
| 0001 | [**Modular monolith, not microservices**](https://github.com/WendeelMarinho/lyren/blob/main/docs/decisions/0001-modular-monolith.md) |
<!-- NOTES:END -->

## Open source

I read other people's code closely and report what I find, with the file, the line and a way to reproduce it. I'm especially interested in LLM gateways, LLM telemetry and agent tooling, and I'd like to help maintain projects in that space. Recent upstream work:

<!-- UPSTREAM:START -->
| Date | Project | | Contribution | Status |
| --- | --- | --- | --- | --- |
| Dec 2026 | [mark3labs/mcp-go](https://github.com/mark3labs/mcp-go) | PR | [fix(server): reject a request with a null id instead of treating it as a notification](https://github.com/mark3labs/mcp-go/pull/1418) | open PR |
| Dec 2026 | [mark3labs/mcp-go](https://github.com/mark3labs/mcp-go) | Issue | [server: a request with "id": null is treated as a notification and never answered](https://github.com/mark3labs/mcp-go/issues/1417) | open |
| Dec 2026 | [Arize-ai/openinference](https://github.com/Arize-ai/openinference) | Issue | [[bedrock] invoke_model with Anthropic models does not record llm.token_count.total (and streaming drops cache tokens)](https://github.com/Arize-ai/openinference/issues/4502) | open |
| Dec 2026 | [punkpeye/fastmcp](https://github.com/punkpeye/fastmcp) | PR | [fix(edge): send Allow with 405 responses](https://github.com/punkpeye/fastmcp/pull/586) | merged |
| Dec 2026 | [Arize-ai/openinference](https://github.com/Arize-ai/openinference) | Issue | [[bug] [litellm] llm.provider is not set for groq, fireworks_ai, together_ai, ollama and other well-known providers](https://github.com/Arize-ai/openinference/issues/4501) | fixed upstream |
| Dec 2026 | [punkpeye/fastmcp](https://github.com/punkpeye/fastmcp) | PR | [fix(edge): answer -32600 for a JSON value that is not a request object](https://github.com/punkpeye/fastmcp/pull/585) | merged |
| Dec 2026 | [punkpeye/fastmcp](https://github.com/punkpeye/fastmcp) | PR | [fix(edge): accept client responses with 202 and reject a null request id](https://github.com/punkpeye/fastmcp/pull/584) | merged |
| Dec 2026 | [mark3labs/mcp-go](https://github.com/mark3labs/mcp-go) | PR | [fix(server): reject a request with a null id instead of treating it as a notification](https://github.com/mark3labs/mcp-go/pull/1416) | closed |
<!-- UPSTREAM:END -->

Things I maintain:

| Project | What it is |
| --- | --- |
| [lyren](https://github.com/WendeelMarinho/lyren) | AI platform on OCI: OpenAI-compatible API, per-person principals, spend control, record/replay, evals (Python) |
| [aiuby-engineering](https://github.com/WendeelMarinho/aiuby-engineering) | Agent harness for Claude Code (skills, hooks, review agents), derived from ECC with credit |
| [aiuby-ai/sdk-agents](https://github.com/aiuby-ai/sdk-agents) | TypeScript SDK for agent evaluations with OpenTelemetry spans (Apache-2.0) |
| [aiuby-ai/sdk-js](https://github.com/aiuby-ai/sdk-js) | TypeScript feature-flag and runtime-config SDK built on OpenFeature (Apache-2.0) |
| [mobilizasp](https://github.com/WendeelMarinho/mobilizasp) | WhatsApp bot that answers São Paulo bus questions from live SPTrans data |

## Previously

I've been a tech lead at [Seara](https://www.seara.com.br) (a multi-property web platform built for high traffic) and on legacy Laravel and AWS queue systems for Autodoc. Before that I was a senior full-stack engineer at WAY.AG, and spent several years building bespoke systems for clients.

You can find me on [LinkedIn](https://www.linkedin.com/in/wendeelm/).

<sub>The tables on this page are regenerated from GitHub every day.</sub>
