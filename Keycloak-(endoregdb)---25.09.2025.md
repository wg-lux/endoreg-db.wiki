## Keycloak setup for EndoregDb

## Table of Contents
<a id="toc"></a>

- [Keycloak setup for EndoregDb](#keycloak-setup-for-endoregdb)
  - [Glossary](#glossary)
  - [Mini flow (one-liners)](#mini-flow-one-liners)
  - [Introduction](#introduction)
  - [Required Dependencies](#required-dependencies)
  - [To Run](#to-run)
  - [To Clear the session](#to-clear-the-session)
  - [Steps 01–09](#step-01)
  - [Integration In EndoregDB](#integration-in-endoregdb)
  - [How to secure a new route](#how-to-secure-a-new-route)
  - [How it works](#how-it-works)
  - [How endoreg-db enforces roles](#how-endoreg-db-enforces-those-roles-on-every-api-request)


### Glossary Table
### Keycloak / OIDC glossary for **EndoregDb **

<details>
  <summary>📑 SHOW</summary>

| Concept (Abbrev)                                  | Plain meaning                                                                           | How it’s used here (EndoregDb)                                                                             |
| ------------------------------------------------- | --------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| OpenID Connect (**OIDC**)                         | Identity layer on top of OAuth2. Proves **who** the user is and returns basic profile.  | Keycloak is the OIDC provider. Django uses **mozilla-django-oidc** for browser login; the SPA gets tokens from Keycloak. |
| OAuth2 **Authorization Code** flow                | Redirect-based login: app → Keycloak → back with a one-time code → exchange for tokens. | Used by mozilla-django-oidc at `/oidc/authenticate/` → `/oidc/callback/` to create a Django session.                     |
| **ID Token**                                      | JWT describing the user (identity claims).                                              | Used by the Django backend on OIDC callback to create/update the user.                                                   |
| **Access Token**                                  | JWT you send to APIs as proof you’re allowed to call them.                              | The SPA sends `Authorization: Bearer <token>` to `/api/*`; DRF validates it.                                             |
| **JWT** (JSON Web Token)                          | Signed JSON (header.payload.signature) verifiable without contacting issuer.            | Issued by Keycloak; verified server-side in `KeycloakJWTAuthentication`.                                                 |
| **RS256**                                         | RSA + SHA-256 signature algorithm for JWTs (asymmetric, public/private keys).           | Keycloak signs tokens; DRF verifies with Keycloak’s public keys.                                                         |
| **JWKS**                                          | JSON Web Key Set: endpoint with the issuer’s public keys.                               | DRF fetches from `…/realms/EndoregDb/protocol/openid-connect/certs` to verify signatures.                                |
| **iss / aud**                                     | JWT claims: **issuer** and **audience**.                                                | Must match Keycloak realm as `iss` and our client as `aud` or token is rejected.                                         |
| **Bearer** token                                  | “Whoever has the token can call the API.” Sent in `Authorization` header.               | SPA attaches it via Axios interceptor for every `/api/*` call.                                                           |
| **SPA** (Single-Page App)                         | Frontend runs in browser, loads once, then navigates client-side.                       | **LX-Annotate** (Vue). Authenticates with Keycloak (PKCE) and calls `/api/*` with Bearer token.                          |
| **PKCE**                                          | OAuth2 hardening for public apps (no client secret). Proves the app started the login.  | Used by `keycloak-js` so the SPA can securely obtain tokens.                                                             |
| **keycloak-js**                                   | Official Keycloak browser SDK (login, refresh, roles).                                  | Initializes login, maintains token, exposes roles to the UI and Axios.                                                   |
| **mozilla-django-oidc**                           | Django app implementing OIDC login/callback + token verification.                       | Powers `/oidc/authenticate/` & `/oidc/callback/`; triggers our `KeycloakOIDCBackend`.                                    |
| DRF **SessionAuthentication**                     | Uses the Django **session cookie** for API auth.                                        | After browser OIDC login, `/api/*` requests are authenticated via session.                                               |
| **KeycloakJWTAuthentication**                     | (Custom) DRF auth class that validates **Bearer** JWTs.                                 | Verifies issuer/audience/signature via JWKS; authenticates SPA/API clients.                                              |
| **Realm**                                         | Namespace for users, roles, clients.                                                    | `EndoregDb` realm contains everything for this project.                                                                  |
| **Client**                                        | An app registered in Keycloak.                                                          | `endoregdb-api` (confidential, for Django session flow) and `lxannotate-spa` (public, PKCE).                             |
| **Redirect URI / Web Origins**                    | Allowed callback URLs / allowed origins for CORS.                                       | Must include `http://127.0.0.1:8000` (dev) for both clients.                                                             |
| **Realm roles** vs **Client roles**               | Global vs client-scoped roles.                                                          | We use **realm roles**: `data:read`, `data:write`.                                                                       |
| **Groups**                                        | Collections of roles assigned to many users.                                            | Optional helper (Readers = `data:read`, Editors = `data:write`).                                                         |
| Protocol **Mapper** (“User Realm Role” → `roles`) | Copies user’s realm roles into a simple `roles` claim in tokens.                        | Added to both clients so backend/frontend can read roles uniformly.                                                      |
| Keycloak **Sessions** / Logout                    | User’s SSO session; can be ended at IdP or via RP-initiated logout.                     | `/oidc/logout/` supported; you also documented local JS snippet to clear and redirect.                                   |
| `REQUIRED_ROLES`                                  | Dict: **route name → required role**.                                                   | Central policy in `endoreg_db/authz/policy.py` (e.g., `patient-list: data:write`).                                       |
| `DEFAULT_ROLE_BY_METHOD`                          | Fallback: GET/HEAD/OPTIONS→read; POST/PUT/PATCH/DELETE→write.                           | Used when a route name isn’t explicitly listed in `REQUIRED_ROLES`.                                                      |
| `satisfies()` (write ⇒ read)                      | Having `X:write` also grants `X:read`.                                                  | Editors can read; readers cannot write.                                                                                  |
| `PolicyPermission`                                | DRF permission that enforces the policy per request.                                    | Resolves route name, finds required role, compares with user roles (Django Groups).                                      |
| **Route names**                                   | DRF names like `patient-list`, `patient-detail`, or `name="..."` in `path()`.           | What `PolicyPermission` uses to look up the required role.                                                               |
| `LoginRequiredForAPIsMiddleware`                  | Redirects browsers hitting `/api/*` with **no session** and **no Bearer** to login.     | Sends to `/oidc/authenticate/?next=…`; skips redirect for token clients.                                                 |
| `is_debug_mode()`                                 | Switch to bypass auth in “loose” dev configs.                                           | Turn **off** to enforce policy (secure dev/prod).                                                                        |
| SPA **paths** vs API **paths**                    | UI routes (e.g., `/patienten`) vs API (e.g., `/api/patients/`).                         | Django routes the SPA fallback; DRF serves `/api/*`.                                                                     |
| **CORS** / **CSRF**                               | Cross-origin rules / form-post protection.                                              | SPA uses **Bearer** (CORS topic). CSRF not needed for token calls.                                                       |
| **Axios** Bearer interceptor                      | Adds token to every request automatically.                                              | Implemented in `frontend/src/auth/http.(ts \| js)`.                                                                      |
| `CanPlugin` (UI gating)                           | Tiny Vue plugin to enable/disable UI by role.                                           | Hides/disables buttons/sections; backend still enforces via policy.                                                      |



### Mini flow (one-liners)

| Step                                   | What happens                                                                                                                                             |
| -------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Browser → `/api/*` (no token)          | Middleware sees no session/Bearer → redirect to Keycloak (`/oidc/authenticate/`) → back to `/oidc/callback/` → Django session set.                       |
| SPA/API client → `/api/*` (with token) | Sends `Authorization: Bearer <JWT>` → `KeycloakJWTAuthentication` verifies JWT via JWKS → request authenticated (no redirects).                          |
| Every request → authorization          | `PolicyPermission` resolves route name → required role from policy (or method fallback) → checks against user’s roles (write ⇒ read) → allow or **403**. |


</details>

---

### Introduction

#### Approach

- We integrated **Keycloak** using a hybrid model-browser sessions via m**ozilla-django-oidc** _(a Django authentication app that implements the OIDC Authorization Code flow, handling the login/callback endpoints, token verification)_ and
- **JWT Bearer tokens** for the SPA/client(for example for Vue.js) then enforced access with a route role policy (roles synced from Keycloak), so every **/api/*** call is both authenticated and authorized.

     - **OIDC** : identity layer on top of OAuth2. It lets an app verify who the user is (authentication) and get basic profile info.
     - **JWT** : JSON Web Token, a signed JSON object (header.payload.signature) that the server can verify. Bearer means “whoever has the token can use it” (so keep it secret on the client).


#### Flow
##### 1. Browser hits /api/* without a token
   *  Middleware detects no Authorization: ```Bearer … ``` and no session → redirect to ```Keycloak (/oidc/authenticate/)```.
   *  User logs in at Keycloak → redirected back to ```/oidc/callback/```.
   *  ```mozilla-django-oidc``` verifies tokens, creates/updates the Django user, and syncs Keycloak realm roles.
##### 2. SPA / tools call the API with a token
   * The frontend sends each API call with Authorization: ```Bearer <JWT>``` from Keycloak; the backend simply checks that token (real, unexpired, signed by your Keycloak) and, if valid, lets the request through—no redirects.
   * ```PKCE``` just means the SPA got that token securely without storing any client secret. Proof Key for Code Exchange: SPA creates a random code_verifier, sends a hash (code_challenge) to Keycloak, and proves it later—prevents code interception.
     - PKCE : 
       - Proof Key for Code Exchange: In plain terms: it lets public apps (like our Vue SPA) do the OAuth/OIDC login safely without a client secret.
       - The SPA generates a random code_verifier and sends a hashed code_challenge to Keycloak.
       - After login, it swaps the auth code for tokens only if it proves the original code_verifier matches the challenge.
       - This prevents auth code interception attacks. In our setup, keycloak-js uses PKCE S256 by default.

##### 3. Authorization on every request
   * For every API request, DRF runs PolicyPermission.
   * It figures out which endpoint you’re calling (e.g., patient-list).
   * It checks policy.py to see what role is required for that endpoint.
   * If the route isn’t listed, it uses method defaults: GET=read, POST/PUT/PATCH/DELETE=write.
   * It compares that required role to the user’s roles (synced into Django  from Keycloak).
   * If the user has the role, it’s allowed.
   * And remember the rule: write ⇒ read (having data:write also counts as data:read).
   * If not, the request gets 403 Forbidden.


     


### Required Dependencies

```  "oauth2-proxy>=1.0.11",
    "python-jose[cryptography]>=3.5.0", run :  uv add python-jose\[cryptography\]
    "mozilla-django-oidc>=4.0.1 
```

### To RUn

```
    export DJANGO_DEBUG=0     
    python manage.py runserver

```

### To Clear the session 

- Clear the session from the keycloak
- and run in console of browser
  
```
(function() {
  function getCookie(name){return document.cookie.split('; ').find(r=>r.startsWith(name+'='))?.split('=')[1]}
  const csrftoken = getCookie('csrftoken') || '';
  fetch('/oidc/logout/', {
    method:'POST', credentials:'include',
    headers:{'Content-Type':'application/x-www-form-urlencoded','X-CSRFToken':csrftoken},
    body:'next=/'
  }).then(()=>location.href='/');
})();
  
```
---

## Configuaration

## Step 01

### Realm : ``` EndoregDb ```

why:
  - isolate ```users/roles/clients``` for this project.

how:
  - Log in to ```${KEYCLOAK_URL}``` as admin
  - Top-left realm dropdown : Create realm
  - Name: ``` EndoregDb ``` : Create
  - Make sure you stay in realm ``` EndoregDb ``` (not **master**) for all steps.

## Step 02

### Realm Roles

why: 
  - backend authorization policy checks these.

how:
  - Realm roles → Create role → Name: ``` data:read ```→ Save
  - Realm roles → Create role → Name: ``` data:write ```→ Save

> Note: Policy uses rule ```write ⇒ read``` (write grants read).


## Step 03

### Groups (Optional but recommended)

why:
  - assign roles once to a group; add users to groups later.

how:
  - Groups → Create group → ```Name: Readers``` → Save
  - Groups → Create group → ```Name: Editors``` → Save
  - Readers → Role mappings → Assign role (Realm roles tab) → select ```data:read``` → Assign
  - Editors → Role mappings → Assign role → select ```data:write``` → Assign


## Step 04

### Users (example test users - we are using role mapping)

why:
  - validate ```read vs write``` access quickly.

how:
  - Users → Add user → Username → ```first_user```  → Create
  - Users → ```first_user``` → Credentials → Set password (Temporary: OFF) → Save
  - Users → ```first_user``` → Groups → “Join” → Readers   (or Role mappings → assign data:read)
  - Users → “Add user” → Username: ```next_user``` → Create
  - Users → ```next_user``` → Credentials → Set password (Temporary: OFF) → Save
  - Users → ```next_user``` → Groups → “Join” → Editors   (or Role mappings → assign data:write)

## Step 05

### Backend Client (Django session login)

why:
  - browser login via ```/oidc/authenticate`` with server-side session.

how:
  - Clients → Create client
  - Client ID: ```endoregdb-api```
  - (OIDC) → Next
  - Client authentication: ```ON```      # Confidential client
  - Standard flow: ```ON```
  - Direct access grants: ```OFF```      # optional
  - Valid redirect URIs:           ```http://127.0.0.1:8000/oidc/callback/ ``` and  ```http://localhost:8000/oidc/callback/```
  - Post-logout redirect URIs:     ```http://127.0.0.1:8000/```
  - Web origins:                  ``` http://127.0.0.1:8000```
  - Save
  - Client Authenticator: ```Client Id and Secret```
  - Client Secret: ```Generate```
  - Clients → endoregdb-api → Credentials → copy the ```Client secret```
  - Keep default token signing algorithm ```RS256```.
    - ```RS256 :``` RS256 is the signing algorithm Keycloak uses for our **ID/Access tokens**. It’s **RSA + SHA-256 **(asymmetric crypto): 
       - Keycloak signs each JWT with its private key, and our backend verifies that signature using Keycloak’s public key (fetched from the realm’s JWKS URL). In our project this matters because it lets Django (via mozilla-django-oidc for browser sessions and KeycloakJWTAuthentication for Bearer tokens) trust that a token really came from Keycloak and wasn’t altered, without sharing any secret with the backend and without calling Keycloak on every request.
       - RS256 is a good fit for multi-service setups: keys can be rotated on the IdP (Identity Provider), multiple backends can independently validate tokens, and you avoid the pitfalls of symmetric algorithms (like HS256) where a leaked shared secret would compromise all services.

## Moreover: Check assignment at the client level

 - For clients (e.g, endoregdb-api and lxannotate-spa):
   - ```Clients → {your client} → Client scopes```
     - Under Assigned default client scopes, ensure roles is listed.
     - If it’s not there: click Assign default client scope → select roles → Add.
 - (Optional) Set it at the realm level (applies to all clients)
    - Realm → Client scopes → Default client scopes
    - Ensure roles appears here. If not: Add client scope → choose roles.


## Step 06 (late)

### Frontend SPA Client (Vue + keycloak-js + PKCE)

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

### Protocol Mapper “roles” (add to BOTH clients)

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

 - Bit explanation of each

| Setting | Meaning in Our Project |
|---------|------------------------|
| **Clients → Mappers (or Client scopes → Mappers)** | Place where we attach a protocol mapper so tokens issued **to that client** include extra claims. |
| **Add mapper → “User Realm Role”** | Pulls the user’s **realm roles** from Keycloak into the token. |
| **Name: `realm-roles`** | Just a label; no runtime effect. |
| **Token Claim Name: `roles`** | Puts the roles under a flat `roles` array so our backend can read them uniformly. |
| **Add to ID token: ON** | Ensures `roles` is in the **ID token** used by `mozilla-django-oidc` during browser session login. |
| **Add to access token: ON** | Ensures `roles` is in the **access token** (Bearer JWT) that the SPA sends; DRF checks this. |
| **Add to userinfo: ON** | Makes `roles` available via the **/userinfo** endpoint (handy for debugging/inspection). |
| **Multivalued: ON** | Exposes `roles` as an **array** (e.g., `["data:read","data:write"]`), which our code expects. |
| **Claim JSON Type: String** | Each role in the array is a **string**; matches our policy checks. |
| **Save** | Persists the mapper so all new tokens for that client include `roles`. |
| **Note (uniformity)** | We also support `realm_access.roles`, but this mapper guarantees a simple `roles` claim so **both** browser and SPA paths work the same. |




## Step 09

### Values to copy into apps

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
---

## Keycloak: create roles, users, and assign roles (no groups)

* Make sure you’re in the right realm
* Create realm roles
* Create users
* Assign roles directly to users (no groups)
  - Users → Role mapping tab -> Switch to Realm roles tab → Search for role Assign

## Integration In EndoregDB

###  Relevant Commits:
* [First](https://github.com/wg-lux/endoreg-db/commit/3187436ab8839113b1f214d73ef5c4941c8b7708#diff-2ff0f1a98015269a438a4996dfaa3044f7e75d74a1c41564affe6f00bef0e54a)
* [Second](https://github.com/wg-lux/endoreg-db/commit/c74d067ebb05891a07f77ceb12aa22b2200ebb5b)

### Paths:
```
config/settings/keycloak.py
```

* Declared all ```Keycloak/OIDC``` constants: ```KEYCLOAK_BASE_URL, KEYCLOAK_REALM, OIDC_RP_CLIENT_ID/SECRET```.
* Set explicit provider endpoints ```(auth/token/userinfo/jwks), scopes, OIDC_RP_SIGN_ALGO="RS256", SSL verify flag, logout endpoints```, and ```OIDC_AUTH_REQUEST_EXTRA_PARAMS={"prompt":"login"}```.
* Exposed ```EXTRA_INSTALLED_APPS (mozilla_django_oidc)``` and ```EXTRA_MIDDLEWARE (LoginRequiredForAPIsMiddleware)``` for dev settings to import.

```
config/settings/dev.py
```

* Imported ```keycloak.py``` and merged its extras into ```INSTALLED_APPS and MIDDLEWARE```.
* Set auth ```backends: KeycloakOIDCBackend``` (browser OIDC) + ```Django model backend```.
* Set DRF defaults to ```SessionAuthentication + KeycloakJWTAuthentication``` and global permission to your ```PolicyPermission (and in your “looser” dev settings you later overrode to AllowAny, which is why DEBUG showed everything).
* Passed through all ```OIDC``` settings from ```keycloak.py``` (login URLs, endpoints, flags).

```
config/settings/base.py
```

* Kept the common Django/DRF baseline used by all ```envs``` (apps, middleware, REST base config).
* Ensured ```Session + Auth middleware``` are present so OIDC session logins work.
* (No Keycloak logic here; it’s the foundation that dev.py extends.)

```
endoreg_db/authz/backends.py
```

* Implemented ```KeycloakOIDCBackend``` (extends mozilla-django-oidc) for browser logins.
* On login: creates/updates the Django user and syncs Keycloak realm roles into Django  (reads both roles and realm_access.roles claims).
* Result: user’s Group names exactly mirror their Keycloak realm roles.

```
endoreg_db/authz/auth.py
```

* Implemented KeycloakJWTAuthentication for API clients (Bearer token).
* Validates RS256 JWTs against the realm JWKS; maps the token’s subject/username to a Django user.
* This is what lets the Vue SPA call /api/* with an Authorization: Bearer token instead of a browser session.

```
endoreg_db/authz/middleware.py
```

* LoginRequiredForAPIsMiddleware: for browser hits to /api/* without a session, redirect to /oidc/authenticate/?next=<original>.
* If request has Authorization: Bearer …, it doesn’t redirect (API clients get 401/403 from DRF instead).
* Adds ?next= so the user returns to the original API after successful login.

```
endoreg_db/authz/policy.py
```

* Central route→role policy (what needs data:read vs data:write), including:
* patient-list → data:write (list)
* patient-detail / check_pe_exist → data:read
* Anonymization & media-mgmt endpoints (read vs write split)
* PatientExamination endpoints (read for GET, write for create/mutations)
* Fallback by HTTP method (GET→read, POST/PUT/PATCH/DELETE→write).
* satisfies() enforces write ⇒ read (write grants read, not vice-versa).

```
endoreg_db/authz/permissions.py
```

* PolicyPermission: reads the current DRF route name and enforces policy.py using the user’s Django Group/roles(we have) names (synced from Keycloak).
* Integrates with is_debug_mode() to allow everything in your “open” dev settings (that’s what caused reads to pass earlier). In your secure dev settings you switched this off so policy is enforced.

```
endoreg_db/utils/permissions.py
```

* Implemented is_debug_mode() (checks env + settings + pytest) and logs clearly whether auth is disabled.
* (You used this to quickly verify why DEBUG was bypassing auth and later created a secure variant where it doesn’t.)

```
endoreg_db/authz/management/commands/list_routes.py
```

* Management command to list DRF route names so you can map them in policy.py accurately.
* Helps avoid guessing "<basename>-list" / "<basename>-detail" names.
* endoreg_db/root_urls.py and endoreg_db/urls/root_urls.py
* Centralized API URL registration (DRF router + function/class endpoints) with stable names used by policy.py.

In  host project (lx_annotate.urls),  include these under the /api/ prefix so the SPA routes (e.g. /patienten) and API routes (e.g. /api/patients/) don’t clash

---

## How to secure a new route

1. Give the route a name
   - If it’s a ```path(...)```, set ```name="..."```.
   - If it’s a DRF ```ViewSet``` route, the name is auto-generated:
     ```
     - list = "<basename>-list" (e.g. patient-list)
     - detail = "<basename>-detail"
     - @action(detail=False) = "<basename>-<action>"
     - @action(detail=True) = "<basename>-<action>"
     ```

2. Map the route name to a role in endoreg_db/authz/policy.py
   - Add (or update) an entry in REQUIRED_ROLES:
    ```
    REQUIRED_ROLES.update({
    "my-new-route-name": "data:read",   # or "data:write"
    })


    ```
   Notes:
    - Anything not listed falls back to **DEFAULT_ROLE_BY_METHOD** (GET→read, POST/PUT/PATCH/DELETE→write).
    - Our rule is write ⇒ read (write grants read). Read does not grant write.

3. Make sure Keycloak has that role and the user gets it
   - Realm role exists? **(data:read, data:write, or your custom role)**
   - Assign it to the **user** or to a group (e.g., Readers/Editors).

4. Ensure auth is actually enforced
   - Auth is bypassed in your **debug-open** mode. For enforcement, run with **is_debug_mode() == False**
   - (i.e., **DJANGO_DEBUG=0** and the secure settings module that doesn’t override DRF perms to AllowAny).
   ´´´
    export DJANGO_DEBUG=0     
    python manage.py runserver
   ´´´
---
   
## How it works

### 1) Login & sessions (browser)
- Hitting `/api/*` **without** a session and **without** `Authorization: Bearer …` triggers `LoginRequiredForAPIsMiddleware`, which redirects to **`/oidc/authenticate/`** (from `mozilla-django-oidc`).
- After you return from Keycloak at **`/oidc/callback/`**, Django sets a **session cookie**. From then on, browser requests use **`SessionAuthentication`**.

### 2) Login & tokens (SPA / scripts / tools)
- If the request includes an **`Authorization: Bearer <JWT>`** header, the middleware **does not redirect**.
- DRF uses **`KeycloakJWTAuthentication`** to validate the JWT (issuer, audience, signature via JWKS).

### 3) User → roles (synced from Keycloak)
- On OIDC login, **`KeycloakOIDCBackend`** creates/updates the Django user and **syncs Keycloak realm roles into Django roles defined**.
- Group names **equal** the role strings from Keycloak (e.g. `data:read`, `data:write`).

### 4) Authorization (per-route policy)
- DRF applies **`PolicyPermission`**, which:
  - Determines the **route name** via `resolver_match.url_name`.
  - Looks up the required role in **`REQUIRED_ROLES`**, else falls back to **`DEFAULT_ROLE_BY_METHOD`**.
  - Checks whether the user’s roles **satisfy** the required one (rule: **write ⇒ read**).

### 5) Settings (where things live)
- **Keycloak endpoints & credentials**: `config/settings/keycloak.py`
- **Environment wiring** (add OIDC app/middleware/backends, DRF auth/permission classes): `config/settings/dev.py`
- **Django base** (apps, core middleware, `ROOT_URLCONF`): `config/settings/base.py`

---

## How endoreg-db enforces those roles on every /api/* request

<details>
  <summary>📑 Summary Table</summary>

| Stage                         | File(s) / Component(s)                                                                 | What happens                                                                                                                                                                                                                                           |
| ----------------------------- | --------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **FIRST: Settings**           |                                                                                         |                                                                                                                                                                                                                                                        |
| Keycloak config               | `config/settings/keycloak.py`                                                           | Defines all Keycloak coordinates (realm, client id/secret, endpoints, scopes), enables **mozilla-django-oidc**, and exposes:<br><br>- `EXTRA_INSTALLED_APPS = ["mozilla_django_oidc"]`<br>- `EXTRA_MIDDLEWARE = ["endoreg_db.authz.middleware.LoginRequiredForAPIsMiddleware"]`<br>- **DRF auth chain:** session + JWT |
| Dev settings                  | `config/settings/dev.py`                                                                | Imports the above and activates it:<br>- Merges the extra app/middleware into Django<br>- Sets DRF auth:<br>```bash<br>SessionAuthentication (browser session) + KeycloakJWTAuthentication (Bearer)<br>```<br>- Sets global permission: `endoreg_db.authz.permissions.PolicyPermission` |
| Base settings                 | `config/settings/base.py`                                                               | Core Django baseline (apps, middleware, REST base), and `ROOT_URLCONF = 'endoreg_db.root_urls'`.                                                                                                                                                        |
| Root URLs                     | `endoreg_db/root_urls.py` (+ `endoreg_db/urls/root_urls.py`)                            | Ensures the API lives under `/api/…` and doesn’t clash with the SPA.                                                                                                                                                                                    |
| **SECOND: Login / identity**  |                                                                                         |                                                                                                                                                                                                                                                        |
| Browser flow (session cookie) | `endoreg_db/authz/middleware.py::LoginRequiredForAPIsMiddleware`                        | If a browser hits `/api/*` **without a session** and **without `Authorization: Bearer …`**, it redirects to `/oidc/authenticate/?next=<original-url>` (from `endoreg_db/authz/middleware.py`).                                                          |
|                               | `mozilla-django-oidc`                                                                   | Handles `/oidc/authenticate/` → Keycloak → `/oidc/callback/`.                                                                                                                                                                                           |
|                               | `endoreg_db/authz/backends.py::KeycloakOIDCBackend`                                     | Verifies the **ID token** and creates/updates the Django user, then syncs Keycloak **realm roles into Django ** (names match the roles, e.g. `data:read`, `data:write`).                                                                          |
| SPA / tools (Bearer token)    | `endoreg_db/authz/auth.py::KeycloakJWTAuthentication`                                   | Requests include `Authorization: Bearer <JWT>` from Keycloak (PKCE). Validates the JWT (issuer/audience/signature using JWKS) and maps it to a Django user (creates/updates if needed), so DRF sees an authenticated user.                               |
| **THIRD: Authorization**      |                                                                                         |                                                                                                                                                                                                                                                        |
| Policy enforcement            | `endoreg_db/authz/permissions.py::PolicyPermission`                                     | - Gets the **route name** for the current view (`resolver_match.url_name`).<br>- Looks up the required role in `endoreg_db/authz/policy.py::REQUIRED_ROLES`. If not listed, falls back to **DEFAULT_ROLE_BY_METHOD**:<br>  - GET/HEAD/OPTIONS → `data:read`<br>  - POST/PUT/PATCH/DELETE → `data:write`<br>- Reads the user’s roles from their Django Roles mapping (synced from Keycloak).<br>- Uses `policy.satisfies()` to allow **“write ⇒ read”** (having `data:write` also satisfies `data:read`; the reverse is not true). |
| Policy map + helpers          | `endoreg_db/authz/policy.py`                                                            | - Explicit **route → role** map, e.g.<br>```bash<br>REQUIRED_ROLES.update({<br>  "patient-list":   "data:write",  # GET /api/patients/<br>  "patient-detail": "data:read",   # GET /api/patients/{id}/<br>  "check_pe_exist": "data:read",<br>  # anonymization & examination routes, etc...<br>})<br>```<br>- `satisfies(user_roles, needed)` implements write implies read. |
| Debug bypass                  | `endoreg_db/utils/permissions.py::is_debug_mode()`                                     | Controls whether auth is bypassed in a “loose” debug config.<br>In our secure dev/prod settings, this is **off**, so `PolicyPermission` is enforced.                                                                                                    |

</details>

### FIRST: Settings

#### ```config/settings/keycloak.py```

- Defines all Keycloak coordinates (realm, client id/secret, endpoints, scopes), enables mozilla-django-oidc, and exposes:

```bash
- EXTRA_INSTALLED_APPS = ["mozilla_django_oidc"]
- EXTRA_MIDDLEWARE = ["endoreg_db.authz.middleware.LoginRequiredForAPIsMiddleware"]
- DRF auth chain: session + JWT
```

#### ```config/settings/dev.py```
- Imports the above and activates it:
  - Merges the extra app/middleware into Django
  - Sets DRF auth:
    
    ```bash
    SessionAuthentication (browser session) + KeycloakJWTAuthentication (Bearer)
    ```
   - Sets global permission: ``` endoreg_db.authz.permissions.PolicyPermission ```

#### config/settings/base.py

- Core Django baseline (apps, middleware, REST base), and ```ROOT_URLCONF = 'endoreg_db.root_urls' ```.

#### endoreg_db/root_urls.py (+ endoreg_db/urls/root_urls.py)

- Ensures the API lives under ```/api/…``` and doesn’t clash with the SPA.

## SECOND : Login / identity

- Browser flow:
  - ```endoreg_db/authz/middleware.py::LoginRequiredForAPIsMiddleware```. If a browser hits /api/* without a session and without Authorization: ```Bearer …```, it redirects to ```/oidc/authenticate/?next=<original-url>``` (form endoreg_db/authz/middleware.py). 
  - **mozilla-django-oidc** handles ```/oidc/authenticate/ → Keycloak → /oidc/callback/```.
  - ```endoreg_db/authz/backends.py::KeycloakOIDCBackend```, Verifies the ID token and creates/updates the Django user, then syncs Keycloak realm roles into Django roles (later make groups) (names match the roles, e.g. data:read, data:write).

- SPA/tools (Bearer token, no redirect):
  - Requests include Authorization: Bearer <JWT> from Keycloak (PKCE).
  - endoreg_db/authz/auth.py::KeycloakJWTAuthentication. Validates the JWT (issuer/audience/signature using JWKS) and maps it to a Django user (creates/updates if needed), so DRF sees an authenticated user.

## THIRD : Authorization (the policy check)

- ``` endoreg_db/authz/permissions.py::PolicyPermission ```
  - Gets the route name for the current view ```(resolver_match.url_name)```.
  - Looks up the required role in ``` endoreg_db/authz/policy.py::REQUIRED_ROLES ``` .If not listed, it falls back to **DEFAULT_ROLE_BY_METHOD**:
    - GET/HEAD/OPTIONS -> data:read
    - POST/PUT/PATCH/DELETE -> data:write
  - Reads the user’s roles from their Django Groups (synced from Keycloak).
  - Uses policy.satisfies() to allow “write ⇒ read” (having data:write also satisfies data:read; the reverse is not true).
- ```endoreg_db/authz/policy.py```
  - Your explicit route→role map, e.g.
  
    ```bash
    REQUIRED_ROLES.update({
    "patient-list":   "data:write",  # GET /api/patients/
    "patient-detail": "data:read",   # GET /api/patients/{id}/
    "check_pe_exist": "data:read",
    # anonymization & examination routes, etc...
    })
     ```
  - satisfies(user_roles, needed) implements write implies read.
- ```endoreg_db/utils/permissions.py::is_debug_mode()```
  - Controls whether auth is bypassed in a “loose” debug config.
  - In our secure dev/prod settings, this is off, so PolicyPermission is enforced.

[⬆ Back to Table of Contents](#toc)

---
