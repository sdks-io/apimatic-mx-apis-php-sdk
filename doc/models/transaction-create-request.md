
# Transaction Create Request

*This model accepts additional fields of type array.*

## Structure

`TransactionCreateRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `amount` | `?float` | Required | The monetary amount of the `transaction`. | getAmount(): ?float | setAmount(?float amount): void |
| `date` | `string` | Required | The date of the `transaction`. | getDate(): string | setDate(string date): void |
| `description` | `string` | Required | A human-readable version of the `original_description` field. Provided by MX. | getDescription(): string | setDescription(string description): void |
| `type` | [`string(Type)`](../../doc/models/type.md) | Required | The type of transaction. Can be either `CREDIT` or `DEBIT`. | getType(): string | setType(string type): void |
| `categoryGuid` | `?string` | Optional | The unique identifier for the category. Defined by MX. | getCategoryGuid(): ?string | setCategoryGuid(?string categoryGuid): void |
| `currencyCode` | `?string` | Optional | The three-character ISO 4217 currency code, for example, `USD`. | getCurrencyCode(): ?string | setCurrencyCode(?string currencyCode): void |
| `hasBeenViewed` | `?bool` | Optional | Indicates whether the transaction has been viewed. | getHasBeenViewed(): ?bool | setHasBeenViewed(?bool hasBeenViewed): void |
| `isHidden` | `?bool` | Optional | Indicates whether the account is hidden. Hidden accounts can still have an active balance and receive transactions. Defaults to `false`. | getIsHidden(): ?bool | setIsHidden(?bool isHidden): void |
| `isInternational` | `?bool` | Optional | Indicates whether the transaction is international. If the data provider determines it isn't international then it will be `false`. It will be `null` if the data provider does not have this information. | getIsInternational(): ?bool | setIsInternational(?bool isInternational): void |
| `memo` | `?string` | Optional | A note about the transaction. | getMemo(): ?string | setMemo(?string memo): void |
| `metadata` | `?string` | Optional | Additional information you can store about the `transaction`. | getMetadata(): ?string | setMetadata(?string metadata): void |
| `skipWebhook` | `?bool` | Optional | When set to `true`, this parameter will prevent a webhook from being triggered by the request. | getSkipWebhook(): ?bool | setSkipWebhook(?bool skipWebhook): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "amount": 61.11,
  "date": "2016-10-06",
  "description": "Whole foods",
  "type": "DEBIT",
  "category_guid": "CAT-b6d61a19-30a7-e852-2703-bdfb4072289e",
  "currency_code": "USD",
  "has_been_viewed": false,
  "is_hidden": false,
  "is_international": false,
  "memo": "This is a memo",
  "metadata": "some metadata",
  "skip_webhook": true,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

