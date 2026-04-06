
# User Update Request

*This model accepts additional fields of type array.*

## Structure

`UserUpdateRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `email` | `?string` | Optional | The email address associated with the account. | getEmail(): ?string | setEmail(?string email): void |
| `id` | `?string` | Optional | The unique partner-defined identifier for the user. | getId(): ?string | setId(?string id): void |
| `isDisabled` | `?bool` | Optional | Indicates whether the user has been disabled. Defaults to `false`. | getIsDisabled(): ?bool | setIsDisabled(?bool isDisabled): void |
| `metadata` | `?string` | Optional | Additional information you can store about the `user`. | getMetadata(): ?string | setMetadata(?string metadata): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "email": "example@example.com",
  "id": "My-Unique-ID",
  "is_disabled": false,
  "metadata": "{\\\"first_name\\\": \\\"Steven\\\", \\\"last_name\\\": \\\"Universe\\\"}",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

