# AdminDiscordLinkConfirmRequestBody

## Example Usage

```typescript
import { AdminDiscordLinkConfirmRequestBody } from "@steamsets/client-ts/models/components";

let value: AdminDiscordLinkConfirmRequestBody = {
  discordUserId: "80351110224678912",
};
```

## Fields

| Field                                                                                                                | Type                                                                                                                 | Required                                                                                                             | Description                                                                                                          | Example                                                                                                              |
| -------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- |
| `discordUserId`                                                                                                      | *string*                                                                                                             | :heavy_check_mark:                                                                                                   | The Discord user id you saw connected to your account. The confirmation is refused when another one is connected now | 80351110224678912                                                                                                    |