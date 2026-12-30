# BadgeListSort

## Example Usage

```typescript
import { BadgeListSort } from "@steamsets/client-ts/models/components";

let value: BadgeListSort = {
  by: "scarcity",
};
```

## Fields

| Field                                                                        | Type                                                                         | Required                                                                     | Description                                                                  |
| ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| `by`                                                                         | [components.By](../../models/components/by.md)                               | :heavy_check_mark:                                                           | relevance needs a query. app is app id, then normal before foil, then level. |
| `order`                                                                      | [components.Order](../../models/components/order.md)                         | :heavy_minus_sign:                                                           | Ignored for relevance.                                                       |