
# Insights Response Body

*This model accepts additional fields of type array.*

## Structure

`InsightsResponseBody`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `insights` | [`?(InsightResponse[])`](../../doc/models/insight-response.md) | Optional | - | getInsights(): ?array | setInsights(?array insights): void |
| `pagination` | [`?PaginationResponse`](../../doc/models/pagination-response.md) | Optional | - | getPagination(): ?PaginationResponse | setPagination(?PaginationResponse pagination): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "insights": [
    {
      "active_at": "active_at4",
      "client_guid": "client_guid4",
      "created_at": "created_at0",
      "cta_clicked_at": "cta_clicked_at6",
      "description": "description2",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "active_at": "active_at4",
      "client_guid": "client_guid4",
      "created_at": "created_at0",
      "cta_clicked_at": "cta_clicked_at6",
      "description": "description2",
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

