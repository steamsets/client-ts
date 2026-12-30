# LeaderboardRow

## Example Usage

```typescript
import { LeaderboardRow } from "@steamsets/client-ts/models/components";

let value: LeaderboardRow = {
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
    completedAt: new Date("2026-08-10T15:22:56.008Z"),
    level: 5,
    xp: 500,
  },
  rank: 1,
  score: 4210,
};
```

## Fields

| Field                                                                            | Type                                                                             | Required                                                                         | Description                                                                      | Example                                                                          |
| -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- |
| `account`                                                                        | [components.PublicRowAccount](../../models/components/publicrowaccount.md)       | :heavy_check_mark:                                                               | N/A                                                                              |                                                                                  |
| `badge`                                                                          | [components.LeaderboardRowBadge](../../models/components/leaderboardrowbadge.md) | :heavy_minus_sign:                                                               | N/A                                                                              |                                                                                  |
| `rank`                                                                           | *number*                                                                         | :heavy_check_mark:                                                               | 1 is first.                                                                      | 1                                                                                |
| `score`                                                                          | *number*                                                                         | :heavy_check_mark:                                                               | The value the leaderboard sorts by.                                              | 4210                                                                             |