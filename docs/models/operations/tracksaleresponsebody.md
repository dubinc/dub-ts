# TrackSaleResponseBody

A sale was tracked. `customer` and `sale` can be `null` when an invoice ID or idempotency key is repeated.

## Example Usage

```typescript
import { TrackSaleResponseBody } from "dub/models/operations";

let value: TrackSaleResponseBody = {
  eventName: "<value>",
  customer: null,
  sale: {
    amount: 321.43,
    currency: "Libyan Dinar",
    paymentProcessor: "<value>",
    invoiceId: "<id>",
    metadata: {},
  },
};
```

## Fields

| Field                                                                        | Type                                                                         | Required                                                                     | Description                                                                  |
| ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| `eventName`                                                                  | *string*                                                                     | :heavy_check_mark:                                                           | N/A                                                                          |
| `customer`                                                                   | [operations.TrackSaleCustomer](../../models/operations/tracksalecustomer.md) | :heavy_check_mark:                                                           | N/A                                                                          |
| `sale`                                                                       | [operations.TrackSaleSale](../../models/operations/tracksalesale.md)         | :heavy_check_mark:                                                           | N/A                                                                          |