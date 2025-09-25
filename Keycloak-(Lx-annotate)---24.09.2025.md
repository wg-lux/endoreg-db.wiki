### Primary security/auth goals

* Single sign-on: one Keycloak login when the SPA opens; no “double login” per action.
* Protect every backend API under /api/* with authentication + authorization.
* Role-based access control (RBAC) using Keycloak realm roles (data:read, data:write) with the rule write ⇒ read.
* Per-route policy in the backend: map DRF route names (e.g., patient-list) to required roles in code.
* Hybrid auth:
  - Browser sessions via mozilla-django-oidc (redirect to Keycloak for interactive login).
  - JWT Bearer tokens for the SPA via keycloak-js (PKCE).
