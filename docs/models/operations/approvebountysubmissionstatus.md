# ApproveBountySubmissionStatus

The status of the submission

## Example Usage

```typescript
import { ApproveBountySubmissionStatus } from "dub/models/operations";

let value: ApproveBountySubmissionStatus = "partiallyApproved";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"draft" | "submitted" | "approved" | "rejected" | "partiallyApproved" | Unrecognized<string>
```