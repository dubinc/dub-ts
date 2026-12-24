# Trigger

The type of trigger method: link click, QR scan, page view, deep link or direct attribution

## Example Usage

```typescript
import { Trigger } from "dub/models/components";

let value: Trigger = "link";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"qr" | "link" | "pageview" | "deeplink" | "direct" | Unrecognized<string>
```