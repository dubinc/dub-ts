# BulkUpdateCommissionsCommissionsStatus

The current status of the commission.

## Example Usage

```typescript
import { BulkUpdateCommissionsCommissionsStatus } from "dub/models/operations";

let value: BulkUpdateCommissionsCommissionsStatus = "refunded";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"pending" | "processed" | "paid" | "refunded" | "duplicate" | "fraud" | "canceled" | "hold" | Unrecognized<string>
```