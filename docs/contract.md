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

Every error has the same shape, our own `ProblemResponse` record. It follows
RFC 9457 but leaves out `type` and `title`, because `code` and `status` already
say the same thing.

| Field | Meaning |
|---|---|
| `status` | The HTTP status code |
| `code` | A fixed name for the error. Clients check this |
| `detail` | A sentence for people. It can change, so clients must not check it |
| `instance` | The path of the request that failed |
| `errors` | Only when validation fails. Lists every invalid field, not just the first. `field` is the name used in the JSON |

Spring's built-in errors and the 401 from Spring Security are converted to this
shape too.

| Status | Code | When |
|---|---|---|
| 400 | `VALIDATION_FAILED` | One or more fields are invalid |
| 400 | `INVALID_REQUEST` | The request cannot be read, such as broken JSON |
| 401 | `UNAUTHENTICATED` | Not logged in |
| 401 | `INVALID_CREDENTIALS` | Wrong email or password at login. Never say which one |
| 403 | `FORBIDDEN` | Board member without the needed role |
| 404 | `BOARD_NOT_FOUND`, `TASK_NOT_FOUND` | Does not exist, or the user is not a member of the board |
| 409 | `EMAIL_TAKEN` | The email is already in use |
| 409 | `WIP_LIMIT_REACHED` | The move would exceed the WIP limit |
| 500 | `INTERNAL_ERROR` | Unexpected error. `detail` is a general sentence, and the cause goes to the log |

A normal error:

```json
{
  "status": 404,
  "code": "BOARD_NOT_FOUND",
  "detail": "Board not found",
  "instance": "/api/v1/boards/42"
}
```

A validation error:

```json
{
  "status": 400,
  "code": "VALIDATION_FAILED",
  "detail": "Validation failed",
  "instance": "/api/v1/...",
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
