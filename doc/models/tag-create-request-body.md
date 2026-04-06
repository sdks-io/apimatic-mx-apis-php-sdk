
# Tag Create Request Body

*This model accepts additional fields of type array.*

## Structure

`TagCreateRequestBody`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `tag` | [`?TagCreateRequest`](../../doc/models/tag-create-request.md) | Optional | - | getTag(): ?TagCreateRequest | setTag(?TagCreateRequest tag): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "tag": {
    "name": "name6",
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

