# Implementation Notes

## AI role

AI is used only where language understanding is useful: classifying the Facebook comment's resource intent and generating the Bengali DM/public-reply text for valid requests.

Webhook handling, filtering, branch routing, payload preparation, and Facebook Graph API requests are deterministic automation logic.

## Campaign matching

The intent instructions require matching the incoming Facebook Post ID to the correct campaign record. The prompt supports both a full `PAGE_ID_POST_ID` form and a final Post ID form, preferring the full-ID match when both exist.

## Structured output

The AI output is constrained to:
- `isValid` (boolean)
- `dmMessage` (string)
- `publicReply` (string)

For invalid intent, both message fields are required to be empty strings.

## Delivery ordering

On the True branch, the workflow sends the private resource reply first and then posts the public comment reply.

## False branch behavior

The final `Validate Resource Intent` False branch is unconnected. The workflow therefore does not reply publicly and does not send the resource privately for invalid intent.

## Additional filtering

`Allow External Commenter` also blocks Page self-comments and empty comments before the intent model is called.

## Model flexibility

The repository documentation does not lock the implementation to a specific model name. The intent-model layer can be changed if cost, availability, latency, or quality requirements change.
