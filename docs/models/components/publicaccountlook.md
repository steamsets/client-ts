# PublicAccountLook

## Example Usage

```typescript
import { PublicAccountLook } from "@steamsets/client-ts/models/components";

let value: PublicAccountLook = {
  animatedAvatar: "<value>",
  avatarFrame: "<value>",
  background: "<value>",
  miniBackground: "<value>",
  nameEffect: "rainbow",
  themeColor: "#FF5733",
};
```

## Fields

| Field                                                            | Type                                                             | Required                                                         | Description                                                      | Example                                                          |
| ---------------------------------------------------------------- | ---------------------------------------------------------------- | ---------------------------------------------------------------- | ---------------------------------------------------------------- | ---------------------------------------------------------------- |
| `animatedAvatar`                                                 | *string*                                                         | :heavy_check_mark:                                               | The Steam animated avatar, empty when there is none.             |                                                                  |
| `avatarFrame`                                                    | *string*                                                         | :heavy_check_mark:                                               | The Steam avatar frame, empty when there is none.                |                                                                  |
| `background`                                                     | *string*                                                         | :heavy_check_mark:                                               | The Steam profile background, empty when there is none.          |                                                                  |
| `miniBackground`                                                 | *string*                                                         | :heavy_check_mark:                                               | The Steam mini profile background, empty when there is none.     |                                                                  |
| `nameEffect`                                                     | [components.NameEffect](../../models/components/nameeffect.md)   | :heavy_check_mark:                                               | The SteamSets name effect.                                       | rainbow                                                          |
| `themeColor`                                                     | *string*                                                         | :heavy_check_mark:                                               | The SteamSets profile color as #RRGGBB. Null when there is none. | #FF5733                                                          |