
# Monthly Cash Flow Profile Request Body

*This model accepts additional fields of type array.*

## Structure

`MonthlyCashFlowProfileRequestBody`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `monthlyCashFlowProfile` | [`?MonthlyCashFlowProfileRequest`](../../doc/models/monthly-cash-flow-profile-request.md) | Optional | - | getMonthlyCashFlowProfile(): ?MonthlyCashFlowProfileRequest | setMonthlyCashFlowProfile(?MonthlyCashFlowProfileRequest monthlyCashFlowProfile): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "monthly_cash_flow_profile": {
    "goals_contribution": 165.46,
    "uses_estimated_goals_contribution": false,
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

