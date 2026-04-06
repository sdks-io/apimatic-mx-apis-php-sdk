
# Account Response Body

*This model accepts additional fields of type array.*

## Structure

`AccountResponseBody`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `account` | [`?AccountResponse`](../../doc/models/account-response.md) | Optional | - | getAccount(): ?AccountResponse | setAccount(?AccountResponse account): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "account": {
    "account_number": "account_number0",
    "account_ownership": "UNKNOWN",
    "annuity_policy_to_date": "annuity_policy_to_date8",
    "annuity_provider": "annuity_provider0",
    "annuity_term_year": 94,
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

