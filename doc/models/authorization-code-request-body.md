
# Authorization Code Request Body

*This model accepts additional fields of type array.*

## Structure

`AuthorizationCodeRequestBody`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `authorizationCode` | [`?AuthorizationCodeRequest`](../../doc/models/authorization-code-request.md) | Optional | - | getAuthorizationCode(): ?AuthorizationCodeRequest | setAuthorizationCode(?AuthorizationCodeRequest authorizationCode): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "authorization_code": {
    "scope": "scope4",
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

