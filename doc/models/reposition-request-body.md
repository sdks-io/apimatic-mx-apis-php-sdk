
# Reposition Request Body

*This model accepts additional fields of type array.*

## Structure

`RepositionRequestBody`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `goals` | [`?(RepositionRequest[])`](../../doc/models/reposition-request.md) | Optional | - | getGoals(): ?array | setGoals(?array goals): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "goals": [
    {
      "guid": "guid4",
      "position": 184,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

