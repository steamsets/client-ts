# TrafficListed

## Example Usage

```typescript
import { TrafficListed } from "@steamsets/client-ts/models/components";

let value: TrafficListed = {
  rows: [
    {
      ips: 793288,
      kind: "ip",
      network: "<value>",
      reason: "edge",
      requests: 617824,
      target: "167.148.117.0/24",
      userAgent: "<value>",
    },
  ],
  total: 471764,
};
```

## Fields

| Field                                                                        | Type                                                                         | Required                                                                     | Description                                                                  |
| ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| `rows`                                                                       | [components.TrafficListedRow](../../models/components/trafficlistedrow.md)[] | :heavy_check_mark:                                                           | The 5 busiest                                                                |
| `total`                                                                      | *number*                                                                     | :heavy_check_mark:                                                           | Every target on the challenge list now                                       |