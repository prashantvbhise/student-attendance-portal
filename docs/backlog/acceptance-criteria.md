# Acceptance criteria

Exported 2026-12-17 from the doc "Student Attendance Portal – Claude Code Learning Plan, Acceptance Criteria and Prompts" (https://claude.ai/artifact/BLKw8svQX8uHC9qAXziX5L). This file is the source of truth for ACs in this repo.

Each story has a numbered AC table; the AC ID (for example S6-AC03) is what test scripts and review agents trace back to. Values marked in the shared rules are proposals to confirm with the Product Owner.

**Shared rules used across stories (assumptions to confirm):** password minimum 8 characters with 1 uppercase, 1 lowercase, 1 digit and 1 special character; 5 failed sign-ins lock the account for 15 minutes; reset links expire after 30 minutes and work once; idle session timeout 15 minutes; email is unique across all users; account statuses are Pending, Active, Rejected, Deactivated, Locked.

## S1 – Administrator: manage and approve users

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

## S2 – Class Teacher: role access and dashboard

| AC ID | Scenario | Given | When | Then |
| --- | --- | --- | --- | --- |
| S2-AC01 | Dashboard | An Active Class Teacher assigned to Class 3-A signs in | The dashboard loads | It shows class name, total students, today’s attendance status (Not submitted / Submitted) and links to Add Student, Mark Attendance and View Attendance |
| S2-AC02 | Own class only | Class Teacher of 3-A is signed in | They open the student list or attendance of 3-B (via menu or URL) | Access is denied and no 3-B data is shown |
| S2-AC03 | Menu by role | Class Teacher is signed in | They view the menu | User Management and Pending Approvals are not shown |
| S2-AC04 | No class assigned | An Active Class Teacher has no class assigned | They sign in | Dashboard shows “No class assigned. Contact the Administrator” and student/attendance actions are disabled |
| S2-AC05 | Reminder | It is a school day and attendance is not submitted | The Class Teacher opens the dashboard after 10:00 | A banner shows “Today’s attendance is pending” |

## S3 – Parent: view ward’s attendance

| AC ID | Scenario | Given | When | Then |
| --- | --- | --- | --- | --- |
| S3-AC01 | Single ward | An Active Parent is linked to one student | They sign in | Ward’s name, class, roll number and current-month calendar with Present / Absent / Late / On Leave per day are shown |
| S3-AC02 | Multiple wards | Parent is linked to two students | They sign in | A ward selector lists both; the first is selected by default |
| S3-AC03 | Summary | Ward’s attendance is shown | The selected month has school days | Summary shows days present, absent, late, on leave and attendance % (present + late) / school days, to 1 decimal place |
| S3-AC04 | Month filter | Parent is on the attendance view | They choose a previous month of the current academic year | Calendar and summary refresh for that month; future months cannot be selected |
| S3-AC05 | Not yet marked | The teacher has not submitted today’s attendance | Parent views today | Today shows “Not marked yet” |
| S3-AC06 | Data privacy | Parent is signed in | They change a student ID in the URL to a student not linked to them | Access is denied and no data is shown |
| S3-AC07 | Read-only | Parent is on the attendance view | They look for edit options | No add, edit or delete action exists for the Parent role |

## S4 – Login page with role selection

| AC ID | Scenario | Given | When | Then |
| --- | --- | --- | --- | --- |
| S4-AC01 | Page layout | User opens the portal URL and is not signed in | The login page loads | It shows a role selector (Admin, Class Teacher, Parent), email, password, Sign In button, Forgot Password link and Sign Up link |
| S4-AC02 | Role required | No role is selected | User clicks Sign In | Message “Please select your role” appears and no sign-in request is sent |
| S4-AC03 | Sign Up visibility | Role Admin is selected | User views the page | Sign Up link is hidden (Admins are created by an Admin only) |
| S4-AC04 | Password masking | User types a password | The text is entered | Characters are masked; a show/hide icon toggles visibility |
| S4-AC05 | Keyboard access | User is on the login page | They use Tab and Enter only | All fields are reachable in a logical order and Enter submits the form |
| S4-AC06 | Already signed in | User has an active session | They open the login page | They are redirected to their role dashboard |

## S5 – Sign up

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

## S6 – Sign in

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

## S7 – Forgot password

| AC ID | Scenario | Given | When | Then |
| --- | --- | --- | --- | --- |
| S7-AC01 | Request link | User is on Forgot Password | They enter a registered email and submit | A reset link is emailed and the page shows “If this email is registered, a reset link has been sent” |
| S7-AC02 | Unknown email | User enters an unregistered email | They submit | The same neutral message is shown and no email is sent |
| S7-AC03 | Reset password | User opens a valid link within 30 minutes | They enter and confirm a new password that meets the rule | Password is updated, all active sessions end, and a confirmation email is sent |
| S7-AC04 | Expired or used link | The link is older than 30 minutes or already used | User opens it | “This link has expired. Request a new one” appears |
| S7-AC05 | Same as old | User enters their current password as the new one | They submit | “New password must differ from the current password” appears |
| S7-AC06 | Unlock on reset | Account is Locked after failed attempts | User completes a password reset | Account returns to Active and the failed-attempt count resets to 0 |
| S7-AC07 | Rate limit | User requested 3 links in 15 minutes | They request a 4th | “Too many requests. Try again later” appears |

## S8 – Create student entry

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

## S9 – Daily attendance form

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

## S10 – View student attendance (Admin / Class Teacher)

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
