
# Spending Plan Iteration Response

*This model accepts additional fields of type array.*

## Structure

`SpendingPlanIterationResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `createdAt` | `?string` | Optional | The date and time the spending plan iteration was created, represented in ISO 8601 format with a timestamp. | getCreatedAt(): ?string | setCreatedAt(?string createdAt): void |
| `endOn` | `?string` | Optional | The date on which the spending plan iteration ends. | getEndOn(): ?string | setEndOn(?string endOn): void |
| `guid` | `?string` | Optional | The unique identifier for the spending plan iteration. Defined by MX. | getGuid(): ?string | setGuid(?string guid): void |
| `iterationNumber` | `?int` | Optional | The current iteration number for the spending plan iteration. | getIterationNumber(): ?int | setIterationNumber(?int iterationNumber): void |
| `spendingPlanGuid` | `?string` | Optional | The unique identifier for the spending plan. Defined by MX. | getSpendingPlanGuid(): ?string | setSpendingPlanGuid(?string spendingPlanGuid): void |
| `startOn` | `?string` | Optional | The date on which the spending plan iteration starts. | getStartOn(): ?string | setStartOn(?string startOn): void |
| `updatedAt` | `?string` | Optional | The date and time the resource was last updated in ISO 8601 format with a timestamp.<br><br>For categories, this field will always be `null` when `is_default` is `true`. | getUpdatedAt(): ?string | setUpdatedAt(?string updatedAt): void |
| `userGuid` | `?string` | Optional | The unique identifier for the user. Defined by MX. | getUserGuid(): ?string | setUserGuid(?string userGuid): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "created_at": "02/13/2025 18:08:00",
  "end_on": "2023-05-31",
  "guid": "SPI-848e6648-3fa3-4632-ac8f-e65f03167102",
  "iteration_number": 1,
  "spending_plan_guid": "SPL-dbfe201d-c341-4bff-93c0-62a918d0b600",
  "start_on": "2023-05-01",
  "updated_at": "02/13/2025 18:09:00",
  "user_guid": "USR-fa7537f3-48aa-a683-a02a-b18940482f54",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

