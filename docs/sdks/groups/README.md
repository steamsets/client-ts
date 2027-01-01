# Leaderboard.Groups

## Overview

### Available Operations

* [list](#list) - List Steam groups by members

## list

Lists Steam groups ranked by members.

## Request

`fromRank` starts the page at a rank. Leave it out to start at rank 1. A page start, such as 1, 11 or 4,991, works with any key.

## Depth

A key reads as deep as its owner reads on steamsets.com. Without supporter perks, that is rank 5,000. Supporter perks read deeper and allow a `fromRank` that is not a page start, such as 1,234. A page past the key's depth has no groups but still gives `rankedOutOf`.

## Hidden owners

A hidden owner, and an owner SteamSets does not know, is null.

## Freshness

Ranks are live. Group details are as fresh as the group's last refresh.

## Cost

Each row uses one unit of the key's 50,000 daily units. All leaderboard routes share these units.

## Example

```json
{
  "groups": [
    {
      "rank": 1,
      "group": { "groupId": 42932846, "name": "SteamSets", "memberCount": 120000, "foundedAt": "2015-06-01T00:00:00Z", "tag": "SETS", "vanity": "steamsets", "privacy": "public", "avatar": "f1a1d2c3d0c9d1e1f2f3f4f5f6f7f8f9" },
      "owner": { "accountId": 882338006, "steamId64": "76561198842603734", "name": "steamsets" }
    }
  ],
  "rankedOutOf": 950000,
  "nextCursor": null
}
```


### Example Usage

<!-- UsageSnippet language="typescript" operationID="leaderboard.groups.list" method="post" path="/v1/leaderboard.groups.list" -->
```typescript
import { SteamSets } from "@steamsets/client-ts";

const steamSets = new SteamSets({
  token: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const result = await steamSets.leaderboard.groups.list({
    cursor: "bW9zdF9tZW1iZXJzfDEwMA",
    fromRank: 1,
  });

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { SteamSetsCore } from "@steamsets/client-ts/core.js";
import { leaderboardGroupsList } from "@steamsets/client-ts/funcs/leaderboardGroupsList.js";

// Use `SteamSetsCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const steamSets = new SteamSetsCore({
  token: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const res = await leaderboardGroupsList(steamSets, {
    cursor: "bW9zdF9tZW1iZXJzfDEwMA",
    fromRank: 1,
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("leaderboardGroupsList failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [components.LeaderboardGroupsListRequestBody](../../models/components/leaderboardgroupslistrequestbody.md)                                                                     | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[operations.LeaderboardGroupsListResponse](../../models/operations/leaderboardgroupslistresponse.md)\>**

### Errors

| Error Type               | Status Code              | Content Type             |
| ------------------------ | ------------------------ | ------------------------ |
| errors.ErrorModel        | 400, 401, 403, 422, 429  | application/problem+json |
| errors.ErrorModel        | 500, 503                 | application/problem+json |
| errors.SDKError          | 4XX, 5XX                 | \*/\*                    |