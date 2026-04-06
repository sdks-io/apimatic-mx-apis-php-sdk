
# Spending Plan Account Response

*This model accepts additional fields of type array.*

## Structure

`SpendingPlanAccountResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `accountGuid` | `?string` | Optional | The unique identifier for an account. Defined by MX. | getAccountGuid(): ?string | setAccountGuid(?string accountGuid): void |
| `clientGuid` | `?string` | Optional | The unique identifier for the client associated with the insight. Defined by MX. | getClientGuid(): ?string | setClientGuid(?string clientGuid): void |
| `createdAt` | `?string` | Optional | The date and time the spending plan account was created, represented in ISO 8601 format with a timestamp. | getCreatedAt(): ?string | setCreatedAt(?string createdAt): void |
| `guid` | `?string` | Optional | The unique identifier for the spending plan account. Defined by MX. | getGuid(): ?string | setGuid(?string guid): void |
| `spendingPlanGuid` | `?string` | Optional | The unique identifier for the spending plan. Defined by MX. | getSpendingPlanGuid(): ?string | setSpendingPlanGuid(?string spendingPlanGuid): void |
| `updatedAt` | `?string` | Optional | The date and time the resource was last updated in ISO 8601 format with a timestamp.<br><br>For categories, this field will always be `null` when `is_default` is `true`. | getUpdatedAt(): ?string | setUpdatedAt(?string updatedAt): void |
| `userGuid` | `?string` | Optional | The unique identifier for the user. Defined by MX. | getUserGuid(): ?string | setUserGuid(?string userGuid): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "account_guid": "ACT-06d7f44b-caae-0f6e-1384-01f52e75dcb1",
  "client_guid": "CLT-abcd-1234",
  "created_at": "02/13/2025 18:08:00",
  "guid": "SPA-c76e4a85-b2c4-4335-82b7-8f8b8f28c35a",
  "spending_plan_guid": "SPL-dbfe201d-c341-4bff-93c0-62a918d0b600",
  "updated_at": "02/13/2025 18:09:00",
  "user_guid": "USR-fa7537f3-48aa-a683-a02a-b18940482f54",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

