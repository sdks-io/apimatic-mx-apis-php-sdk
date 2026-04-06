
# Tagging Update Request

*This model accepts additional fields of type array.*

## Structure

`TaggingUpdateRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `tagGuid` | `string` | Required | The unique identifier for the tagging. | getTagGuid(): string | setTagGuid(string tagGuid): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "tag_guid": "TAG-40faf068-abb4-405c-8f6a-e883ed541fff",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

