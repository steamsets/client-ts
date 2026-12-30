# BadgeListBadge

## Example Usage

```typescript
import { BadgeListBadge } from "@steamsets/client-ts/models/components";

let value: BadgeListBadge = {
  app: {
    appId: 86516,
    header: "<value>",
    icon: "<value>",
    name: "<value>",
  },
  badgeId: "bdg_01hr1zkwtren5vnssnf40y2xtp",
  contentFlags: [
    "<value 1>",
  ],
  image: "https://picsum.photos/seed/0l4E6nLK6/47/1413",
  isAutoTagged: false,
  level: 977721,
  name: "<value>",
  scarcity: 822356,
  steamBadgeId: 758191,
  tagIds: [
    "<value 1>",
    "<value 2>",
    "<value 3>",
  ],
  type: "normal",
  xp: 666801,
};
```

## Fields

| Field                                                                                                                   | Type                                                                                                                    | Required                                                                                                                | Description                                                                                                             | Example                                                                                                                 |
| ----------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| `app`                                                                                                                   | [components.BadgeListApp](../../models/components/badgelistapp.md)                                                      | :heavy_check_mark:                                                                                                      | N/A                                                                                                                     |                                                                                                                         |
| `badgeId`                                                                                                               | *string*                                                                                                                | :heavy_check_mark:                                                                                                      | The SteamSets id of this badge level. Link it as steamsets.com/apps/<appId>?badge=<badgeId>.                            | bdg_01hr1zkwtren5vnssnf40y2xtp                                                                                          |
| `contentFlags`                                                                                                          | *string*[]                                                                                                              | :heavy_check_mark:                                                                                                      | The app's content flags: adult, nudity, gore.                                                                           |                                                                                                                         |
| `image`                                                                                                                 | *string*                                                                                                                | :heavy_check_mark:                                                                                                      | The badge art.                                                                                                          |                                                                                                                         |
| `isAutoTagged`                                                                                                          | *boolean*                                                                                                               | :heavy_check_mark:                                                                                                      | tagIds hold AI guesses, because no reviewer has set a color or design yet.                                              |                                                                                                                         |
| `level`                                                                                                                 | *number*                                                                                                                | :heavy_check_mark:                                                                                                      | N/A                                                                                                                     |                                                                                                                         |
| `name`                                                                                                                  | *string*                                                                                                                | :heavy_check_mark:                                                                                                      | N/A                                                                                                                     |                                                                                                                         |
| `scarcity`                                                                                                              | *number*                                                                                                                | :heavy_check_mark:                                                                                                      | Holders of this level, as Steam counts them.                                                                            |                                                                                                                         |
| `steamBadgeId`                                                                                                          | *number*                                                                                                                | :heavy_check_mark:                                                                                                      | Steam's id of the badge, 0 for a sale or event tier.                                                                    |                                                                                                                         |
| `tagIds`                                                                                                                | *string*[]                                                                                                              | :heavy_check_mark:                                                                                                      | Tags from tag.list. Tags that SteamSets reviewers set, or the AI guesses while a badge has no reviewed color or design. |                                                                                                                         |
| `type`                                                                                                                  | [components.Type](../../models/components/type.md)                                                                      | :heavy_check_mark:                                                                                                      | N/A                                                                                                                     |                                                                                                                         |
| `xp`                                                                                                                    | *number*                                                                                                                | :heavy_check_mark:                                                                                                      | N/A                                                                                                                     |                                                                                                                         |