# ResponseBodyPaymentProcessor

The payment processor via which the sale was made.

## Example Usage

```typescript
import { ResponseBodyPaymentProcessor } from "dub/models/operations";

let value: ResponseBodyPaymentProcessor = "apple";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"stripe" | "shopify" | "polar" | "paddle" | "apple" | "revenuecat" | "lemonsqueezy" | "dub" | "custom" | Unrecognized<string>
```