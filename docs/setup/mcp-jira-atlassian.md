# Set up the Jira (Atlassian) MCP server for Claude Code

This guide connects Claude Code to Jira through Atlassian's remote MCP server (Rovo MCP), the same way it is set up in this repo. Once connected, Claude can read and create Jira work items, such as the SAP backlog.

| What | Value used in this repo |
| --- | --- |
| Server name | `atlassian` |
| Transport | HTTP (remote server, nothing to install) |
| URL | `https://mcp.atlassian.com/v2/mcp` |
| Scope | **Project**: saved in `.mcp.json` at the repo root and committed, so anyone who clones the repo gets it |
| Sign-in | OAuth in the browser (no API token is stored in the repo) |
| Jira site | `prashantvbhise.atlassian.net`, project key `SAP` |

## Before you start

- Claude Code is installed, and `claude --version` works in PowerShell.
- You have an Atlassian Cloud site with Jira, and you can sign in to it in your browser.
- You are in the repo folder: `cd C:\Users\Prash\student-attendance-portal\student-attendance-portal`
- Work on a branch, not `main` (repo rule). For example: `git switch -c feature/SAP-<n>-atlassian-mcp`

> Atlassian's MCP server uses Rovo credits on your Atlassian plan. Free plans include a monthly allowance; heavy use can run out of it.

## Step 1 – Add the server with project scope

Run this in PowerShell from the repo root (not inside Claude Code):

```powershell
claude mcp add --transport http --scope project atlassian https://mcp.atlassian.com/v2/mcp
```

- `--transport http`: it's a remote server reached over HTTPS, so nothing runs on your machine.
- `--scope project`: the config goes into `.mcp.json` in the repo, not your personal settings.
- `atlassian`: the name Claude Code uses. Tools then appear as `mcp__atlassian__...`.

## Step 2 – Check the file it created

`.mcp.json` at the repo root should now contain:

```json
{
  "mcpServers": {
    "atlassian": {
      "type": "http",
      "url": "https://mcp.atlassian.com/v2/mcp"
    }
  }
}
```

It has no secrets in it, so it's safe to commit. Check the registration:

```powershell
claude mcp get atlassian
```

Expected: `Scope: Project config (shared via .mcp.json)`, `Type: http`, and the URL above. Status will show as needing authentication until Step 4.

## Step 3 – Start Claude Code and approve the project server

```powershell
claude
```

Because the server comes from a project file, Claude Code asks the first time whether to trust the MCP servers in `.mcp.json`. Choose to use (approve) `atlassian`. If you dismissed the prompt, you can reset project approvals with `claude mcp reset-project-choices` and start `claude` again.

## Step 4 – Sign in with OAuth

1. Inside Claude Code, type `/mcp` and press Enter.
2. Select **atlassian** (it shows "needs authentication"), then choose **Authenticate**.
3. Your browser opens an Atlassian consent page. Sign in, pick your site (`prashantvbhise.atlassian.net`) and click **Accept** to grant access to Jira and Confluence.
4. Return to the terminal. You should see **"Signed in and connected to atlassian."**

The OAuth token is stored by Claude Code on your machine, not in the repo. If it expires, repeat this step.

## Step 5 – Check that it works

Paste this into Claude Code:

```text
Using the Atlassian MCP tools, list my Jira sites and the projects in each.
Then show the work types available in project SAP.
```

Claude should return your site (with its `cloudId`) and the projects with their work types. If you see that, the connection is working.

You can also check from PowerShell at any time:

```powershell
claude mcp list
```

Expected line: `atlassian: https://mcp.atlassian.com/v2/mcp (HTTP) - ✔ Connected`

## Step 6 – Commit the config

```powershell
git add .mcp.json
git commit -m "SAP-<n>: Add project-scoped Atlassian MCP server config"
git push -u origin feature/SAP-<n>-atlassian-mcp
```

Then open a pull request. Only `.mcp.json` is committed; your sign-in stays on your machine. Teammates who clone the repo do Steps 3–5 themselves.

## Troubleshooting

| Symptom | What to do |
| --- | --- |
| `/mcp` shows atlassian as **failed** or the URL is refused | Copy the current URL from Atlassian's [Rovo MCP getting-started guide](https://developer.atlassian.com/cloud/rovo-mcp/guides/getting-started/). Older guides show `/v1/mcp/authv2`. Then `claude mcp remove atlassian -s project` and run Step 1 again with the new URL. |
| Server isn't listed in `/mcp` at all | You're probably not in the repo folder, or you declined the project-server prompt. Run `claude` from the repo root, or `claude mcp reset-project-choices`. |
| Browser consent page doesn't show your site | Sign in to Atlassian in the browser with the right account first, then retry Authenticate. |
| Tools fail with an authorization error after working before | The OAuth token expired. `/mcp` → atlassian → re-authenticate. |
| Claude says it can't find a tool | Atlassian exposes some tools directly and others through `discover`, then `executeRead` / `executeWrite`. Ask Claude to use `discover` for the operation. |

## What we learned while using it on SAP

- **Hierarchy levels can't be changed through MCP.** Claude can read each work type's `hierarchyLevel` (via create metadata or a full-view search), but not edit the hierarchy. A level above Epic (such as Portfolio Epic) needs Jira **Premium or Enterprise**. On Free/Standard, we used an Epic labelled `portfolio-epic` with "Relates" links to the other Epics.
- **Team-managed projects don't include Priority by default.** Add it under Space settings → Work types for each work type (we added it to Story and Epic), otherwise priorities can't be set.
- **Descriptions are written in Markdown.** The MCP converts Markdown (including tables) to Jira's format, so don't use Jira wiki markup such as `h3.`.
- **Always do a dry run first.** The backlog prompt in `docs/prompts/create-jira-backlog.md` makes Claude show a table of every item and wait for "go" before writing to Jira.

## Removing it

```powershell
claude mcp remove atlassian -s project
```

This edits `.mcp.json`; commit that change on a branch if you want it removed for everyone. To revoke access fully, also remove the app in your Atlassian account under **Account settings → Connected apps**.
