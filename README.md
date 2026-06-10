# CoreBridge Jira + Fathom Cursor Bundle

This bundle sets up Cursor to:

- Pull **Fathom** and **Loom** transcripts (Chrome DevTools MCP).
- Search/create **Jira RMAP** ideas and **END** delivery tickets (Atlassian Rovo MCP).
- Turn a Fathom meeting **or** a Loom recording into **numbered Bugs / Feature Requests / Action items**, run an **RMAP duplication check**, and **create RMAPs** (and END Bug/Hotfix/Task/Story) with the correct formatting.

It contains the two MCP server configs and the related Cursor skills. **No secrets are included** — Jira uses your own OAuth login; Fathom is optional and uses your own key.

---

## Contents

```
corebridge-jira-fathom-bundle/
  README.md                                  <- this file
  mcp.json                                   <- Chrome DevTools + Atlassian Rovo MCP servers
  skills/
    fathom-transcript/SKILL.md               <- get a Fathom transcript from a share link
    fathom-meeting-to-bugs-features-actions/SKILL.md   <- Fathom meeting -> bugs/features/actions + RMAP creation
    loom-transcript/SKILL.md                 <- get a Loom transcript from a share link
    loom-meeting-to-bugs-features-actions/SKILL.md     <- Loom recording -> bugs/features/actions + RMAP creation
    jira-rmap-to-tickets/
      SKILL.md                               <- RMAP -> END Bug/Task/Hotfix/Story
      reference.md                           <- full Bug/Hotfix/Story formatting + field mappings
```

---

## Prerequisites

1. **Cursor** (recent version that supports MCP, including remote/`url` MCP servers).
2. **Node.js v18+** (LTS recommended) — required for the Chrome DevTools MCP, which runs via `npx`.
   - Windows: `winget install -e --id OpenJS.NodeJS.LTS`
   - macOS: `brew install node`
   - Verify in a **new** terminal: `node --version` and `npx --version`.
3. **Google Chrome** installed (the Chrome DevTools MCP drives a Chrome instance).
4. **Atlassian Cloud** access to your Jira site (this bundle targets `corebridge.atlassian.net`). Rovo MCP does **not** support Jira Server/Data Center.

---

## Install

Cursor reads user-level MCP config and skills from your home `.cursor` folder.

- **Windows:** `C:\Users\<you>\.cursor\`
- **macOS/Linux:** `~/.cursor/`

### 1. MCP servers

Copy `mcp.json` to your `.cursor` folder:

- Windows: copy to `C:\Users\<you>\.cursor\mcp.json`
- macOS/Linux: copy to `~/.cursor/mcp.json`

If you already have an `mcp.json`, merge the two `mcpServers` entries instead of overwriting.

`mcp.json` contents:

```json
{
  "mcpServers": {
    "atlassian-rovo-mcp": {
      "url": "https://mcp.atlassian.com/v1/mcp/authv2"
    },
    "chrome-devtools": {
      "command": "cmd",
      "args": ["/c", "npx", "-y", "chrome-devtools-mcp@latest"]
    }
  }
}
```

> **macOS/Linux note:** change the `chrome-devtools` command to not use `cmd`:
> ```json
> "chrome-devtools": { "command": "npx", "args": ["-y", "chrome-devtools-mcp@latest"] }
> ```
> The `cmd /c` wrapper is a Windows-only reliability fix for launching `npx`.

### 2. Skills

Copy the folders under `skills/` into your `.cursor/skills/` folder, e.g.:

- `C:\Users\<you>\.cursor\skills\fathom-transcript\`
- `C:\Users\<you>\.cursor\skills\fathom-meeting-to-bugs-features-actions\`
- `C:\Users\<you>\.cursor\skills\loom-transcript\`
- `C:\Users\<you>\.cursor\skills\loom-meeting-to-bugs-features-actions\`
- `C:\Users\<you>\.cursor\skills\jira-rmap-to-tickets\`

### 3. Restart Cursor

**Fully quit and reopen** Cursor (not just reload) so it picks up the new `mcp.json` and the updated PATH (so it can find `npx`).

---

## Authentication

### Atlassian Rovo MCP (Jira) — OAuth, no API token needed

1. After restart, open **Cursor → Settings → Tools & MCP**. You should see `atlassian-rovo-mcp` and `chrome-devtools`.
2. Trigger the Atlassian sign-in: either enable/connect `atlassian-rovo-mcp` from that panel, or just ask the agent to do anything in Jira. A browser window opens for **OAuth 2.1**.
3. Sign in to your Atlassian Cloud site and **approve** access once. The server then turns connected/green.

In Cursor's agent, the server is referenced as **`user-atlassian-rovo-mcp`**. If Jira calls report "needs authentication," the agent can call the `mcp_auth` tool for that server (empty args `{}`) to start the OAuth flow.

**If OAuth is blocked:** your Atlassian org may use IP allowlisting or may require API-token auth for Rovo MCP. An admin must allow your IP and/or enable the appropriate auth method. See Atlassian's "Setting up IDEs" docs for the Rovo MCP Server.

### Chrome DevTools MCP

No login. On first use it launches a Chrome instance; Chrome may prompt to allow a remote debugging session.

### Fathom (optional)

Transcript retrieval works **without** any Fathom credentials via Chrome DevTools (open link → Copy Transcript) or by pasting the transcript. If you want API-based retrieval, set your own key (do **not** commit it):

- Env vars `FATHOM_API_KEY` (and `FATHOM_WEBHOOK_SECRET` for webhook verification), **or**
- A file at `~/.cursor/fathom-credentials.env`.

---

## Verify

Ask the agent something like:

- "How many RMAPs did I create this month?" → confirms Jira/RMAP search works.
- Paste a **Fathom** link and ask for "numbered bugs, feature requests, and action items" → confirms the full Fathom → RMAP pipeline.
- Paste a **Loom** link and ask the same → confirms the Loom → RMAP pipeline.

To get your Jira `cloudId` (used by the skills), the agent calls `getAccessibleAtlassianResources`.

---

## Optional / not included

- **`corebridge-jira-dev-teams-and-sprints.json`** — the `jira-rmap-to-tickets` skill uses this for Team (`customfield_10117`) and Sprint (`customfield_10122`) IDs when routing END tickets. It is **not** included (environment-specific and may change). Place your own at `~/.cursor/corebridge-jira-dev-teams-and-sprints.json`. If missing, the skill falls back to looking up IDs from a similar existing END/RMAP issue.
- **Secrets** — no API tokens, OAuth tokens, or credential files are bundled, by design.

---

## RMAP / END field quick reference

| Field | Key | Notes |
|-------|-----|-------|
| Summary | `summary` | Customer-friendly title |
| Description | `description` | Short, customer-facing |
| RMAP Summary Detail | `customfield_11086` | <= 225 chars, release-notes style |
| RMAP type | `customfield_11093` | `10356` Bug, `10357` Feature Request, `10358` Task, `10359` Enhancement |

RMAP project key: `RMAP`. Delivery project key: `END`. Base browse URL: `https://corebridge.atlassian.net/browse/`.
