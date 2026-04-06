
# Enhance Transactions Response Body

*This model accepts additional fields of type array.*

## Structure

`EnhanceTransactionsResponseBody`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `transactions` | [`?(EnhanceTransactionResponse[])`](../../doc/models/enhance-transaction-response.md) | Optional | - | getTransactions(): ?array | setTransactions(?array transactions): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "transactions": [
    {
      "amount": 157.0,
      "categorized_by": 248,
      "category": "category6",
      "category_guid": "category_guid8",
      "described_by": 168,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "amount": 157.0,
      "categorized_by": 248,
      "category": "category6",
      "category_guid": "category_guid8",
      "described_by": 168,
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

