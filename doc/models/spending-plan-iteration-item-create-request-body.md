
# Spending Plan Iteration Item Create Request Body

*This model accepts additional fields of type array.*

## Structure

`SpendingPlanIterationItemCreateRequestBody`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `categoryGuid` | `?string` | Optional | The unique identifier for the category. Defined by MX. | getCategoryGuid(): ?string | setCategoryGuid(?string categoryGuid): void |
| `itemType` | `?float` | Optional | The type of transaction grouping for the spending plan `iteration_item` (0 = `RECURRING_EXPENSE`, 1 = `PLANNED_EXPENSE`, 2 = `OTHER_EXPENSE`, 3 = `INCOME`). | getItemType(): ?float | setItemType(?float itemType): void |
| `plannedAmount` | `float` | Required | The total amount planned for a spending plan `iteration_item`. | getPlannedAmount(): float | setPlannedAmount(float plannedAmount): void |
| `scheduledPaymentGuid` | `?string` | Optional | The unique identifier for the `scheduled_payment_guid` associated with the spending plan `iteration_item`. Defined by MX. | getScheduledPaymentGuid(): ?string | setScheduledPaymentGuid(?string scheduledPaymentGuid): void |
| `topLevelCategoryGuid` | `?string` | Optional | The unique identifier for the `top_level_category_guid` associated with the spending plan `iteration_item`. Defined by MX. | getTopLevelCategoryGuid(): ?string | setTopLevelCategoryGuid(?string topLevelCategoryGuid): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "category_guid": "CAT-b6d61a19-30a7-e852-2703-bdfb4072289e",
  "item_type": 1.0,
  "planned_amount": 61.11,
  "scheduled_payment_guid": "SCP-c731988a-712f-4f83-9b3b-0aa5b3d5208b",
  "top_level_category_guid": "CAT-9588eaad-90a4-bb5c-66c8-1812503d0db8",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

