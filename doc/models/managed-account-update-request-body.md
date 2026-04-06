
# Managed Account Update Request Body

*This model accepts additional fields of type array.*

## Structure

`ManagedAccountUpdateRequestBody`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `account` | [`?ManagedAccountUpdateRequest`](../../doc/models/managed-account-update-request.md) | Optional | - | getAccount(): ?ManagedAccountUpdateRequest | setAccount(?ManagedAccountUpdateRequest account): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "account": {
    "account_number": "account_number0",
    "apr": 141.78,
    "apy": 30.58,
    "available_balance": 218.12,
    "available_credit": 34.14,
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

