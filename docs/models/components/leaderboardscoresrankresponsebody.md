# LeaderboardScoresRankResponseBody

## Example Usage

```typescript
import { LeaderboardScoresRankResponseBody } from "@steamsets/client-ts/models/components";

let value: LeaderboardScoresRankResponseBody = {
  dollarSchema:
    "https://api.steamsets.com/schemas/LeaderboardScoresRankResponseBody.json",
  rankedOutOf: 560154,
  ranks: [],
};
```

## Fields

| Field                                                                                          | Type                                                                                           | Required                                                                                       | Description                                                                                    | Example                                                                                        |
| ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `dollarSchema`                                                                                 | *string*                                                                                       | :heavy_minus_sign:                                                                             | A URL to the JSON Schema for this object.                                                      | https://api.steamsets.com/schemas/LeaderboardScoresRankResponseBody.json                       |
| `rankedOutOf`                                                                                  | *number*                                                                                       | :heavy_check_mark:                                                                             | Accounts on the leaderboard.                                                                   |                                                                                                |
| `ranks`                                                                                        | [components.LeaderboardScoresRankRank](../../models/components/leaderboardscoresrankrank.md)[] | :heavy_check_mark:                                                                             | In request order.                                                                              |                                                                                                |