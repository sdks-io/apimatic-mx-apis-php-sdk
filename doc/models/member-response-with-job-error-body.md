
# Member Response with Job Error Body

*This model accepts additional fields of type array.*

## Structure

`MemberResponseWithJobErrorBody`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `member` | [`?MemberResponseWithJobError`](../../doc/models/member-response-with-job-error.md) | Optional | - | getMember(): ?MemberResponseWithJobError | setMember(?MemberResponseWithJobError member): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "member": {
    "aggregated_at": "aggregated_at6",
    "background_aggregation_is_disabled": false,
    "connection_status": "CONNECTED",
    "connection_status_message": "connection_status_message8",
    "error": {
      "error_type": "error_type2",
      "error_code": "error_code6",
      "error_message": "error_message6",
      "user_message": "user_message2",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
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

