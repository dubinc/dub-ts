# UpdateCommissionType

The type of commission. Can be `click`, `lead`, `sale`, `referral`, or `custom`.

## Example Usage

```typescript
import { UpdateCommissionType } from "dub/models/operations";

let value: UpdateCommissionType = "sale";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"click" | "lead" | "sale" | "referral" | "custom" | Unrecognized<string>
```