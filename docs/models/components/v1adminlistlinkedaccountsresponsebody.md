# V1AdminListLinkedAccountsResponseBody

## Example Usage

```typescript
import { V1AdminListLinkedAccountsResponseBody } from "@steamsets/client-ts/models/components";

let value: V1AdminListLinkedAccountsResponseBody = {
  dollarSchema:
    "https://api.steamsets.com/schemas/V1AdminListLinkedAccountsResponseBody.json",
  accounts: [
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
      matches: [
        {
          holders: 2,
          kind: "hw",
          lastSeen: new Date("2026-12-01T12:00:00Z"),
          sessions: 4,
        },
      ],
    },
  ],
  hiddenKeys: [
    {
      holders: 140,
      kind: "network",
    },
  ],
};
```

## Fields

| Field                                                                                                    | Type                                                                                                     | Required                                                                                                 | Description                                                                                              | Example                                                                                                  |
| -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| `dollarSchema`                                                                                           | *string*                                                                                                 | :heavy_minus_sign:                                                                                       | A URL to the JSON Schema for this object.                                                                | https://api.steamsets.com/schemas/V1AdminListLinkedAccountsResponseBody.json                             |
| `accounts`                                                                                               | [components.V1AdminLinkedAccount](../../models/components/v1adminlinkedaccount.md)[]                     | :heavy_check_mark:                                                                                       | The linked accounts, those with the most kinds of key in common first                                    |                                                                                                          |
| `hiddenKeys`                                                                                             | [components.V1AdminLinkedAccountsHiddenKey](../../models/components/v1adminlinkedaccountshiddenkey.md)[] | :heavy_check_mark:                                                                                       | The account's keys that more than 20 accounts hold, which link no one                                    |                                                                                                          |