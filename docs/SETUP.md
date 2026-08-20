# Setup Guide

## 1. Import the sanitized workflow
Import:

`workflows/facebook-comment-to-dm-ai-automation.sanitized.json`

The public export is intentionally disabled after import and contains placeholders for account-specific values.

## 2. Reconnect credentials
Configure your own:
- AI model provider credential
- Google Sheets OAuth credential
- Meta / Facebook Page access token

## 3. Configure Meta webhook verification
Replace `YOUR_META_VERIFY_TOKEN` in the verification IF condition with the same verify token configured in the Meta Developer App.

Use the n8n production webhook URL as the callback URL and subscribe to the Page feed/comment events required by the workflow.

## 4. Configure the Campaigns Google Sheet
Reconnect the Google Sheets Tool to a sheet containing:
- Campaign Name
- Post ID
- Trigger Keyword
- Resource Link

Replace `YOUR_GOOGLE_SHEET_ID` and the sheet selector placeholder in the sanitized workflow with your own campaign sheet.

## 5. Configure Facebook Graph API delivery
Replace `YOUR_META_PAGE_ACCESS_TOKEN` in both HTTP Request delivery nodes.

The two delivery actions are:
- private Messenger resource reply
- public reply under the Facebook comment

## 6. Activate and test
Run both:
- a positive resource-request comment
- an irrelevant / negative / non-resource comment

Expected results are documented in `TEST_RESULTS.md`.

## Security note
Never commit a real Meta access token, webhook verify token, OAuth credential ID, or private account identifier to a public GitHub repository.
