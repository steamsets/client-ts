# AccountIgnoreTradeMatchRequestBody

## Example Usage

```typescript
import { AccountIgnoreTradeMatchRequestBody } from "@steamsets/client-ts/models/components";

let value: AccountIgnoreTradeMatchRequestBody = {
  accountId: 882338006,
  ignore: true,
};
```

## Fields

| Field                                                          | Type                                                           | Required                                                       | Description                                                    | Example                                                        |
| -------------------------------------------------------------- | -------------------------------------------------------------- | -------------------------------------------------------------- | -------------------------------------------------------------- | -------------------------------------------------------------- |
| `accountId`                                                    | *number*                                                       | :heavy_check_mark:                                             | The account to ignore or to restore                            | 882338006                                                      |
| `ignore`                                                       | *boolean*                                                      | :heavy_check_mark:                                             | Whether to leave the account out of the caller's trade matches | true                                                           |