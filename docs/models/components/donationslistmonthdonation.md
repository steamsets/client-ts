# DonationsListMonthDonation

## Example Usage

```typescript
import { DonationsListMonthDonation } from "@steamsets/client-ts/models/components";

let value: DonationsListMonthDonation = {
  account: {
    animatedAvatar: "<value>",
    apps: 123456,
    avatar: "f1a1d2c3d0c9d1e1f2f3f4f5f6f7f8f9",
    avatarFrame: "<value>",
    awardsGiven: 123456,
    awardsReceived: 123456,
    background: "<value>",
    badges: 123456,
    bans: 337406,
    city: {
      name: "Bad Krozingen",
    },
    country: {
      code: "DE",
      name: "Germany",
    },
    createdAt: new Date("2023-01-01T00:00:00Z"),
    donated: 123456,
    economyBan: "steam",
    foilBadges: 123456,
    friends: 123456,
    gameBans: 747187,
    isHidden: false,
    level: 123456,
    miniBackground: "<value>",
    name: "steamsets",
    nameEffect: "rainbow",
    normalBadges: 123456,
    playtime: 123456,
    pointsGiven: 123456,
    pointsReceived: 123456,
    privacy: "public",
    region: {
      name: "Europe",
    },
    roles: [
      {
        extras: {},
        rating: 418270,
        role: "donator",
      },
    ],
    state: {
      name: "Baden-Wurttemberg",
    },
    steamId: "76561198842603734",
    steamSetsScore: 121724,
    steamSetsVanity: "steamsets",
    steamVanity: "steamsets",
    supporter: {
      active: true,
      months: 3,
      streak: 0,
    },
    themeColor: "#FF5733",
    vacBans: 325508,
    xp: 123456,
  },
  addedBy: {
    animatedAvatar: "<value>",
    apps: 123456,
    avatar: "f1a1d2c3d0c9d1e1f2f3f4f5f6f7f8f9",
    avatarFrame: "<value>",
    awardsGiven: 123456,
    awardsReceived: 123456,
    background: "<value>",
    badges: 123456,
    bans: 935658,
    city: {
      name: "Bad Krozingen",
    },
    country: {
      code: "DE",
      name: "Germany",
    },
    createdAt: new Date("2023-01-01T00:00:00Z"),
    donated: 123456,
    economyBan: "steam",
    foilBadges: 123456,
    friends: 123456,
    gameBans: 133297,
    isHidden: true,
    level: 123456,
    miniBackground: "<value>",
    name: "steamsets",
    nameEffect: "rainbow",
    normalBadges: 123456,
    playtime: 123456,
    pointsGiven: 123456,
    pointsReceived: 123456,
    privacy: "public",
    region: {
      name: "Europe",
    },
    roles: null,
    state: {
      name: "Baden-Wurttemberg",
    },
    steamId: "76561198842603734",
    steamSetsScore: 133404,
    steamSetsVanity: "steamsets",
    steamVanity: "steamsets",
    supporter: {
      active: true,
      months: 3,
      streak: 0,
    },
    themeColor: "#FF5733",
    vacBans: 743869,
    xp: 123456,
  },
  cents: 2500,
  createdAt: new Date("2026-01-11T00:00:16.295Z"),
  cursor: "<value>",
  occurredAt: new Date("2024-03-14T00:36:24.608Z"),
  source: "patreon",
};
```

## Fields

| Field                                                                                                      | Type                                                                                                       | Required                                                                                                   | Description                                                                                                | Example                                                                                                    |
| ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| `account`                                                                                                  | [components.LeaderboardAccount](../../models/components/leaderboardaccount.md)                             | :heavy_check_mark:                                                                                         | N/A                                                                                                        |                                                                                                            |
| `addedBy`                                                                                                  | [components.LeaderboardAccount](../../models/components/leaderboardaccount.md)                             | :heavy_check_mark:                                                                                         | N/A                                                                                                        |                                                                                                            |
| `cents`                                                                                                    | *number*                                                                                                   | :heavy_check_mark:                                                                                         | What the row adds to the month, in US cents.                                                               | 2500                                                                                                       |
| `createdAt`                                                                                                | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)              | :heavy_check_mark:                                                                                         | When SteamSets wrote the row.                                                                              |                                                                                                            |
| `cursor`                                                                                                   | *string*                                                                                                   | :heavy_check_mark:                                                                                         | This row's place in the list. Use it as a key.                                                             |                                                                                                            |
| `occurredAt`                                                                                               | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)              | :heavy_check_mark:                                                                                         | The time the row counts at. Its month is the goal it adds to.                                              |                                                                                                            |
| `source`                                                                                                   | [components.DonationsListMonthDonationSource](../../models/components/donationslistmonthdonationsource.md) | :heavy_check_mark:                                                                                         | Where the money came from.                                                                                 |                                                                                                            |