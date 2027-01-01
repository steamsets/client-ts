# Leaderboard.Scores

## Overview

### Available Operations

* [rank](#rank) - Rank scores on a leaderboard

## rank

Returns the rank that each of up to 100 scores would have on one leaderboard, with the rows around it. For example, send the XP of a Steam level to see the rank that level gives.

## Request

`leaderboard`, `appId`, `isFoil`, `steamBadgeId`, `region`, `country`, `state` and `city` name the leaderboard, as in `leaderboard.accounts.list`. `scores` are in the unit of the leaderboard: XP on `xp`, minutes on `playtime`.

## Ranks

A score ranks after the accounts that have the same score. `above` is the row one rank higher. `below` is the account that has the rank now, which the score would push down.

## Neighbours

`above` and `below` are the nearest row on each side. For more rows, send `neighbours`, up to 10: `rowsAbove` and `rowsBelow` then hold up to that many rows on each side, in rank order. They read only the rows around the ranks you name, and reach any depth.

## Freshness

Ranks are live.

## Cost

Each score uses one unit of the key's 50,000 daily units. With `neighbours` above 1, each row past the nearest one on each side uses one more unit. All leaderboard routes share these units.

## Example

```json
{
  "ranks": [
    {
      "score": 1000000,
      "rank": 8123,
      "above": { "rank": 8122, "score": 1000150, "account": { "accountId": 882338006, "steamId64": "76561198842603734", "name": "steamsets" } },
      "below": { "rank": 8123, "score": 999800, "account": null }
    }
  ],
  "rankedOutOf": 2900000
}
```


### Example Usage

<!-- UsageSnippet language="typescript" operationID="leaderboard.scores.rank" method="post" path="/v1/leaderboard.scores.rank" -->
```typescript
import { SteamSets } from "@steamsets/client-ts";

const steamSets = new SteamSets({
  token: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const result = await steamSets.leaderboard.scores.rank({
    appId: 730,
    city: "Munich",
    country: "DE",
    isFoil: false,
    leaderboard: "xp",
    neighbours: 3,
    region: "Europe",
    scores: [
      1000000,
      2500000,
    ],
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
import { leaderboardScoresRank } from "@steamsets/client-ts/funcs/leaderboardScoresRank.js";

// Use `SteamSetsCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const steamSets = new SteamSetsCore({
  token: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const res = await leaderboardScoresRank(steamSets, {
    appId: 730,
    city: "Munich",
    country: "DE",
    isFoil: false,
    leaderboard: "xp",
    neighbours: 3,
    region: "Europe",
    scores: [
      1000000,
      2500000,
    ],
    state: "02",
    steamBadgeId: 13,
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("leaderboardScoresRank failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [components.LeaderboardScoresRankRequestBody](../../models/components/leaderboardscoresrankrequestbody.md)                                                                     | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[operations.LeaderboardScoresRankResponse](../../models/operations/leaderboardscoresrankresponse.md)\>**

### Errors

| Error Type               | Status Code              | Content Type             |
| ------------------------ | ------------------------ | ------------------------ |
| errors.ErrorModel        | 400, 401, 404, 422, 429  | application/problem+json |
| errors.ErrorModel        | 500, 503                 | application/problem+json |
| errors.SDKError          | 4XX, 5XX                 | \*/\*                    |