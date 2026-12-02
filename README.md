# DocNexus NexusIQ MCP Server

Ask US healthcare claims questions in plain English from any AI assistant and get answers with numbers and tables, backed by DocNexus NexusIQ and de-identified US medical and pharmacy claims.

This is a **hosted, remote MCP server**. There is nothing to install or run. This repository holds documentation only; the server source is not public.

- **MCP endpoint:** `https://mcp.docnexus.ai/nexusiq/mcp` (Streamable HTTP)
- **Website:** https://mcp.docnexus.ai
- **Registry name:** `ai.docnexus.mcp/nexusiq`

For provider, KOL and organization search, see the separate DocNexus Advanced Search server: https://github.com/docnexusai/docnexus-mcp-server

## What it does

| Tool | What it does |
|---|---|
| `ask_nexusiq` | Ask a claims question: prescribers, patients, procedures, drugs, payers, markets, trends. Usually answers in under 20 seconds. |
| `answer_clarification` | Send your answer when NexusIQ asks a clarifying question (for example, count by patients or claims, time window) |
| `get_run` | Check a question that is still working, or reopen an earlier answer |
| `list_recent_runs` | Your most recent NexusIQ questions |
| `nexusiq_account` | Your plan, daily question limit and today's usage |

Every tool is **read-only**: nothing in your DocNexus account is created, changed or deleted. Answers return the numbers and a table preview of up to 10 rows, with a link to the full answer in the DocNexus app.

Example questions:

- "How many oncologists in Texas prescribed Keytruda in 2024, by city?"
- "How many patients are on Ozempic?" (NexusIQ asks how to count, then answers)
- "Compare GLP-1 new patient starts in Ohio this year versus last year."
- "Now break that down by year for 2022 to 2024."

## Configure

You need a DocNexus account with NexusIQ access. Sign-in uses OAuth 2.1 with PKCE: the first time you connect, your client opens the NexusIQ sign-in page at `superagent.docnexus.ai`, where you sign in and approve access.

### GitHub Copilot (VS Code)

Add to `.vscode/mcp.json`:

```json
{
  "servers": {
    "docnexus-nexusiq": {
      "type": "http",
      "url": "https://mcp.docnexus.ai/nexusiq/mcp"
    }
  }
}
```

Start the server from the MCP view and sign in when prompted.

### Claude

Find **DocNexus NexusIQ** in the Claude connectors directory, or Settings → Connectors → **Add custom connector** → paste `https://mcp.docnexus.ai/nexusiq/mcp`.

### ChatGPT

Settings → Apps & Connectors → **Create** (Developer mode) → paste `https://mcp.docnexus.ai/nexusiq/mcp`, auth **OAuth**.

### Gemini CLI

Install the extension (this repo is a Gemini CLI extension):

```bash
gemini extensions install https://github.com/docnexusai/docnexus-nexusiq-mcp-server
gemini   # then: /mcp auth docnexus-nexusiq
```

Or add the server directly:

```bash
gemini mcp add -t http docnexus-nexusiq https://mcp.docnexus.ai/nexusiq/mcp
```

### Antigravity

```bash
agy plugin install https://github.com/docnexusai/docnexus-nexusiq-mcp-server
```

Then open `/plugin`, expand **docnexus-nexusiq** under Installed, and choose **Sign in**.

### Any other MCP client

Point it at `https://mcp.docnexus.ai/nexusiq/mcp` with Streamable HTTP transport and OAuth. The server supports dynamic client registration, so no client ID is needed.

## Privacy and support

- Privacy policy: https://docnexus.ai/privacy-policy
- Terms: https://mcp.docnexus.ai/terms
- Support: customer-success@docnexus.ai
