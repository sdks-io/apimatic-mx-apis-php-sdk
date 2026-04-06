
# Payment Account Body

*This model accepts additional fields of type array.*

## Structure

`PaymentAccountBody`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `paymentAccount` | [`?PaymentAccount1`](../../doc/models/payment-account-1.md) | Optional | - | getPaymentAccount(): ?PaymentAccount1 | setPaymentAccount(?PaymentAccount1 paymentAccount): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "payment_account": {
    "account_guid": "account_guid2",
    "member_guid": "member_guid0",
    "user_guid": "user_guid8",
    "account_name": "account_name4",
    "account_number": {
      "key1": "val1",
      "key2": "val2"
    },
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

