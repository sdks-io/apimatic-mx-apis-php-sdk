
# Statement Response Body

*This model accepts additional fields of type array.*

## Structure

`StatementResponseBody`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `statement` | [`?StatementResponse`](../../doc/models/statement-response.md) | Optional | - | getStatement(): ?StatementResponse | setStatement(?StatementResponse statement): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "statement": {
    "account_guid": "account_guid6",
    "content_hash": "content_hash2",
    "created_at": "created_at8",
    "guid": "guid4",
    "member_guid": "member_guid4",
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

