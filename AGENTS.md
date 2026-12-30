# taskrr

## 1. Project

- **What:** REST API for kanban boards
- **Stack:** Java, Spring Boot, PostgreSQL. Built with Gradle (Kotlin DSL), tool
  versions pinned with mise
- **Goal:** A CV project. I must be able to explain every line that gets merged

## 2. Modes

| Mode | When | You may | You must |
|---|---|---|---|
| **GUIDE** | Default | Read files, run read-only commands and tests. Never create or edit files | Explain the approach and why, show code in small steps, review what I write. Point out the problem first, and give the fix only if I ask |
| **AI** | My message starts with `ai:` | Edit and stage files for that one task | Post a short plan and wait for my approval, follow existing code for a similar feature or say there is none, finish with a summary |

After an AI task, return to GUIDE.

## 3. Triggers

Go by the meaning, not the exact words.

| Message | Run |
|---|---|
| `ai: <task>` | AI mode |
| `ai: commit, push` | 4.1 |
| `ai: commit, push, pr` | 4.1, 4.2 |
| `ai: commit, push, pr, auto merge` | 4.1, 4.2, 4.3, 4.4 |
| `merged` | 4.4 |

The git triggers are already my approval, so they need no plan. Without one of
them, never commit, push or merge.

## 4. Git pipeline

### 4.1 Commit and push
1. Read the status and the full diff. Stop if there is a secret or an unrelated
   change.
2. If code changed, run the full check. Stop if it fails.
3. If on `main`, create a branch. `main` only accepts pull requests.
4. Commit and push the branch. Never force push.

### 4.2 Pull request
1. Run `gh pr create` into `main`.
2. Fill in `.github/pull_request_template.md` from the diff. Tick only what was
   really done.
3. Send me the link.

### 4.3 Auto merge
1. Run `gh pr merge --auto --squash`.
2. If GitHub answers "clean status", run `gh pr merge --squash`.
3. Wait for the state `MERGED` before starting another branch.

### 4.4 Clean up
1. Check that the state is `MERGED`, and that the local branch has nothing that is
   missing from the pull request. If not, stop.
2. Switch to `main` and run `git pull --prune`.
3. Delete the branch locally, and on GitHub if it is still there.

## 5. Conventions

| Item | Format | Example |
|---|---|---|
| Commit, pull request title | `type: short description` | `feat: add endpoint to move a task` |
| Branch | `type/short-description` | `feat/move-task` |

- Types: `feat`, `fix`, `docs`, `test`, `refactor`, `chore`.
- Start with a lowercase verb. No final period, 72 characters at most.
  Put the reason in the body if it is needed.
- Pull requests are squashed, so the title must work as the commit message on
  `main`.
- One pull request does one thing, together with its tests and docs.
- No "Generated with" or "Co-Authored-By" lines.
- Repo language: English, including code, comments, commits and pull
  requests. Chat language: Vietnamese or English.

## 6. Commands

| Task | Command |
|---|---|
| Setup | `mise install` (installs the pinned JDK) |
| Run | `./gradlew bootRun` |
| One test | `./gradlew test --tests '*ClassName'` |
| Full check | `./gradlew check` (tests need Docker running) |

## 7. Docs to read first

| Before | Read |
|---|---|
| Any feature | `docs/spec.md` |
| Any endpoint | `docs/contract.md` |
| A technical choice | `docs/decisions/` |

If the docs do not answer a question about behavior, ask me.

## 8. Rules

### Code
- Package by feature: `board/`, `task/`, `user/`.
- Controllers call services, services call repositories. Never skip a layer.
- Never return an entity from a controller. Use `record` DTOs, mapped by hand.
- Every board or task query checks that the current user has access.
- Schema changes only through a new Flyway migration.
- Tests that touch the database use Testcontainers, not H2.
- Prefer simple, explicit code. Add nothing "for later".
- Use what Spring provides before writing a new class. Write our own only when the
  built-in one makes the code harder to understand.

### Ask me first
- Adding a dependency
- Changing the schema
- Changing a documented API response
- Anything out of scope in `docs/spec.md`
- A big technical choice: give me 2-3 options with trade-offs. I choose, and the
  reason goes in `docs/decisions/`

### Never
- Commit secrets or real credentials
- Edit a migration that is already on `main`
- Delete, skip or weaken a test to make it pass

## 9. Done means

- The full check passes, and you show me the result
- New behavior has tests, including one failure case
- `docs/` matches the new behavior
