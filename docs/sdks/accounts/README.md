# Leaderboard.Accounts

## Overview

### Available Operations

* [list](#list) - List the accounts of a leaderboard

## list

Returns one page of a ranked leaderboard: global, one region, country, state or city, one app, or one badge.

## Request

- `leaderboard` picks the leaderboard. `appPlaytime` needs `appId`. `donations` ranks what accounts donated to SteamSets.
- `badgeHighestLevel` and `badgeCompletionTime` rank one badge: `appId`, and `isFoil: true` for the foil badge. Steam's own badges belong to app 753 and also need `steamBadgeId`, such as 13 for Years of Service. Each row of a badge leaderboard has `badge`, the account's level, XP and craft time.
- `region`, `country`, `state` and `city` pick a place. Leave them all out for the global leaderboard. `location.list` lists the places with the fields to send.
  - `region`, such as `Europe`, alone.
  - `country`, an ISO 3166-1 alpha-2 code such as `DE`, alone.
  - `state`, Steam's state code such as `02`, with its `country`.
  - `city`, a city name such as `Munich`, with its `country` and `state`. A name is unique only within its state.
- `fromRank` starts the page at a rank. Leave it out to start at rank 1. A page start, such as 1, 11 or 4,991, works with any key, so page 37 of 50 rows is `fromRank: 1801`.

## Depth

A key reads as deep as its owner reads on steamsets.com. Without supporter perks, that is rank 5,000. Supporter perks read deeper and allow a `fromRank` that is not a page start, such as 1,234. A page past the key's depth has no entries but still gives `rankedOutOf`, and the last page the key may read has no `nextCursor`.

## Hidden accounts

A hidden account keeps its row and rank, and its `account` is null.

## Freshness

Ranks are live.

## Cost

Each row uses one unit of the key's 50,000 daily units. All leaderboard routes share these units.

## Example

```json
{
  "entries": [
    {
      "rank": 1,
      "score": 4210,
      "account": { "accountId": 882338006, "steamId64": "76561198842603734", "name": "steamsets", "level": 120, "country": "DE" }
    }
  ],
  "rankedOutOf": 1834221,
  "nextCursor": "eHB8MTAwfDFhMmIz"
}
```


### Example Usage

<!-- UsageSnippet language="typescript" operationID="leaderboard.accounts.list" method="post" path="/v1/leaderboard.accounts.list" -->
```typescript
import { SteamSets } from "@steamsets/client-ts";

const steamSets = new SteamSets({
  token: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const result = await steamSets.leaderboard.accounts.list({
    appId: 730,
    city: "Munich",
    country: "DE",
    cursor: "eGJfMTAwfDEwMHwxYjJjM2Q0ZQ",
    fromRank: 1,
    isFoil: false,
    leaderboard: "xp",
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
import { leaderboardAccountsList } from "@steamsets/client-ts/funcs/leaderboardAccountsList.js";

// Use `SteamSetsCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const steamSets = new SteamSetsCore({
  token: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const res = await leaderboardAccountsList(steamSets, {
    appId: 730,
    city: "Munich",
    country: "DE",
    cursor: "eGJfMTAwfDEwMHwxYjJjM2Q0ZQ",
    fromRank: 1,
    isFoil: false,
    leaderboard: "xp",
    region: "Europe",
    state: "02",
    steamBadgeId: 13,
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("leaderboardAccountsList failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [components.LeaderboardAccountsListRequestBody](../../models/components/leaderboardaccountslistrequestbody.md)                                                                 | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[operations.LeaderboardAccountsListResponse](../../models/operations/leaderboardaccountslistresponse.md)\>**

### Errors

| Error Type                   | Status Code                  | Content Type                 |
| ---------------------------- | ---------------------------- | ---------------------------- |
| errors.ErrorModel            | 400, 401, 403, 404, 422, 429 | application/problem+json     |
| errors.ErrorModel            | 500, 503                     | application/problem+json     |
| errors.SDKError              | 4XX, 5XX                     | \*/\*                        |