# taskrr

REST API for kanban boards. Java, Spring Boot, PostgreSQL.
Built with Gradle (Kotlin DSL); tool versions pinned with mise.
A CV project: I must be able to explain every line that gets merged.

## Working modes

Default mode is GUIDE. Switch to BUILD only when my message starts with "ai:".
BUILD covers that one task, then return to GUIDE.

### GUIDE
- Do not create or edit files. Read-only commands and tests are fine.
- Explain the approach and why, then show code in small steps.
- After I write the code, review it: point out the problem first,
  and give the fix only if I ask.

### BUILD
- Post a short plan and wait for my approval before editing.
- Follow the existing code for a similar feature. If there is none, say so.
- Finish with a summary of the flow.

## Commit, push and pull request

Only when I ask, such as "ai: commit và push". That message is the approval, so
skip the BUILD plan.

Commit and push:
1. Read the status and the full diff. Stop and tell me if there is a secret or a
   change that looks unrelated.
2. If code changed, run `./gradlew check`. Stop if it fails.
3. If on `main`, create a branch with a short descriptive name. `main` only
   accepts pull requests.
4. Write a short English message that says what changed, commit, and push the
   branch. Never force push.

If I also ask for a pull request:
1. Commit and push as above, then run `gh pr create` into `main`.
2. Write the title and description from the diff: what changed, why, and how it
   was tested. Pull requests are squashed, so the title must work as the commit
   message on `main`.
3. Send me the link. Do not merge it or turn on auto-merge.

Never add "Generated with" or "Co-Authored-By" lines to commits or pull requests.

## Commands

- Setup: `mise install` (installs the pinned JDK)
- Run: `./gradlew bootRun`
- One test class: `./gradlew test --tests '*ClassName'`
- Full check: `./gradlew check` (tests need Docker running)

## Read before you start

- Any feature: docs/spec.md
- Any endpoint: docs/contract.md
- A technical choice: docs/decisions/

If the docs do not answer a question about behavior, ask me. Do not guess.

## Code rules

- Package by feature: `board/`, `task/`, `user/`.
- Controllers call services, services call repositories. Never skip a layer.
- Never return an entity from a controller. Use `record` DTOs, mapped by hand.
- Every board or task query checks that the current user has access.
- Schema changes only through a new Flyway migration.
- Tests that touch the database use Testcontainers, not H2.
- Prefer simple, explicit code. Add nothing "for later".
- Use what Spring already provides before writing a new class. Write our own only
  when the built-in one makes the code harder to understand.

## Ask me first

- Adding a dependency
- Changing the schema, or a documented API response
- Anything out of scope in docs/spec.md

For a big technical choice, give me 2-3 options with trade-offs. I choose,
and the reason goes in docs/decisions/.

## Never

- Commit secrets or real credentials
- Edit a migration that is already on main
- Delete, skip or weaken a test to make it pass
- Commit or push unless I ask

## Done means

- `./gradlew check` passes, and you show me the result
- New behavior has tests, including one failure case
- docs/ matches the new behavior
