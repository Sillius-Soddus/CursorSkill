---
name: jira-rmap-to-tickets
description: Turns RMAP ideas from Jira into END delivery tickets (Bug, Task, Hotfix, Story) using Atlassian Rovo MCP. Use for create ticket from RMAP, RMAP to Bug/Task/Hotfix, slash prompts (/bug, /task, /hotfix), team/sprint routing, bacpac system-specific bugs, duplicate checks, and quality-gated ticket creation. Follows Confluence guide Creating Tickets from RMAP in Cursor. For Story, use reference.md Section 5.
---

# Jira RMAP to Tickets

Takes RMAP (roadmap/idea) items from Jira and creates real Jira issues—Bug, Task, Hotfix, or **Story**—in the **END** project. All created tickets must use project key **END**. For **Story**, follow [reference.md](reference.md) **Section 5** ([END-46445](https://corebridge.atlassian.net/browse/END-46445) pattern): Request → bullets → Requested by → Areas Affected → Scope → optional UI/UX Info → Deliverables tables.

**PM guide (canonical):** [Creating Tickets from RMAP in Cursor](https://corebridge.atlassian.net/wiki/spaces/AI/pages/4793171971/Creating+Tickets+from+RMAP+in+Cursor) — also reachable via [short link](https://corebridge.atlassian.net/wiki/x/AwCyHQE).

## Example prompts (plain language and slash commands)

Cursor can create END **Bug**, **Task**, and **Hotfix** tickets. It uses the RMAP **Type** by default unless the user explicitly asks for a different type.

**Plain language:**
- `Create a ticket from RMAP-2501`
- `Make a bug ticket for RMAP-2501`
- `Convert RMAP-2497 to a Bug for Team 2 and put it on their sprint`

**Slash-style / compact prompts** (parse without re-asking when values are present):
- `/bug 2468 5 no` → Bug from RMAP-2468, Dev Team 5, **no** sprint
- `/task 2527 team 5 on the board` → Task, Team 5, **on** current sprint
- `/hotfix 2400 team 3 on the board`
- `/bug 2468 5 no bacpac` → Bug, Team 5, no sprint, **include BACPAC placeholder**

**Parsing rules:**
| Token | Meaning |
|-------|---------|
| First number after command | RMAP key suffix (e.g. `2468` → RMAP-2468) |
| `team N` or lone `N` after RMAP | Dev Team **N** (1–6) → set **customfield_10117** from stored IDs |
| `yes`, `on the board`, `on their sprint` | Add ticket to that team's **current** sprint (**customfield_10122**) + **spillover** label |
| `no`, `not on the board` | Do **not** set sprint; do **not** add spillover |
| `bacpac` | System-specific Bug/Hotfix — include BACPAC placeholder in description (see below) |

When team and sprint are parsed from the prompt, **skip** the team/sprint questions in the workflow.

## END Bug / Hotfix: always use reference.md (every path)

**Whenever you create or rewrite an END Bug or Hotfix that delivers RMAP work**—including if the user says *“make a bug ticket for RMAP-XXXX”*, *“put it on Team 1’s sprint”*, *“END ticket for 2783”*, or any similar phrasing**—you must** use the full [reference.md](reference.md) Bug/Hotfix description format (Issue line, support block, **Steps to Recreate**, **Current/Expected** behavior, **Notes** if any, **Acceptance Testing** table, validation checklist). **Do not** use a short “## Customer impact / ## Repro / ## References” style for delivery bugs.

- **END Summary** must **exactly match** the RMAP’s `fields.summary` (Jira title), never a dev-style title with brackets or extra prefixes.
- **Priority** and **Origin** on END must be copied from the RMAP when set (`customfield_11098`, `customfield_12006` → see reference.md §4).
- **PM** (`customfield_11611`) must be the current user: `{ "accountId": "<atlassianUserInfo account_id>" }`.
- If **Sprint** is set, add the **spillover** label (`labels: ["spillover"]` in `additional_fields`).
- Pass the full body only as the top-level **`description`** on create/edit; **never** put `description` inside `additional_fields`.

If an END ticket was created in the wrong format, use **editJiraIssue** to replace `fields.description` and `fields.summary` to match the rules above.

## Trigger phrases (know what the user wants)

When the user says any of the following, treat it as **"convert an RMAP into a Bug"** (or Hotfix, if they said Hotfix) and follow this skill's Bug/Hotfix workflow:

- **"RMAP to Bug"** / **"RMAP to Hotfix"**
- **"Make a Bug"** / **"Make a Hotfix"** / **"New Bug"** / **"New Hotfix"**
- **"Convert RMAP to Bug"** / **"Create a Bug from RMAP"** (and Hotfix equivalents)
- **"Bug from RMAP"** / **"Hotfix from RMAP"**
- **"Make a bug ticket for RMAP-…"** / **"END bug for [RMAP key]"** / **"…Team 1… sprint"** (when the work item is an RMAP delivery)

**What to do next:**
1. If the user did **not** provide an RMAP link or key (e.g. RMAP-1234), **ask once** for it: e.g. "Which RMAP should I use? Please share the link or key (e.g. RMAP-1234)."
2. **Fetch the RMAP** (`getJiraIssue` with a **minimal field list** per [MCP reliability](#mcp-reliability-avoid-hangs)—summary, description, issuetype, comment, Priority/Origin custom fields only; no huge expands). Read the issue body and **comments**. **Scan the RMAP for a Loom link** (description or any comment). **If a Loom link is found**, always retrieve the transcript and use it for Steps to Recreate; do not ask the Loom question. **If no Loom link is found**, then ask: "Do you want to use a Loom transcript for the Steps to Recreate section? If yes, paste the Loom link or paste the transcript here." If the user already pasted a transcript, use it. **Do not** batch this Jira call in the same turn as many `Read` calls; read [reference.md](reference.md) / stored JSON **after** you have the RMAP payload.
3. **Determine END issue type from the RMAP**: Read the RMAP's issue type (or equivalent). If the RMAP is a Task, create an END Task; if the RMAP is a Bug (or Hotfix), create an END Bug or Hotfix; if the work is user-story delivery or the user asked for a **Story**, create an END **Story** using reference.md Section 5. If the user explicitly said "Make a Bug" or "RMAP to Hotfix", that overrides and forces Bug or Hotfix.
4. **Team and sprint** — If not already parsed from the prompt, ask: "What team should this ticket go to?" then "Should this ticket go on their sprint?" Set Team (**customfield_10117**) from `corebridge-jira-dev-teams-and-sprints.json`. Set Sprint (**customfield_10122**) only when yes/on the board; add **spillover** label when sprint is set.
5. **Pre-creation review** — Before building the payload, review the RMAP **description**, **all comments**, useful **changelog** snippets (if fetched), and any **Loom** transcript (from RMAP link or user paste). Use this for Bug/Hotfix/Task content and duplicate search terms (summary, BID, order/estimate IDs, FD ticket).
6. **Duplicate check (required)** — Search for likely duplicates **before** `createJiraIssue`:
   - END tickets already linked to this RMAP (`issue in linkedIssues(RMAP-XXXX)` or Delivery-tab links).
   - END tickets with very similar **summary** or same BID/order/FD identifiers in open statuses.
   If a likely duplicate exists, **stop** and ask: use the existing ticket, create a new one anyway, or cancel. Do not create silently when a strong match exists.
7. **Quality gate** — If the RMAP lacks information needed for a useful ticket, **stop** and tell the user what is missing (do not create a thin ticket).
   - **Bug / Hotfix:** issue statement, steps to recreate (or enough to derive them), current behavior, expected behavior, customer/system context (BID, Customer System, FD when applicable), acceptance-testing deliverables.
   - **Task:** request, reason, expected outcome, scope.
8. Build the ticket per reference.md (Bug/Hotfix), reference.md Section 5 (**Story**), or standard payload (**Task**). Run reference.md validation for Bug/Hotfix. Include **BACPAC** when requested (see below). Create with Team/Sprint/PM, **link to RMAP** (Polaris work item link), then **post-creation report** (see below).

## When converting RMAP to Bug or Hotfix (required formatting)

**Whenever the user asks you to convert an RMAP into a Bug or a Hotfix** (including via trigger phrases above), you **must** use the formatting and process defined in [reference.md](reference.md) (Section 2, "Paste your custom GPT instructions"). There are no exceptions.

- **Read reference.md** before creating the ticket. Follow the **Description Structure (Exact Order)**, **Summary Rules**, **Support block**, **Steps to Recreate**, **Current/Expected Behavior**, **Notes**, **Acceptance Testing** table, and all **Formatting Rules (Critical)**. The **Acceptance Testing table must always include at least one deliverable row** (and typically several); derive them from the issue when not provided. This applies whether or not a Loom transcript is used—never leave the Deliverables column empty.
- Run the **formatting validation check** in reference.md before calling createJiraIssue. If any check fails, fix the description and re-validate.
- Follow the **Required Question Flow** in reference.md: get RMAP (ask if missing) → **fetch RMAP** → **scan for Loom link**; if Loom link exists, **always** retrieve transcript and use for Steps to Recreate (do not ask); if no Loom link, **then** ask about Loom transcript → **determine issue type from RMAP** (Task, Bug/Hotfix, or Story per Section 5) → **ask which team** → **ask if ticket should go on their sprint** → build ticket, create. Do not ask "is there any additional information from comments"—the agent reads comments from the RMAP and uses them automatically.
- Return only the issue key and direct link; do not display the full ticket in chat unless the user asks. **Always format the link so it is immediately clickable:** use the full browse URL `https://corebridge.atlassian.net/browse/KEY` and present it as a Markdown link, e.g. `[END-12345](https://corebridge.atlassian.net/browse/END-12345)`, so the client displays it as a clickable link.

**This skill's detailed formatting:** Bug and Hotfix use reference.md §2. **Story** uses reference.md **Section 5** (never the Bug/Hotfix template). For Task, use standard Jira practices and any project defaults in reference.md; no Bug/Hotfix-style description template is required.

## Prerequisites

- Jira Cloud access; complete OAuth when prompted.
- **Chrome DevTools MCP** (optional): If configured and the user has a browser available, use it to get Loom transcripts from share links by opening the Transcript tab and clicking Copy, then reading the clipboard—see "Loom transcripts for Steps to Recreate" below.
- **Only if a Jira operation fails** (e.g. getJiraIssue or createJiraIssue): mention that the connection or MCP setup may need to be checked. Do not mention Cursor, Rovo, or the link between them otherwise.

## MCP reliability: avoid hangs

Large Jira responses plus many other tool calls in **one assistant turn** often stall or time out the Atlassian MCP. Follow this pattern:

1. **Small, focused `getJiraIssue` calls** — Request only fields needed for this skill: e.g. `summary`, `description`, `issuetype`, `comment`, `customfield_11098` (Priority), `customfield_12006` (Origin). **Do not** use wide `expand` lists or defaults that pull massive payloads (changelog, renderedFields, worklogs, nested parent/subtask trees, etc.) unless you have a concrete need for a specific slice.
2. **Serialize heavy work** — **Do not** run a big Jira fetch in the **same turn** as many `Read` calls (e.g. [reference.md](reference.md) + `corebridge-jira-dev-teams-and-sprints.json` + other large files), large workspace searches, or multiple other MCP-heavy tools. **Order:** complete the minimal Jira read and decide what you still need → **next turn**, read reference.md / stored JSON / transcripts → **then** build payload and call create/edit/link. If you only need IDs from disk, you may `Read` the small JSON file **before** Jira when that avoids re-reading it after a huge response.

## Workflow

1. **Recognize intent**
   Trigger phrases like "RMAP to Bug", "Make a Bug", "New Bug" (or Hotfix) mean: run the Bug/Hotfix flow and force that issue type. Otherwise the user may provide only an RMAP key/link; then use the RMAP's own issue type (Task, Bug/Hotfix, or Story-shaped Evo work) for the END ticket. For Story delivery, use reference.md Section 5.

2. **Get RMAP**
   If the user did not provide an RMAP link or key, ask once: "Which RMAP should I use? Please share the link or key (e.g. RMAP-1234)."

3. **Fetch RMAP and scan for Loom**
   Fetch the RMAP with **`getJiraIssue` limited to needed fields** (see [MCP reliability](#mcp-reliability-avoid-hangs))—at minimum body + comments + issuetype + Priority/Origin fields; avoid large expands. **Scan the description and all comments for a Loom video link** (e.g. `https://www.loom.com/share/...`). **If a Loom link is found**: always retrieve the transcript (Chrome DevTools MCP or web fetch) and use it for Steps to Recreate; do not ask the Loom question. **If no Loom link is found**: then ask "Do you want to use a Loom transcript for the Steps to Recreate section? If yes, paste the Loom link or paste the transcript here." If the user already pasted a transcript, use it. If transcript retrieval from a link fails, ask them to paste the transcript. Prefer **not** combining this fetch with bulk `Read` of reference.md or the stored IDs file in the same turn.

4. **Determine END issue type from RMAP**
   Read the RMAP's issue type. If the RMAP is a **Task**, create an END **Task**. If the RMAP is a **Bug** or **Hotfix**, create an END **Bug** or **Hotfix** and use reference.md formatting. If the work is user-story delivery or the user asked for a **Story**, create an END **Story** and use reference.md Section 5. If the user explicitly said "Make a Bug" or "RMAP to Hotfix", that overrides the RMAP type.

5. **Team, sprint, review, duplicates, quality gate**
   Apply [parsing rules](#example-prompts-plain-language-and-slash-commands) when team/sprint/bacpac are in the prompt. Otherwise ask team then sprint. Complete **pre-creation review**, **duplicate check**, and **quality gate** (steps 5–7 in trigger flow) before drafting the payload.

6. **If Bug, Hotfix, or Story**
   Use the formatting and question flow in [reference.md](reference.md) (Section 2 for Bug/Hotfix; **Section 5** for Story). Use the issue body and comments to build the description—do not ask "any additional information from comments." For Task, use a standard payload (summary, description, issue type, project defaults).

7. **Draft issue payload**
   For Bug/Hotfix: build the description exactly per reference.md (using RMAP body + comments; Loom transcript if from RMAP link or user-pasted). **The END ticket Summary must ALWAYS be the RMAP issue's Summary**—use `fields.summary` from the RMAP getJiraIssue response (the RMAP's title), not any custom field or description text. **Always populate the Acceptance Testing Deliverables column** with at least one row (and typically several), derived from the issue/Current/Expected behavior if not in the RMAP—whether or not a Loom transcript was used. For **Story**: build per Section 5; populate **Deliverables** Expectations rows; leave **Results** empty. **Copy Priority and Origin from the RMAP to the END payload:** when the RMAP has Priority (customfield_11098) or Origin (customfield_12006) set, map to END using the stored IDs file (priority.rmapToEndMapping, origin.rmapValueToEndId) per reference.md Section 4; if the file is missing, look up from a similar END or RMAP issue. For Task: same rule for summary; add description, issue type, Priority/Origin from RMAP when present, and any project/component/labels your team uses.

8. **Create in Jira**
   Use the Jira create-issue (or equivalent) tool. **Always use project key END** for created issues.
   - **Description (critical)**: Pass the **full** ticket description **only** as the tool's top-level `description` parameter—one markdown string containing the entire body (Issue, Support block, Steps to Recreate, Current/Expected Behavior, Acceptance Testing, etc.). **Do NOT put `description` inside `additional_fields`.** If you put description in additional_fields (e.g. as an ADF object or any other value), it can overwrite the main description and the ticket will appear empty or only show the first line.
   - **additional_fields**: Use **only** for custom fields: Team (customfield_10117), PM (customfield_11611), Origin (customfield_11973), Priority, optionally Sprint (customfield_10122), and labels when applicable. Never include `description` in additional_fields.
   - Set Team (customfield_10117) from the user's answer; set Sprint (customfield_10122) only if the user said the ticket should go on their sprint. **When a sprint is set on the ticket** (customfield_10122), add the label **spillover** by including `labels: ["spillover"]` in additional_fields. Do not add the spillover label when no sprint is set. **Always set PM (customfield_11611) to the current user**—call `atlassianUserInfo` to get the current user's `account_id`, then set PM as an object: `{"accountId": "<account_id>"}` (user picker fields require an object, not a string). **Always set Priority and Origin to match the RMAP** when the RMAP has these fields set: read RMAP's customfield_11098 (Priority) and customfield_12006 (Origin); map to END using the stored IDs file (priority.rmapToEndMapping → END `priority` as `{"id": "<id>"}`; origin.rmapValueToEndId → END customfield_11973 as `[{"id": "<id>"}]`). If the stored file is missing, look up from a similar issue or leave unset and note to the user.

9. **Link END to RMAP in the Delivery section (required)**
   **Immediately after** creating the END ticket, create the issue link so the END ticket appears in the RMAP's **Delivery** tab. This step is **required**—do not skip it. Use **jiraWrite** with:
   - **action**: `createIssueLink`
   - **inwardIssue**: the RMAP key (e.g. RMAP-2467)
   - **outwardIssue**: the new END key (e.g. END-60417)
   - **type**: `Polaris work item link`
   - **cloudId**: same as for other Jira calls (e.g. https://corebridge.atlassian.net)
   This link makes the END ticket show in the RMAP's **Delivery** tab (with key, summary, and status). The END "implements" the RMAP and the RMAP "is implemented by" the END. If jiraWrite fails (e.g. link type not found), note it to the user and still return the END key and link. If the user says the ticket does not appear in Delivery, suggest checking that the Delivery tab's Space is set to **Endor (v3)** and doing a hard refresh (Ctrl+F5).

10. **Post-creation report (required)**
   After linking, return a short structured summary (not the full ticket body unless asked):

   - **END ticket:** clickable link `[END-XXXXX](https://corebridge.atlassian.net/browse/END-XXXXX)`
   - **Ticket quality:** Pass / Needs review — note any generated Steps or Deliverables, missing RMAP fields, or formatting fixes applied
   - **Duplicate confidence:** None found / Possible duplicate (list keys) / User chose create anyway
   - **Reproduction confidence:** High / Medium / Low — based on steps, Loom, BID/system context, and system-specific flag
   - **Sprint:** Team name + sprint name/id if set; otherwise "Not on sprint"
   - **BACPAC:** Included (link or placeholder) / Not requested / Requested but no link on RMAP (placeholder only)

   If optional skills are installed (`rmap-quality-checker`, `ticket-quality-checker`, `issue-reproduction-checker`), use them to inform the quality and reproduction ratings; otherwise apply the checks above inline.

## Issue type rules (customize in reference.md)

- **Bug**: Defect, incorrect behavior, regression. **Always apply reference.md description format and validation.** Use when the RMAP is a Bug or when the user explicitly requests a Bug.
- **Hotfix**: Production incident or urgent fix. **Always apply reference.md description format and validation.** Use when the RMAP is a Hotfix or when the user explicitly requests a Hotfix.
- **Task**: Non–user-story work (refactor, research, ops). No Bug/Hotfix template. Use when the RMAP is a Task.
- **Story**: User-facing delivery work that reads like a spec. **Always** use the **END Story description format** in [reference.md](reference.md) **Section 5** (pattern from [END-46445](https://corebridge.atlassian.net/browse/END-46445)): **Request:** → reason/solve bullets → **Requested by:** → **Areas Affected:** → `---` → **Scope:** → optional **UI/UX Info:** → `---` → **Deliverables** table(s) (`| **Expectations** | **Results** |`, Results column empty). **Summary** must still match the RMAP `fields.summary` when delivering an RMAP. Do **not** use the Bug/Hotfix template for Stories.

## Tools to use

- Use Jira tools for search, create issue, update, add comment, **and jiraWrite (createIssueLink)** to link the new END ticket to the RMAP. Tool names may vary; use whatever is available after setup. Prefer **narrow `getJiraIssue` / field requests** and **turn-separated** heavy reads—see [MCP reliability](#mcp-reliability-avoid-hangs).
- **Only if a Jira operation fails**: mention that the connection or setup may need to be checked. Do not mention Cursor, Rovo, or the link between them unless something fails.

## Loom transcripts for Steps to Recreate

- **Scan the RMAP first**: After fetching the RMAP (`getJiraIssue` with minimal fields per [MCP reliability](#mcp-reliability-avoid-hangs)), scan the description and all comments for a Loom video link (e.g. `https://www.loom.com/share/...`). **If a Loom link is found**, always retrieve the transcript using the methods below and use it for Steps to Recreate; do not ask the Loom question. Avoid stacking Loom/DevTools steps in the **same turn** as a maximal Jira response plus many file reads.
- **If no Loom link is found on the RMAP**: Then ask "Do you want to use a Loom transcript for the Steps to Recreate section? If yes, paste the Loom link or paste the transcript here."
- **If the user pastes a transcript:** Use it to build Steps to Recreate (make concise, remove overlap, end last step with **Issue**: observed behavior).
- **To retrieve transcript from a Loom share link** (user-provided or found on the RMAP):

  **Preferred: Chrome DevTools MCP (when available)**
  If the **Chrome DevTools MCP** is connected and a browser is available:

  1. **Navigate** to the Loom share URL (`mcp_chrome-devtools_navigate_page` or `new_page`).
  2. **Wait** for the page to load (video player and sidebar visible).
  3. **Take a snapshot** (`mcp_chrome-devtools_take_snapshot`) and find the **Transcript** tab in the sidebar (e.g. a tab with name "Transcript").
  4. **Click** the Transcript tab to open it.
  5. **Take another snapshot** and find the **Copy** button in the transcript panel (e.g. `button "Copy"`).
  6. **Click** the Copy button so Loom copies the full transcript to the clipboard.
  7. **Read the clipboard** by running in the page: `navigator.clipboard.readText()` via `mcp_chrome-devtools_evaluate_script` (e.g. `async () => { return await navigator.clipboard.readText(); }`). Use the returned string as the transcript for Steps to Recreate.

  If the page requires login, the Transcript tab is missing, or clipboard read fails, ask the user to paste the transcript.

  **Fallback when DevTools MCP is not used or fails:**
  Try fetching the Loom share URL with a web fetch tool. Most share pages load transcript via JavaScript and do not include transcript text in the initial HTML, so fetch often fails. If you cannot get the transcript, ask the user to paste the transcript or open the Loom in a browser, open the Transcript tab, click Copy, and paste it here.

- Loom does not offer an official transcript API.

## RMAP ↔ END link (Delivery tab — required)

After **every** END ticket creation from an RMAP, you **must** create the issue link so the END ticket appears in the RMAP's **Delivery** tab. The user expects to see the linked ticket there (with issue key, summary, and status). Do not skip this step.

- **Tool**: jiraWrite (Atlassian Rovo MCP)
- **action**: createIssueLink
- **inwardIssue**: RMAP key (e.g. RMAP-2467)
- **outwardIssue**: new END key (e.g. END-60417)
- **type**: Polaris work item link
- **cloudId**: same as other Jira calls (e.g. https://corebridge.atlassian.net)

Result: the END ticket shows in the RMAP's **Delivery** section/tab. The RMAP "is implemented by" the END and the END "implements" the RMAP. If the ticket does not appear in Delivery, the user should ensure the Delivery tab's **Space** is set to **Endor (v3)** and try a hard refresh (Ctrl+F5).

## BACPAC placeholder (system-specific Bug / Hotfix)

When the prompt includes **`bacpac`** or the RMAP is **system-specific** with a BACPAC need:

1. **If the RMAP** (description or comments) already has a bacpac URL, copy it into the support block as a clickable Markdown link under **System-specific** (nested bullet), e.g. `* **bacpac**: [url](url)`.
2. **If `bacpac` was requested but no URL exists**, add a placeholder line in the same area: `* **bacpac**: _Pending — generate sanitized bacpac for BID {n}_` (use BID from RMAP when known).
3. Set **System-specific** to **Yes** when bacpac is requested unless the RMAP clearly says No.

See [Confluence PM guide](https://corebridge.atlassian.net/wiki/spaces/AI/pages/4793171971/Creating+Tickets+from+RMAP+in+Cursor) for when PMs should request bacpac on slash prompts.

## Labels (spillover when sprint is set)

When a sprint is set on an END ticket (customfield_10122), add the label **spillover** by including `labels: ["spillover"]` in the create-issue additional_fields. Do not add the spillover label when no sprint is set.

## PM (always set to requestor)

When creating any END ticket from an RMAP, **always set the PM field (customfield_11611) to the current user**—the person who asked for the ticket (e.g. "convert RMAP to Bug"). Call **atlassianUserInfo** (Atlassian Rovo MCP) to get the current user's `account_id`, then include PM in the create-issue payload.

**PM is a user picker field.** Jira expects an **object**, not a raw string. Set it as:
`customfield_11611: { "accountId": "<account_id>" }`
Example: `{ "accountId": "557058:4c6efd9b-5bec-4532-87a5-d7c97decd412" }`. Do **not** set it as a plain string (e.g. `"557058:4c6efd9b-5bec-4532-87a5-d7c97decd412"`), or the field will not be applied. Do not skip this step.

## Stored IDs (faster updates)

A **reference data file** holds CoreBridge Jira field and option IDs so the agent can set Team, Sprint, PM, Origin, and Priority without re-looking them up each time:

- **Path**: `~/.cursor/corebridge-jira-dev-teams-and-sprints.json` (or `C:\Users\Paul\.cursor\corebridge-jira-dev-teams-and-sprints.json` on Windows).
- **Contents**: `cloudId`, `jiraFieldIds` (team, sprint, pm, origin, priority for END and RMAP), `devTeams` (1–6 with UUIDs), `sampleSprints` (sprint id and boardId), `priority` (END standard + RMAP custom options and `rmapToEndMapping`), `origin` (END and RMAP option ids and `rmapValueToEndId`).
- **When creating or updating END tickets from RMAP**: Read this file first. Use it to set Team (UUID from `devTeams`), Sprint (integer id from `sampleSprints` or from a similar issue), PM (current user: pass as object `{"accountId": "<account_id>"}` because customfield_11611 is a user picker—never pass accountId as a raw string), Origin (from RMAP idea's Origin value name → `origin.rmapValueToEndId` → send `[{"id": "<END id>"}]` on END), and Priority (from RMAP's custom Priority value name → `priority.rmapToEndMapping` → set END `priority` to that id). Sprint on END is set as the raw integer id (e.g. `3934`), not an array. Team on END is set as the UUID string.
- If the file is missing or a needed id (e.g. a new sprint) is not in it, look up from Jira (e.g. search END issues with that Team/Sprint) and optionally update the file for next time.

## Related skills (optional install)

The [Confluence skill package](https://corebridge.atlassian.net/wiki/spaces/AI/pages/4793171971/Creating+Tickets+from+RMAP+in+Cursor) (`rmap-ticket-creation-skills-clean.zip`) may also include:

| Skill | Purpose |
|-------|---------|
| `jira-rmap-to-tickets` | This skill — create END tickets from RMAP |
| `loom-transcript-to-action-items` | Loom transcript extraction (already useful for Steps to Recreate) |
| `rmap-quality-checker` | RMAP readiness before ticket creation |
| `ticket-quality-checker` | END ticket quality after creation |
| `issue-reproduction-checker` | Reproduction confidence from steps/context |

Install optional checkers from the zip when available; this skill works without them using inline gates above.

## Customization

- Team-specific project keys, custom fields, and templates: document in [reference.md](reference.md).
- Copy any extra instructions from your ChatGPT custom GPT (prompts, examples, field mappings) into reference.md so the agent can follow them.
- **Remember:** For every "convert this RMAP to a Bug" (or Hotfix) request, the agent must use the correct formatting defined in reference.md Section 2 and run the validation check before creating the ticket.
