
# Credit Card Product Response

*This model accepts additional fields of type array.*

## Structure

`CreditCardProductResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `creditCardProduct` | [`?CreditCardProduct`](../../doc/models/credit-card-product.md) | Optional | - | getCreditCardProduct(): ?CreditCardProduct | setCreditCardProduct(?CreditCardProduct creditCardProduct): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "credit_card_product": {
    "annual_fee": 110.08,
    "duration_of_introductory_rate_on_balance_transfer": 24,
    "duration_of_introductory_rate_on_purchases": 88,
    "guid": "guid2",
    "has_cashback_rewards": false,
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

