# LeaderboardThresholdsListResponseBody

## Example Usage

```typescript
import { LeaderboardThresholdsListResponseBody } from "@steamsets/client-ts/models/components";

let value: LeaderboardThresholdsListResponseBody = {
  dollarSchema:
    "https://api.steamsets.com/schemas/LeaderboardThresholdsListResponseBody.json",
  nextCursor: "<value>",
  thresholds: [
    {
      level: 1000,
      rank: 15000,
    },
  ],
};
```

## Fields

| Field                                                                                                            | Type                                                                                                             | Required                                                                                                         | Description                                                                                                      | Example                                                                                                          |
| ---------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| `dollarSchema`                                                                                                   | *string*                                                                                                         | :heavy_minus_sign:                                                                                               | A URL to the JSON Schema for this object.                                                                        | https://api.steamsets.com/schemas/LeaderboardThresholdsListResponseBody.json                                     |
| `nextCursor`                                                                                                     | *string*                                                                                                         | :heavy_check_mark:                                                                                               | Send it as cursor for the next page. Null on the last page.                                                      |                                                                                                                  |
| `thresholds`                                                                                                     | [components.LeaderboardThresholdsListThreshold](../../models/components/leaderboardthresholdslistthreshold.md)[] | :heavy_check_mark:                                                                                               | In level order.                                                                                                  |                                                                                                                  |