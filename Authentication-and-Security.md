# Authentication and security

## First-run setup

After the first migration and startup, visit:

```text
http://localhost:8000/setup
```

Create the local application account with a username and a password of at least six characters. Setup is available only while no application user exists.

## Login and sessions

After setup, protected pages redirect to `/login`. Successful login creates a persistent Flask session containing the user ID and session version. **Sign out** clears the session through `/logout`.

Passwords are stored using Werkzeug password hashing. Plaintext passwords are not stored in the database.

Changing the account credentials increments the session version, invalidating existing sessions. This requires users to sign in again after a credential change.

## CSRF and health checks

State-changing form requests require the session-backed CSRF token rendered into the forms. The unauthenticated `/health` endpoint remains available for container orchestration and monitoring checks. Static assets, setup, login, and logout are also available as part of the authentication flow.

## Deployment hardening

The local Flask/Gunicorn deployment provides application authentication but does not by itself provide every production security control. Before exposing the service outside a trusted network, review `docs/SECURITY_TODO.md` and provide HTTPS termination, secure secret management, login throttling, audit logging, backup protection, and appropriate network restrictions.