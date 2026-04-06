
# Monthly Cash Flow Response Body

*This model accepts additional fields of type array.*

## Structure

`MonthlyCashFlowResponseBody`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `monthlyCashFlowProfile` | [`?MonthlyCashFlowResponse`](../../doc/models/monthly-cash-flow-response.md) | Optional | - | getMonthlyCashFlowProfile(): ?MonthlyCashFlowResponse | setMonthlyCashFlowProfile(?MonthlyCashFlowResponse monthlyCashFlowProfile): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "monthly_cash_flow_profile": {
    "guid": "guid8",
    "user_guid": "user_guid6",
    "budgeted_income": 133.14,
    "budgeted_expenses": 204.18,
    "goals_contribution": 165.46,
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

