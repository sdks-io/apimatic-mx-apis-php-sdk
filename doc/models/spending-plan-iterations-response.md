
# Spending Plan Iterations Response

*This model accepts additional fields of type array.*

## Structure

`SpendingPlanIterationsResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `iterations` | [`?(SpendingPlanIterationResponse[])`](../../doc/models/spending-plan-iteration-response.md) | Optional | - | getIterations(): ?array | setIterations(?array iterations): void |
| `pagination` | [`?PaginationResponse`](../../doc/models/pagination-response.md) | Optional | - | getPagination(): ?PaginationResponse | setPagination(?PaginationResponse pagination): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "iterations": [
    {
      "created_at": "created_at8",
      "end_on": "end_on4",
      "guid": "guid4",
      "iteration_number": 10,
      "spending_plan_guid": "spending_plan_guid6",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "created_at": "created_at8",
      "end_on": "end_on4",
      "guid": "guid4",
      "iteration_number": 10,
      "spending_plan_guid": "spending_plan_guid6",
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

