### Primary security/auth goals

* Single sign-on: one Keycloak login when the SPA opens; no “double login” per action.
* Protect every backend API under ```/api/*``` with authentication + authorization.
* ```Role-based access control (RBAC)``` using Keycloak realm roles (data:read, data:write) with the rule write ⇒ read.
* Per-route policy in the backend: map DRF route names (e.g., patient-list) to required roles in code.
* Hybrid auth:
  - Browser sessions via ```mozilla-django-oidc (redirect to Keycloak for interactive login)```.
  - JWT Bearer tokens for the SPA via keycloak-js (PKCE).

### Frontend UX goals

* No extra prompts while clicking buttons; token refresh happens silently.
* Hide/disable UI elements the user isn’t allowed to use (simple can('data:…') checks).
* Run SPA and API on the same origin/host layout where:
* SPA pages like /patienten load normally,
* API lives under ```/api/...``` and is protected.
  >  -   **_IMPORTANT: For lx-annotate, we have to look for something that follows the routes procedure which are without /api/)_**
* Minimal code touch in the SPA: add a small auth bootstrap (Keycloak init), an Axios interceptor for Authorization: Bearer, and a tiny can plugin for role checks.

### Approach to implement

* Keep the hybrid model approach, but have the SPA use tokens.
* Browsers / admin pages (if you ever add them),  Django session via ```mozilla-django-oidc```.
* ```lx-annotate SPA, keycloak-js + PKCE (public client)``` to get an Access Token and call your Django API with ```Authorization: Bearer <JWT>```.
* Authorization stays centralized in Django via your ```route→role policy (policy.py)``` and PolicyPermission. Roles come from Keycloak and are synced to Django Groups.