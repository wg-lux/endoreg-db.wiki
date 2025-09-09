# How to Create a New Account for Keycloak + Nextcloud 

## Step 1: Create User in Keycloak

1. Log in to the **Keycloak Admin Console** as an admin.
2. Select the realm: **Endoreg master**.
3. Go to **Users** → click **Add user**.
4. Under **General**, fill out the form:
   - `Username` should **match exactly** with the one you’ll use in Nextcloud.
   - Fill in Email, First Name, Last Name as needed.
5. Under **Required User Actions**, select:
   -  `Update Password`
   -  `Verify Email`
   -  `if anyother needed`
6. Click **Save**.
7. Go to the **Credentials** tab:
   - Set a password for the user.
   - Make sure the **Temporary** option is set according to your needs.
8. Optionally:
   - Add the user to specific **groups** under the **Groups** tab.
   - Assign roles or attributes as required.

---

##  Step 2: Create the Same User in Nextcloud

1. Log in to **Nextcloud** as an admin.
2. Click the profile icon (top right) → **Users**.
3. Click **“+ New Account”** to add an account.
4. Fill out the form:
   - `Username` and `Email` must match the Keycloak account.
   - Set any group assignments or quotas if needed.
5. Click **Save**.

---

## Final Note

- The user can now log in to **Nextcloud using Keycloak**.
- Once confirmed working, you can add the user to appropriate communication groups or teams.

