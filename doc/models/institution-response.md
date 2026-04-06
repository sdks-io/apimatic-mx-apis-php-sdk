
# Institution Response

*This model accepts additional fields of type array.*

## Structure

`InstitutionResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `code` | `?string` | Optional | The code identifying a financial institution. | getCode(): ?string | setCode(?string code): void |
| `createdAt` | `?string` | Optional | The date and time the institution was created, represented in ISO 8601 format with a timestamp. | getCreatedAt(): ?string | setCreatedAt(?string createdAt): void |
| `forgotPasswordUrl` | `?string` | Optional | URL for the forgot password page of the institution. | getForgotPasswordUrl(): ?string | setForgotPasswordUrl(?string forgotPasswordUrl): void |
| `forgotUsernameUrl` | `?string` | Optional | URL for the forgot username page of the institution. | getForgotUsernameUrl(): ?string | setForgotUsernameUrl(?string forgotUsernameUrl): void |
| `guid` | `?string` | Optional | The unique identifier for the institution. Defined by MX. | getGuid(): ?string | setGuid(?string guid): void |
| `instructionalText` | `?string` | Optional | Render this text when end users are asked for their credentials, as it helps end users provide the correct credentials when creating a new member. May contain `<a></a>` tags to link to explanatory material. | getInstructionalText(): ?string | setInstructionalText(?string instructionalText): void |
| `instructionalTextSteps` | `?(string[])` | Optional | An array of instructional steps that may contain html elements. | getInstructionalTextSteps(): ?array | setInstructionalTextSteps(?array instructionalTextSteps): void |
| `isDisabledByClient` | `?bool` | Optional | Indicates whether the institution is disabled by the client. | getIsDisabledByClient(): ?bool | setIsDisabledByClient(?bool isDisabledByClient): void |
| `isHidden` | `?bool` | Optional | If the institution is available for creating new member connections, this field will be `false`. Otherwise, this field will be `true`. | getIsHidden(): ?bool | setIsHidden(?bool isHidden): void |
| `isoCountryCode` | [`?string(IsoCountryCode)`](../../doc/models/iso-country-code.md) | Optional | The ISO country code associated with the institution. | getIsoCountryCode(): ?string | setIsoCountryCode(?string isoCountryCode): void |
| `mediumLogoUrl` | `?string` | Optional | The URL for a 100px X 100px logo for each `institution`. A generic logo is returned for institutions that don't have one. | getMediumLogoUrl(): ?string | setMediumLogoUrl(?string mediumLogoUrl): void |
| `name` | `?string` | Optional | The name of the institution. | getName(): ?string | setName(?string name): void |
| `smallLogoUrl` | `?string` | Optional | The URL for a 50px X 50px logo for each `institution`. A generic logo is returned for institutions that don't have one. | getSmallLogoUrl(): ?string | setSmallLogoUrl(?string smallLogoUrl): void |
| `supportedProducts` | [`?(string(SupportedProduct)[])`](../../doc/models/supported-product.md) | Optional | - | getSupportedProducts(): ?array | setSupportedProducts(?array supportedProducts): void |
| `supportsOauth` | `?bool` | Optional | If true, this indicates that the institution supports OAuth and that you have been properly registered for OAuth with that institution. | getSupportsOauth(): ?bool | setSupportsOauth(?bool supportsOauth): void |
| `supportsTaxDocument` | `?bool` | Optional | This indicates whether the institution supports tax documents. | getSupportsTaxDocument(): ?bool | setSupportsTaxDocument(?bool supportsTaxDocument): void |
| `troubleSigningInUrl` | `?string` | Optional | The URL of the institution for helping users troubleshoot any other sign-in issue. | getTroubleSigningInUrl(): ?string | setTroubleSigningInUrl(?string troubleSigningInUrl): void |
| `url` | `?string` | Optional | The URL for an institution's website. | getUrl(): ?string | setUrl(?string url): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "code": "mxbank",
  "created_at": "02/13/2025 18:08:00",
  "forgot_password_url": "https://example.url.mxbank.com/forgot-password",
  "forgot_username_url": "https://example.url.mxbank.com/forgot-username",
  "guid": "INS-1572a04c-912b-59bf-5841-332c7dfafaef",
  "instructional_text": "Some instructional text <a href=\"https://example.url.mxbank.com/instructions\" id=\"instructional_text\">for end users</a>.",
  "instructional_text_steps": [
    "Step 1: Do this.",
    "Step 2: Do that."
  ],
  "is_disabled_by_client": false,
  "is_hidden": true,
  "iso_country_code": "US",
  "medium_logo_url": "https://content.moneydesktop.com/storage/MD_Assets/Ipad%20Logos/100x100/default_100x100.png",
  "name": "MX Bank",
  "small_logo_url": "https://content.moneydesktop.com/storage/MD_Assets/Ipad%20Logos/50x50/default_50x50.png",
  "supports_oauth": true,
  "supports_tax_document": true,
  "trouble_signing_in_url": "https://example.url.mxbank.com/login-trouble",
  "url": "https://www.mxbank.com",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

