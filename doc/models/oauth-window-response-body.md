
# Oauth Window Response Body

*This model accepts additional fields of type array.*

## Structure

`OauthWindowResponseBody`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `member` | [`?OauthWindowResponse`](../../doc/models/oauth-window-response.md) | Optional | - | getMember(): ?OauthWindowResponse | setMember(?OauthWindowResponse member): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "member": {
    "guid": "guid0",
    "oauth_window_uri": "oauth_window_uri4",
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

