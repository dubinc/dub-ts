# SourceType

Whether your program or the partner sent the message.

## Example Usage

```typescript
import { SourceType } from "dub/models/components";

let value: SourceType = "program";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"program" | "partner" | Unrecognized<string>
```