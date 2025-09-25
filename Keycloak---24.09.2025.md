## Keycloak setup for EndoregDb + LX-Annotate

KEYCLOAK_URL= **https://keycloak.endo-reg.net**

## Step 01

Realm: **EndoregDb**

why:
  - isolate ```users/roles/clients``` for this project.

how:
  - Log in to ```${KEYCLOAK_URL}``` as admin
  - Top-left realm dropdown : Create realm
  - Name: **EndoregDb** : Create
  - Make sure you stay in realm **EndoregDb** (not “master”) for all steps.

## Step 02

Realm Roles

why: 
  - backend authorization policy checks these.

how:
  - Realm roles → Create role → Name: data:read → Save
  - Realm roles → “Create role” → Name: data:write → Save

note: Policy uses rule **write ⇒ read** (write grants read).


## Step 03

Groups (Optional but recommended)

why:
  - assign roles once to a group; add users to groups later.

how:
  - Groups → “Create group” → Name: Readers → Save
  - Groups → “Create group” → Name: Editors → Save
  - Readers → Role mappings → “Assign role” (Realm roles tab) → select data:read → Assign
  - Editors → Role mappings → “Assign role” → select data:write → Assign


## Step 04

Users (example test users - we are using role mapping)

why:
  - validate read vs write access quickly.

how:
  - Users → “Add user” → Username: one → Create
  - Users → one → Credentials → Set password (Temporary: OFF) → Save
  - Users → one → Groups → “Join” → Readers   (or Role mappings → assign data:read)
  - Users → “Add user” → Username: two → Create
  - Users → two → Credentials → Set password (Temporary: OFF) → Save
  - Users → two → Groups → “Join” → Editors   (or Role mappings → assign data:write)

## Step 05

Backend Client (Django session login)

why:
  - browser login via ```/oidc/authenticate`` with server-side session.

how:
  - Clients → “Create client”
  - Client ID: endoregdb-api
  - (OIDC) → Next
  - Client authentication: ON      # Confidential client
  - Standard flow: ON
  - Direct access grants: OFF      # optional
  - Valid redirect URIs:           http://127.0.0.1:8000/oidc/callback/
  - Post-logout redirect URIs:     http://127.0.0.1:8000/
  - Web origins:                   http://127.0.0.1:8000
  - Save
  - Clients → endoregdb-api → Credentials → copy the “Client secret”
  - Keep default token signing algorithm RS256.


## Step 06 (late)

Frontend SPA Client (Vue + keycloak-js + PKCE)

why:
   token-based SPA auth without double login; PKCE for public clients.

how:
  - Clients → “Create client”
  - Client ID: lxannotate-spa
  - (OIDC) → Next
  - Client authentication: OFF     # Public client
  - Standard flow: ON
  - PKCE: Required (S256)          # if visible in your Keycloak version
  - Valid redirect URIs:           http://127.0.0.1:8000/*
  - Post-logout redirect URIs:     http://127.0.0.1:8000/
  - Web origins:                   http://127.0.0.1:8000
   Save

## Step 07

Protocol Mapper “roles” (add to BOTH clients)

why:
  - put realm roles in a simple `roles` claim.

how:
 - Clients → <client> → Mappers (or Client scopes → Mappers)
 - Add mapper → By configuration → “User Realm Role”
 - Name: realm-roles
 - Token Claim Name: roles
 - Add to ID token: ON
 - Add to access token: ON
 - Add to userinfo: ON
 - Multivalued: ON
 - Claim JSON Type: String
 - Save
  note: Backend also supports realm_access.roles; this mapper makes “roles” uniform.

## Step 09

Values to copy into apps

#### Backend (Django endoreg-db):
 ```
  KEYCLOAK_BASE_URL="https://keycloak.endo-reg.net"
  KEYCLOAK_REALM="EndoregDb"
  OIDC_RP_CLIENT_ID="endoregdb-api"
  OIDC_RP_CLIENT_SECRET="<copied secret>"
  LOGIN_URL="/oidc/authenticate/"
  LOGIN_REDIRECT_URL="/"
  LOGOUT_REDIRECT_URL="/"
  OIDC_OP_AUTHORIZATION_ENDPOINT="$KEYCLOAK_BASE_URL/realms/$KEYCLOAK_REALM/protocol/openid-connect/auth"
  OIDC_OP_TOKEN_ENDPOINT="$KEYCLOAK_BASE_URL/realms/$KEYCLOAK_REALM/protocol/openid-connect/token"
  OIDC_OP_USER_ENDPOINT="$KEYCLOAK_BASE_URL/realms/$KEYCLOAK_REALM/protocol/openid-connect/userinfo"
  OIDC_OP_JWKS_ENDPOINT="$KEYCLOAK_BASE_URL/realms/$KEYCLOAK_REALM/protocol/openid-connect/certs"
  OIDC_RP_SCOPES="openid email profile"
  OIDC_RP_SIGN_ALGO="RS256"
  OIDC_VERIFY_SSL=False              # dev only; True in prod
  OIDC_OP_LOGOUT_ENDPOINT="$KEYCLOAK_BASE_URL/realms/$KEYCLOAK_REALM/protocol/openid-connect/logout"
  OIDC_STORE_ID_TOKEN=True
  OIDC_LOGOUT_REDIRECT_URL="/"
  OIDC_AUTH_REQUEST_EXTRA_PARAMS='{"prompt":"login"}'   # testing (forces login page)

```

#### Frontend (.env or .env.local) (later):
  ``` 
  VITE_KEYCLOAK_URL=https://keycloak.endo-reg.net
  VITE_KEYCLOAK_REALM=EndoregDb
  VITE_KEYCLOAK_CLIENT_ID=lxannotate-spa
  VITE_API_BASE_URL=/api
  VITE_API_TIMEOUT=30000
```

## Keycloak: create roles, users, and assign roles (no groups)

* Make sure you’re in the right realm
* Create realm roles
* Create users
* Assign roles directly to users (no groups)
  - Users → Role mapping tab → Switch to Realm roles tab → Search for role Assign

## Integration In EndoregDB

Relevant Commits:
* [First](https://github.com/wg-lux/endoreg-db/commit/3187436ab8839113b1f214d73ef5c4941c8b7708#diff-2ff0f1a98015269a438a4996dfaa3044f7e75d74a1c41564affe6f00bef0e54a)
* [Second](https://github.com/wg-lux/endoreg-db/commit/c74d067ebb05891a07f77ceb12aa22b2200ebb5b)

Paths:
```
config/settings/keycloak.py

* Declared all Keycloak/OIDC constants: KEYCLOAK_BASE_URL, KEYCLOAK_REALM, OIDC_RP_CLIENT_ID/SECRET.
* Set explicit provider endpoints (auth/token/userinfo/jwks), scopes, OIDC_RP_SIGN_ALGO="RS256", SSL verify flag, logout endpoints, and OIDC_AUTH_REQUEST_EXTRA_PARAMS={"prompt":"login"}.
* Exposed EXTRA_INSTALLED_APPS (mozilla_django_oidc) and EXTRA_MIDDLEWARE (LoginRequiredForAPIsMiddleware) for dev settings to import.

config/settings/dev.py

* Imported keycloak.py and merged its extras into INSTALLED_APPS and MIDDLEWARE.
* Set auth backends: KeycloakOIDCBackend (browser OIDC) + Django model backend.
* Set DRF defaults to SessionAuthentication + KeycloakJWTAuthentication and global permission to your PolicyPermission (and in your “looser” dev settings you later overrode to AllowAny, which is why DEBUG showed everything).
* Passed through all OIDC settings from keycloak.py (login URLs, endpoints, flags).

config/settings/base.py

* Kept the common Django/DRF baseline used by all envs (apps, middleware, REST base config).
* Ensured Session + Auth middleware are present so OIDC session logins work.
* (No Keycloak logic here; it’s the foundation that dev.py extends.)

endoreg_db/authz/backends.py

* Implemented KeycloakOIDCBackend (extends mozilla-django-oidc) for browser logins.
* On login: creates/updates the Django user and syncs Keycloak realm roles into Django Groups (reads both roles and realm_access.roles claims).
* Result: user’s Group names exactly mirror their Keycloak realm roles.

endoreg_db/authz/auth.py

* Implemented KeycloakJWTAuthentication for API clients (Bearer token).
* Validates RS256 JWTs against the realm JWKS; maps the token’s subject/username to a Django user.
* This is what lets the Vue SPA call /api/* with an Authorization: Bearer token instead of a browser session.

endoreg_db/authz/middleware.py

* LoginRequiredForAPIsMiddleware: for browser hits to /api/* without a session, redirect to /oidc/authenticate/?next=<original>.
* If request has Authorization: Bearer …, it doesn’t redirect (API clients get 401/403 from DRF instead).
* Adds ?next= so the user returns to the original API after successful login.

endoreg_db/authz/policy.py

* Central route→role policy (what needs data:read vs data:write), including:
* patient-list → data:write (list)
* patient-detail / check_pe_exist → data:read
* Anonymization & media-mgmt endpoints (read vs write split)
* PatientExamination endpoints (read for GET, write for create/mutations)
* Fallback by HTTP method (GET→read, POST/PUT/PATCH/DELETE→write).
* satisfies() enforces write ⇒ read (write grants read, not vice-versa).

endoreg_db/authz/permissions.py

* PolicyPermission: reads the current DRF route name and enforces policy.py using the user’s Django Group names (synced from Keycloak).
* Integrates with is_debug_mode() to allow everything in your “open” dev settings (that’s what caused reads to pass earlier). In your secure dev settings you switched this off so policy is enforced.

endoreg_db/utils/permissions.py

* Implemented is_debug_mode() (checks env + settings + pytest) and logs clearly whether auth is disabled.
* (You used this to quickly verify why DEBUG was bypassing auth and later created a secure variant where it doesn’t.)

endoreg_db/authz/management/commands/list_routes.py

* Management command to list DRF route names so you can map them in policy.py accurately.
* Helps avoid guessing "<basename>-list" / "<basename>-detail" names.
* endoreg_db/root_urls.py and endoreg_db/urls/root_urls.py
* Centralized API URL registration (DRF router + function/class endpoints) with stable names used by policy.py.

In  host project (lx_annotate.urls),  include these under the /api/ prefix so the SPA routes (e.g. /patienten) and API routes (e.g. /api/patients/) don’t clash

```

