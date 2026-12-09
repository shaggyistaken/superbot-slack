# SuperBot for Slack

Official Slack App manifest, setup walkthrough, and reviewer screenshots for **SuperBot AI** (`https://superbotapp.ai`).

## Screenshots & Walkthrough

### 1. Real-Time Lead & Human Escalation Alerts in Slack
![SuperBot Slack Alerts](./screenshots/slack-alerts.png)

### 2. Live Workspace Status via `/superbot status` and `/superbot help`
![SuperBot Slash Command](./screenshots/slack-slash-command.png)

## Setup & OAuth Install Flow
1. Sign in to SuperBot at `https://superbotapp.ai/login` (or create a free account at `https://superbotapp.ai/signup`).
2. Go to **Dashboard → Integrations** (`https://superbotapp.ai/dashboard/integrations`) and click **Connect** on **Slack** (or open `https://superbotapp.ai/api/integrations/slack/connect`).
3. Choose the Slack channel for lead & escalation alerts on Slack's OAuth consent screen and click **Allow**.
4. Confirm redirect back to `https://superbotapp.ai/dashboard/integrations?connected=slack` showing **Slack Active**.
5. Run `/superbot help` or `/superbot status` in any Slack channel to receive an ephemeral workspace status summary with live dashboard links.
6. Disconnect anytime from **Dashboard → Integrations → Slack → Disconnect**.

## Support & Policies
- Website: https://superbotapp.ai
- Support: https://superbotapp.ai/support (`support@superbotapp.ai`)
- Privacy Policy: https://superbotapp.ai/legal/privacy
- Terms of Service: https://superbotapp.ai/legal/terms
