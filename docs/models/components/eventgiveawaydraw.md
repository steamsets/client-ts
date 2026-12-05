# EventGiveawayDraw

## Example Usage

```typescript
import { EventGiveawayDraw } from "@steamsets/client-ts/models/components";

let value: EventGiveawayDraw = {
  chainHash: "<value>",
  drawnAt: 339593,
  round: 673288,
  scheme: "<value>",
  seed: "<value>",
  signature: "<value>",
};
```

## Fields

| Field                                                                                                                                           | Type                                                                                                                                            | Required                                                                                                                                        | Description                                                                                                                                     |
| ----------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| `chainHash`                                                                                                                                     | *string*                                                                                                                                        | :heavy_check_mark:                                                                                                                              | The drand chain the round is from.                                                                                                              |
| `drawnAt`                                                                                                                                       | *number*                                                                                                                                        | :heavy_check_mark:                                                                                                                              | When the winners were picked, in unix milliseconds.                                                                                             |
| `round`                                                                                                                                         | *number*                                                                                                                                        | :heavy_check_mark:                                                                                                                              | The drand quicknet round.                                                                                                                       |
| `scheme`                                                                                                                                        | *string*                                                                                                                                        | :heavy_check_mark:                                                                                                                              | The draw scheme. An entrant's score is HMAC-SHA256(seed, "<scheme>\|<giveaway id>\|<entriesHash>\|<account id>"); the lowest scores win, in order. |
| `seed`                                                                                                                                          | *string*                                                                                                                                        | :heavy_check_mark:                                                                                                                              | SHA-256 of the signature bytes, lowercase hex: the HMAC key of every score.                                                                     |
| `signature`                                                                                                                                     | *string*                                                                                                                                        | :heavy_check_mark:                                                                                                                              | The round's BLS signature, lowercase hex.                                                                                                       |