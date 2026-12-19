# AdminDiscordLinkConfirmation

## Example Usage

```typescript
import { AdminDiscordLinkConfirmation } from "@steamsets/client-ts/models/components";

let value: AdminDiscordLinkConfirmation = {
  confirmedAt: new Date("2024-09-06T01:37:05.333Z"),
  discordUserId: "80351110224678912",
};
```

## Fields

| Field                                                                                         | Type                                                                                          | Required                                                                                      | Description                                                                                   | Example                                                                                       |
| --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `confirmedAt`                                                                                 | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date) | :heavy_check_mark:                                                                            | When you confirmed it                                                                         |                                                                                               |
| `discordUserId`                                                                               | *string*                                                                                      | :heavy_check_mark:                                                                            | The Discord user id you confirmed                                                             | 80351110224678912                                                                             |