# Airtable Schema

Create an Airtable base with the following tables:

---

## 📦 Orders Table

**Table Name**: `Orders`

| Field Name       | Field Type    | Description           |
| ---------------- | ------------- | --------------------- |
| Order ID         | Text          | Shopify order number  |
| Customer Name    | Text          | Full name             |
| Customer Email   | Email         | Customer email        |
| Total Price      | Currency      | Order total           |
| VIP              | Single Select | "Yes" / "No"          |
| Items            | Long Text     | Order line items      |
| Shipping Address | Long Text     | Full shipping address |
| Created          | Created Time  | Auto-populated        |

---

## 💬 Conversations Table

**Table Name**: `Conversations`

| Field Name       | Field Type    | Description                                                                      |
| ---------------- | ------------- | -------------------------------------------------------------------------------- |
| Session ID       | Text          | Unique conversation identifier                                                   |
| Channel          | Single Select | WhatsApp, Facebook, Instagram, Twitter, Email                                    |
| Customer ID      | Text          | Platform-specific customer ID                                                    |
| Customer Name    | Text          | Customer name if available                                                       |
| Customer Message | Long Text     | Original message                                                                 |
| Bot Response     | Long Text     | AI-generated response                                                            |
| Intent           | Single Select | ORDER_STATUS, RETURN_REQUEST, PRODUCT_QUESTION, COMPLAINT, GENERAL, HUMAN_NEEDED |
| Escalated        | Single Select | "Yes" / "No"                                                                     |
| Timestamp        | Created Time  | Auto-populated                                                                   |

---

## 📊 Inventory Alerts Table

**Table Name**: `Inventory Alerts`

| Field Name    | Field Type    | Description                 |
| ------------- | ------------- | --------------------------- |
| Product ID    | Text          | Shopify product ID          |
| Product Title | Text          | Product name                |
| Variant ID    | Text          | Shopify variant ID          |
| Variant Title | Text          | Variant name                |
| SKU           | Text          | Product SKU                 |
| Quantity      | Number        | Current stock level         |
| Status        | Single Select | low, critical, out_of_stock |
| Price         | Currency      | Variant price               |
| Product URL   | URL           | Link to Shopify admin       |
| Detected At   | Created Time  | Auto-populated              |

---

## 📬 Unified Inbox Table

**Table Name**: `Unified Inbox`

| Field Name    | Field Type    | Description                                                                |
| ------------- | ------------- | -------------------------------------------------------------------------- |
| Session ID    | Text          | Unique identifier                                                          |
| Channel       | Single Select | WhatsApp, Facebook Messenger, Instagram DM, Twitter/X DM, Email, Live Chat |
| Priority      | Single Select | high, medium, low                                                          |
| Customer ID   | Text          | Platform-specific ID                                                       |
| Customer Name | Text          | Name if available                                                          |
| Message       | Long Text     | Original message                                                           |
| Response      | Long Text     | Bot response                                                               |
| Intent        | Single Select | Classified intent                                                          |
| Escalated     | Single Select | "Yes" / "No"                                                               |
| Received At   | Date/Time     | When message was received                                                  |
| Responded At  | Date/Time     | When response was sent                                                     |

---

## 🔗 Views (Recommended)

### Conversations

- **All Conversations**: Default view, sorted by timestamp desc
- **Escalations**: Filter where Escalated = "Yes"
- **By Channel**: Grouped by Channel field

### Inventory Alerts

- **Critical Items**: Filter where Status = "critical" OR Status = "out_of_stock"
- **Today's Alerts**: Filter where Detected At is today

### Unified Inbox

- **Unresolved**: Filter where Escalated = "Yes"
- **By Priority**: Grouped by Priority field
