# AdminPrivacyRequestListCounts

## Example Usage

```typescript
import { AdminPrivacyRequestListCounts } from "@steamsets/client-ts/models/components";

let value: AdminPrivacyRequestListCounts = {
  approved: 30,
  overdue: 1,
  pending: 4,
};
```

## Fields

| Field                                | Type                                 | Required                             | Description                          | Example                              |
| ------------------------------------ | ------------------------------------ | ------------------------------------ | ------------------------------------ | ------------------------------------ |
| `approved`                           | *number*                             | :heavy_check_mark:                   | Approved requests                    | 30                                   |
| `overdue`                            | *number*                             | :heavy_check_mark:                   | Pending requests past their due date | 1                                    |
| `pending`                            | *number*                             | :heavy_check_mark:                   | Requests waiting for approval        | 4                                    |