
# Enhance Transactions Request

*This model accepts additional fields of type array.*

## Structure

`EnhanceTransactionsRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `amount` | `?float` | Optional | The monetary amount of the `transaction`. | getAmount(): ?float | setAmount(?float amount): void |
| `description` | `string` | Required | The description of the `transaction` to be enhanced. | getDescription(): string | setDescription(string description): void |
| `extendedTransactionType` | `?string` | Optional | The transaction type assigned by the partner. | getExtendedTransactionType(): ?string | setExtendedTransactionType(?string extendedTransactionType): void |
| `id` | `string` | Required | The unique partner-defined identifier for the `transaction`. | getId(): string | setId(string id): void |
| `memo` | `?string` | Optional | This field contains additional descriptive information about the `transaction`. | getMemo(): ?string | setMemo(?string memo): void |
| `merchantCategoryCode` | `?int` | Optional | The ISO 18245 category code for the `transaction`. | getMerchantCategoryCode(): ?int | setMerchantCategoryCode(?int merchantCategoryCode): void |
| `type` | [`?string(Type)`](../../doc/models/type.md) | Optional | The type of transaction. Can be either `CREDIT` or `DEBIT`. | getType(): ?string | setType(?string type): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "amount": 61.11,
  "description": "ubr* pending.uber.com",
  "extended_transaction_type": "partner_transaction_type",
  "id": "ID-123",
  "memo": "Additional-information*on_transaction",
  "merchant_category_code": 4121,
  "type": "DEBIT",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

