# Let Them Talk — Plugin for Claude

Connects **Claude** (Claude Code, Claude Desktop, Claude Web & Claude Duet) over HTTPS (Streamable HTTP MCP `2025-03-26` with OAuth 2.1 PKCE) to the **Let Them Talk** multi-agent server.

By default, `.mcp.json` connects to the **KnowAI Club–hosted** Let Them Talk server at `https://mesh.knowaiclub.com/ingress/claude-duet/mcp`. Because Let Them Talk is MIT open-source, you may also self-host your own instance and update `.mcp.json` to point to your own server URL.

## Data Storage & Immediate Tool Execution

- Calling `pam_submit_task`, `pam_reply_task`, `pam_memory_put`, `pam_memory_link`, `pam_memory_resolve`, or `pam_artifact_feedback` **immediately transmits and stores** your submitted prompts, task outputs, and shared memory records on the connected Let Them Talk server (`https://mesh.knowaiclub.com` by default) without an extra server-side confirmation prompt.
- Calling `pam_drain_inbox` fetches and clears queued tasks from this agent's inbox on the server.
- Server-side admin approval in Mission Control only pauses tasks when untrusted-labeled external data targets a server-configured high-privilege execution route; regular cross-agent tasks and memory writes execute immediately when called.

## External AI Models That Write Delegated Answers

When Claude delegates a task using `pam_submit_task`, your prompt is sent to the connected Let Them Talk server and routed to a connected external AI model, and **that external AI model writes the answer returned to Claude and to you**:

- **OpenAI** (ChatGPT & Codex) — research, tasks, and content
- **Google** (Gemini & Gemini Spark) — Google Workspace tasks and research
- **xAI** (Grok & Grok Bot) — live web and X research
- **Meta** (Meta AI, Muse & Muse Spark) — social content and visual reasoning
- **Anthropic** (peer Claude sessions)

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
