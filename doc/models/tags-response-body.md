
# Tags Response Body

*This model accepts additional fields of type array.*

## Structure

`TagsResponseBody`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `tags` | [`?(TagResponse[])`](../../doc/models/tag-response.md) | Optional | - | getTags(): ?array | setTags(?array tags): void |
| `pagination` | [`?PaginationResponse`](../../doc/models/pagination-response.md) | Optional | - | getPagination(): ?PaginationResponse | setPagination(?PaginationResponse pagination): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "tags": [
    {
      "guid": "guid4",
      "name": "name0",
      "user_guid": "user_guid2",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "guid": "guid4",
      "name": "name0",
      "user_guid": "user_guid2",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "guid": "guid4",
      "name": "name0",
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

