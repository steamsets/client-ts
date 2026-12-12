# TrafficUserAgentRow

## Example Usage

```typescript
import { TrafficUserAgentRow } from "@steamsets/client-ts/models/components";

let value: TrafficUserAgentRow = {
  beacons: 668838,
  blocked: true,
  collateral: {
    ips: 627961,
    pages: 802158,
  },
  countries: 636973,
  devices: [],
  ips: 342773,
  latest: false,
  override: null,
  ranges: 640927,
  tells: [],
  userAgent: "<value>",
};
```

## Fields

| Field                                                                                         | Type                                                                                          | Required                                                                                      | Description                                                                                   |
| --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `beacons`                                                                                     | *number*                                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `blocked`                                                                                     | *boolean*                                                                                     | :heavy_check_mark:                                                                            | The cluster rule blocks it now                                                                |
| `collateral`                                                                                  | [components.TrafficCollateral](../../models/components/trafficcollateral.md)                  | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `countries`                                                                                   | *number*                                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `devices`                                                                                     | *string*[]                                                                                    | :heavy_check_mark:                                                                            | The flagged clusters that sent it, busiest first; empty for an override with no verdict       |
| `heldUntil`                                                                                   | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date) | :heavy_minus_sign:                                                                            | When it leaves the rule unless a run flags it again                                           |
| `ips`                                                                                         | *number*                                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `judgedAt`                                                                                    | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date) | :heavy_minus_sign:                                                                            | N/A                                                                                           |
| `latest`                                                                                      | *boolean*                                                                                     | :heavy_check_mark:                                                                            | The latest run judged it                                                                      |
| `override`                                                                                    | [components.TrafficOverrideRow](../../models/components/trafficoverriderow.md)                | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `ranges`                                                                                      | *number*                                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `tells`                                                                                       | [components.TrafficTell](../../models/components/traffictell.md)[]                            | :heavy_check_mark:                                                                            | The automation tells of its busiest cluster, most first                                       |
| `userAgent`                                                                                   | *string*                                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `verdict`                                                                                     | [components.Verdict](../../models/components/verdict.md)                                      | :heavy_minus_sign:                                                                            | The latest verdict; absent for an override with no verdict                                    |