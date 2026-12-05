# PublicConnection

## Example Usage

```typescript
import { PublicConnection } from "@steamsets/client-ts/models/components";

let value: PublicConnection = {
  avatar:
    "https://cdn.cloudflare.steamstatic.com/steamcommunity/public/images/avatars/f1/f1a1d2c3d0c9d1e1f2f3f4f5f6f7f8f9.jpg",
  externalId: "123456",
  name: "steamsets",
  provider: "discord",
};
```

## Fields

| Field                                                                                                               | Type                                                                                                                | Required                                                                                                            | Description                                                                                                         | Example                                                                                                             |
| ------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| `avatar`                                                                                                            | *string*                                                                                                            | :heavy_check_mark:                                                                                                  | The avatar of the connected account                                                                                 | https://cdn.cloudflare.steamstatic.com/steamcommunity/public/images/avatars/f1/f1a1d2c3d0c9d1e1f2f3f4f5f6f7f8f9.jpg |
| `externalId`                                                                                                        | *string*                                                                                                            | :heavy_check_mark:                                                                                                  | The external id of the connected account                                                                            | 123456                                                                                                              |
| `name`                                                                                                              | *string*                                                                                                            | :heavy_check_mark:                                                                                                  | The name of the connected account                                                                                   | steamsets                                                                                                           |
| `provider`                                                                                                          | [components.PublicConnectionProvider](../../models/components/publicconnectionprovider.md)                          | :heavy_check_mark:                                                                                                  | The provider of the connected account                                                                               | discord                                                                                                             |