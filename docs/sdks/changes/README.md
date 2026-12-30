# Leaderboard.Changes

## Overview

### Available Operations

* [list](#list) - List the biggest changes on a leaderboard

## list

Lists the accounts whose score or rank changed most on a global leaderboard in a time window.

## Request

- `metric` sorts by the change in `score` or in `rank`.
- `window` is how far back to compare: `day`, `week`, `month`, `quarter`, `year` or `all`. `all` compares each account's first daily snapshot with its latest.
- `direction` is `improvements` for the biggest gains or `declines` for the biggest losses.
- `withinTop` keeps only accounts that were in the top 10, 50, 100, 500 or 1,000 at the start or the end of the window.

## Depth

A developer key reads the first 5,000 rows. Past that, the page is empty.

## Hidden accounts

A hidden account keeps its row, and its `account` is null.

## Freshness

The history takes one snapshot a day. A page can be up to an hour older than the newest snapshot.

## Cost

Each row uses one unit of the key's 50,000 daily units. All leaderboard routes share these units.

## Example

```json
{
  "changes": [
    {
      "account": { "accountId": 882338006, "steamId64": "76561198842603734", "name": "steamsets" },
      "score": { "old": 800000, "new": 812345, "delta": 12345 },
      "rank": { "old": 1600, "new": 1532, "delta": 68 },
      "recordedAt": "2026-12-30T00:00:00Z",
      "history": [{ "recordedAt": "2026-12-23T00:00:00Z", "rank": 1600, "score": 800000 }]
    }
  ],
  "total": 412000,
  "nextCursor": "eHB8c2NvcmV8MTAw"
}
```


### Example Usage

<!-- UsageSnippet language="typescript" operationID="leaderboard.changes.list" method="post" path="/v1/leaderboard.changes.list" -->
```typescript
import { SteamSets } from "@steamsets/client-ts";

const steamSets = new SteamSets({
  token: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const result = await steamSets.leaderboard.changes.list({
    cursor: "eHB8c2NvcmV8MTAw",
    direction: "improvements",
    leaderboard: "xp",
    metric: "score",
    window: "week",
    withinTop: 100,
  });

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { SteamSetsCore } from "@steamsets/client-ts/core.js";
import { leaderboardChangesList } from "@steamsets/client-ts/funcs/leaderboardChangesList.js";

// Use `SteamSetsCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const steamSets = new SteamSetsCore({
  token: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const res = await leaderboardChangesList(steamSets, {
    cursor: "eHB8c2NvcmV8MTAw",
    direction: "improvements",
    leaderboard: "xp",
    metric: "score",
    window: "week",
    withinTop: 100,
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("leaderboardChangesList failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [components.LeaderboardChangesListRequestBody](../../models/components/leaderboardchangeslistrequestbody.md)                                                                   | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[operations.LeaderboardChangesListResponse](../../models/operations/leaderboardchangeslistresponse.md)\>**

### Errors

| Error Type               | Status Code              | Content Type             |
| ------------------------ | ------------------------ | ------------------------ |
| errors.ErrorModel        | 400, 401, 422, 429       | application/problem+json |
| errors.ErrorModel        | 500                      | application/problem+json |
| errors.SDKError          | 4XX, 5XX                 | \*/\*                    |