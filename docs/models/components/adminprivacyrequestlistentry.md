# AdminPrivacyRequestListEntry

## Example Usage

```typescript
import { AdminPrivacyRequestListEntry } from "@steamsets/client-ts/models/components";

let value: AdminPrivacyRequestListEntry = {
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
  appliedAt: new Date("2026-12-03T09:00:05Z"),
  comment: "I don't want people looking up my profile",
  decision: null,
  dueAt: new Date("2026-12-31T13:00:00Z"),
  id: "prq_3xq9fA2bC",
  receivedAt: new Date("2026-12-01T13:00:00Z"),
  source: "site",
  status: "pending",
  ticket: "tkt_3xq9fA2bC",
};
```

## Fields

| Field                                                                                                          | Type                                                                                                           | Required                                                                                                       | Description                                                                                                    | Example                                                                                                        |
| -------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| `account`                                                                                                      | [components.LeaderboardAccount](../../models/components/leaderboardaccount.md)                                 | :heavy_check_mark:                                                                                             | N/A                                                                                                            |                                                                                                                |
| `appliedAt`                                                                                                    | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)                  | :heavy_check_mark:                                                                                             | When the approved request removed the account. Null until then                                                 | 2026-12-03T09:00:05Z                                                                                           |
| `comment`                                                                                                      | *string*                                                                                                       | :heavy_check_mark:                                                                                             | Why the person wants off SteamSets, in their words                                                             | I don't want people looking up my profile                                                                      |
| `decision`                                                                                                     | [components.AdminPrivacyRequestListDecision](../../models/components/adminprivacyrequestlistdecision.md)       | :heavy_check_mark:                                                                                             | N/A                                                                                                            |                                                                                                                |
| `dueAt`                                                                                                        | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)                  | :heavy_check_mark:                                                                                             | When staff must have approved, one month after it arrived                                                      | 2026-12-31T13:00:00Z                                                                                           |
| `id`                                                                                                           | *string*                                                                                                       | :heavy_check_mark:                                                                                             | Public id of the request                                                                                       | prq_3xq9fA2bC                                                                                                  |
| `receivedAt`                                                                                                   | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)                  | :heavy_check_mark:                                                                                             | When the request arrived                                                                                       | 2026-12-01T13:00:00Z                                                                                           |
| `source`                                                                                                       | [components.AdminPrivacyRequestListEntrySource](../../models/components/adminprivacyrequestlistentrysource.md) | :heavy_check_mark:                                                                                             | email when the person came from a support auto-reply, site otherwise                                           |                                                                                                                |
| `status`                                                                                                       | [components.AdminPrivacyRequestListEntryStatus](../../models/components/adminprivacyrequestlistentrystatus.md) | :heavy_check_mark:                                                                                             | pending until staff approve                                                                                    |                                                                                                                |
| `ticket`                                                                                                       | *string*                                                                                                       | :heavy_check_mark:                                                                                             | Public id of the support ticket whose auto-reply linked the form. Null for site requests                       | tkt_3xq9fA2bC                                                                                                  |