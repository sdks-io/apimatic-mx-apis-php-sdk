
# Transaction Update Request Body

*This model accepts additional fields of type array.*

## Structure

`TransactionUpdateRequestBody`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `transaction` | [`?TransactionUpdateRequest`](../../doc/models/transaction-update-request.md) | Optional | - | getTransaction(): ?TransactionUpdateRequest | setTransaction(?TransactionUpdateRequest transaction): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "transaction": {
    "description": "description8",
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

