# AdminTrafficDefensesResponseBody

## Example Usage

```typescript
import { AdminTrafficDefensesResponseBody } from "@steamsets/client-ts/models/components";

let value: AdminTrafficDefensesResponseBody = {
  dollarSchema:
    "https://api.steamsets.com/schemas/AdminTrafficDefensesResponseBody.json",
  cluster: {
    action: "challenge",
    enforce: false,
    holdHours: 703151,
  },
  dashboardUrl: "https://wiggly-stool.com",
  listed: {
    rows: [],
    total: 2339,
  },
  reports: {
    spam: 310989,
    total: 733990,
  },
  rules: {
    cap: 73577,
    crawlerRuleId: "<id>",
    crawlerTokens: [
      "<value 1>",
      "<value 2>",
      "<value 3>",
    ],
    enabled: 615605,
    managedBlocked: 300719,
    rows: [],
  },
  scorer: {
    enforce: false,
    holdHours: 223772,
    paused: false,
  },
  suggestions: {
    auto: true,
    autoAppliedToday: 321873,
    autoPerDay: 443541,
    idea: "<value>",
    note: "<value>",
    rows: [],
  },
  userAgents: [
    {
      beacons: 290333,
      blocked: false,
      collateral: {
        ips: 627961,
        pages: 802158,
      },
      countries: 770926,
      devices: [
        "<value 1>",
        "<value 2>",
      ],
      ips: 644645,
      latest: false,
      override: null,
      ranges: 577955,
      tells: [],
      userAgent: "<value>",
    },
  ],
};
```

## Fields

| Field                                                                                         | Type                                                                                          | Required                                                                                      | Description                                                                                   | Example                                                                                       |
| --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `dollarSchema`                                                                                | *string*                                                                                      | :heavy_minus_sign:                                                                            | A URL to the JSON Schema for this object.                                                     | https://api.steamsets.com/schemas/AdminTrafficDefensesResponseBody.json                       |
| `cluster`                                                                                     | [components.TrafficClusterScorer](../../models/components/trafficclusterscorer.md)            | :heavy_check_mark:                                                                            | N/A                                                                                           |                                                                                               |
| `dashboardUrl`                                                                                | *string*                                                                                      | :heavy_check_mark:                                                                            | The zone's security rules in the Cloudflare dashboard; empty without the account id           |                                                                                               |
| `listed`                                                                                      | [components.TrafficListed](../../models/components/trafficlisted.md)                          | :heavy_check_mark:                                                                            | N/A                                                                                           |                                                                                               |
| `reports`                                                                                     | [components.TrafficReports](../../models/components/trafficreports.md)                        | :heavy_check_mark:                                                                            | N/A                                                                                           |                                                                                               |
| `rules`                                                                                       | [components.TrafficRules](../../models/components/trafficrules.md)                            | :heavy_check_mark:                                                                            | N/A                                                                                           |                                                                                               |
| `scoredAt`                                                                                    | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date) | :heavy_minus_sign:                                                                            | The cluster scorer's latest run                                                               |                                                                                               |
| `scorer`                                                                                      | [components.TrafficIPScorer](../../models/components/trafficipscorer.md)                      | :heavy_check_mark:                                                                            | N/A                                                                                           |                                                                                               |
| `suggestions`                                                                                 | [components.TrafficSuggestions](../../models/components/trafficsuggestions.md)                | :heavy_minus_sign:                                                                            | N/A                                                                                           |                                                                                               |
| `userAgents`                                                                                  | [components.TrafficUserAgentRow](../../models/components/trafficuseragentrow.md)[]            | :heavy_check_mark:                                                                            | Every user agent the latest run judged, the rule blocks or a staff member overrode            |                                                                                               |