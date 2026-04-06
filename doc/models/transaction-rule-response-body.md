
# Transaction Rule Response Body

*This model accepts additional fields of type array.*

## Structure

`TransactionRuleResponseBody`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `transactionRule` | [`?TransactionRuleResponse`](../../doc/models/transaction-rule-response.md) | Optional | - | getTransactionRule(): ?TransactionRuleResponse | setTransactionRule(?TransactionRuleResponse transactionRule): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "transaction_rule": {
    "category_guid": "category_guid4",
    "created_at": "created_at0",
    "description": "description2",
    "guid": "guid6",
    "match_description": "match_description0",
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

