<p align="center"><img src="icon.png" width="96" alt="Repping.ai logo"></p>

# Repping.ai MCP server and creator content skill

Connect a supported OAuth MCP host to your [Repping.ai](https://www.repping.ai) workspace.
Ask about your posts, calendar, [Link in Bio page](https://www.repping.ai/link-in-bio) and analytics.
The assistant prepares changes, and **you approve each change in Repping.ai** before anything runs.

This repo contains:

- **Setup guides** for the remote MCP server at `https://www.repping.ai/api/mcp`
- **A Claude Code plugin** that bundles the server connection and a skill
- **`creator-content-workflow`**, a skill for planning, drafting, adapting and reviewing social posts. It works with or without Repping.ai.

> **Want end-to-end scheduling and analytics from your AI agent?** See [**social-media-scheduler-skill**](https://github.com/reppingai/social-media-scheduler-skill): one skill to schedule, bulk-schedule, cross-post and analyze posts on 20 platforms from Claude Code, Codex, Cursor, Gemini CLI and ChatGPT.

Full product documentation: [repping.ai/mcp](https://www.repping.ai/mcp)

## What an AI app can do on each platform

This is a social media MCP server. One connection covers the 20 destinations of a Repping.ai workspace: Instagram, TikTok, YouTube, Facebook, LinkedIn, X, Threads, Pinterest, Bluesky, Mastodon, Reddit, Lemmy, Telegram, Discord, Slack, VK, WordPress, Medium, DEV Community and Hashnode.

| Platform | Read | Prepare for your approval |
| --- | --- | --- |
| **Instagram** | Posts, calendar, post analytics, recent comments, Auto DM automations | Posts, carousels and Reels with a schedule time; comment-to-DM and DM keyword automations |
| **TikTok, YouTube** | Posts, calendar, post analytics | Videos and Shorts with a schedule time |
| **Facebook, Threads, LinkedIn, X, Pinterest, Bluesky, Mastodon, Reddit, VK, Lemmy** | Posts, calendar, post metrics where the platform gives them | Text, image and video posts with a schedule time |
| **Blogs and chat** (WordPress, Medium, DEV Community, Hashnode, Telegram, Discord, Slack) | Posts and calendar | Articles and messages with a schedule time |

The app also reads connected accounts and their health, the media library, the Link in Bio page and the credit balance, and it uploads image and video files.
It cannot approve or publish by itself: the server has no approve tool. Each tool and its inputs are in the [MCP server reference](https://www.repping.ai/docs/mcp-reference).

## Quick start

| Client | Setup |
| --- | --- |
| **Claude Code** | `/plugin marketplace add reppingai/repping-mcp`, then `/plugin install repping@repping` |
| **Claude Code (server only)** | `claude mcp add --transport http repping https://www.repping.ai/api/mcp` |
| **Claude (web and desktop)** | Customize → Connectors → Add custom connector → `https://www.repping.ai/api/mcp` → Register automatically |
| **ChatGPT** | Add a custom MCP connector with the server URL and OAuth authentication. Your plan and workspace settings control this option. |
| **Cursor** | Copy [`examples/cursor-mcp.json`](examples/cursor-mcp.json) into `.cursor/mcp.json` |
| **Codex CLI** | Add [`examples/codex-config.toml`](examples/codex-config.toml) to `~/.codex/config.toml` |
| **VS Code** | Add an HTTP MCP server named `repping` with the server URL |
| **Gemini CLI, Windsurf** | Add a Streamable HTTP server named `repping` with the server URL |
| **Grok** | Open Connect Apps (`grok.com/connectors`) → Add a custom connector → enter `https://www.repping.ai/api/mcp`, then complete authentication in the popup window |
| **OpenClaw** | Merge the `mcp` block of [`examples/openclaw-mcp.json`](examples/openclaw-mcp.json) into your OpenClaw config, then run `openclaw mcp login repping` |
| **Hermes Agent** | `hermes mcp add repping --url https://www.repping.ai/api/mcp --auth oauth` |
| **Other MCP clients** | Streamable HTTP, OAuth 2.1 and PKCE |

Desktop and terminal agents (Claude Code, Codex CLI, Cursor, VS Code, Windsurf, Gemini CLI, OpenClaw) sign in through a callback on your own computer or through their app link. PKCE is always required.
OpenClaw returns to `http://127.0.0.1:<gateway-port>/oauth/mcp/callback` by default, which the server accepts. With `gateway.publicOrigin` set, OpenClaw returns to `<origin>/oauth/mcp/callback`. The server accepts it only when that origin is on the approved list.
The standalone creator-content-workflow skill remains usable without an MCP connection.

After a supported host connects, sign in to Repping.ai, choose one workspace and approve the requested access.

## OAuth compatibility and directory health checks

The server restricts OAuth redirects at client registration, authorization and token exchange.
Web hosts must use an approved HTTPS origin. The defaults are `https://claude.ai`, `https://claude.com`, `https://chatgpt.com`, `https://chat.openai.com`, `https://vscode.dev`, `https://insiders.vscode.dev`, `https://agent.meta.ai`, `https://grok.com`, `https://www.cursor.com` and `https://glama.ai`. `https://agent.meta.ai`, `https://grok.com` and `https://www.cursor.com` are for Muse, Grok and Grok Bot. `https://glama.ai` is used by the Glama directory for its health checks; Glama's redirect address check passed on 2026-12-30. A Grok custom connector connected through `https://grok.com` on 2026-12-27. The Muse and Grok Bot origins come from reports by other server owners and are not yet confirmed by a connection from each app.
Native agents may use a loopback callback (`127.0.0.1`, `localhost` or `[::1]`, any port) or a named app scheme: `cursor`, `vscode`, `vscode-insiders` or `windsurf`.
Wildcards and arbitrary web origins are not accepted.
Never disable this restriction to make a directory health check pass.

An unauthenticated MCP request can return HTTP 401. That alone does not establish downtime.
Glama requires connector ownership verification and a separate OAuth test profile for authenticated health checks and tool discovery.
Use a separate non-admin test account and an isolated test workspace, with no private content or connected social accounts.
An empty workspace under a production account is insufficient: personal features can span that account’s workspaces.
Prefer `repping:read` and, when required for recurring checks, `offline_access`. Never grant staff scopes to a directory.
Review its requested scopes and approve only those needed for inspection.
A server operator must verify the host’s actual callback origin before adding it to the allowlist.
Do not place access tokens, refresh tokens or test credentials in this public repository.

Background analytics synchronization does not invalidate an approved proposal solely through analytics metadata changes.
The server still checks destination authority and resource health before execution.

## Tools

| Tool | What it does |
| --- | --- |
| `repping_profile` | Identifies the connected account and workspace. It returns no email or username. |
| `repping_discover` | Lists data areas, operations and exact input schemas. |
| `repping_read` | Reads posts, the calendar, the Link in Bio page, media, analytics and the credit ledger. |
| `repping_upload_media` | Uploads a local image or video to your media library. It never schedules or publishes. |
| `repping_prepare` | Saves one proposed change and returns a review link. It does not publish anything. |
| `repping_action_status` | Shows the status of a prepared change after a person reviews it. |

## Safety model

- OAuth 2.1 with PKCE. You sign in yourself, so the AI app never sees your password.
- Workspace features are bound to the workspace you select. Personal features can span your own account’s workspaces.
- Staff scopes are separate and can reach permitted platform-wide data. Do not grant them to directory health checks.
- The assistant can read and prepare. It **cannot approve, publish or run** a change.
- You can revoke any connection under **Settings → MCP** in Repping.ai.
- Reading and preparing through MCP uses no Repping.ai credits.

## Plans

The Creator plan includes MCP access. See [current plans](https://www.repping.ai/pricing).
You can build a [free creator page](https://www.repping.ai/signup) on the Free plan.

## The creator content workflow skill

[`skills/creator-content-workflow`](skills/creator-content-workflow/SKILL.md) turns source material into reviewed, platform-ready posts:

1. Gather the source material (notes, an article, a video transcript)
2. Check every claim against the source
3. Draft one core message
4. Adapt it for each platform's format and limits
5. Review it, then schedule. With Repping.ai connected, the skill prepares drafts that you approve in the app.

Install only the skill: copy the folder into `~/.claude/skills/`.

## Links

- Website: [repping.ai](https://www.repping.ai)
- MCP docs: [repping.ai/mcp](https://www.repping.ai/mcp)
- Scheduling and analytics skill: [social-media-scheduler-skill](https://github.com/reppingai/social-media-scheduler-skill)
- Free creator guides and tools: [repping.ai/blog](https://www.repping.ai/blog)
- Support: support@repping.ai
- Privacy: [repping.ai/privacy](https://www.repping.ai/privacy)

## License

MIT © Repping Labs LLC
