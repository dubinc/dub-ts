# CommissionCreatedEventType

The type of commission. Can be `click`, `lead`, `sale`, `referral`, or `custom`.

## Example Usage

```typescript
import { CommissionCreatedEventType } from "dub/models/components";

let value: CommissionCreatedEventType = "lead";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"click" | "lead" | "sale" | "referral" | "custom" | Unrecognized<string>
```