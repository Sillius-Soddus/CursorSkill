---
name: loom-transcript
description: Pulls the transcript from a Loom video/recording share link the user provides. Use when the user has a Loom link and wants to get the transcript text (e.g. for notes, action items, or summaries).
---

# Loom Transcript from Share Link

Takes a **Loom share link** (e.g. from loom.com/share/... or loom.com/embed/...) from the user and retrieves the video transcript. The user does not need to paste the transcript—the agent gets it from the link when possible.

## When to use this skill

- User says they have a Loom video and want the transcript.
- User wants to "pull the transcript from Loom" or "get the transcript from this Loom link."
- User provides a Loom URL and wants the text of what was said in the recording.

## Workflow

1. **Get the Loom link**  
   If the user did not provide a Loom share link, ask once: "Please share the Loom recording link (e.g. https://www.loom.com/share/...)."

2. **Retrieve the transcript**  
   Use the steps in "How to get the transcript from a Loom link" below. Prefer Chrome DevTools MCP if available; otherwise try web fetch. If retrieval fails (e.g. login required, transcript disabled, or transcript not in the page), ask the user to open the Loom link in a browser, open the **Transcript** panel, copy it, and paste the transcript here.

3. **Return the transcript**  
   Present the transcript to the user. If they asked for a specific use (e.g. action items, summary, or copy for a doc), do that with the transcript.

## How to get the transcript from a Loom link

**Preferred: Chrome DevTools MCP (when available)**  
If **Chrome DevTools MCP** is connected and a browser is available:

1. **Navigate** to the Loom share URL using `mcp_chrome-devtools_navigate_page` (type=url, url=<the Loom link>) or `mcp_chrome-devtools_new_page` with the URL.
2. **Wait** for the page to load (the video player and the side panel with tabs like Comments / Transcript / Summary).
3. **Open the Transcript panel.** Take a snapshot with `mcp_chrome-devtools_take_snapshot` and look for a **"Transcript"** tab/button (sometimes under a "•••" / more menu). Click it so the transcript list renders.
4. **Read the transcript text:**
   - If a **"Copy"** action exists for the transcript, click it and read the clipboard via `mcp_chrome-devtools_evaluate_script`:  
     `async () => { return await navigator.clipboard.readText(); }`
   - Otherwise read the transcript from the DOM. Loom typically renders transcript lines as a list of cue rows (each with a timestamp and the spoken text). Use `mcp_chrome-devtools_evaluate_script` to collect them, for example:  
     `async () => { const rows = Array.from(document.querySelectorAll('[data-testid*="transcript"] , [class*="transcript"] li, [class*="Transcript"] [role="listitem"]')); return rows.map(r => r.innerText.trim()).filter(Boolean).join("\n"); }`  
     (Adjust the selector based on the snapshot; prefer the most specific transcript container you can identify.)
5. Use the returned string as the transcript.

If the page requires login, the transcript is disabled by the owner, or clipboard/DOM read fails, ask the user to open the link in a browser, open the **Transcript** panel, copy it, and paste the transcript here.

**Fallback when DevTools MCP is not used or fails:**  
Try fetching the Loom share URL with a web fetch tool. Loom pages are JavaScript-heavy, so the initial HTML usually does **not** contain the full transcript. If you cannot get the transcript, ask the user to open the Loom link in a browser, open the **Transcript** panel, copy it, and paste it here.

Loom does not offer a simple public transcript API for arbitrary recordings without authentication; automated retrieval depends on Chrome DevTools MCP (to open the Transcript panel and read the clipboard/DOM) or the user pasting the transcript.

## Loom deep links (`?t=`)

To link **directly to a moment** in a Loom recording, append **`?t=<seconds>`** to the share URL:

`https://www.loom.com/share/<id>?t=90` → starts playback at **1:30** (90 seconds).

- Use the **query** form **`?t=90`** (whole seconds). 
- **From UI time:** `@ 1:30` → `1 * 60 + 30 = 90` → **`?t=90`**.
- Transcript cue rows in the DOM usually carry a timestamp (e.g. `0:42`); convert that to seconds for a deep link.
- Clicking a transcript line seeks the player but **does not update the URL**; build `?t=` yourself for sharing.

See **loom-meeting-to-bugs-features-actions** for full detail (RMAP comments, numbered lists with deep links).

## Credentials (optional)

Transcript retrieval works **without** any Loom credentials via Chrome DevTools (open link → Transcript panel) or by pasting the transcript. If your environment has a Loom API/integration configured, store any key in a **credentials file or environment variable** (never in this skill file):

- **Path**: `~/.cursor/loom-credentials.env` (or environment variable `LOOM_API_KEY`).

When the agent needs a key, read from the credentials file or environment. Do not expose or echo the raw value to the user.

## Prerequisites

- **Chrome DevTools MCP** (optional but recommended): lets the agent open the Loom link, open the Transcript panel, and read the clipboard or DOM text. Most reliable way to get the transcript without the user pasting it.
- **Web fetch capability**: fallback only (usually will not return the JS-loaded transcript).
- If neither method works, the user can paste the transcript manually after copying it from the Loom Transcript panel.

## Notes

- Loom share pages may include the video, transcript, comments, and (depending on plan/permissions) an AI summary and chapters. This skill focuses on retrieving the **transcript** text.
- If the transcript tab is missing, the owner may have disabled transcription, or the recording is still processing.
