
# Split Transactions Response Body

*This model accepts additional fields of type array.*

## Structure

`SplitTransactionsResponseBody`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `transactions` | [`?(TransactionResponse[])`](../../doc/models/transaction-response.md) | Optional | - | getTransactions(): ?array | setTransactions(?array transactions): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "transactions": [
    {
      "account_guid": "account_guid4",
      "account_id": "account_id0",
      "amount": 157.0,
      "category": "category6",
      "category_guid": "category_guid8",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "account_guid": "account_guid4",
      "account_id": "account_id0",
      "amount": 157.0,
      "category": "category6",
      "category_guid": "category_guid8",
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

