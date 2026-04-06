
# Investment Holding Response

*This model accepts additional fields of type array.*

## Structure

`InvestmentHoldingResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `accountGuid` | `?string` | Optional | The unique identifier for an account. Defined by MX. | getAccountGuid(): ?string | setAccountGuid(?string accountGuid): void |
| `costBasis` | `?float` | Optional | The original value of an asset for tax purposes, usually the purchase price, used to calculate capital gains or losses. Accumulated price. | getCostBasis(): ?float | setCostBasis(?float costBasis): void |
| `couponYield` | `?string` | Optional | The rate of return the bonds coupon rate generates. | getCouponYield(): ?string | setCouponYield(?string couponYield): void |
| `currencyCode` | `?string` | Optional | The three-character ISO 4217 currency code, for example, `USD`. | getCurrencyCode(): ?string | setCurrencyCode(?string currencyCode): void |
| `currentPrice` | `?float` | Optional | The present market price of a single unit of the holding (for example, stock price per share). | getCurrentPrice(): ?float | setCurrentPrice(?float currentPrice): void |
| `dailyChange` | `?float` | Optional | The daily change in the `current_price` of the holding since the previous trading day. | getDailyChange(): ?float | setDailyChange(?float dailyChange): void |
| `description` | `?string` | Optional | A brief description of the holding, such as the company name for stocks or the bond type for bonds. | getDescription(): ?string | setDescription(?string description): void |
| `expiration` | `?string` | Optional | The expiration date associated with the holding. | getExpiration(): ?string | setExpiration(?string expiration): void |
| `faceValue` | `?float` | Optional | The nominal value of a bond or fixed-income security, paid to the holder at maturity. | getFaceValue(): ?float | setFaceValue(?float faceValue): void |
| `frequency` | `?string` | Optional | The frequency of the interest paid on the bond (i.e. Annually, Monthly, etc.) | getFrequency(): ?string | setFrequency(?string frequency): void |
| `guid` | `?string` | Optional | The unique identifier for the holding. Defined by MX. | getGuid(): ?string | setGuid(?string guid): void |
| `marketValue` | `?float` | Optional | The current market value of the holding, calculated as the current price times the number of units (shares) owned. | getMarketValue(): ?float | setMarketValue(?float marketValue): void |
| `maturityDate` | `?string` | Optional | The maturity date associated with the holding. | getMaturityDate(): ?string | setMaturityDate(?string maturityDate): void |
| `percentageChange` | `?float` | Optional | The percent change in the `current_price` of the holding compared to a previous time period. It is the percentage change that reflects the `daily_change`. | getPercentageChange(): ?float | setPercentageChange(?float percentageChange): void |
| `purchasePrice` | `?float` | Optional | The average price paid for the holding. | getPurchasePrice(): ?float | setPurchasePrice(?float purchasePrice): void |
| `quantity` | `?string` | Optional | The number of units of the holding owned (for example, number of shares of stock). | getQuantity(): ?string | setQuantity(?string quantity): void |
| `rate` | `?float` | Optional | The interest on the bond, subject to determining the payout amount of the bond. | getRate(): ?float | setRate(?float rate): void |
| `strikePrice` | `?float` | Optional | The strike price associated to the option. | getStrikePrice(): ?float | setStrikePrice(?float strikePrice): void |
| `symbol` | `?string` | Optional | The ticker symbol or unique identifier of the holding, used in stock exchanges. | getSymbol(): ?string | setSymbol(?string symbol): void |
| `term` | `?string` | Optional | The length of time until the bond's principal amount is due to be repaid. It is the period from when the bond is issued until it reaches its maturity date. | getTerm(): ?string | setTerm(?string term): void |
| `todayUglAmount` | `?float` | Optional | The unrealized gain/loss amount for today. | getTodayUglAmount(): ?float | setTodayUglAmount(?float todayUglAmount): void |
| `todayUglPercentage` | `?float` | Optional | The unrealized gain/loss percentage for today. | getTodayUglPercentage(): ?float | setTodayUglPercentage(?float todayUglPercentage): void |
| `totalUglAmount` | `?float` | Optional | The total unrealized gain/loss amount for an investment. | getTotalUglAmount(): ?float | setTotalUglAmount(?float totalUglAmount): void |
| `totalUglPercentage` | `?float` | Optional | The total unrealized gain/loss for the holding since it was acquired. | getTotalUglPercentage(): ?float | setTotalUglPercentage(?float totalUglPercentage): void |
| `unvestedQuantity` | `?float` | Optional | The number of units (for example, shares) of the holding that are not yet vested or owned outright by the holder. | getUnvestedQuantity(): ?float | setUnvestedQuantity(?float unvestedQuantity): void |
| `unvestedValue` | `?float` | Optional | The value of the portion of the holding that is unvested. | getUnvestedValue(): ?float | setUnvestedValue(?float unvestedValue): void |
| `userGuid` | `?string` | Optional | The unique identifier for the user. Defined by MX. | getUserGuid(): ?string | setUserGuid(?string userGuid): void |
| `vestedQuantity` | `?float` | Optional | The number of units (for example, shares) of the holding that are vested and fully owned by the holder. | getVestedQuantity(): ?float | setVestedQuantity(?float vestedQuantity): void |
| `vestedValue` | `?float` | Optional | The value of the portion of the holding that is vested and fully owned by the holder. | getVestedValue(): ?float | setVestedValue(?float vestedValue): void |
| `createdAt` | `?string` | Optional | The date and time the investment holding was created, represented in ISO 8601 format with a timestamp. | getCreatedAt(): ?string | setCreatedAt(?string createdAt): void |
| `currentPriceAsOf` | `?string` | Optional | The date and time when the current price was last updated, represented in ISO 8601 format with a timestamp. | getCurrentPriceAsOf(): ?string | setCurrentPriceAsOf(?string currentPriceAsOf): void |
| `issueDate` | `?string` | Optional | The date on which a security was issued or made available for sale. | getIssueDate(): ?string | setIssueDate(?string issueDate): void |
| `vestingStartDate` | `?string` | Optional | The date from which the vesting schedule for a holding begins. | getVestingStartDate(): ?string | setVestingStartDate(?string vestingStartDate): void |
| `vestingEndDate` | `?string` | Optional | The date from which the vesting schedule for a holding ends. | getVestingEndDate(): ?string | setVestingEndDate(?string vestingEndDate): void |
| `putOrCall` | `?string` | Optional | States whether the option is a `PUT` or `CALL`. | getPutOrCall(): ?string | setPutOrCall(?string putOrCall): void |
| `holdingType` | `?string` | Optional | The type of investment (e.g., equity, fixed income, mutual fund, etc.) | getHoldingType(): ?string | setHoldingType(?string holdingType): void |
| `termUnit` | `?string` | Optional | The unit type of the term associated to the bond. (Year, Month, etc.) | getTermUnit(): ?string | setTermUnit(?string termUnit): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "account_guid": "ACT-06d7f44b-caae-0f6e-1384-01f52e75dcb1",
  "cost_basis": 827.0,
  "currency_code": "USD",
  "current_price": 15.0,
  "daily_change": 2.5,
  "description": "Guggenheim Defensive Equity ETF",
  "face_value": 1000,
  "frequency": "ANNUALLY",
  "guid": "HOL-d65683e8-9eab-26bb-bcfd-ced159c9abe2",
  "market_value": 989.5,
  "percentage_change": 0.2,
  "purchase_price": 26.3,
  "quantity": "5000.0",
  "symbol": "DEF",
  "today_ugl_amount": 200,
  "today_ugl_percentage": 0.27,
  "total_ugl_amount": 20000,
  "total_ugl_percentage": 26.67,
  "user_guid": "USR-fa7537f3-48aa-a683-a02a-b18940482f54",
  "created_at": "02/13/2025 18:08:00",
  "current_price_as_of": "11/06/2023 00:00:00",
  "issue_date": "2015-08-15",
  "holding_type": "MUTUAL_FUND",
  "coupon_yield": "coupon_yield2",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

