
# User Response Body

*This model accepts additional fields of type array.*

## Structure

`UserResponseBody`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `user` | [`?UserResponse`](../../doc/models/user-response.md) | Optional | - | getUser(): ?UserResponse | setUser(?UserResponse user): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "user": {
    "email": "email6",
    "guid": "guid4",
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

