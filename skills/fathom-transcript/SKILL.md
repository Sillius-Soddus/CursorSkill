---
name: fathom-transcript
description: Pulls the transcript from a Fathom video/recording share link the user provides. Use when the user has a Fathom link and wants to get the transcript text (e.g. for notes, action items, or summaries).
---

# Fathom Transcript from Share Link

Takes a **Fathom share link** (e.g. from app.fathom.video or fathom.video) from the user and retrieves the video/recording transcript. The user does not need to paste the transcript—the agent gets it from the link when possible.

## When to use this skill

- User says they have a Fathom video or recording link and want the transcript.
- User wants to "pull the transcript from Fathom" or "get the transcript from this Fathom link."
- User provides a Fathom URL and wants the text of what was said in the recording.

## Workflow

1. **Get the Fathom link**  
   If the user did not provide a Fathom share link, ask once: "Please share the Fathom recording link (e.g. from app.fathom.video or fathom.video)."

2. **Retrieve the transcript**  
   Use the steps in "How to get the transcript from a Fathom link" below. Prefer Chrome DevTools MCP if available; otherwise try web fetch. If retrieval fails (e.g. login required, or transcript not in the page), ask the user to open the Fathom link in a browser, click "Copy Transcript" above the transcript, and paste the transcript here.

3. **Return the transcript**  
   Present the transcript to the user. If they asked for a specific use (e.g. action items, summary, or copy for a doc), do that with the transcript.

## How to get the transcript from a Fathom link

**Preferred: Chrome DevTools MCP (when available)**  
If **Chrome DevTools MCP** is connected and a browser is available:

1. **Navigate** to the Fathom share URL using `mcp_chrome-devtools_navigate_page` (type=url, url=<the Fathom link>) or `mcp_chrome-devtools_new_page` with the URL.
2. **Wait** for the page to load (recording view with video and transcript area visible).
3. **Take a snapshot** with `mcp_chrome-devtools_take_snapshot`. Look for:
   - A **"Copy Transcript"** button (Fathom places it above the transcript). If found, click it to copy the transcript to the clipboard, then read the clipboard via `mcp_chrome-devtools_evaluate_script`:  
     `async () => { return await navigator.clipboard.readText(); }`
   - Or **transcript text** visible in the accessibility tree (e.g. in a div or section). If the full transcript is in the snapshot or can be read from the DOM, use that text.
4. If you used "Copy Transcript," run the clipboard read script and use the returned string as the transcript.

If the page requires login, the transcript area is missing, or clipboard read fails, ask the user to open the link in a browser, click "Copy Transcript," and paste the transcript here.

**Fallback when DevTools MCP is not used or fails:**  
Try fetching the Fathom share URL with a web fetch tool (e.g. `mcp_web_fetch` or similar). Many Fathom pages load content via JavaScript, so the initial HTML may not contain the full transcript. If you cannot get the transcript, ask the user to open the Fathom link in a browser, click "Copy Transcript" above the transcript, and paste the transcript here.

Fathom does not offer a public transcript API; automated retrieval depends on Chrome DevTools MCP (to click Copy Transcript and read the clipboard or to read transcript from the DOM) or the user pasting the transcript.

## Fathom takeaway deep links (`?t=`)

To link **directly to a moment** in a recording (e.g. a summary takeaway), append **`?t=<seconds>`** to the share URL:

`https://fathom.video/share/<token>?t=830` → seeks to **13:50** (830 seconds).

- **Query param `?t=`** works with the player; **`#t=`** hash does not reliably seek — use query form.
- **From the page:** Inspect takeaway links in **Summary** — many use **`data-timestamp="830.0"`**; use the number as **`?t=830`**.
- **From UI time:** `@ 13:50` → `13 * 60 + 50 = 830` → **`?t=830`**.
- Clicking a takeaway seeks the video but **does not update the URL**; build `?t=` yourself for sharing, or use **Copy Summary** links if they already include jump targets.

See **fathom-meeting-to-bugs-features-actions** for full detail (RMAP comments, numbered lists with deep links).

## Credentials (API key and webhook secret)

The user's Fathom API key and webhook secret are stored in a **credentials file** (not in this skill file, for security):

- **Path**: `~/.cursor/fathom-credentials.env`  
  (Or use environment variables `FATHOM_API_KEY` and `FATHOM_WEBHOOK_SECRET` if set.)

- **FATHOM_API_KEY**: Use when calling the Fathom API. Send it in the **X-Api-Key** header (or as Bearer token if the API allows).  
  - Example: `GET https://api.fathom.ai/external/v1/recordings/{recording_id}/transcript` with header `X-Api-Key: <value from env file>`.
  - If you have a **recording ID** (e.g. from a share URL or the API), you can fetch the transcript via the API instead of (or as fallback to) Chrome DevTools.

- **FATHOM_WEBHOOK_SECRET**: Used to **verify webhook payloads** from Fathom (e.g. when Fathom sends "new meeting content ready" or other events). Use this secret to validate the webhook signature; do not send it in outbound API requests.

When the agent needs the API key or webhook secret, read from the credentials file or from the environment. Do not expose or echo the raw values to the user.

## Prerequisites

- **Chrome DevTools MCP** (optional but recommended): If configured in Cursor, the agent can open the Fathom link, find and click "Copy Transcript" (or read the transcript from the page), and use the clipboard or DOM text. This is the most reliable way to get the transcript without the user pasting it.
- **Fathom API** (optional): If the user's API key is configured (see Credentials above), the agent can use the Fathom API (e.g. [Get transcript](https://developers.fathom.ai/api-reference/recordings/get-transcript)) when a recording ID is known, as an alternative or fallback to browser-based retrieval.
- **Web fetch capability**: For fallback when DevTools is not available (may not return transcript if it is loaded by JavaScript).
- If neither method works, the user can paste the transcript manually after clicking "Copy Transcript" in Fathom.

## Notes

- Fathom share links typically include the recording, transcript, and (depending on permissions) summary, highlights, and action items. This skill focuses on retrieving the **transcript** text.
- If the user also wants action items or a summary and the Fathom page shows them, you can describe how to copy those from the page or use the transcript to generate a list.
