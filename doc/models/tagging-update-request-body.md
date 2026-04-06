
# Tagging Update Request Body

*This model accepts additional fields of type array.*

## Structure

`TaggingUpdateRequestBody`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `tagging` | [`?TaggingUpdateRequest`](../../doc/models/tagging-update-request.md) | Optional | - | getTagging(): ?TaggingUpdateRequest | setTagging(?TaggingUpdateRequest tagging): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "tagging": {
    "tag_guid": "tag_guid0",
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

