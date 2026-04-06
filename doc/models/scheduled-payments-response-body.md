
# Scheduled Payments Response Body

*This model accepts additional fields of type array.*

## Structure

`ScheduledPaymentsResponseBody`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `scheduledPayments` | [`?(ScheduledPaymentResponse[])`](../../doc/models/scheduled-payment-response.md) | Optional | - | getScheduledPayments(): ?array | setScheduledPayments(?array scheduledPayments): void |
| `pagination` | [`?PaginationResponse`](../../doc/models/pagination-response.md) | Optional | - | getPagination(): ?PaginationResponse | setPagination(?PaginationResponse pagination): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "scheduled_payments": [
    {
      "amount": 56.72,
      "created_at": "created_at8",
      "description": "description0",
      "guid": "guid4",
      "is_completed": false,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "amount": 56.72,
      "created_at": "created_at8",
      "description": "description0",
      "guid": "guid4",
      "is_completed": false,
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

