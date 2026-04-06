
# Pagination Response

*This model accepts additional fields of type array.*

## Structure

`PaginationResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `currentPage` | `?int` | Optional | The page delivered by the current response. | getCurrentPage(): ?int | setCurrentPage(?int currentPage): void |
| `perPage` | `?int` | Optional | The number of records delivered with each page. | getPerPage(): ?int | setPerPage(?int perPage): void |
| `totalEntries` | `?int` | Optional | The total number of records available. | getTotalEntries(): ?int | setTotalEntries(?int totalEntries): void |
| `totalPages` | `?int` | Optional | The total number of pages available. | getTotalPages(): ?int | setTotalPages(?int totalPages): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "current_page": 1,
  "per_page": 25,
  "total_entries": 1,
  "total_pages": 1,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

