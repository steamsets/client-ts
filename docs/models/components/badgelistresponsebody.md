# BadgeListResponseBody

## Example Usage

```typescript
import { BadgeListResponseBody } from "@steamsets/client-ts/models/components";

let value: BadgeListResponseBody = {
  dollarSchema: "https://api.steamsets.com/schemas/BadgeListResponseBody.json",
  badges: [],
  nextCursor: "<value>",
};
```

## Fields

| Field                                                                    | Type                                                                     | Required                                                                 | Description                                                              | Example                                                                  |
| ------------------------------------------------------------------------ | ------------------------------------------------------------------------ | ------------------------------------------------------------------------ | ------------------------------------------------------------------------ | ------------------------------------------------------------------------ |
| `dollarSchema`                                                           | *string*                                                                 | :heavy_minus_sign:                                                       | A URL to the JSON Schema for this object.                                | https://api.steamsets.com/schemas/BadgeListResponseBody.json             |
| `badges`                                                                 | [components.BadgeListBadge](../../models/components/badgelistbadge.md)[] | :heavy_check_mark:                                                       | N/A                                                                      |                                                                          |
| `nextCursor`                                                             | *string*                                                                 | :heavy_check_mark:                                                       | Send it as cursor for the next page. Null on the last page.              |                                                                          |