
# Member Resume Request Body

*This model accepts additional fields of type array.*

## Structure

`MemberResumeRequestBody`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `member` | [`?MemberResumeRequest`](../../doc/models/member-resume-request.md) | Optional | - | getMember(): ?MemberResumeRequest | setMember(?MemberResumeRequest member): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "member": {
    "challenges": [
      {
        "guid": "guid2",
        "value": "value0",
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
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

