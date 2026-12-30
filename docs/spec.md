# Product spec

taskrr is a REST API for kanban boards. This file says what it does.
If behavior is not described here, ask before building it.

## Phase 1: personal boards

- A user can register and log in.
- A user can create, rename, list and delete their own boards, and sees only those.
- Every board has three fixed columns: `TODO`, `IN_PROGRESS`, `DONE`.
- A user can create, view, edit and delete tasks on their own boards.
- A task has a title (required), a description (optional), a column and a position.
- A new task goes to the bottom of `TODO`.
- Editing a task changes its title and description. Changing its column or
  position is a move, with its own endpoint.
- A task can move to any column, in either direction, and to any position.
- Each column keeps its own order. Moving or deleting a task never changes the
  relative order of the others.
- Tasks can be filtered by column and by text in the title.
- Deleting a board deletes its tasks. Deletes are permanent.
- Phase 1 is finished when it is deployed, with CI and API docs.

## Phase 2: shared boards

- The creator of a board is its `OWNER`. The owner adds and removes members.
- A task can be assigned to one member of its board, or to nobody.
- A board can have a WIP limit on `IN_PROGRESS`. A move that would exceed it is
  rejected and nothing changes.

| Action | OWNER | MEMBER | Not a member |
|---|---|---|---|
| View board and tasks | yes | yes | no (404) |
| Create, edit, move, assign, delete tasks | yes | yes | no (404) |
| Rename or delete board, set WIP limit | yes | no (403) | no (404) |
| Add or remove members | yes | no (403) | no (404) |

## Out of scope

Comments, notifications, sprints, realtime updates, custom columns, frontend.

## Decisions

- Login: [JWT](decisions/01-jwt-login.md)
- Task position: [consecutive integers](decisions/02-task-position.md)
- Concurrent moves: [lock the board](decisions/03-concurrent-moves.md)

Record each new one in `docs/decisions/` when it is made.
