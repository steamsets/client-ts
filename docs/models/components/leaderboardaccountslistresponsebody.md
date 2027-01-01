# LeaderboardAccountsListResponseBody

## Example Usage

```typescript
import { LeaderboardAccountsListResponseBody } from "@steamsets/client-ts/models/components";

let value: LeaderboardAccountsListResponseBody = {
  dollarSchema:
    "https://api.steamsets.com/schemas/LeaderboardAccountsListResponseBody.json",
  entries: [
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
  nextCursor: "<value>",
  rankedOutOf: 649027,
};
```

## Fields

| Field                                                                                              | Type                                                                                               | Required                                                                                           | Description                                                                                        | Example                                                                                            |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `dollarSchema`                                                                                     | *string*                                                                                           | :heavy_minus_sign:                                                                                 | A URL to the JSON Schema for this object.                                                          | https://api.steamsets.com/schemas/LeaderboardAccountsListResponseBody.json                         |
| `entries`                                                                                          | [components.LeaderboardRow](../../models/components/leaderboardrow.md)[]                           | :heavy_check_mark:                                                                                 | N/A                                                                                                |                                                                                                    |
| `nextCursor`                                                                                       | *string*                                                                                           | :heavy_check_mark:                                                                                 | Send it as cursor for the next page. Null on the last page, and at the last rank the key may read. |                                                                                                    |
| `rankedOutOf`                                                                                      | *number*                                                                                           | :heavy_check_mark:                                                                                 | Accounts on the leaderboard.                                                                       |                                                                                                    |