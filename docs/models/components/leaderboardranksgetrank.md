# LeaderboardRanksGetRank

## Example Usage

```typescript
import { LeaderboardRanksGetRank } from "@steamsets/client-ts/models/components";

let value: LeaderboardRanksGetRank = {
  above: {},
  account: {
    accountId: 882338006,
    avatar: "f1a1d2c3d0c9d1e1f2f3f4f5f6f7f8f9",
    badges: {
      foil: 489981,
      normal: 713157,
      total: 346959,
    },
    bans: {
      economy: "none",
      game: 167736,
      total: 309369,
      vac: 26649,
    },
    country: "DE",
    level: 787063,
    look: {
      animatedAvatar: "<value>",
      avatarFrame: "<value>",
      background: "<value>",
      miniBackground: "<value>",
      nameEffect: "rainbow",
      themeColor: "#FF5733",
    },
    name: "steamsets",
    roles: [
      {
        extras: {},
        rating: 687767,
        role: "donator",
      },
    ],
    stats: {
      apps: 991246,
      awardsGiven: 597121,
      awardsReceived: 999868,
      donatedCents: 90881,
      friends: 635618,
      playtime: 286576,
      pointsGiven: 871181,
      pointsReceived: 880551,
      steamSetsScore: 319670,
    },
    steamId64: "76561198842603734",
    supporter: {
      isActive: false,
      months: 254301,
      streak: 50299,
    },
    vanity: {
      steam: "<value>",
      steamSets: "<value>",
    },
    xp: 871241,
  },
  badge: {
    completedAt: new Date("2027-08-10T18:31:17.307Z"),
    level: 5,
    xp: 500,
  },
  below: {},
  input: "<value>",
  rank: 1532,
  rowsAbove: [],
  rowsBelow: [],
  score: 812345,
};
```

## Fields

| Field                                                                                                      | Type                                                                                                       | Required                                                                                                   | Description                                                                                                | Example                                                                                                    |
| ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| `above`                                                                                                    | [components.LeaderboardNeighbour](../../models/components/leaderboardneighbour.md)                         | :heavy_check_mark:                                                                                         | N/A                                                                                                        |                                                                                                            |
| `account`                                                                                                  | [components.PublicAccountBase](../../models/components/publicaccountbase.md)                               | :heavy_check_mark:                                                                                         | N/A                                                                                                        |                                                                                                            |
| `badge`                                                                                                    | [components.LeaderboardRowBadge](../../models/components/leaderboardrowbadge.md)                           | :heavy_minus_sign:                                                                                         | N/A                                                                                                        |                                                                                                            |
| `below`                                                                                                    | [components.LeaderboardNeighbour](../../models/components/leaderboardneighbour.md)                         | :heavy_check_mark:                                                                                         | N/A                                                                                                        |                                                                                                            |
| `input`                                                                                                    | *string*                                                                                                   | :heavy_check_mark:                                                                                         | The request entry this rank answers, as sent.                                                              |                                                                                                            |
| `rank`                                                                                                     | *number*                                                                                                   | :heavy_check_mark:                                                                                         | 1 is first.                                                                                                | 1532                                                                                                       |
| `rowsAbove`                                                                                                | [components.LeaderboardRow](../../models/components/leaderboardrow.md)[]                                   | :heavy_check_mark:                                                                                         | Up to neighbours rows above the account, in rank order. Hidden accounts keep their row, with account null. |                                                                                                            |
| `rowsBelow`                                                                                                | [components.LeaderboardRow](../../models/components/leaderboardrow.md)[]                                   | :heavy_check_mark:                                                                                         | Up to neighbours rows below the account, in rank order.                                                    |                                                                                                            |
| `score`                                                                                                    | *number*                                                                                                   | :heavy_check_mark:                                                                                         | The value the leaderboard sorts by.                                                                        | 812345                                                                                                     |