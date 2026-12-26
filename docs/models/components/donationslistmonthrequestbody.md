# DonationsListMonthRequestBody

## Example Usage

```typescript
import { DonationsListMonthRequestBody } from "@steamsets/client-ts/models/components";

let value: DonationsListMonthRequestBody = {
  month: "2026-12",
};
```

## Fields

| Field                                                      | Type                                                       | Required                                                   | Description                                                | Example                                                    |
| ---------------------------------------------------------- | ---------------------------------------------------------- | ---------------------------------------------------------- | ---------------------------------------------------------- | ---------------------------------------------------------- |
| `cursor`                                                   | *string*                                                   | :heavy_minus_sign:                                         | nextCursor of the page before. Empty for the newest page.  |                                                            |
| `limit`                                                    | *number*                                                   | :heavy_minus_sign:                                         | N/A                                                        |                                                            |
| `month`                                                    | *string*                                                   | :heavy_minus_sign:                                         | The month, as YYYY-MM in UTC. Empty for the current month. | 2026-12                                                    |