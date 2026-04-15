# OutreachPilot — Chrome Extension

**AI-powered social selling extension for LinkedIn, Twitter/X, and Reddit.**

OutreachPilot detects buying signals across social platforms and helps you engage with prospects at the right moment. The extension connects your social accounts to the OutreachPilot platform so you can monitor signals, send messages, and book meetings — all from your browser.

- [Privacy Policy](#privacy-policy)
- [Permissions Explained](#permissions-explained)
- [Contact & Support](#contact--support)

---

## Privacy Policy

**Last updated: April 15, 2026**

### What This Extension Does

OutreachPilot connects your social media accounts (LinkedIn, Reddit, and Twitter/X) to your OutreachPilot workspace. It enables the platform to:

- Detect buying signals and intent on social platforms
- Send outreach messages and engagement on your behalf
- Execute actions you approve (connection requests, replies, DMs)
- Display an in-page widget for quick actions while browsing social platforms

All actions are initiated by you through the OutreachPilot dashboard or by approving AI-generated suggestions.

### Data We Collect

| Data | Purpose | Storage |
|------|---------|---------|
| **Session cookies** | When you click "Connect," the extension reads your platform session cookie (e.g., LinkedIn's `li_at`, Twitter's `ct0`/`auth_token`, Reddit's `reddit_session`). This is transmitted once to our server to authenticate API requests on your behalf. | Encrypted at rest in our database with row-level security. Never stored in the extension itself. |
| **Link token** | A temporary, cryptographically random token (256-bit) that identifies your workspace during the connection flow. | Stored locally in extension storage. Expires after 24 hours. |
| **Workspace info** | Your organization name and platform configuration. | Stored locally in extension storage for UI personalization only. |
| **Page context** | On social platform pages, the extension reads limited page context (e.g., profile names, post content) to power signal detection and enable the in-page action widget. | Processed in real-time. Not stored or transmitted unless you initiate an action. |

### Data We Do NOT Collect

- We do **not** collect your passwords.
- We do **not** track your general browsing history or activity outside of supported platforms.
- We do **not** collect analytics, telemetry, or usage metrics from the extension.
- We do **not** sell, share, or transfer any data to third parties.
- We do **not** run any background data collection — the extension only activates on supported platform pages.

### How We Use Your Data

Session cookies are used exclusively to authenticate API requests to LinkedIn, Reddit, and Twitter/X on your behalf. Examples include:

- Sending connection requests or follow-up messages
- Posting replies to detected buying signals
- Reading message threads for inbox sync
- Scanning posts and profiles for signal detection

All of these actions are either directly initiated by you or explicitly approved by you before execution.

### Data Storage & Security

- Session credentials are **encrypted at rest** in our database with row-level security (each workspace can only access its own data).
- Link tokens are **cryptographically generated** (256-bit) and **expire after 24 hours**.
- All data transmission uses **HTTPS/TLS encryption**.
- The extension stores only **non-sensitive identifiers** locally (workspace name, connection status, UI preferences).
- Our infrastructure runs on **Vercel** (serverless functions) and **Supabase** (PostgreSQL with RLS).

---

## Permissions Explained

| Permission | Why It's Needed |
|-----------|----------------|
| `cookies` | Read session cookies to detect if you are logged into LinkedIn, Reddit, or Twitter/X, and to authenticate actions on your behalf. |
| `storage` | Store your workspace link token, connection status, and UI preferences locally in the extension. |
| `tabs` | Open platform login pages when you need to sign in, and navigate to the OutreachPilot setup page after installation. |
| `alarms` | Schedule periodic checks for queued actions and keep the extension's connection status up to date. |
| `scripting` | Inject the in-page action widget on supported social platforms so you can take actions without leaving the page. |
| `webRequest` | Monitor network requests on supported platforms to detect page navigation and ensure the widget updates correctly. |

### Host Permissions

The extension only has access to these specific domains:

| Domain | Purpose |
|--------|---------|
| `*.linkedin.com` | Signal detection, profile reading, message sending, connection requests |
| `*.reddit.com` | Signal detection, post monitoring, comment/reply actions |
| `*.twitter.com` / `*.x.com` | Signal detection, tweet monitoring, reply/DM actions |
| `*.useoutreachpilot.com` | Communication between the extension and the OutreachPilot platform |

The extension has **no access** to any other websites or domains.

### Content Scripts

The extension injects scripts on supported platforms for two purposes:

1. **Dashboard connector** (`useoutreachpilot.com` only) — Enables secure communication between the web dashboard and the extension for account linking and configuration.
2. **Platform widget** (LinkedIn, Twitter/X, Reddit) — Displays an action widget on social platform pages for quick signal engagement. Also reads limited page context for signal detection.

---

## Your Rights

- **Disconnect anytime** — Click "Disconnect" in the extension popup or remove the account in your OutreachPilot dashboard settings.
- **Delete your data** — Contact us at [support@useoutreachpilot.com](mailto:support@useoutreachpilot.com) to request full data deletion.
- **Uninstall** — Removing the extension immediately stops all data collection and widget injection. Existing server-side connections remain active until manually disconnected in your dashboard.

---

## Contact & Support

Questions about this policy, the extension, or your data?

- **Email:** [support@useoutreachpilot.com](mailto:support@useoutreachpilot.com)
- **Website:** [useoutreachpilot.com](https://useoutreachpilot.com)

---

*© 2026 OutreachPilot. All rights reserved.*
