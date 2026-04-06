
# Account Numbers Response Body

*This model accepts additional fields of type array.*

## Structure

`AccountNumbersResponseBody`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `accountNumbers` | [`?(AccountNumberResponse[])`](../../doc/models/account-number-response.md) | Optional | - | getAccountNumbers(): ?array | setAccountNumbers(?array accountNumbers): void |
| `pagination` | [`?PaginationResponse`](../../doc/models/pagination-response.md) | Optional | - | getPagination(): ?PaginationResponse | setPagination(?PaginationResponse pagination): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "account_numbers": [
    {
      "account_guid": "account_guid4",
      "account_number": "account_number8",
      "guid": "guid2",
      "institution_number": "institution_number0",
      "loan_guarantor": "loan_guarantor2",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "account_guid": "account_guid4",
      "account_number": "account_number8",
      "guid": "guid2",
      "institution_number": "institution_number0",
      "loan_guarantor": "loan_guarantor2",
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

