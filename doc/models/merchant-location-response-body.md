
# Merchant Location Response Body

*This model accepts additional fields of type array.*

## Structure

`MerchantLocationResponseBody`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `merchantLocation` | [`?MerchantLocationResponse`](../../doc/models/merchant-location-response.md) | Optional | - | getMerchantLocation(): ?MerchantLocationResponse | setMerchantLocation(?MerchantLocationResponse merchantLocation): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "merchant_location": {
    "city": "city6",
    "country": "country0",
    "created_at": "created_at4",
    "guid": "guid0",
    "latitude": 109.4,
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

