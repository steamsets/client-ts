# AccountNotificationTradeMatch

## Example Usage

```typescript
import { AccountNotificationTradeMatch } from "@steamsets/client-ts/models/components";

let value: AccountNotificationTradeMatch = {
  cards: [
    {
      accounts: 826936,
      appId: 225040,
      appName: "<value>",
      cardName: "<value>",
      classId: 904276,
      icon: "<value>",
      isFoil: true,
      missingInSet: 834208,
      people: [],
    },
  ],
  locked: false,
};
```

## Fields

| Field                                                                                                          | Type                                                                                                           | Required                                                                                                       | Description                                                                                                    |
| -------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| `cards`                                                                                                        | [components.AccountNotificationTradeMatchCard](../../models/components/accountnotificationtradematchcard.md)[] | :heavy_check_mark:                                                                                             | N/A                                                                                                            |
| `locked`                                                                                                       | *boolean*                                                                                                      | :heavy_check_mark:                                                                                             | True when the reader's role does not include the names: each card has its account count and no people          |