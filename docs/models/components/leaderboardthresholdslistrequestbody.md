# LeaderboardThresholdsListRequestBody

## Example Usage

```typescript
import { LeaderboardThresholdsListRequestBody } from "@steamsets/client-ts/models/components";

let value: LeaderboardThresholdsListRequestBody = {
  cursor: "eHB8MTAwMA",
  leaderboard: "xp",
  limit: 10000,
};
```

## Fields

| Field                                                                                                                                    | Type                                                                                                                                     | Required                                                                                                                                 | Description                                                                                                                              | Example                                                                                                                                  |
| ---------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| `cursor`                                                                                                                                 | *string*                                                                                                                                 | :heavy_minus_sign:                                                                                                                       | The nextCursor of the previous page, sent with the same leaderboard.                                                                     | eHB8MTAwMA                                                                                                                               |
| `leaderboard`                                                                                                                            | [components.LeaderboardThresholdsListRequestBodyLeaderboard](../../models/components/leaderboardthresholdslistrequestbodyleaderboard.md) | :heavy_check_mark:                                                                                                                       | xp ranks Steam levels; apps ranks game counts, at the levels of the Game Collector badge.                                                | xp                                                                                                                                       |
| `limit`                                                                                                                                  | *number*                                                                                                                                 | :heavy_minus_sign:                                                                                                                       | Levels on one page.                                                                                                                      | 10000                                                                                                                                    |