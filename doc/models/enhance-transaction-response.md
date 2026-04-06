
# Enhance Transaction Response

*This model accepts additional fields of type array.*

## Structure

`EnhanceTransactionResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `amount` | `?float` | Optional | The monetary amount of the `transaction`. | getAmount(): ?float | setAmount(?float amount): void |
| `categorizedBy` | `?int` | Optional | The method used to determine the category assigned to the transaction. | getCategorizedBy(): ?int | setCategorizedBy(?int categorizedBy): void |
| `category` | `?string` | Optional | The category of the `transaction`. | getCategory(): ?string | setCategory(?string category): void |
| `categoryGuid` | `?string` | Optional | The unique identifier for the category. Defined by MX. | getCategoryGuid(): ?string | setCategoryGuid(?string categoryGuid): void |
| `describedBy` | `?int` | Optional | The method used to describe the `transaction`. | getDescribedBy(): ?int | setDescribedBy(?int describedBy): void |
| `description` | `?string` | Optional | A human-readable version of the `original_description` field. This is provided by the MX Platform. | getDescription(): ?string | setDescription(?string description): void |
| `extendedTransactionType` | `?string` | Optional | The transaction type assigned by the partner. | getExtendedTransactionType(): ?string | setExtendedTransactionType(?string extendedTransactionType): void |
| `id` | `?string` | Optional | The unique partner-defined identifier for the transaction. | getId(): ?string | setId(?string id): void |
| `isBillPay` | `?bool` | Optional | Indicates whether the transaction is a bill payment. | getIsBillPay(): ?bool | setIsBillPay(?bool isBillPay): void |
| `isDirectDeposit` | `?bool` | Optional | Indicates whether the transaction is a direct deposit. | getIsDirectDeposit(): ?bool | setIsDirectDeposit(?bool isDirectDeposit): void |
| `isExpense` | `?bool` | Optional | Indicates whether the transaction is an expense. | getIsExpense(): ?bool | setIsExpense(?bool isExpense): void |
| `isFee` | `?bool` | Optional | Indicates whether the transaction is a fee. | getIsFee(): ?bool | setIsFee(?bool isFee): void |
| `isIncome` | `?bool` | Optional | Indicates whether the transaction is income. | getIsIncome(): ?bool | setIsIncome(?bool isIncome): void |
| `isInternational` | `?bool` | Optional | Indicates whether the transaction is international. If the data provider determines it isn't international then it will be `false`. It will be `null` if the data provider does not have this information. | getIsInternational(): ?bool | setIsInternational(?bool isInternational): void |
| `isOverdraftFee` | `?bool` | Optional | Indicates whether the transaction is an overdraft fee. | getIsOverdraftFee(): ?bool | setIsOverdraftFee(?bool isOverdraftFee): void |
| `isPayrollAdvance` | `?bool` | Optional | Indicates whether the transaction is a payroll advance. | getIsPayrollAdvance(): ?bool | setIsPayrollAdvance(?bool isPayrollAdvance): void |
| `isSubscription` | `?bool` | Optional | Indicates whether the transaction is a subscription payment. | getIsSubscription(): ?bool | setIsSubscription(?bool isSubscription): void |
| `memo` | `?string` | Optional | This field contains additional descriptive information about the `transaction`. | getMemo(): ?string | setMemo(?string memo): void |
| `merchantCategoryCode` | `?int` | Optional | The ISO 18245 category code for the `transaction`. | getMerchantCategoryCode(): ?int | setMerchantCategoryCode(?int merchantCategoryCode): void |
| `merchantGuid` | `?string` | Optional | The unique identifier for the merchant associated with this `transaction`. Defined by MX. | getMerchantGuid(): ?string | setMerchantGuid(?string merchantGuid): void |
| `merchantLocationGuid` | `?string` | Optional | The unique identifier for the `merchant_location` associated with this `transaction`. Defined by MX. | getMerchantLocationGuid(): ?string | setMerchantLocationGuid(?string merchantLocationGuid): void |
| `originalDescription` | `?string` | Optional | The original description of the `transaction` as provided by our data feed. | getOriginalDescription(): ?string | setOriginalDescription(?string originalDescription): void |
| `topLevelCategoryGuid` | `?string` | Optional | The unique identifier for the `top_level_category` associated with this `transaction`. Defined by MX. | getTopLevelCategoryGuid(): ?string | setTopLevelCategoryGuid(?string topLevelCategoryGuid): void |
| `type` | [`?string(Type)`](../../doc/models/type.md) | Optional | The type of transaction. Can be either `CREDIT` or `DEBIT`. | getType(): ?string | setType(?string type): void |
| `userGuid` | `?string` | Optional | The unique identifier for the user. Defined by MX. | getUserGuid(): ?string | setUserGuid(?string userGuid): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "amount": 61.11,
  "categorized_by": 13,
  "category": "Paycheck",
  "category_guid": "CAT-b6d61a19-30a7-e852-2703-bdfb4072289e",
  "described_by": 6,
  "description": "Uber",
  "extended_transaction_type": "partner_transaction_type",
  "id": "ID-123",
  "is_bill_pay": false,
  "is_direct_deposit": false,
  "is_expense": false,
  "is_fee": false,
  "is_income": false,
  "is_international": false,
  "is_overdraft_fee": false,
  "is_payroll_advance": false,
  "is_subscription": false,
  "memo": "Additional-information*on_transaction",
  "merchant_category_code": 4121,
  "merchant_guid": "MCH-14f25b63-ef47-a38e-b2b6-d02b280b6e4e",
  "merchant_location_guid": "MCL-00024e59-18b5-4d79-b879-2a7896726fea",
  "original_description": "ubr* pending.uber.com",
  "top_level_category_guid": "CAT-9588eaad-90a4-bb5c-66c8-1812503d0db8",
  "type": "DEBIT",
  "user_guid": "USR-fa7537f3-48aa-a683-a02a-b18940482f54",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

