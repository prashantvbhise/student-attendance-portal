# Review checklist
## Functional
- Every AC in the Jira story is implemented
- Error/validation messages match the AC text exactly
## Security
- Every controller endpoint checks the user's role (no access by URL guessing)
- No passwords, tokens or keys in code or properties files
- No SQL built by joining strings; use JPA/parameters
- Passwords stored hashed (BCrypt), never logged
## Code quality
- Clear names; no unused code or commented-out blocks
- Input validated with @Valid / Bean Validation
- No business logic inside Thymeleaf templates
## Tests
- Each AC has at least one test named with its AC ID (e.g. S6_AC03_...)
- Tests check outcomes (asserts), not just that code runs
- `./mvnw verify` passes (check the PR's build status)