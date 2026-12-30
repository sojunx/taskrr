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

### What I can type

The wording can vary. Go by the meaning.

| Message | What you do |
|---|---|
| Anything without `ai:` | GUIDE: explain and review, no edits |
| `ai: <task>` | BUILD: plan, wait for my approval, then edit and stage |
| `ai: commit, push` | Commit and push to a branch |
| `ai: commit, push, pr` | The same, then open a pull request |
| `ai: commit, push, pr, auto merge` | The same, then merge and clean up |
| `merged` | Clean up after I merged it myself |

## Commit, push and pull request

Only when I ask, such as "ai: commit, push". That message is the approval, so
skip the BUILD plan.

Commit and push:
1. Read the status and the full diff. Stop and tell me if there is a secret or a
   change that looks unrelated.
2. If code changed, run `./gradlew check`. Stop if it fails.
3. If on `main`, create a branch. `main` only accepts pull requests.
4. Write the message in English, commit, and push the branch. Never force push.

If I also ask for a pull request:
1. Commit and push as above, then run `gh pr create` into `main`.
2. Write the description from the diff, following
   `.github/pull_request_template.md`. Tick only what was really done.
3. Send me the link. Do not merge it or turn on auto-merge unless I ask.
4. For auto-merge, run `gh pr merge --auto --squash`. If GitHub says the pull
   request is already in clean status, run `gh pr merge --squash` instead.
   Wait until it is merged before starting another branch.

After the merge, when I asked for auto-merge or tell you it is merged:
1. Check with `gh pr view` that the state is `MERGED`, and that the local branch
   has no commit or uncommitted change that is missing from the pull request.
   If not, stop and tell me.
2. Switch to `main` and run `git pull --prune`.
3. Delete the branch locally, and on GitHub if it is still there.

### Conventions

- Commit messages and pull request titles: `type: short description`. Types:
  `feat`, `fix`, `docs`, `test`, `refactor`, `chore`. Pull requests are squashed,
  so the title must work as the commit message on `main`.
- Start the description with a lowercase verb, such as "add". No final period,
  72 characters at most. Put the reason in the body if it is needed.
- Branches: `type/short-description`, such as `feat/move-task`.
- One pull request does one thing. Its tests and docs belong with it.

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

## Docs rules

- Write everything in the repo in English: docs, code, comments, commits and pull
  requests. Chat can be in Vietnamese.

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
