
# Insight Update Request Body

*This model accepts additional fields of type array.*

## Structure

`InsightUpdateRequestBody`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `insight` | [`?InsightUpdateRequest`](../../doc/models/insight-update-request.md) | Optional | - | getInsight(): ?InsightUpdateRequest | setInsight(?InsightUpdateRequest insight): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "insight": {
    "has_been_displayed": false,
    "is_dismissed": false,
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

