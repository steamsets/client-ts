# AdminGiveawaysArtworkCrop

## Example Usage

```typescript
import { AdminGiveawaysArtworkCrop } from "@steamsets/client-ts/models/components";

let value: AdminGiveawaysArtworkCrop = {
  height: 722407,
  width: 813658,
  x: 119328,
  y: 651923,
};
```

## Fields

| Field                                | Type                                 | Required                             | Description                          |
| ------------------------------------ | ------------------------------------ | ------------------------------------ | ------------------------------------ |
| `height`                             | *number*                             | :heavy_check_mark:                   | At least 430                         |
| `width`                              | *number*                             | :heavy_check_mark:                   | At least 920, in the 920 x 430 shape |
| `x`                                  | *number*                             | :heavy_check_mark:                   | The left edge, in original pixels    |
| `y`                                  | *number*                             | :heavy_check_mark:                   | The top edge, in original pixels     |