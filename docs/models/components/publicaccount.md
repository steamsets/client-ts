# PublicAccount

## Example Usage

```typescript
import { PublicAccount } from "@steamsets/client-ts/models/components";

let value: PublicAccount = {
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
  level: 78832,
  look: {
    animatedAvatar: "<value>",
    avatarFrame: "<value>",
    background: "<value>",
    miniBackground: "<value>",
    nameEffect: "rainbow",
    themeColor: "#FF5733",
  },
  name: "steamsets",
  ranks: {
    apps: {
      rank: 551877,
      score: 848969,
      total: 701802,
    },
    awardsGiven: {
      rank: 442745,
      score: 101229,
      total: 380622,
    },
    awardsReceived: {
      rank: 374669,
      score: 312892,
      total: 838084,
    },
    badges: {
      rank: 167695,
      score: 560320,
      total: 36282,
    },
    bans: {
      rank: 311671,
      score: 181825,
      total: 541288,
    },
    foilBadges: {
      rank: 368093,
      score: 662770,
      total: 41548,
    },
    gameBans: {
      rank: 421436,
      score: 658314,
      total: 640274,
    },
    normalBadges: {
      rank: 151989,
      score: 263395,
      total: 577235,
    },
    playtime: {
      rank: 986580,
      score: 666771,
      total: 729684,
    },
    pointsGiven: {
      rank: 180315,
      score: 268359,
      total: 823153,
    },
    pointsReceived: {
      rank: 166474,
      score: 489242,
      total: 831785,
    },
    steamSets: {
      rank: 321151,
      score: 654193,
      total: 919638,
    },
    vacBans: {
      rank: 586728,
      score: 215947,
      total: 246712,
    },
    xp: {
      rank: 278896,
      score: 943632,
      total: 939525,
    },
  },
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
  xp: 655794,
};
```

## Fields

| Field                                                                                                                           | Type                                                                                                                            | Required                                                                                                                        | Description                                                                                                                     | Example                                                                                                                         |
| ------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| `accountId`                                                                                                                     | *number*                                                                                                                        | :heavy_check_mark:                                                                                                              | The Steam account id, the low 32 bits of the SteamID64.                                                                         | 882338006                                                                                                                       |
| `avatar`                                                                                                                        | *string*                                                                                                                        | :heavy_check_mark:                                                                                                              | The Steam avatar hash.                                                                                                          | f1a1d2c3d0c9d1e1f2f3f4f5f6f7f8f9                                                                                                |
| `badges`                                                                                                                        | [components.PublicAccountBadges](../../models/components/publicaccountbadges.md)                                                | :heavy_check_mark:                                                                                                              | N/A                                                                                                                             |                                                                                                                                 |
| `bans`                                                                                                                          | [components.PublicAccountBans](../../models/components/publicaccountbans.md)                                                    | :heavy_check_mark:                                                                                                              | N/A                                                                                                                             |                                                                                                                                 |
| `country`                                                                                                                       | *string*                                                                                                                        | :heavy_check_mark:                                                                                                              | The ISO 3166-1 alpha-2 code of the account's country, as the country leaderboards use it. Null when SteamSets does not know it. | DE                                                                                                                              |
| `level`                                                                                                                         | *number*                                                                                                                        | :heavy_check_mark:                                                                                                              | The Steam level.                                                                                                                |                                                                                                                                 |
| `look`                                                                                                                          | [components.PublicAccountLook](../../models/components/publicaccountlook.md)                                                    | :heavy_check_mark:                                                                                                              | N/A                                                                                                                             |                                                                                                                                 |
| `name`                                                                                                                          | *string*                                                                                                                        | :heavy_check_mark:                                                                                                              | N/A                                                                                                                             | steamsets                                                                                                                       |
| `ranks`                                                                                                                         | [components.PublicAccountRanks](../../models/components/publicaccountranks.md)                                                  | :heavy_check_mark:                                                                                                              | N/A                                                                                                                             |                                                                                                                                 |
| `roles`                                                                                                                         | [components.PublicAccountRole](../../models/components/publicaccountrole.md)[]                                                  | :heavy_check_mark:                                                                                                              | The SteamSets roles the account shows, highest rating first.                                                                    |                                                                                                                                 |
| `stats`                                                                                                                         | [components.PublicAccountStats](../../models/components/publicaccountstats.md)                                                  | :heavy_check_mark:                                                                                                              | N/A                                                                                                                             |                                                                                                                                 |
| `steamId64`                                                                                                                     | *string*                                                                                                                        | :heavy_check_mark:                                                                                                              | The SteamID64, as a string because it does not fit a JSON number.                                                               | 76561198842603734                                                                                                               |
| `supporter`                                                                                                                     | [components.PublicAccountSupporter](../../models/components/publicaccountsupporter.md)                                          | :heavy_check_mark:                                                                                                              | N/A                                                                                                                             |                                                                                                                                 |
| `vanity`                                                                                                                        | [components.PublicAccountVanity](../../models/components/publicaccountvanity.md)                                                | :heavy_check_mark:                                                                                                              | N/A                                                                                                                             |                                                                                                                                 |
| `xp`                                                                                                                            | *number*                                                                                                                        | :heavy_check_mark:                                                                                                              | The Steam XP.                                                                                                                   |                                                                                                                                 |