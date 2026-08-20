# Architecture Explanation

## Overview

The project is structured into five logical layers shown in the supplied architecture diagram:

1. **Facebook / Meta**
2. **Webhook & Validation in n8n**
3. **AI Decision Layer**
4. **Payload & Delivery**
5. **Outputs / Campaign Data**

The exact n8n workflow contains 16 nodes.

## 1. Facebook / Meta event source

A Facebook user comments on a Page campaign post. Meta forwards the webhook event to n8n.

The same webhook endpoint also handles Meta webhook verification traffic.

## 2. Webhook verification and event filtering

### Verification branch
`Facebook Comment Webhook → Validate Meta Webhook`

- Valid verification returns the supplied `hub.challenge` with HTTP 200.
- Invalid verification returns HTTP 403.

### Comment event branch
`Facebook Comment Webhook → Check New Comment Event`

Only new feed comments (`field=feed`, `item=comment`, `verb=add`) proceed into the automation.

`Confirm Webhook Receipt` acknowledges the event with `EVENT_RECEIVED`.

`Normalize Comment Payload` extracts the downstream fields.

`Allow External Commenter` prevents Page self-comments and empty comments from reaching the AI decision layer.

## 3. AI decision layer

`Campaign Intent Decision` receives the normalized Post ID, commenter name, and comment text.

It can call `Campaign Records Tool`, which reads the Campaigns Google Sheet.

The intent prompt requires the model to:
- match the correct campaign by Post ID,
- determine whether the comment genuinely requests the resource,
- generate Bengali DM and public-reply text only for a valid request,
- return no resource link for invalid requests.

`Structured Intent Output` enforces:

```json
{
  "isValid": true,
  "dmMessage": "...",
  "publicReply": "..."
}
```

`Validate Resource Intent` then makes the deterministic branch decision.

## 4. True branch - delivery

When `isValid = true`:

`Validate Resource Intent → Prepare Delivery Payload → Send Private Resource Reply → Send Public Comment Reply`

- The payload node maps comment/page IDs and generated messages.
- The private reply node sends the resource through Messenger using the comment ID as the recipient context.
- The public reply node posts under the original comment.

## 5. False branch - no delivery

When `isValid = false`, the False branch has no connected delivery action.

Therefore:
- no Messenger DM is sent,
- no public reply is posted.

This is visible in the supplied False Branch and Negative Test screenshots.

## 6. Campaigns Google Sheet

The sheet supplies four campaign fields:
- Campaign Name
- Post ID
- Trigger Keyword
- Resource Link

The AI decision layer reads this data; it does not create, update, or delete campaign rows.
