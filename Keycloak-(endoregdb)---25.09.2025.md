## Keycloak setup for EndoregDb

### Introduction

#### Approach

- We integrated **Keycloak** using a hybrid model-browser sessions via m**ozilla-django-oidc** _(a Django authentication app that implements the OIDC Authorization Code flow, handling the login/callback endpoints, token verification)_ and
- **JWT Bearer tokens** for the SPA/client(for example for Vue.js) then enforced access with a route role policy (roles synced from Keycloak), so every **/api/*** call is both authenticated and authorized.

     - **OIDC** : identity layer on top of OAuth2. It lets an app verify who the user is (authentication) and get basic profile info.
     - **JWT** : JSON Web Token, a signed JSON object (header.payload.signature) that the server can verify. Bearer means “whoever has the token can use it” (so keep it secret on the client).
     - **SPA** : 

#### Flow
##### 1. Browser hits /api/* without a token
   *  Middleware detects no Authorization: Bearer … and no session → redirect to Keycloak (/oidc/authenticate/).
   *  User logs in at Keycloak → redirected back to /oidc/callback/.
   *  mozilla-django-oidc verifies tokens, creates/updates the Django user, and syncs Keycloak realm roles → Django Groups.
##### 2. SPA / tools call the API with a token
   * The frontend sends each API call with Authorization: Bearer <JWT> from Keycloak; the backend simply checks that token (real, unexpired, signed by your Keycloak) and, if valid, lets the request through—no redirects.
   * PKCE just means the SPA got that token securely without storing any client secret. Proof Key for Code Exchange: SPA creates a random code_verifier, sends a hash (code_challenge) to Keycloak, and proves it later—prevents code interception.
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
    "python-jose[cryptography]>=3.5.0",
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

note: Policy uses rule ```write ⇒ read``` (write grants read).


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

## Keycloak: create roles, users, and assign roles (no groups)

* Make sure you’re in the right realm
* Create realm roles
* Create users
* Assign roles directly to users (no groups)
  - Users → Role mapping tab → Switch to Realm roles tab → Search for role Assign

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
* On login: creates/updates the Django user and syncs Keycloak realm roles into Django Groups (reads both roles and realm_access.roles claims).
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

* PolicyPermission: reads the current DRF route name and enforces policy.py using the user’s Django Group names (synced from Keycloak).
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

   
   
## How it works

### 1) Login & sessions (browser)
- Hitting `/api/*` **without** a session and **without** `Authorization: Bearer …` triggers `LoginRequiredForAPIsMiddleware`, which redirects to **`/oidc/authenticate/`** (from `mozilla-django-oidc`).
- After you return from Keycloak at **`/oidc/callback/`**, Django sets a **session cookie**. From then on, browser requests use **`SessionAuthentication`**.

### 2) Login & tokens (SPA / scripts / tools)
- If the request includes an **`Authorization: Bearer <JWT>`** header, the middleware **does not redirect**.
- DRF uses **`KeycloakJWTAuthentication`** to validate the JWT (issuer, audience, signature via JWKS).

### 3) User → roles (synced from Keycloak)
- On OIDC login, **`KeycloakOIDCBackend`** creates/updates the Django user and **syncs Keycloak realm roles into Django Groups**.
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


## How endoreg-db enforces those roles on every /api/* request

### FIRST

#### config/settings/keycloak.py

- Defines all Keycloak coordinates (realm, client id/secret, endpoints, scopes), enables mozilla-django-oidc, and exposes:

```bash
EXTRA_INSTALLED_APPS = ["mozilla_django_oidc"]
EXTRA_MIDDLEWARE = ["endoreg_db.authz.middleware.LoginRequiredForAPIsMiddleware"]
DRF auth chain: session + JWT
```
#### config/settings/dev.py
- Imports the above and activates it:
  - Merges the extra app/middleware into Django
  - Sets DRF auth:
    
    ```bash
    SessionAuthentication (browser session) + KeycloakJWTAuthentication (Bearer)
    ```
   - Sets global permission: ``` endoreg_db.authz.permissions.PolicyPermission ```

#### config/settings/base.py

- Core Django baseline (apps, middleware, REST base), and ROOT_URLCONF = 'endoreg_db.root_urls'.

#### endoreg_db/root_urls.py (+ endoreg_db/urls/root_urls.py)

- Ensures the API lives under /api/… and doesn’t clash with the SPA.

## SECOND : Login / identity

- Browser flow:
  - endoreg_db/authz/middleware.py::LoginRequiredForAPIsMiddleware. If a browser hits /api/* without a session and without Authorization: Bearer …, it redirects to /oidc/authenticate/?next=<original-url> (form endoreg_db/authz/middleware.py). 
  - mozilla-django-oidc handles /oidc/authenticate/ → Keycloak → /oidc/callback/.
  - endoreg_db/authz/backends.py::KeycloakOIDCBackend, Verifies the ID token and creates/updates the Django user, then syncs Keycloak realm roles into Django Groups (names match the roles, e.g. data:read, data:write).

- SPA/tools (Bearer token, no redirect):
  - Requests include Authorization: Bearer <JWT> from Keycloak (PKCE).
  - endoreg_db/authz/auth.py::KeycloakJWTAuthentication. Validates the JWT (issuer/audience/signature using JWKS) and maps it to a Django user (creates/updates if needed), so DRF sees an authenticated user.

## THIRD : Authorization (the policy check)

- endoreg_db/authz/permissions.py::PolicyPermission
  - Gets the route name for the current view (resolver_match.url_name).
  - Looks up the required role in endoreg_db/authz/policy.py::REQUIRED_ROLES.If not listed, it falls back to DEFAULT_ROLE_BY_METHOD:
    - GET/HEAD/OPTIONS -> data:read
    - POST/PUT/PATCH/DELETE -> data:write
  - Reads the user’s roles from their Django Groups (synced from Keycloak).
  - Uses policy.satisfies() to allow “write ⇒ read” (having data:write also satisfies data:read; the reverse is not true).
- endoreg_db/authz/policy.py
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
- endoreg_db/utils/permissions.py::is_debug_mode()
  - Controls whether auth is bypassed in a “loose” debug config.
  - In our secure dev/prod settings, this is off, so PolicyPermission is enforced.