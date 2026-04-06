
# Member Create Request

*This model accepts additional fields of type array.*

## Structure

`MemberCreateRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `backgroundAggregationIsDisabled` | `?bool` | Optional | Indicates whether background aggregation is disabled for the `member`. | getBackgroundAggregationIsDisabled(): ?bool | setBackgroundAggregationIsDisabled(?bool backgroundAggregationIsDisabled): void |
| `credentials` | [`CredentialRequest[]`](../../doc/models/credential-request.md) | Required | - | getCredentials(): array | setCredentials(array credentials): void |
| `id` | `?string` | Optional | The unique partner-defined identifier for the member. | getId(): ?string | setId(?string id): void |
| `institutionCode` | `string` | Required | The code identifying a financial institution. | getInstitutionCode(): string | setInstitutionCode(string institutionCode): void |
| `isOauth` | `?bool` | Optional | Indicates whether the member uses OAuth to authenticate. Defaults to `false`. | getIsOauth(): ?bool | setIsOauth(?bool isOauth): void |
| `metadata` | `?string` | Optional | Additional information you can store about the `member`. | getMetadata(): ?string | setMetadata(?string metadata): void |
| `useCases` | [`?(string(UseCase)[])`](../../doc/models/use-case.md) | Optional | The use case associated with the member. Valid values are `PFM` and/or `MONEY_MOVEMENT`. Only set this if you've met with MX and have opted in to using this field. | getUseCases(): ?array | setUseCases(?array useCases): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "background_aggregation_is_disabled": false,
  "credentials": [
    {
      "guid": "CRD-27d0edb8-1d50-5b90-bcbc-be270ca42b9f",
      "value": "password",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "id": "unique_id",
  "institution_code": "mxbank",
  "is_oauth": false,
  "metadata": "\\\"credentials_last_refreshed_at\\\": \\\"2015-10-15\\",
  "use_cases": [
    "PFM"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

