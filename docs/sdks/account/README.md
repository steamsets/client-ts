# Account

## Overview

All Requests related to account(s) are grouped here.

### Available Operations

* [get](#get) - Get Steam accounts

## get

Returns up to 100 Steam accounts that SteamSets already tracks, with level, badge counts and global leaderboard ranks.

## Request

Each entry in `accounts` can be:

- an account id, such as `882338006`
- a SteamID64, such as `76561198842603734`
- a SteamSets or Steam vanity, such as `steamsets`; a SteamSets vanity matches first
- a `steamcommunity.com/profiles/<steamId64>` or `steamcommunity.com/id/<vanity>` URL

## Missing accounts

An account SteamSets has not seen, an account SteamSets hides, and an entry it cannot read are all in `missing`, as sent.

This route asks Steam only who holds a vanity that SteamSets does not know, for example one that was changed recently. When Steam does not answer, the entry is in `missing` too, so try it again later or send the SteamID64.

## Freshness

Profile data is as fresh as the account's last refresh. Ranks are live.

## Cost

Each entry uses one unit of the key's 10,000 daily units, found or not.

## Example

```json
{
  "accounts": [
    {
      "input": "steamsets",
      "account": {
        "accountId": 882338006,
        "steamId64": "76561198842603734",
        "name": "steamsets",
        "level": 120,
        "ranks": { "xp": { "rank": 1532, "score": 812345, "total": 2900000 } }
      }
    }
  ],
  "missing": []
}
```


### Example Usage

<!-- UsageSnippet language="typescript" operationID="account.get" method="post" path="/v1/account.get" -->
```typescript
import { SteamSets } from "@steamsets/client-ts";

const steamSets = new SteamSets({
  token: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const result = await steamSets.account.get({
    accounts: [
      "76561198842603734",
      "882338006",
      "steamsets",
      "https://steamcommunity.com/id/gabelogannewell",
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
import { accountGet } from "@steamsets/client-ts/funcs/accountGet.js";

// Use `SteamSetsCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const steamSets = new SteamSetsCore({
  token: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const res = await accountGet(steamSets, {
    accounts: [
      "76561198842603734",
      "882338006",
      "steamsets",
      "https://steamcommunity.com/id/gabelogannewell",
    ],
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("accountGet failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [components.AccountGetRequestBody](../../models/components/accountgetrequestbody.md)                                                                                           | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[operations.AccountGetResponse](../../models/operations/accountgetresponse.md)\>**

### Errors

| Error Type               | Status Code              | Content Type             |
| ------------------------ | ------------------------ | ------------------------ |
| errors.ErrorModel        | 400, 401, 422, 429       | application/problem+json |
| errors.ErrorModel        | 500, 503                 | application/problem+json |
| errors.SDKError          | 4XX, 5XX                 | \*/\*                    |