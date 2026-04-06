
# Accounts Merge Request Body

*This model accepts additional fields of type array.*

## Structure

`AccountsMergeRequestBody`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `account` | [`?AccountsMergeRequest`](../../doc/models/accounts-merge-request.md) | Optional | - | getAccount(): ?AccountsMergeRequest | setAccount(?AccountsMergeRequest account): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "account": {
    "account_guids": [
      "account_guids1",
      "account_guids2"
    ],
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

