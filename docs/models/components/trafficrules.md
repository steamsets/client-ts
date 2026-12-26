# TrafficRules

## Example Usage

```typescript
import { TrafficRules } from "@steamsets/client-ts/models/components";

let value: TrafficRules = {
  cap: 200272,
  crawlerRuleId: "<id>",
  crawlerTokens: [
    "<value 1>",
  ],
  enabled: 165497,
  managedBlocked: 650194,
  rows: [],
};
```

## Fields

| Field                                                                    | Type                                                                     | Required                                                                 | Description                                                              |
| ------------------------------------------------------------------------ | ------------------------------------------------------------------------ | ------------------------------------------------------------------------ | ------------------------------------------------------------------------ |
| `cap`                                                                    | *number*                                                                 | :heavy_check_mark:                                                       | How many the plan lets be enabled                                        |
| `crawlerRuleId`                                                          | *string*                                                                 | :heavy_check_mark:                                                       | N/A                                                                      |
| `crawlerTokens`                                                          | *string*[]                                                               | :heavy_check_mark:                                                       | The tokens the unwanted crawlers rule blocks                             |
| `enabled`                                                                | *number*                                                                 | :heavy_check_mark:                                                       | Custom rules enabled, skip rules included                                |
| `error`                                                                  | *string*                                                                 | :heavy_minus_sign:                                                       | Why Cloudflare could not be read; the rest is empty then                 |
| `managedBlocked`                                                         | *number*                                                                 | :heavy_check_mark:                                                       | Requests Cloudflare's managed rules blocked                              |
| `rows`                                                                   | [components.TrafficRuleRow](../../models/components/trafficrulerow.md)[] | :heavy_check_mark:                                                       | Every rule that is not a skip, busiest first, disabled last              |