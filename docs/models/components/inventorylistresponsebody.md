# InventoryListResponseBody

## Example Usage

```typescript
import { InventoryListResponseBody } from "@steamsets/client-ts/models/components";

let value: InventoryListResponseBody = {
  dollarSchema:
    "https://api.steamsets.com/schemas/InventoryListResponseBody.json",
  account: {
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
    level: 134299,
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
    xp: 166560,
  },
  inventoryUpdatedAt: new Date("2025-11-02T15:24:35.516Z"),
  isRefreshing: false,
  items: [],
  nextCursor: null,
};
```

## Fields

| Field                                                                                                                                                          | Type                                                                                                                                                           | Required                                                                                                                                                       | Description                                                                                                                                                    | Example                                                                                                                                                        |
| -------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `dollarSchema`                                                                                                                                                 | *string*                                                                                                                                                       | :heavy_minus_sign:                                                                                                                                             | A URL to the JSON Schema for this object.                                                                                                                      | https://api.steamsets.com/schemas/InventoryListResponseBody.json                                                                                               |
| `account`                                                                                                                                                      | [components.PublicAccount](../../models/components/publicaccount.md)                                                                                           | :heavy_check_mark:                                                                                                                                             | N/A                                                                                                                                                            |                                                                                                                                                                |
| `inventoryUpdatedAt`                                                                                                                                           | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)                                                                  | :heavy_check_mark:                                                                                                                                             | When SteamSets last read the inventory from Steam. Null when it never has, as for a private inventory.                                                         |                                                                                                                                                                |
| `isRefreshing`                                                                                                                                                 | *boolean*                                                                                                                                                      | :heavy_check_mark:                                                                                                                                             | Whether a new read of the inventory from Steam is running or next in line. It is false again when that read ends, whether or not Steam gave the inventory out. |                                                                                                                                                                |
| `items`                                                                                                                                                        | [components.InventoryListItem](../../models/components/inventorylistitem.md)[]                                                                                 | :heavy_check_mark:                                                                                                                                             | By class id. No class id comes twice.                                                                                                                          |                                                                                                                                                                |
| `nextCursor`                                                                                                                                                   | *string*                                                                                                                                                       | :heavy_check_mark:                                                                                                                                             | Send it as cursor for the next page. Null on the last page.                                                                                                    |                                                                                                                                                                |