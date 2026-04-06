
# Managed Member Create Request

*This model accepts additional fields of type array.*

## Structure

`ManagedMemberCreateRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `id` | `?string` | Optional | The unique partner-defined identifier for the member. | getId(): ?string | setId(?string id): void |
| `institutionCode` | `string` | Required | The code identifying a financial institution. | getInstitutionCode(): string | setInstitutionCode(string institutionCode): void |
| `metadata` | `?string` | Optional | Additional information you can store about the `member`. | getMetadata(): ?string | setMetadata(?string metadata): void |
| `name` | `?string` | Optional | The name of the `member`. | getName(): ?string | setName(?string name): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "id": "member123",
  "institution_code": "mxbank",
  "metadata": "some metadata",
  "name": "MX Bank",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

