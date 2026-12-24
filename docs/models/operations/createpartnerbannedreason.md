# CreatePartnerBannedReason

If the partner was banned from the program, this is the reason for the ban.

## Example Usage

```typescript
import { CreatePartnerBannedReason } from "dub/models/operations";

let value: CreatePartnerBannedReason = "fake_traffic";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"tos_violation" | "inappropriate_content" | "fake_traffic" | "fraud" | "spam" | "brand_abuse" | Unrecognized<string>
```