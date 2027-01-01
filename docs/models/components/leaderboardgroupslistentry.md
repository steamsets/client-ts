# LeaderboardGroupsListEntry

## Example Usage

```typescript
import { LeaderboardGroupsListEntry } from "@steamsets/client-ts/models/components";

let value: LeaderboardGroupsListEntry = {
  group: {
    avatar: "https://loremflickr.com/142/3262?lock=3020715426766059",
    foundedAt: new Date("2027-07-13T14:08:10.050Z"),
    groupId: 42932846,
    memberCount: 120000,
    name: "SteamSets",
    privacy: "public",
    tag: "SETS",
    vanity: "steamsets",
  },
  owner: {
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
    level: 444903,
    look: {
      animatedAvatar: "<value>",
      avatarFrame: "<value>",
      background: "<value>",
      miniBackground: "<value>",
      nameEffect: "rainbow",
      themeColor: "#FF5733",
    },
    name: "steamsets",
    roles: [],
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
    xp: 770413,
  },
  rank: 1,
};
```

## Fields

| Field                                                                                          | Type                                                                                           | Required                                                                                       | Description                                                                                    | Example                                                                                        |
| ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `group`                                                                                        | [components.LeaderboardGroupsListGroup](../../models/components/leaderboardgroupslistgroup.md) | :heavy_check_mark:                                                                             | N/A                                                                                            |                                                                                                |
| `owner`                                                                                        | [components.PublicRowAccount](../../models/components/publicrowaccount.md)                     | :heavy_check_mark:                                                                             | N/A                                                                                            |                                                                                                |
| `rank`                                                                                         | *number*                                                                                       | :heavy_check_mark:                                                                             | 1 is first.                                                                                    | 1                                                                                              |