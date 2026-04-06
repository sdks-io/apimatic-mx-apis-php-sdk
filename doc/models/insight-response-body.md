
# Insight Response Body

*This model accepts additional fields of type array.*

## Structure

`InsightResponseBody`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `insight` | [`?InsightResponse`](../../doc/models/insight-response.md) | Optional | - | getInsight(): ?InsightResponse | setInsight(?InsightResponse insight): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "insight": {
    "active_at": "active_at8",
    "client_guid": "client_guid8",
    "created_at": "created_at4",
    "cta_clicked_at": "cta_clicked_at0",
    "description": "description6",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

