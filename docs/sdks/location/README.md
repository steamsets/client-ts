# Location

## Overview

Any location that gives location data.

### Available Operations

* [list](#list) - List the regions, countries, states and cities of the leaderboards

## list

Lists the places that have leaderboards, so you can send them to `leaderboard.accounts.list`, `leaderboard.ranks.get` and `leaderboard.scores.rank`.

- No fields: every region and every country. A country also has `inRegion`, the region it belongs to.
- `country`: the states of that country.
- `country` and `state`: the cities of that state.

Each entry has the fields that name its leaderboard: `region` on a region, `country` on a country, `country` and `state` on a state, and `country`, `state` and `city` on a city. Send them as they are. A city name is unique only within its state, so a city leaderboard always takes its country and state too.

`state` is Steam's state code of a Steam profile's location, and `city` is Steam's city name. The list changes only when Steam adds a place, so load it once and keep it.

## Example

The cities of Bayern:

```json
{ "country": "DE", "state": "02" }
```

```json
{
  "locations": [
    { "kind": "city", "name": "Augsburg", "country": "DE", "state": "02", "city": "Augsburg" },
    { "kind": "city", "name": "Munich", "country": "DE", "state": "02", "city": "Munich" }
  ],
  "nextCursor": null
}
```

Then `leaderboard.accounts.list` with `{ "leaderboard": "xp", "country": "DE", "state": "02", "city": "Munich" }` returns the XP leaderboard of Munich.

## Paging

A page holds 1,000 places by default and up to 10,000. Send `nextCursor` back as `cursor`, with the same `country` and `state`, for the next page. It is null on the last page.

## Cost

This route is free. It uses no units of the key's daily allowance.


### Example Usage

<!-- UsageSnippet language="typescript" operationID="location.list" method="post" path="/v1/location.list" -->
```typescript
import { SteamSets } from "@steamsets/client-ts";

const steamSets = new SteamSets({
  token: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const result = await steamSets.location.list({
    country: "DE",
    cursor: "city:Munich",
    state: "02",
  });

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { SteamSetsCore } from "@steamsets/client-ts/core.js";
import { locationList } from "@steamsets/client-ts/funcs/locationList.js";

// Use `SteamSetsCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const steamSets = new SteamSetsCore({
  token: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const res = await locationList(steamSets, {
    country: "DE",
    cursor: "city:Munich",
    state: "02",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("locationList failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [components.LocationListRequestBody](../../models/components/locationlistrequestbody.md)                                                                                       | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[operations.LocationListResponse](../../models/operations/locationlistresponse.md)\>**

### Errors

| Error Type               | Status Code              | Content Type             |
| ------------------------ | ------------------------ | ------------------------ |
| errors.ErrorModel        | 400, 401, 422            | application/problem+json |
| errors.ErrorModel        | 500                      | application/problem+json |
| errors.SDKError          | 4XX, 5XX                 | \*/\*                    |