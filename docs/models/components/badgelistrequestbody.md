# BadgeListRequestBody

## Example Usage

```typescript
import { BadgeListRequestBody } from "@steamsets/client-ts/models/components";

let value: BadgeListRequestBody = {
  cursor: "eyJvIjoxMDAsImgiOiI0ZjJhIn0",
  filters: {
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
  },
  query: "cat",
  sort: {
    by: "scarcity",
  },
};
```

## Fields

| Field                                                                                                                                                                                       | Type                                                                                                                                                                                        | Required                                                                                                                                                                                    | Description                                                                                                                                                                                 | Example                                                                                                                                                                                     |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `cursor`                                                                                                                                                                                    | *string*                                                                                                                                                                                    | :heavy_minus_sign:                                                                                                                                                                          | The nextCursor of the previous page, sent with the same query, filters and sort. Leave it out for the first page.                                                                           | eyJvIjoxMDAsImgiOiI0ZjJhIn0                                                                                                                                                                 |
| `filters`                                                                                                                                                                                   | [components.BadgeListFilters](../../models/components/badgelistfilters.md)                                                                                                                  | :heavy_minus_sign:                                                                                                                                                                          | N/A                                                                                                                                                                                         | {<br/>"appId": {<br/>"is": [<br/>730<br/>]<br/>},<br/>"contentFlag": {<br/>"hasNone": [<br/>"adult",<br/>"nudity"<br/>]<br/>},<br/>"level": {<br/>"gte": 1,<br/>"lte": 5<br/>},<br/>"tagId": {<br/>"hasAny": [<br/>"bcl_red"<br/>]<br/>},<br/>"type": {<br/>"isNot": [<br/>"sale"<br/>]<br/>}<br/>} |
| `limit`                                                                                                                                                                                     | *number*                                                                                                                                                                                    | :heavy_minus_sign:                                                                                                                                                                          | Badges per page.                                                                                                                                                                            | 100                                                                                                                                                                                         |
| `query`                                                                                                                                                                                     | *string*                                                                                                                                                                                    | :heavy_minus_sign:                                                                                                                                                                          | Words to find in the badge name or the app name. Typos are forgiven.                                                                                                                        | cat                                                                                                                                                                                         |
| `sort`                                                                                                                                                                                      | [components.BadgeListSort](../../models/components/badgelistsort.md)                                                                                                                        | :heavy_minus_sign:                                                                                                                                                                          | N/A                                                                                                                                                                                         | {<br/>"by": "scarcity",<br/>"order": "asc"<br/>}                                                                                                                                            |