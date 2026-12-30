# BadgeListApp

## Example Usage

```typescript
import { BadgeListApp } from "@steamsets/client-ts/models/components";

let value: BadgeListApp = {
  appId: 307608,
  header: "<value>",
  icon: "<value>",
  name: "<value>",
};
```

## Fields

| Field                                                                              | Type                                                                               | Required                                                                           | Description                                                                        |
| ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| `appId`                                                                            | *number*                                                                           | :heavy_check_mark:                                                                 | N/A                                                                                |
| `header`                                                                           | *string*                                                                           | :heavy_check_mark:                                                                 | The app's 460×215 store header. Null for a sale or event, which has no store page. |
| `icon`                                                                             | *string*                                                                           | :heavy_check_mark:                                                                 | The app's 32×32 icon. Null when Steam has none, as for a sale or event.            |
| `name`                                                                             | *string*                                                                           | :heavy_check_mark:                                                                 | N/A                                                                                |