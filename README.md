<p align="center">
  <img src="icon.png" width="112" height="112" alt="기술 레이더">
</p>

<h1 align="center">기술 레이더 MCP</h1>

<p align="center">
  지금 뜨는 개발 도구·AI 모델·보안 공지를 <b>10분마다</b> 모아 <b>한국어로</b> 정리해 주는 MCP 서버<br>
  Cursor·VS Code·Claude·ChatGPT·Antigravity·Codex·Gemini CLI 등 MCP를 쓰는 에이전트라면 어디서든 “요즘 뭐가 뜨지?”, “내 의존성 괜찮아?”를 바로 물어볼 수 있어요.
</p>

<p align="center">
  <a href="https://insiders.vscode.dev/redirect/mcp/install?name=tech-radar&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fradar-mcp.geuljari.com%2Fmcp%2Fme%22%7D"><img src="https://img.shields.io/badge/VS_Code-설치-0098FF?style=for-the-badge&logo=visualstudiocode&logoColor=white" alt="VS Code에 설치"></a>
  <a href="https://cursor.com/en/install-mcp?name=tech-radar&config=eyJ1cmwiOiJodHRwczovL3JhZGFyLW1jcC5nZXVsamFyaS5jb20vbWNwL21lIn0%3D"><img src="https://img.shields.io/badge/Cursor-설치-000000?style=for-the-badge&logo=cursor&logoColor=white" alt="Cursor에 설치"></a>
  <a href="https://radar.geuljari.com/agent"><img src="https://img.shields.io/badge/연결_안내-radar.geuljari.com-5B6CF0?style=for-the-badge" alt="연결 안내"></a>
</p>

---

## 무엇을 하나요

| | |
|---|---|
| 🔭 **지금 뜨는 기술** | GitHub 트렌딩·Hacker News·Hugging Face·논문 등에서 반응이 큰 것을 골라, 한 줄 한국어 설명과 함께 |
| 🔎 **기술 찾기·자세히** | 이름으로 찾고, 무엇인지·왜 좋은지·왜 뜨는지·어디에 쓰는지·해 보기 명령까지 |
| 🛡️ **보안 알림** | 개발 도구·라이브러리 보안 공지를 위험한 순으로(실제 악용·치명 먼저). 고친 버전과 지금 할 일 |
| 📦 **내 의존성 점검** | `package.json`·`requirements.txt`를 주면 해당하는 보안 공지만 골라 줌(받은 내용은 저장하지 않음) |
| ☀️ **아침 브리핑** | 그날 꼭 볼 세 가지와 써 볼 것·지켜볼 것 |
| ⭐ **내 별표** | 나중에 볼 소식을 메모와 함께 별표하고, 별표한 것에서만 다시 찾기(웹·앱 저장함과 같은 목록) |

## 이렇게 물어보세요

```text
요즘 뜨는 AI 에이전트 도구 알려 줘
이 프로젝트 package.json 보안 점검해 줘
오늘 아침 브리핑 요약해 줘
이거 나중에 볼래 — 별표해 두고 "벡터 DB 후보"라고 메모해 줘
전에 별표한 벡터 DB 후보 다시 보여 줘
```

## 연결하기

주소: `https://radar-mcp.geuljari.com/mcp/me` (Streamable HTTP)

처음 연결하면 브라우저가 열리고, 기술 레이더에 Apple·Google로 로그인한 뒤 **연결하기**를 한 번 누르면 끝나요(MCP OAuth).

<details>
<summary><b>VS Code (GitHub Copilot)</b></summary>

위의 **VS Code 설치** 단추를 누르거나, 명령 팔레트에서 `MCP: Add Server` → HTTP → 위 주소.
</details>

<details>
<summary><b>Cursor</b></summary>

위의 **Cursor 설치** 단추를 누르거나, `~/.cursor/mcp.json`에:

```json
{ "mcpServers": { "tech-radar": { "url": "https://radar-mcp.geuljari.com/mcp/me" } } }
```
</details>

<details>
<summary><b>Claude Code</b></summary>

```bash
claude mcp add --transport http tech-radar https://radar-mcp.geuljari.com/mcp/me
```

그다음 Claude Code에서 `/mcp` → `tech-radar` → **Authenticate**.
</details>

<details>
<summary><b>Claude 앱 (claude.ai · 데스크톱)</b></summary>

설정 → 커넥터 → **사용자 지정 커넥터 추가** → 이름 `기술 레이더`, 주소 붙여 넣기 → 추가 → 연결.
</details>

<details>
<summary><b>ChatGPT</b></summary>

ChatGPT에서 **사용자 지정 MCP 서버 추가**(플러그인 또는 설정 → 앱) → 이름 `기술 레이더`, 주소 붙여 넣기, 인증 **OAuth** → 만들기. 사용자 지정 MCP 서버는 유료 요금제에서 쓸 수 있어요.
</details>

<details>
<summary><b>Google Antigravity</b></summary>

에이전트 창의 ⋯ → **MCP 서버 관리** → 원본 설정 보기(`mcp_config.json`)에:

```json
{ "mcpServers": { "tech-radar": { "serverUrl": "https://radar-mcp.geuljari.com/mcp/me" } } }
```
</details>

<details>
<summary><b>OpenAI Codex</b></summary>

```bash
codex mcp add tech-radar --url https://radar-mcp.geuljari.com/mcp/me
codex mcp login tech-radar
```

Codex CLI·IDE 확장·앱이 같은 설정을 함께 써요.
</details>

<details>
<summary><b>Gemini CLI</b></summary>

```bash
gemini mcp add --transport http tech-radar https://radar-mcp.geuljari.com/mcp/me
```

그다음 Gemini CLI에서 `/mcp auth tech-radar`.
</details>

<details>
<summary><b>Windsurf</b></summary>

Cascade 창의 MCP 아이콘 → 설정 열기(`mcp_config.json`)에:

```json
{ "mcpServers": { "tech-radar": { "serverUrl": "https://radar-mcp.geuljari.com/mcp/me" } } }
```
</details>

<details>
<summary><b>그 밖의 도구 (Zed · JetBrains · Cline · Kiro …)</b></summary>

MCP 서버 추가에서 종류를 **HTTP(Streamable HTTP)**로 고르고 위 주소를 넣어요. 로그인 창이 뜨면 **연결하기**. 로그인 창을 못 띄우는 도구는 아래의 로그인 없는 주소를 쓰세요.
</details>

<details>
<summary><b>로그인 없이 찾아보기만</b></summary>

`https://radar-mcp.geuljari.com/mcp` 를 쓰면 로그인 없이 찾아보기 도구를 쓸 수 있어요(별표 도구는 로그인해야 써요).
</details>

## 도구

| 도구 | 하는 일 |
|---|---|
| `trending` | 지금 뜨는 기술·도구·모델 목록(분야·출처로 거르기) |
| `search` | 이름·설명으로 찾기 |
| `get_item` | 소식 하나의 한국어 설명 전체 |
| `security_alerts` | 보안 공지(생태계·패키지로 거르기) |
| `check_dependencies` | 의존성 목록에서 해당하는 보안 공지 |
| `briefing` | 아침 브리핑(날짜 지정 가능) |
| `topics` | 주제별 오늘 소식 수와 평소 대비 증가율 |
| `save` · `saved` · `unsave` | 내 별표 저장·찾기·풀기(로그인 필요) |

## 개인정보

- 로그인은 별표(저장함·내 분야 연동) 기능에 쓰여요. 로그인 정보(계정 식별값·이메일·이름)와 별표한 소식·메모를 저장해요. 자세한 것은 [개인정보 처리방침](https://radar.geuljari.com/privacy).
- `check_dependencies`에 준 파일 내용은 그 요청 안에서만 쓰고 저장하지 않아요.
- 같은 곳에서 1분에 60번 넘게 부르면 잠시 멈춰요.

---

<details>
<summary><b>English</b></summary>

**Tech Radar** is a remote MCP server that tracks trending developer tools, AI models and security advisories every 10 minutes and explains them in Korean.

- Endpoint: `https://radar-mcp.geuljari.com/mcp/me` (Streamable HTTP, OAuth sign-in with Apple or Google for personal stars). Browse-only without sign-in: `https://radar-mcp.geuljari.com/mcp`.
- Tools: `trending`, `search`, `get_item`, `security_alerts`, `check_dependencies`, `briefing`, `topics`, `save`, `saved`, `unsave`.
- Website: https://radar.geuljari.com
</details>
