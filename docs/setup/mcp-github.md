# Set up the GitHub MCP server for Claude Code

This guide connects Claude Code to GitHub through GitHub's hosted (remote) MCP server, the same way it is set up on this machine. Once connected, Claude can read repositories, branches, issues and pull requests, and create or comment on them.

| What | Value used here |
| --- | --- |
| Server name | `github` |
| Transport | HTTP (remote server, nothing to install) |
| URL | `https://api.githubcopilot.com/mcp/` |
| Scope | **User**: saved in your personal Claude Code config (`%USERPROFILE%\.claude.json`), available in all your projects, **not** in the repo |
| Sign-in | A GitHub **personal access token (PAT)** sent as `Authorization: Bearer ${GITHUB_PAT}` |
| Where the token lives | A Windows **user environment variable** `GITHUB_PAT`. The config holds only the reference `${GITHUB_PAT}`, never the token itself |

Why user scope instead of project scope like Jira: the GitHub server needs a token, and a token must never be committed. Keeping the server in your personal config, with the token in an environment variable, keeps secrets out of the repo (CLAUDE.md rule: "No secrets in code").

## Before you start

- Claude Code is installed, and `claude --version` works in PowerShell.
- You have a GitHub account with access to `prashantvbhise/student-attendance-portal`.
- Optional but useful: the GitHub CLI (`gh --version`), which Claude Code can also use for GitHub work.

## Step 1 – Create a personal access token on GitHub

1. Go to GitHub → your avatar → **Settings** → **Developer settings** → **Personal access tokens** → **Fine-grained tokens** → **Generate new token**.
2. Fill in:
   - **Token name:** `claude-code-mcp`
   - **Expiration:** pick a date (for example 90 days). Put a reminder in your calendar to renew it.
   - **Repository access:** *Only select repositories* → `student-attendance-portal` (add more later if needed).
3. Under **Repository permissions**, set:

   | Permission | Access | Why |
   | --- | --- | --- |
   | Contents | Read and write | read files, create branches and commits |
   | Pull requests | Read and write | open, read and comment on PRs |
   | Issues | Read and write | read and comment on issues |
   | Metadata | Read-only | required by GitHub (set automatically) |

   Add others (such as Actions: read-only) only when you need them.
4. Click **Generate token** and **copy it now**. GitHub shows it only once.

> Treat the token like a password. Don't paste it into a chat, a commit, or a file in the repo.

## Step 2 – Store the token as a user environment variable

In PowerShell, run this, pasting your token in place of `<your-token>`:

```powershell
[Environment]::SetEnvironmentVariable('GITHUB_PAT', '<your-token>', 'User')
```

Then **close and reopen** your terminal (and IntelliJ/VS Code if you run Claude there), so new processes can see the variable. Check that it's set without printing it:

```powershell
if ($env:GITHUB_PAT) { 'GITHUB_PAT is set' } else { 'GITHUB_PAT is NOT set' }
```

Tip: to keep the token out of your PowerShell history, you can instead set it through **Start → "Edit environment variables for your account" → New**, with name `GITHUB_PAT`.

## Step 3 – Add the server with user scope

Run in PowerShell (not inside Claude Code). Use **single quotes** around the JSON so PowerShell doesn't try to expand `${GITHUB_PAT}` itself; Claude Code expands it when it connects:

```powershell
claude mcp add-json github '{"type":"http","url":"https://api.githubcopilot.com/mcp/","headers":{"Authorization":"Bearer ${GITHUB_PAT}"}}' --scope user
```

- `add-json`: lets you pass the header in one go.
- `--scope user`: stores it in your personal config, available in every project, and keeps it out of `.mcp.json`.

If PowerShell mangles the quotes on your system, run the same command from **Git Bash** instead.

## Step 4 – Check the registration

```powershell
claude mcp get github
```

Expected:

```text
github:
  Scope: User config (available in all your projects)
  Status: ✔ Connected
  Type: http
  URL: https://api.githubcopilot.com/mcp/
  Headers:
    Authorization: Bearer ${GITHUB_PAT}
```

> Note: The Headers line shows the literal text `${GITHUB_PAT}`, not your token. That is correct: Claude Code fills in the value from the environment variable when it connects. Still, never paste the token itself anywhere.

If Status isn't Connected, see Troubleshooting.

## Step 5 – Check that it works

Start Claude Code in the repo (`claude`), run `/mcp` and confirm **github** shows as connected. Then paste:

```text
Using the GitHub MCP tools, tell me which GitHub user I'm signed in as,
then list the branches and open pull requests in prashantvbhise/student-attendance-portal.
```

Claude should name your account and list branches such as `main` and `feature/SAP-1-jira-backlog`, plus open PRs. If you see that, the connection is working.

## Nothing to commit

The GitHub server lives only in your personal config, so there's no repo change. Each teammate does Steps 1–4 with their own token.

## Renewing or rotating the token

1. Create a new token (Step 1), or regenerate the old one on GitHub.
2. Update the variable: `[Environment]::SetEnvironmentVariable('GITHUB_PAT', '<new-token>', 'User')`
3. Restart the terminal and Claude Code. No change to the MCP config is needed, because it only refers to `${GITHUB_PAT}`.

## Troubleshooting

| Symptom | What to do |
| --- | --- |
| Status **failed** / 401 Unauthorized | The token is missing, expired or wrong. Check `$env:GITHUB_PAT` is set **in a newly opened terminal**, and that the token hasn't expired on GitHub. |
| 403 or "Resource not accessible" on a specific action | The fine-grained token is missing a permission (for example Pull requests: write) or doesn't include that repository. Edit the token on GitHub. |
| Status **failed** right after setting the variable | Claude Code (or the terminal) was started before `GITHUB_PAT` existed, so the variable is empty. Close and reopen the terminal, then run `claude`. Seeing `Bearer ${GITHUB_PAT}` in `claude mcp get` is normal and not the cause. |
| PowerShell error on the `add-json` command | Quoting problem. Run it from Git Bash, or remove and re-add: `claude mcp remove github -s user`. |
| Server not visible in a project | Check it's user scope (`claude mcp get github`). A local- or project-scoped copy with the same name in that project takes precedence. |

## Removing it

```powershell
claude mcp remove github -s user
[Environment]::SetEnvironmentVariable('GITHUB_PAT', $null, 'User')
```

Then delete (revoke) the token on GitHub under **Settings → Developer settings → Personal access tokens**.
