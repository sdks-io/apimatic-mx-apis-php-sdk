
# Institution Response Body

*This model accepts additional fields of type array.*

## Structure

`InstitutionResponseBody`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `institution` | [`?InstitutionResponse`](../../doc/models/institution-response.md) | Optional | - | getInstitution(): ?InstitutionResponse | setInstitution(?InstitutionResponse institution): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "institution": {
    "code": "code8",
    "created_at": "created_at8",
    "forgot_password_url": "forgot_password_url0",
    "forgot_username_url": "forgot_username_url0",
    "guid": "guid4",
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

