
# Credential Response

*This model accepts additional fields of type array.*

## Structure

`CredentialResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `displayOrder` | `?int` | Optional | - | getDisplayOrder(): ?int | setDisplayOrder(?int displayOrder): void |
| `fieldName` | `?string` | Optional | - | getFieldName(): ?string | setFieldName(?string fieldName): void |
| `fieldType` | `?string` | Optional | - | getFieldType(): ?string | setFieldType(?string fieldType): void |
| `guid` | `?string` | Optional | - | getGuid(): ?string | setGuid(?string guid): void |
| `label` | `?string` | Optional | - | getLabel(): ?string | setLabel(?string label): void |
| `type` | `?string` | Optional | - | getType(): ?string | setType(?string type): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "display_order": 1,
  "field_name": "LOGIN",
  "field_type": "TEXT",
  "guid": "CRD-1ec152cd-e628-e81a-e852-d1e7104624da",
  "label": "Username",
  "type": "TEXT",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

