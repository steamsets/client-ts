# Admin.Giveaways

## Overview

### Available Operations

* [uploadArtwork](#uploadartwork) - Upload giveaway artwork

## uploadArtwork

Stores an uploaded image and the render of its crop on cdn.steamsets.com, or a new crop of an earlier upload. A giveaway shows it once it is saved with the answer's originalUrl and crop. Needs the giveaways manage grant of the product.

### Example Usage

<!-- UsageSnippet language="typescript" operationID="admin.giveaways.uploadArtwork" method="post" path="/v1/admin.giveaways.uploadArtwork" -->
```typescript
import { SteamSets } from "@steamsets/client-ts";

const steamSets = new SteamSets({
  token: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const result = await steamSets.admin.giveaways.uploadArtwork({
    crop: {
      height: 236830,
      width: 996315,
      x: 238703,
      y: 647249,
    },
    product: "levels",
  });

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { SteamSetsCore } from "@steamsets/client-ts/core.js";
import { adminGiveawaysUploadArtwork } from "@steamsets/client-ts/funcs/adminGiveawaysUploadArtwork.js";

// Use `SteamSetsCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const steamSets = new SteamSetsCore({
  token: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const res = await adminGiveawaysUploadArtwork(steamSets, {
    crop: {
      height: 236830,
      width: 996315,
      x: 238703,
      y: 647249,
    },
    product: "levels",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("adminGiveawaysUploadArtwork failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [components.AdminGiveawaysUploadArtworkRequestBody](../../models/components/admingiveawaysuploadartworkrequestbody.md)                                                         | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[operations.AdminGiveawaysUploadArtworkResponse](../../models/operations/admingiveawaysuploadartworkresponse.md)\>**

### Errors

| Error Type               | Status Code              | Content Type             |
| ------------------------ | ------------------------ | ------------------------ |
| errors.ErrorModel        | 400, 401, 403, 404, 422  | application/problem+json |
| errors.ErrorModel        | 500, 503                 | application/problem+json |
| errors.SDKError          | 4XX, 5XX                 | \*/\*                    |