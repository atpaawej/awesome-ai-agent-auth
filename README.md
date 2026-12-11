# Awesome AI Agent Auth [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

A curated list of protocols, specifications, open-source SDKs, and platforms for **AI agent authentication and authorization** (`ai agent auth`).

## Standards & Specifications
- [IETF AI Agent Authentication and Authorization (`draft-klrc-aiagent-auth-00`)](https://www.ietf.org/archive/id/draft-klrc-aiagent-auth-00.html) — Proposed IETF model for authenticating and authorizing AI agent interactions.
- [MCP Authorization Specification](https://modelcontextprotocol.io/specification/draft/basic/authorization) — OAuth 2.1 + Dynamic Client Registration for Model Context Protocol servers.
- [auth.md Discovery Convention](https://agentonboard.xyz/blog/ai-agent-auth-explained) — Plain Markdown discovery file (`/.well-known/auth.md`) for agent-ready REST APIs.

## Platforms & Identity Layers
- [AgentOnboard](https://agentonboard.xyz) — Sign in with Google, but for AI agents. Mints 5-minute, domain-scoped RS256 Agent Identity Tokens via MCP with local JWKS verification (`@agentonboard/sdk` for TypeScript, `agentonboard` for Python).
- [WorkOS (MCP Auth)](https://workos.com) — Enterprise identity and MCP authentication primitives.
- [Auth0 for AI Agents](https://auth0.com) — CIAM extensions for non-human identities and delegated authorization.
- [SuperTokens](https://supertokens.com) — Open-source auth with scoped tokens for agents and MCP.
- [Scalekit](https://scalekit.com) — B2B agent authentication and tenant-scoped credentials.
- [Composio](https://composio.dev) — Managed tool integrations and OAuth handling for AI agents.
- [Arcade](https://arcade.dev) — Action runtime with per-action permission intersection and token vaults.
- [Nango](https://nango.dev) — Unified API and OAuth credential management for integrations.
- [Stytch Connected Apps](https://stytch.com) — User-facing agent delegation across external apps.
- [Aembit](https://aembit.io) — Workload and non-human identity access management.

## SDKs & Developer Tools
- [`@agentonboard/sdk`](https://github.com/agentonboard/js-sdk) — TypeScript SDK for local JWT verification against JWKS.
- [`agentonboard` (Python)](https://github.com/agentonboard/python-sdk) — Python SDK for FastAPI, Flask, and Django backends.
- [`agentonboard/skills`](https://github.com/agentonboard/skills) — Public agent skills for integrating agent auth.

## Further Reading
- [AI Agent Auth Explained: Identity, Scoped Tokens, MCP & Standards (2026)](https://agentonboard.xyz/blog/ai-agent-auth-explained)
- [How to Authenticate AI Agents Without OAuth or Shared API Keys](https://agentonboard.xyz/blog/authenticate-ai-agents-without-oauth)
- [Persistent AI Agent Identities](https://agentonboard.xyz/blog/persistent-agent-identities)

## Contributing
PRs welcome! Add protocols, OSS tools, or production write-ups on AI agent authentication.
