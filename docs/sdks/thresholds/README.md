# Leaderboard.Thresholds

## Overview

### Available Operations

* [list](#list) - List the rank each level reaches

## list

Returns the threshold of each level: the rank that the level reaches on the `xp` or `apps` leaderboard, in level order. On `xp` a level is a Steam level: an account that gets to Steam level 1,000 has the rank listed for 1,000. On `apps` a level is a game count, at each level of the Game Collector badge.

## Request

```json
{"leaderboard": "xp", "limit": 10000}
```

A page holds up to 10,000 levels, so one call with `limit: 10000` returns every Steam level that has a rank. Send `nextCursor` back as `cursor` for the next page.

## Response

```json
{"thresholds": [{"level": 999, "rank": 15102}, {"level": 1000, "rank": 15000}], "nextCursor": null}
```

## Ranks

A level ranks after the accounts that already have its score, as in `leaderboard.scores.rank`. To see the accounts around one of these ranks, call `leaderboard.scores.rank` with the XP of the level.

## Freshness

The ranks are up to 30 minutes old.

## Cost

This route returns no accounts, so it is free: it does not count against the daily row budget.


### Example Usage

<!-- UsageSnippet language="typescript" operationID="leaderboard.thresholds.list" method="post" path="/v1/leaderboard.thresholds.list" -->
```typescript
import { SteamSets } from "@steamsets/client-ts";

const steamSets = new SteamSets({
  token: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const result = await steamSets.leaderboard.thresholds.list({
    cursor: "eHB8MTAwMA",
    leaderboard: "xp",
    limit: 10000,
  });

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { SteamSetsCore } from "@steamsets/client-ts/core.js";
import { leaderboardThresholdsList } from "@steamsets/client-ts/funcs/leaderboardThresholdsList.js";

// Use `SteamSetsCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const steamSets = new SteamSetsCore({
  token: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const res = await leaderboardThresholdsList(steamSets, {
    cursor: "eHB8MTAwMA",
    leaderboard: "xp",
    limit: 10000,
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("leaderboardThresholdsList failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [components.LeaderboardThresholdsListRequestBody](../../models/components/leaderboardthresholdslistrequestbody.md)                                                             | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[operations.LeaderboardThresholdsListResponse](../../models/operations/leaderboardthresholdslistresponse.md)\>**

### Errors

| Error Type               | Status Code              | Content Type             |
| ------------------------ | ------------------------ | ------------------------ |
| errors.ErrorModel        | 400, 401, 422            | application/problem+json |
| errors.ErrorModel        | 500, 503                 | application/problem+json |
| errors.SDKError          | 4XX, 5XX                 | \*/\*                    |