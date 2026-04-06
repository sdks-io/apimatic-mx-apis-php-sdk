
# Classification

*This model accepts additional fields of type array.*

## Structure

`Classification`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `parentClass` | [`?string(ParentClass)`](../../doc/models/parent-class.md) | Optional | - | getParentClass(): ?string | setParentClass(?string parentClass): void |
| `guid` | `?string` | Optional | - | getGuid(): ?string | setGuid(?string guid): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "parent_class": "Deposit",
  "guid": "MNC-3ad50f86-60d0-4545-a1f9-e66c2ac40f69",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

