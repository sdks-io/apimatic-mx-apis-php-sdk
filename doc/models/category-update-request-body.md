
# Category Update Request Body

*This model accepts additional fields of type array.*

## Structure

`CategoryUpdateRequestBody`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `category` | [`?CategoryUpdateRequest`](../../doc/models/category-update-request.md) | Optional | - | getCategory(): ?CategoryUpdateRequest | setCategory(?CategoryUpdateRequest category): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "category": {
    "metadata": "metadata4",
    "name": "name2",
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

