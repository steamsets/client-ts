# TrafficCollateral

## Example Usage

```typescript
import { TrafficCollateral } from "@steamsets/client-ts/models/components";

let value: TrafficCollateral = {
  ips: 884274,
  pages: 460832,
};
```

## Fields

| Field                                               | Type                                                | Required                                            | Description                                         |
| --------------------------------------------------- | --------------------------------------------------- | --------------------------------------------------- | --------------------------------------------------- |
| `ips`                                               | *number*                                            | :heavy_check_mark:                                  | Signed-in IPs with this exact user agent in 14 days |
| `pages`                                             | *number*                                            | :heavy_check_mark:                                  | Their page loads                                    |