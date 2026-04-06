
# Merchant

*This model accepts additional fields of type array.*

## Structure

`Merchant`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `name` | `?string` | Optional | The name of the merchant. | getName(): ?string | setName(?string name): void |
| `guid` | `?string` | Optional | - | getGuid(): ?string | setGuid(?string guid): void |
| `logoUrl` | `?string` | Optional | The URL for a 100px X 100px logo for the merchant. | getLogoUrl(): ?string | setLogoUrl(?string logoUrl): void |
| `websiteUrl` | `?string` | Optional | URL to the merchant's website. | getWebsiteUrl(): ?string | setWebsiteUrl(?string websiteUrl): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "name": "MX",
  "guid": "MCH-0c25f895-393c-42a4-9c18-95a0b26d4d84",
  "logo_url": "https://content.mx.com/logos/merchants/MCH-0c25f895-393c-42a4-9c18-95a0b26d4d84.png",
  "website_url": "https://www.example.com",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

