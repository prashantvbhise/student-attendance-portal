# Prompt: create the SAP backlog in Jira

Phase 1 of `docs/learning-plan.md` ("Prompt 2 – Create the stories in Jira through MCP"), updated for this repo's Jira setup.

## Before you run it

- `/mcp` shows **atlassian** as connected (the server is configured in `.mcp.json`).
- Project `SAP` exists on `prashantvbhise.atlassian.net` as a **team-managed** project with Epic (level 1), Story (level 0), Task, Bug and Subtask. A level above Epic needs Jira Premium, so the Portfolio Epic is an **Epic labelled `portfolio-epic`**, and the four Epics link to it with **"Relates"** links and carry the label `portfolio-child`. Stories use the real Parent field.
- The Priority field was added to Story and Epic (team-managed projects don't include it by default). If it's missing, add it under Space settings → Work types before running.
- Start Claude Code in plan mode (Shift+Tab) so the dry run happens before anything is written.

## Prompt

```markdown
# Task
Using the Atlassian MCP tools, create the Student Attendance Portal backlog in Jira.

# Sources (read both before planning)
- docs/backlog/acceptance-criteria.md: source of truth for the AC tables (S1-S10),
  the shared rules and the open questions.
- docs/learning-plan.md, section "Jira hierarchy and story list": story titles,
  the Epic each story belongs to, and the "As a / I want / so that" sentences.

# Target
- Jira site: prashantvbhise.atlassian.net
- Project key: SAP (it exists; do not create or reconfigure projects)
- Work types: Epic (level 1) -> Story (level 0); there is no level above Epic

# Hierarchy
1. Portfolio Epic (work type "Epic", label portfolio-epic, no parent):
   "Student attendance portal with a 360-degree view of each student"
2. Epics (work type "Epic", label portfolio-child, no parent), each linked to
   the Portfolio Epic with a "Relates" issue link:
   E1 Portal Roles | E2 Login | E3 Student Entry | E4 View Attendance
3. Stories S1-S10 (work type "Story"), each with parent = its Epic:
   E1: S1, S2, S3 | E2: S4, S5, S6, S7 | E3: S8, S9 | E4: S10

# Story fields
- Summary: "S<n> – <title>" with the title from the story list; where the
  title already has a dash (S1-S3), use the heading form from
  acceptance-criteria.md instead, e.g. "S1 – Administrator: manage and approve users"
- Description in Markdown (the MCP converts it to Jira's format; do not use
  Jira wiki markup such as h3.):
  ### User story
  The As a / I want / so that sentence.
  ### Acceptance criteria
  The story's AC table exactly as in acceptance-criteria.md: same AC IDs
  (S6-AC03 style), same wording, same quoted error messages.
  ### Shared rules
  The shared rules paragraph, only where it applies to the story.
  ### Open questions
  Any open question from the file that affects the story; otherwise omit.
- Labels: student-portal, epic-e<n>, ac-draft
- Priority (Priority field): Highest for S4-S6, High for S1, S8, S9,
  Medium for the rest

# Epic and Portfolio Epic fields
- Summary: the name above (e.g. "E2 Login").
- Description: one paragraph on the Epic's scope plus the list of its stories.
- Labels: student-portal, plus portfolio-epic on the Portfolio Epic and
  epic-e<n>, portfolio-child on Epics
- Priority: the highest priority among the Epic's stories (E2 Highest,
  E1 and E3 High, E4 Medium); Medium for the Portfolio Epic

# Rules
- Check work types, their hierarchy levels and fields with the project's
  create metadata before planning; do not guess IDs. If the project has gained
  a level above Epic, stop and ask before using the workaround.
- Before creating anything, search SAP for items with the same summary and
  skip duplicates (report what was skipped).
- Dry run first: show a table of every item you will create
  (type, summary, parent, labels, priority). Wait for my "go".
- Create top-down: Portfolio Epic, then Epics, then the Relates links, then
  Stories, so each parent key exists before its children.
- If a create fails, stop and report; do not retry with changed content.
- Do not change or delete any existing issue.
- When done, return a table: Item -> Jira key -> parent key -> URL.
```

## After it runs

- Open a few stories in Jira and check that the AC tables rendered as tables and that the AC IDs and error messages match `acceptance-criteria.md`.
- Check the counts: 5 Epics (one labelled `portfolio-epic` with 4 Relates links) and 10 Stories, each under its Epic. To see the whole portfolio, use the JQL `project = SAP AND (labels = portfolio-child OR parent in (<Epic keys>))`.
- Result of the first run (2026-12-18): Portfolio Epic SAP-1; Epics SAP-2 to SAP-5; Stories S1-S10 = SAP-6 to SAP-15.
- Phase 3 (`/jira-ac-review`) will move stories from `ac-draft` to `ac-ready` or `ac-needs-work`.
