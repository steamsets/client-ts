# DonationsListMonthResponseBody

## Example Usage

```typescript
import { DonationsListMonthResponseBody } from "@steamsets/client-ts/models/components";

let value: DonationsListMonthResponseBody = {
  dollarSchema:
    "https://api.steamsets.com/schemas/DonationsListMonthResponseBody.json",
  donations: [
    {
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
      createdAt: new Date("2026-04-10T08:15:51.070Z"),
      cursor: "<value>",
      occurredAt: new Date("2024-03-12T13:09:07.710Z"),
      source: "steam_trade",
    },
  ],
  goalCents: 80000,
  month: "2026-12",
  nextCursor: "<value>",
  sources: [
    {
      cents: 108256,
      donations: 3,
      source: "patreon",
    },
  ],
  totalCents: 127200,
};
```

## Fields

| Field                                                                                            | Type                                                                                             | Required                                                                                         | Description                                                                                      | Example                                                                                          |
| ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ |
| `dollarSchema`                                                                                   | *string*                                                                                         | :heavy_minus_sign:                                                                               | A URL to the JSON Schema for this object.                                                        | https://api.steamsets.com/schemas/DonationsListMonthResponseBody.json                            |
| `donations`                                                                                      | [components.DonationsListMonthDonation](../../models/components/donationslistmonthdonation.md)[] | :heavy_check_mark:                                                                               | The paid rows of the month, newest first.                                                        |                                                                                                  |
| `goalCents`                                                                                      | *number*                                                                                         | :heavy_check_mark:                                                                               | The monthly goal, in US cents.                                                                   | 80000                                                                                            |
| `month`                                                                                          | *string*                                                                                         | :heavy_check_mark:                                                                               | The month, as YYYY-MM in UTC.                                                                    | 2026-12                                                                                          |
| `nextCursor`                                                                                     | *string*                                                                                         | :heavy_check_mark:                                                                               | Pass as cursor for the next page. Null on the last page.                                         |                                                                                                  |
| `sources`                                                                                        | [components.DonationsListMonthSource](../../models/components/donationslistmonthsource.md)[]     | :heavy_check_mark:                                                                               | The total split by source: patreon, steam_trade and manual, each always present.                 |                                                                                                  |
| `totalCents`                                                                                     | *number*                                                                                         | :heavy_check_mark:                                                                               | What the month raised, in US cents. The /donate goal shows this.                                 | 127200                                                                                           |