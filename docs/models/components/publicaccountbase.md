# PublicAccountBase

## Example Usage

```typescript
import { PublicAccountBase } from "@steamsets/client-ts/models/components";

let value: PublicAccountBase = {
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
  level: 486873,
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
  xp: 388474,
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
| `roles`                                                                                                                         | [components.PublicAccountRole](../../models/components/publicaccountrole.md)[]                                                  | :heavy_check_mark:                                                                                                              | The SteamSets roles the account shows, highest rating first.                                                                    |                                                                                                                                 |
| `stats`                                                                                                                         | [components.PublicAccountStats](../../models/components/publicaccountstats.md)                                                  | :heavy_check_mark:                                                                                                              | N/A                                                                                                                             |                                                                                                                                 |
| `steamId64`                                                                                                                     | *string*                                                                                                                        | :heavy_check_mark:                                                                                                              | The SteamID64, as a string because it does not fit a JSON number.                                                               | 76561198842603734                                                                                                               |
| `supporter`                                                                                                                     | [components.PublicAccountSupporter](../../models/components/publicaccountsupporter.md)                                          | :heavy_check_mark:                                                                                                              | N/A                                                                                                                             |                                                                                                                                 |
| `vanity`                                                                                                                        | [components.PublicAccountVanity](../../models/components/publicaccountvanity.md)                                                | :heavy_check_mark:                                                                                                              | N/A                                                                                                                             |                                                                                                                                 |
| `xp`                                                                                                                            | *number*                                                                                                                        | :heavy_check_mark:                                                                                                              | The Steam XP.                                                                                                                   |                                                                                                                                 |