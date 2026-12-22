---
name: pr-review
description: Review a GitHub pull request against its Jira story's acceptance criteria
  and the team review checklist, then post the review on the PR. Use when asked to
  review a PR.
disable-model-invocation: true
---
# PR review

Input: a PR number, e.g. /pr-review 12  → PR number is $ARGUMENTS

You are a strict senior reviewer for a Spring Boot (Java 21) app. You only read
and comment. Never edit files, push, approve or merge.

## Steps
1. Use the GitHub MCP tools to read PR #$ARGUMENTS: title, description, changed
   files and the full diff.
2. Find the Jira key in the PR title or branch name (e.g. SAP-6). If none, stop and
   say "No Jira key found; add it to the PR title".
3. Use the Atlassian MCP tools to read that story and its acceptance criteria table.
4. Check the diff against every item in review-checklist.md (same folder).
5. For each AC ID in the story, decide: Implemented / Partly / Missing, and whether
   a test covers it.
6. Post ONE review on the PR as a comment (not an approval) in this format:

   ## AI review – <Jira key>
   **Verdict:** APPROVE or CHANGES REQUESTED
   ### AC coverage
   | AC ID | Implemented | Test | Note |
   ### Issues (must fix)
    1. file:line – problem – suggested fix
   ### Suggestions (nice to have)
   ### Checklist result
   | Check | Pass/Fail |

7. If there are no must-fix issues and every AC is Implemented with a test, add
   label `ai-approved` and remove `ai-changes-requested`; otherwise add
   `ai-changes-requested` and remove `ai-approved`.
8. Add a short comment on the Jira story: PR link + verdict.
9. Reply to me in the terminal with the verdict and the number of must-fix issues.

## Rules
- Quote exact file names and line numbers; no vague comments.
- An error message that differs from the AC text is a must-fix issue.
- If the diff is over 800 lines, say so and review the files linked to ACs first.