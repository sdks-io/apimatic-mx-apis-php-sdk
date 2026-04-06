
# Authorization Code Response Body

*This model accepts additional fields of type array.*

## Structure

`AuthorizationCodeResponseBody`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `authorizationCode` | [`?AuthorizationCodeResponse`](../../doc/models/authorization-code-response.md) | Optional | - | getAuthorizationCode(): ?AuthorizationCodeResponse | setAuthorizationCode(?AuthorizationCodeResponse authorizationCode): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "authorization_code": {
    "code": "code6",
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

