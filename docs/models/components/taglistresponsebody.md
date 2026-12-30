# TagListResponseBody

## Example Usage

```typescript
import { TagListResponseBody } from "@steamsets/client-ts/models/components";

let value: TagListResponseBody = {
  dollarSchema: "https://api.steamsets.com/schemas/TagListResponseBody.json",
  nextCursor: "<value>",
  tags: [],
};
```

## Fields

| Field                                                            | Type                                                             | Required                                                         | Description                                                      | Example                                                          |
| ---------------------------------------------------------------- | ---------------------------------------------------------------- | ---------------------------------------------------------------- | ---------------------------------------------------------------- | ---------------------------------------------------------------- |
| `dollarSchema`                                                   | *string*                                                         | :heavy_minus_sign:                                               | A URL to the JSON Schema for this object.                        | https://api.steamsets.com/schemas/TagListResponseBody.json       |
| `nextCursor`                                                     | *string*                                                         | :heavy_check_mark:                                               | Send it as cursor for the next page. Null on the last page.      |                                                                  |
| `tags`                                                           | [components.TagListTag](../../models/components/taglisttag.md)[] | :heavy_check_mark:                                               | Tags by tagId.                                                   |                                                                  |