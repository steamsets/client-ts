# AccountLeaderboardHistoryListRequestBody

## Example Usage

```typescript
import { AccountLeaderboardHistoryListRequestBody } from "@steamsets/client-ts/models/components";

let value: AccountLeaderboardHistoryListRequestBody = {
  account: "76561198842603734",
  cursor: "eHB8MTAwfDFhMmIz",
  leaderboard: "xp",
};
```

## Fields

| Field                                                                                                             | Type                                                                                                              | Required                                                                                                          | Description                                                                                                       | Example                                                                                                           |
| ----------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| `account`                                                                                                         | *string*                                                                                                          | :heavy_check_mark:                                                                                                | An account id, a SteamID64, a SteamSets or Steam vanity, or a steamcommunity.com profile URL, as in account.get.  | 76561198842603734                                                                                                 |
| `cursor`                                                                                                          | *string*                                                                                                          | :heavy_minus_sign:                                                                                                | The nextCursor of the previous page, sent with the same account and leaderboard. Leave it out for the first page. | eHB8MTAwfDFhMmIz                                                                                                  |
| `leaderboard`                                                                                                     | [components.Leaderboard](../../models/components/leaderboard.md)                                                  | :heavy_check_mark:                                                                                                | The leaderboard.                                                                                                  | xp                                                                                                                |
| `limit`                                                                                                           | *number*                                                                                                          | :heavy_minus_sign:                                                                                                | Days on one page.                                                                                                 | 100                                                                                                               |