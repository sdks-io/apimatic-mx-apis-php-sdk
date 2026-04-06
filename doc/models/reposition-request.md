
# Reposition Request

*This model accepts additional fields of type array.*

## Structure

`RepositionRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `guid` | `string` | Required | The unique identifier for the goal. Defined by MX. | getGuid(): string | setGuid(string guid): void |
| `position` | `int` | Required | The priority of the goal in relation to multiple goals. | getPosition(): int | setPosition(int position): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "guid": "GOL-97665947-235c-b213-ca25-8cf0174774f5",
  "position": 1,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

