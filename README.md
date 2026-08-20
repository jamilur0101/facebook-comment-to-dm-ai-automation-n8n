# Facebook Comment-to-DM AI Automation with n8n

An end-to-end Facebook campaign automation built with **n8n**, **Meta/Facebook Webhooks**, **AI intent classification**, **Google Sheets**, **Structured Output**, and the **Facebook Graph API**.

The workflow listens for Facebook Page comment events, matches the comment to the correct campaign, uses AI only to determine whether the commenter is genuinely requesting the campaign resource, and then routes the result through deterministic n8n logic.

- **Valid request / True branch:** send the resource privately through Messenger DM, then post a short public reply under the comment.
- **Invalid request / False branch:** stop the delivery path; no DM is sent and no public reply is posted.

## Architecture

![Facebook Comment-to-DM AI Automation architecture](docs/architecture-diagram.png)

The architecture diagram is the project-provided final architecture and is kept unchanged in this repository.

For a workflow-level explanation, see [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md).

## Project links

- 🎬 **Demo video:** [Watch the workflow demonstration on Google Drive](https://drive.google.com/file/d/1wHIMFJfyuyVn1wgLIfwcs-zUzO7CKjMF/view?usp=sharing)
- 📁 **Project files:** [Open the project folder on Google Drive](https://drive.google.com/drive/folders/1LowaDJSJpcqA_JUSUlmyb5UlXd9JyMZq?usp=sharing)
- 📣 **Facebook Page campaign post:** [Open the campaign post](https://web.facebook.com/share/p/1L2MTt3FmM/)
- 📊 **Campaigns Google Sheet:** [Open the Google Sheet](https://docs.google.com/spreadsheets/d/146Skz6NHa7QDSAvgFCLJ2_FjmHFAx0dVsXy1Hi2lUI4/edit?usp=drive_link)

## What the workflow does

### 1. Meta webhook verification
- Receives both verification and comment-event traffic through the **Facebook Comment Webhook**.
- Checks Meta's `hub.mode` and `hub.verify_token` in **Validate Meta Webhook**.
- Returns `hub.challenge` with HTTP 200 for valid verification.
- Returns HTTP 403 for invalid verification.

### 2. Facebook comment-event filtering
- **Check New Comment Event** only continues processing when:
  - `field = feed`
  - `item = comment`
  - `verb = add`
- The webhook is acknowledged with `EVENT_RECEIVED`.
- **Normalize Comment Payload** extracts the normalized fields used downstream, including comment ID, post ID, page ID, commenter information, comment text, and timestamp.
- **Allow External Commenter** ignores Page self-comments and empty comments before AI processing.

### 3. AI campaign intent decision
- **Campaign Intent Decision** receives the Facebook Post ID, commenter name, and comment text.
- The connected **Campaign Records Tool** reads the campaign data from Google Sheets.
- Campaign matching is based on the incoming Post ID and the campaign record.
- The AI determines whether the comment is a genuine request for that campaign's resource.
- **Structured Intent Output** enforces exactly three fields:
  - `isValid`
  - `dmMessage`
  - `publicReply`

The model layer is intentionally documented generically because the underlying intent model can be replaced as requirements change.

### 4. True / False branch behavior

#### True Branch - Valid Resource Intent
When `output.isValid = true`:

1. **Prepare Delivery Payload** maps the comment ID, page ID, DM message, and public reply.
2. **Send Private Resource Reply** sends the resource link privately to the commenter through Messenger using the Facebook Graph API.
3. **Send Public Comment Reply** posts a short reply under the original Facebook comment confirming inbox delivery.

#### False Branch - Invalid Resource Intent
When `output.isValid = false`:

- The **Validate Resource Intent** False branch has **no connected delivery nodes**.
- No private resource DM is sent.
- No public reply is posted under the comment.

This behavior matches the supplied workflow and the negative test evidence.

## Campaign data source

The connected Google Sheet is used as a simple campaign database with these columns:

| Column | Purpose |
|---|---|
| Campaign Name | Human-readable campaign name |
| Post ID | Identifies the Facebook campaign post |
| Trigger Keyword | Keywords associated with valid resource intent |
| Resource Link | Exact link delivered to valid commenters |

![Campaigns Google Sheet](screenshots/google-sheet-campaigns.jpg)

## Workflow overview

![n8n workflow overview](screenshots/workflow-overview.jpg)

### Main workflow nodes

1. Facebook Comment Webhook
2. Validate Meta Webhook
3. Return Verification Challenge
4. Reject Invalid Verification
5. Check New Comment Event
6. Confirm Webhook Receipt
7. Normalize Comment Payload
8. Allow External Commenter
9. Campaign Intent Decision
10. AI Intent Model
11. Campaign Records Tool
12. Structured Intent Output
13. Validate Resource Intent
14. Prepare Delivery Payload
15. Send Private Resource Reply
16. Send Public Comment Reply

## True branch evidence

The supplied True Branch screenshot shows `isValid = true` with populated `dmMessage` and `publicReply` values.

![True Branch](screenshots/true-branch.jpg)

### Positive test

The positive execution continues through the delivery nodes after **Validate Resource Intent**.

![Positive Test](screenshots/positive-test.jpg)

### Public reply + private DM

The supplied Facebook evidence shows both the public reply under the comment and the resource delivered privately through Messenger.

![Post Reply and DM](screenshots/post-reply-and-dm.jpg)

## False branch evidence

The supplied False Branch screenshot shows `isValid = false` with empty `dmMessage` and `publicReply` values.

![False Branch](screenshots/false-branch.jpg)

### Negative test

The negative execution stops at the invalid intent path; the resource-delivery nodes are not executed.

![Negative Test](screenshots/negative-test.jpg)

## Campaign post

![Facebook Campaign Post](screenshots/campaign-post.jpg)

## Tech stack

- **n8n** - workflow orchestration
- **Meta / Facebook Webhooks** - verification and comment events
- **AI Agent / Intent Model** - comment intent classification and Bengali response generation
- **Google Sheets** - campaign records / resource mapping
- **Structured Output Parser** - predictable AI output schema
- **Facebook Graph API** - Messenger DM and public comment reply delivery
- **JavaScript / Code node** - webhook payload normalization
- **HTTP Request** - Facebook API delivery calls

## Repository structure

```text
facebook-comment-to-dm-ai-automation-n8n/
├── README.md
├── docs/
│   ├── ARCHITECTURE.md
│   ├── DEMO.md
│   ├── IMPLEMENTATION_NOTES.md
│   ├── SETUP.md
│   ├── TEST_RESULTS.md
│   └── architecture-diagram.png
├── screenshots/
│   ├── campaign-post.jpg
│   ├── false-branch.jpg
│   ├── google-sheet-campaigns.jpg
│   ├── negative-test.jpg
│   ├── positive-test.jpg
│   ├── post-reply-and-dm.jpg
│   ├── true-branch.jpg
│   └── workflow-overview.jpg
└── workflows/
    └── facebook-comment-to-dm-ai-automation.sanitized.json
```

## Setup

See [`docs/SETUP.md`](docs/SETUP.md) for the setup checklist and public-export placeholders.

## Public workflow sanitization

The public workflow JSON is sanitized before publishing. The following private or account-specific values are removed or replaced:

- Meta Page access token
- Meta webhook verify token
- n8n credential IDs / account labels
- n8n webhook ID
- n8n instance ID
- Google Sheet internal document selector inside the workflow export
- assignment/course tags

The public Google Sheet link above is included separately because it was explicitly supplied as a project resource.

## Important implementation notes

- AI is used for **language understanding and intent classification**, not for Facebook API execution.
- Structured output prevents downstream nodes from depending on free-form model text.
- A valid request must be tied to the matching campaign / Post ID; the prompt explicitly prevents using another campaign's resource.
- Invalid, unrelated, negative, abusive, ambiguous, or unmatched comments return `isValid = false` and empty delivery messages.
- The **False branch of Validate Resource Intent is intentionally unconnected** in the supplied implementation.

## Learning outcomes demonstrated

This project demonstrates hands-on work with:

- Meta webhook verification
- Facebook comment event handling
- webhook payload normalization
- AI intent classification
- Google Sheets as a lightweight campaign database
- Structured Output Parser usage
- True / False routing in n8n
- Messenger private reply delivery
- public Facebook comment replies
- positive and negative workflow testing
- secure public workflow sanitization
