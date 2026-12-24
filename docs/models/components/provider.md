# Provider

## Example Usage

```typescript
import { Provider } from "dub/models/components";

let value: Provider = "stripe";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"stripe" | "shopify" | "custom" | Unrecognized<string>
```