
# User Update Request Body

*This model accepts additional fields of type array.*

## Structure

`UserUpdateRequestBody`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `user` | [`?UserUpdateRequest`](../../doc/models/user-update-request.md) | Optional | - | getUser(): ?UserUpdateRequest | setUser(?UserUpdateRequest user): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "user": {
    "email": "email6",
    "id": "id0",
    "is_disabled": false,
    "metadata": "metadata6",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

