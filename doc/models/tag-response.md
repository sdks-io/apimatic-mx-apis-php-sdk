
# Tag Response

*This model accepts additional fields of type array.*

## Structure

`TagResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `guid` | `?string` | Optional | The unique identifier for the tag. Defined by MX. | getGuid(): ?string | setGuid(?string guid): void |
| `name` | `?string` | Optional | The name of the tag. | getName(): ?string | setName(?string name): void |
| `userGuid` | `?string` | Optional | The unique identifier for the user. Defined by MX. | getUserGuid(): ?string | setUserGuid(?string userGuid): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "guid": "TAG-aef36e72-6294-4c38-844d-e573e80aed52",
  "name": "MY TAG",
  "user_guid": "USR-fa7537f3-48aa-a683-a02a-b18940482f54",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

