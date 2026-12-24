# ListPartnersStatus

The status of the partner's enrollment in the program.

## Example Usage

```typescript
import { ListPartnersStatus } from "dub/models/operations";

let value: ListPartnersStatus = "declined";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"pending" | "approved" | "rejected" | "invited" | "declined" | "deactivated" | "banned" | "archived" | Unrecognized<string>
```