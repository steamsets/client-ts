# AdminGiveawaysUploadArtworkRequestBody

## Example Usage

```typescript
import { AdminGiveawaysUploadArtworkRequestBody } from "@steamsets/client-ts/models/components";

let value: AdminGiveawaysUploadArtworkRequestBody = {
  crop: {
    height: 399874,
    width: 833295,
    x: 911653,
    y: 308721,
  },
  product: "levels",
};
```

## Fields

| Field                                                                                                                                | Type                                                                                                                                 | Required                                                                                                                             | Description                                                                                                                          |
| ------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------ |
| `crop`                                                                                                                               | [components.AdminGiveawaysArtworkCrop](../../models/components/admingiveawaysartworkcrop.md)                                         | :heavy_check_mark:                                                                                                                   | N/A                                                                                                                                  |
| `giveawayId`                                                                                                                         | *string*                                                                                                                             | :heavy_minus_sign:                                                                                                                   | The giveaway the artwork is for, for the audit log. Empty for a giveaway that is not saved yet.                                      |
| `image`                                                                                                                              | *string*                                                                                                                             | :heavy_minus_sign:                                                                                                                   | A PNG, JPEG or WebP of at least 920 x 430 px and at most 5 MB. Send it or original.                                                  |
| `original`                                                                                                                           | *string*                                                                                                                             | :heavy_minus_sign:                                                                                                                   | The originalUrl of an earlier upload, for a new crop. Send it or image.                                                              |
| `product`                                                                                                                            | [components.AdminGiveawaysUploadArtworkRequestBodyProduct](../../models/components/admingiveawaysuploadartworkrequestbodyproduct.md) | :heavy_check_mark:                                                                                                                   | The product of the giveaway                                                                                                          |