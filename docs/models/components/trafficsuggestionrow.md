# TrafficSuggestionRow

## Example Usage

```typescript
import { TrafficSuggestionRow } from "@steamsets/client-ts/models/components";

let value: TrafficSuggestionRow = {
  collateral: {
    humanIps: 364997,
    signedInIps: 798028,
  },
  detector: "networks/v1",
  evidence: {
    facts: {
      "key": 917904,
      "key1": 510644,
    },
    ips: 605718,
    labels: {
      "key": "<value>",
    },
    pages: 687002,
  },
  explanation: "<value>",
  id: "network:AS132203",
  kind: "network",
  landsIn: {
    action: "block",
    cap: 892113,
    expressionAfter: "<value>",
    expressionBefore: "<value>",
    op: "rule_asn_set",
    ruleId: "<id>",
    ruleName: "<value>",
  },
  state: {
    by: "<value>",
    note: "<value>",
    phase: "snoozed",
    reason: "<value>",
    reopenAtPages: 469086,
  },
  target: "<value>",
  tier: "needs_you",
  tierReason: "deletes_rule",
  title: "<value>",
};
```

## Fields

| Field                                                                                                                         | Type                                                                                                                          | Required                                                                                                                      | Description                                                                                                                   | Example                                                                                                                       |
| ----------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| `collateral`                                                                                                                  | [components.TrafficSuggestionCollateral](../../models/components/trafficsuggestioncollateral.md)                              | :heavy_check_mark:                                                                                                            | N/A                                                                                                                           |                                                                                                                               |
| `detector`                                                                                                                    | *string*                                                                                                                      | :heavy_check_mark:                                                                                                            | N/A                                                                                                                           | networks/v1                                                                                                                   |
| `evidence`                                                                                                                    | [components.TrafficSuggestionEvidence](../../models/components/trafficsuggestionevidence.md)                                  | :heavy_check_mark:                                                                                                            | N/A                                                                                                                           |                                                                                                                               |
| `explanation`                                                                                                                 | *string*                                                                                                                      | :heavy_check_mark:                                                                                                            | The analyst's line, its figures filled in from the detector; empty without one                                                |                                                                                                                               |
| `foundAt`                                                                                                                     | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)                                 | :heavy_minus_sign:                                                                                                            | N/A                                                                                                                           |                                                                                                                               |
| `id`                                                                                                                          | *string*                                                                                                                      | :heavy_check_mark:                                                                                                            | N/A                                                                                                                           | network:AS132203                                                                                                              |
| `kind`                                                                                                                        | [components.TrafficSuggestionRowKind](../../models/components/trafficsuggestionrowkind.md)                                    | :heavy_check_mark:                                                                                                            | N/A                                                                                                                           |                                                                                                                               |
| `landsIn`                                                                                                                     | [components.TrafficSuggestionLanding](../../models/components/trafficsuggestionlanding.md)                                    | :heavy_check_mark:                                                                                                            | N/A                                                                                                                           |                                                                                                                               |
| `lastSeenAt`                                                                                                                  | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)                                 | :heavy_minus_sign:                                                                                                            | N/A                                                                                                                           |                                                                                                                               |
| `state`                                                                                                                       | [components.TrafficSuggestionState](../../models/components/trafficsuggestionstate.md)                                        | :heavy_check_mark:                                                                                                            | N/A                                                                                                                           |                                                                                                                               |
| `target`                                                                                                                      | *string*                                                                                                                      | :heavy_check_mark:                                                                                                            | AS<n>, the user agent (a newline then the Accept-Language for a language key), the crawler token, the TLS hash or the rule id |                                                                                                                               |
| `tier`                                                                                                                        | [components.TrafficSuggestionRowTier](../../models/components/trafficsuggestionrowtier.md)                                    | :heavy_check_mark:                                                                                                            | N/A                                                                                                                           |                                                                                                                               |
| `tierReason`                                                                                                                  | [components.TierReason](../../models/components/tierreason.md)                                                                | :heavy_check_mark:                                                                                                            | N/A                                                                                                                           |                                                                                                                               |
| `title`                                                                                                                       | *string*                                                                                                                      | :heavy_check_mark:                                                                                                            | Built by code, never by the analyst                                                                                           |                                                                                                                               |