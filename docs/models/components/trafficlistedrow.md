# TrafficListedRow

## Example Usage

```typescript
import { TrafficListedRow } from "@steamsets/client-ts/models/components";

let value: TrafficListedRow = {
  ips: 140886,
  kind: "range",
  network: "<value>",
  reason: "edge",
  requests: 790616,
  target: "167.148.117.0/24",
  userAgent: "<value>",
};
```

## Fields

| Field                                                                                  | Type                                                                                   | Required                                                                               | Description                                                                            | Example                                                                                |
| -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| `ips`                                                                                  | *number*                                                                               | :heavy_check_mark:                                                                     | N/A                                                                                    |                                                                                        |
| `kind`                                                                                 | [components.TrafficListedRowKind](../../models/components/trafficlistedrowkind.md)     | :heavy_check_mark:                                                                     | N/A                                                                                    |                                                                                        |
| `network`                                                                              | *string*                                                                               | :heavy_check_mark:                                                                     | N/A                                                                                    |                                                                                        |
| `reason`                                                                               | [components.TrafficListedRowReason](../../models/components/trafficlistedrowreason.md) | :heavy_check_mark:                                                                     | N/A                                                                                    |                                                                                        |
| `requests`                                                                             | *number*                                                                               | :heavy_check_mark:                                                                     | Requests in the verdict's 24 hours                                                     |                                                                                        |
| `target`                                                                               | *string*                                                                               | :heavy_check_mark:                                                                     | N/A                                                                                    | 167.148.117.0/24                                                                       |
| `userAgent`                                                                            | *string*                                                                               | :heavy_check_mark:                                                                     | N/A                                                                                    |                                                                                        |