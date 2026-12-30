# BadgeListFilters

## Example Usage

```typescript
import { BadgeListFilters } from "@steamsets/client-ts/models/components";

let value: BadgeListFilters = {
  appId: {
    is: [
      730,
    ],
  },
  contentFlag: {
    hasNone: [
      "adult",
      "nudity",
    ],
  },
  level: {
    gte: 1,
    lte: 5,
  },
  tagId: {
    hasAny: [
      "bcl_red",
    ],
  },
  type: {
    isNot: [
      "sale",
    ],
  },
};
```

## Fields

| Field                                                                            | Type                                                                             | Required                                                                         | Description                                                                      |
| -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- |
| `appId`                                                                          | [components.BadgeListAppFilter](../../models/components/badgelistappfilter.md)   | :heavy_minus_sign:                                                               | N/A                                                                              |
| `badgeId`                                                                        | [components.BadgeListIDFilter](../../models/components/badgelistidfilter.md)     | :heavy_minus_sign:                                                               | N/A                                                                              |
| `contentFlag`                                                                    | [components.BadgeListSetFilter](../../models/components/badgelistsetfilter.md)   | :heavy_minus_sign:                                                               | N/A                                                                              |
| `level`                                                                          | [components.BadgeListIntFilter](../../models/components/badgelistintfilter.md)   | :heavy_minus_sign:                                                               | N/A                                                                              |
| `scarcity`                                                                       | [components.BadgeListIntFilter](../../models/components/badgelistintfilter.md)   | :heavy_minus_sign:                                                               | N/A                                                                              |
| `tagId`                                                                          | [components.BadgeListSetFilter](../../models/components/badgelistsetfilter.md)   | :heavy_minus_sign:                                                               | N/A                                                                              |
| `type`                                                                           | [components.BadgeListTypeFilter](../../models/components/badgelisttypefilter.md) | :heavy_minus_sign:                                                               | N/A                                                                              |
| `xp`                                                                             | [components.BadgeListIntFilter](../../models/components/badgelistintfilter.md)   | :heavy_minus_sign:                                                               | N/A                                                                              |