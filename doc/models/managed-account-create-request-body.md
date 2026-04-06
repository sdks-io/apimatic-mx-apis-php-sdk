
# Managed Account Create Request Body

*This model accepts additional fields of type array.*

## Structure

`ManagedAccountCreateRequestBody`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `account` | [`?ManagedAccountCreateRequest`](../../doc/models/managed-account-create-request.md) | Optional | - | getAccount(): ?ManagedAccountCreateRequest | setAccount(?ManagedAccountCreateRequest account): void |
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
    "balance": 51.24,
    "id": "id0",
    "name": "name0",
    "type": "type0",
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

