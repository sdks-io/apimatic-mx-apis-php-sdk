
# Tagging Create Request Body

*This model accepts additional fields of type array.*

## Structure

`TaggingCreateRequestBody`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `tagging` | [`?TaggingCreateRequest`](../../doc/models/tagging-create-request.md) | Optional | - | getTagging(): ?TaggingCreateRequest | setTagging(?TaggingCreateRequest tagging): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "tagging": {
    "tag_guid": "tag_guid0",
    "transaction_guid": "transaction_guid2",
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

