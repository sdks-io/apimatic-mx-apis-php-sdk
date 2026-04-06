
# Spending Plans Response Body

*This model accepts additional fields of type array.*

## Structure

`SpendingPlansResponseBody`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `spendingPlans` | [`?(SpendingPlanResponse[])`](../../doc/models/spending-plan-response.md) | Optional | - | getSpendingPlans(): ?array | setSpendingPlans(?array spendingPlans): void |
| `pagination` | [`?PaginationResponse`](../../doc/models/pagination-response.md) | Optional | - | getPagination(): ?PaginationResponse | setPagination(?PaginationResponse pagination): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "spending_plans": [
    {
      "created_at": "created_at6",
      "current_iteration_number": 70,
      "guid": "guid0",
      "updated_at": "updated_at8",
      "user_guid": "user_guid2",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "created_at": "created_at6",
      "current_iteration_number": 70,
      "guid": "guid0",
      "updated_at": "updated_at8",
      "user_guid": "user_guid2",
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

