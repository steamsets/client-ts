# AccountListTradeSwapsCard

## Example Usage

```typescript
import { AccountListTradeSwapsCard } from "@steamsets/client-ts/models/components";

let value: AccountListTradeSwapsCard = {
  appId: 351979,
  appName: "<value>",
  classId: 27008,
  icon: "<value>",
  isFoil: false,
  name: "<value>",
  type: 903541,
};
```

## Fields

| Field                                                           | Type                                                            | Required                                                        | Description                                                     |
| --------------------------------------------------------------- | --------------------------------------------------------------- | --------------------------------------------------------------- | --------------------------------------------------------------- |
| `appId`                                                         | *number*                                                        | :heavy_check_mark:                                              | N/A                                                             |
| `appName`                                                       | *string*                                                        | :heavy_check_mark:                                              | N/A                                                             |
| `classId`                                                       | *number*                                                        | :heavy_check_mark:                                              | N/A                                                             |
| `icon`                                                          | *string*                                                        | :heavy_check_mark:                                              | Steam economy image hash, or a full URL                         |
| `isFoil`                                                        | *boolean*                                                       | :heavy_check_mark:                                              | N/A                                                             |
| `name`                                                          | *string*                                                        | :heavy_check_mark:                                              | N/A                                                             |
| `type`                                                          | *number*                                                        | :heavy_check_mark:                                              | Trading item type: 1 and 2 are normal cards, 3 and 4 foil cards |