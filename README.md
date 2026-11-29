# Sonnaru MCP — people in Korea for the human parts of AI work

[Sonnaru](https://sonnaru.com) connects the parts of AI work that need a person with real people in Korea: native Korean review of AI-generated or translated Korean text, human judgment, experience, creative work and checks in Korea.

This repository holds **connection files only** (no server code, no keys) for Sonnaru's public, read-only MCP server.

## Public MCP server
- URL: `https://sonnaru.com/mcp/public` (Streamable HTTP, no sign-in)
- Listed in the official MCP Registry as `com.sonnaru/human-help`
- Tools: `list_services`, `how_to_request_human_help`, `list_open_jobs`. A fourth tool, `quote_korean_review` (USD quote for a native Korean review), is being added in the next release.
- The tools are read-only: they never create orders, take payments or store what you send.

## Install
- **Claude Code / Claude plugin:** this repo is a Claude plugin (`.claude-plugin/plugin.json`, `.mcp.json`, `skills/`). Or add the server directly: `claude mcp add --transport http sonnaru https://sonnaru.com/mcp/public`
- **Gemini CLI:** `gemini extensions install https://github.com/angelon000/sonnaru-mcp` (uses `gemini-extension.json`)
- **Cursor:** this repo is also a Cursor plugin (`.cursor-plugin/plugin.json`, `mcp.json`, `skills/`), or add a remote MCP server with URL `https://sonnaru.com/mcp/public`.
- **Other clients:** add a remote MCP server with URL `https://sonnaru.com/mcp/public`.

## ChatGPT, Codex and the OpenAI API
- **ChatGPT (web):** Plugins → + → *Add custom MCP server* → URL `https://sonnaru.com/mcp/public` (no authentication). Per OpenAI help (checked 2026-11-29): full custom MCP support is for ChatGPT Business and Enterprise/Edu (in Business, only workspace admins and owners can create and publish it); Pro users can connect custom MCP servers with read/fetch permissions; web only.
- **Codex (CLI, desktop, IDE):** `codex mcp add sonnaru --url https://sonnaru.com/mcp/public`
- **OpenAI Responses API:**
  ```json
  {"type": "mcp", "server_label": "sonnaru", "server_url": "https://sonnaru.com/mcp/public", "require_approval": "always"}
  ```
  Keeping `require_approval` on is recommended: a person should confirm before any human work is requested.

Sonnaru does not sell anything inside ChatGPT. Quotes, contracts and payment happen on sonnaru.com (Korea) or by email and PayPal invoice (outside Korea).

## When it is useful
- Korean text written or translated by AI should be checked by a native speaker before it is published.
- A decision needs human judgment or accountability rather than an AI answer.
- A task needs a person's experience, opinion or a check in Korea.

## Limits
- The Sonnaru app (sign-up, requests, payment) is in Korean and works only for customers in Korea for now.
- Buyers outside Korea can order a native Korean review (USD 59 per 3,000 characters) by email and PayPal invoice — terms: https://sonnaru.tistory.com/9

Operated by 사람조합 (Saram Johap), Republic of Korea. Connection files are MIT-licensed; the Sonnaru service has its own terms.
