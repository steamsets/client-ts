# Leaderboard.Ranks

## Overview

### Available Operations

* [get](#get) - Get the ranks of accounts on a leaderboard

## get

Returns the rank of up to 100 accounts on one leaderboard, each with the rows just above and below it.

## Request

`leaderboard`, `appId`, `isFoil`, `steamBadgeId`, `region`, `country`, `state` and `city` name the leaderboard, as in `leaderboard.accounts.list`. Each entry in `accounts` is an account id, a SteamID64, a vanity or a steamcommunity.com profile URL, as in `account.get`. Leave out `accounts` for your own account: the account that owns the API key, or the signed-in account.

## Missing accounts

An entry that names no account SteamSets shows, and an account that is not on the leaderboard, are in `missing`, as sent.

## Hidden accounts

A hidden account in `above` or `below` keeps its rank, and its `account` is null.

## Neighbours

`above` and `below` are the nearest row on each side. For more rows, send `neighbours`, up to 10: `rowsAbove` and `rowsBelow` then hold up to that many rows on each side, in rank order. They read only the rows around the ranks you name, and reach any depth.

## Freshness

Ranks are live.

## Cost

Each entry in `accounts` uses one unit, and your own account uses one of the key's 50,000 daily units, found or not. With `neighbours` above 1, each row past the nearest one on each side uses one more unit. All leaderboard routes share these units.

## Example

```json
{
  "ranks": [
    {
      "input": "steamsets",
      "account": { "accountId": 882338006, "steamId64": "76561198842603734", "name": "steamsets" },
      "rank": 1532,
      "score": 812345,
      "above": { "rank": 1531, "score": 812400, "account": null },
      "below": { "rank": 1533, "score": 812300, "account": { "accountId": 12345678, "steamId64": "76561197972611406", "name": "example" } }
    }
  ],
  "rankedOutOf": 2900000,
  "missing": []
}
```


### Example Usage

<!-- UsageSnippet language="typescript" operationID="leaderboard.ranks.get" method="post" path="/v1/leaderboard.ranks.get" -->
```typescript
import { SteamSets } from "@steamsets/client-ts";

const steamSets = new SteamSets({
  token: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const result = await steamSets.leaderboard.ranks.get({
    accounts: [
      "76561198842603734",
      "gabelogannewell",
    ],
    appId: 730,
    city: "Munich",
    country: "DE",
    isFoil: false,
    leaderboard: "xp",
    neighbours: 3,
    region: "Europe",
    state: "02",
    steamBadgeId: 13,
  });

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { SteamSetsCore } from "@steamsets/client-ts/core.js";
import { leaderboardRanksGet } from "@steamsets/client-ts/funcs/leaderboardRanksGet.js";

// Use `SteamSetsCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const steamSets = new SteamSetsCore({
  token: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const res = await leaderboardRanksGet(steamSets, {
    accounts: [
      "76561198842603734",
      "gabelogannewell",
    ],
    appId: 730,
    city: "Munich",
    country: "DE",
    isFoil: false,
    leaderboard: "xp",
    neighbours: 3,
    region: "Europe",
    state: "02",
    steamBadgeId: 13,
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("leaderboardRanksGet failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [components.LeaderboardRanksGetRequestBody](../../models/components/leaderboardranksgetrequestbody.md)                                                                         | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[operations.LeaderboardRanksGetResponse](../../models/operations/leaderboardranksgetresponse.md)\>**

### Errors

| Error Type               | Status Code              | Content Type             |
| ------------------------ | ------------------------ | ------------------------ |
| errors.ErrorModel        | 400, 401, 404, 422, 429  | application/problem+json |
| errors.ErrorModel        | 500, 503                 | application/problem+json |
| errors.SDKError          | 4XX, 5XX                 | \*/\*                    |