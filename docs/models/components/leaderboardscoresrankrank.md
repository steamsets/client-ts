# LeaderboardScoresRankRank

## Example Usage

```typescript
import { LeaderboardScoresRankRank } from "@steamsets/client-ts/models/components";

let value: LeaderboardScoresRankRank = {
  above: {},
  below: {},
  rank: 8123,
  rowsAbove: [],
  rowsBelow: [
    {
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
        level: 823388,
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
        xp: 750706,
      },
      badge: {
        completedAt: new Date("2027-08-10T18:31:17.307Z"),
        level: 5,
        xp: 500,
      },
      rank: 1,
      score: 4210,
    },
  ],
  score: 1000000,
};
```

## Fields

| Field                                                                                                   | Type                                                                                                    | Required                                                                                                | Description                                                                                             | Example                                                                                                 |
| ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| `above`                                                                                                 | [components.LeaderboardNeighbour](../../models/components/leaderboardneighbour.md)                      | :heavy_check_mark:                                                                                      | N/A                                                                                                     |                                                                                                         |
| `below`                                                                                                 | [components.LeaderboardNeighbour](../../models/components/leaderboardneighbour.md)                      | :heavy_check_mark:                                                                                      | N/A                                                                                                     |                                                                                                         |
| `rank`                                                                                                  | *number*                                                                                                | :heavy_check_mark:                                                                                      | The rank an account with this score would have. It ranks after equal scores.                            | 8123                                                                                                    |
| `rowsAbove`                                                                                             | [components.LeaderboardRow](../../models/components/leaderboardrow.md)[]                                | :heavy_check_mark:                                                                                      | Up to neighbours rows above the rank, in rank order.                                                    |                                                                                                         |
| `rowsBelow`                                                                                             | [components.LeaderboardRow](../../models/components/leaderboardrow.md)[]                                | :heavy_check_mark:                                                                                      | Up to neighbours rows from the rank down, in rank order: the account that has the rank now comes first. |                                                                                                         |
| `score`                                                                                                 | *number*                                                                                                | :heavy_check_mark:                                                                                      | The score, as sent.                                                                                     | 1000000                                                                                                 |