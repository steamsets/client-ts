# AccountListTradeSwapsPerson

## Example Usage

```typescript
import { AccountListTradeSwapsPerson } from "@steamsets/client-ts/models/components";

let value: AccountListTradeSwapsPerson = {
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
  get: [],
  getTotal: 146940,
  give: [
    {
      badgeLevel: 551268,
      classId: 199794,
      missingInSet: 210054,
      spare: 379258,
    },
  ],
  giveTotal: 711879,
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
  pathFound: false,
};
```

## Fields

| Field                                                                                                                                                           | Type                                                                                                                                                            | Required                                                                                                                                                        | Description                                                                                                                                                     |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `account`                                                                                                                                                       | [components.LeaderboardAccount](../../models/components/leaderboardaccount.md)                                                                                  | :heavy_check_mark:                                                                                                                                              | N/A                                                                                                                                                             |
| `distance`                                                                                                                                                      | *number*                                                                                                                                                        | :heavy_minus_sign:                                                                                                                                              | Number of hops from the caller to this account                                                                                                                  |
| `get`                                                                                                                                                           | [components.AccountListTradeSwapsSwapCard](../../models/components/accountlisttradeswapsswapcard.md)[]                                                          | :heavy_check_mark:                                                                                                                                              | This account's spare cards that the caller needs, the first cardsPerSide of them: the cards that match appIds and cardType first, then the sets nearest to done |
| `getTotal`                                                                                                                                                      | *number*                                                                                                                                                        | :heavy_check_mark:                                                                                                                                              | All of this account's spare cards that the caller needs                                                                                                         |
| `give`                                                                                                                                                          | [components.AccountListTradeSwapsSwapCard](../../models/components/accountlisttradeswapsswapcard.md)[]                                                          | :heavy_check_mark:                                                                                                                                              | The caller's spare cards that this account needs, the first cardsPerSide of them: the cards that match appIds and cardType first, then the sets nearest to done |
| `giveTotal`                                                                                                                                                     | *number*                                                                                                                                                        | :heavy_check_mark:                                                                                                                                              | All of the caller's spare cards that this account needs                                                                                                         |
| `isFriend`                                                                                                                                                      | *boolean*                                                                                                                                                       | :heavy_check_mark:                                                                                                                                              | Whether the account is a Steam friend of the caller                                                                                                             |
| `path`                                                                                                                                                          | [components.LeaderboardAccount](../../models/components/leaderboardaccount.md)[]                                                                                | :heavy_minus_sign:                                                                                                                                              | Accounts from the caller (first) to this account (last), inclusive                                                                                              |
| `pathFound`                                                                                                                                                     | *boolean*                                                                                                                                                       | :heavy_check_mark:                                                                                                                                              | Whether a friend path of at most 4 hops was found                                                                                                               |
| `tradeUrl`                                                                                                                                                      | *string*                                                                                                                                                        | :heavy_minus_sign:                                                                                                                                              | The account's Steam trade offer link, when it added one                                                                                                         |