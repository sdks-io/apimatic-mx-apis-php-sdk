
# Microdeposit Request Body

*This model accepts additional fields of type array.*

## Structure

`MicrodepositRequestBody`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `microDeposit` | [`?MicrodepositElements`](../../doc/models/microdeposit-elements.md) | Optional | - | getMicroDeposit(): ?MicrodepositElements | setMicroDeposit(?MicrodepositElements microDeposit): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "micro_deposit": {
    "account_name": "account_name2",
    "account_number": "account_number4",
    "account_type": "CREDIT_CARD",
    "email": "email2",
    "first_name": "first_name4",
    "last_name": "last_name2",
    "routing_number": "routing_number8",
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

