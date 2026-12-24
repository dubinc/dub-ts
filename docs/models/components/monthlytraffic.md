# MonthlyTraffic

The partner's monthly traffic.

## Example Usage

```typescript
import { MonthlyTraffic } from "dub/models/components";

let value: MonthlyTraffic = "OneHundredThousandPlus";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"ZeroToOneThousand" | "OneThousandToTenThousand" | "TenThousandToFiftyThousand" | "FiftyThousandToOneHundredThousand" | "OneHundredThousandPlus" | Unrecognized<string>
```