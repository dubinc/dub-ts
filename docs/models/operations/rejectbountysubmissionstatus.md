# RejectBountySubmissionStatus

The status of the submission

## Example Usage

```typescript
import { RejectBountySubmissionStatus } from "dub/models/operations";

let value: RejectBountySubmissionStatus = "draft";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"draft" | "submitted" | "approved" | "rejected" | "partiallyApproved" | Unrecognized<string>
```