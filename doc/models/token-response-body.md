
# Token Response Body

*This model accepts additional fields of type array.*

## Structure

`TokenResponseBody`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `tokens` | [`?(TokenResponse[])`](../../doc/models/token-response.md) | Optional | - | getTokens(): ?array | setTokens(?array tokens): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "tokens": [
    {
      "payment_processor_guid": "payment_processor_guid4",
      "expires_at": "expires_at8",
      "access_token": "access_token6",
      "active": false,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

