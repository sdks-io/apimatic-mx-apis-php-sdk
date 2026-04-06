
# Microdeposit Verify Request

*This model accepts additional fields of type array.*

## Structure

`MicrodepositVerifyRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `depositAmount1` | `?float` | Optional | The amount of the first microdeposit sent for account verification. | getDepositAmount1(): ?float | setDepositAmount1(?float depositAmount1): void |
| `depositAmount2` | `?float` | Optional | The amount of the second microdeposit sent for account verification. | getDepositAmount2(): ?float | setDepositAmount2(?float depositAmount2): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "deposit_amount_1": 0.12,
  "deposit_amount_2": 0.15,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

