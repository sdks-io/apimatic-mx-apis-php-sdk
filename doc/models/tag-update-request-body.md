
# Tag Update Request Body

*This model accepts additional fields of type array.*

## Structure

`TagUpdateRequestBody`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `tag` | [`?TagUpdateRequest`](../../doc/models/tag-update-request.md) | Optional | - | getTag(): ?TagUpdateRequest | setTag(?TagUpdateRequest tag): void |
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

