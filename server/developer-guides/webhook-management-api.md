---
description: Create, list, and delete BlueBubbles webhooks through the REST API
---

# Webhook Management API

These endpoints let you manage webhooks from a script instead of the BlueBubbles Server app. To manage them by hand, use the **API & Webhooks** page in the server app.

## Setup

The examples use only tools included with macOS. Run each step separately in Terminal, and keep using the same window for the rest of the guide.

1. Set your server URL, without a trailing slash:

   ```bash
   BLUEBUBBLES_URL="https://your-server.example.com"
   ```

2. Run this command, then type or paste your server password and press Return. Nothing is shown as you type:

   ```bash
   IFS= read -r -s BLUEBUBBLES_PASSWORD
   ```

3. URL-encode the password so that special characters are sent correctly:

   ```bash
   BLUEBUBBLES_PASSWORD_QUERY="$(printf '%s' "$BLUEBUBBLES_PASSWORD" | od -An -v -tx1 | tr -d ' \n' | sed 's/../%&/g')"
   ```

{% hint style="warning" %}
The password is sent in the request URL, and anyone who has it can control your server and read your messages. Use HTTPS, don't save the password in scripts, and don't share or log the full request URLs. Close the Terminal window when you're done to clear these variables.
{% endhint %}

## List webhooks

Use `GET /api/v1/webhook` to retrieve all configured webhooks:

```bash
curl --silent --show-error \
  "$BLUEBUBBLES_URL/api/v1/webhook?password=$BLUEBUBBLES_PASSWORD_QUERY"
```

A successful response contains an array of webhook records:

```json
{
  "status": 200,
  "message": "Successfully fetched webhooks!",
  "data": [
    {
      "id": 1,
      "url": "https://automation.example.com/bluebubbles",
      "events": [
        "new-message",
        "updated-message"
      ],
      "created": "2026-01-01T00:00:00.000Z"
    }
  ]
}
```

To retrieve one webhook, include its numeric `id`:

```bash
curl --silent --show-error \
  "$BLUEBUBBLES_URL/api/v1/webhook?password=$BLUEBUBBLES_PASSWORD_QUERY&id=1"
```

An `id` that does not exist currently returns `500`, not an empty list.

## Create a webhook

Use `POST /api/v1/webhook` with a JSON body containing:

* `url`: The full HTTP or HTTPS URL that will receive the events. Only use a receiver you control or trust, because events can include message contents and contact details. HTTPS is strongly recommended.
* `events`: A list of [event keys](#event-keys).

```bash
curl --silent --show-error \
  --request POST \
  --header "Content-Type: application/json" \
  --data '{
    "url": "https://automation.example.com/bluebubbles",
    "events": ["new-message", "updated-message"]
  }' \
  "$BLUEBUBBLES_URL/api/v1/webhook?password=$BLUEBUBBLES_PASSWORD_QUERY"
```

The response includes the webhook's generated `id`:

```json
{
  "status": 200,
  "message": "Successfully created webhook!",
  "data": {
    "id": 1,
    "url": "https://automation.example.com/bluebubbles",
    "events": [
      "new-message",
      "updated-message"
    ],
    "created": "2026-01-01T00:00:00.000Z"
  }
}
```

Webhook URLs are unique. Posting a URL that is already registered returns the existing webhook unchanged. To change its events or options, delete it and create it again.

### Security options

Server v1.9.11 and later also accept these optional boolean fields in the JSON body, and include them in webhook responses:

| Field | Default | Effect |
| --- | --- | --- |
| `blockPrivateAddresses` | `true` | Blocks delivery to localhost, your local network, and other non-public addresses |
| `requireHttps` | `false` | Rejects `http://` URLs |
| `followRedirects` | `false` | Follows redirects returned by the receiver |

To register a receiver on your own network, first enable **Allow API webhooks to reach local network addresses** on the **API & Webhooks** page. New API webhooks then default to `"blockPrivateAddresses": false`. This lets anyone with your server password point webhooks at devices on your network, so leave it off unless you need it.

### Event keys

| Key | Event |
| --- | --- |
| `*` | All events |
| `new-message` | New message |
| `updated-message` | Message updated (delivered, read, etc.) |
| `message-send-error` | Message failed to send |
| `scheduled-message-error` | Scheduled message failed |
| `group-name-change` | Group renamed |
| `group-icon-changed`, `group-icon-removed` | Group icon changed or removed |
| `participant-added`, `participant-removed`, `participant-left` | Group membership changed |
| `chat-read-status-changed` | Chat marked read or unread |
| `typing-indicator` | Typing started or stopped |
| `incoming-facetime`, `ft-call-status-changed` | FaceTime call received or changed |
| `new-findmy-location` | Find My location updated |
| `new-server` | Server URL changed |
| `server-update` | Server update available |
| `hello-world` | Server's API started (useful for testing) |

## Delete a webhook

Use `DELETE /api/v1/webhook/:id`. Replace the `1` in this example with the ID of the webhook to delete. This cannot be undone:

```bash
curl --silent --show-error \
  --request DELETE \
  "$BLUEBUBBLES_URL/api/v1/webhook/1?password=$BLUEBUBBLES_PASSWORD_QUERY"
```

A successful deletion returns:

```json
{
  "status": 200,
  "message": "Successfully deleted webhook!"
}
```

## Troubleshooting

* `400 Bad Request`: The `url` is invalid or blocked by the [security options](#security-options), or `events` contains an unknown key. The response's `error` field says which.
* `401 Unauthorized`: The password is missing or incorrect.
* `404 Not Found`: The webhook ID in a delete request does not exist.
* `429 Too Many Requests`: Too many incorrect passwords were sent. Wait for the number of seconds in the `Retry-After` response header, then try again.
