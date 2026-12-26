# AdminAnnotation

## Example Usage

```typescript
import { AdminAnnotation } from "@steamsets/client-ts/models/components";

let value: AdminAnnotation = {
  action: "created",
  actor: {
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
    name: "<value>",
  },
  areas: [
    "<value 1>",
    "<value 2>",
    "<value 3>",
  ],
  at: new Date("2025-09-30T12:27:13.012Z"),
  id: "cloudflare:4f2a9c1e:9d3b7a20",
  kind: "bot_scorer",
  source: "cloudflare",
  title: "bot_scorer_cluster_enforce",
};
```

## Fields

| Field                                                                                            | Type                                                                                             | Required                                                                                         | Description                                                                                      | Example                                                                                          |
| ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ |
| `action`                                                                                         | [components.Action](../../models/components/action.md)                                           | :heavy_check_mark:                                                                               | What happened to the title                                                                       |                                                                                                  |
| `actor`                                                                                          | [components.AdminAnnotationActor](../../models/components/adminannotationactor.md)               | :heavy_minus_sign:                                                                               | N/A                                                                                              |                                                                                                  |
| `areas`                                                                                          | *string*[]                                                                                       | :heavy_check_mark:                                                                               | N/A                                                                                              |                                                                                                  |
| `at`                                                                                             | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)    | :heavy_check_mark:                                                                               | When it happened; a maintenance window's start                                                   |                                                                                                  |
| `detail`                                                                                         | *string*                                                                                         | :heavy_minus_sign:                                                                               | More of the record: a setting's old and new value, the staff member's reason                     |                                                                                                  |
| `endAt`                                                                                          | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)    | :heavy_minus_sign:                                                                               | When a span, such as a maintenance window, ended or ends                                         |                                                                                                  |
| `id`                                                                                             | *string*                                                                                         | :heavy_check_mark:                                                                               | Stable for the same record, to key a chart mark by                                               | cloudflare:4f2a9c1e:9d3b7a20                                                                     |
| `kind`                                                                                           | [components.AdminAnnotationKind](../../models/components/adminannotationkind.md)                 | :heavy_check_mark:                                                                               | N/A                                                                                              |                                                                                                  |
| `source`                                                                                         | *string*                                                                                         | :heavy_check_mark:                                                                               | The record it came from                                                                          | cloudflare                                                                                       |
| `title`                                                                                          | *string*                                                                                         | :heavy_check_mark:                                                                               | What changed, by name: a setting or flag key, a rule, a user agent, a role, a maintenance window | bot_scorer_cluster_enforce                                                                       |