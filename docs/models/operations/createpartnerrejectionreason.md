# CreatePartnerRejectionReason

Preset reason when the application was rejected.

## Example Usage

```typescript
import { CreatePartnerRejectionReason } from "dub/models/operations";

let value: CreatePartnerRejectionReason = "doesNotMeetRequirements";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"needsMoreDetail" | "doesNotMeetRequirements" | "notTheRightFit" | "other" | Unrecognized<string>
```