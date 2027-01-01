# AccountLeaderboardHistoryListResponseBody

## Example Usage

```typescript
import { AccountLeaderboardHistoryListResponseBody } from "@steamsets/client-ts/models/components";

let value: AccountLeaderboardHistoryListResponseBody = {
  dollarSchema:
    "https://api.steamsets.com/schemas/AccountLeaderboardHistoryListResponseBody.json",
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
  nextCursor: "<value>",
  points: [
    {
      rank: 1532,
      recordedAt: new Date("2027-05-20T23:01:44.566Z"),
      score: 812345,
    },
  ],
};
```

## Fields

| Field                                                                                                            | Type                                                                                                             | Required                                                                                                         | Description                                                                                                      | Example                                                                                                          |
| ---------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| `dollarSchema`                                                                                                   | *string*                                                                                                         | :heavy_minus_sign:                                                                                               | A URL to the JSON Schema for this object.                                                                        | https://api.steamsets.com/schemas/AccountLeaderboardHistoryListResponseBody.json                                 |
| `account`                                                                                                        | [components.PublicAccountBase](../../models/components/publicaccountbase.md)                                     | :heavy_check_mark:                                                                                               | N/A                                                                                                              |                                                                                                                  |
| `nextCursor`                                                                                                     | *string*                                                                                                         | :heavy_check_mark:                                                                                               | Send it as cursor for the next page. Null on the last page.                                                      |                                                                                                                  |
| `points`                                                                                                         | [components.AccountLeaderboardHistoryListPoint](../../models/components/accountleaderboardhistorylistpoint.md)[] | :heavy_check_mark:                                                                                               | One point a day, oldest first.                                                                                   |                                                                                                                  |