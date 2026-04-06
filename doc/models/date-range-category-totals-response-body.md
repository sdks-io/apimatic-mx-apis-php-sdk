
# Date Range Category Totals Response Body

*This model accepts additional fields of type array.*

## Structure

`DateRangeCategoryTotalsResponseBody`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `dateRangeCategoryTotals` | [`?(DateRangeCategoryTotalsResponse[])`](../../doc/models/date-range-category-totals-response.md) | Optional | - | getDateRangeCategoryTotals(): ?array | setDateRangeCategoryTotals(?array dateRangeCategoryTotals): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "date_range_category_totals": [
    {
      "category_guid": "category_guid4",
      "end_date": 20,
      "start_date": 96,
      "total": 92.78,
      "user_guid": "user_guid6",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "category_guid": "category_guid4",
      "end_date": 20,
      "start_date": 96,
      "total": 92.78,
      "user_guid": "user_guid6",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "category_guid": "category_guid4",
      "end_date": 20,
      "start_date": 96,
      "total": 92.78,
      "user_guid": "user_guid6",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

