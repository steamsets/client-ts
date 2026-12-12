# AdminOAuthStepUp

## Example Usage

```typescript
import { AdminOAuthStepUp } from "@steamsets/client-ts/models/components";

let value: AdminOAuthStepUp = {
  assertionJson: "<value>",
  challengeId: "<id>",
};
```

## Fields

| Field                                                                                                    | Type                                                                                                     | Required                                                                                                 | Description                                                                                              |
| -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| `assertionJson`                                                                                          | *string*                                                                                                 | :heavy_check_mark:                                                                                       | The browser's WebAuthn assertion as JSON                                                                 |
| `challengeId`                                                                                            | *string*                                                                                                 | :heavy_check_mark:                                                                                       | The challenge admin.securityKeys.beginCheck issued for action authorizeClient with this request's digest |