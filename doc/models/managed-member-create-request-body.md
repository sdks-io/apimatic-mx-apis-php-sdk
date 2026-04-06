
# Managed Member Create Request Body

*This model accepts additional fields of type array.*

## Structure

`ManagedMemberCreateRequestBody`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `member` | [`?ManagedMemberCreateRequest`](../../doc/models/managed-member-create-request.md) | Optional | - | getMember(): ?ManagedMemberCreateRequest | setMember(?ManagedMemberCreateRequest member): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "member": {
    "id": "id6",
    "institution_code": "institution_code0",
    "metadata": "metadata0",
    "name": "name6",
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

