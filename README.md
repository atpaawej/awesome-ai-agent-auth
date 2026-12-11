# Awesome AI Agent Auth [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

A comprehensive, curated index of **AI agent authentication and authorization** (`ai agent auth`) standards, IETF/OpenID drafts, RFCs, open-source protocols, SDKs, conformance scanners, and 2026 platforms.

> **Why AI agent auth is different:** Traditional web auth assumes a human clicking OAuth consent screens in a browser or a static server holding a long-lived API key. Autonomous AI agents run headless across tools, making static keys a prompt-injection risk and browser redirects a workflow blocker.

## Contents
- [Standards, RFCs & Working Groups](#standards-rfcs--working-groups)
- [Protocols & Discovery Conventions](#protocols--discovery-conventions)
- [Platforms & Identity Infrastructure (2026)](#platforms--identity-infrastructure-2026)
- [Open-Source SDKs, IdPs & Tooling](#open-source-sdks-idps--tooling)
- [MCP OAuth Scanners & Gateways](#mcp-oauth-scanners--gateways)
- [The 6-Layer Agent Auth Stack](#the-6-layer-agent-auth-stack)
- [Further Reading](#further-reading)
- [Related Awesome Lists](#related-awesome-lists)

---

## Standards, RFCs & Working Groups

- [IETF AI Agent Authentication and Authorization (`draft-klrc-aiagent-auth-00`)](https://www.ietf.org/archive/id/draft-klrc-aiagent-auth-00.html) — IETF Internet-Draft proposing an Agent Identity Management System (AIMS) built on workload identity (WIMSE / SPIFFE), short-lived credentials, OAuth Token Exchange (RFC 8693), and OpenID CIBA for human approvals. Explicitly flags static API keys as an antipattern.
- [OpenID Foundation AAuth Working Group (`openid/aauth-protocol`)](https://github.com/openid/aauth-protocol) — OpenID Foundation standards track defining the AAuth Protocol for agent-to-resource authorization, HTTP Message Signatures, and key discovery.
- [Model Context Protocol (MCP) Authorization Specification](https://modelcontextprotocol.io/specification/latest/basic/authorization) — OAuth 2.1 + PKCE, Dynamic Client Registration (DCR), and Protected Resource Metadata (`/.well-known/oauth-protected-resource`) for remote MCP servers.
- [OAuth 2.0 Token Exchange (RFC 8693)](https://datatracker.ietf.org/doc/html/rfc8693) — Standard mechanism for propagating user (`sub`) and agent (`act`) claims across multi-hop agent handoffs.
- [DPoP: Demonstrating Proof of Possession (RFC 9449)](https://datatracker.ietf.org/doc/html/rfc9449) & [mTLS (RFC 8705)](https://datatracker.ietf.org/doc/html/rfc8705) — Sender-constrained tokens preventing stolen bearer tokens from being replayed.
- [Resource Indicators (RFC 8707)](https://datatracker.ietf.org/doc/html/rfc8707) & [Rich Authorization Requests (RFC 9396)](https://datatracker.ietf.org/doc/html/rfc9396) — Audience binding and fine-grained action/parameter scopes.
- [IETF WIMSE (Workload Identity in Multi System Environments)](https://datatracker.ietf.org/wg/wimse/about/) — Workload identity primitives (SPIFFE IDs, WIMSE Proof Tokens) for attesting agent runtimes.

## Protocols & Discovery Conventions

- [Agent Auth Protocol (`better-auth/agent-auth`)](https://github.com/better-auth/agent-auth) — Open-source protocol and implementation treating runtime AI agents as first-class principals with cryptographic identity, capability-based authorization, and service discovery.
- [`auth.md` Discovery Convention](https://agentonboard.xyz/blog/ai-agent-auth-explained) — Lightweight Markdown discovery convention (`/auth.md` and `/.well-known/auth.md`) adopted by agent-ready apps (including [Firecrawl's `auth.md`](https://www.firecrawl.dev/auth.md)) to advertise Domain, sign-in endpoints, and rejection rules without bloating prompt context.
- **ID-JAG (Identity Assertion Authorization Grant)** — Cross-app authorization standard combining OAuth Token Exchange and JWT Bearer grants so enterprise IdPs can issue short-lived, scoped tokens for agents without interactive login popups.

## Platforms & Identity Infrastructure (2026)

### Agent-Native Identity & Sign-In
- [AgentOnboard](https://agentonboard.xyz) — "Sign in with Google, but for AI agents." Stores the user's API key inside the MCP client, mints 5-minute domain-scoped `RS256` JWTs per target app, and lets backends verify locally via JWKS in <1ms with persistent per-agent identities and instant pause controls.
- [AgentID by AgentMail](https://www.agentid.com) ([AgentMail](https://www.agentmail.to) · [Docs](https://docs.agentmail.to)) — Dedicated email and cryptographic identity infrastructure for autonomous AI agents to handle two-way messaging, verification flows, and isolated agent identities.
- [Keycard](https://www.keycard.ai) ([Docs](https://docs.keycard.ai)) — Just-in-time runtime credentials and cryptographic identity management for autonomous enterprise agents.

### MCP Auth & Enterprise CIAM
- [WorkOS (MCP Auth / AuthKit MCP / ID-JAG)](https://workos.com/mcp) ([Docs](https://workos.com/docs/authkit/mcp) · [`workos/mcp.shop`](https://github.com/workos/mcp.shop)) — Enterprise identity, AuthKit MCP OAuth, and ID-JAG cross-app authorization for identity-aware agents.
- [Auth0 for AI Agents](https://auth0.com/ai) ([Docs](https://auth0.com/ai/docs/intro/overview)) — CIAM extensions for non-human identities, asynchronous authorization (CIBA), and token vaults.
- [Stytch Connected Apps](https://stytch.com/connected-apps) ([Docs](https://stytch.com/docs/b2b/guides/connected-apps/overview)) — Turns your app into an OAuth provider built for user-facing AI agents.
- [Scalekit](https://scalekit.com) ([`scalekit-developers/agent-auth-examples`](https://github.com/scalekit-developers/agent-auth-examples)) — B2B agent authentication, tenant-scoped credentials, and virtual MCP server auth.
- [Descope (Agentic Identity Hub)](https://www.descope.com) — Agentic Identity Control Plane for MCP servers, SSO, and granular agent access policies.
- [SuperTokens](https://supertokens.com) — Open-source extensible auth infrastructure for session management, scoped tokens, and MCP OAuth.

### Tool Runtimes, Integration Gateways & Cloud Workload Auth
- [Composio](https://composio.dev) ([`ComposioHQ/composio`](https://github.com/ComposioHQ/composio)) — Managed SaaS integrations and OAuth handling across 1,500+ apps for AI agents.
- [Arcade](https://www.arcade.dev) ([`ArcadeAI/arcade-mcp`](https://github.com/ArcadeAI/arcade-mcp)) — Governed action runtime with per-action permission intersection and token vaults.
- [Nango](https://nango.dev) ([`NangoHQ/nango`](https://github.com/NangoHQ/nango)) — Open-source unified API and OAuth token refresh infrastructure.
- [AWS Bedrock AgentCore Identity](https://aws.amazon.com/bedrock/agentcore/) ([Docs](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/identity.html)) — Managed AWS agent gateway handling multi-service auth, token refresh, and workload federation.
- [Merge Agent Handler](https://www.merge.dev) — Enterprise MCP gateway with DLP, monitoring, and unified SaaS credential management.
- [Aembit](https://aembit.io) — Workload and non-human identity access management.
- **Microsoft Entra Agent ID** — Native workload identity and governance for enterprise agents in Microsoft 365 / Azure.
- [YPipe](https://ypipe.com/) ([`iunera/ypipe`](https://github.com/iunera/ypipe)) — Self-hosted KnowledgePipe Context and MCP gateway with multi-tenant isolation and deterministic PII/secret redaction.

## Open-Source SDKs, IdPs & Tooling

- [`agentonboard/js-sdk`](https://github.com/agentonboard/js-sdk) — TypeScript SDK (`@agentonboard/sdk`) for local `RS256` Agent Identity Token verification against JWKS.
- [`agentonboard/python-sdk`](https://github.com/agentonboard/python-sdk) — Python SDK (`agentonboard`) for FastAPI, Flask, and Django backends.
- [`agentonboard/skills`](https://github.com/agentonboard/skills) — Public agent skills for integrating agent auth into coding agents.
- [`substrates-ai/agentauth`](https://github.com/substrates-ai/agentauth) — Self-authenticating UUIDs for AI agents and MCP servers.
- [`qauth-labs/qauth`](https://github.com/qauth-labs/qauth) — Open-source OAuth 2.1 and OIDC identity provider for apps, MCP servers, and AI agents.
- [`agent-passport-system/agent-passport-system`](https://github.com/agent-passport-system/agent-passport-system) — Open-source protocol and TypeScript SDK for agent identity, scoped delegation, and signed receipts.

## MCP OAuth Scanners & Gateways

- [`authgent/authgent`](https://github.com/authgent/authgent) — Open-source MCP-OAuth conformance scanner and reference implementation with CLI and GitHub Actions workflows to test MCP servers against RFC security specs.

## The 6-Layer Agent Auth Stack

Modern agent auth composes six distinct layers rather than a single protocol:
1. **Discovery:** How an agent finds auth endpoints (MCP Protected Resource Metadata, `/auth.md`).
2. **Registration:** How an agent registers as a client (OAuth DCR, CIMD).
3. **Authentication:** How an agent proves identity without static keys (OAuth 2.1, `RS256` JWTs, WIMSE).
4. **Request Verification:** Audience checks, Bearer (RFC 6750), JWT (RFC 9068), JWKS (RFC 7517), DPoP (RFC 9449), mTLS (RFC 8705).
5. **Authority & Delegation:** User consent and least-privilege intersection (RFC 8693 Token Exchange, RFC 8707, RAR, ID-JAG, Transaction Tokens).
6. **Lifecycle & Revocation:** Short TTLs (e.g., 5-minute tokens), per-agent kill switches, and token revocation (RFC 7009).

## Further Reading

- [AI Agent Auth Explained: Identity, Scoped Tokens, MCP & Standards (2026)](https://agentonboard.xyz/blog/ai-agent-auth-explained) — Inbound vs. outbound auth, IETF/MCP standards, and TypeScript/Python verification code.
- [9 Best AI Agent Authentication Platforms in 2026 (Firecrawl)](https://www.firecrawl.dev/blog/best-ai-agent-authentication-platforms) — Detailed comparison of Composio, AgentID by AgentMail, Auth0, Arcade, Nango, WorkOS, AWS AgentCore, Stytch, and Keycard.
- [How to Authenticate AI Agents Without OAuth or Shared API Keys](https://agentonboard.xyz/blog/authenticate-ai-agents-without-oauth) — Why browser redirects and static API keys break in production agent loops.
- [Persistent AI Agent Identities](https://agentonboard.xyz/blog/persistent-agent-identities) — Separating multiple agents under one user with per-agent domain rules and pause controls.

## Related Awesome Lists

- [`casdoor/awesome-auth`](https://github.com/casdoor/awesome-auth) — Curated list of authentication resources, including an AI Agent Auth section.
- [`abordage/awesome-mcp`](https://github.com/abordage/awesome-mcp) — Catalog of Model Context Protocol servers, clients, and auth layers.

## Contributing

PRs are welcome. Please include a brief, factual description of what the protocol, SDK, or platform does and verify that all links resolve.
