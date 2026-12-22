---
description: Documentation for BlueBubbles REST API & Webhooks
---

# REST API & Webhooks

{% hint style="warning" %}
The REST API is currently only compatible with https Ngrok, Cloudflare, or Dynamic DNS connections with valid SSL certificates (when used in a Browser). We hope to add support for LocalTunnel in the near future. If you plan to use the REST API in a non-browser environment, it should work as expected.
{% endhint %}

{% hint style="warning" %}
The REST API requires server version 0.2.0 or greater, though we recommend you use the latest server as some methods in the documentation may not exist on older versions.\
\
Webhooks require server version 1.0.0 or greater.
{% endhint %}

## API Wrappers

* [https://git.elliotnash.org/elliotnash/blueify](https://git.elliotnash.org/elliotnash/blueify) (Java)

## Who's Using It?

{% embed url="https://www.textgpt.chat/" %}
ChatGPT Bot for iMessage (Paid | Closed Source)
{% endembed %}

If you've built something using the API or webhooks that you'd like to share, let us know on our Discord!

## API Documentation

{% embed url="https://documenter.getpostman.com/view/765844/UV5RnfwM" %}
Postman Collection with full documentation
{% endembed %}

## Authentication

Most requests require authentication. Simply add the query parameter `guid` (aliases include `password` & `token`) to the end of the request URL, with the server password as the value.

For example: `https://some-url.ngrok.io/api/v1/ping?guid=password`

## Response Format

JSON API responses use the following envelope. Fields marked `?` are only included when they apply:

```
{
    status: (int) Status Code,
    message: (String) Status Message,
    data?: (any),
    metadata?: (object)
}
```

Or in the case of an error:

```
{
    status: (int) Status Code,
    message: (String) Status Message,
    error: {
        type: (String) Error Type,
        message: (String) Error Message
    },
    data?: (any)
}
```

## Webhooks

When an event you subscribe to occurs, the server sends an HTTP `POST` request to your webhook URL with a JSON body:

```json
{
  "type": "event-name",
  "data": {}
}
```

* `type` is the event's [key](#event-keys).
* `data` depends on the event. It can be an object, array, string, or `null`, and may be missing. Check `type` before reading it.

To add a webhook, use the **API & Webhooks** page in the server app (see [Simple Web Server for Webhooks](simple-web-server-for-webhooks/README.md)) or the [Webhook Management API](webhook-management-api.md).

Failed deliveries are not retried. Respond quickly and do any slow work afterwards.

{% hint style="warning" %}
Webhooks can include message contents and contact details, so only send them to a receiver you control or trust, and use HTTPS outside your own network. Requests are not signed, so anyone who can reach your receiver can send it fake events. Don't expose it to the internet without its own protection.
{% endhint %}

### Payload examples

A new message. The exact fields vary by server version, macOS version, and message type:

```json
{
  "type": "new-message",
  "data": {
    "guid": "00000000-0000-0000-0000-000000000000",
    "text": "Hello!",
    "dateCreated": 1720000000000,
    "isFromMe": false,
    "attachments": [],
    "chats": [
      {
        "guid": "iMessage;-;<address>"
      }
    ]
  }
}
```

A typing indicator. These are not sent for group chats:

```json
{
  "type": "typing-indicator",
  "data": {
    "display": true,
    "guid": "iMessage;-;<address>"
  }
}
```

A server URL change:

```json
{
  "type": "new-server",
  "data": "https://example.com"
}
```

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

Subscribing to `*` also delivers events that can't be selected individually, such as `scheduled-message-created` and `imessage-aliases-removed`, so ignore any `type` you don't recognize.
