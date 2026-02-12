# Cloudflare Access Demo Portal

Minimal static site for demoing **Cloudflare Access** path-level protection with deep links. No index page, no frameworks, no build step — just HTML files served by Cloudflare Pages.

## Repository layout

```
public/
  customer-acme/report.html
  customer-globo/briefing.html
```

## Deploy to Cloudflare Pages

1. Go to **Cloudflare Dashboard → Workers & Pages → Create → Pages → Connect to Git**.
2. Select this repository.
3. Configure the build:
   - **Build command:** *(leave blank — no build step)*
   - **Build output directory:** `public`
4. Click **Save and Deploy**.
5. (Optional) Add a custom domain, e.g. `portal.example.com`, under **Custom domains** in the Pages project settings.

Once deployed, the pages are reachable at:

```
https://portal.example.com/customer-acme/report.html
https://portal.example.com/customer-globo/briefing.html
```

(Replace `portal.example.com` with your actual Pages domain or `<project>.pages.dev`.)

## Cloudflare Zero Trust Access setup

All steps are in the **Cloudflare Zero Trust dashboard** (https://one.dash.cloudflare.com).

### 1. Enable One-time PIN identity provider

**Settings → Authentication → Login methods** → add **One-time PIN**.
This lets any user authenticate with just their email address and a code — no SSO required.

### 2. Create Access Applications

Create two **Self-hosted** applications:

| Application name | Domain | Path |
|---|---|---|
| ACME Portal | `portal.example.com` | `/customer-acme/*` |
| Globo Portal | `portal.example.com` | `/customer-globo/*` |

### 3. Add Allow policies

For each application, add a policy:

- **Action:** Allow
- **Include rule:** Emails — list the email addresses authorised for that customer.

Example:

| Application | Allowed emails |
|---|---|
| ACME Portal | `alice@acme.com`, `bob@acme.com` |
| Globo Portal | `carol@globo.com` |

### 4. Session duration

Each Access Application has a **Session Duration** setting (default 24 hours). When the session expires — or the user clears cookies / opens a new incognito window — they must re-authenticate via OTP.

## Demo script (for leadership)

1. Open an **incognito / private** browser window.
2. Paste the deep link, e.g. `https://portal.example.com/customer-acme/report.html`.
3. Cloudflare Access intercepts the request and shows the login screen.
4. Enter an **authorised email** (e.g. `alice@acme.com`) → receive OTP → enter code.
5. The private customer page loads.
6. Now try with an **unauthorised email** → Access blocks the request.
7. Close the incognito window (session is gone). Re-open and paste the link — the login screen appears again, proving the session was destroyed.
