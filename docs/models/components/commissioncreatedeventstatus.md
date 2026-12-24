# CommissionCreatedEventStatus

The current status of the commission.

## Example Usage

```typescript
import { CommissionCreatedEventStatus } from "dub/models/components";

let value: CommissionCreatedEventStatus = "refunded";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"pending" | "processed" | "paid" | "refunded" | "duplicate" | "fraud" | "canceled" | "hold" | Unrecognized<string>
```