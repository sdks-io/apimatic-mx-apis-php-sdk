
# Microdeposit Verify Request Body

*This model accepts additional fields of type array.*

## Structure

`MicrodepositVerifyRequestBody`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `microDeposit` | [`?MicrodepositVerifyRequest`](../../doc/models/microdeposit-verify-request.md) | Optional | - | getMicroDeposit(): ?MicrodepositVerifyRequest | setMicroDeposit(?MicrodepositVerifyRequest microDeposit): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "micro_deposit": {
    "deposit_amount_1": 169.96,
    "deposit_amount_2": 236.94,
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

