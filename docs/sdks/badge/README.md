# Badge

## Overview

Any request that is related to steam badges, mostly badge search/tagging related.

### Available Operations

* [list](#list) - List and search badges

## list

Lists the Steam badges that SteamSets knows, one entry per badge level, with search, filters and sort.

## Filters

`filters` has one entry per field. A missing field does not filter, and different fields are combined with AND.

- `appId`, `badgeId` and `type` take `is` (keep one of the values) and `isNot` (remove all of the values).
- `level`, `scarcity` and `xp` take `is`, `isNot` and the bounds `gt`, `gte`, `lt` and `lte`. `isNot` and the bounds are combined with AND.
- `tagId` and `contentFlag` hold several values per badge. They take `hasAll` (the badge has every value), `hasAny` (at least one) and `hasNone` (none of them). Tag ids come from `tag.list`. A badge has the tags that SteamSets reviewers set. While a badge has no reviewed color or design, it has the AI's guesses instead, and `isAutoTagged` is true. `tagId` filters the same tags that `tagIds` shows.

A filter that can match no badge, such as one value in both `is` and `isNot`, or an unknown tag id, gets a 400 that names it. A badge has one `type`: `sale`, `event`, `foil` or `normal`.

## Search and sort

`query` finds words in the badge name and the app name, and forgives typos. Without `sort`, badges come by relevance with a query, and by app without one: app id, then normal before foil, then level.

## Paging

A page holds 100 badges by default and up to 500. Send `nextCursor` back as `cursor` with the same query, filters and sort; a cursor sent with others gets a 400. It is null on the last page. One search reaches its first 200,000 badges. A badge that SteamSets adds while you page can show up twice or shift another one to the next page.

## Links

Link a badge on steamsets.com as `https://steamsets.com/apps/<appId>?badge=<badgeId>`. Show that the data comes from SteamSets where you show it.

## Freshness

The list follows SteamSets within a few minutes.

## Cost

Each badge returned uses one unit of the key's daily allowance of 50,000 units. A page with no badges uses one unit.

## Example

```json
{
  "badges": [
    {
      "badgeId": "bdg_01hr1zkwtren5vnssnf40y2xtp",
      "steamBadgeId": 0,
      "app": {
        "appId": 730,
        "name": "Counter-Strike 2",
        "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/730/8dbc71957312bbd3baea65848b545be9eae2a355.jpg",
        "header": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/730/header.jpg"
      },
      "name": "Dusty Veteran",
      "level": 3,
      "type": "normal",
      "xp": 100,
      "image": "https://shared.fastly.steamstatic.com/community_assets/images/items/730/example.png",
      "scarcity": 9295895,
      "tagIds": ["bcl_red", "bdg_des_4Fq9Lm2"],
      "isAutoTagged": false,
      "contentFlags": []
    }
  ],
  "nextCursor": "eyJvIjoxMDAsImgiOiI0ZjJhIn0"
}
```


### Example Usage

<!-- UsageSnippet language="typescript" operationID="badge.list" method="post" path="/v1/badge.list" -->
```typescript
import { SteamSets } from "@steamsets/client-ts";

const steamSets = new SteamSets({
  token: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const result = await steamSets.badge.list({
    cursor: "eyJvIjoxMDAsImgiOiI0ZjJhIn0",
    filters: {
      appId: {
        is: [
          730,
        ],
      },
      contentFlag: {
        hasNone: [
          "adult",
          "nudity",
        ],
      },
      level: {
        gte: 1,
        lte: 5,
      },
      tagId: {
        hasAny: [
          "bcl_red",
        ],
      },
      type: {
        isNot: [
          "sale",
        ],
      },
    },
    query: "cat",
    sort: {
      by: "scarcity",
    },
  });

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { SteamSetsCore } from "@steamsets/client-ts/core.js";
import { badgeList } from "@steamsets/client-ts/funcs/badgeList.js";

// Use `SteamSetsCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const steamSets = new SteamSetsCore({
  token: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const res = await badgeList(steamSets, {
    cursor: "eyJvIjoxMDAsImgiOiI0ZjJhIn0",
    filters: {
      appId: {
        is: [
          730,
        ],
      },
      contentFlag: {
        hasNone: [
          "adult",
          "nudity",
        ],
      },
      level: {
        gte: 1,
        lte: 5,
      },
      tagId: {
        hasAny: [
          "bcl_red",
        ],
      },
      type: {
        isNot: [
          "sale",
        ],
      },
    },
    query: "cat",
    sort: {
      by: "scarcity",
    },
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("badgeList failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [components.BadgeListRequestBody](../../models/components/badgelistrequestbody.md)                                                                                             | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[operations.BadgeListResponse](../../models/operations/badgelistresponse.md)\>**

### Errors

| Error Type               | Status Code              | Content Type             |
| ------------------------ | ------------------------ | ------------------------ |
| errors.ErrorModel        | 400, 401, 422, 429       | application/problem+json |
| errors.ErrorModel        | 500                      | application/problem+json |
| errors.SDKError          | 4XX, 5XX                 | \*/\*                    |