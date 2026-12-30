# LeaderboardGroupsListResponseBody

## Example Usage

```typescript
import { LeaderboardGroupsListResponseBody } from "@steamsets/client-ts/models/components";

let value: LeaderboardGroupsListResponseBody = {
  dollarSchema:
    "https://api.steamsets.com/schemas/LeaderboardGroupsListResponseBody.json",
  groups: [],
  nextCursor: "<value>",
  rankedOutOf: 771465,
};
```

## Fields

| Field                                                                                              | Type                                                                                               | Required                                                                                           | Description                                                                                        | Example                                                                                            |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `dollarSchema`                                                                                     | *string*                                                                                           | :heavy_minus_sign:                                                                                 | A URL to the JSON Schema for this object.                                                          | https://api.steamsets.com/schemas/LeaderboardGroupsListResponseBody.json                           |
| `groups`                                                                                           | [components.LeaderboardGroupsListEntry](../../models/components/leaderboardgroupslistentry.md)[]   | :heavy_check_mark:                                                                                 | N/A                                                                                                |                                                                                                    |
| `nextCursor`                                                                                       | *string*                                                                                           | :heavy_check_mark:                                                                                 | Send it as cursor for the next page. Null on the last page, and at the last rank the key may read. |                                                                                                    |
| `rankedOutOf`                                                                                      | *number*                                                                                           | :heavy_check_mark:                                                                                 | Groups on the leaderboard.                                                                         |                                                                                                    |