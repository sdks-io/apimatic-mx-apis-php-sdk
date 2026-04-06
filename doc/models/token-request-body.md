
# Token Request Body

*This model accepts additional fields of type array.*

## Structure

`TokenRequestBody`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `scope` | [`?MemberElements`](../../doc/models/member-elements.md) | Optional | - | getScope(): ?MemberElements | setScope(?MemberElements scope): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "scope": {
    "account_guid": "account_guid8",
    "member_guid": "member_guid6",
    "user_guid": "user_guid4",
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

