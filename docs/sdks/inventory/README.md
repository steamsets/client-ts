# Inventory

## Overview

The Steam community items an account holds.

### Available Operations

* [list](#list) - List the items in an account's inventory

## list

Returns what a Steam account holds, with the market price and gem value of each item, from the inventory SteamSets stores.

## Request

- `account`: one account, in any form `account.get` accepts: an account id, a SteamID64, a vanity or a profile URL.
- `kinds`: only items of these kinds. Leave it out for every kind.
- `limit`: items per page, 100 by default and 1000 at most.
- `cursor`: the `nextCursor` of the previous page. Leave it out for the first page.

## Items

SteamSets stores trading cards, foils, booster packs, backgrounds and emoticons. Gems, avatars, stickers and items of other games are not in the list.

Each entry is one Steam class id, the `classid` of Steam's own inventory. Steam can give one item several class ids, so an item can be in the list more than once. `amount` counts the copies under that class id, so the sum over all entries is exact.

`kind`, `priceCents` and `gems` mean what they mean in `item.get`. A `priceCents` of 0 means that nobody sells the item on the Steam market.

A class id that SteamSets has no item for yet has the kind `unknown`. Its name is empty, and 0 in `appId`, `priceCents` or `gems` means "not known".

## Unknown accounts

This route asks Steam only who holds a vanity that SteamSets does not know, for example one that was changed recently. It answers 503 when Steam does not say. An account SteamSets has not seen, an account SteamSets hides, and an `account` it cannot read all get the same 404.

## Freshness

`inventoryUpdatedAt` is the time SteamSets last read the inventory from Steam. It is null when SteamSets never has, as for a private inventory, and `items` is then empty.

The answer never waits for Steam. When the stored inventory is older than about an hour, the first page also asks for a new read in the background, at most once an hour for each account. Later pages do not.

`isRefreshing` is true while such a read is running or next in line. Call again after a minute, and compare `inventoryUpdatedAt`. `isRefreshing` is false when no read is due, when the account had its read for this hour, and while SteamSets waits after a failed read. It does not promise a new inventory, because Steam gives out no private one.

A refresh between two pages can add or remove items. No class id comes twice in one run through the pages.

## Cost

Each item returned uses one unit of the key's 50,000 daily units. An empty page and a 404 use one unit.

## Example

```json
{
  "account": {
    "accountId": 882338006,
    "steamId64": "76561198842603734",
    "name": "steamsets",
    "level": 120,
    "ranks": { "xp": { "rank": 1532, "score": 812345, "total": 2900000 } }
  },
  "items": [
    {
      "classId": 667924416,
      "app": { "appId": 730, "name": "Counter-Strike 2" },
      "name": "Phoenix",
      "kind": "card",
      "isFoil": false,
      "isMarketable": true,
      "priceCents": 9,
      "gems": 10,
      "amount": 3
    }
  ],
  "inventoryUpdatedAt": "2026-12-23T09:41:07Z",
  "isRefreshing": false,
  "nextCursor": "667924416"
}
```


### Example Usage

<!-- UsageSnippet language="typescript" operationID="inventory.list" method="post" path="/v1/inventory.list" -->
```typescript
import { SteamSets } from "@steamsets/client-ts";

const steamSets = new SteamSets({
  token: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const result = await steamSets.inventory.list({
    account: "76561198842603734",
    cursor: "667924416",
    kinds: [
      "card",
    ],
  });

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { SteamSetsCore } from "@steamsets/client-ts/core.js";
import { inventoryList } from "@steamsets/client-ts/funcs/inventoryList.js";

// Use `SteamSetsCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const steamSets = new SteamSetsCore({
  token: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const res = await inventoryList(steamSets, {
    account: "76561198842603734",
    cursor: "667924416",
    kinds: [
      "card",
    ],
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("inventoryList failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [components.InventoryListRequestBody](../../models/components/inventorylistrequestbody.md)                                                                                     | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[operations.InventoryListResponse](../../models/operations/inventorylistresponse.md)\>**

### Errors

| Error Type               | Status Code              | Content Type             |
| ------------------------ | ------------------------ | ------------------------ |
| errors.ErrorModel        | 400, 401, 404, 422, 429  | application/problem+json |
| errors.ErrorModel        | 500, 503                 | application/problem+json |
| errors.SDKError          | 4XX, 5XX                 | \*/\*                    |