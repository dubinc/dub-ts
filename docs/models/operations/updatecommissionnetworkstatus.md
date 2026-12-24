# UpdateCommissionNetworkStatus

The partner's network status on Dub.

## Example Usage

```typescript
import { UpdateCommissionNetworkStatus } from "dub/models/operations";

let value: UpdateCommissionNetworkStatus = "rejected";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"draft" | "submitted" | "approved" | "rejected" | "trusted" | "banned" | Unrecognized<string>
```