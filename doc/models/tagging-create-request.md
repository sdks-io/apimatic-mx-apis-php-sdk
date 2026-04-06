
# Tagging Create Request

*This model accepts additional fields of type array.*

## Structure

`TaggingCreateRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `tagGuid` | `string` | Required | The unique identifier for the tag. | getTagGuid(): string | setTagGuid(string tagGuid): void |
| `transactionGuid` | `string` | Required | The unique identifier for the `transaction`. | getTransactionGuid(): string | setTransactionGuid(string transactionGuid): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "tag_guid": "TAG-40faf068-abb4-405c-8f6a-e883ed541fff",
  "transaction_guid": "TRN-810828b0-5210-4878-9bd3-f4ce514f90c4",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

