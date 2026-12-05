# EventGiveaway

## Example Usage

```typescript
import { EventGiveaway } from "@steamsets/client-ts/models/operations";

let value: EventGiveaway = {
  data: {
    key: "<key>",
    value: {
      closesAt: 33900,
      description: "provided how safe",
      drawAt: 582412,
      drawRound: 805807,
      entryCount: 120891,
      id: "<id>",
      prizes: null,
      state: "closed",
      title: "<value>",
      version: 7729,
    },
  },
  event: "giveaway",
};
```

## Fields

| Field                                                                                | Type                                                                                 | Required                                                                             | Description                                                                          |
| ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ |
| `data`                                                                               | [components.LiveSubscribeGiveaway](../../models/components/livesubscribegiveaway.md) | :heavy_check_mark:                                                                   | N/A                                                                                  |
| `event`                                                                              | *"giveaway"*                                                                         | :heavy_check_mark:                                                                   | The event name.                                                                      |
| `id`                                                                                 | *string*                                                                             | :heavy_minus_sign:                                                                   | The event ID.                                                                        |
| `retry`                                                                              | *number*                                                                             | :heavy_minus_sign:                                                                   | The retry time in milliseconds.                                                      |