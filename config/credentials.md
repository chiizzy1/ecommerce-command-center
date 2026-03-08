# Required Credentials

## Core Services

### Shopify API

- **Credential Type**: `shopifyApi`
- **Required Scopes**: `read_orders`, `read_products`, `read_inventory`
- **Setup**: Shopify Admin → Apps → Develop apps → Create app

```
Store URL: yourstore.myshopify.com
API Key: shpat_xxxxxxxxxxxxx
API Secret: xxxxxxxxxxxxx
```

### Slack Bot

- **Credential Type**: `slackApi`
- **Required Scopes**: `chat:write`, `channels:read`
- **Setup**: [api.slack.com/apps](https://api.slack.com/apps) → Create New App

**Required Channels:**

- `#orders` - New order notifications
- `#inventory-alerts` - Stock alerts
- `#support-escalations` - Escalated conversations
- `#daily-digest` - Daily reports

### Airtable Token

- **Credential Type**: `airtableTokenApi`
- **Setup**: [airtable.com/create/tokens](https://airtable.com/create/tokens)
- **Scopes**: `data.records:read`, `data.records:write`

### OpenAI API

- **Credential Type**: `openAiApi`
- **Model Used**: `gpt-4o-mini`
- **Setup**: [platform.openai.com/api-keys](https://platform.openai.com/api-keys)

---

## Social Media Platforms

### WhatsApp Business API

- **Credential Type**: `whatsAppApi` / `whatsAppTriggerApi`
- **Setup**: [developers.facebook.com](https://developers.facebook.com) → Create App → WhatsApp
- **Requirements**: Meta Business Account, Verified Business

### Facebook Messenger

- **Credential Type**: `facebookGraphApi`
- **Setup**: Meta Developer Portal → Messenger Product
- **Required Permissions**: `pages_messaging`, `pages_manage_metadata`

### Instagram DM

- **Credential Type**: `facebookGraphApi` (same as Facebook)
- **Setup**: Link Instagram Business Account to Facebook Page
- **Required Permission**: `instagram_manage_messages`

### Twitter/X API

- **Credential Type**: `twitterOAuth1Api`
- **Setup**: [developer.twitter.com](https://developer.twitter.com)
- **Required Access**: Elevated access for DMs
- **Environment Variable**: `TWITTER_CONSUMER_SECRET`

---

## Email (Optional)

### Gmail OAuth2

- **Credential Type**: `gmailOAuth2`
- **Used For**: Supplier emails for critical inventory
- **Setup**: Google Cloud Console → OAuth credentials

---

## Environment Variables

Set these in your n8n instance:

```bash
N8N_WEBHOOK_BASE_URL=https://your-n8n-instance.com
TWITTER_CONSUMER_SECRET=your_twitter_secret
```

## Credential IDs

Replace these placeholders in all workflow JSON files:

| Placeholder               | Description                         |
| ------------------------- | ----------------------------------- |
| `SHOPIFY_CREDENTIAL_ID`   | Your Shopify API credential         |
| `SLACK_CREDENTIAL_ID`     | Your Slack Bot credential           |
| `AIRTABLE_CREDENTIAL_ID`  | Your Airtable Token credential      |
| `OPENAI_CREDENTIAL_ID`    | Your OpenAI API credential          |
| `WHATSAPP_CREDENTIAL_ID`  | Your WhatsApp Business credential   |
| `FACEBOOK_CREDENTIAL_ID`  | Your Facebook Page Token credential |
| `INSTAGRAM_CREDENTIAL_ID` | Your Instagram Graph API credential |
| `TWITTER_CREDENTIAL_ID`   | Your Twitter OAuth credential       |
| `GMAIL_CREDENTIAL_ID`     | Your Gmail OAuth2 credential        |
