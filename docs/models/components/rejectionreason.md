# RejectionReason

Preset reason when the application was rejected.

## Example Usage

```typescript
import { RejectionReason } from "dub/models/components";

let value: RejectionReason = "notTheRightFit";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"needsMoreDetail" | "doesNotMeetRequirements" | "notTheRightFit" | "other" | Unrecognized<string>
```