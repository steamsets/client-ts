# InventoryListItem

## Example Usage

```typescript
import { InventoryListItem } from "@steamsets/client-ts/models/components";

let value: InventoryListItem = {
  amount: 772015,
  app: {
    appId: 124997,
    name: "<value>",
  },
  classId: 891998,
  gems: 995206,
  isFoil: true,
  isMarketable: true,
  kind: "card",
  name: "<value>",
  priceCents: 273533,
};
```

## Fields

| Field                                                                                                                                   | Type                                                                                                                                    | Required                                                                                                                                | Description                                                                                                                             |
| --------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| `amount`                                                                                                                                | *number*                                                                                                                                | :heavy_check_mark:                                                                                                                      | Copies the account holds under this class id.                                                                                           |
| `app`                                                                                                                                   | [components.InventoryListApp](../../models/components/inventorylistapp.md)                                                              | :heavy_check_mark:                                                                                                                      | N/A                                                                                                                                     |
| `classId`                                                                                                                               | *number*                                                                                                                                | :heavy_check_mark:                                                                                                                      | The Steam class id the account holds, as in the inventory's classid.                                                                    |
| `gems`                                                                                                                                  | *number*                                                                                                                                | :heavy_check_mark:                                                                                                                      | Gems one copy turns into. When kind is unknown, 0 means that the value is not known.                                                    |
| `isFoil`                                                                                                                                | *boolean*                                                                                                                               | :heavy_check_mark:                                                                                                                      | N/A                                                                                                                                     |
| `isMarketable`                                                                                                                          | *boolean*                                                                                                                               | :heavy_check_mark:                                                                                                                      | N/A                                                                                                                                     |
| `kind`                                                                                                                                  | [components.InventoryListItemKind](../../models/components/inventorylistitemkind.md)                                                    | :heavy_check_mark:                                                                                                                      | As in item.get, or unknown for a class id SteamSets has no item for yet.                                                                |
| `name`                                                                                                                                  | *string*                                                                                                                                | :heavy_check_mark:                                                                                                                      | Empty when kind is unknown.                                                                                                             |
| `priceCents`                                                                                                                            | *number*                                                                                                                                | :heavy_check_mark:                                                                                                                      | Cheapest Steam market listing of one copy in US cents, 0 when there is none. When kind is unknown, 0 means that the price is not known. |