# InventoryListApp

## Example Usage

```typescript
import { InventoryListApp } from "@steamsets/client-ts/models/components";

let value: InventoryListApp = {
  appId: 467860,
  name: "<value>",
};
```

## Fields

| Field                                                | Type                                                 | Required                                             | Description                                          |
| ---------------------------------------------------- | ---------------------------------------------------- | ---------------------------------------------------- | ---------------------------------------------------- |
| `appId`                                              | *number*                                             | :heavy_check_mark:                                   | The app the item belongs to, 0 when it is not known. |
| `name`                                               | *string*                                             | :heavy_check_mark:                                   | N/A                                                  |