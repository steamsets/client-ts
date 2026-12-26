# DonationsListMonthSource

## Example Usage

```typescript
import { DonationsListMonthSource } from "@steamsets/client-ts/models/components";

let value: DonationsListMonthSource = {
  cents: 108256,
  donations: 3,
  source: "manual",
};
```

## Fields

| Field                                                                                                  | Type                                                                                                   | Required                                                                                               | Description                                                                                            | Example                                                                                                |
| ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ |
| `cents`                                                                                                | *number*                                                                                               | :heavy_check_mark:                                                                                     | What this source added to the month, in US cents.                                                      | 108256                                                                                                 |
| `donations`                                                                                            | *number*                                                                                               | :heavy_check_mark:                                                                                     | How many paid rows this source has in the month.                                                       | 3                                                                                                      |
| `source`                                                                                               | [components.DonationsListMonthSourceSource](../../models/components/donationslistmonthsourcesource.md) | :heavy_check_mark:                                                                                     | Where the money came from. manual is a staff credit in the admin account editor.                       |                                                                                                        |