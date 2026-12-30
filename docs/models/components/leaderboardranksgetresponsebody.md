# LeaderboardRanksGetResponseBody

## Example Usage

```typescript
import { LeaderboardRanksGetResponseBody } from "@steamsets/client-ts/models/components";

let value: LeaderboardRanksGetResponseBody = {
  dollarSchema:
    "https://api.steamsets.com/schemas/LeaderboardRanksGetResponseBody.json",
  missing: [
    "<value 1>",
    "<value 2>",
  ],
  rankedOutOf: 793805,
  ranks: [],
};
```

## Fields

| Field                                                                                                    | Type                                                                                                     | Required                                                                                                 | Description                                                                                              | Example                                                                                                  |
| -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| `dollarSchema`                                                                                           | *string*                                                                                                 | :heavy_minus_sign:                                                                                       | A URL to the JSON Schema for this object.                                                                | https://api.steamsets.com/schemas/LeaderboardRanksGetResponseBody.json                                   |
| `missing`                                                                                                | *string*[]                                                                                               | :heavy_check_mark:                                                                                       | The entries that name no account SteamSets shows, or an account that is not on the leaderboard, as sent. |                                                                                                          |
| `rankedOutOf`                                                                                            | *number*                                                                                                 | :heavy_check_mark:                                                                                       | Accounts on the leaderboard.                                                                             |                                                                                                          |
| `ranks`                                                                                                  | [components.LeaderboardRanksGetRank](../../models/components/leaderboardranksgetrank.md)[]               | :heavy_check_mark:                                                                                       | In request order.                                                                                        |                                                                                                          |