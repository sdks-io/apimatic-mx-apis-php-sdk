
# Member Update Request

*This model accepts additional fields of type array.*

## Structure

`MemberUpdateRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `backgroundAggregationIsDisabled` | `?bool` | Optional | Indicates whether background aggregation is disabled for the `member`. | getBackgroundAggregationIsDisabled(): ?bool | setBackgroundAggregationIsDisabled(?bool backgroundAggregationIsDisabled): void |
| `credentials` | [`?(CredentialRequest[])`](../../doc/models/credential-request.md) | Optional | - | getCredentials(): ?array | setCredentials(?array credentials): void |
| `id` | `?string` | Optional | The unique partner-defined identifier for the member. | getId(): ?string | setId(?string id): void |
| `metadata` | `?string` | Optional | Additional information you can store about the `member`. | getMetadata(): ?string | setMetadata(?string metadata): void |
| `useCases` | [`?(string(UseCase)[])`](../../doc/models/use-case.md) | Optional | The use case associated with the member. Valid values are `PFM` and/or `MONEY_MOVEMENT`. Only set this if you've met with MX and have opted in to using this field. | getUseCases(): ?array | setUseCases(?array useCases): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "background_aggregation_is_disabled": false,
  "id": "unique_id",
  "metadata": "\\\"credentials_last_refreshed_at\\\": \\\"2015-10-15\\",
  "use_cases": [
    "PFM"
  ],
  "credentials": [
    {
      "guid": "guid0",
      "value": "value8",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "guid": "guid0",
      "value": "value8",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "guid": "guid0",
      "value": "value8",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

