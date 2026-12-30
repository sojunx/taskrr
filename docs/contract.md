# API conventions

## Basics

- Base path `/api/v1`. Resource names are plural nouns: `/boards`, `/tasks`.
- JSON in snake_case. Times in UTC, ISO 8601: `2026-12-30T14:51:00Z`.
- Request bodies are validated at the controller.

## Success codes

| Case | Status |
|---|---|
| Read or update | 200 |
| Create | 201, with a `Location` header |
| Delete | 204, no body |

## Errors

Every error uses Spring's `ProblemDetail`, plus two fields of our own:

- `code`: always present. A fixed name for the error. Clients check this, not
  the text in `detail`.
- `errors`: only when validation fails. Lists every invalid field, not just the
  first. `field` is the name used in the JSON.

| Status | Code | When |
|---|---|---|
| 400 | `VALIDATION_FAILED` | One or more fields are invalid |
| 400 | `INVALID_REQUEST` | The request cannot be read, such as broken JSON |
| 401 | `UNAUTHENTICATED` | Not logged in |
| 403 | `FORBIDDEN` | Board member without the needed role |
| 404 | `BOARD_NOT_FOUND`, `TASK_NOT_FOUND` | Does not exist, or the user is not a member of the board |
| 409 | `EMAIL_TAKEN` | The email is already in use |
| 409 | `WIP_LIMIT_REACHED` | The move would exceed the WIP limit |

A normal error:

```json
{
  "type": "about:blank",
  "title": "Not Found",
  "status": 404,
  "detail": "Board not found",
  "instance": "/api/v1/boards/42",
  "code": "BOARD_NOT_FOUND"
}
```

A validation error:

```json
{
  "type": "about:blank",
  "title": "Bad Request",
  "status": 400,
  "detail": "Validation failed",
  "instance": "/api/v1/...",
  "code": "VALIDATION_FAILED",
  "errors": [
    { "field": "email", "message": "must be a well-formed email address" },
    { "field": "password", "message": "must not be blank" }
  ]
}
```

Never put stack traces, SQL or class names in an error.

## Lists

Lists use Spring Data's `PagedModel`. Query parameters: `page` (from 0) and `size` (default 20, maximum 100).

```json
{
  "content": [],
  "page": { "size": 20, "number": 0, "total_elements": 0, "total_pages": 0 }
}
```

Tasks are sorted by position within their column.
