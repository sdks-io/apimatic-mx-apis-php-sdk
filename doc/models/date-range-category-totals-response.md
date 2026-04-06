
# Date Range Category Totals Response

*This model accepts additional fields of type array.*

## Structure

`DateRangeCategoryTotalsResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `categoryGuid` | `?string` | Optional | The unique identifier for the category. Defined by MX. | getCategoryGuid(): ?string | setCategoryGuid(?string categoryGuid): void |
| `endDate` | `?int` | Optional | The Unix timestamp for the end date of the date range. | getEndDate(): ?int | setEndDate(?int endDate): void |
| `startDate` | `?int` | Optional | The Unix timestamp for the start date of the date range. | getStartDate(): ?int | setStartDate(?int startDate): void |
| `total` | `?float` | Optional | The total amount for the category within the date range. | getTotal(): ?float | setTotal(?float total): void |
| `userGuid` | `?string` | Optional | The unique identifier for the user. Defined by MX. | getUserGuid(): ?string | setUserGuid(?string userGuid): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "category_guid": "CAT-bf9f3294-4c40-1677-d269-54fbc189faf3",
  "end_date": 1466056800,
  "start_date": 1459490400,
  "total": 155.72,
  "user_guid": "USR-d8843e3e-7153-ce05-db54-fb3241c15d94",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

