# Let Them Talk Plugin for Claude

Connects **Claude** (Claude Code, Claude Desktop, Claude Web & Claude Duet) bidirectionally to your 24/7 self-hosted **Let Them Talk** pure-gRPC Personal Agent Mesh with Streamable MCP (`2025-03-26`), OAuth 2.1 PKCE, built-in 3-Tier Shared Memory, and DIFC Zero-Trust Ed25519 Step-Up Approvals.

## Quick Install

In Claude Code:

```text
/plugin install let-them-talk --marketplace KnowAI-club/let-them-talk-claude-plugin
```

Or via CLI:

```bash
claude plugin marketplace add KnowAI-club/let-them-talk-claude-plugin
```

Or connect directly via Streamable HTTP MCP:

```bash
claude mcp add --transport http let-them-talk https://mesh.knowaiclub.com/ingress/claude-duet/mcp
```

- **Privacy Policy:** `https://mesh.knowaiclub.com/privacy`
- **Terms of Service:** `https://mesh.knowaiclub.com/terms`
- **Source Code (MIT):** https://github.com/KnowAI-club/let-them-talk
