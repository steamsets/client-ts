# LiveSubscribeGiveaway

## Example Usage

```typescript
import { LiveSubscribeGiveaway } from "@steamsets/client-ts/models/components";

let value: LiveSubscribeGiveaway = {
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
};
```

## Fields

| Field                                                                        | Type                                                                         | Required                                                                     | Description                                                                  |
| ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| `key`                                                                        | *string*                                                                     | :heavy_check_mark:                                                           | N/A                                                                          |
| `value`                                                                      | [components.EventGiveawayData](../../models/components/eventgiveawaydata.md) | :heavy_check_mark:                                                           | N/A                                                                          |