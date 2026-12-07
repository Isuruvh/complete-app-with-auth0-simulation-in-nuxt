# Auth0 + Nuxt 4 Login Showcase

A small Nuxt 4 app that signs users in with Auth0 using [`@auth0/auth0-nuxt`](https://github.com/auth0/auth0-nuxt). Use it to test these login paths through Auth0 Universal Login:

- **Windows Live / Microsoft Account** social login
- **Okta Workforce** enterprise SSO
- **Sign-up** of a new Auth0 database user
- **Auth0 Database** login and SSO (username and password)

## How it works

- `LoginButton` (`app/components/LoginButton.vue`) links to `/auth/login`. The module redirects to Auth0 Universal Login.
- After sign-in, Auth0 returns to `/auth/callback`, and the module stores an encrypted session cookie.
- `UserProfile` (`app/components/UserProfile.vue`) shows the signed-in user and a logout button (`/auth/logout`).
- Logout also ends the Auth0 session, so the next login asks for credentials again.

Module routes: `/auth/login`, `/auth/callback`, `/auth/logout`, `/auth/profile`.

Auth0 settings come from `runtimeConfig.auth0` in `nuxt.config.ts`. `NUXT_AUTH0_*` environment variables override those values.

## Prerequisites

- Node.js LTS and npm
- An Auth0 tenant (the free plan works)
- Optional, for social login: a Microsoft account and access to the Azure portal
- Optional, for enterprise SSO: an Okta Developer or Workforce org where you can create an app integration

## 1. Create the Auth0 application

1. In the Auth0 Dashboard, go to **Applications > Applications > Create Application**.
2. Choose **Regular Web Applications**.
3. Open **Settings** and set:
   - **Allowed Callback URLs:** `http://localhost:3000/auth/callback`
   - **Allowed Logout URLs:** `http://localhost:3000`
4. Select **Save Changes**, then copy the **Domain**, **Client ID**, and **Client Secret**.

## 2. Configure environment variables

Create a `.env` file in the project root. It is listed in `.gitignore`, so secrets stay out of git.

```bash
NUXT_AUTH0_DOMAIN=your-tenant.us.auth0.com
NUXT_AUTH0_CLIENT_ID=your-client-id
NUXT_AUTH0_CLIENT_SECRET=your-client-secret
NUXT_AUTH0_SESSION_SECRET=replace-with-a-random-string
NUXT_AUTH0_APP_BASE_URL=http://localhost:3000
```

- `NUXT_AUTH0_DOMAIN` is your Auth0 domain, without `https://`.
- Generate the session secret with: `node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"`

Install and start the app:

```bash
npm install
npm run dev
```

Open `http://localhost:3000` and select **Log In**. Restart the dev server after changing `.env`.

## 3. Test: sign up and log in with an Auth0 database user

The default **Username-Password-Authentication** database connection handles this case.

**Setup**

1. Go to **Authentication > Database > Username-Password-Authentication**.
2. Open the **Applications** tab and enable your application.
3. Keep **Disable Sign Ups** off. This lets users create accounts from the login page.

**Sign up**

1. Select **Log In** in the app.
2. On the Universal Login page, select **Sign up**.
3. Enter an email and password, then submit. If email verification is enabled, verify the address first.
4. You return to the app and the profile card shows the new user's email.

**Log in with the database user**

1. Select **Logout** in the app.
2. Select **Log In**, then enter the same email and password.

You can also create users manually in **User Management > Users**.

## 4. Test: Auth0 Database SSO

Auth0 keeps a session on your tenant's Universal Login. Any other application on the same tenant that uses the same database connection signs the user in without a password prompt.

1. Create a second **Regular Web Application** in Auth0 and enable the same database connection for it.
2. Run it on another port, or point it at another URL, and sign in to this app first.
3. Open the second app and select its login. It should sign you in without asking for credentials.
4. Log out of this app, then try the second app again. It should ask for credentials.

## 5. Test: Windows Live / Microsoft Account social login

Auth0 calls this connection **Microsoft Account** (strategy name `windowslive`). The Azure app and Auth0 connection already exist, so no code changes are needed. You only enable the connection for this app.

1. In the Auth0 Dashboard, go to **Authentication > Social** and open the existing **Microsoft Account** connection.
2. Open its **Applications** tab and turn on your application.

**Test**

1. Select **Log In** in the app.
2. On the Universal Login page, choose the Microsoft option.
3. Sign in with a Microsoft account allowed by the existing Azure app.
4. You return to the app, and the profile card shows that account's details.

## 6. Test: Okta enterprise SSO

This test uses an Okta OIDC web app as the identity provider. Auth0 Universal Login hands users off to Okta.

**Okta app integration**

1. In the Okta Admin Console, go to **Applications > Applications > Create App Integration**.
2. Choose **OIDC - OpenID Connect**, then **Web Application**.
3. Set **Sign-in redirect URIs** to `https://YOUR_AUTH0_DOMAIN/login/callback`.
4. Save and copy the **Client ID** and **Client secret**, plus your Okta domain.
5. Under **Assignments**, assign a test user to the app.

**Auth0 enterprise connection**

1. Go to **Authentication > Enterprise > Okta** and choose **Okta Workforce**.
2. Enter the Okta domain, Client ID, and Client Secret.
3. Under **Home Realm Discovery**, add the email domain of your Okta test user. Users with that domain are routed to Okta.
4. Open the connection's **Applications** tab and enable your app.

**Test**

1. Select **Log In** in the app.
2. Enter the Okta test user's email, or choose the Okta option on the Universal Login page.
3. Sign in on the Okta page. You return to the app with the Okta user's profile.

## Troubleshooting

| Symptom | Fix |
| --- | --- |
| `Auth0 configuration error: ... is required` | A `NUXT_AUTH0_*` value is missing from `.env`. Fill it in and restart `npm run dev`. |
| Callback page shows `Callback URL mismatch` | Add `http://localhost:3000/auth/callback` to **Allowed Callback URLs**. |
| Connection does not appear on login | Enable the connection on the application under **Applications** in the Auth0 Dashboard. |
| Okta shows `redirect_uri mismatch` | Set the Okta sign-in redirect URI to `https://YOUR_AUTH0_DOMAIN/login/callback`. |
| Social login fails with an Azure error | Check that the Microsoft Account connection's client ID and secret are still valid, and that the Azure app's redirect URI is `https://YOUR_AUTH0_DOMAIN/login/callback`. |

## Production

Build and preview the production output:

```bash
npm run build
npm run preview
```

For a deployed app, set `NUXT_AUTH0_APP_BASE_URL` to your public URL, and add that URL and `/auth/callback` to the Auth0 application's allowed URLs. See the [Nuxt deployment docs](https://nuxt.com/docs/getting-started/deployment).
