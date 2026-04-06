
# Credit Card Product

*This model accepts additional fields of type array.*

## Structure

`CreditCardProduct`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `annualFee` | `?float` | Optional | The annual fee associated with the `credit_card_product`. | getAnnualFee(): ?float | setAnnualFee(?float annualFee): void |
| `durationOfIntroductoryRateOnBalanceTransfer` | `?int` | Optional | The duration of an introductory rate on balance transfers, given in months. | getDurationOfIntroductoryRateOnBalanceTransfer(): ?int | setDurationOfIntroductoryRateOnBalanceTransfer(?int durationOfIntroductoryRateOnBalanceTransfer): void |
| `durationOfIntroductoryRateOnPurchases` | `?int` | Optional | - | getDurationOfIntroductoryRateOnPurchases(): ?int | setDurationOfIntroductoryRateOnPurchases(?int durationOfIntroductoryRateOnPurchases): void |
| `guid` | `?string` | Optional | Unique identifier for the account. Defined by MX. | getGuid(): ?string | setGuid(?string guid): void |
| `hasCashbackRewards` | `?bool` | Optional | Indicates if the credit card product has cashback rewards. | getHasCashbackRewards(): ?bool | setHasCashbackRewards(?bool hasCashbackRewards): void |
| `hasOtherRewards` | `?bool` | Optional | This indicates whether the credit card offers a rewards system that is different than standard cashback or travel rewards. | getHasOtherRewards(): ?bool | setHasOtherRewards(?bool hasOtherRewards): void |
| `hasTravelRewards` | `?bool` | Optional | This indicates whether the credit card offers travel rewards. | getHasTravelRewards(): ?bool | setHasTravelRewards(?bool hasTravelRewards): void |
| `hasZeroIntroductoryAnnualFee` | `?bool` | Optional | This indicates whether the credit card offers a limited time period where a membership fee is waived. | getHasZeroIntroductoryAnnualFee(): ?bool | setHasZeroIntroductoryAnnualFee(?bool hasZeroIntroductoryAnnualFee): void |
| `hasZeroPercentIntroductoryRate` | `?bool` | Optional | This indicates whether the credit card offers a zero percent introductory rate. | getHasZeroPercentIntroductoryRate(): ?bool | setHasZeroPercentIntroductoryRate(?bool hasZeroPercentIntroductoryRate): void |
| `hasZeroPercentIntroductoryRateOnBalanceTransfer` | `?bool` | Optional | This indicates that the credit card offers a zero percent rate when transferring a balance from a different credit card. | getHasZeroPercentIntroductoryRateOnBalanceTransfer(): ?bool | setHasZeroPercentIntroductoryRateOnBalanceTransfer(?bool hasZeroPercentIntroductoryRateOnBalanceTransfer): void |
| `isAcceptingApplicants` | `?bool` | Optional | This indicates whether the financial institution is still accepting applicants for the credit card. | getIsAcceptingApplicants(): ?bool | setIsAcceptingApplicants(?bool isAcceptingApplicants): void |
| `isActiveCreditCardProduct` | `?bool` | Optional | This indicates whether the credit card is still supported by the financial institution. | getIsActiveCreditCardProduct(): ?bool | setIsActiveCreditCardProduct(?bool isActiveCreditCardProduct): void |
| `isSmallBusinessCard` | `?bool` | Optional | This indicates whether the credit card is associated with a small business. | getIsSmallBusinessCard(): ?bool | setIsSmallBusinessCard(?bool isSmallBusinessCard): void |
| `name` | `?string` | Optional | The name associated with the `credit_card_product`. | getName(): ?string | setName(?string name): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "annual_fee": 45.0,
  "guid": "CCA-b5bcd822-6d01-4e23-b8d6-846a225e714a",
  "has_cashback_rewards": false,
  "has_other_rewards": true,
  "has_travel_rewards": true,
  "has_zero_introductory_annual_fee": true,
  "has_zero_percent_introductory_rate": false,
  "has_zero_percent_introductory_rate_on_balance_transfer": true,
  "is_accepting_applicants": true,
  "is_active_credit_card_product": true,
  "is_small_business_card": true,
  "name": "Credit Card",
  "duration_of_introductory_rate_on_balance_transfer": 162,
  "duration_of_introductory_rate_on_purchases": 206,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

