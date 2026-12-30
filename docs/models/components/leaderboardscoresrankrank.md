# LeaderboardScoresRankRank

## Example Usage

```typescript
import { LeaderboardScoresRankRank } from "@steamsets/client-ts/models/components";

let value: LeaderboardScoresRankRank = {
  above: {},
  below: {},
  rank: 8123,
  score: 1000000,
};
```

## Fields

| Field                                                                              | Type                                                                               | Required                                                                           | Description                                                                        | Example                                                                            |
| ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| `above`                                                                            | [components.LeaderboardNeighbour](../../models/components/leaderboardneighbour.md) | :heavy_check_mark:                                                                 | N/A                                                                                |                                                                                    |
| `below`                                                                            | [components.LeaderboardNeighbour](../../models/components/leaderboardneighbour.md) | :heavy_check_mark:                                                                 | N/A                                                                                |                                                                                    |
| `rank`                                                                             | *number*                                                                           | :heavy_check_mark:                                                                 | The rank an account with this score would have. It ranks after equal scores.       | 8123                                                                               |
| `score`                                                                            | *number*                                                                           | :heavy_check_mark:                                                                 | The score, as sent.                                                                | 1000000                                                                            |