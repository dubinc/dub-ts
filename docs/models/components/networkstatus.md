# NetworkStatus

The partner's network status on Dub.

## Example Usage

```typescript
import { NetworkStatus } from "dub/models/components";

let value: NetworkStatus = "draft";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"draft" | "submitted" | "approved" | "rejected" | "trusted" | "banned" | Unrecognized<string>
```