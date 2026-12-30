# BadgeListTypeFilter

## Example Usage

```typescript
import { BadgeListTypeFilter } from "@steamsets/client-ts/models/components";

let value: BadgeListTypeFilter = {};
```

## Fields

| Field                                                  | Type                                                   | Required                                               | Description                                            |
| ------------------------------------------------------ | ------------------------------------------------------ | ------------------------------------------------------ | ------------------------------------------------------ |
| `is`                                                   | [components.Is](../../models/components/is.md)[]       | :heavy_minus_sign:                                     | Keep badges of one of these types.                     |
| `isNot`                                                | [components.IsNot](../../models/components/isnot.md)[] | :heavy_minus_sign:                                     | Remove badges of these types.                          |