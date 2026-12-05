# AdminGiveawaysUploadArtworkResponseBody

## Example Usage

```typescript
import { AdminGiveawaysUploadArtworkResponseBody } from "@steamsets/client-ts/models/components";

let value: AdminGiveawaysUploadArtworkResponseBody = {
  dollarSchema:
    "https://api.steamsets.com/schemas/AdminGiveawaysUploadArtworkResponseBody.json",
  crop: {
    height: 399874,
    width: 833295,
    x: 911653,
    y: 308721,
  },
  originalHeight: 119173,
  originalUrl: "https://rough-institute.org/",
  originalWidth: 297289,
  url: "https://growing-jet.com",
};
```

## Fields

| Field                                                                                        | Type                                                                                         | Required                                                                                     | Description                                                                                  | Example                                                                                      |
| -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `dollarSchema`                                                                               | *string*                                                                                     | :heavy_minus_sign:                                                                           | A URL to the JSON Schema for this object.                                                    | https://api.steamsets.com/schemas/AdminGiveawaysUploadArtworkResponseBody.json               |
| `crop`                                                                                       | [components.AdminGiveawaysArtworkCrop](../../models/components/admingiveawaysartworkcrop.md) | :heavy_check_mark:                                                                           | N/A                                                                                          |                                                                                              |
| `originalHeight`                                                                             | *number*                                                                                     | :heavy_check_mark:                                                                           | N/A                                                                                          |                                                                                              |
| `originalUrl`                                                                                | *string*                                                                                     | :heavy_check_mark:                                                                           | The original, kept for a new crop                                                            |                                                                                              |
| `originalWidth`                                                                              | *number*                                                                                     | :heavy_check_mark:                                                                           | N/A                                                                                          |                                                                                              |
| `url`                                                                                        | *string*                                                                                     | :heavy_check_mark:                                                                           | The crop, 1840 x 860 or 920 x 430                                                            |                                                                                              |