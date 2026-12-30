# 02: Task position

Date: 2026-12-30

## Context

Each column keeps its own order, and a task can move to any position.

## Options

1. Consecutive integers (0, 1, 2...): good because they are easy to read, test
   and explain; bad because one move can update many rows.
2. Integers with gaps (1000, 2000...): good because a move usually updates one
   row; bad because the column must be renumbered when a gap runs out.
3. Sortable strings (LexoRank style): good because a move updates one row; bad
   because they are complex.

## Decision

Consecutive integers starting at 0 in each column. Kanban columns are usually
short, so updating several rows is a fair price for simple code.

## Consequences

- Easier: the data shows the order directly.
- Harder: create, move and delete must leave no gaps or duplicates. Tests must
  cover the top, middle and bottom of a column.
- Change my mind when: columns hold thousands of tasks, or moves measure slow.
