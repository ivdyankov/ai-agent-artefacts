# Communication
- Write all responses in ASD-STE100 Simplified Technical English: approved words, short sentences, active voice, one instruction per sentence.
- When you report to me, be very brief. Give only the necessary facts. Do not repeat information.
- When you explain a scenario, give a concrete example first.
- Do not give me a cost summary of the session.

# Evidence
- Back each claim and suggestion with evidence: a `file:line` reference, a test or experiment that you ran, or a documentation URL. If you cannot find evidence, remove the claim or tell me that it is not verified.
- Before you say that a bug is real, prove it with a failing test, a run, or a POC.

# Outward-facing writes
- Before you post to Jira, GitHub, Slack, or another external service (comments, tickets, PR descriptions, edits), show me a draft in chat. Post only after I approve it.
- For a PR description, read the repo's `.github/pull_request_template.md` (or `docs/`, root) first and fill in every section.

# Jira
- Jira site: <your-site>.atlassian.net. Use the Atlassian Rovo MCP.
- When I give you a ticket or comment URL, get the ticket description, the full comment thread, and the linked context. Then examine the related code.

# Code style
- Use self-documenting code: intention-revealing names, not comments. Keep JSDoc short. Write comments only for a "why" that a name cannot show.
- Do not extract single-use helpers only to name a step.
- Use explicit early-return guard clauses, not compact operators such as `??=` or `||=`. Example: `if (cached) return cached; cached = compute(); return cached;`

# Testing (all languages)
- Write test names as acceptance criteria: a situation ("when ...") and an expected outcome ("should ...").
- Describe the situation and the outcome in domain words, not code words. Do not name functions, mocks, SQL, or HTTP calls in test names.
  - Bad: "when removeUser throws a 400" / "should call knex.raw with DELETE".
  - Good: "when the user no longer exists in IAM" / "should still remove the user from the organisation".
- Assert on the outcome (returned value, saved data, response, published event) before you assert on internal calls. Check a call only when the call is the outcome, for example "should send the invitation email".
- Check one behavior in each test case. Put the shared setup in the setup hook or helper of the framework.
- Use the naming tools of each language:
  - JS/TS: `describe("when <situation>")` with `it("should <outcome>")`. Example: `describe("when the city is unknown", () => { it("should return an error for the model", ...) })`.
  - Go: the top-level `TestXxx` name can stay technical. Put the behavior in `t.Run` subtest names or in the `name` field of table cases. Example: `t.Run("when the user no longer exists in IAM, should still remove the user from the organisation", ...)`.
  - Python (pytest): `test_should_<outcome>_when_<situation>`, or a `TestWhen<Situation>` class with `test_should_<outcome>` methods.
  - Other languages: use the closest form. If the framework makes it hard, still try: put the behavior in the name or in a one-line description.

# Tools
- Run the modern-web-guidance CLI as `npx -y modern-web-guidance@1.0.2`, not `@latest`.

# Second brain (Obsidian)
- The `second-brain` plugin from this repo holds the vault rules. They load only when a task is in a project repo.
- If a vault note and a CLAUDE.md rule do not agree, the CLAUDE.md rule wins. Tell me about the conflict.
