# Test Results

## Positive Test - True Branch

### Input behavior
A user posts a comment that clearly requests the campaign resource.

### Expected decision
- `isValid = true`
- `dmMessage` contains the exact campaign resource link
- `publicReply` confirms inbox delivery without exposing the resource link publicly

### Expected execution
`Validate Resource Intent → Prepare Delivery Payload → Send Private Resource Reply → Send Public Comment Reply`

### Evidence
- `screenshots/true-branch.jpg`
- `screenshots/positive-test.jpg`
- `screenshots/post-reply-and-dm.jpg`

The supplied evidence shows both the public comment reply and the Messenger DM.

---

## Negative Test - False Branch

### Input behavior
A user posts an irrelevant, negative, abusive, ambiguous, or otherwise invalid comment that does not represent a genuine resource request.

### Expected decision
- `isValid = false`
- `dmMessage = ""`
- `publicReply = ""`

### Expected execution
The workflow reaches the False branch of `Validate Resource Intent` and stops the resource-delivery path.

### Expected external result
- No Messenger DM
- No public comment reply

### Evidence
- `screenshots/false-branch.jpg`
- `screenshots/negative-test.jpg`

The supplied negative test shows the downstream delivery nodes were not executed.
