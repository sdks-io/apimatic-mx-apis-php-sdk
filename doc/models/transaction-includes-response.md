
# Transaction Includes Response

*This model accepts additional fields of type array.*

## Structure

`TransactionIncludesResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `accountGuid` | `?string` | Optional | The unique identifier for an account. Defined by MX. | getAccountGuid(): ?string | setAccountGuid(?string accountGuid): void |
| `accountId` | `?string` | Optional | The unique client-defined identifier for the account. | getAccountId(): ?string | setAccountId(?string accountId): void |
| `amount` | `?float` | Optional | The monetary amount of the `transaction`. | getAmount(): ?float | setAmount(?float amount): void |
| `category` | `?string` | Optional | The category of the `transaction`. | getCategory(): ?string | setCategory(?string category): void |
| `categoryGuid` | `?string` | Optional | The unique identifier for the category. Defined by MX. | getCategoryGuid(): ?string | setCategoryGuid(?string categoryGuid): void |
| `checkNumberString` | `?string` | Optional | The check number for the `transaction`. | getCheckNumberString(): ?string | setCheckNumberString(?string checkNumberString): void |
| `createdAt` | `?string` | Optional | The date and time the transaction was created, represented in ISO 8601 format with a timestamp. | getCreatedAt(): ?string | setCreatedAt(?string createdAt): void |
| `currencyCode` | `?string` | Optional | The three-character ISO 4217 currency code, for example, `USD`. | getCurrencyCode(): ?string | setCurrencyCode(?string currencyCode): void |
| `date` | `?string` | Optional | The date on which the transaction took place. This is the field used when searching for transactions by date and is generally the same as `transacted_at`, but uses `posted_at` as a fallback. | getDate(): ?string | setDate(?string date): void |
| `description` | `?string` | Optional | A human-readable description of the transaction. | getDescription(): ?string | setDescription(?string description): void |
| `extendedTransactionType` | `?string` | Optional | The transaction type assigned by the partner. | getExtendedTransactionType(): ?string | setExtendedTransactionType(?string extendedTransactionType): void |
| `guid` | `?string` | Optional | The unique identifier for the transaction. Defined by MX. | getGuid(): ?string | setGuid(?string guid): void |
| `id` | `?string` | Optional | The unique partner-defined identifier for the transaction. | getId(): ?string | setId(?string id): void |
| `isBillPay` | `?bool` | Optional | Indicates whether the transaction is a bill payment. | getIsBillPay(): ?bool | setIsBillPay(?bool isBillPay): void |
| `isDirectDeposit` | `?bool` | Optional | Indicates whether the transaction is a direct deposit. | getIsDirectDeposit(): ?bool | setIsDirectDeposit(?bool isDirectDeposit): void |
| `isExpense` | `?bool` | Optional | Indicates whether the transaction is an expense. | getIsExpense(): ?bool | setIsExpense(?bool isExpense): void |
| `isFee` | `?bool` | Optional | Indicates whether the transaction is a fee. | getIsFee(): ?bool | setIsFee(?bool isFee): void |
| `isIncome` | `?bool` | Optional | Indicates whether the transaction is income. | getIsIncome(): ?bool | setIsIncome(?bool isIncome): void |
| `isInternational` | `?bool` | Optional | Indicates whether the transaction is international. If the data provider determines it isn't international then it will be `false`. It will be `null` if the data provider does not have this information. | getIsInternational(): ?bool | setIsInternational(?bool isInternational): void |
| `isManual` | `?bool` | Optional | Indicates whether the transaction was manually created or belongs to a manual account. | getIsManual(): ?bool | setIsManual(?bool isManual): void |
| `isOverdraftFee` | `?bool` | Optional | Indicates whether the transaction is an overdraft fee. | getIsOverdraftFee(): ?bool | setIsOverdraftFee(?bool isOverdraftFee): void |
| `isPayrollAdvance` | `?bool` | Optional | Indicates whether the transaction is a payroll advance. | getIsPayrollAdvance(): ?bool | setIsPayrollAdvance(?bool isPayrollAdvance): void |
| `isRecurring` | `?bool` | Optional | Deprecated. If required, reach out to MX to discuss an alternative. | getIsRecurring(): ?bool | setIsRecurring(?bool isRecurring): void |
| `isSubscription` | `?bool` | Optional | Indicates whether the transaction is a subscription payment. | getIsSubscription(): ?bool | setIsSubscription(?bool isSubscription): void |
| `latitude` | `?float` | Optional | The latitude of the location where the transaction occurred. The number is a signed decimal (for example, Rio de Janeiro's latitude is -22.9027800 and Tokyo's latitude is 35.689488). | getLatitude(): ?float | setLatitude(?float latitude): void |
| `localizedDescription` | `?string` | Optional | A human-readable description of the transaction, provided in a local language. | getLocalizedDescription(): ?string | setLocalizedDescription(?string localizedDescription): void |
| `localizedMemo` | `?string` | Optional | Additional descriptive information about the transaction, provided in a local language. | getLocalizedMemo(): ?string | setLocalizedMemo(?string localizedMemo): void |
| `longitude` | `?float` | Optional | The longitude of the location where the transaction occurred. The number is a signed decimal (for example, Rio de Janeiro's longitude is -43.2075000 and Tokyo's longitude is 139.691706). | getLongitude(): ?float | setLongitude(?float longitude): void |
| `memberGuid` | `?string` | Optional | The unique identifier for the member. Defined by MX. | getMemberGuid(): ?string | setMemberGuid(?string memberGuid): void |
| `memberIsManagedByUser` | `?bool` | Optional | This indicates whether the member is managed by the user or the MX partner. Members created with the managed member feature will have this field set to `false`. | getMemberIsManagedByUser(): ?bool | setMemberIsManagedByUser(?bool memberIsManagedByUser): void |
| `memo` | `?string` | Optional | Additional information about the transaction. | getMemo(): ?string | setMemo(?string memo): void |
| `merchantCategoryCode` | `?int` | Optional | The ISO 18245 category code for the transaction. | getMerchantCategoryCode(): ?int | setMerchantCategoryCode(?int merchantCategoryCode): void |
| `merchantGuid` | `?string` | Optional | The unique identifier for the merchant. Defined by MX. | getMerchantGuid(): ?string | setMerchantGuid(?string merchantGuid): void |
| `merchantLocationGuid` | `?string` | Optional | The unique identifier for the merchant location. Defined by MX. | getMerchantLocationGuid(): ?string | setMerchantLocationGuid(?string merchantLocationGuid): void |
| `metadata` | `?string` | Optional | Additional information you stored about the `transaction`. | getMetadata(): ?string | setMetadata(?string metadata): void |
| `originalDescription` | `?string` | Optional | The original description of the transaction as provided by our data feed. | getOriginalDescription(): ?string | setOriginalDescription(?string originalDescription): void |
| `postedAt` | `?string` | Optional | The date and time the transaction was posted to the account. | getPostedAt(): ?string | setPostedAt(?string postedAt): void |
| `status` | [`?string(Status)`](../../doc/models/status.md) | Optional | The status of the transaction. Can be either `POSTED` or `PENDING`. | getStatus(): ?string | setStatus(?string status): void |
| `topLevelCategory` | `?string` | Optional | The parent category assigned to this transaction's category. | getTopLevelCategory(): ?string | setTopLevelCategory(?string topLevelCategory): void |
| `transactedAt` | `?string` | Optional | The date and time the transaction took place. | getTransactedAt(): ?string | setTransactedAt(?string transactedAt): void |
| `type` | [`?string(Type)`](../../doc/models/type.md) | Optional | The type of transaction. Can be either `CREDIT` or `DEBIT`. | getType(): ?string | setType(?string type): void |
| `updatedAt` | `?string` | Optional | The date and time the resource was last updated in ISO 8601 format with a timestamp.<br><br>For categories, this field will always be `null` when `is_default` is `true`. | getUpdatedAt(): ?string | setUpdatedAt(?string updatedAt): void |
| `userGuid` | `?string` | Optional | The unique identifier for the user. Defined by MX. | getUserGuid(): ?string | setUserGuid(?string userGuid): void |
| `userId` | `?string` | Optional | The unique partner-defined identifier for the user. | getUserId(): ?string | setUserId(?string userId): void |
| `classification` | [`?Classification`](../../doc/models/classification.md) | Optional | - | getClassification(): ?Classification | setClassification(?Classification classification): void |
| `geolocation` | [`?Geolocation`](../../doc/models/geolocation.md) | Optional | - | getGeolocation(): ?Geolocation | setGeolocation(?Geolocation geolocation): void |
| `merchant` | [`?Merchant`](../../doc/models/merchant.md) | Optional | - | getMerchant(): ?Merchant | setMerchant(?Merchant merchant): void |
| `repeatingTransaction` | [`?RepeatingTransaction`](../../doc/models/repeating-transaction.md) | Optional | - | getRepeatingTransaction(): ?RepeatingTransaction | setRepeatingTransaction(?RepeatingTransaction repeatingTransaction): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "account_guid": "ACT-06d7f44b-caae-0f6e-1384-01f52e75dcb1",
  "account_id": "account123",
  "amount": 61.11,
  "category": "Paycheck",
  "category_guid": "CAT-b6d61a19-30a7-e852-2703-bdfb4072289e",
  "created_at": "02/13/2025 18:08:00",
  "currency_code": "USD",
  "date": "2024-12-20",
  "description": "MX Technologies Payroll",
  "guid": "TRN-429ad9fe-a1d2-4559-8590-885b2603f0e1",
  "id": "1734681600000-178fa8095c154a55b9172f977b4c5f9a-0",
  "is_bill_pay": false,
  "is_direct_deposit": false,
  "is_expense": false,
  "is_fee": false,
  "is_income": true,
  "is_international": false,
  "is_manual": false,
  "is_overdraft_fee": false,
  "is_payroll_advance": false,
  "is_subscription": false,
  "localized_description": "This is a localized_description",
  "localized_memo": "This is a localized_memo",
  "member_guid": "MBR-7c6f361b-e582-15b6-60c0-358f12466b4b",
  "member_is_managed_by_user": true,
  "memo": "Transactions",
  "merchant_guid": "MCH-8cc3b01a-1c52-47d4-970d-30f8ee5566f1",
  "metadata": "some metadata",
  "original_description": "MX TECHNOLOGIES PAYMENT",
  "posted_at": "12/20/2024 12:00:00",
  "status": "POSTED",
  "top_level_category": "Income",
  "transacted_at": "12/20/2024 12:00:00",
  "type": "CREDIT",
  "updated_at": "02/13/2025 18:09:00",
  "user_guid": "USR-fa7537f3-48aa-a683-a02a-b18940482f54",
  "user_id": "u-1234",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

