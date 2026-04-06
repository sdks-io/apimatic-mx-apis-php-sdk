
# Merchant Response

*This model accepts additional fields of type array.*

## Structure

`MerchantResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `createdAt` | `?string` | Optional | The date and time the merchant was created, represented in ISO 8601 format with a timestamp. | getCreatedAt(): ?string | setCreatedAt(?string createdAt): void |
| `guid` | `?string` | Optional | The unique identifier for the merchant. Defined by MX. | getGuid(): ?string | setGuid(?string guid): void |
| `logoUrl` | `?string` | Optional | The URL for a 100px X 100px logo for the merchant. | getLogoUrl(): ?string | setLogoUrl(?string logoUrl): void |
| `name` | `?string` | Optional | The name of the merchant. | getName(): ?string | setName(?string name): void |
| `updatedAt` | `?string` | Optional | The date and time the resource was last updated in ISO 8601 format with a timestamp.<br><br>For categories, this field will always be `null` when `is_default` is `true`. | getUpdatedAt(): ?string | setUpdatedAt(?string updatedAt): void |
| `websiteUrl` | `?string` | Optional | URL to the merchant's website. | getWebsiteUrl(): ?string | setWebsiteUrl(?string websiteUrl): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "created_at": "02/13/2025 18:08:00",
  "guid": "MCH-7ed79542-884d-2b1b-dd74-501c5cc9d25b",
  "logo_url": "https://s3.amazonaws.com/MD_Assets/merchant_logos/comcast.png",
  "name": "Comcast",
  "updated_at": "02/13/2025 18:09:00",
  "website_url": "https://www.example.com",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

