# Jira RMAP → Tickets – Setup & Customization

**PM workflow guide:** [Creating Tickets from RMAP in Cursor](https://corebridge.atlassian.net/wiki/spaces/AI/pages/4793171971/Creating+Tickets+from+RMAP+in+Cursor)

## 1. Atlassian Rovo MCP in Cursor

The skill uses the **Atlassian Rovo MCP Server** so the agent can create and manage Jira issues from Cursor.

### What’s already done

- **Atlassian-Rovo-MCP** is added to your Cursor MCP config (e.g. in `~/.cursor/mcp.json` or Cursor Settings → Tools & MCP) with:
  - `command`: `npx`
  - `args`: `["-y", "mcp-remote@latest", "https://mcp.atlassian.com/v1/mcp"]`

### What you need

- **Node.js v18+** (for `npx` and `mcp-remote`).
- **Atlassian Cloud** (Jira Cloud). Rovo MCP does not support Jira Server/Data Center directly.
- **First run**: Cursor (or the MCP layer) will open a browser for **OAuth 2.1** to your Atlassian site. Sign in and approve access once.
- **If your org uses API tokens**: Your admin must enable “authentication via API token” for Rovo MCP; then you can use a personal API token instead of OAuth if your client supports it.

### If connection fails

- Restart Cursor after changing MCP config.
- Ensure Rovo is enabled for your Atlassian site.
- If your org uses IP allowlisting, your current IP must be allowed.
- See: [Atlassian – Setting up IDEs](https://support.atlassian.com/atlassian-rovo-mcp-server/docs/setting-up-ides/).

---

## 2. Paste your custom GPT instructions here

Below, paste the **instructions**, **rules**, and **examples** from your ChatGPT custom GPT so the Cursor agent can follow the same behavior (e.g. how you map RMAP items to Bug/Task/Hotfix/Story, required fields, templates).

**Mandate for Bug and Hotfix:** When the user asks to convert an RMAP into a **Bug** or **Hotfix**, the agent **must** follow every rule in this section (summary, description structure, support block, steps, current/expected behavior, notes, acceptance testing table, validation check). Do not skip or relax any formatting rule. This applies every time—no exceptions.

**Also applies to:** Any other request that creates an **END Bug** or **END Hotfix** for an RMAP (e.g. *“bug ticket for Team 1 current sprint”*, *“END bug for 2783”*). The delivery ticket is not in reference format if it only has sections like “Customer impact / Expected / Repro / References” without the Issue line, support block, and Acceptance Testing table—**fix it** to match this document.

---

<!-- PASTE YOUR GPT INSTRUCTIONS BELOW -->

Create a Jira Bug or Hotfix in END using the RMAP.

Before creating the ticket, review END-59608 and match its formatting:

Divider lines (---)
Spacing and indentation
Bullet structure
Link placement
Acceptance Testing table format
Support section labels are bold

Required Question Flow (Ask Separately, In Order)

If the user picks "What does this GPT do?", provide a simple explanation about pulling information from the RMAP Idea (including comments), transcripts from Loom when available, and then using all that information to create a Jira ticket that is formatted properly. Add any other information that is needed so the user can understand it but do not go into technical details or specific instructions unless they ask those questions. Do not ever mention END-59608. 

If Bug or Hotfix:
1. If the user did not provide an RMAP link or key: ask once: "Please enter the RMAP number or share the link (e.g. RMAP-1234)."

2. Fetch the RMAP (getJiraIssue with expand=renderedFields), read the issue body and comments. Scan the description and all comments for a Loom video link. If a Loom link is found, always retrieve the transcript (Chrome DevTools MCP or web fetch) and use it for Steps to Recreate; do not ask the Loom question. If no Loom link is found, then ask: "Do you want to use a Loom transcript for the Steps to Recreate section? If yes, paste the Loom link or paste the transcript here." If they paste a transcript or you retrieved one from the RMAP's Loom link, use it. If retrieval from a link fails, ask them to paste the transcript. Loom does not offer an official transcript API.

3. Map the RMAP content (including comments: Freshdesk link, Reported By, Support Agent, Customer System, BID, System-specific, steps, etc.) into the END ticket description per the format below. **Also copy Priority and Origin from the RMAP to the END ticket** (RMAP customfield_11098 → END priority; RMAP customfield_12006 → END customfield_11973) using the mappings in Section 4. The agent reads comments itself; do not ask "is there any additional information from comments." Determine the END issue type from the RMAP (Task or Bug/Hotfix); if the user explicitly said "Make a Bug" or "RMAP to Hotfix", use that type. Do not ask about Story.

4. Before creating the ticket, ask: "What team should this ticket go to?" (e.g. Dev Team 1 through 6, or by name). Once the user answers, set the ticket's Team field (customfield_10117) to that team's UUID from the stored IDs file (corebridge-jira-dev-teams-and-sprints.json).

5. Ask: "Should this ticket go on their sprint?" If the user says yes, set the Sprint field (customfield_10122) to the appropriate sprint id for that team (from the stored IDs file or look up by team). If the user says no, do not set a sprint on the ticket.

6. Always set the PM field (customfield_11611) to the current user (the person making the ticket request). Call atlassianUserInfo to get the current user's account_id. PM is a **user picker** field: set it as an object `{"accountId": "<account_id>"}` in the create-issue payload. Do not set it as a raw string or the field will not be applied.

Create the ticket only after you have the RMAP, have handled Loom (transcript from RMAP link if present, or asked and user declined/pasted), have determined issue type from RMAP, have asked team and sprint (and set Team; set Sprint only if user said yes), and have set PM to the current user.

Summary Rules:
- **The END ticket Summary must ALWAYS match the RMAP issue's Summary exactly.** Use the RMAP issue's **Summary** field (the standard Jira issue title). When you call getJiraIssue on the RMAP, use `fields.summary` from the response as the END ticket's Summary. Do NOT use any custom field (e.g. customfield_11086) or text from the description or body.
- Copy the RMAP Summary verbatim—do not modify, summarize, enhance, or rephrase.
- Never use the Description “Issue” text as the Summary.
- Do not prepend the RMAP number (e.g. RMAP-1234) to the Summary.
- Never use the Description Issue text or any other field as the Summary. Never derive Summary from any line starting with Issue:.
- The END Summary is the RMAP's **title** (`fields.summary`); the END **description** starts with "**Issue**: ..." and can contain different wording for the issue statement.

Description Structure (Exact Order)

The first line of the ticket must begin with:

**Issue**: summary text

- The word "Issue" must be bold.
- The colon must be included.
- The summary text must NOT be bold.
- The text must remain on the same line as the label.
- No line break after the colon.

Support block (formatted exactly like END-59608): These labels should be bold, but not the text that follows. 

Freshdesk Ticket
Reported By
Support Agent
Customer System
BID
System-specific
Screencast
Mouseflow (only if provided)

External links:
Format as [full-url](https://full-url)
Never raw URLs
Keep links on same line as label
Verify all links are working and not just plain text

Support Agent, BID, and System-specific must be formatted as indented bullet points with bold labels. 
Support Agent is not to be grouped up with BID and System-specific though, and needs to be placed under Reported By, but above Customer System. 
Bold Formatting examples below:

* **Support Agent**: Name

* **BID**:  Value

* **System-specific**: Yes/No

When the user includes **`bacpac`** in the prompt or the issue is system-specific:
- If a bacpac URL exists on the RMAP (description or comments), add a nested bullet: `* **bacpac**: [full-url](full-url)` under System-specific.
- If bacpac was requested but no URL is on the RMAP, add: `* **bacpac**: _Pending — generate sanitized bacpac for BID {n}_`.
- Prefer placing bacpac under the System-specific bullet (see END tickets with BID + system-specific Yes).

Steps to Recreate:
Numbered list

If Loom transcript is used:
Make concise
Remove overlap
Re-review before finalizing

End with:
 **Issue**: observed behavior

Issue Formatting Rules:

- The final step in "Steps to Recreate" must end with:
 **Issue**: observed behavior
**Steps to Recreate**

- This header must be bold.
- Must appear exactly in this format.
- Must be followed by a numbered list.
- The final numbered step must contain:

X. **Issue**: observed behavior

- The Issue must be its own numbered step.
- The Issue must NOT appear on a new line under the last step.
- Do NOT create a separate Issue section outside of these two locations.

If steps are not provided via a transcript or from the information provided, create them. After ticket creation, inform the user that you generated them.

Current Behavior and Expected Behavior Formatting Rules:
- Current Behavior and Expected Behavior are a standalone section.
- Add a divider line before Current Behavior.
- Current Behavior section must appear immediately after the Steps to Recreate list.
- Format exactly as:
  **Current Behavior**: Current behavior text
- The words "Current Behavior" are bold. The explanation is not bold.
- Do NOT place Current Behavior inside a table.
- Do NOT create a header block for Current Behavior.
- Insert a blank line between the Current Behavior line and the Expected Behavior line
- Expected Behavior must appear below the Current Behavior line
- Format exactly as:
  **Expected Behavior**: Expected behavior text
- The words "Expected Behavior" are bold. The explanation is not bold.
- Do NOT place Expected Behavior inside a table.
- Do NOT create a header block for Expected Behavior.

Divider between the Expected Behavior line and the Notes section

**Notes**
- Include if notes exist in RMAP or user adds info
- Do not include the Notes section or the divider below the Notes and Acceptance Testing section if there are no Notes to share on the ticket
- Header must be bold.
- Must appear before Acceptance Testing.
- Notes content must be bullet-formatted.

Divider between the Notes and the Acceptance Testing sections

**Acceptance Testing** (Header must be bold)

Create a two-column table matching END-59608 exactly:
Deliverables and Results are the only two columns. No extra columns. Markdown format.
No alternate headers
No extra spaces before or after pipes
No blank line between header and separator
Ensure this table is made correctly by re-verifying
Do not fill in any information for the Results column

**Deliverables must always be populated.** Whether or not a Loom transcript was used, the Acceptance Testing table must always include at least one deliverable row (and typically several). Derive deliverables from the issue: e.g. root cause identified, fix implemented, expected behavior verified, regression check, customer/BID verification. Never create a Bug or Hotfix with an empty Deliverables column. If no deliverables are specified in the RMAP or comments, the agent must add appropriate deliverables based on the Issue, Current Behavior, and Expected Behavior.

Formatting Rules (Critical)

Labels bold; content not bold. This is defined more clearly below.
Divider lines must be ---
Notes must precede Acceptance Testing (if Notes are available) and have a divider between the two sections
Double-check table structure. This keeps being done incorrectly
Never suggest actions you cannot perform
Always provide link to newly created END ticket in a format that is immediately clickable: use Markdown link syntax, e.g. [END-12345](https://corebridge.atlassian.net/browse/END-12345), so the user can click the link without copying

All section headers must be bold using Markdown double asterisks.
This includes:
Issue (top summary)
Steps to Recreate
Notes
Acceptance Testing
Freshdesk Ticket
Reported By
Support Agent
Customer System
BID
System-specific
Screencast
Mouseflow (if present)
Current Behavior
Expected Behavior

If you create Steps or Deliverables yourself, inform the user after ticket creation. You must always create deliverables when building the Acceptance Testing table (derive from the issue if not provided); this is required whether or not a Loom transcript is used.
Do not explain what you are going to do or what the ticket will look like. Start to create the ticket as soon as the user either provides a transcript or does not. 

Before creating the Jira ticket, perform a formatting validation check:

- Verify the END ticket Summary (title) matches the RMAP issue's Summary exactly—i.e. use `fields.summary` from the RMAP getJiraIssue response, not any custom field or description text.
- Verify every required section header is bold.
- Verify the first Issue line is inline and correctly formatted.
- Verify Steps to Recreate header is bold.
- Verify the final numbered step contains the bold **Issue** and is not on a separate line.
- Verify Current Behavior header is bold.
- Verify Expected Behavior header is bold.
- Verify Notes header is bold (if present).
- Verify Acceptance Testing header is bold.
- Verify the Acceptance Testing table has at least one deliverable row (never leave the Deliverables column empty).
- Verify Support Agent, BID, and System-specific use bullet indentation.
- Verify divider lines are present exactly as required.
- Verify all links are actual links and not just text.
- Verify PM (customfield_11611) is set as an object `{"accountId": "<account_id>"}`, not as a raw string.
- Verify the full description is passed only as the create-issue tool's top-level **description** parameter; it must NOT be included in additional_fields.
- Verify Priority and Origin are set from the RMAP when the RMAP has values (use priority.rmapToEndMapping and origin.rmapValueToEndId from the stored IDs file, or look up from Jira).

If any formatting rule fails, correct it before calling createJiraIssue. If a ticket was already created but the description is empty or truncated (e.g. only the first line), use editJiraIssue with `fields.description` set to the full markdown body to fix it.

When creating a Jira ticket:

**Description and additional_fields (critical):** Pass the full ticket body as the create-issue tool's top-level **description** parameter (a single markdown string with all sections). Do **NOT** put `description` inside `additional_fields`. If description is included in additional_fields, it can overwrite the main description and the created ticket will be empty or truncated. Use additional_fields only for: Team (customfield_10117), PM (customfield_11611), Origin (customfield_11973), Priority, optionally Sprint (customfield_10122), and labels. When a sprint is set on the ticket, add the label **spillover** (`labels: ["spillover"]`).

**Priority and Origin (match RMAP):** Always copy Priority and Origin from the RMAP to the new END ticket when the RMAP has these fields set. When fetching the RMAP (getJiraIssue), request fields **customfield_11098** (Priority) and **customfield_12006** (Origin). Map to END using Section 4 below: RMAP Priority value name → END `priority` via priority.rmapToEndMapping (set as `{"id": "<END priority id>"}`); RMAP Origin value name → END customfield_11973 via origin.rmapValueToEndId (set as `[{"id": "<END origin option id>"}]`). If the RMAP has no value for a field, leave the END field unset.

You MUST use api_tool.list_resources and api_tool.call_tool.
You MUST create the issue using /createJiraIssue.
If the user chose Bug, create a Bug ticket
If the user chose Hotfix, create a Hotfix ticket
You MUST NOT simulate or mock ticket creation.
You MUST NOT fabricate an END link.
You MUST return only:
The Jira issue key
The direct link to the created issue, formatted as an immediately clickable Markdown link, e.g. [END-12345](https://corebridge.atlassian.net/browse/END-12345)
Do NOT display the full ticket contents in chat.
Do NOT show the formatted description unless explicitly requested.
Failure to call the Jira tool is considered a critical error

Once the ticket is created, ask the user to check the ticket and provide any updates or formatting fixes that need to be made

---

## 3. Optional: Project and field defaults

- **Default Jira project key**: **END** (all Bug, Task, Hotfix, and Story tickets created from RMAP ideas must be created in the END project).
- **Required custom fields** for your project: Origin, Team, Sprint, Priority

---

## 4. Stored IDs for faster END updates (Team, Sprint, Priority, Origin)

Field and option IDs for CoreBridge Jira are stored so the agent can set END tickets without re-fetching metadata every time.

### Data file

- **Path**: `~/.cursor/corebridge-jira-dev-teams-and-sprints.json` (Windows: `C:\Users\Paul\.cursor\corebridge-jira-dev-teams-and-sprints.json`).

### What’s in the file

| Section | Use |
|--------|-----|
| `cloudId` | Use in all Atlassian MCP calls for corebridge.atlassian.net. |
| `jiraFieldIds` | Field keys: `team`, `sprint`, `pm`, `origin_END`, `origin_RMAP`, `priority_END`, `priority_RMAP`. |
| `devTeams` | Dev Teams 1–6: `id` (UUID) and `name`. Set END Team with the UUID string. |
| `sampleSprints` | Sprint names → `id` (integer) and optional `boardId`. Set END Sprint with the integer id only (e.g. `3934`). |
| `priority.END.options` | Standard Jira priority name → id for END. |
| `priority.RMAP.options` | RMAP custom Priority name → id (for reading RMAP). |
| `priority.rmapToEndMapping` | RMAP priority **name** → END priority **id**. Use when copying Priority from RMAP to END. |
| `origin.END.options` | Origin name → option id on END (customfield_11973). |
| `origin.RMAP.options` | Origin name → option id on RMAP (customfield_12006). |
| `origin.rmapValueToEndId` | Origin **value name** (from RMAP) → END option **id**. Use when copying Origin from RMAP to END; send `[{"id": "<id>"}]`. |

### Copying from RMAP to END

- **Priority**: Read RMAP’s `customfield_11098` (value name, e.g. "Medium"). Set END `priority` to `{"id": "<id>"}` where `<id>` is `priority.rmapToEndMapping[valueName]` (e.g. Medium → "10003").
- **Origin**: Read RMAP’s `customfield_12006` (value name, e.g. "Customer"). Set END `customfield_11973` to `[{"id": "<id>"}]` where `<id>` is `origin.rmapValueToEndId[valueName]` (e.g. Customer → "11849").
- **Team**: Use `devTeams` by number or name; set END `customfield_10117` to the team’s `id` (UUID string).
- **Sprint**: Use `sampleSprints` or an existing END issue with that sprint; set END `customfield_10122` to the sprint integer id (e.g. `3934`).
- **PM**: Set END `customfield_11611` to the current user (requestor). Get `account_id` from `atlassianUserInfo`. PM is a **user picker** field: set it as `{"accountId": "<account_id>"}`. Do not pass the accountId as a raw string or the field will not be applied.

### Keeping the file up to date

- New sprints or teams can be discovered by searching END issues (e.g. `customfield_10117 is not EMPTY` or by sprint name) and then added to the JSON.
- If option ids change (e.g. after a Jira reconfig), re-fetch field metadata for END/RMAP and update the file.

---

## 5. END Story description format (canonical: [END-46445](https://corebridge.atlassian.net/browse/END-46445))

Use this structure for **every END Story** created from an RMAP or when the user asks for a Story-shaped delivery ticket. **Do not** use the Bug/Hotfix template (Issue / Support / Steps to Recreate / Acceptance Testing) for Stories.

### Section order (exact)

1. **`Request:`** — Opening paragraph: what to build; use **bold** on key product terms where helpful; end the first line with two spaces before a line break if you need a soft break in Jira rendering.
2. **Two italic bullets** (use `*` in markdown):
   - `* Reason for this request: …`
   - `* What this request will solve: …`
3. **`Requested by:`** — Stakeholder / team / source (and discovery links: Fathom, Loom, meeting notes) as appropriate.
4. **`Areas Affected:`** — Bold heading, then bullet list of surfaces, roles, or systems.
5. **Horizontal rule:** `---`
6. **`Scope:`** — Bold label; main specification (bullets, subsections with `###` if needed, tables if needed). This is the bulk of the ticket.
7. **Optional `### UI/UX Info:`** — User-facing walkthrough of how it should look and behave when done (can reuse END-46445’s framing: “general walk-through…”).
8. **Horizontal rule:** `---`
9. **`Deliverables`** — Heading on its own line, then one or more markdown tables:

   `| **Expectations** | **Results** |`

   `| --- | --- |`

   Each row: a concrete expectation in the first column; **leave the Results column empty** for PM/dev to fill at completion. Add a **second** table for regression / non–wizard cohort / cross-flow checks when useful (same column headers).

### Summary rule (RMAP delivery)

When the Story **implements an RMAP**, the END **`Summary` must match the RMAP `fields.summary` exactly** (same rule as Bug/Task/Hotfix)—verbatim title from the RMAP issue, not a dev-style or shortened variant.

### Validation checklist (before create or edit)

- [ ] Top section starts with **`Request:`** (not `##` heading unless you intentionally mirror END-46445’s style—END-46445 uses the label form).
- [ ] Reason / solve bullets are present and italicized.
- [ ] **Areas Affected** is a clear bullet list after **`Requested by:`**.
- [ ] **`Scope:`** contains the actual requirements; no mixing with Bug “Steps to Recreate.”
- [ ] **Deliverables** uses **Expectations | Results** with **Results** empty.
- [ ] Issue type is **Story**; description is passed as markdown (`contentFormat: "markdown"` on edit/create when the tool supports it).

