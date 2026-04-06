
# Category Response Body

*This model accepts additional fields of type array.*

## Structure

`CategoryResponseBody`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `category` | [`?CategoryResponse`](../../doc/models/category-response.md) | Optional | - | getCategory(): ?CategoryResponse | setCategory(?CategoryResponse category): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "category": {
    "created_at": "created_at0",
    "guid": "guid6",
    "is_default": false,
    "is_income": false,
    "metadata": "metadata4",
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

