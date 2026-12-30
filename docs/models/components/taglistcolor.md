# TagListColor

## Example Usage

```typescript
import { TagListColor } from "@steamsets/client-ts/models/components";

let value: TagListColor = {
  family: "red",
  hexes: [
    "#E5484D",
  ],
};
```

## Fields

| Field                                                                           | Type                                                                            | Required                                                                        | Description                                                                     | Example                                                                         |
| ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| `family`                                                                        | *string*                                                                        | :heavy_check_mark:                                                              | The color family steamsets.com groups this color under.                         | red                                                                             |
| `hexes`                                                                         | *string*[]                                                                      | :heavy_check_mark:                                                              | The color as CSS hex colors. A pattern color such as Rainbow has more than one. | [<br/>"#E5484D"<br/>]                                                           |