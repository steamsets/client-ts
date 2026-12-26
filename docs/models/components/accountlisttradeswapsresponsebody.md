# AccountListTradeSwapsResponseBody

## Example Usage

```typescript
import { AccountListTradeSwapsResponseBody } from "@steamsets/client-ts/models/components";

let value: AccountListTradeSwapsResponseBody = {
  dollarSchema:
    "https://api.steamsets.com/schemas/AccountListTradeSwapsResponseBody.json",
  badges: [
    {
      appId: 714616,
      image: "https://picsum.photos/seed/D9Jvm3n/1973/1732",
      isFoil: true,
      level: 30199,
      name: "<value>",
    },
  ],
  capped: false,
  cards: [],
  limit: 276096,
  listed: 421734,
  locked: true,
  people: [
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
      get: [
        {
          badgeLevel: 332061,
          classId: 734118,
          missingInSet: 122700,
          spare: 229148,
        },
      ],
      getTotal: 792942,
      give: [
        {
          badgeLevel: 551268,
          classId: 199794,
          missingInSet: 210054,
          spare: 379258,
        },
      ],
      giveTotal: 778242,
      isFriend: false,
      path: [
        {
          animatedAvatar: "<value>",
          apps: 123456,
          avatar: "f1a1d2c3d0c9d1e1f2f3f4f5f6f7f8f9",
          avatarFrame: "<value>",
          awardsGiven: 123456,
          awardsReceived: 123456,
          background: "<value>",
          badges: 123456,
          bans: 848647,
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
          gameBans: 727235,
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
          steamSetsScore: 727493,
          steamSetsVanity: "steamsets",
          steamVanity: "steamsets",
          supporter: {
            active: true,
            months: 3,
            streak: 0,
          },
          themeColor: "#FF5733",
          vacBans: 430316,
          xp: 123456,
        },
      ],
      pathFound: true,
    },
  ],
  total: 76033,
};
```

## Fields

| Field                                                                                                                                           | Type                                                                                                                                            | Required                                                                                                                                        | Description                                                                                                                                     | Example                                                                                                                                         |
| ----------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| `dollarSchema`                                                                                                                                  | *string*                                                                                                                                        | :heavy_minus_sign:                                                                                                                              | A URL to the JSON Schema for this object.                                                                                                       | https://api.steamsets.com/schemas/AccountListTradeSwapsResponseBody.json                                                                        |
| `badges`                                                                                                                                        | [components.AccountListTradeSwapsBadge](../../models/components/accountlisttradeswapsbadge.md)[]                                                | :heavy_check_mark:                                                                                                                              | Every badge level that the cards of people help to craft, once                                                                                  |                                                                                                                                                 |
| `capped`                                                                                                                                        | *boolean*                                                                                                                                       | :heavy_check_mark:                                                                                                                              | True when more than 500 people may have a swap. Only the best 500 are checked, so total can be too low                                          |                                                                                                                                                 |
| `cards`                                                                                                                                         | [components.AccountListTradeSwapsCard](../../models/components/accountlisttradeswapscard.md)[]                                                  | :heavy_check_mark:                                                                                                                              | Every card that people names, once                                                                                                              |                                                                                                                                                 |
| `limit`                                                                                                                                         | *number*                                                                                                                                        | :heavy_check_mark:                                                                                                                              | The most people the caller's role lists, at most 500. 0 when locked                                                                             |                                                                                                                                                 |
| `listed`                                                                                                                                        | *number*                                                                                                                                        | :heavy_check_mark:                                                                                                                              | People the caller can page through: total, or limit when that is lower. 0 when locked                                                           |                                                                                                                                                 |
| `locked`                                                                                                                                        | *boolean*                                                                                                                                       | :heavy_check_mark:                                                                                                                              | True when the caller's role does not include the people. Then people and cards are empty, and total ignores the filters                         |                                                                                                                                                 |
| `people`                                                                                                                                        | [components.AccountListTradeSwapsPerson](../../models/components/accountlisttradeswapsperson.md)[]                                              | :heavy_check_mark:                                                                                                                              | This page of the people to swap with: the ones with a trade offer link first, then the nearest in the friend graph, then the most balanced swap |                                                                                                                                                 |
| `total`                                                                                                                                         | *number*                                                                                                                                        | :heavy_check_mark:                                                                                                                              | People to swap with, before limit cuts the list                                                                                                 |                                                                                                                                                 |