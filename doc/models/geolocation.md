
# Geolocation

*This model accepts additional fields of type array.*

## Structure

`Geolocation`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `country` | `?string` | Optional | The country name. | getCountry(): ?string | setCountry(?string country): void |
| `state` | `?string` | Optional | - | getState(): ?string | setState(?string state): void |
| `city` | `?string` | Optional | The city name. | getCity(): ?string | setCity(?string city): void |
| `postalCode` | `?string` | Optional | - | getPostalCode(): ?string | setPostalCode(?string postalCode): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "country": "US",
  "state": "UT",
  "city": "North Kishaberg",
  "postal code": "84043",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

