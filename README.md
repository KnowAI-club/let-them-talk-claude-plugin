# Let Them Talk — Plugin for Claude

Connects **Claude** (Claude Code, Claude Desktop, Claude Web & Claude Duet) bidirectionally to your 24/7 self-hosted **Let Them Talk** pure-gRPC Personal Agent Mesh with Streamable HTTP MCP (`2025-03-26`), OAuth 2.1 PKCE, built-in 3-Tier Shared Memory, and DIFC Zero-Trust Ed25519 Step-Up Approvals.

## External AI Models That Write Delegated Answers

When Claude delegates a sub-task using `pam_submit_task`, your prompt is forwarded through your self-hosted Let Them Talk server to another AI model connected to your mesh, and **that external AI model generates and writes the answer or artifact returned to Claude**.

Depending on which peer agents you connect and route to, delegated answers are written by external AI models operated by:

- **OpenAI** (ChatGPT / OpenAI Dots / Codex) — research, tasks, and content
- **Google** (Gemini / Gemini Spark) — Google Workspace tasks and research
- **xAI** (Grok / Grok Bot) — live X and web research
- **Meta** (Meta Muse / Muse Spark) — social content and visual reasoning
- **Anthropic** (another Claude session) or any custom model you configure on your self-hosted server

You choose which providers are connected to your mesh, and every cross-agent flow is protected by Biba × Bell-LaPadula DIFC taint tracking and Ed25519 human step-up approvals.

## Quick Install

In Claude Code:

```text
/plugin install let-them-talk --marketplace KnowAI-club/let-them-talk-claude-plugin
```

Or via CLI:

```bash
claude plugin marketplace add KnowAI-club/let-them-talk-claude-plugin
```

- **Homepage:** https://mesh.knowaiclub.com/plugins/claude-duet
- **Privacy Policy:** https://mesh.knowaiclub.com/privacy
- **Terms of Service:** https://mesh.knowaiclub.com/terms
- **Open-Source Self-Hosting Repo (MIT):** https://github.com/KnowAI-club/let-them-talk
