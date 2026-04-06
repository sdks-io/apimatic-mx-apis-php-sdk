
# Member Elements

*This model accepts additional fields of type array.*

## Structure

`MemberElements`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `accountGuid` | `?string` | Optional | The unique identifier for an account. Defined by MX. | getAccountGuid(): ?string | setAccountGuid(?string accountGuid): void |
| `memberGuid` | `?string` | Optional | The unique identifier for the member. Defined by MX. | getMemberGuid(): ?string | setMemberGuid(?string memberGuid): void |
| `userGuid` | `?string` | Optional | The unique identifier for the user. Defined by MX. | getUserGuid(): ?string | setUserGuid(?string userGuid): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "account_guid": "ACT-06d7f44b-caae-0f6e-1384-01f52e75dcb1",
  "member_guid": "MBR-7c6f361b-e582-15b6-60c0-358f12466b4b",
  "user_guid": "USR-fa7537f3-48aa-a683-a02a-b18940482f54",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

