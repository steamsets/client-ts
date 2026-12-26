# TrafficCrawler

## Example Usage

```typescript
import { TrafficCrawler } from "@steamsets/client-ts/models/components";

let value: TrafficCrawler = {
  ips: 797775,
  operator: "Anthropic",
  pages: 325256,
  token: "ClaudeBot",
};
```

## Fields

| Field                                                                              | Type                                                                               | Required                                                                           | Description                                                                        | Example                                                                            |
| ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| `google`                                                                           | [components.TrafficCrawlerGoogle](../../models/components/trafficcrawlergoogle.md) | :heavy_minus_sign:                                                                 | N/A                                                                                |                                                                                    |
| `ips`                                                                              | *number*                                                                           | :heavy_check_mark:                                                                 | N/A                                                                                |                                                                                    |
| `operator`                                                                         | *string*                                                                           | :heavy_check_mark:                                                                 | Who runs it; empty when unknown                                                    | Anthropic                                                                          |
| `pages`                                                                            | *number*                                                                           | :heavy_check_mark:                                                                 | N/A                                                                                |                                                                                    |
| `token`                                                                            | *string*                                                                           | :heavy_check_mark:                                                                 | The crawler's name in its user agent, which a rule that blocks it matches          | ClaudeBot                                                                          |