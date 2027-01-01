# LeaderboardChangesListChange

## Example Usage

```typescript
import { LeaderboardChangesListChange } from "@steamsets/client-ts/models/components";

let value: LeaderboardChangesListChange = {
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
  history: [],
  rank: {
    delta: 100,
    new: 1100,
    old: 1200,
  },
  recordedAt: new Date("2027-12-23T11:44:04.356Z"),
  score: {
    delta: 100,
    new: 1100,
    old: 1200,
  },
};
```

## Fields

| Field                                                                                                     | Type                                                                                                      | Required                                                                                                  | Description                                                                                               |
| --------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| `account`                                                                                                 | [components.PublicRowAccount](../../models/components/publicrowaccount.md)                                | :heavy_check_mark:                                                                                        | N/A                                                                                                       |
| `history`                                                                                                 | [components.LeaderboardChangesListPoint](../../models/components/leaderboardchangeslistpoint.md)[]        | :heavy_check_mark:                                                                                        | The daily rank and score in the window, at most 24 points. The first and last snapshots are always in it. |
| `rank`                                                                                                    | [components.LeaderboardChangesListDelta](../../models/components/leaderboardchangeslistdelta.md)          | :heavy_check_mark:                                                                                        | N/A                                                                                                       |
| `recordedAt`                                                                                              | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)             | :heavy_check_mark:                                                                                        | The day of the latest snapshot, at UTC midnight.                                                          |
| `score`                                                                                                   | [components.LeaderboardChangesListDelta](../../models/components/leaderboardchangeslistdelta.md)          | :heavy_check_mark:                                                                                        | N/A                                                                                                       |