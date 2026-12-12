# AdminOAuthApproveResponseBody

## Example Usage

```typescript
import { AdminOAuthApproveResponseBody } from "@steamsets/client-ts/models/components";

let value: AdminOAuthApproveResponseBody = {
  dollarSchema:
    "https://api.steamsets.com/schemas/AdminOAuthApproveResponseBody.json",
  redirectTo: "<value>",
};
```

## Fields

| Field                                                                      | Type                                                                       | Required                                                                   | Description                                                                | Example                                                                    |
| -------------------------------------------------------------------------- | -------------------------------------------------------------------------- | -------------------------------------------------------------------------- | -------------------------------------------------------------------------- | -------------------------------------------------------------------------- |
| `dollarSchema`                                                             | *string*                                                                   | :heavy_minus_sign:                                                         | A URL to the JSON Schema for this object.                                  | https://api.steamsets.com/schemas/AdminOAuthApproveResponseBody.json       |
| `redirectTo`                                                               | *string*                                                                   | :heavy_check_mark:                                                         | Send the browser here. It carries the authorization code to the MCP client |                                                                            |