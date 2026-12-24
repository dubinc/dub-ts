# Status

The status of the partner's enrollment in the program.

## Example Usage

```typescript
import { Status } from "dub/models/components";

let value: Status = "deactivated";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"pending" | "approved" | "rejected" | "invited" | "declined" | "deactivated" | "banned" | "archived" | Unrecognized<string>
```