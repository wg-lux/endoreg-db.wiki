## How to integrate django/bbackend end point with keycloak
This guide explains how to protect a **single backend API endpoint** for example  (`/api/videos/`) using Keycloak. When the endpoint is accessed in a browser, 
the user is first redirected to Keycloak login. After successful login, they are redirected back to the same endpoint.
For frontend and backend togetehr integration, modification are required
## Follow these steps to set up Keycloak before integrating with your Django app.

## 1. Create a Realm

1. Go to **Keycloak Admin Console**
2. Click the **realm dropdown** (top-left) → click **Create Realm**
3. Set:
   - **Name**: `myproject` (or any name)
4. Click **Create**
---

## 2. Create a Client

1. Go to **Clients** → click **Create Client**
2. Set:
   - **Client ID**: `django-backend`
   - **Client Type**: `OpenID Connect`
3. Click **Next**
4. Set:
   - **Valid Redirect URIs**:  
     `http://localhost:8000/login/callback/` *(or your domain)*
   - **Web Origins**:  
     Leave blank or add your domain (e.g., `http://localhost:8000`)
5. Click **Save**
7. Go to the **Credentials** tab:
   - Copy the **Client Secret**

---
## 3. Create a User

1. Go to **Users** → click **Add User**
2. Set:
   - **Username**: e.g., `testuser`
3. Click **Save**
4. Go to the **Credentials** tab:
   - Set a password (e.g., `password123`)
   - Set **Temporary** to `OFF`
   - Click **Set Password**

---
## 4. (Optional) Assign Roles or Groups

1. Go to **Roles** → click **Add Role**
2. Create roles like `admin`, `user`, etc.
3. Assign roles to users as needed
Note: needed for further works
---
## 5. Update Django `settings.py`

## In django

Step 1: Paste the following configuration into your Django settings:

```python
KEYCLOAK_SERVER_URL = "" (replace it with your actual url)
KEYCLOAK_REALM = "" (replace it with your actual realm)
KEYCLOAK_CLIENT_ID = "" (replace it with your actual client id)
KEYCLOAK_CLIENT_SECRET = ""

and also set the rest frame work
```
For Example:
```python

from keycloak import KeycloakOpenID

KEYCLOAK_SERVER_URL = "https://keycloak.endo-reg.net"
KEYCLOAK_REALM = "myproject"
KEYCLOAK_CLIENT_ID = "django-backend"
KEYCLOAK_CLIENT_SECRET = ""
KEYCLOAK_OPENID_CONFIG_URL = f"{KEYCLOAK_SERVER_URL}/realms/{KEYCLOAK_REALM}/.well-known/openid-configuration"

keycloak_openid = KeycloakOpenID(
    server_url=KEYCLOAK_SERVER_URL,
    client_id=KEYCLOAK_CLIENT_ID,
    realm_name=KEYCLOAK_REALM,
    client_secret_key=KEYCLOAK_CLIENT_SECRET,
    verify=True
)
```
- It uses Django’s session-based login system (like when a user logs in via browser and a session is stored in a cookie).
- DRF looks at the session cookie (usually sessionid), and:
    - If found thn fetches the user from request.user
    - If not found then treats request as unauthenticated
- Moreover,
- DRF will block all requests unless request.user.is_authenticated == True
- It returns HTTP 403 Forbidden for anonymous users
```python

REST_FRAMEWORK = {
    'DEFAULT_AUTHENTICATION_CLASSES': (
        'rest_framework.authentication.SessionAuthentication',
    ),
 
    'DEFAULT_PERMISSION_CLASSES': (
        'rest_framework.permissions.IsAuthenticated',
    ),
}
```

##  Step 2: Create Custom Middleware
File: `endo_ai/keycloak_middleware.py`

This middleware intercepts requests to protected routes and enforces authentication using a Keycloak token. If no valid token is found, the user is redirected to the `/login/` route.

###  Code with Explanation

# endo_ai/keycloak_middleware.py
```python
from django.shortcuts import redirect
from django.utils.deprecation import MiddlewareMixin
from keycloak import KeycloakOpenID
from jwt import ExpiredSignatureError, DecodeError
from django.conf import settings
```


- This is a custom Django middleware that intercepts requests before they reach the views.
- It validates Keycloak access tokens and injects a mock Django user based on Keycloak user info.
- A mock Django user object created from Keycloak token's userinfo.
    Why?
    - In this example,  Users are managed in Keycloak, not in Django’s database.
    - But Django expects a `request.user` object.
    - So we create a lightweight in-memory user using Keycloak user data.
    - This is for demo purposes and should be expanded and modified for production.

```python
class KeycloakUser:

    def __init__(self, user_info):
        self.__dict__.update(user_info)
        self.is_authenticated = True
        self.is_active = True
        self.is_anonymous = False
        self.is_staff = False
        self.is_superuser = False

    def get_username(self):
        return getattr(self, "preferred_username", "keycloak-user")

    def __str__(self):
        return self.get_username()
```
- Middleware to protect specific routes using Keycloak access token.
- What it does:
    - Checks if the path starts with `/api/videos/`
    - Extracts a token (Authorization header or session)
    - Validates the token with Keycloak
    - Injects a mock user into `request.user`
    - If token is missing/invalid → redirects to `/login/`
    
```python
class KeycloakMiddleware(MiddlewareMixin):
  
    def process_request(self, request):
        # Apply middleware only on specific protected path
        if not request.path.startswith("/api/videos/"):
            return  # Skip middleware for other routes

        # Extract token from Authorization header or session
        token = self._extract_token(request)

        if not token:
            return redirect("/login/")  # No token found

        try:
            # Initialize Keycloak client
            keycloak_openid = KeycloakOpenID(
                server_url=settings.KEYCLOAK_SERVER_URL,
                client_id=settings.KEYCLOAK_CLIENT_ID,
                realm_name=settings.KEYCLOAK_REALM,
                client_secret_key=settings.KEYCLOAK_CLIENT_SECRET,
                verify=True,  # Set to False if using self-signed certs
            )

            # Validate token and get user info
            user_info = keycloak_openid.userinfo(token)

            if not user_info or "preferred_username" not in user_info:
                return redirect("/login/")

            # Inject mock user into request
            request.user = KeycloakUser(user_info)

        except (ExpiredSignatureError, DecodeError):
            return redirect("/login/")  # Token expired or invalid

        except Exception as e:
            print(f"[Keycloak Middleware] Unexpected error: {e}")
            return redirect("/login/")
```

- Extract token from Authorization header or session.
    - Priority: Bearer token from header (used by API clients)
    - Fallback: Session token (used by browser login flow)

```python
    def _extract_token(self, request):
        auth_header = request.headers.get("Authorization", "")
        if auth_header.startswith("Bearer "):
            return auth_header.split(" ")[1]
        return request.session.get("access_token")
```
`Note:` The mock user used in this demo is not a real Django user. In a production setup, you should use a real user from the database. The system should check if the Keycloak user exists in the Django user table — if not, create it.

## Step 3. Keycloak Integration Views in Django

This file contains the **views that handle Keycloak login flow** in a Django backend.

It works together with middleware to protect a specific API endpoint (`/api/videos/`) using Keycloak authentication. When a user accesses the protected endpoint, they are redirected through the login flow defined here.

---

## File: `endoreg_db_production/endoreg_db/views/views.py` (Keycloak Integration Views)

###  Why this file is used

This file handles:
1. Redirecting the user to Keycloak for login (`/login/`)
2. Handling the redirect back from Keycloak with a code (`/login/callback/`)
3. Exchanging the code for an access token and saving it in session
4. Serving the protected API view (`/api/videos/`)
5. A simple public view (`/`)
### In addition to this:-
```python
request.session["access_token"] = token_data["access_token"]
request.session["refresh_token"] = token_data["refresh_token"]`, 
```
- This code saves the user's access and refresh tokens (received from Keycloak) into the Django session so they can be used for future authenticated requests.
### Meaning of Each Token
| Token          | Meaning                                                                                           |
|----------------|---------------------------------------------------------------------------------------------------|
| `access_token` | A short-lived token (usually valid for minutes) that proves the user is authenticated and allows access to protected APIs. |
| `refresh_token`| A longer-lived token used to get a new access token when the old one expires — without forcing the user to log in again.     |

```python
class VideoView(APIView):
    permission_classes = [IsAuthenticated] #This uses DRF permissions to ensure request.user.is_authenticated == True.

    def get(self, request):
        """
        We already inject a mock user in the middleware, so this will pass if the middleware succeeded.
        Returns a message including the Keycloak username.
        """
        username = getattr(request.user, 'preferred_username', 'Unknown')
        return Response({"message": f"🎥 Hello, {username}. You are viewing protected videos!"})


def keycloak_login(request):

    """
    - This gets triggered when middleware redirects to /login/.
    """
    redirect_uri = request.build_absolute_uri('/login/callback/')
    print("Redirect URI:", redirect_uri)
    auth_url = f"{settings.KEYCLOAK_SERVER_URL}/realms/{settings.KEYCLOAK_REALM}/protocol/openid-connect/auth"

    #OAuth2 Authorization Code Flow
    params = {
        "client_id": settings.KEYCLOAK_CLIENT_ID,
        "response_type": "code",
        "scope": "openid",
        "redirect_uri": redirect_uri,
    }
    # Redirect user to Keycloak login page.
    return redirect(f"{auth_url}?{urlencode(params)}")


import json
from django.http import HttpResponse

from django.http import HttpResponse, HttpResponseRedirect
import json

def keycloak_callback(request):

    #User lands here after login (Keycloak redirects here with code).
    code = request.GET.get("code")
    if not code:
        return HttpResponse(" No authorization code provided.", status=400)

    # Exchanges the code for an access_token.
    token_url = f"{settings.KEYCLOAK_SERVER_URL}/realms/{settings.KEYCLOAK_REALM}/protocol/openid-connect/token"
    redirect_uri = request.build_absolute_uri('/login/callback/')

    data = {
        "grant_type": "authorization_code",
        "code": code,
        "client_id": settings.KEYCLOAK_CLIENT_ID,
        "client_secret": settings.KEYCLOAK_CLIENT_SECRET,
        "redirect_uri": redirect_uri,
    }

    try:
        response = requests.post(token_url, data=data)

        print("Token Response Status:", response.status_code)
        print(" Token Response Body:", response.text)

        if response.status_code != 200:
            return HttpResponse(
                f"<h2> Token exchange failed</h2><pre>{response.text}</pre>",
                status=500
            )

        token_data = response.json()

        if "access_token" not in token_data:
            return HttpResponse(" Access token missing in response.", status=500)

        #  Stores the token in Django session. Middleware will use this on the next request.
        request.session["access_token"] = token_data["access_token"]
        request.session["refresh_token"] = token_data["refresh_token"]
        print("Refresh Token:", request.session.get("refresh_token"))

        return redirect("/api/videos/")

    except Exception as e:
        return HttpResponse(f" Exception during token exchange: {str(e)}", status=500)


def public_home(request):
    return HttpResponse("just for demo - This is a public home page — no login required.")

```
##  Step 5: endoreg_db_production/endoreg_db/urls.py
- `/login/` sends user to Keycloak login page
- `/login/callback/`  where Keycloak sends the user after login
```python
path('', public_home, name='public_home'),
path('api/videos/', VideoView.as_view(), name='video_list'),
path('login/', keycloak_login, name='keycloak_login'),
path('login/callback/', keycloak_callback, name='keycloak_callback'),
```
## Full Auth Flow with Keycloak + Vue.js + Django
- Use Keycloak to authenticate the user from the frontend, and have the frontend store the access token (usually in memory or secure localStorage).
- Then, send the token as Authorization: Bearer <token> header in each request to your Django backend API.
- Django backend validates the token using Keycloak, and serves protected data.
- Using `Pinia`, it centrally manage the authentication state, storing both `access and refresh tokens` after login.

