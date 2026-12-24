# Code

The error code.

## Example Usage

```typescript
import { Code } from "dub/models/components";

let value: Code = "bad_request";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"bad_request" | "unauthorized" | "forbidden" | "exceeded_limit" | "not_found" | "conflict" | "invite_pending" | "invite_expired" | "unprocessable_entity" | "rate_limit_exceeded" | "internal_server_error" | "service_unavailable" | Unrecognized<string>
```