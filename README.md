# OnePost MCP

Remote [Model Context Protocol](https://modelcontextprotocol.io) server for [OnePost](https://1post.kr) (`1post.kr`).

This repository is **documentation and listing metadata only**. It does not contain the OnePost server source, API keys, or customer data. The MCP server is hosted by OnePost at:

**https://1post.kr/mcp**

Korean guide: [README.ko.md](./README.ko.md) · Live setup page: [https://1post.kr/mcp/guide](https://1post.kr/mcp/guide) ([English](https://1post.kr/en/mcp/guide))

## What OnePost is

OnePost is a web console for publishing a video or a set of images to several social channels at once. It is operated by Ether (에테르) at [1post.kr](https://1post.kr). You sign in on the website, connect the channels for each store, then upload from the console or ask an AI assistant to prepare a draft.

The MCP server lets an AI assistant list your stores and channels, upload media, create drafts, and — only after you confirm in the chat — publish or schedule those drafts.

## Supported channels

These channels can be connected in the live OnePost console and selected for API publishing, including from MCP drafts:

| Channel | Notes |
| --- | --- |
| YouTube | A store’s first video may go up as unlisted, following the existing console rule. |
| Instagram | Reels, feed posts, and carousels (up to 10 photos). Meta app review may still limit some accounts to testers. |
| Facebook Page | Reels and posts (up to 10 photos). Same Meta tester limitation may apply. |
| Threads | Up to 500 characters; up to 20 photos. Meta tester limitation may apply. |
| TikTok | Video only (not image carousels). A privacy setting is required on the draft. Until TikTok production review is approved, posts may be limited to private (`SELF_ONLY`) or to invited test accounts. |
| X (Twitter) | Up to 280 characters; only the first 4 photos are published. **Starter plan required.** Publishing also needs X API credits. |
| Google Blogger | Title, labels, and optional image placeholders such as `[사진1]`. Search description can be stored on the draft, but the Blogger API does not fill the editor’s search-description field. |
| LinkedIn | Personal profile. Up to 3,000 characters; images JPG/PNG/GIF (up to 20). “Post privately” is visible to 1st-degree connections. The connection expires in about 60 days and must be renewed. |
| Tumblr | Recently launched. Posts, photos (JPG/PNG/GIF/WEBP), and video (MP4/MOV, up to 500 MB in the console). Hashtags in the caption become Tumblr tags. “Post privately” is visible only on your blog. MCP carousels are capped at 20 photos even though the console allows up to 30 on Tumblr. |

Not available as automatic MCP publishing:

- **Naver Clip** — Windows app only. The MCP server will not publish here.
- **Naver Blog** — manual queue only (you post yourself, then mark it done). Not official API publishing.
- **YouTube Community / Posts** — existing macro/beta path, not instant API publishing. It is not guaranteed to complete unattended.
- **Tistory, Lemon8** — not supported.

Some help and legal pages on the site may still list an older channel set. The table above follows the live console and the live MCP channel list.

## Connect

There is nothing to install. Use the URL below, then either sign in with OAuth or paste a connection key.

### 1. Claude (desktop or web custom connector)

The live guide documents a **Quick Connect** (OAuth) path:

1. In Claude, go to **Settings → Connectors → Add custom connector**.
2. URL: `https://1post.kr/mcp`. If asked for an auth method, choose **OAuth** and leave header/key fields empty.
3. Select **Connect**, sign in to OnePost if needed, review the “Allow AI Connection” screen, choose the store, and select **Allow**.
4. Return to Claude and try: “Show me my OnePost stores.”

If the connector form shows a request-header field instead of OAuth, use header name `Authorization` and value `Bearer opm_YOUR_KEY` (see keys below).

> This Quick Connect flow is documented on the live guide. This repository does not claim an independent end-to-end Claude login test.

### 2. ChatGPT (connectors / developer mode)

**Quick Connect (OAuth):** on the web, open [chatgpt.com/plugins](https://chatgpt.com/plugins) → **Add** → **Add custom MCP server**. URL: `https://1post.kr/mcp`. Choose **OAuth** and leave header/key fields empty. Then sign in and allow access, same as Claude.

**Connection key:** in the same form, name the server `OnePost`, URL `https://1post.kr/mcp`, transport **Streamable HTTP**, header name `Authorization`, header value `Bearer` plus a space plus your key. In the ChatGPT desktop app: **Settings → Plugins → Add → Add MCP server**.

Then try: “Show me my OnePost stores.”

> Same caveat as Claude: the flow is documented live. This repository does not claim an independent ChatGPT login test.

### 3. Cursor and other generic MCP clients

Add a remote server that posts JSON-RPC to `https://1post.kr/mcp`.

Example Cursor / generic `mcp.json` (put your key in an environment variable, never in a committed file):

```json
{
  "mcpServers": {
    "onepost": {
      "url": "https://1post.kr/mcp",
      "headers": {
        "Authorization": "Bearer ${env:ONEPOST_MCP_KEY}"
      }
    }
  }
}
```

A copy-paste template is in [examples/mcp.json](./examples/mcp.json). In Cursor, this can live in `.cursor/mcp.json` (project) or `~/.cursor/mcp.json` (all projects).

Cursor also supports OAuth for remote Streamable HTTP servers. Point the URL at `https://1post.kr/mcp` and complete sign-in if prompted. **OAuth from Cursor has not been verified in this documentation.**

The live server accepts **POST JSON-RPC** at `/mcp`. A GET request does not start an SSE stream (it returns HTTP 405). The official guide still tells ChatGPT to select **Streamable HTTP**. Unauthenticated requests return HTTP 401 with a `WWW-Authenticate: Bearer` challenge and OAuth discovery at `https://1post.kr/.well-known/oauth-protected-resource/mcp`.

### Connection keys

1. Sign in at [1post.kr](https://1post.kr).
2. Open **AI Connection** in the left menu (or go to [https://1post.kr/mcp/guide](https://1post.kr/mcp/guide)).
3. Generate a key and copy it immediately. The full key is shown only once.
4. Choose only the scopes you need. Public OAuth metadata lists: `channels:read`, `media:write`, `drafts:write`, `jobs:read`, `jobs:write`.
5. Send it as `Authorization: Bearer opm_...`.

Treat the key like a password. Do not share it or commit it to git. The `opm_...` value in docs is a shape example, not a real key.

A key alone cannot publish. Publishing still requires confirmation in the chat.

### Auth summary

| Method | When to use | Status |
| --- | --- | --- |
| OAuth 2 (authorization code, PKCE S256, refresh tokens, dynamic client registration) | Claude / ChatGPT Quick Connect, and other clients that support MCP OAuth | Documented on the live guide and advertised by the public discovery endpoints |
| Bearer API key (`opm_...`) | Grok custom MCP, Cursor, and clients with a request-header field | URL + header connection and store listing were verified on 7 Nov 2026, per the live guide |

## Tools

These tools are exposed by the live MCP server:

| Tool | What it does |
| --- | --- |
| `list_clients` | Lists stores you can access. Read-only. |
| `list_channels` | Shows which channels are connected for a store. Does not return tokens. |
| `get_connect_link` | Returns a page URL so **you** can connect a channel. The assistant must not open the link or read credentials. |
| `upload_media` | Stores photos or one video from the chat and returns upload IDs. Photos: up to 20, in order. Do not mix photos and video. |
| `get_upload_link` | One-time upload page (about 30 minutes) if you cannot attach files in chat. |
| `list_uploads` | Lists existing upload IDs / batches for a store. |
| `create_draft` | Saves an unpublished draft for one or more channels. Optional `scheduledAt` is Korea Standard Time, `YYYY-MM-DDTHH:mm`, at most 3 days ahead. |
| `update_draft` | Edits a draft (this clears any previous approval preview). |
| `get_draft` | Reads a draft and its approval state. |
| `publish_draft` | Publishes or schedules the draft. **Confirmation required** (see Safety). |
| `get_job` | Reads a publish job’s status and live post URLs when they are ready. |
| `list_scheduled` | Lists your own unpublished scheduled posts (web and MCP). |
| `cancel_scheduled` | Cancels unpublished parts of a schedule. **Confirmation required.** Already posted channels are not deleted. |
| `get_channel_analysis` | Reads store channel metrics (views, followers, post counts, 7-day comparison, including Naver Clip weekly views when available). Read-only. If a value is missing, the assistant should say so and not invent numbers. |
| `prepare_report_mail` | Builds a weekly or monthly report email **preview** and a one-time confirm code. Does not send mail. |
| `send_report_mail` | Sends that preview. **Confirmation required.** |

`prepare_report_mail` and `send_report_mail` are implemented on the live server and are offered when report mail is available for the account. They are not currently listed in the public guide table.

To change a scheduled time, cancel the schedule and create a new draft. Already published posts cannot be edited or deleted through MCP.

## Example prompts

- “Show me my OnePost stores.”
- “Which channels are connected for this store?”
- “Give me a link to connect Instagram. I’ll open it myself.”
- “Upload this photo and draft a post for Instagram, Threads, and Tumblr. Don’t publish until I say yes.”
- “Schedule this for 2026-12-01T10:00 Korea time, then show me the preview.”
- “How did this store perform in the last 7 days?”
- “When the publish job finishes, show me the post links.”

## Safety

- **Human confirmation before publishing.** `publish_draft`, `cancel_scheduled`, and `send_report_mail` first return a preview and a one-time `confirmCode` (valid for 10 minutes, single use). The assistant should show you the summary and only call again with `confirm=true` and that code after you clearly agree. If you are silent or unsure, nothing is published.
- Connection keys cannot skip that confirmation.
- Monthly plan limits and duplicate-prevention rules still apply to MCP publishes.
- Decline the OnePost authorization screen if it appears on an unexpected URL.
- The assistant must not open channel-connect links, read tokens, or ask you to paste passwords into the chat.
- Failed or partial platform errors can still happen (API limits, app review, expired LinkedIn connections, missing X credits). Check `get_job` and the console job list.

## Pricing

See the live page: [https://1post.kr/pricing](https://1post.kr/pricing)

- **Free** — KRW 0 / month. 1 store, 15 publishes per month. X (Twitter) publishing is not included.
- **Starter** — KRW 9,900 / month. 1 store, unlimited publishes, includes X, plus AI caption/title drafts.

One upload to several channels at once counts as one publish. Video production / agency work is a separate service. Payment currently works with cards issued in Korea; international cards are listed as in preparation.

## Privacy, terms, and support

- Setup guide: [https://1post.kr/mcp/guide](https://1post.kr/mcp/guide)
- Terms: [https://1post.kr/terms](https://1post.kr/terms)
- Privacy policy: [https://1post.kr/privacy](https://1post.kr/privacy)
- Pricing: [https://1post.kr/pricing](https://1post.kr/pricing)
- Help: [https://1post.kr/help](https://1post.kr/help)
- Contact: use the contact details on the [OnePost website](https://1post.kr).

## Official registry metadata

[server.json](./server.json) follows the MCP Registry `2025-12-11` schema for a **remote-only** server (`remotes`, no `packages`). It is a draft until this repository is published and the `repository.url` matches the real GitHub URL. Suggested registry name is `kr.1post/mcp`, verified with DNS or HTTP on `1post.kr`.

Do not treat this file as an already-published listing.

## License

The files in this repository (documentation and listing config) are under the [MIT License](./LICENSE). The hosted OnePost service itself is not open source.
