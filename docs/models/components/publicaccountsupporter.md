# PublicAccountSupporter

## Example Usage

```typescript
import { PublicAccountSupporter } from "@steamsets/client-ts/models/components";

let value: PublicAccountSupporter = {
  isActive: false,
  months: 569735,
  streak: 272676,
};
```

## Fields

| Field                                                                     | Type                                                                      | Required                                                                  | Description                                                               |
| ------------------------------------------------------------------------- | ------------------------------------------------------------------------- | ------------------------------------------------------------------------- | ------------------------------------------------------------------------- |
| `isActive`                                                                | *boolean*                                                                 | :heavy_check_mark:                                                        | Donated this month.                                                       |
| `months`                                                                  | *number*                                                                  | :heavy_check_mark:                                                        | Months supported so far, the current one included.                        |
| `streak`                                                                  | *number*                                                                  | :heavy_check_mark:                                                        | The support streak the account picked, 1 to 10, or 0 when it picked none. |