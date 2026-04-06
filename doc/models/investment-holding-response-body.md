
# Investment Holding Response Body

*This model accepts additional fields of type array.*

## Structure

`InvestmentHoldingResponseBody`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `investmentHolding` | [`?InvestmentHoldingResponse`](../../doc/models/investment-holding-response.md) | Optional | - | getInvestmentHolding(): ?InvestmentHoldingResponse | setInvestmentHolding(?InvestmentHoldingResponse investmentHolding): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "investment_holding": {
    "account_guid": "account_guid0",
    "cost_basis": 79.68,
    "coupon_yield": "coupon_yield0",
    "currency_code": "currency_code0",
    "current_price": 35.3,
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

