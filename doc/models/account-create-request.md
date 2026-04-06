
# Account Create Request

*This model accepts additional fields of type array.*

## Structure

`AccountCreateRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `accountSubtype` | `?string` | Optional | The account's subtype, for example, `PLAN_401_K`, `MONEY_MARKET`, or `HOME_EQUITY`. Each subtype belongs to an account `type`. For a full list of account subtypes and types, see [Accounts](/api-reference/platform-api/reference/account-types). | getAccountSubtype(): ?string | setAccountSubtype(?string accountSubtype): void |
| `accountType` | [`?string(AccountType)`](../../doc/models/account-type.md) | Required | The type of account. Some account types may include subtypes. | getAccountType(): ?string | setAccountType(?string accountType): void |
| `apr` | `?float` | Optional | The annual percentage rate associated with the `account`. | getApr(): ?float | setApr(?float apr): void |
| `apy` | `?float` | Optional | The annual percentage yield associated with the `account`. | getApy(): ?float | setApy(?float apy): void |
| `availableBalance` | `?float` | Optional | The balance that is available for use in asset accounts like checking and savings.<br><br>`PENDING` transactions are typically (not always) taken into account with the available balance.<br><br>`available_balance` will usually be a positive value for all account types, determined in the same way as the balance field. | getAvailableBalance(): ?float | setAvailableBalance(?float availableBalance): void |
| `balance` | `?float` | Optional | The current balance of the account.<br><br>`PENDING` transactions are typically not taken into account with the current balance, but this may not always be the case.<br><br>The balance will usually be a positive value for all account types. Asset-type accounts (`CHECKING`, `SAVINGS`, `INVESTMENT`) may have a negative balance if they are in overdraft.<br><br>Debt-type accounts (`CREDIT_CARD`, `LOAN`, `LINE_OF_CREDIT`, `MORTGAGE`) may have a negative balance if they are overpaid. | getBalance(): ?float | setBalance(?float balance): void |
| `cashSurrenderValue` | `?float` | Optional | The sum of money paid to the policyholder or annuity holder in the event the policy is voluntarily terminated before it matures, or the insured event occurs. | getCashSurrenderValue(): ?float | setCashSurrenderValue(?float cashSurrenderValue): void |
| `creditLimit` | `?float` | Optional | The credit limit associated with the `account`. | getCreditLimit(): ?float | setCreditLimit(?float creditLimit): void |
| `currencyCode` | `?string` | Optional | The three-character ISO 4217 currency code, for example, `USD`. | getCurrencyCode(): ?string | setCurrencyCode(?string currencyCode): void |
| `deathBenefit` | `?int` | Optional | The amount paid to the beneficiary of the account upon death of the account owner. | getDeathBenefit(): ?int | setDeathBenefit(?int deathBenefit): void |
| `interestRate` | `?float` | Optional | The interest rate associated with the account. | getInterestRate(): ?float | setInterestRate(?float interestRate): void |
| `isBusiness` | `?bool` | Optional | Indicates whether the account is a business account. | getIsBusiness(): ?bool | setIsBusiness(?bool isBusiness): void |
| `isClosed` | `?bool` | Optional | Indicates whether an account has been closed. Closed accounts will no longer update balance or transaction information. | getIsClosed(): ?bool | setIsClosed(?bool isClosed): void |
| `isHidden` | `?bool` | Optional | Indicates whether the account is hidden. Hidden accounts can still have an active balance and receive transactions. Defaults to `false`. | getIsHidden(): ?bool | setIsHidden(?bool isHidden): void |
| `loanAmount` | `?float` | Optional | The amount of the loan associated with the `account`. | getLoanAmount(): ?float | setLoanAmount(?float loanAmount): void |
| `metadata` | `?string` | Optional | Additional information you can store about the `account`. | getMetadata(): ?string | setMetadata(?string metadata): void |
| `name` | `string` | Required | The human-readable name for the `account`. | getName(): string | setName(string name): void |
| `nickname` | `?string` | Optional | An alternate name for the `account`. | getNickname(): ?string | setNickname(?string nickname): void |
| `originalBalance` | `?float` | Optional | The original balance associated with the `account`. This will always be positive. | getOriginalBalance(): ?float | setOriginalBalance(?float originalBalance): void |
| `propertyType` | [`?string(PropertyType)`](../../doc/models/property-type.md) | Optional | Subtype if the account type is `PROPERTY`. This field should be ignored unless the type is set to `PROPERTY`. | getPropertyType(): ?string | setPropertyType(?string propertyType): void |
| `skipWebhook` | `?bool` | Optional | If set to `true`, prevents sending an account webhook for the update if that webhook type is enabled for you. | getSkipWebhook(): ?bool | setSkipWebhook(?bool skipWebhook): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "account_subtype": "CHECKING",
  "account_type": "CHECKING",
  "apr": 1.0,
  "apy": 2.35,
  "available_balance": 1000.0,
  "balance": 1000.0,
  "cash_surrender_value": 1000,
  "credit_limit": 100,
  "currency_code": "USD",
  "death_benefit": 1000,
  "interest_rate": 3.25,
  "is_business": false,
  "is_closed": false,
  "is_hidden": false,
  "loan_amount": 1000,
  "metadata": "some metadata",
  "name": "Test account 2",
  "nickname": "Swiss Account",
  "original_balance": 10,
  "property_type": "VEHICLE",
  "skip_webhook": true,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

