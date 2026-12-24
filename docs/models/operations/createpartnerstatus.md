# CreatePartnerStatus

The status of the partner's enrollment in the program.

## Example Usage

```typescript
import { CreatePartnerStatus } from "dub/models/operations";

let value: CreatePartnerStatus = "deactivated";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"pending" | "approved" | "rejected" | "invited" | "declined" | "deactivated" | "banned" | "archived" | Unrecognized<string>
```