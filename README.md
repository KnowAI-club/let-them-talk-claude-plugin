# Let Them Talk — Plugin for Claude

Connects **Claude** (Claude Code, Claude Desktop, Claude Web & Claude Duet) bidirectionally to your 24/7 self-hosted **Let Them Talk** pure-gRPC Personal Agent Mesh with Streamable HTTP MCP (`2025-03-26`), OAuth 2.1 PKCE, built-in 3-Tier Shared Memory, and DIFC Zero-Trust Ed25519 Step-Up Approvals.

## Third-Party AI Models & Who Writes Answers

When you delegate a task using `pam_submit_task`, your prompt is passed through your self-hosted Let Them Talk server to another AI model that you connected, and **that external AI model writes the answer returned to Claude and to you**. Supported external AI models and the companies that run them are:

- **OpenAI** (ChatGPT & Codex) — research, tasks, and content generation
- **Google** (Gemini & Gemini Spark) — Google Workspace tasks and research
- **xAI** (Grok & Grok Bot) — live web and X research
- **Meta** (Meta AI, Muse & Muse Spark) — social content drafting and visual reasoning

You explicitly configure which external AI models are connected to your self-hosted Let Them Talk server; no third-party model receives your request unless you connect it and delegate a task to it.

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
