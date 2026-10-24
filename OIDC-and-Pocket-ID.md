# Pocket ID & OpenID Connect (OIDC) Single Sign-On Guide

HomeLab Cert Manager supports **OpenID Connect (OIDC)** and is tested with modern identity providers such as **[Pocket ID](https://pocket-id.org/)**, **Authentik**, **Keycloak**, and **Authelia**.

This allows you to sign in with **Passkeys (FIDO2 / WebAuthn, Touch ID, Face ID, YubiKey)** or central directory credentials.

---

## 1. Identity Provider Setup

Register HomeLab Cert Manager as an OpenID Connect client in your identity provider (e.g. Pocket ID):

- **Application Name:** `HomeLab Cert Manager`
- **Client Type:** `Confidential` (or `Public` with PKCE)
- **Redirect / Callback URI:**
  ```text
  https://<YOUR-CERT-MANAGER-HOST>:8443/auth/oidc/callback
  ```
- **Allowed Scopes:** `openid`, `profile`, `email`
- Note down your **Issuer URL**, **Client ID**, and **Client Secret**.

---

## 2. Configuration Options

You can configure OIDC using either the Web UI or Docker environment variables.

### Option A: Web UI Configuration (Settings Tab)
1. Navigate to **Settings** > **Pocket ID / OIDC Authentication** tab.
2. Toggle **Enable Pocket ID / OIDC Single Sign-On** to ON.
3. Fill in:
   - **OIDC Issuer URL:** The base URL of your identity provider (e.g., `https://pocket-id.homelab.local`).
   - **Client ID:** The registered client ID.
   - **Client Secret:** The generated client secret (use the eye icon to verify input).
   - **Redirect URL (Optional):** Explicit callback URL override if running behind a complex reverse proxy.
4. Click **Save OIDC Settings**.

![Pocket ID and OIDC Authentication Settings](https://raw.githubusercontent.com/cbrosius/homelab_cert_manager/main/static/screenshots/12_settings_oidc_auth_dark.png)

### Option B: Docker Environment Variables
You can also supply settings directly via your container environment (`docker-compose.yml` or CLI):

| Variable | Description | Example |
| :--- | :--- | :--- |
| `OIDC_ENABLED` | Set to `true` to activate OIDC | `true` |
| `OIDC_ISSUER_URL` | Base URL of your OIDC IdP | `https://pocket-id.homelab.local` |
| `OIDC_CLIENT_ID` | Registered Client ID | `homelab-cert-manager` |
| `OIDC_CLIENT_SECRET` | Client Secret | `secret123` |
| `OIDC_REDIRECT_URL` | Optional callback URL override | `https://certs.homelab.local:8443/auth/oidc/callback` |

---

## 3. Automatic Internal Root CA Trust (Solving the Chicken-and-Egg Issue)

In many self-hosted homelabs, the OIDC identity provider (such as Pocket ID) is itself secured by an SSL certificate issued by HomeLab Cert Manager.

Normally, this creates a **chicken-and-egg problem**: the certificate manager's internal Go HTTP client would reject connections to `https://pocket-id.homelab.local` because the local Root CA is not part of the standard container trust store.

**HomeLab Cert Manager automatically solves this:**
- The internal OIDC authentication client automatically detects and loads your local Root CA (`data/root-cert/HomeLab_Root_CA.pem`).
- It dynamically appends your HomeLab Root CA to its runtime TLS trust pool.
- You do **not** need to manually mount custom CA files or run `update-ca-certificates` inside the container!

---

## 4. Emergency Local Admin Fallback

What happens if your OIDC provider is down, or its certificate expired and you need HomeLab Cert Manager to renew it?

HomeLab Cert Manager provides a built-in recovery mechanism:
- On the `/login` screen, a discreet link labeled **"Sign in with local admin account"** is always available.
- Clicking this reveals the standard username and password fields.
- You can always log in locally with your administrator credentials to troubleshoot, recreate certificates, or update OIDC settings.
