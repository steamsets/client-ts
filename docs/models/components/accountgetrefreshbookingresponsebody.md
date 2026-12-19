# AccountGetRefreshBookingResponseBody

## Example Usage

```typescript
import { AccountGetRefreshBookingResponseBody } from "@steamsets/client-ts/models/components";

let value: AccountGetRefreshBookingResponseBody = {
  dollarSchema:
    "https://api.steamsets.com/schemas/AccountGetRefreshBookingResponseBody.json",
  bookedFor: new Date("2026-11-29T14:10:00Z"),
  queued: false,
};
```

## Fields

| Field                                                                                         | Type                                                                                          | Required                                                                                      | Description                                                                                   | Example                                                                                       |
| --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `dollarSchema`                                                                                | *string*                                                                                      | :heavy_minus_sign:                                                                            | A URL to the JSON Schema for this object.                                                     | https://api.steamsets.com/schemas/AccountGetRefreshBookingResponseBody.json                   |
| `bookedFor`                                                                                   | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date) | :heavy_check_mark:                                                                            | When the booked refresh is queued, or was. Null when you have no booking for the account      | 2026-11-29T14:10:00Z                                                                          |
| `queued`                                                                                      | *boolean*                                                                                     | :heavy_check_mark:                                                                            | Whether the refresh is queued and you are told when it finishes                               | false                                                                                         |