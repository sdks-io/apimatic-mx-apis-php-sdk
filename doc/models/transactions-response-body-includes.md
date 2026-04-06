
# Transactions Response Body Includes

*This model accepts additional fields of type array.*

## Structure

`TransactionsResponseBodyIncludes`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `transactions` | [`?(TransactionIncludesResponse[])`](../../doc/models/transaction-includes-response.md) | Optional | - | getTransactions(): ?array | setTransactions(?array transactions): void |
| `pagination` | [`?PaginationResponse`](../../doc/models/pagination-response.md) | Optional | - | getPagination(): ?PaginationResponse | setPagination(?PaginationResponse pagination): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "transactions": [
    {
      "account_guid": "account_guid4",
      "account_id": "account_id0",
      "amount": 157.0,
      "category": "category6",
      "category_guid": "category_guid8",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "account_guid": "account_guid4",
      "account_id": "account_id0",
      "amount": 157.0,
      "category": "category6",
      "category_guid": "category_guid8",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "account_guid": "account_guid4",
      "account_id": "account_id0",
      "amount": 157.0,
      "category": "category6",
      "category_guid": "category_guid8",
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

