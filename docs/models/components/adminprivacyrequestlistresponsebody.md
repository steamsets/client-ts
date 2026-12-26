# AdminPrivacyRequestListResponseBody

## Example Usage

```typescript
import { AdminPrivacyRequestListResponseBody } from "@steamsets/client-ts/models/components";

let value: AdminPrivacyRequestListResponseBody = {
  dollarSchema:
    "https://api.steamsets.com/schemas/AdminPrivacyRequestListResponseBody.json",
  counts: {
    approved: 30,
    overdue: 1,
    pending: 4,
  },
  requests: [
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
      appliedAt: new Date("2026-12-03T09:00:05Z"),
      comment: "I don't want people looking up my profile",
      decision: {
        at: new Date("2026-12-03T09:00:00Z"),
        by: {
          animatedAvatar: "<value>",
          apps: 123456,
          avatar: "f1a1d2c3d0c9d1e1f2f3f4f5f6f7f8f9",
          avatarFrame: "<value>",
          awardsGiven: 123456,
          awardsReceived: 123456,
          background: "<value>",
          badges: 123456,
          bans: 110957,
          city: {
            name: "Bad Krozingen",
          },
          country: null,
          createdAt: new Date("2023-01-01T00:00:00Z"),
          donated: 123456,
          economyBan: "steam",
          foilBadges: 123456,
          friends: 123456,
          gameBans: 843534,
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
          steamSetsScore: 58648,
          steamSetsVanity: "steamsets",
          steamVanity: "steamsets",
          supporter: {
            active: true,
            months: 3,
            streak: 0,
          },
          themeColor: "#FF5733",
          vacBans: 840591,
          xp: 123456,
        },
      },
      dueAt: new Date("2026-12-31T13:00:00Z"),
      id: "prq_3xq9fA2bC",
      receivedAt: new Date("2026-12-01T13:00:00Z"),
      source: "email",
      status: "pending",
      ticket: "tkt_3xq9fA2bC",
    },
  ],
  total: 4,
};
```

## Fields

| Field                                                                                                | Type                                                                                                 | Required                                                                                             | Description                                                                                          | Example                                                                                              |
| ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `dollarSchema`                                                                                       | *string*                                                                                             | :heavy_minus_sign:                                                                                   | A URL to the JSON Schema for this object.                                                            | https://api.steamsets.com/schemas/AdminPrivacyRequestListResponseBody.json                           |
| `counts`                                                                                             | [components.AdminPrivacyRequestListCounts](../../models/components/adminprivacyrequestlistcounts.md) | :heavy_check_mark:                                                                                   | N/A                                                                                                  |                                                                                                      |
| `requests`                                                                                           | [components.AdminPrivacyRequestListEntry](../../models/components/adminprivacyrequestlistentry.md)[] | :heavy_check_mark:                                                                                   | The requests on this page                                                                            |                                                                                                      |
| `total`                                                                                              | *number*                                                                                             | :heavy_check_mark:                                                                                   | How many requests match the status and accountIds                                                    | 4                                                                                                    |