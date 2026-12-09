# SuperBot for Slack — Slack App Directory Submission Packet

> Complete submission kit for the **Slack App Directory** (`api.slack.com/apps`).
> Production OAuth & Slash Command routes live in `superbot-website/src/app/api/integrations/slack/**`.
> One-click import manifest: `superbot-slack/manifest.json`.

---

## 1. Quick 1-Click App Creation (Manifest Import)

1. Go to `https://api.slack.com/apps` → **Create New App** → **From a manifest**.
2. Choose your development Slack workspace.
3. Paste the contents of [`superbot-slack/manifest.json`](./manifest.json) and click **Create**.
4. From **Basic Information → App Credentials**, copy into your production runtime environment (Coolify — never commit to Git):
   - `SLACK_CLIENT_ID`
   - `SLACK_CLIENT_SECRET`
   - `SLACK_SIGNING_SECRET`
5. Under **Manage Distribution**, enable **Activate Public Distribution** once all checklist items pass.

---

## 2. Production URLs & Scopes

| Setting | Value |
| --- | --- |
| **Install / Connect URL** | `https://superbotapp.ai/api/integrations/slack/connect` |
| **OAuth v2 Redirect URL** | `https://superbotapp.ai/api/integrations/slack/callback` |
| **Slash Command Request URL** | `https://superbotapp.ai/api/integrations/slack/commands` |
| **Slash Command** | `/superbot` (`status` \| `help`) |
| **Homepage URL** | `https://superbotapp.ai` |
| **Support URL** | `https://superbotapp.ai/support` |
| **Support Email** | `support@superbotapp.ai` |
| **Privacy Policy** | `https://superbotapp.ai/legal/privacy` |

### Bot Token Scopes (Minimal & Justified for Directory Review)
- `chat:write` — Post real-time lead capture and human-escalation alerts from SuperBot into the merchant's selected Slack channel.
- `commands` — Register the `/superbot` slash command (`/superbot status`, `/superbot help`).
- `incoming-webhook` — Let the installing team pick their exact destination alert channel right inside Slack's OAuth consent screen.

---

## 3. Listing Copy (Slack App Directory)

### Short Description (<= 140 chars)
Get instant Slack alerts for AI chat leads & human escalations, and check live SuperBot workspace stats with `/superbot`.

### Long Description
**SuperBot** is an AI customer-support and lead-capture agent trained on your own website, docs, and store policies. It answers visitors 24/7 in 35+ languages and hands off smoothly whenever a human is needed.

**What you can do with SuperBot for Slack:**
- **Real-Time Escalation & Lead Alerts:** Post new leads (`lead.captured`), form submissions (`form.submitted`), and human handoffs (`conversation.escalated`) straight into your chosen Slack channel.
- **Instant Status Checks (`/superbot status`):** Run `/superbot status` from any channel to view your workspace connection status, 30-day real conversation count, and one-click links to your live inbox and settings.
- **Built-In Command Help (`/superbot help`):** Run `/superbot help` anytime for available commands and direct links to your SuperBot dashboard.
- **Zero Per-Seat Fees:** Connect your entire team's Slack workspace without paying extra per Slack user or per support seat.

### Pricing
- **Free:** \$0/month — 200 conversations/month, no credit card required, Slack integration included.
- **Starter:** \$25/month (\$20/month billed yearly) — 2,000 conversations/month, unlimited seats & sites.
- **Pro:** \$60/month (\$48/month billed yearly) — Unlimited conversations, unlimited seats & sites.
- Full pricing: `https://superbotapp.ai/pricing`

---

## 4. Reviewer Test Steps

1. Sign in to a SuperBot workspace at `https://superbotapp.ai/login` (free account, no card required).
2. Navigate to `https://superbotapp.ai/dashboard/integrations` and click **Connect** on **Slack** (or visit `https://superbotapp.ai/api/integrations/slack/connect`).
3. On Slack's OAuth v2 screen, choose a channel for notifications and click **Allow**.
4. Verify clean redirect back to `https://superbotapp.ai/dashboard/integrations?connected=slack` and confirm Slack appears as **Active**.
5. Click **Test** on the Slack card; confirm `auth.test` succeeds.
6. In Slack, run `/superbot help` — verify an ephemeral response with command usage and live workspace links.
7. In Slack, run `/superbot status` — verify an ephemeral response showing your connected workspace name, Active status, 30-day conversation count, and live links to Dashboard, Inbox, and Slack Settings.
8. Click **Disconnect** in SuperBot to verify clean removal.

---

## 5. Security & Slack App Directory Compliance Checklist

- [x] **Request Signature Verification:** `POST /api/integrations/slack/commands` validates `X-Slack-Signature` (`v0` HMAC-SHA256 with `crypto.timingSafeEqual`) against the raw body before parsing.
- [x] **Replay Protection:** Rejects requests with `X-Slack-Request-Timestamp` older than 5 minutes (300 seconds) with HTTP `401`.
- [x] **Body Size Cap:** Enforces a strict 256 KB body cap (`413 Payload Too Large`).
- [x] **OAuth CSRF Protection:** Uses an HMAC-SHA256 signed state cookie (`HttpOnly`, `Secure`, `SameSite=Lax`) + single-use SHA-256 database token bound to actor and workspace.
- [x] **Encrypted Token Storage:** Bot tokens and incoming webhook URLs are encrypted at rest with AES-256-GCM and never returned to browser clients.
- [x] **Ephemeral Slash Command Replies:** `/superbot status` and `/superbot help` respond ephemerally so workspace metadata is never broadcast unintentionally to public channels.
- [x] **Minimal Scopes:** Requests only `chat:write`, `commands`, and `incoming-webhook` — zero channel history, user email, or file read scopes.
