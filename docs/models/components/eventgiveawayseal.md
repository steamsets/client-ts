# EventGiveawaySeal

## Example Usage

```typescript
import { EventGiveawaySeal } from "@steamsets/client-ts/models/components";

let value: EventGiveawaySeal = {
  commitment: "<value>",
  committedAt: 757717,
  entriesHash: "<value>",
};
```

## Fields

| Field                                                                                                               | Type                                                                                                                | Required                                                                                                            | Description                                                                                                         |
| ------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| `commitment`                                                                                                        | *string*                                                                                                            | :heavy_check_mark:                                                                                                  | SHA-256 over the scheme, the giveaway id, the round, the winner count and entriesHash, one per line; lowercase hex. |
| `committedAt`                                                                                                       | *number*                                                                                                            | :heavy_check_mark:                                                                                                  | When the commitment was timestamped, in unix milliseconds.                                                          |
| `entriesHash`                                                                                                       | *string*                                                                                                            | :heavy_check_mark:                                                                                                  | SHA-256 over the eligible account ids, ascending, as decimal joined by newlines; lowercase hex.                     |