# AdminOAuthApproveRequestBody

## Example Usage

```typescript
import { AdminOAuthApproveRequestBody } from "@steamsets/client-ts/models/components";

let value: AdminOAuthApproveRequestBody = {
  request: "<value>",
  stepUp: {
    assertionJson: "<value>",
    challengeId: "<id>",
  },
};
```

## Fields

| Field                                                                      | Type                                                                       | Required                                                                   | Description                                                                |
| -------------------------------------------------------------------------- | -------------------------------------------------------------------------- | -------------------------------------------------------------------------- | -------------------------------------------------------------------------- |
| `request`                                                                  | *string*                                                                   | :heavy_check_mark:                                                         | The consent request, as admin.oauth.inspect took it                        |
| `stepUp`                                                                   | [components.AdminOAuthStepUp](../../models/components/adminoauthstepup.md) | :heavy_check_mark:                                                         | N/A                                                                        |