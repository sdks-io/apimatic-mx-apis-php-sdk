
# Managed Member Update Request

*This model accepts additional fields of type array.*

## Structure

`ManagedMemberUpdateRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `id` | `?string` | Optional | The unique partner-defined identifier for the member. | getId(): ?string | setId(?string id): void |
| `metadata` | `?string` | Optional | Additional information you can store about the `member`. | getMetadata(): ?string | setMetadata(?string metadata): void |
| `name` | `?string` | Optional | The name of the `member`. | getName(): ?string | setName(?string name): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "id": "member123",
  "metadata": "some metadata",
  "name": "MX Bank",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

