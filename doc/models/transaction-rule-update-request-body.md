
# Transaction Rule Update Request Body

*This model accepts additional fields of type array.*

## Structure

`TransactionRuleUpdateRequestBody`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `transactionRule` | [`?TransactionRuleUpdateRequest`](../../doc/models/transaction-rule-update-request.md) | Optional | - | getTransactionRule(): ?TransactionRuleUpdateRequest | setTransactionRule(?TransactionRuleUpdateRequest transactionRule): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "transaction_rule": {
    "category_guid": "category_guid4",
    "description": "description2",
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

