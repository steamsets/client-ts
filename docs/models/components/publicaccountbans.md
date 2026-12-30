# PublicAccountBans

## Example Usage

```typescript
import { PublicAccountBans } from "@steamsets/client-ts/models/components";

let value: PublicAccountBans = {
  economy: "none",
  game: 564919,
  total: 658592,
  vac: 253382,
};
```

## Fields

| Field                                                | Type                                                 | Required                                             | Description                                          | Example                                              |
| ---------------------------------------------------- | ---------------------------------------------------- | ---------------------------------------------------- | ---------------------------------------------------- | ---------------------------------------------------- |
| `economy`                                            | *string*                                             | :heavy_check_mark:                                   | Steam's economy ban state, empty when there is none. | none                                                 |
| `game`                                               | *number*                                             | :heavy_check_mark:                                   | N/A                                                  |                                                      |
| `total`                                              | *number*                                             | :heavy_check_mark:                                   | N/A                                                  |                                                      |
| `vac`                                                | *number*                                             | :heavy_check_mark:                                   | N/A                                                  |                                                      |