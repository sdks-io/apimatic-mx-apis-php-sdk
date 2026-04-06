
# Category Create Request Body

*This model accepts additional fields of type array.*

## Structure

`CategoryCreateRequestBody`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `category` | [`?CategoryCreateRequest`](../../doc/models/category-create-request.md) | Optional | - | getCategory(): ?CategoryCreateRequest | setCategory(?CategoryCreateRequest category): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "category": {
    "metadata": "metadata4",
    "name": "name2",
    "parent_guid": "parent_guid0",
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

