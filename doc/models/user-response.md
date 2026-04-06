
# User Response

*This model accepts additional fields of type array.*

## Structure

`UserResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `email` | `?string` | Optional | The email address associated with the account. | getEmail(): ?string | setEmail(?string email): void |
| `guid` | `?string` | Optional | The unique identifier for the user. Defined by MX. | getGuid(): ?string | setGuid(?string guid): void |
| `id` | `?string` | Optional | The unique partner-defined identifier for the user. | getId(): ?string | setId(?string id): void |
| `isDisabled` | `?bool` | Optional | Indicates whether the user has been disabled. Defaults to `false`. | getIsDisabled(): ?bool | setIsDisabled(?bool isDisabled): void |
| `metadata` | `?string` | Optional | Additional information you stored about the `user`. | getMetadata(): ?string | setMetadata(?string metadata): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "email": "example@example.com",
  "guid": "USR-d74cb14f-fd0a-449f-991b-e0362a63d9c6",
  "id": "My-Unique-ID",
  "is_disabled": false,
  "metadata": "{\\\"first_name\\\": \\\"Steven\\\", \\\"last_name\\\": \\\"Universe\\\"}",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

