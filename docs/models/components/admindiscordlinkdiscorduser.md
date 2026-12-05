# AdminDiscordLinkDiscordUser

## Example Usage

```typescript
import { AdminDiscordLinkDiscordUser } from "@steamsets/client-ts/models/components";

let value: AdminDiscordLinkDiscordUser = {
  avatar: "https://cdn.discordapp.com/avatars/80351110224678912/a_1b2c3d.webp",
  id: "80351110224678912",
  username: "flo",
};
```

## Fields

| Field                                                                          | Type                                                                           | Required                                                                       | Description                                                                    | Example                                                                        |
| ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ |
| `avatar`                                                                       | *string*                                                                       | :heavy_check_mark:                                                             | The Discord avatar URL, as Discord sent it when the account was last connected | https://cdn.discordapp.com/avatars/80351110224678912/a_1b2c3d.webp             |
| `id`                                                                           | *string*                                                                       | :heavy_check_mark:                                                             | The Discord user id                                                            | 80351110224678912                                                              |
| `username`                                                                     | *string*                                                                       | :heavy_check_mark:                                                             | The Discord username, as Discord sent it when the account was last connected   | flo                                                                            |