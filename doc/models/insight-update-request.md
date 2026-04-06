
# Insight Update Request

*This model accepts additional fields of type array.*

## Structure

`InsightUpdateRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `hasBeenDisplayed` | `?bool` | Optional | Indicates whether the insight has been shown to the end user. | getHasBeenDisplayed(): ?bool | setHasBeenDisplayed(?bool hasBeenDisplayed): void |
| `isDismissed` | `?bool` | Optional | Indicates whether the insight has been dismissed by the user. | getIsDismissed(): ?bool | setIsDismissed(?bool isDismissed): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "has_been_displayed": false,
  "is_dismissed": false,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

