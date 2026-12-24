# ProgramApplicationSubmittedEventStatus

The status of the partner's enrollment in the program.

## Example Usage

```typescript
import { ProgramApplicationSubmittedEventStatus } from "dub/models/components";

let value: ProgramApplicationSubmittedEventStatus = "rejected";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"pending" | "approved" | "rejected" | "invited" | "declined" | "deactivated" | "banned" | "archived" | Unrecognized<string>
```