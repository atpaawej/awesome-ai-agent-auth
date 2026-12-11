# Awesome AI Agent Auth [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

A curated, deeply researched index of standards, IETF drafts, open-source protocols, SDKs, conformance scanners, and platforms for **AI agent authentication and authorization** (`ai agent auth`).

> **Why AI agent auth is different:** Traditional web auth assumes either a human clicking OAuth consent screens in a browser or a static server holding a long-lived API key. Autonomous AI agents run headless across multiple tools, making static keys a prompt-injection risk and browser redirects a workflow blocker.

## Contents
- [Standards & Working Groups](#standards--working-groups)
- [Protocols & Discovery Conventions](#protocols--discovery-conventions)
- [Open-Source SDKs, IdPs & Tooling](#open-source-sdks-idps--tooling)
- [MCP OAuth Scanners & Runtime Gateways](#mcp-oauth-scanners--runtime-gateways)
- [Platforms & Managed Infrastructure](#platforms--managed-infrastructure)
- [Core Architecture & Threat Models](#core-architecture--threat-models)
- [Further Reading](#further-reading)
- [Related Awesome Lists](#related-awesome-lists)

---

## Standards & Working Groups

- [IETF AI Agent Authentication and Authorization (`draft-klrc-aiagent-auth-00`)](https://www.ietf.org/archive/id/draft-klrc-aiagent-auth-00.html) — IETF Internet-Draft proposing an Agent Identity Management System (AIMS) composition model built on workload identity (WIMSE / SPIFFE), short-lived credentials, OAuth Token Exchange (RFC 8693), and OpenID CIBA for human-in-the-loop approvals. Explicitly flags static API keys as an antipattern.
- [OpenID Foundation AAuth Working Group (`openid/aauth-protocol`)](https://github.com/openid/aauth-protocol) — OpenID Foundation standards track defining the AAuth Protocol for agent-to-resource authorization, HTTP Message Signatures, and key discovery.
- [Model Context Protocol (MCP) Authorization Specification](https://modelcontextprotocol.io/specification/draft/basic/authorization) — OAuth 2.1 + PKCE, Dynamic Client Registration (DCR), and Protected Resource Metadata (`/.well-known/oauth-protected-resource`) for remote MCP servers.
- [OAuth 2.0 Token Exchange (RFC 8693)](https://datatracker.ietf.org/doc/html/rfc8693) — Standard mechanism for propagating user and actor (`act` / `sub`) claims across multi-hop agent handoffs.
- [IETF WIMSE (Workload Identity in Multi System Environments)](https://datatracker.ietf.org/wg/wimse/about/) — Workload identity primitives (SPIFFE IDs, WIMSE Proof Tokens) increasingly used to attest agent runtimes.

## Protocols & Discovery Conventions

- [Agent Auth Protocol (`better-auth/agent-auth`)](https://github.com/better-auth/agent-auth) — Open-source protocol and implementation treating runtime AI agents as first-class principals with cryptographic identity, capability-based authorization, and service discovery.
- [`auth.md` Discovery Convention (`AgentOnboard`)](https://agentonboard.xyz/blog/ai-agent-auth-explained) — Lightweight Markdown discovery convention (`/auth.md` and `/.well-known/auth.md`) allowing REST APIs to advertise their Domain, sign-in endpoint, and rejection rules to AI agents without bloating prompt context with tool schemas.

## Open-Source SDKs, IdPs & Tooling

- [`agentonboard/js-sdk`](https://github.com/agentonboard/js-sdk) — TypeScript SDK (`@agentonboard/sdk`) for verifying 5-minute, domain-scoped `RS256` Agent Identity Tokens locally in memory against public JWKS in under 1ms.
- [`agentonboard/python-sdk`](https://github.com/agentonboard/python-sdk) — Python SDK (`agentonboard`) for FastAPI, Flask, and Django backends to verify Agent Identity Tokens locally.
- [`agentonboard/skills`](https://github.com/agentonboard/skills) — Public agent skills for integrating agent authentication into coding agents (Claude Code, Cursor, Codex).
- [`substrates-ai/agentauth`](https://github.com/substrates-ai/agentauth) — Lightweight open-source primitive providing self-authenticating UUIDs for AI agents and MCP servers.
- [`qauth-labs/qauth`](https://github.com/qauth-labs/qauth) — Open-source OAuth 2.1 and OIDC identity provider built for apps, MCP servers, and AI agents.
- [`agent-passport-system/agent-passport-system`](https://github.com/agent-passport-system/agent-passport-system) — Open-source protocol and TypeScript SDK for agent identity, scoped delegation, pre-execution enforcement, and signed receipts.

## MCP OAuth Scanners & Runtime Gateways

- [`authgent/authgent`](https://github.com/authgent/authgent) — Open-source MCP-OAuth conformance scanner and reference implementation with CLI and GitHub Actions workflows to test MCP servers against RFC security specs.

## Platforms & Managed Infrastructure

- [AgentOnboard](https://agentonboard.xyz) — "Sign in with Google, but for AI agents." Stores the user's API key inside the MCP client, mints 5-minute domain-scoped `RS256` JWTs per target app, and lets backends verify locally via JWKS with persistent per-agent identities and instant pause controls.
- [WorkOS (MCP Auth / ID-JAG)](https://workos.com) — Enterprise identity and MCP authentication primitives for B2B SaaS apps.
- [Auth0 for AI Agents](https://auth0.com) — CIAM extensions for non-human identities, asynchronous authorization, and token vaults.
- [SuperTokens](https://supertokens.com) — Open-source auth platform with scoped tokens and MCP authorization guides.
- [Scalekit](https://scalekit.com) — B2B agent authentication, tenant-scoped credentials, and MCP OAuth 2.1 tooling.
- [Composio](https://composio.dev) — Managed SaaS tool integrations and OAuth handling for AI agents.
- [Arcade](https://arcade.dev) — Governed action runtime with per-action permission intersection and token vaults.
- [Nango](https://nango.dev) — Unified API and OAuth token lifecycle management for integrations.
- [Stytch Connected Apps](https://stytch.com) — User-facing OAuth delegation for external AI agents.
- [Aembit](https://aembit.io) — Non-human and workload identity access management.
- [Keycard](https://keycard.ai) — Just-in-time runtime credentials for autonomous agents.
- [AgentMail (AgentID)](https://agentmail.to) — Isolated email identities and inboxes for AI agents.

## Core Architecture & Threat Models

- **Inbound vs. Outbound Agent Auth:** Inbound auth verifies external agents calling *your* app or MCP server and maps them to a local account. Outbound auth lets *your* agent call third-party apps using short-lived, domain-scoped tokens without exposing long-lived user secrets.
- **Confused Deputy Prevention:** Sender-constrained tokens (DPoP, mTLS) and explicit `sub` (user) vs. `act` (agent) claims prevent an agent from replaying one user's token across unintended domains or actions.
- **Per-Agent Identity & Kill Switches:** Separating a Research agent from a Coding agent lets users enforce per-domain allowlists and pause a single misbehaving agent without rotating keys for all other agents.

## Further Reading

- [AI Agent Auth Explained: Identity, Scoped Tokens, MCP & Standards (2026)](https://agentonboard.xyz/blog/ai-agent-auth-explained) — Breakdown of inbound vs. outbound auth, IETF/MCP standards, and working TypeScript/Python verification code.
- [How to Authenticate AI Agents Without OAuth or Shared API Keys](https://agentonboard.xyz/blog/authenticate-ai-agents-without-oauth) — Why browser redirects and static API keys break in production agent loops.
- [Persistent AI Agent Identities](https://agentonboard.xyz/blog/persistent-agent-identities) — Separating multiple agents under one user with per-agent domain rules and pause controls.

## Related Awesome Lists

- [`casdoor/awesome-auth`](https://github.com/casdoor/awesome-auth) — Curated list of authentication resources, including an AI Agent Auth section.
- [`abordage/awesome-mcp`](https://github.com/abordage/awesome-mcp) — Large catalog of Model Context Protocol servers, clients, and auth layers.

## Contributing

PRs are welcome. Please include a brief, factual description of what the protocol, SDK, or tool does and verify that all links resolve.
