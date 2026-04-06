
# Members Response Body

*This model accepts additional fields of type array.*

## Structure

`MembersResponseBody`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `members` | [`?(MemberResponse[])`](../../doc/models/member-response.md) | Optional | - | getMembers(): ?array | setMembers(?array members): void |
| `pagination` | [`?PaginationResponse`](../../doc/models/pagination-response.md) | Optional | - | getPagination(): ?PaginationResponse | setPagination(?PaginationResponse pagination): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "members": [
    {
      "aggregated_at": "aggregated_at4",
      "background_aggregation_is_disabled": false,
      "connection_status": "DENIED",
      "connection_status_message": "connection_status_message0",
      "error": {
        "key1": "val1",
        "key2": "val2"
      },
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "aggregated_at": "aggregated_at4",
      "background_aggregation_is_disabled": false,
      "connection_status": "DENIED",
      "connection_status_message": "connection_status_message0",
      "error": {
        "key1": "val1",
        "key2": "val2"
      },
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

