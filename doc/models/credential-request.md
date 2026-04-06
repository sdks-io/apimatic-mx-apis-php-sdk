
# Credential Request

*This model accepts additional fields of type array.*

## Structure

`CredentialRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `guid` | `?string` | Optional | - | getGuid(): ?string | setGuid(?string guid): void |
| `value` | `?string` | Optional | - | getValue(): ?string | setValue(?string value): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "guid": "CRD-27d0edb8-1d50-5b90-bcbc-be270ca42b9f",
  "value": "password",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

