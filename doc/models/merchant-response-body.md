
# Merchant Response Body

*This model accepts additional fields of type array.*

## Structure

`MerchantResponseBody`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `merchant` | [`?MerchantResponse`](../../doc/models/merchant-response.md) | Optional | - | getMerchant(): ?MerchantResponse | setMerchant(?MerchantResponse merchant): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "merchant": {
    "created_at": "created_at2",
    "guid": "guid8",
    "logo_url": "logo_url6",
    "name": "name4",
    "updated_at": "updated_at0",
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

