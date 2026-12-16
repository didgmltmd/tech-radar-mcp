<p align="center">
  <img src="icon.png" width="96" height="96" alt="Tech Radar">
</p>

<h1 align="center">Tech Radar MCP</h1>

<p align="center">
  Find developer tools, compare options for your stack, and check recent advisories from your editor.<br>
  The feed refreshes every 10 minutes and links back to the original sources.
</p>

<p align="center">
  <a href="https://insiders.vscode.dev/redirect/mcp/install?name=tech-radar&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fradar-mcp.geuljari.com%2Fmcp%2Fme%22%7D"><img src="https://img.shields.io/badge/VS_Code-Install-0098FF?style=for-the-badge&logo=visualstudiocode&logoColor=white" alt="Install in VS Code"></a>
  <a href="https://cursor.com/en/install-mcp?name=tech-radar&config=eyJ1cmwiOiJodHRwczovL3JhZGFyLW1jcC5nZXVsamFyaS5jb20vbWNwL21lIn0%3D"><img src="https://img.shields.io/badge/Cursor-Install-000000?style=for-the-badge&logo=cursor&logoColor=white" alt="Install in Cursor"></a>
  <a href="#client-setup"><img src="https://img.shields.io/badge/Setup_guide-All_clients-5B6CF0?style=for-the-badge" alt="Setup guide"></a>
</p>

[Try it without signing in](#quick-start) · [See real results](#real-results) · [Configure your client](#client-setup) · [Explore all 22 tools](#tools)

> This guide covers **1.4.0**. Check the version in your client's MCP `initialize` response.

## Quick start

Add a remote MCP server named `tech-radar` using **Streamable HTTP**. Choose the URL that fits your workflow.

| Access | Server URL | What you can do |
| --- | --- | --- |
| Public | `https://radar-mcp.geuljari.com/mcp` | Browse trends, compare tools, get recommendations, and check dependencies without an account. |
| Personal | `https://radar-mcp.geuljari.com/mcp/me` | Use all 18 public tools, manage shared bookmarks and notes, and get a personal briefing. |

The install buttons above use the personal endpoint. Sign in with Apple or Google and approve the OAuth connection in your browser. For a quick trial, use the public URL.

Try this prompt in your assistant.

> Show me one project trending on GitHub today. Explain what it does in Korean and link to the repository.

## Real results

### Try a package profile without signing in

Call `tech_profile` on the public endpoint with `{"query":"vite","language":"en","compact":true}`.

On December 16, 2026 (KST), version 1.4.0 returned **Vite 8.4.4** as one release with links to both [npm](https://www.npmjs.com/package/vite/v/8.4.4) and [GitHub](https://github.com/vitejs/vite/releases/tag/v8.4.4). The profile also included a recent package advisory. An advisory match by name alone does not establish whether your installed version is affected.

For a bilingual search, call `archive_search` with `{"query":"리액트","limit":20,"compact":true}` and repeat with `React`. Both returned the same 13 items in our December 16 check. Results change as new material arrives. [Try the same search on the web](https://radar.geuljari.com/explore?q=%EB%A6%AC%EC%95%A1%ED%8A%B8).

The earlier examples below were captured on **December 15, 2026 (KST)**.

### 1. Find a project on GitHub Trending

Call `trending` with `{"source":"github","limit":1}`.

> 기술 레이더 · 지금 뜨는 기술 · GitHub 트렌딩 (2026-12-15T22:16:29+09:00 기준)
>
> 1. **HyperFrames** — HTML로 작성하여 MP4 비디오를 만드는 오픈소스 AI 에디터
>    - id: `github:heygen-com/hyperframes` · GitHub 트렌딩 · 오늘 +3,188★ · AI·모델, AI 에이전트, 프론트엔드
>    - [원문](https://github.com/heygen-com/hyperframes)

The result includes a one-line summary, the daily star count, and an ID you can use in the next call.

### 2. See where you could use it

Pass that ID to `get_item` with `{"id":"github:heygen-com/hyperframes"}`.

> **어디에 써요**
>
> - TikTok/Instagram용 UGC 영상 편집
> - 멀티 카메라 녹화 기반 팟캐스트 에피소드 편집
> - 웹사이트 기반 제품 데모 및 튜토리얼 영상 제작
> - 데이터 시각화 및 차트 애니메이션

One suggested use is creating product demos and tutorials from a website. For a live query, pass the ID from your own result.

### 3. Find topics getting more attention than usual

Call `topics` with `{"limit":2}`.

> 기술 레이더 · 뜨는 주제(평소 대비)
>
> 1. **데스크톱·모바일 앱** 오늘 14건 · 평소 3.6건 · +289%
> 2. **MCP** 오늘 15건 · 평소 4.3건 · +249%

Tech Radar counted 15 MCP stories that day, up 249% from its daily average of 4.3. [Explore topic trends](https://radar.geuljari.com/trends).

### 4. Follow a project over time

In a local test of **1.2.0** using seven days of public data through December 15, 2026 (KST), `trend_history` with `{"id":"github:heygen-com/hyperframes","days":7}` returned these fields.

```json
{
  "observedDays": 7,
  "appearances": 3,
  "streak": 3,
  "starChange": null
}
```

HyperFrames appeared on three consecutive days. The archive had fewer than two cumulative star counts, so the change in stars was unknown. Missing measurements stay `null`.

### 5. Track a package across releases and download statistics

On December 15, 2026, the public server returned these values for `growth` with `{"query":"vite","language":"en"}`.

| Observation | Result |
| --- | ---: |
| npm downloads, December 8–14 UTC | 317,389,986 |
| npm downloads, December 1–7 UTC | 312,239,098 |
| Change | +1.6% |
| GitHub stars at 14:29 UTC | 84,500 |
| GitHub release | [v8.4.4](https://github.com/vitejs/vite/releases/tag/v8.4.4) |

[npm download counts](https://github.com/npm/registry/blob/main/docs/download-counts.md) include repeated installs. Star changes appear once there is an observation seven days earlier. Missing measurements stay blank.

The 1.3.0 session returned separate GitHub and npm entries and one recent notice for `project_alerts` with `{"packages":[{"name":"vite","ecosystem":"npm"}]}`. This request omitted the installed version, so the match only identifies a notice to review.

### 6. Look beyond the rankings

`archive_search` with `{"category":"korea","limit":2}` returned [Toss Securities’ article about its LLM gateway](https://toss.tech/article/securities-llm-gateway) and a Naver D2 article on post-quantum cryptography. Pass the returned `cursor` to continue from the last result, even as new items arrive.

[Explore the archive](https://radar.geuljari.com/explore) or [set up project alerts](https://radar.geuljari.com/explore?tab=watch) on the web. Project selections and read status stay in that browser. The site checks for notices while open. The MCP tool returns results on demand.

## Project workflows

| Ask your assistant | How the server answers |
| --- | --- |
| “We use TypeScript. Find tools for editing video.” | `recommend` with `{"stack":["TypeScript"],"goals":["video editing"]}` ranks matching feed entries and shows the terms behind each suggestion. |
| “Compare two candidates over the last two weeks.” | Pass two to four result IDs in `compare.ids` and set `days` to `14`. Review shared tags, differences, use cases, and days seen. |
| “What changed since last Friday?” | Pass the date in Korea as `whats_new.since` in `YYYY-MM-DD` format. Save the returned `asOfDate` for the next check. |
| “What should I read next?” | After sign-in, `personal_briefing` uses your fields and saved topics to surface stories you have not bookmarked. |

Use `language` with `ko` (default), `en`, or `ja` for labels and guidance. Source text, Korean commentary, and personal notes keep their original language. The connected assistant can translate them. Each successful call returns readable text and `structuredContent` with `tool`, `language`, and `data`.

## Client setup

The examples below use the personal URL. For public access, remove `/me` and skip sign-in.

<details>
<summary><strong>VS Code with GitHub Copilot</strong></summary>

Use the **Install in VS Code** button above, or open the Command Palette, run `MCP: Add Server`, choose **HTTP**, and enter the server URL. Name the server `tech-radar`.

</details>

<details>
<summary><strong>Cursor</strong></summary>

Use the **Install in Cursor** button above, or add the server to `~/.cursor/mcp.json`. If you already have an `mcpServers` object, merge the new entry into it.

```json
{
  "mcpServers": {
    "tech-radar": { "url": "https://radar-mcp.geuljari.com/mcp/me" }
  }
}
```

</details>

<details>
<summary><strong>Claude Code</strong></summary>

```bash
claude mcp add --transport http tech-radar https://radar-mcp.geuljari.com/mcp/me
```

Run `/mcp` in Claude Code, select `tech-radar`, then choose **Authenticate**.

</details>

<details>
<summary><strong>Claude on the web or desktop</strong></summary>

In **Settings → Connectors**, add a custom connector named `Tech Radar`. Enter the server URL, connect, and approve access.

</details>

<details>
<summary><strong>ChatGPT</strong></summary>

In an account or workspace that allows custom MCP apps, add the server under **Settings → Apps**. Enter the server URL and choose **OAuth** for the personal endpoint.

</details>

<details>
<summary><strong>Codex</strong></summary>

```bash
codex mcp add tech-radar --url https://radar-mcp.geuljari.com/mcp/me
codex mcp login tech-radar
```

</details>

<details>
<summary><strong>Gemini CLI</strong></summary>

```bash
gemini mcp add --transport http tech-radar https://radar-mcp.geuljari.com/mcp/me
```

Run `/mcp auth tech-radar` in Gemini CLI to sign in.

</details>

<details>
<summary><strong>Google Antigravity and Windsurf</strong></summary>

Open your client's MCP settings and merge this entry into `mcp_config.json`.

```json
{
  "mcpServers": {
    "tech-radar": { "serverUrl": "https://radar-mcp.geuljari.com/mcp/me" }
  }
}
```

</details>

<details>
<summary><strong>Other MCP clients</strong></summary>

Choose Streamable HTTP and paste either URL from [Quick start](#quick-start). If your client cannot open an OAuth flow, use the public endpoint.

</details>

## Tools

| Tool | When to use it |
| --- | --- |
| `trending` | Browse popular projects, models, and papers. Filter by field or source, such as GitHub, Hacker News, or Hugging Face. |
| `search` | Find items in the feed and archive by name, description, or topic. |
| `archive_search` | Search ranked and unranked items by category and up to 12 keywords. Browse with `limit` and `cursor`. |
| `discover_mcp` | Search recently observed [MCP Registry](https://registry.modelcontextprotocol.io/) listings. Verify the publisher and current status before connecting. |
| `tech_profile` | Look up tracked releases, weekly downloads, stars, relevant reading and recent advisories for a package. Supply an optional installed `version`. |
| `growth` | Compare weekly npm downloads, GitHub stars and releases for tracked packages. |
| `project_alerts` | Check up to 100 public package names against tracked releases and current advisories. |
| `get_item` | Look up an item by ID for its source, Korean explanation, and use cases when available. |
| `topics` | Compare today's story counts with the usual daily average. |
| `briefing` | Read the latest morning briefing or pass a date in `YYYY-MM-DD` format. |
| `security_alerts` | Browse recent advisories by ecosystem or package, with affected and fixed versions when available. |
| `check_dependencies` | Check package lists, `package.json`, `package-lock.json` (v1–3), or `requirements.txt` against the current advisory feed. |
| `trend_history` | Track a topic's daily count or an item's appearances and recorded GitHub stars over 1–30 days. Use either `topic` or `id`. |
| `whats_new` | Find items new to the observation window, returning items, release announcements, and topic changes since a prior date. |
| `compare` | Compare two to four IDs with the same observation window, stack, and goals. |
| `alternatives` | Find candidates with related capabilities. Verify API compatibility before switching. |
| `recommend` | Provide public stack names, goals, or field IDs for evidence-based suggestions. |
| `assess_adoption` | Review project fit, observed activity, and available release data. Supply an explicit package and version to include advisory checks. |
| `personal_briefing` | Get stories based on synced fields and bookmarked items. Add one-time interests if needed. Requires sign-in. |
| `save` | Bookmark an item by ID with an optional note. Requires sign-in. |
| `saved` | List bookmarks or search within saved items and notes. Requires sign-in. |
| `unsave` | Remove a bookmark by ID. Requires sign-in. |

Use `compact: true` with `search`, `archive_search`, `discover_mcp`, or `tech_profile` to reduce response size. English and Korean aliases cover common technologies and concepts. Package inputs in `project_alerts` should use the published package name and ecosystem.

Recommendations use keywords, source descriptions, and topic tags. They cannot verify compatibility or maintenance quality. The archive records feed appearances, so a gap can reflect incomplete collection. Package profiles cover a curated set of projects. An untracked package can still have related articles or advisories.

## Dependency checks and privacy

- **Share only what you need.** You can send package names, ecosystems, and installed versions instead of an entire file. Remove credentials, private URLs, and unrelated metadata before submitting a manifest.
- **Check the scope.** The server compares up to 500 entries per call with the current advisory feed. A version range may differ from what is installed. Use exact installed versions when possible. An overlapping npm range or an unpinned Python requirement needs review. Unsupported version formats remain unresolved. Split inputs larger than 500 entries before calling. A result with no matches only covers the advisories in that feed.
- **Data handling.** Tech Radar processes stack names, goals, and dependency inputs for the request without saving them. Personal features store account details, bookmarks, and notes. Read the [privacy policy](https://radar.geuljari.com/privacy).
- **Rate limit.** The service allows 60 requests per minute per IP address. If you receive HTTP 429, wait a minute before retrying.

## Registry and support

Tech Radar is a hosted service. This repository contains the installation guide, icon, and [registry metadata](server.json). The server implementation is maintained separately.

[Official MCP Registry entry](https://registry.modelcontextprotocol.io/v0.1/servers/io.github.didgmltmd%2Ftech-radar/versions/latest) · [Tech Radar website](https://radar.geuljari.com/) · [Report an issue](https://github.com/didgmltmd/tech-radar-mcp/issues)
