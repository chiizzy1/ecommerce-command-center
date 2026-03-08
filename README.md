# E-commerce Command Center

> All-in-one automation suite for e-commerce operations: order management, inventory alerts, multi-channel AI chatbots, and unified command center.

## 🎯 What This Solves

E-commerce founders juggle **dozens of daily tasks**: tracking orders, managing inventory, responding to customers across WhatsApp, Instagram, Facebook, and Twitter. This automation suite handles it all from one central hub.

## 📦 Workflows Included

### Core Shopify Automation

| Workflow                 | Trigger           | Output                                       |
| ------------------------ | ----------------- | -------------------------------------------- |
| **Order Notification**   | Shopify new order | Slack alert + Airtable log                   |
| **Inventory Alerts**     | Hourly schedule   | Low stock → Slack, Critical → Supplier email |
| **Customer Support Bot** | Webhook           | AI-classified response + escalation          |

### Multi-Channel Chatbots

| Platform               | Features                                     |
| ---------------------- | -------------------------------------------- |
| **WhatsApp**           | Business API, message extraction, AI replies |
| **Facebook Messenger** | Webhook verification, Graph API responses    |
| **Instagram DM**       | Meta API integration, product inquiries      |
| **Twitter/X DM**       | CRC challenge, API v2 replies                |

### Command Center

| Workflow          | Purpose                            |
| ----------------- | ---------------------------------- |
| **Daily Digest**  | 8 AM metrics summary + AI insights |
| **Unified Inbox** | Central router for all channels    |

## 🛠️ Setup

### 1. Import Workflows

Import all JSON files from `/workflows/` into your n8n instance.

### 2. Configure Credentials

See [config/credentials.md](config/credentials.md) for required credentials.

### 3. Set Up Airtable

Create base with tables defined in [config/airtable-schema.md](config/airtable-schema.md).

### 4. Configure Webhooks

Set up webhooks for each social platform (see [config/webhooks.md](config/webhooks.md)).

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                     CUSTOMER CHANNELS                        │
├───────────┬───────────┬───────────┬───────────┬─────────────┤
│  WhatsApp │  Facebook │ Instagram │  Twitter  │    Email    │
└─────┬─────┴─────┬─────┴─────┬─────┴─────┬─────┴──────┬──────┘
      │           │           │           │            │
      └───────────┴───────────┼───────────┴────────────┘
                              ▼
                    ┌─────────────────┐
                    │  Unified Inbox  │
                    └────────┬────────┘
                             ▼
                    ┌─────────────────┐
                    │ AI Support Bot  │───→ Human Escalation
                    └────────┬────────┘
                             ▼
                    ┌─────────────────┐
                    │  Shopify API    │
                    └────────┬────────┘
                             ▼
      ┌──────────────────────┼──────────────────────┐
      ▼                      ▼                      ▼
┌──────────┐          ┌──────────┐          ┌──────────┐
│  Slack   │          │ Airtable │          │  Email   │
└──────────┘          └──────────┘          └──────────┘
```

## 📁 Project Structure

```
ecommerce-command-center/
├── config/
│   ├── credentials.md      # Required credentials
│   ├── airtable-schema.md  # Database structure
│   └── webhooks.md         # Webhook setup instructions
├── demo/
│   └── sample-data.json    # Test data for demos
├── prompts/
│   └── ai-prompts.md       # AI prompts used in workflows
├── social/
│   ├── twitter-thread.md   # Launch thread
│   └── linkedin-post.md    # LinkedIn announcement
├── workflows/
│   ├── order-notification.json
│   ├── inventory-alerts.json
│   ├── customer-support-bot.json
│   ├── whatsapp-bot.json
│   ├── facebook-messenger-bot.json
│   ├── instagram-dm-bot.json
│   ├── twitter-dm-bot.json
│   ├── daily-digest.json
│   └── unified-inbox.json
└── README.md
```

## 🔑 Key Features

- **AI Intent Classification**: Automatically categorizes customer queries
- **VIP Order Detection**: Orders over $200 get priority treatment
- **Multi-threshold Alerts**: Low (≤10), Critical (≤3), Out of Stock
- **Automatic Escalation**: Complex issues routed to humans
- **Daily AI Insights**: Actionable recommendations from your data

## 📊 Metrics Tracked

- Order volume & revenue
- VIP order percentage
- Conversation volume by channel
- Escalation rate
- Inventory health

## 📄 License

MIT License - Use freely for your e-commerce business.

---

Built with ❤️ using n8n, Shopify, and OpenAI
