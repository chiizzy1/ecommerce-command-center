# Webhook Configuration

## n8n Webhook Base URL

Your n8n instance URL. Set as environment variable:

```bash
N8N_WEBHOOK_BASE_URL=https://your-n8n-instance.com
```

---

## Shopify Webhooks

**Automatic**: The Shopify Trigger node automatically registers webhooks when activated.

**Topics Used**:

- `orders/create` - New order notifications

**Manual Setup** (if needed):

1. Shopify Admin → Settings → Notifications → Webhooks
2. Create webhook with your n8n webhook URL

---

## WhatsApp Business Webhook

**Setup in Meta Developer Portal**:

1. Go to [developers.facebook.com](https://developers.facebook.com)
2. Select your app → WhatsApp → Configuration
3. Webhook URL: `https://your-n8n.com/webhook/whatsapp`
4. Verify Token: (set in n8n credential)
5. Subscribed Fields: `messages`

---

## Facebook Messenger Webhook

**Setup in Meta Developer Portal**:

1. Go to [developers.facebook.com](https://developers.facebook.com)
2. Select your app → Messenger → Settings
3. Webhooks → Edit Callback URL
4. Callback URL: `https://your-n8n.com/webhook/facebook`
5. Verify Token: Choose any secure string
6. Subscription Fields: `messages`, `messaging_postbacks`

**Page Subscription**:

- Subscribe your Facebook Page to the webhook

---

## Instagram DM Webhook

**Setup in Meta Developer Portal**:

1. Same app as Facebook Messenger
2. Add Instagram product to your app
3. Link Instagram Business Account
4. Webhook URL: `https://your-n8n.com/webhook/instagram`
5. Subscription Fields: `messages`

---

## Twitter/X Webhook

**Account Activity API Setup**:

1. Apply for Twitter Developer Account with Elevated access
2. Create a project and app
3. Enable Account Activity API
4. Register webhook URL: `https://your-n8n.com/webhook/twitter`
5. Subscribe your account to the webhook

**CRC Challenge**:
The workflow handles CRC automatically using `TWITTER_CONSUMER_SECRET` env var.

---

## Internal Webhooks

These are called internally by other workflows:

| Path                      | Purpose        | Called By                      |
| ------------------------- | -------------- | ------------------------------ |
| `/webhook/customer-query` | AI Support Bot | All social bots, Unified Inbox |
| `/webhook/inbox`          | Unified Inbox  | External systems               |

---

## Testing Webhooks

Use these tools to test webhook delivery:

- **Webhook.site**: Get a temporary URL to inspect payloads
- **ngrok**: Expose local n8n for development
- **n8n Test Webhook**: Use the test URL in n8n while developing
