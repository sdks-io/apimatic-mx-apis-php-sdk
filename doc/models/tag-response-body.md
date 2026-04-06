
# Tag Response Body

*This model accepts additional fields of type array.*

## Structure

`TagResponseBody`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `tag` | [`?TagResponse`](../../doc/models/tag-response.md) | Optional | - | getTag(): ?TagResponse | setTag(?TagResponse tag): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "tag": {
    "guid": "guid0",
    "name": "name6",
    "user_guid": "user_guid8",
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

