
# Repeating Transactions Response Body

*This model accepts additional fields of type array.*

## Structure

`RepeatingTransactionsResponseBody`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `repeatingTransactions` | [`?(RepeatingTransactionResponse[])`](../../doc/models/repeating-transaction-response.md) | Optional | - | getRepeatingTransactions(): ?array | setRepeatingTransactions(?array repeatingTransactions): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "repeating_transactions": [
    {
      "account_guid": "account_guid4",
      "amount": 253.8,
      "description": "description8",
      "guid": "guid2",
      "member_guid": "member_guid2",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

