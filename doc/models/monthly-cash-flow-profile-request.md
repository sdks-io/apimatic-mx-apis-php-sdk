
# Monthly Cash Flow Profile Request

*This model accepts additional fields of type array.*

## Structure

`MonthlyCashFlowProfileRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `goalsContribution` | `?float` | Optional | The monthly dollar amount allocated for goals. | getGoalsContribution(): ?float | setGoalsContribution(?float goalsContribution): void |
| `usesEstimatedGoalsContribution` | `?bool` | Optional | Determines if the user uses estimated goals contribution. | getUsesEstimatedGoalsContribution(): ?bool | setUsesEstimatedGoalsContribution(?bool usesEstimatedGoalsContribution): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "goals_contribution": 500.0,
  "uses_estimated_goals_contribution": false,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

