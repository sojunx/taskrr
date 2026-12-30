# 03: Concurrent moves

Date: 2026-12-30

## Context

A move updates several rows. Two moves on one board at the same time could
corrupt the order.

## Options

1. Lock the board row (`SELECT ... FOR UPDATE`): good because changes to one
   board run one at a time; bad because they wait for each other.
2. `@Version` on the task: good because the second user gets a 409; bad because
   it does not protect the order when two different tasks move.

## Decision

Lock the board row. Creating, moving or deleting a task locks it first, in the
same transaction. If two requests move the same task, both succeed in turn and
the later one decides the final place.

## Consequences

- Easier: the order stays correct, and the same lock can protect the WIP limit
  in phase 2.
- Harder: every operation that changes the order must take the lock. The first
  user is not told that their move was overwritten.
- Change my mind when: many people write to one board at once, or users need to
  be told about conflicts.
