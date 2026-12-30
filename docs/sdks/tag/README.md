# Tag

## Overview

### Available Operations

* [list](#list) - List every badge tag

## list

Returns every tag that SteamSets puts on badges, by tag id. There are three kinds:

- `color`: a color in the badge image. Only a color tag has `color`, with its CSS hex colors and the color family that steamsets.com groups it under.
- `design`: what the badge image shows, such as Cat or Pixel Art.
- `metadata`: a fact about the badge, not about its image.

The list is small and changes slowly. Load it once and keep it, and look up the tag ids of other routes in it.

## Paging

A page holds 5,000 tags by default and up to 10,000, so one page usually holds every tag. Send `nextCursor` back as `cursor` for the next page. It is null on the last page.

## Freshness

A tag that SteamSets adds or renames shows up within a few minutes.

## Cost

This route is free. It uses no units of the key's daily allowance.

## Example

```json
{
  "tags": [
    { "tagId": "bcl_red", "kind": "color", "name": "Red", "color": { "hexes": ["#E5484D"], "family": "red" } },
    { "tagId": "bdg_des_4Fq9Lm2", "kind": "design", "name": "Cat" }
  ],
  "nextCursor": null
}
```


### Example Usage

<!-- UsageSnippet language="typescript" operationID="tag.list" method="post" path="/v1/tag.list" -->
```typescript
import { SteamSets } from "@steamsets/client-ts";

const steamSets = new SteamSets({
  token: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const result = await steamSets.tag.list({
    cursor: "bcl_red",
  });

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { SteamSetsCore } from "@steamsets/client-ts/core.js";
import { tagList } from "@steamsets/client-ts/funcs/tagList.js";

// Use `SteamSetsCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const steamSets = new SteamSetsCore({
  token: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const res = await tagList(steamSets, {
    cursor: "bcl_red",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("tagList failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [components.TagListRequestBody](../../models/components/taglistrequestbody.md)                                                                                                 | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[operations.TagListResponse](../../models/operations/taglistresponse.md)\>**

### Errors

| Error Type               | Status Code              | Content Type             |
| ------------------------ | ------------------------ | ------------------------ |
| errors.ErrorModel        | 400, 401, 422            | application/problem+json |
| errors.ErrorModel        | 500                      | application/problem+json |
| errors.SDKError          | 4XX, 5XX                 | \*/\*                    |