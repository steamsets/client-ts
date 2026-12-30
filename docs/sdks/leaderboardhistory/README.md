# Account.LeaderboardHistory

## Overview

### Available Operations

* [list](#list) - List an account's daily leaderboard history

## list

Lists the daily rank and score of one account on one global leaderboard, oldest first.

## Request

`account` is an account id, a SteamID64, a vanity or a steamcommunity.com profile URL, as in `account.get`.

## Missing accounts

An account SteamSets has not seen and an account it hides get the same 404.

## Freshness

The history takes one snapshot a day. A page can be up to 30 minutes older than the newest snapshot.

## Cost

Each point uses one unit of the key's 50,000 daily units, and a 404 uses one. All leaderboard routes share these units.

## Example

```json
{
  "account": { "accountId": 882338006, "steamId64": "76561198842603734", "name": "steamsets" },
  "points": [
    { "recordedAt": "2026-12-29T00:00:00Z", "rank": 1540, "score": 811000 },
    { "recordedAt": "2026-12-30T00:00:00Z", "rank": 1532, "score": 812345 }
  ],
  "nextCursor": null
}
```


### Example Usage

<!-- UsageSnippet language="typescript" operationID="account.leaderboardHistory.list" method="post" path="/v1/account.leaderboardHistory.list" -->
```typescript
import { SteamSets } from "@steamsets/client-ts";

const steamSets = new SteamSets({
  token: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const result = await steamSets.account.leaderboardHistory.list({
    account: "76561198842603734",
    cursor: "eHB8MTAwfDFhMmIz",
    leaderboard: "xp",
  });

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { SteamSetsCore } from "@steamsets/client-ts/core.js";
import { accountLeaderboardHistoryList } from "@steamsets/client-ts/funcs/accountLeaderboardHistoryList.js";

// Use `SteamSetsCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const steamSets = new SteamSetsCore({
  token: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const res = await accountLeaderboardHistoryList(steamSets, {
    account: "76561198842603734",
    cursor: "eHB8MTAwfDFhMmIz",
    leaderboard: "xp",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("accountLeaderboardHistoryList failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [components.AccountLeaderboardHistoryListRequestBody](../../models/components/accountleaderboardhistorylistrequestbody.md)                                                     | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[operations.AccountLeaderboardHistoryListResponse](../../models/operations/accountleaderboardhistorylistresponse.md)\>**

### Errors

| Error Type               | Status Code              | Content Type             |
| ------------------------ | ------------------------ | ------------------------ |
| errors.ErrorModel        | 400, 401, 404, 422, 429  | application/problem+json |
| errors.ErrorModel        | 500                      | application/problem+json |
| errors.SDKError          | 4XX, 5XX                 | \*/\*                    |