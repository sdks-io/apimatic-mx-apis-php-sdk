
# Managed Account Update Request

*This model accepts additional fields of type array.*

## Structure

`ManagedAccountUpdateRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `accountNumber` | `?string` | Optional | The account number associated with the account. This will typically be a masked or partial account number. | getAccountNumber(): ?string | setAccountNumber(?string accountNumber): void |
| `apr` | `?float` | Optional | The annual percentage rate associated with the `account`. | getApr(): ?float | setApr(?float apr): void |
| `apy` | `?float` | Optional | The annual percentage yield associated with the `account`. | getApy(): ?float | setApy(?float apy): void |
| `availableBalance` | `?float` | Optional | The balance that is available for use in asset accounts like checking and savings.<br><br>`PENDING` transactions are typically (not always) taken into account with the available balance.<br><br>`available_balance` will usually be a positive value for all account types, determined in the same way as the balance field. | getAvailableBalance(): ?float | setAvailableBalance(?float availableBalance): void |
| `availableCredit` | `?float` | Optional | The amount of credit available for use in liability accounts like credit cards and lines of credit.<br><br>`PENDING` transactions are typically (not always) taken into account with available credit.<br><br>`available_credit` will usually be a positive value for all account types, determined in the same way as the `balance` field. | getAvailableCredit(): ?float | setAvailableCredit(?float availableCredit): void |
| `balance` | `?float` | Optional | The current balance of the account.<br><br>`PENDING` transactions are typically not taken into account with the current balance, but this may not always be the case.<br><br>The balance will usually be a positive value for all account types. Asset-type accounts (`CHECKING`, `SAVINGS`, `INVESTMENT`) may have a negative balance if they are in overdraft.<br><br>Debt-type accounts (`CREDIT_CARD`, `LOAN`, `LINE_OF_CREDIT`, `MORTGAGE`) may have a negative balance if they are overpaid. | getBalance(): ?float | setBalance(?float balance): void |
| `cashSurrenderValue` | `?float` | Optional | Can only be updated for manual accounts. The sum of money paid to the policyholder or annuity holder in the event the policy is voluntarily terminated before it matures, or the insured event occurs. | getCashSurrenderValue(): ?float | setCashSurrenderValue(?float cashSurrenderValue): void |
| `creditLimit` | `?float` | Optional | The credit limit associated with the `account`. | getCreditLimit(): ?float | setCreditLimit(?float creditLimit): void |
| `currencyCode` | `?string` | Optional | The three-character ISO 4217 currency code, for example, `USD`. | getCurrencyCode(): ?string | setCurrencyCode(?string currencyCode): void |
| `dayPaymentIsDue` | `?int` | Optional | The day of the month the payment is due. For example, the 14th is passed as `14`. | getDayPaymentIsDue(): ?int | setDayPaymentIsDue(?int dayPaymentIsDue): void |
| `deathBenefit` | `?int` | Optional | The amount paid to the beneficiary of the account upon death of the account owner. | getDeathBenefit(): ?int | setDeathBenefit(?int deathBenefit): void |
| `id` | `?string` | Optional | The unique partner-defined identifier for the `account`. | getId(): ?string | setId(?string id): void |
| `interestRate` | `?float` | Optional | The interest rate associated with the `account`. | getInterestRate(): ?float | setInterestRate(?float interestRate): void |
| `isClosed` | `?bool` | Optional | Indicates whether an account has been closed. Closed accounts will no longer update balance or transaction information. | getIsClosed(): ?bool | setIsClosed(?bool isClosed): void |
| `isHidden` | `?bool` | Optional | Indicates whether the account is hidden. Hidden accounts can still have an active balance and receive transactions. Defaults to `false`. | getIsHidden(): ?bool | setIsHidden(?bool isHidden): void |
| `lastPayment` | `?float` | Optional | The amount of the most recent payment on the `account`. | getLastPayment(): ?float | setLastPayment(?float lastPayment): void |
| `lastPaymentAt` | `?string` | Optional | The date and time when the last payment was made, represented in ISO 8601 format with a timestamp. | getLastPaymentAt(): ?string | setLastPaymentAt(?string lastPaymentAt): void |
| `loanAmount` | `?float` | Optional | The amount of the loan associated with the `account`. | getLoanAmount(): ?float | setLoanAmount(?float loanAmount): void |
| `maturesOn` | `?string` | Optional | The date on which the `account` matures. | getMaturesOn(): ?string | setMaturesOn(?string maturesOn): void |
| `metadata` | `?string` | Optional | Additional information you can store about the `account`. | getMetadata(): ?string | setMetadata(?string metadata): void |
| `minimumBalance` | `?float` | Optional | The minimum balance associated with the `account`. | getMinimumBalance(): ?float | setMinimumBalance(?float minimumBalance): void |
| `minimumPayment` | `?float` | Optional | The minimum payment required for an `account`. This can apply to any debt `account`. | getMinimumPayment(): ?float | setMinimumPayment(?float minimumPayment): void |
| `name` | `?string` | Optional | The name of the `account`. | getName(): ?string | setName(?string name): void |
| `nickname` | `?string` | Optional | A short, informal name for the `account`. | getNickname(): ?string | setNickname(?string nickname): void |
| `originalBalance` | `?float` | Optional | The original balance associated with the `account`. | getOriginalBalance(): ?float | setOriginalBalance(?float originalBalance): void |
| `paymentDueAt` | `?string` | Optional | The date and time at which the next payment is due on the `account`. | getPaymentDueAt(): ?string | setPaymentDueAt(?string paymentDueAt): void |
| `payoffBalance` | `?float` | Optional | The payoff balance for a debt account. This will normally be a positive number. | getPayoffBalance(): ?float | setPayoffBalance(?float payoffBalance): void |
| `routingNumber` | `?string` | Optional | The routing number for the `account`. | getRoutingNumber(): ?string | setRoutingNumber(?string routingNumber): void |
| `startedOn` | `?string` | Optional | The date on which the loan from a debt account started. | getStartedOn(): ?string | setStartedOn(?string startedOn): void |
| `subtype` | `?string` | Optional | The account's subtype, e.g., `PLAN_401_K`, `MONEY_MARKET`, or `HOME_EQUITY`. | getSubtype(): ?string | setSubtype(?string subtype): void |
| `type` | `?string` | Optional | The general or parent type of the `account`. | getType(): ?string | setType(?string type): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "account_number": "3331261",
  "apr": 5.25,
  "apy": 2.35,
  "available_balance": 1000.0,
  "available_credit": 4000.0,
  "balance": 1000,
  "cash_surrender_value": 1000,
  "credit_limit": 5000,
  "currency_code": "USD",
  "day_payment_is_due": 14,
  "death_benefit": 1000,
  "id": "1040434698",
  "interest_rate": 3.25,
  "is_closed": false,
  "is_hidden": false,
  "last_payment": 100,
  "last_payment_at": "10/13/2015 17:57:37",
  "loan_amount": 1000,
  "matures_on": "10/13/2015 17:57:37",
  "metadata": "some metadata",
  "minimum_balance": 100,
  "minimum_payment": 10,
  "name": "Test account 2",
  "nickname": "Swiss Account",
  "original_balance": 10,
  "payment_due_at": "10/13/2015 17:57:37",
  "payoff_balance": 10,
  "routing_number": "68899990000000",
  "started_on": "10/13/2015 17:57:37",
  "subtype": "NONE",
  "type": "SAVINGS",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

