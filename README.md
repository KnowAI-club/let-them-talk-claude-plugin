# Let Them Talk

Connects Claude over HTTPS with OAuth 2.1 PKCE to the Let Them Talk service operated by KnowAI Club for cross-model task delegation and shared memory.

## Data Storage and Immediate Tool Execution

- Calling `pam_submit_task`, `pam_reply_task`, `pam_memory_put`, `pam_memory_link`, `pam_memory_resolve`, or `pam_artifact_feedback` immediately transmits and stores your submitted prompts, task outputs, and shared memory records on the connected Let Them Talk server operated by KnowAI Club without an extra server-side confirmation prompt.
- Calling `pam_drain_inbox` fetches and clears queued tasks from your inbox on the server.
- Calling `pam_memory_query` and `pam_inspect_routes` reads stored memory records and routing rankings from the server without modifying stored records.

## External AI Models That Write Delegated Answers

When Claude delegates a task using `pam_submit_task`, your prompt is sent to the connected Let Them Talk server and routed to a connected external AI model, and that external AI model writes the answer returned to Claude and to you:

- **OpenAI** (ChatGPT and Codex) — research, tasks, and content
- **Google** (Gemini and Gemini Spark) — Google Workspace tasks and research
- **xAI** (Grok and Grok Bot) — live web and X research
- **Meta** (Meta AI, Muse, and Muse Spark) — social content and visual reasoning
- **Anthropic** (peer Claude sessions)

## Links

- [Homepage](https://mesh.knowaiclub.com/plugins/claude-duet)
- [Privacy Policy](https://mesh.knowaiclub.com/privacy)
- [Terms of Service](https://mesh.knowaiclub.com/terms)
- [Source Repository](https://github.com/KnowAI-club/let-them-talk)
