# Student Attendance Portal – Claude Code Learning Plan, Acceptance Criteria and Prompts

Dec 17, 2026 · @Prashant Bhise

## Review of the idea

The idea is strong: a small app (Student Attendance Portal) used as a vehicle to learn every Claude Code building block across a real SDLC flow — Jira story → AC review → code → code review → test scripts → test review → PR merge. Seven changes will make it work in practice.

| # | Gap found | Recommendation |
| --- | --- | --- |
| 1 | “Portfolio Epic” above Epic needs Jira Premium or Enterprise (Jira Plans). Free and Standard plans stop at Epic → Story → Sub-task. | Free plan: create the Portfolio Epic as an Epic-type item with label `portfolio-epic`, and link the 4 Epics to it with “relates to” links. Premium trial: add a custom “Portfolio Epic” level above Epic. |
| 2 | Story 2 (Class Teacher role) overlaps Stories 8 and 9; Story 3 (Parent role) overlaps Story 10. Duplicate ACs will confuse the coding agent. | Keep Epic 1 stories as **role and permission** stories (dashboard, menu, access rules). Keep the functional detail in Stories 8, 9 and 10. |
| 3 | Story 4 (Login page with role select) and Story 6 (Sign In) overlap. | Story 4 = page layout, role selector, navigation. Story 6 = credential check, lockout, session, redirect by role. |
| 4 | Story 5 (Sign up) conflicts with “Admin creates/approves users” unless the rule is stated. | Rule: Class Teachers and Parents self-register → status Pending → Admin approves or rejects. First Admin is seeded at install. |
| 5 | Epic 4 is “View Student Attendance” but Story 10 is “View Student Entry”. | Rename Story 10 to “View Student Attendance (Admin / Class Teacher)” and cover student details plus attendance history. |
| 6 | Missing building blocks: Class/Section master, Parent–Student link, audit trail, logout, non-functional rules. | Add as open questions now; add stories later (Story 11 Class master, Story 12 Parent–Student link) once the first slice works. |
| 7 | On GitHub an account cannot approve its own pull request, so a “review agent” on the same token cannot give a formal approval. | Use a second identity (a GitHub App or bot account) for the reviewer agents, or have them post a review comment + label (`ai-approved` / `ai-changes-requested`). A human always does the final merge. |

Recommended tech stack, chosen to match a Java-based automation learning path: Spring Boot 3 (Java 21) + Thymeleaf UI + H2 database (PostgreSQL later); tests in Selenium WebDriver + TestNG (UI) and REST Assured (API), built with Maven, CI on GitHub Actions. One language across app and tests keeps the review agents simple.

## Target architecture

One skill gates the story, four subagents do the build and review work in two parallel lanes, MCP connects every step to Jira and GitHub, and hooks enforce guardrails underneath.

*Diagram: Every story passes an AC review and two AI reviews before a human merges (AI-assisted delivery flow · 1 skill, 4 subagents, 3 human gates)*

A story only enters the lanes once the AC review scores it 85 or higher and a human agrees; each lane loops back to its author on rejection, and only a human merges to main.

## Step-by-step plan

Build in 9 phases, one Claude Code feature at a time, and finish each phase on one story (Story 6 Sign In is a good pilot) before scaling to all 10.

| Phase | What you build | Claude Code feature learned | Done when |
| --- | --- | --- | --- |
| 0. Setup | Install Claude Code, Git, Java 21, Maven, IntelliJ. Create GitHub repo `student-attendance-portal` and a free Jira Cloud site with project key `SAP`. Run `/init` to generate CLAUDE.md. | CLAUDE.md, settings.json, permissions | `claude` starts in the repo and CLAUDE.md lists build/test commands and coding rules |
| 1. Backlog | Final ACs (this doc) and the 4 Epics + 10 Stories in Jira. | Prompting, plan mode | All stories exist in Jira with ACs, linked to their Epic |
| 2. MCP | Connect the Atlassian MCP server (Jira) and GitHub MCP server (or `gh` CLI) with `claude mcp add`, shared in `.mcp.json`. | MCP | `/mcp` shows both connected; Claude can read SAP-6 and list repo branches |
| 3. Skill | `/jira-ac-review` — reads a story, checks it against the AC standard, posts a scored comment, sets label `ac-ready` or `ac-needs-work`. | Skills (SKILL.md, checklist file, `disable-model-invocation`) | Running it on SAP-6 gives a correct score and comment |
| 4. Developer subagent | `developer` agent: reads an `ac-ready` story, creates branch `feature/SAP-6-sign-in`, codes + unit tests, opens PR, links PR in Jira. | Subagents (`.claude/agents/`), tools, model choice | PR opens with green build and Jira link |
| 5. Code-review subagent | `code-reviewer` agent: reads the PR diff, checks against ACs + checklist, posts review; label `ai-approved` or `ai-changes-requested`; loops back to developer max 2 times. | Read-only subagent, approval/rejection flow | Review comment lands on PR with verdict |
| 6. Test-author subagent | `test-author` agent: turns each AC row into Selenium/TestNG and REST Assured tests, opens PR `test/SAP-6`. | Subagent + skill preloading (`skills:` field) | One test per AC row, traceable by AC ID |
| 7. Test-review subagent | `test-reviewer` agent: checks AC coverage, assertions, waits, data, naming; approve or request changes. | Review loop | Coverage table posted on the test PR |
| 8. Hooks | Guardrails and automation: block push to `main` and `rm -rf`; run `mvn -q compile` after each edit; run tests when a subagent stops; log every Jira/GitHub write. | Hooks (PreToolUse, PostToolUse, SubagentStop, SessionStart) | A blocked command is refused; a broken edit is reported back to Claude |
| 9. Orchestrate and package | `/deliver-story SAP-6` skill runs the whole chain; then run it from GitHub Actions in headless mode; bundle everything as a plugin. | Orchestrator skill, headless mode, GitHub Actions, plugins | One command takes a story from `ac-ready` to two reviewed PRs |

Keep a human gate at three points: before a story moves to `ac-ready`, before any PR merge, and before Jira status moves to Done.

## Phase 0 setup guide (Windows)

Phase 0 takes about 2–3 hours and ends with an empty Spring Boot app running locally, pushed to GitHub, a Jira project ready, and Claude Code opened in the repo with a CLAUDE.md. Run every command in **PowerShell** (Windows Terminal), not as Administrator, unless a step says otherwise.

### Step 1 – Accounts (15 min)

| Account | Why | What to pick |
| --- | --- | --- |
| Claude | Claude Code needs a paid plan or API credits | Claude Pro or Max (sign in with the same account you use on claude.ai) |
| GitHub | Code, branches, pull requests, CI | Free personal account; turn on two-factor sign-in |
| Atlassian | Jira backlog | Free Jira Cloud site, e.g. `yourname-learning.atlassian.net` |

### Step 2 – Install the tools (30 min)

```powershell
# Git for Windows (also gives Git Bash, which Claude Code uses as its shell)
winget install --id Git.Git -e

# Java 21 JDK (Eclipse Temurin)
winget install --id EclipseAdoptium.Temurin.21.JDK -e

# GitHub CLI (create repo, open PRs from terminal)
winget install --id GitHub.cli -e

# jq (reads JSON inside the hook scripts in Phase 8)
winget install --id jqlang.jq -e

# Claude Code (native installer, auto-updates)
irm https://claude.ai/install.ps1 | iex
```

Close and reopen the terminal, then check each tool:

```powershell
git --version        # 2.4x or newer
java -version        # openjdk 21
gh --version
jq --version
claude --version
claude doctor        # should report no problems
```

IntelliJ IDEA Community is enough as the IDE. Maven does not need a separate install: the project uses the Maven wrapper (`mvnw`), which downloads the right Maven version itself.

### Step 3 – Configure Git and GitHub (10 min)

```
git config --global user.name  "Your Name"
git config --global user.email "you@example.com"
git config --global init.defaultBranch main
gh auth login        # choose GitHub.com > HTTPS > Login with a web browser
```

### Step 4 – Create the repository (10 min)

```powershell
cd C:\dev                     # or your projects folder
gh repo create student-attendance-portal --private --clone --add-readme --gitignore Java
cd student-attendance-portal
mkdir app, tests, docs\backlog
```

You will protect `main` in Step 8, after the first push.

### Step 5 – Generate the Spring Boot skeleton (20 min)

Open [start.spring.io](https://start.spring.io) and choose:

| Field | Value |
| --- | --- |
| Project | Maven |
| Language | Java |
| Spring Boot | The default (latest stable) version |
| Group / Artifact | `com.school` / `attendance-portal` |
| Packaging / Java | Jar / 21 |
| Dependencies | Spring Web, Thymeleaf, Spring Data JPA, H2 Database, Validation, Spring Security, Spring Boot DevTools |

Click **Generate**, unzip, and copy the contents into the `app` folder (so `app\pom.xml` and `app\mvnw.cmd` exist). Then run it:

```powershell
cd app
.\mvnw.cmd spring-boot:run
```

Open http://localhost:8080. You should see Spring Security’s default login page; the console prints a generated password for user `user`. That proves the app builds and runs. Stop it with Ctrl+C.

### Step 6 – Set up Jira (20 min)

1. In your Jira site, create a project: **Software > Scrum** template, name `Student Attendance Portal`, key `SAP`.
2. Check work types include Epic, Story, Task and Subtask (Project settings > Work types).
3. On the board, add a column **In Review** between In Progress and Done, mapped to a new status In Review.
4. Leave the backlog empty: Phase 1 creates the Portfolio Epic, 4 Epics and 10 Stories.

### Step 7 – First Claude Code session and CLAUDE.md (30 min)

```powershell
cd C:\dev\student-attendance-portal
claude               # first run opens a browser to sign in
```

Inside Claude Code, type `/init`. Claude reads the repo and writes a CLAUDE.md. Then ask Claude to add these project rules to it (edit as you like):

```markdown
# Student Attendance Portal
## Structure
- app/   Spring Boot 3+ app, Java 21, Maven wrapper, Thymeleaf UI, H2 database
- tests/ UI tests (Selenium + TestNG) and API tests (REST Assured)
- docs/backlog/acceptance-criteria.md  source of truth for ACs
## Commands
- Build + unit tests: cd app && ./mvnw -q verify
- Run app: cd app && ./mvnw spring-boot:run   (http://localhost:8080)
## Rules
- Never commit to main; branch feature/SAP-<n>-<name> or test/SAP-<n>-<name>
- Every AC maps to at least one test named with its AC ID (e.g. S6_AC03)
- Error messages must match the AC text exactly
- Role checks on every controller endpoint; never trust role from the request
- No secrets in code; use application-local.properties (git-ignored)
```

Also export this doc (Download > Markdown) and save the AC section as `docs\backlog\acceptance-criteria.md`, so agents read ACs from the repo.

### Step 8 – Commit and push (5 min)

Push the skeleton to `main`, then lock `main` so every later change, including every agent’s, must arrive through a pull request.

```powershell
git add .
git commit -m "Phase 0: Spring Boot skeleton, CLAUDE.md, backlog doc"
git push
```

Then in GitHub open the repo > Settings > Branches > Add branch protection rule for `main`, and tick **Require a pull request before merging**.

### Phase 0 done when

- [ ] `claude doctor` shows no problems and `claude` opens in the repo
- [ ] `.\mvnw.cmd spring-boot:run` serves the login page on port 8080
- [ ] Repo on GitHub has `app/`, `CLAUDE.md`, `docs/backlog/acceptance-criteria.md`, and `main` is protected
- [ ] Jira project SAP exists with an In Review column

Sources: [Claude Code setup](https://code.claude.com/docs/en/setup), [Claude Code install on Windows](https://code.claude.com/docs/en/install).

## Jira hierarchy and story list

Project **Student Attendance Portal (SAP)** → Portfolio Epic **“Student attendance portal with a 360-degree view of each student”** → 4 Epics → 10 Stories. Story titles below include the scope fixes from the review.

| Story | Epic | Title | User story |
| --- | --- | --- | --- |
| S1 | E1 Portal Roles | Administrator – manage and approve users | As an Administrator, I want to create, approve, reject and deactivate Admin, Class Teacher and Parent accounts, so that only verified people can use the portal. |
| S2 | E1 Portal Roles | Class Teacher – role access and dashboard | As a Class Teacher, I want a dashboard limited to my assigned class, so that I can add students and submit attendance only for my class. |
| S3 | E1 Portal Roles | Parent – view ward’s attendance | As a Parent, I want to see attendance only for my linked ward(s), so that I can track my child’s presence at school. |
| S4 | E2 Login | Login page with role selection | As a portal user, I want a login page where I select my role, so that I reach the correct sign-in flow and dashboard. |
| S5 | E2 Login | Sign up | As a new Class Teacher or Parent, I want to register an account, so that an Administrator can approve my access. |
| S6 | E2 Login | Sign in | As a registered and approved user, I want to sign in with my email and password, so that I can securely use features for my role. |
| S7 | E2 Login | Forgot password | As a registered user, I want to reset a forgotten password through a secure email link, so that I can regain access without Admin help. |
| S8 | E3 Student Entry | Create student entry | As a Class Teacher, I want to add a student record to my class, so that the student appears in daily attendance. |
| S9 | E3 Student Entry | Daily attendance form | As a Class Teacher, I want to mark each student Present, Absent, Late or On Leave for a date and submit it, so that the school has an accurate daily record. |
| S10 | E4 View Attendance | View student attendance (Admin / Class Teacher) | As an Administrator or Class Teacher, I want to search a student and see their details and attendance history, so that I can monitor attendance and act on low attendance. |

## Acceptance criteria (Given / When / Then)

Each story has a numbered AC table; the AC ID (for example S6-AC03) is what test scripts and review agents trace back to. Values marked in the shared rules are proposals to confirm with the Product Owner.

**Shared rules used across stories (assumptions to confirm):** password minimum 8 characters with 1 uppercase, 1 lowercase, 1 digit and 1 special character; 5 failed sign-ins lock the account for 15 minutes; reset links expire after 30 minutes and work once; idle session timeout 15 minutes; email is unique across all users; account statuses are Pending, Active, Rejected, Deactivated, Locked.

### S1 – Administrator: manage and approve users

| AC ID | Scenario | Given | When | Then |
| --- | --- | --- | --- | --- |
| S1-AC01 | Create user | Admin is signed in on User Management | Admin enters name, email, mobile, role (Admin / Class Teacher / Parent) and saves | Account is created with status Active and a set-password email is sent to the user |
| S1-AC02 | Class Teacher needs a class | Admin selects role Class Teacher | Admin saves without choosing a class and section | Save is blocked with “Class and section are required for Class Teacher” |
| S1-AC03 | Parent needs a ward | Admin selects role Parent | Admin saves without linking at least one student | Save is blocked with “Link at least one student to this parent” |
| S1-AC04 | Duplicate email | A user with email a@school.com exists | Admin creates another user with a@school.com | Save is blocked with “Email already registered” |
| S1-AC05 | Pending list | Users have self-registered | Admin opens Pending Approvals | A list shows name, email, role, requested class or ward and request date, oldest first |
| S1-AC06 | Approve | A Pending request exists | Admin clicks Approve | Status becomes Active, the user gets an approval email, and the request leaves the Pending list |
| S1-AC07 | Reject with reason | A Pending request exists | Admin clicks Reject without a reason | Rejection is blocked until a reason (min 10 characters) is entered; on submit status becomes Rejected and the reason is emailed |
| S1-AC08 | Deactivate | An Active user exists | Admin deactivates the user | Status becomes Deactivated, current sessions end, and the user cannot sign in |
| S1-AC09 | Last Admin protected | Only one Active Admin exists | Admin tries to deactivate or demote that account | Action is blocked with “At least one active Administrator is required” |
| S1-AC10 | Audit trail | Any create, approve, reject or deactivate action happens | The action is saved | An audit entry stores who, what, which user and timestamp |
| S1-AC11 | Access control | A Class Teacher or Parent is signed in | They open the User Management URL directly | Access is denied (HTTP 403 page) and no user data is shown |

### S2 – Class Teacher: role access and dashboard

| AC ID | Scenario | Given | When | Then |
| --- | --- | --- | --- | --- |
| S2-AC01 | Dashboard | An Active Class Teacher assigned to Class 3-A signs in | The dashboard loads | It shows class name, total students, today’s attendance status (Not submitted / Submitted) and links to Add Student, Mark Attendance and View Attendance |
| S2-AC02 | Own class only | Class Teacher of 3-A is signed in | They open the student list or attendance of 3-B (via menu or URL) | Access is denied and no 3-B data is shown |
| S2-AC03 | Menu by role | Class Teacher is signed in | They view the menu | User Management and Pending Approvals are not shown |
| S2-AC04 | No class assigned | An Active Class Teacher has no class assigned | They sign in | Dashboard shows “No class assigned. Contact the Administrator” and student/attendance actions are disabled |
| S2-AC05 | Reminder | It is a school day and attendance is not submitted | The Class Teacher opens the dashboard after 10:00 | A banner shows “Today’s attendance is pending” |

### S3 – Parent: view ward’s attendance

| AC ID | Scenario | Given | When | Then |
| --- | --- | --- | --- | --- |
| S3-AC01 | Single ward | An Active Parent is linked to one student | They sign in | Ward’s name, class, roll number and current-month calendar with Present / Absent / Late / On Leave per day are shown |
| S3-AC02 | Multiple wards | Parent is linked to two students | They sign in | A ward selector lists both; the first is selected by default |
| S3-AC03 | Summary | Ward’s attendance is shown | The selected month has school days | Summary shows days present, absent, late, on leave and attendance % (present + late) / school days, to 1 decimal place |
| S3-AC04 | Month filter | Parent is on the attendance view | They choose a previous month of the current academic year | Calendar and summary refresh for that month; future months cannot be selected |
| S3-AC05 | Not yet marked | The teacher has not submitted today’s attendance | Parent views today | Today shows “Not marked yet” |
| S3-AC06 | Data privacy | Parent is signed in | They change a student ID in the URL to a student not linked to them | Access is denied and no data is shown |
| S3-AC07 | Read-only | Parent is on the attendance view | They look for edit options | No add, edit or delete action exists for the Parent role |

### S4 – Login page with role selection

| AC ID | Scenario | Given | When | Then |
| --- | --- | --- | --- | --- |
| S4-AC01 | Page layout | User opens the portal URL and is not signed in | The login page loads | It shows a role selector (Admin, Class Teacher, Parent), email, password, Sign In button, Forgot Password link and Sign Up link |
| S4-AC02 | Role required | No role is selected | User clicks Sign In | Message “Please select your role” appears and no sign-in request is sent |
| S4-AC03 | Sign Up visibility | Role Admin is selected | User views the page | Sign Up link is hidden (Admins are created by an Admin only) |
| S4-AC04 | Password masking | User types a password | The text is entered | Characters are masked; a show/hide icon toggles visibility |
| S4-AC05 | Keyboard access | User is on the login page | They use Tab and Enter only | All fields are reachable in a logical order and Enter submits the form |
| S4-AC06 | Already signed in | User has an active session | They open the login page | They are redirected to their role dashboard |

### S5 – Sign up

| AC ID | Scenario | Given | When | Then |
| --- | --- | --- | --- | --- |
| S5-AC01 | Teacher sign-up | User chose Class Teacher on Sign Up | They enter full name, email, mobile, requested class and section, password and confirm password, and submit | Account is created with status Pending and the message “Registration submitted. You can sign in after Administrator approval” appears |
| S5-AC02 | Parent sign-up | User chose Parent on Sign Up | They enter details plus ward’s admission number and submit | Account is created as Pending with the ward link request shown to the Admin |
| S5-AC03 | Mandatory fields | Any required field is empty | User submits | Each empty field shows “This field is required” and nothing is saved |
| S5-AC04 | Email format and uniqueness | User enters an invalid or already-registered email | They submit | “Enter a valid email” or “Email already registered” is shown |
| S5-AC05 | Mobile format | User enters a mobile number that is not 10 digits | They submit | “Enter a valid 10-digit mobile number” is shown |
| S5-AC06 | Password policy | Password does not meet the shared rule, or confirm does not match | They submit | The specific rule that failed is shown and nothing is saved |
| S5-AC07 | Pending cannot sign in | Account status is Pending | User tries to sign in | Message “Your account is awaiting approval” appears |
| S5-AC08 | Admin alerted | A new registration is submitted | Submission succeeds | The request appears in the Admin’s Pending Approvals list |

### S6 – Sign in

| AC ID | Scenario | Given | When | Then |
| --- | --- | --- | --- | --- |
| S6-AC01 | Successful sign-in | An Active user with role Class Teacher exists | They select Class Teacher, enter correct email and password, and click Sign In | They land on the Class Teacher dashboard |
| S6-AC02 | Wrong credentials | User enters a wrong password | They click Sign In | Generic message “Invalid email or password” appears (it does not reveal which one is wrong) |
| S6-AC03 | Role mismatch | User’s account role is Parent | They select Class Teacher and enter correct credentials | Sign-in fails with “Invalid email, password or role” |
| S6-AC04 | Account lockout | User has 4 failed attempts | The 5th attempt fails | Account is Locked for 15 minutes and “Account locked. Try again in 15 minutes or reset your password” appears |
| S6-AC05 | Blocked statuses | Account status is Rejected or Deactivated | User signs in with correct credentials | Sign-in is refused with a message matching the status |
| S6-AC06 | Session timeout | User is signed in | There is no activity for 15 minutes | Session ends and the next action returns to the login page |
| S6-AC07 | Sign out | User is signed in | They click Sign Out | Session ends; the browser Back button does not show protected pages |
| S6-AC08 | Protected URL | User is not signed in | They open a dashboard URL directly | They are redirected to login, and after sign-in return to that page if their role allows it |

### S7 – Forgot password

| AC ID | Scenario | Given | When | Then |
| --- | --- | --- | --- | --- |
| S7-AC01 | Request link | User is on Forgot Password | They enter a registered email and submit | A reset link is emailed and the page shows “If this email is registered, a reset link has been sent” |
| S7-AC02 | Unknown email | User enters an unregistered email | They submit | The same neutral message is shown and no email is sent |
| S7-AC03 | Reset password | User opens a valid link within 30 minutes | They enter and confirm a new password that meets the rule | Password is updated, all active sessions end, and a confirmation email is sent |
| S7-AC04 | Expired or used link | The link is older than 30 minutes or already used | User opens it | “This link has expired. Request a new one” appears |
| S7-AC05 | Same as old | User enters their current password as the new one | They submit | “New password must differ from the current password” appears |
| S7-AC06 | Unlock on reset | Account is Locked after failed attempts | User completes a password reset | Account returns to Active and the failed-attempt count resets to 0 |
| S7-AC07 | Rate limit | User requested 3 links in 15 minutes | They request a 4th | “Too many requests. Try again later” appears |

### S8 – Create student entry

| AC ID | Scenario | Given | When | Then |
| --- | --- | --- | --- | --- |
| S8-AC01 | Add student | Class Teacher of 3-A is on Add Student | They enter admission number, first name, last name, date of birth, gender, roll number, parent name, parent email and parent mobile, and save | Student is saved to 3-A with status Active and appears in the class list and attendance form |
| S8-AC02 | Class fixed | Class Teacher opens Add Student | The form loads | Class and section are pre-filled with their assigned class and cannot be changed |
| S8-AC03 | Mandatory fields | Any required field is empty | They save | Each empty field shows “This field is required” and nothing is saved |
| S8-AC04 | Unique admission number | Admission number 2026-015 exists in the school | They save another student with 2026-015 | Save is blocked with “Admission number already exists” |
| S8-AC05 | Unique roll number | Roll number 12 exists in 3-A | They save another 3-A student with roll 12 | Save is blocked with “Roll number already used in this class” |
| S8-AC06 | Date of birth | Date of birth is in the future or makes the student younger than 3 years | They save | “Enter a valid date of birth” is shown |
| S8-AC07 | Parent link | Parent email matches an Active Parent account | Student is saved | Student is linked to that Parent automatically and appears in the Parent’s ward list |
| S8-AC08 | Edit and deactivate | A student exists in their class | Class Teacher edits details or marks the student Inactive (with reason) | Changes are saved and audited; Inactive students no longer appear in new attendance forms but keep their history |

### S9 – Daily attendance form

| AC ID | Scenario | Given | When | Then |
| --- | --- | --- | --- | --- |
| S9-AC01 | Open form | Class Teacher of 3-A has Active students | They open Mark Attendance | Today’s date is pre-selected and all Active students are listed by roll number with status Present by default |
| S9-AC02 | Mark and submit | The form is open | They set statuses (Present, Absent, Late, On Leave) and click Submit | A confirmation shows the counts per status; on confirm, attendance is saved and the dashboard shows Submitted |
| S9-AC03 | Remarks | A student is marked Absent or On Leave | Teacher adds a remark (max 200 characters) | Remark is saved with that student’s record |
| S9-AC04 | Future date | Teacher selects tomorrow | The form reloads | Submission is not allowed: “Attendance cannot be marked for a future date” |
| S9-AC05 | Non-school day | Selected date is a Sunday or a holiday in the school calendar | Teacher opens the form | Form shows “Non-school day” and Submit is disabled |
| S9-AC06 | Same-day edit | Attendance for today is already submitted | Teacher opens it again before 23:59 the same day | They can change statuses and resubmit; the change is audited |
| S9-AC07 | Past-date lock | Attendance for an earlier date exists | Class Teacher opens that date | The record is read-only; only an Admin can correct it, with a reason |
| S9-AC08 | No duplicates | Two submissions for the same class and date arrive | The second is saved | The record is updated, not duplicated (one record per student per date) |
| S9-AC09 | Bulk action | The form is open | Teacher clicks “Mark all Present” | Every student’s status is set to Present; individual changes are still possible before submit |

### S10 – View student attendance (Admin / Class Teacher)

| AC ID | Scenario | Given | When | Then |
| --- | --- | --- | --- | --- |
| S10-AC01 | Search | Admin is on View Attendance | They search by student name, admission number or roll number | Matching students show with name, admission number, class and roll number |
| S10-AC02 | Teacher scope | Class Teacher of 3-A searches | Results load | Only 3-A students are returned |
| S10-AC03 | Student 360 view | A student is selected | The profile opens | It shows student details, linked parent(s), and attendance summary: school days, present, absent, late, on leave and % for the chosen date range |
| S10-AC04 | Date range | User sets From and To dates | They apply the filter | Day-wise records and summary refresh; To cannot be earlier than From |
| S10-AC05 | Low attendance flag | A student’s attendance % in the range is below 75% | The profile or class list loads | The % shows in red with a “Below 75%” tag |
| S10-AC06 | Class view | Class Teacher opens Class Attendance for a month | The page loads | A grid shows students as rows and dates as columns with status codes P / A / L / OL, and totals per student |
| S10-AC07 | Export | Any list or grid is shown | User clicks Export | A CSV downloads with the same columns and filters as on screen |
| S10-AC08 | No results | Search matches no student | Results load | “No students found” is shown |

**Open questions for the Product Owner:** Is attendance taken once per day or per period? Who maintains the holiday calendar? Can one parent account link children in different classes? Is 75% the correct low-attendance threshold? Do parents need SMS as well as email?

## Prompt 1 – Senior BA: generate user stories and acceptance criteria

Copy this into Claude (chat or Claude Code). It reproduces the stories and AC tables above for any feature list, so you can reuse it for Stories 11+.

```markdown
# Role
You are a Senior Business Analyst with 15 years in Agile delivery for education and
financial-services products. You write user stories that developers, testers and AI
coding agents can implement without asking follow-up questions.

# Product
Student Attendance Portal – a web app for a school with three roles:
- Administrator: creates, approves, rejects and deactivates users of 3 types
  (Admin, Class Teacher, Parent)
- Class Teacher: creates student entries for their assigned class, submits daily attendance
- Parent: views attendance of their linked ward(s) only
Tech: Spring Boot web app, server-rendered UI, email notifications.

# Jira hierarchy
Project: Student Attendance Portal (key SAP)
Portfolio Epic: Student attendance portal with a 360-degree view of each student
Epic 1 – Portal Roles: S1 Administrator, S2 Class Teacher, S3 Parent
Epic 2 – Login: S4 Login page with role selection, S5 Sign up, S6 Sign in, S7 Forgot password
Epic 3 – Student Entry: S8 Create student entry, S9 Daily attendance form
Epic 4 – View Attendance: S10 View student attendance (Admin / Class Teacher)

# Business rules (apply everywhere)
- Class Teachers and Parents self-register -> status Pending -> Admin approves/rejects.
  First Admin is seeded. Admin accounts are created only by an Admin.
- Statuses: Pending, Active, Rejected, Deactivated, Locked.
- Password: min 8 chars, 1 upper, 1 lower, 1 digit, 1 special.
- 5 failed sign-ins -> Locked 15 min. Reset link valid 30 min, single use.
- Idle timeout 15 min. Email unique across users.
- Attendance statuses: Present, Absent, Late, On Leave. One record per student per date.
  No future dates. Teacher may edit same day only; past corrections by Admin with reason.
- Users only see data for their role scope (teacher = own class, parent = own wards).

# Scope rules
- Epic 1 stories cover role access, dashboard and permissions only.
  Functional detail of student entry, attendance and viewing lives in S8, S9, S10.
- S4 covers the login page UI; S6 covers authentication logic.

# Task
For EACH story S1-S10 produce:
1. Title and user story: "As a <role>, I want <goal>, so that <benefit>."
2. Acceptance criteria as a Markdown table with columns:
   | AC ID | Scenario | Given | When | Then |
   AC ID format: S<story>-AC<two digits>, e.g. S6-AC03.
3. Cover in every story: happy path, mandatory-field validation, format/boundary
   validation, duplicates, role-based access (direct-URL attempts), error messages
   (exact text in quotes), and audit where data changes.
4. Business rules / assumptions specific to the story (bullets).
5. Out of scope (bullets).
6. Definition of Ready check: Independent, Negotiable, Valuable, Estimable, Small,
   Testable (one line each, Pass/Concern).

# Quality bar
- One behaviour per AC row; Then must be observable and testable.
- Use exact values (numbers, limits, messages), never "appropriate" or "etc."
- 6-12 ACs per story.
- No contradictions between stories; flag any as "Open question" at the end.

# Output
Markdown only, grouped by Epic, in story order. End with a list of Open questions
for the Product Owner.
```

## Prompt 2 – Create the stories in Jira through MCP

Connect Jira and GitHub to Claude Code once, then run the prompt below. Atlassian's Rovo MCP server signs in with OAuth through `/mcp` and uses Rovo credits on your Atlassian plan ([Atlassian setup guide](https://developer.atlassian.com/cloud/rovo-mcp/guides/getting-started/)). GitHub hosts its MCP server at `https://api.githubcopilot.com/mcp/` ([GitHub docs](https://docs.github.com/en/copilot/how-tos/provide-context/use-mcp-in-your-ide/set-up-the-github-mcp-server)).

```bash
# 1. Jira (Atlassian Rovo MCP) – shared with the repo via .mcp.json
claude mcp add --transport http --scope project atlassian https://mcp.atlassian.com/v2/mcp

# 2. GitHub MCP – personal scope, token kept out of the repo
claude mcp add-json github '{"type":"http","url":"https://api.githubcopilot.com/mcp/","headers":{"Authorization":"Bearer ${GITHUB_PAT}"}}' --scope user

# 3. Inside Claude Code: authenticate and check
/mcp
```

If the Atlassian URL is refused, copy the current one from Atlassian's getting-started page; older guides show `/v1/mcp/authv2`.

```markdown
# Task
Using the Atlassian MCP tools, create the Student Attendance Portal backlog in Jira.
Source of truth: the attached file docs/backlog/acceptance-criteria.md
(Stories S1-S10 with AC tables).

# Target
- Jira site: <your-site>.atlassian.net
- Project key: SAP (create a Scrum software project named "Student Attendance Portal"
  if it does not exist; ask me before creating it)

# Hierarchy
1. Portfolio Epic: "Student attendance portal with a 360-degree view of each student"
   - If the project has a work type above Epic, use it.
   - Otherwise create it as an Epic with label portfolio-epic.
2. Epics (link each to the Portfolio Epic: parent if supported, else "relates to" link):
   E1 Portal Roles | E2 Login | E3 Student Entry | E4 View Attendance
3. Stories S1-S10, each with parent = its Epic.

# Story fields
- Summary: "S<n> – <title>"
- Description (Jira formatting):
  h3. User story  -> the As a / I want / so that sentence
  h3. Acceptance criteria -> the AC table exactly as in the file (keep AC IDs)
  h3. Business rules / Out of scope / Open questions
- Labels: student-portal, epic-e<n>, ac-draft
- Priority: Highest for S4-S6, High for S1, S8, S9, Medium for the rest

# Rules
- Before creating anything, search the project for existing items with the same
  summary and skip duplicates.
- Do a dry run first: show me a table of every item you will create
  (type, summary, parent, labels). Wait for my "go".
- After creating, return a table: Story ID -> Jira key -> parent key -> URL.
- Do not change any existing issue.
```

## Starter files

These are starting points for Phases 3–8; ask Claude Code to create and refine them (“Create the jira-ac-review skill from this outline”). Skills live in `.claude/skills/<name>/SKILL.md`, subagents in `.claude/agents/<name>.md`, hooks in `.claude/settings.json`, shared MCP servers in `.mcp.json`.

```text
student-attendance-portal/
├─ CLAUDE.md                       # build/test commands, coding + branch rules
├─ .mcp.json                       # atlassian (shared)
├─ .claude/
│  ├─ settings.json                # permissions + hooks
│  ├─ hooks/  guard-bash.sh  compile-check.sh  audit-log.sh
│  ├─ skills/
│  │  ├─ jira-ac-review/SKILL.md  + ac-standard.md
│  │  └─ deliver-story/SKILL.md   # orchestrator (Phase 9)
│  └─ agents/
│     ├─ developer.md  code-reviewer.md
│     └─ test-author.md  test-reviewer.md
├─ app/                            # Spring Boot application
└─ tests/                          # Selenium + TestNG + REST Assured
```

### Skill: jira-ac-review

```markdown
---
name: jira-ac-review
description: Review a Jira story's acceptance criteria for Given/When/Then format,
  completeness and testability. Use when asked to review, score or validate a story or ACs.
disable-model-invocation: true
---
# Jira AC review
Input: a Jira key, e.g. /jira-ac-review SAP-6

1. Fetch the story with the Atlassian MCP tools (summary, description, labels, parent).
2. Check against ac-standard.md (in this folder). Score each item Pass / Fail:
   - User story uses "As a / I want / so that"
   - ACs in a table with AC ID, Scenario, Given, When, Then
   - One behaviour per row; Then is observable (no "should work", "appropriate", "etc.")
   - Covers happy path, mandatory fields, format/boundary, duplicates,
     role-based access, exact error messages
   - Parent Epic set; no contradiction with sibling stories
3. Score = passes / total x 100.
4. Post ONE Jira comment: score, failed checks, suggested rewritten ACs.
5. Label: score >= 85 -> ac-ready ; else -> ac-needs-work (remove ac-draft).
6. Never edit the description itself; a human applies the suggestions.
```

### Subagents

```markdown
---
name: developer
description: Implements a Jira story labelled ac-ready and opens a pull request.
  Use when asked to build or code a story.
tools: Read, Edit, Write, Bash, Grep, Glob, mcp__atlassian, mcp__github
model: sonnet
---
You are a senior Java/Spring Boot developer.
1. Read the Jira story; refuse if it lacks label ac-ready.
2. git checkout -b feature/<KEY>-<short-name> from main.
3. Implement every AC; write JUnit tests named after AC IDs (S6_AC03_...).
4. Run mvn -q verify until green.
5. Push, open a PR titled "<KEY>: <summary>" with an AC checklist in the body.
6. Comment the PR link on the Jira story and move it to In Review.
Never push to main. Never merge.
```

```markdown
---
name: code-reviewer
description: Reviews a pull request against its Jira ACs and the team checklist.
  Use after the developer agent opens a PR.
tools: Read, Grep, Glob, Bash, mcp__atlassian, mcp__github
model: opus
---
You are a strict code reviewer. You do not edit files.
1. Read the PR diff and the linked Jira ACs.
2. Check: every AC implemented and unit-tested; role checks on every endpoint;
   input validation; no secrets; no SQL string concatenation; naming; error messages
   match AC text exactly.
3. Post a review with file/line comments and a verdict table (AC ID | Status | Note).
4. Verdict: add label ai-approved, or ai-changes-requested with numbered fixes.
5. After 2 rejection rounds, stop and tag the human reviewer.
```

The `test-author` agent follows the developer pattern (branch `test/<KEY>`, one Selenium or REST Assured test per AC row, `@Test(description = "S6-AC03")`), and `test-reviewer` follows the code-reviewer pattern with a coverage table (AC ID | Test method | Assertion quality | Verdict).

### Hooks (.claude/settings.json)

```json
{
  "hooks": {
    "PreToolUse": [
      { "matcher": "Bash",
        "hooks": [{ "type": "command", "command": "${CLAUDE_PROJECT_DIR}/.claude/hooks/guard-bash.sh" }] }
    ],
    "PostToolUse": [
      { "matcher": "Edit|Write",
        "hooks": [{ "type": "command", "command": "${CLAUDE_PROJECT_DIR}/.claude/hooks/compile-check.sh" }] },
      { "matcher": "mcp__atlassian.*|mcp__github.*",
        "hooks": [{ "type": "command", "command": "${CLAUDE_PROJECT_DIR}/.claude/hooks/audit-log.sh" }] }
    ],
    "SubagentStop": [
      { "hooks": [{ "type": "command", "command": "mvn -q -f app/pom.xml test" }] }
    ]
  }
}
```

```bash
#!/usr/bin/env bash
# guard-bash.sh – exit code 2 blocks the command and tells Claude why
cmd=$(jq -r '.tool_input.command')
if echo "$cmd" | grep -Eq 'git push.*(main|master)|rm -rf|git push --force'; then
  echo "Blocked: pushes to main, force pushes and rm -rf are not allowed" >&2
  exit 2
fi
```

Sources: [Claude Code features overview](https://code.claude.com/docs/en/features-overview), [Hooks reference](https://code.claude.com/docs/en/hooks).

## Newer approaches worth adding

Add these after Phase 9 works end to end; each one upgrades a part of the pipeline you already built.

| Approach | What it is | Where it fits in this project |
| --- | --- | --- |
| Dynamic workflows | A script Claude writes that runs many subagents in the background and cross-checks their findings before returning one result | Review all 10 stories’ ACs at once, with a second agent set verifying each finding |
| Skills with `context: fork` and subagents with `skills:` | A skill runs in an isolated context; a subagent preloads skills at launch | `test-author` preloads `jira-ac-review`’s AC standard so tests use the same rules |
| Hook types beyond shell | Hooks can run an HTTP request, an MCP tool call, an LLM prompt or a subagent, not just a script | A `Stop` prompt hook that checks “every AC ID has a test” before Claude finishes |
| Code intelligence plugin | Connects Claude to a language server for symbol navigation and live type errors | Install the Java plugin so the developer agent sees compile errors without full builds |
| Bundled `/code-review` skill | A built-in review skill shipped with Claude Code | Compare its output with your custom `code-reviewer` agent and merge the best checks |
| Cross-session messaging | One of your sessions passes a finding to another | Run developer and test-author in parallel sessions; the developer warns the tester when an endpoint changes |
| Plugins and marketplace | Bundle skills, agents, hooks and MCP config into one installable unit | Package the whole “AI SDLC” setup and reuse it on your next portfolio project |
| Headless runs in CI | Run Claude Code non-interactively from GitHub Actions | On label `ac-ready`, CI starts the developer agent; on new PR, CI starts the reviewers |
| Browser MCP for exploratory testing | An MCP server that drives a real browser | An agent explores the running app per role and files Jira bugs with steps and screenshots |
| Spec-as-code | Keep `docs/backlog/acceptance-criteria.md` in the repo as the single source, synced to Jira | Agents read ACs from the repo (fast, versioned); a skill syncs changes to Jira |

Sources: [Extend Claude Code](https://code.claude.com/docs/en/features-overview), [Hooks reference](https://code.claude.com/docs/en/hooks), [Jira custom hierarchy](https://confluence.atlassian.com/jirakb/create-a-custom-work-type-hierarchy-in-jira-cloud-1387599403.html), [Atlassian Rovo MCP setup](https://developer.atlassian.com/cloud/rovo-mcp/guides/getting-started/), [GitHub MCP server setup](https://docs.github.com/en/copilot/how-tos/provide-context/use-mcp-in-your-ide/set-up-the-github-mcp-server).
