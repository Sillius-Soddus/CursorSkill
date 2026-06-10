---
name: fathom-meeting-to-bugs-features-actions
description: From a Fathom link: numbered Bugs and Feature Requests, RMAP duplication chart, and Action items; Fathom takeaway deep links (?t=seconds); then create RMAPs for selected numbers on request. Use when the user pastes a Fathom recording and wants bugs, feature requests, duplication check, and/or "add numbers X, Y as RMAPs."
---

# Fathom Meeting → Numbered Bugs, Feature Requests, Duplication Check, and RMAP Creation

Takes a **Fathom share link**, retrieves the transcript, and produces **numbered** lists of **Bugs** and **Feature Requests/Enhancements**, a **RMAP duplication-check chart**, and **Action items**. The user can then say which numbers to add as RMAPs, and the agent creates those RMAPs with correct formatting (Title, Description, Summary Detail).

## When to use this skill

- User pastes or shares a Fathom recording and wants numbered bugs, feature requests, and action items (with duplication check).
- User wants "bugs, feature requests, and which are duplicates in RMAP" from a Fathom link.
- After seeing the lists, user says which numbers to add as RMAPs (e.g. "create RMAPs for bug 4 and feature 2" or "add numbers 3 and 6 as RMAPs with correct formatting").

## Workflow

### Phase 1: Get numbered lists and duplication check

1. **Get the Fathom link**  
   If the user did not provide a Fathom share link, ask once: "Please share the Fathom recording link (e.g. from app.fathom.video or fathom.video)."

2. **Retrieve the transcript**  
   Use the same steps as the **fathom-transcript** skill:
   - **Preferred:** Chrome DevTools MCP — navigate to the Fathom URL, wait for load, take a snapshot, find and click "Copy Transcript," then read the clipboard (or read transcript from the DOM if visible).
   - **Optional:** Fathom API if configured. **Fallback:** Ask the user to paste the transcript after clicking "Copy Transcript" in Fathom.

3. **Produce numbered lists**  
   From the transcript, build:
   - **Bugs (to be entered)** — numbered 1, 2, 3, … (defects, errors, incorrect behavior).
   - **Feature Requests / Enhancements (to be entered)** — numbered 1, 2, 3, … (new functionality, improvements).
   - **Action items** — list with owner where stated.

   Use meeting wording where clear; otherwise write a short, ticket-ready summary.

4. **RMAP duplication check**  
   Using **Atlassian Rovo MCP** (`user-atlassian-rovo-mcp`): get `cloudId` via `getAccessibleAtlassianResources`, then `searchJiraIssuesUsingJql` with `project = RMAP ORDER BY updated DESC`, `maxResults` 100, `fields` including `summary`, `description`, `status`, `customfield_11093`. Compare each meeting Bug and Feature Request to RMAP summaries/descriptions and build the duplication chart (see Output format).

5. **Return output**  
   Present in order: numbered Bugs, numbered Feature Requests, Action items, then **Bugs vs RMAP** and **Feature Requests vs RMAP** tables (possible duplicate / related / no RMAP found). End with a line like: "Tell me which numbers to add as RMAPs (e.g. 'create RMAP for bug 4 and feature 2'), and I'll create them with the correct formatting."

### Phase 2: Create RMAPs for selected numbers

When adding the comment to each new RMAP, use the **Names → Center Number and BID** chart (see section below) to include **Center** and **BID** when a meeting participant matches.

6. **When the user specifies which numbers to add as RMAPs**  
   e.g. "add 4 and 6 as RMAPs," "create RMAP for feature request 2," "add bug 3 and features 1 and 4."  
   In the same conversation, use the numbered lists already produced. For each selected item:
   - **Title (summary):** Clear, professional, no internal jargon (customer-friendly).
   - **Description:** One or two short, customer-facing sentences.
   - **Summary Detail:** `customfield_11086`, release-notes style, **≤ 225 characters**.
   - **RMAP type:** `customfield_11093` — Bug → `{"id": "10356"}`, Feature Request → `{"id": "10357"}`, Task → `{"id": "10358"}`, Enhancement → `{"id": "10359"}` as appropriate.

   Call **createJiraIssue** with `cloudId`, `projectKey: "RMAP"`, `issueTypeName: "Idea"`, `summary`, `description`, and `additional_fields`: `customfield_11086`, `customfield_11093`.

7. **Add a comment with relevant information**  
   After creating each RMAP, call **addCommentToJiraIssue** with `cloudId`, `issueIdOrKey` (the new RMAP key), and `commentBody` (Markdown) containing, **in this order**:
   - **Meeting context:** Meeting name or date (e.g. from the Fathom page title or summary).
   - **Center** and **BID:** Look up any meeting participant name in the chart (Names → Center Number and BID) and add **Center:** [Center Number] and **BID:** [BID] when a match exists (e.g. **Center:** BF056 **BID:** 247).
   - **Source:** Created from Fathom meeting.
   - **Fathom link:** A **clickable** Markdown link: `[Meeting name, date](Fathom URL)`. Prefer a **takeaway deep link** (see **Fathom takeaway deep links (?t=)** below) when the issue maps to a summary takeaway or a known second offset — that jumps the recipient to the right moment. Plain share URL is fine when no `t` value is known.
   - **Timestamp in recording:** The time in the recording where the issue was mentioned (MM:SS), when available from the Fathom transcript or snapshot (e.g. action items often show "@ 36:15"). If using `?t=`, MM:SS should match (e.g. 830 s → 13:50).
   - **Summary:** A short summary of the item as discussed in the meeting (what was raised and any immediate next step, e.g. who will investigate or create a ticket).
   - **Notes:** Detailed or additional notes from the meeting (e.g. who raised it, impact, possible causes, alternative fixes, follow-up).

   Example comment structure (based on RMAP-2519), with Center/BID from chart:
   ```markdown
   **Meeting context:** Big Frog Usability Group, Mar 12, 2026
   **Center:** BF056
   **BID:** 247
   **Source:** Created from Fathom meeting.
   **Fathom link:** [Big Frog Usability Group, Mar 12, 2026](https://fathom.video/share/...)
   **Timestamp in recording:** 36:15
   **Summary:** Production board card view shows "Personal Account" instead of contact/company name; list view shows the name correctly. Katy to investigate and create ticket.
   **Notes:** Raised by Camille. Card view shows "Personal Account" for personal orders while list view shows the contact/company name. Katy to check if regression from GlobalSearch update; may add contact to cards as alternative fix.
   ```

   Then confirm with the RMAP link(s), e.g. [RMAP-XXXX](https://corebridge.atlassian.net/browse/RMAP-XXXX).

## How to get the transcript from a Fathom link

- **Chrome DevTools MCP:** Navigate to the Fathom share URL, wait for load, take a snapshot, click "Copy Transcript" (or read transcript from DOM), then read clipboard via evaluate_script.
- **Fathom API (if configured):** Fetch transcript by recording ID.
- **Fallback:** Ask the user to paste the transcript.

## Fathom takeaway deep links (`?t=`)

Use a **deep link** so a URL jumps to the exact moment for a takeaway, bug discussion, or summary bullet — better than the bare share page for Jira comments and numbered lists.

### Format

Append **`?t=`** plus the offset in **seconds** (whole number is fine) to the recording’s share URL:

`https://fathom.video/share/<token>?t=<seconds>`

Example: `https://fathom.video/share/uugozVNHpP2hCRAg55tuyMu7Ly-SA1z4?t=830` seeks to **13:50** (830 ÷ 60 = 13 remainder 50). After load, the `<video>` element’s `currentTime` matches `t` (verified behavior).

- Use the **query** form **`?t=830`**. A **hash** like `#t=830` does **not** reliably seek the player — prefer the query parameter.

### Where `t` comes from

1. **Summary takeaway links (DOM)**  
   Open the recording → **Summary** → inspect the clickable takeaway line. Many anchors use **`data-timestamp="830.0"`** (seconds from the start). Use that numeric value as **`?t=`** (e.g. `830`).

2. **Convert UI time to seconds**  
   If the summary shows **`@ 13:50`**, compute `13 * 60 + 50 = 830` → **`?t=830`**.

3. **Copy Summary with links**  
   Fathom’s help describes copying the summary **with hyperlinks** — those links may already include the correct jump targets when pasted into email or docs. Prefer them when available.

### Agent / automation notes

- **`evaluate_script`:** You can read `data-timestamp` from summary takeaway `<a>` elements in the page DOM after navigating to the share URL (SUMMARY tab).
- Clicking a takeaway **seeks the video** but **does not change the address bar**. For a **shareable** URL, still build `…/share/<token>?t=<seconds>` yourself (unless the user pasted “Copy Summary” links that already include `t`).

### Docs caveat

Public help (e.g. sharing recordings) describes the share page generally and may not document **`?t=`**; the behavior above matches the live player.

### Numbered lists and RMAP comments

When producing bugs/features with timestamps, include **both** human-readable time **and** a **takeaway link** when `t` is known:

- `[Bug summary](https://fathom.video/share/<token>?t=830)` — **13:50**

For RMAP comments, prefer this Markdown deep link in **Fathom link** when the moment is tied to a takeaway or inspected `data-timestamp`.

## Output format

### Numbered lists

**Bugs (to be entered)**  
| # | Bug |  
|---|-----|  
| **1** | [Short description] |  
| **2** | [Short description] |  

**Feature Requests / Enhancements (to be entered)**  
| # | Feature request |  
|---|-----------------|  
| **1** | [Short description] |  
| **2** | [Short description] |  

**Action items**  
- [Action with owner if stated]  

### RMAP duplication check

**Bugs vs RMAP**  
| Meeting # | Meeting item | RMAP | RMAP summary | Match type |  
|-----------|--------------|------|--------------|------------|  
| 1 | [item] | [RMAP-XXXX](https://corebridge.atlassian.net/browse/RMAP-XXXX) or — | [summary] or (none) | Duplicate / Likely duplicate / Related / No RMAP found |  

**Feature Requests vs RMAP**  
(Same table structure.)

Then: *"Tell me which numbers to add as RMAPs (e.g. 'create RMAP for bug 4 and feature 2'), and I'll create them with the correct formatting."*

## RMAP creation (Phase 2) — field reference

| Jira field     | Create key           | Notes |
|----------------|----------------------|--------|
| Title          | `summary`            | Customer-friendly, no internal jargon |
| Description    | `description`        | Short, customer-facing sentences |
| Summary Detail | `customfield_11086`  | ≤ 225 characters, release-notes style |
| RMAP type      | `customfield_11093`  | `{"id": "10356"}` Bug, `{"id": "10357"}` Feature Request, `{"id": "10358"}` Task, `{"id": "10359"}` Enhancement |

Use **createJiraIssue** (server `user-atlassian-rovo-mcp`) with `cloudId`, `projectKey: "RMAP"`, `issueTypeName: "Idea"`, `summary`, `description`, and `additional_fields` for the custom fields. Then use **addCommentToJiraIssue** with `cloudId`, `issueIdOrKey` (new RMAP key), and `commentBody` (Markdown) containing meeting context, source, Fathom link, timestamp, summary, and detailed notes (in that order). Base URL for links: `https://corebridge.atlassian.net/browse/`.

## Names → Center Number and BID chart (use for RMAP comments)

**Use this chart** when adding the comment to each new RMAP. Look up by **Name** (person): match any name from the meeting title, participant list, or transcript to the Name column; use that row’s **Center Number** and **BID** in the comment. If multiple participants match (e.g. same center), one Center/BID pair is enough. If the user says "use center X" or "this is BID Y" for the meeting, use that instead.

| Center Number | Name | BID |
|---------------|------|-----|
| BF004 | Suresh Hariprashad | 236 |
| BF031 | Dan Field | 216 |
| BF031 | Carson Cerda | 216 |
| BF084 | Ryan Sims | 187 |
| BF093 | Linda Suter | 259 |
| BF093 | Craig Suter | 259 |
| BF069 | Mihir Shah | 281 |
| BF042 | Jeff Smith | 223 |
| BF018 | Ethan Goldstein | 207 |
| BF018 | Joe Mock | 207 |
| BF018 | Robby | 207 |
| BF096 | Camryn | 203 |
| BF096 | King Banerjee | 203 |
| BF116 | David Ackley | 323 |
| BF063 | Kelli | 225 |
| BF056 | Camille | 247 |
| BF056 | Gail | 247 |

- **Lookup:** Match **Name** (person) from the meeting to the table above. First name, full name, or nickname match (e.g. "Camille", "Gail", "Robby") is sufficient.
- **In the comment:** After **Meeting context**, add:
  - **Center:** [Center Number from chart, e.g. BF056]
  - **BID:** [BID from chart, e.g. 247]
  If no name from the meeting matches the chart, omit these two lines.

## END delivery tickets (Bug/Hotfix) for an RMAP

If the user asks to create an **Endor (END) Bug** or **Hotfix** for a roadmap key (e.g. *“bug ticket for RMAP-2783 on Team 1’s sprint”*), follow the **jira-rmap-to-tickets** skill and its [reference.md](../jira-rmap-to-tickets/reference.md): full Bug format (Issue line, support block, Steps to Recreate, Current/Expected, Acceptance Testing table), **END Summary = RMAP `fields.summary`**, PM, Priority/Origin from RMAP, **spillover** when sprint is set, and **Polaris** link to the RMAP. Do **not** use a shortened “Customer impact / References”-only body for delivery bugs.

## Prerequisites

- **Chrome DevTools MCP** (optional) for transcript from Fathom link.
- **Atlassian Rovo MCP** (`user-atlassian-rovo-mcp`) for RMAP search and create. If Jira calls fail, try `mcp_auth` for that server with `{}`, then retry.
- User can paste the transcript if automated retrieval fails.
