
# Spending Plan Accounts Response

*This model accepts additional fields of type array.*

## Structure

`SpendingPlanAccountsResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `spendingPlanAccounts` | [`?(SpendingPlanAccountResponse[])`](../../doc/models/spending-plan-account-response.md) | Optional | - | getSpendingPlanAccounts(): ?array | setSpendingPlanAccounts(?array spendingPlanAccounts): void |
| `pagination` | [`?PaginationResponse`](../../doc/models/pagination-response.md) | Optional | - | getPagination(): ?PaginationResponse | setPagination(?PaginationResponse pagination): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "spending_plan_accounts": [
    {
      "account_guid": "account_guid8",
      "client_guid": "client_guid4",
      "created_at": "created_at0",
      "guid": "guid6",
      "spending_plan_guid": "spending_plan_guid8",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "pagination": {
    "current_page": 76,
    "per_page": 54,
    "total_entries": 184,
    "total_pages": 88,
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

