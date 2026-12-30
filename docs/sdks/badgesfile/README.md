# App.BadgesFile

## Overview

### Available Operations

* [get](#get) - Download every app's card count and name

## get

Every app with trading cards, as a JSON object keyed by app id. Each value is the app's name and its number of cards in one set.

The format is the one of [steam-badges-db](https://github.com/nolddor/steam-badges-db), so a bot that reads that project's `badges.min.json` only changes the URL.

## Freshness and cost

The file is rebuilt every hour, and you can cache it for an hour. It needs no API key and is free. It holds no prices; use `app.get` for those.

## Example

```json
{ "220": { "name": "Half-Life 2", "size": 8 }, "440": { "name": "Team Fortress 2", "size": 9 } }
```


### Example Usage

<!-- UsageSnippet language="typescript" operationID="app.badgesFile.get" method="get" path="/v1/badges.json" -->
```typescript
import { SteamSets } from "@steamsets/client-ts";

const steamSets = new SteamSets();

async function run() {
  const result = await steamSets.app.badgesFile.get();

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { SteamSetsCore } from "@steamsets/client-ts/core.js";
import { appBadgesFileGet } from "@steamsets/client-ts/funcs/appBadgesFileGet.js";

// Use `SteamSetsCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const steamSets = new SteamSetsCore();

async function run() {
  const res = await appBadgesFileGet(steamSets);
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("appBadgesFileGet failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[operations.AppBadgesFileGetResponse](../../models/operations/appbadgesfilegetresponse.md)\>**

### Errors

| Error Type               | Status Code              | Content Type             |
| ------------------------ | ------------------------ | ------------------------ |
| errors.ErrorModel        | 500, 503                 | application/problem+json |
| errors.SDKError          | 4XX, 5XX                 | \*/\*                    |