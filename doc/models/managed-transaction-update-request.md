
# Managed Transaction Update Request

*This model accepts additional fields of type array.*

## Structure

`ManagedTransactionUpdateRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `amount` | `?string` | Optional | The monetary amount of the `transaction`. | getAmount(): ?string | setAmount(?string amount): void |
| `category` | `?string` | Optional | The category of the `transaction`. | getCategory(): ?string | setCategory(?string category): void |
| `checkNumberString` | `?string` | Optional | The check number for the `transaction`. | getCheckNumberString(): ?string | setCheckNumberString(?string checkNumberString): void |
| `currencyCode` | `?string` | Optional | The three-character ISO 4217 currency code, for example, `USD`. | getCurrencyCode(): ?string | setCurrencyCode(?string currencyCode): void |
| `description` | `?string` | Optional | A human-readable version of the `original_description` field. | getDescription(): ?string | setDescription(?string description): void |
| `id` | `?string` | Optional | The unique partner-defined identifier for the `transaction`. | getId(): ?string | setId(?string id): void |
| `isInternational` | `?bool` | Optional | Indicates whether the transaction is international. If the data provider determines it isn't international then it will be `false`. It will be `null` if the data provider does not have this information. | getIsInternational(): ?bool | setIsInternational(?bool isInternational): void |
| `latitude` | `?float` | Optional | The latitude of the location where the transaction occurred. The number is a signed decimal (for example, Rio de Janeiro's latitude is -22.9027800 and Tokyo's latitude is 35.689488). | getLatitude(): ?float | setLatitude(?float latitude): void |
| `localizedDescription` | `?string` | Optional | A human-readable description of the transaction, provided in a local language. | getLocalizedDescription(): ?string | setLocalizedDescription(?string localizedDescription): void |
| `localizedMemo` | `?string` | Optional | Additional descriptive information about the transaction, provided in a local language. | getLocalizedMemo(): ?string | setLocalizedMemo(?string localizedMemo): void |
| `longitude` | `?float` | Optional | The longitude of the location where the transaction occurred. The number is a signed decimal (for example, Rio de Janeiro's longitude is -43.2075000 and Tokyo's longitude is 139.691706). | getLongitude(): ?float | setLongitude(?float longitude): void |
| `memo` | `?string` | Optional | Additional information about the `transaction`. | getMemo(): ?string | setMemo(?string memo): void |
| `merchantCategoryCode` | `?int` | Optional | The ISO 18245 category code for the transaction. | getMerchantCategoryCode(): ?int | setMerchantCategoryCode(?int merchantCategoryCode): void |
| `merchantGuid` | `?string` | Optional | The unique identifier for the merchant. Defined by MX. | getMerchantGuid(): ?string | setMerchantGuid(?string merchantGuid): void |
| `merchantLocationGuid` | `?string` | Optional | The unique identifier for the merchant location. Defined by MX. | getMerchantLocationGuid(): ?string | setMerchantLocationGuid(?string merchantLocationGuid): void |
| `metadata` | `?string` | Optional | Additional information you can store about the `transaction`. | getMetadata(): ?string | setMetadata(?string metadata): void |
| `postedAt` | `?string` | Optional | The date and time the transaction was posted to the account. | getPostedAt(): ?string | setPostedAt(?string postedAt): void |
| `status` | [`?string(Status)`](../../doc/models/status.md) | Optional | The status of the transaction. Can be either `POSTED` or `PENDING`. | getStatus(): ?string | setStatus(?string status): void |
| `transactedAt` | `?string` | Optional | The date and time the transaction took place. | getTransactedAt(): ?string | setTransactedAt(?string transactedAt): void |
| `type` | [`?string(Type)`](../../doc/models/type.md) | Optional | The type of transaction. Can be either `CREDIT` or `DEBIT`. | getType(): ?string | setType(?string type): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "amount": "61.11",
  "category": "Groceries",
  "check_number_string": "6812",
  "currency_code": "USD",
  "description": "Whole foods",
  "id": "transaction-265abee9-889b-af6a-c69b-25157db2bdd9",
  "is_international": false,
  "latitude": -43.2075,
  "localized_description": "This is a localized_description",
  "localized_memo": "This is a localized_memo",
  "longitude": 139.691706,
  "memo": "This is a memo",
  "merchant_category_code": 5411,
  "merchant_guid": "MCH-7ed79542-884d-2b1b-dd74-501c5cc9d25b",
  "merchant_location_guid": "MCL-00024e59-18b5-4d79-b879-2a7896726fea",
  "metadata": "some metadata",
  "posted_at": "10/07/2016 06:00:00",
  "status": "POSTED",
  "transacted_at": "10/06/2016 13:00:00",
  "type": "DEBIT",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

