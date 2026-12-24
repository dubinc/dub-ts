# ListCommissionsType

The type of commission. Can be `click`, `lead`, `sale`, `referral`, or `custom`.

## Example Usage

```typescript
import { ListCommissionsType } from "dub/models/operations";

let value: ListCommissionsType = "sale";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"click" | "lead" | "sale" | "referral" | "custom" | Unrecognized<string>
```