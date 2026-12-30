# 01: JWT login

Date: 2026-12-30

## Context

Users log in, and every later request must prove who they are.

## Options

1. JWT with Spring's OAuth2 Resource Server: good because the server stores no
   sessions and Spring checks the signature and expiry; bad because a token is
   hard to revoke before it expires.
2. Server-side session: good because it can be revoked at once; bad because the
   server keeps state, and cookies usually need CSRF protection.

## Decision

JWT access tokens that expire after 1 hour, with no refresh token. This is an
API with no frontend, so a token in the `Authorization` header is a simple fit.
Spring checks the tokens. We write registration, password hashing and the login
endpoint that issues them.

## Consequences

- Easier: no session storage and no custom token filter.
- Harder: a leaked token works until it expires, and users log in again every hour.
- Change my mind when: logout or blocking an account must take effect at once.
