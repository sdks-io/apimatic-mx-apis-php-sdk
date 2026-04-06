
# Account Update Request

*This model accepts additional fields of type array.*

## Structure

`AccountUpdateRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `accountSubtype` | `?string` | Optional | Can only be updated for manual accounts. | getAccountSubtype(): ?string | setAccountSubtype(?string accountSubtype): void |
| `accountType` | [`?string(AccountType)`](../../doc/models/account-type.md) | Optional | The type of account. Some account types may include subtypes. | getAccountType(): ?string | setAccountType(?string accountType): void |
| `apr` | `?float` | Optional | Can only be updated for manual accounts. The annual percentage rate associated with the `account`. | getApr(): ?float | setApr(?float apr): void |
| `apy` | `?float` | Optional | Can only be updated for manual accounts. The annual percentage yield associated with the `account`. | getApy(): ?float | setApy(?float apy): void |
| `availableBalance` | `?float` | Optional | Can only be updated for manual accounts.<br><br>The balance that is available for use in asset accounts like checking and savings. | getAvailableBalance(): ?float | setAvailableBalance(?float availableBalance): void |
| `balance` | `?float` | Optional | Can only be updated for manual accounts. The current balance of the account. | getBalance(): ?float | setBalance(?float balance): void |
| `cashSurrenderValue` | `?float` | Optional | Can only be updated for manual accounts. The sum of money paid to the policyholder or annuity holder in the event the policy is voluntarily terminated before it matures, or the insured event occurs. | getCashSurrenderValue(): ?float | setCashSurrenderValue(?float cashSurrenderValue): void |
| `creditLimit` | `?float` | Optional | Can only be updated for manual accounts. The credit limit associated with the `account`. | getCreditLimit(): ?float | setCreditLimit(?float creditLimit): void |
| `currencyCode` | `?string` | Optional | Can only be updated for manual accounts. The three-character ISO 4217 currency code, for example, `USD`. | getCurrencyCode(): ?string | setCurrencyCode(?string currencyCode): void |
| `deathBenefit` | `?int` | Optional | Can only be updated for manual accounts. The amount paid to the beneficiary of the account upon death of the account owner. | getDeathBenefit(): ?int | setDeathBenefit(?int deathBenefit): void |
| `interestRate` | `?float` | Optional | Can only be updated for manual accounts. | getInterestRate(): ?float | setInterestRate(?float interestRate): void |
| `isBusiness` | `?bool` | Optional | Can be updated for manual accounts and aggregated accounts. | getIsBusiness(): ?bool | setIsBusiness(?bool isBusiness): void |
| `isClosed` | `?bool` | Optional | Can only be updated for manual accounts. | getIsClosed(): ?bool | setIsClosed(?bool isClosed): void |
| `isHidden` | `?bool` | Optional | Can be updated for manual accounts and aggregated accounts. | getIsHidden(): ?bool | setIsHidden(?bool isHidden): void |
| `loanAmount` | `?float` | Optional | Can only be updated for manual accounts. | getLoanAmount(): ?float | setLoanAmount(?float loanAmount): void |
| `metadata` | `?string` | Optional | Can only be updated for manual accounts. | getMetadata(): ?string | setMetadata(?string metadata): void |
| `name` | `?string` | Optional | Can only be updated for manual accounts. | getName(): ?string | setName(?string name): void |
| `nickname` | `?string` | Optional | Can only be updated for manual accounts. | getNickname(): ?string | setNickname(?string nickname): void |
| `originalBalance` | `?float` | Optional | Can only be updated for manual accounts. | getOriginalBalance(): ?float | setOriginalBalance(?float originalBalance): void |
| `propertyType` | `?string` | Optional | Can only be updated for manual accounts. | getPropertyType(): ?string | setPropertyType(?string propertyType): void |
| `skipWebhook` | `?bool` | Optional | If set to `true`, prevents sending an account webhook for the update if that webhook type is enabled for you. | getSkipWebhook(): ?bool | setSkipWebhook(?bool skipWebhook): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "account_subtype": "PERSONAL",
  "account_type": "CHECKING",
  "apr": 5.25,
  "apy": 2.35,
  "available_balance": 1000.0,
  "balance": 1000,
  "cash_surrender_value": 1000,
  "credit_limit": 5000,
  "currency_code": "USD",
  "death_benefit": 1000,
  "interest_rate": 1,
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

