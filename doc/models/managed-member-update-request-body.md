
# Managed Member Update Request Body

*This model accepts additional fields of type array.*

## Structure

`ManagedMemberUpdateRequestBody`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `member` | [`?ManagedMemberUpdateRequest`](../../doc/models/managed-member-update-request.md) | Optional | - | getMember(): ?ManagedMemberUpdateRequest | setMember(?ManagedMemberUpdateRequest member): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "member": {
    "id": "id6",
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

