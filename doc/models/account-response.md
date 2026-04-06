
# Account Response

*This model accepts additional fields of type array.*

## Structure

`AccountResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `accountNumber` | `?string` | Optional | The account number associated with the account. This will typically be a masked or partial account number. | getAccountNumber(): ?string | setAccountNumber(?string accountNumber): void |
| `accountOwnership` | [`?string(AccountOwnership)`](../../doc/models/account-ownership.md) | Optional | The type of ownership associated with the account. `NULL` is returned if not received in the data feed. | getAccountOwnership(): ?string | setAccountOwnership(?string accountOwnership): void |
| `annuityPolicyToDate` | `?string` | Optional | The date until which the policy is in effect. | getAnnuityPolicyToDate(): ?string | setAnnuityPolicyToDate(?string annuityPolicyToDate): void |
| `annuityProvider` | `?string` | Optional | The provider of the insurance policy. | getAnnuityProvider(): ?string | setAnnuityProvider(?string annuityProvider): void |
| `annuityTermYear` | `?int` | Optional | The effective duration of an insurance policy (one year, five years, etc.). | getAnnuityTermYear(): ?int | setAnnuityTermYear(?int annuityTermYear): void |
| `apr` | `?float` | Optional | The annual percentage rate associated with the `account`. | getApr(): ?float | setApr(?float apr): void |
| `apy` | `?float` | Optional | The annual percentage yield associated with the `account`. | getApy(): ?float | setApy(?float apy): void |
| `availableBalance` | `?float` | Optional | The balance that is available for use in asset accounts like checking and savings.<br><br>`PENDING` transactions are typically (not always) taken into account with the available balance.<br><br>`available_balance` will usually be a positive value for all account types, determined in the same way as the balance field. | getAvailableBalance(): ?float | setAvailableBalance(?float availableBalance): void |
| `availableCredit` | `?float` | Optional | The amount of credit available for use in liability accounts like credit cards and lines of credit.<br><br>`PENDING` transactions are typically (not always) taken into account with available credit.<br><br>`available_credit` will usually be a positive value for all account types, determined in the same way as the `balance` field. | getAvailableCredit(): ?float | setAvailableCredit(?float availableCredit): void |
| `balance` | `?float` | Optional | The current balance of the account.<br><br>`PENDING` transactions are typically not taken into account with the current balance, but this may not always be the case.<br><br>The balance will usually be a positive value for all account types. Asset-type accounts (`CHECKING`, `SAVINGS`, `INVESTMENT`) may have a negative balance if they are in overdraft.<br><br>Debt-type accounts (`CREDIT_CARD`, `LOAN`, `LINE_OF_CREDIT`, `MORTGAGE`) may have a negative balance if they are overpaid. | getBalance(): ?float | setBalance(?float balance): void |
| `cashBalance` | `?float` | Optional | The cash balance of the `account`. | getCashBalance(): ?float | setCashBalance(?float cashBalance): void |
| `cashSurrenderValue` | `?float` | Optional | The sum of money paid to the policyholder or annuity holder in the event the policy is voluntarily terminated before it matures, or the insured event occurs. | getCashSurrenderValue(): ?float | setCashSurrenderValue(?float cashSurrenderValue): void |
| `createdAt` | `?string` | Optional | The date and time the account was created, represented in ISO 8601 format with a timestamp. | getCreatedAt(): ?string | setCreatedAt(?string createdAt): void |
| `creditLimit` | `?float` | Optional | The credit limit associated with the `account`. | getCreditLimit(): ?float | setCreditLimit(?float creditLimit): void |
| `currencyCode` | `?string` | Optional | The three-character ISO 4217 currency code, for example, `USD`. | getCurrencyCode(): ?string | setCurrencyCode(?string currencyCode): void |
| `dayPaymentIsDue` | `?int` | Optional | The day of the month the payment is due. For example, the 14th is passed as `14`. | getDayPaymentIsDue(): ?int | setDayPaymentIsDue(?int dayPaymentIsDue): void |
| `deathBenefit` | `?int` | Optional | The amount paid to the beneficiary of the account upon death of the account owner. | getDeathBenefit(): ?int | setDeathBenefit(?int deathBenefit): void |
| `federalInsuranceStatus` | [`?string(FederalInsuranceStatus)`](../../doc/models/federal-insurance-status.md) | Optional | The federal insurance status of the account. Indicates whether the account is insured by the FDIC (banks) or NCUA (credit unions).<br><br>Returns an integer (`UNKNOWN_INSURED` = 0, `INSURED` = 1, `NOT_INSURED` = 2). | getFederalInsuranceStatus(): ?string | setFederalInsuranceStatus(?string federalInsuranceStatus): void |
| `guid` | `?string` | Optional | Unique identifier for the account. Defined by MX. | getGuid(): ?string | setGuid(?string guid): void |
| `id` | `?string` | Optional | The unique partner-defined identifier for the account. | getId(): ?string | setId(?string id): void |
| `importedAt` | `?string` | Optional | The date and time at which the `account` was last successfully aggregated and received data. | getImportedAt(): ?string | setImportedAt(?string importedAt): void |
| `interestRate` | `?float` | Optional | The interest rate associated with the account. | getInterestRate(): ?float | setInterestRate(?float interestRate): void |
| `institutionCode` | `?string` | Optional | The code identifying a financial institution. | getInstitutionCode(): ?string | setInstitutionCode(?string institutionCode): void |
| `insuredName` | `?string` | Optional | The name of the insured person. | getInsuredName(): ?string | setInsuredName(?string insuredName): void |
| `isClosed` | `?bool` | Optional | Indicates whether an account has been closed. Closed accounts will no longer update balance or transaction information. | getIsClosed(): ?bool | setIsClosed(?bool isClosed): void |
| `isHidden` | `?bool` | Optional | Indicates whether the account is hidden. Hidden accounts can still have an active balance and receive transactions. Defaults to `false`. | getIsHidden(): ?bool | setIsHidden(?bool isHidden): void |
| `isManual` | `?bool` | Optional | Indicates whether the transaction was manually created or belongs to a manual account. | getIsManual(): ?bool | setIsManual(?bool isManual): void |
| `lastPayment` | `?float` | Optional | The amount of the most recent payment on the `account`. | getLastPayment(): ?float | setLastPayment(?float lastPayment): void |
| `lastPaymentAt` | `?string` | Optional | The date and time when the last payment was made, represented in ISO 8601 format with a timestamp. | getLastPaymentAt(): ?string | setLastPaymentAt(?string lastPaymentAt): void |
| `loanAmount` | `?float` | Optional | The amount of the loan associated with the `account`. | getLoanAmount(): ?float | setLoanAmount(?float loanAmount): void |
| `marginBalance` | `?float` | Optional | Represents the amount of debt the investor owes to the broker for the use of margin. It can be positive or negative, depending on the performance of the investments made with the borrowed funds. A positive margin balance indicates that the securities purchased on margin have increased in value, whereas a negative margin balance signifies that the securities have decreased in value. | getMarginBalance(): ?float | setMarginBalance(?float marginBalance): void |
| `maturesOn` | `?string` | Optional | The date on which the `account` matures. | getMaturesOn(): ?string | setMaturesOn(?string maturesOn): void |
| `memberGuid` | `?string` | Optional | The unique identifier for the member. Defined by MX. | getMemberGuid(): ?string | setMemberGuid(?string memberGuid): void |
| `memberId` | `?string` | Optional | The unique, partner-defined, identifier for the member associated with this `account`. | getMemberId(): ?string | setMemberId(?string memberId): void |
| `memberIsManagedByUser` | `?bool` | Optional | This indicates whether the member is managed by the user or the MX partner. Members created with the managed member feature will have this field set to `false`. | getMemberIsManagedByUser(): ?bool | setMemberIsManagedByUser(?bool memberIsManagedByUser): void |
| `metadata` | `?string` | Optional | Additional information you stored about the `account`. | getMetadata(): ?string | setMetadata(?string metadata): void |
| `minimumBalance` | `?float` | Optional | The minimum balance associated with the `account`. | getMinimumBalance(): ?float | setMinimumBalance(?float minimumBalance): void |
| `minimumPayment` | `?float` | Optional | The minimum payment required for an account. This can apply to any debt account. | getMinimumPayment(): ?float | setMinimumPayment(?float minimumPayment): void |
| `name` | `?string` | Optional | The human-readable name for the resource. | getName(): ?string | setName(?string name): void |
| `nickname` | `?string` | Optional | An alternate name for the `account`. | getNickname(): ?string | setNickname(?string nickname): void |
| `originalBalance` | `?float` | Optional | The original balance associated with the `account`. This will always be positive. | getOriginalBalance(): ?float | setOriginalBalance(?float originalBalance): void |
| `payOutAmount` | `?float` | Optional | The amount paid out to the insured individual or beneficiary under the conditions of the insurance policy. | getPayOutAmount(): ?float | setPayOutAmount(?float payOutAmount): void |
| `paymentDueAt` | `?string` | Optional | The date and time at which the next payment is due on the `account`. | getPaymentDueAt(): ?string | setPaymentDueAt(?string paymentDueAt): void |
| `payoffBalance` | `?float` | Optional | The payoff balance for a debt `account`. This will normally be a positive number. | getPayoffBalance(): ?float | setPayoffBalance(?float payoffBalance): void |
| `premiumAmount` | `?float` | Optional | The insurance policy's premium amount. | getPremiumAmount(): ?float | setPremiumAmount(?float premiumAmount): void |
| `propertyType` | [`?string(PropertyType)`](../../doc/models/property-type.md) | Optional | Subtype if the account type is `PROPERTY`. This field should be ignored unless the type is set to `PROPERTY`. | getPropertyType(): ?string | setPropertyType(?string propertyType): void |
| `routingNumber` | `?string` | Optional | The routing number for the `account`. | getRoutingNumber(): ?string | setRoutingNumber(?string routingNumber): void |
| `startedOn` | `?string` | Optional | The date on which the loan from a debt account started. | getStartedOn(): ?string | setStartedOn(?string startedOn): void |
| `statementBalance` | `?float` | Optional | The balance at the end of the account's last statement period. | getStatementBalance(): ?float | setStatementBalance(?float statementBalance): void |
| `subtype` | `?string` | Optional | The account's subtype, for example, `PLAN_401_K`, `MONEY_MARKET`, or `HOME_EQUITY`. Each subtype belongs to an account `type`. For a full list of account subtypes and types, see [Accounts](/api-reference/platform-api/reference/accounts). | getSubtype(): ?string | setSubtype(?string subtype): void |
| `todayUglAmount` | `?float` | Optional | The unrealized gain/loss amount for the day for the account. | getTodayUglAmount(): ?float | setTodayUglAmount(?float todayUglAmount): void |
| `todayUglPercentage` | `?float` | Optional | The unrealized gain/loss percentage for the date for the account. | getTodayUglPercentage(): ?float | setTodayUglPercentage(?float todayUglPercentage): void |
| `totalAccountValue` | `?float` | Optional | The sum of the long and short positions, the sweep account and/or cash balance, and any margin debt associated with a particular account. This amount includes the market value of all positions held in the account and is reduced by any debit balance and the amount of short options positions that are "in the money". This may sum to a negative value, and it does not represent an account balance. | getTotalAccountValue(): ?float | setTotalAccountValue(?float totalAccountValue): void |
| `totalAccountValueUgl` | `?float` | Optional | The unrealized gains and losses represent the amount the account has gained or lost based on the purchase price. This is calculated by subtracting the purchase price from the current market value. It does not affect the account until the positions are sold and "realized". This may sum to a negative value, and it does not represent an account balance. | getTotalAccountValueUgl(): ?float | setTotalAccountValueUgl(?float totalAccountValueUgl): void |
| `type` | [`?string(AccountType1)`](../../doc/models/account-type-1.md) | Optional | The type of account. Some account types may include subtypes. | getType(): ?string | setType(?string type): void |
| `updatedAt` | `?string` | Optional | The date and time the resource was last updated in ISO 8601 format with a timestamp.<br><br>For categories, this field will always be `null` when `is_default` is `true`. | getUpdatedAt(): ?string | setUpdatedAt(?string updatedAt): void |
| `userGuid` | `?string` | Optional | The unique identifier for the user. Defined by MX. | getUserGuid(): ?string | setUserGuid(?string userGuid): void |
| `userId` | `?string` | Optional | The unique partner-defined identifier for the user. | getUserId(): ?string | setUserId(?string userId): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "account_number": "3331261",
  "account_ownership": "INDIVIDUAL",
  "annuity_policy_to_date": "2025-12-31",
  "annuity_provider": "Metlife",
  "annuity_term_year": 30,
  "apr": 1,
  "apy": 2.35,
  "available_balance": 1000,
  "available_credit": 4000,
  "balance": 1000,
  "cash_balance": 2500,
  "cash_surrender_value": 1000,
  "created_at": "02/13/2025 18:08:00",
  "credit_limit": 5000,
  "currency_code": "USD",
  "day_payment_is_due": 14,
  "death_benefit": 1000,
  "federal_insurance_status": "INSURED",
  "guid": "ACT-06d7f44b-caae-0f6e-1384-01f52e75dcb1",
  "id": "1040434698",
  "imported_at": "10/13/2015 17:57:37",
  "interest_rate": 3.25,
  "institution_code": "3af3685e-05d9-7060-359f-008d0755e993",
  "insured_name": "Tommy Shelby",
  "is_closed": false,
  "is_hidden": false,
  "is_manual": false,
  "last_payment": 100,
  "last_payment_at": "07/25/2023 17:14:46",
  "loan_amount": 1000,
  "margin_balance": 1000,
  "matures_on": "10/13/2015 17:57:37",
  "member_guid": "MBR-7c6f361b-e582-15b6-60c0-358f12466b4b",
  "member_id": "member123",
  "member_is_managed_by_user": false,
  "metadata": "some metadata",
  "minimum_balance": 100,
  "minimum_payment": 10,
  "name": "Test account 2",
  "nickname": "My Checking",
  "original_balance": 10,
  "pay_out_amount": 10,
  "payment_due_at": "10/13/2015 17:57:37",
  "payoff_balance": 10,
  "premium_amount": 1,
  "property_type": "VEHICLE",
  "routing_number": "68899990000000",
  "started_on": "10/13/2025 17:57:37",
  "statement_balance": 1000.5,
  "subtype": "MONEY_MARKET",
  "today_ugl_amount": 1000.5,
  "today_ugl_percentage": 6.9,
  "total_account_value": 1,
  "total_account_value_ugl": 1,
  "type": "CHECKING",
  "updated_at": "02/13/2025 18:09:00",
  "user_guid": "USR-fa7537f3-48aa-a683-a02a-b18940482f54",
  "user_id": "u-1234",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

