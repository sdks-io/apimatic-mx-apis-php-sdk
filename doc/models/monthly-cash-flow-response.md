
# Monthly Cash Flow Response

*This model accepts additional fields of type array.*

## Structure

`MonthlyCashFlowResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `guid` | `?string` | Optional | Unique identifier for the monthly cash flow profile. Defined by MX. | getGuid(): ?string | setGuid(?string guid): void |
| `userGuid` | `?string` | Optional | Unique identifier for the user the monthly cash flow profile is attached to. Defined by MX. | getUserGuid(): ?string | setUserGuid(?string userGuid): void |
| `budgetedIncome` | `?float` | Optional | The amount of the budgeted income for the user. | getBudgetedIncome(): ?float | setBudgetedIncome(?float budgetedIncome): void |
| `budgetedExpenses` | `?float` | Optional | The amount of the budgeted expenses for the user. | getBudgetedExpenses(): ?float | setBudgetedExpenses(?float budgetedExpenses): void |
| `goalsContribution` | `?float` | Optional | The monthly dollar amount allocated for goals. | getGoalsContribution(): ?float | setGoalsContribution(?float goalsContribution): void |
| `estimatedGoalsContribution` | `?float` | Optional | The estimated monthly dollar amount allocated for goals calculated from income and budgets. | getEstimatedGoalsContribution(): ?float | setEstimatedGoalsContribution(?float estimatedGoalsContribution): void |
| `usesEstimatedGoalsContribution` | `?bool` | Optional | Indicates if the user uses estimated goals contribution. | getUsesEstimatedGoalsContribution(): ?bool | setUsesEstimatedGoalsContribution(?bool usesEstimatedGoalsContribution): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "guid": "MCF-4e431124-4a29-abf9-f059-ab232ac14dbf",
  "user_guid": "USR-6c83f63c-efcc-0189-3f14-100f0bad378a",
  "budgeted_income": 5000.0,
  "budgeted_expenses": 3500.0,
  "goals_contribution": 500.0,
  "uses_estimated_goals_contribution": false,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

