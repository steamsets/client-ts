# TagListTag

## Example Usage

```typescript
import { TagListTag } from "@steamsets/client-ts/models/components";

let value: TagListTag = {
  color: {
    family: "red",
    hexes: [
      "#E5484D",
    ],
  },
  kind: "metadata",
  name: "Red",
  tagId: "bcl_red",
};
```

## Fields

| Field                                                                                                             | Type                                                                                                              | Required                                                                                                          | Description                                                                                                       | Example                                                                                                           |
| ----------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| `color`                                                                                                           | [components.TagListColor](../../models/components/taglistcolor.md)                                                | :heavy_minus_sign:                                                                                                | N/A                                                                                                               |                                                                                                                   |
| `kind`                                                                                                            | [components.TagListTagKind](../../models/components/taglisttagkind.md)                                            | :heavy_check_mark:                                                                                                | color: a color in the badge image. design: what the image shows. metadata: a fact about the badge, not its image. |                                                                                                                   |
| `name`                                                                                                            | *string*                                                                                                          | :heavy_check_mark:                                                                                                | N/A                                                                                                               | Red                                                                                                               |
| `tagId`                                                                                                           | *string*                                                                                                          | :heavy_check_mark:                                                                                                | The SteamSets id of the tag.                                                                                      | bcl_red                                                                                                           |