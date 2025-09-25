## Keycloak setup for EndoregDb + LX-Annotate

KEYCLOAK_URL= **https://keycloak.endo-reg.net**

### Step 01

Realm: **EndoregDb**

why:
  - isolate users/roles/clients for this project.
how:
  - Log in to ${KEYCLOAK_URL} as admin
  - Top-left realm dropdown : “Create realm”
  - Name: EndoregDb → Create
  - Make sure you stay in realm “EndoregDb” (not “master”) for all steps.

### Step 02

Realm Roles
why: 
    -backend authorization policy checks these.
how:
  - Realm roles → “Create role” → Name: data:read → Save
  - Realm roles → “Create role” → Name: data:write → Save
note: Policy uses rule “write ⇒ read” (write grants read).

────────────────────────────────────────────────────────────────────────────────────
3) Groups (recommended)
#### why:
     assign roles once to a group; add users to groups later.
#### how:
  - Groups → “Create group” → Name: Readers → Save
  - Groups → “Create group” → Name: Editors → Save
  - Readers → Role mappings → “Assign role” (Realm roles tab) → select data:read → Assign
  - Editors → Role mappings → “Assign role” → select data:write → Assign

────────────────────────────────────────────────────────────────────────────────────
4) Users (example test users)
#### why:
     validate read vs write access quickly.
#### how:
 - Users → “Add user” → Username: one → Create
    Users → one → Credentials → Set password (Temporary: OFF) → Save
    Users → one → Groups → “Join” → Readers   (or Role mappings → assign data:read)
 - Users → “Add user” → Username: two → Create
    Users → two → Credentials → Set password (Temporary: OFF) → Save
    Users → two → Groups → “Join” → Editors   (or Role mappings → assign data:write)

────────────────────────────────────────────────────────────────────────────────────
5) Backend Client (Django session login)
#### why:
    browser login via /oidc/authenticate with server-side session.
#### how:
  - Clients → “Create client”
    Client ID: endoregdb-api
    (OIDC) → Next
    Client authentication: ON      # Confidential client
    Standard flow: ON
    Direct access grants: OFF      # optional
    Valid redirect URIs:           http://127.0.0.1:8000/oidc/callback/
    Post-logout redirect URIs:     http://127.0.0.1:8000/
    Web origins:                   http://127.0.0.1:8000
    Save
    - Clients → endoregdb-api → Credentials → copy the “Client secret”
    - Keep default token signing algorithm RS256.

────────────────────────────────────────────────────────────────────────────────────
6) Frontend SPA Client (Vue + keycloak-js + PKCE)
#### why:
   token-based SPA auth without double login; PKCE for public clients.
#### how:
  - Clients → “Create client”
    Client ID: lxannotate-spa
   (OIDC) → Next
   Client authentication: OFF     # Public client
   Standard flow: ON
   PKCE: Required (S256)          # if visible in your Keycloak version
   Valid redirect URIs:           http://127.0.0.1:8000/*
   Post-logout redirect URIs:     http://127.0.0.1:8000/
   Web origins:                   http://127.0.0.1:8000
   Save

────────────────────────────────────────────────────────────────────────────────────
7) Protocol Mapper “roles” (add to BOTH clients)
#### why:
    put realm roles in a simple `roles` claim (ID/Access/UserInfo).
#### how:
 - Clients → <client> → Mappers (or Client scopes → Mappers)
 - Add mapper → By configuration → “User Realm Role”
   Name: realm-roles
   Token Claim Name: roles
   Add to ID token: ON
   Add to access token: ON
   Add to userinfo: ON
   Multivalued: ON
   Claim JSON Type: String
   Save
  note: Backend also supports realm_access.roles; this mapper makes “roles” uniform.

────────────────────────────────────────────────────────────────────────────────────
8) Quick Verify (optional)
#### how:
  - Users → one → Impersonate → (opens Account app)
  - Inspect ID/Access token → confirm roles: ["data:read"]
  - Users → two → Impersonate → confirm roles: ["data:write"]
────────────────────────────────────────────────────────────────────────────────────
9) Values to copy into apps
#### Backend (Django endoreg-db):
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

#### Frontend (.env or .env.local):
  VITE_KEYCLOAK_URL=https://keycloak.endo-reg.net
  VITE_KEYCLOAK_REALM=EndoregDb
  VITE_KEYCLOAK_CLIENT_ID=lxannotate-spa
  VITE_API_BASE_URL=/api
  VITE_API_TIMEOUT=30000


