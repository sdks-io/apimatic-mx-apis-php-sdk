
# Option Response

*This model accepts additional fields of type array.*

## Structure

`OptionResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `guid` | `?string` | Optional | - | getGuid(): ?string | setGuid(?string guid): void |
| `label` | `?string` | Optional | - | getLabel(): ?string | setLabel(?string label): void |
| `value` | `?string` | Optional | - | getValue(): ?string | setValue(?string value): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "guid": "CRD-ce76d2e3-86bd-ec4a-ec52-eb53b5194bf5",
  "label": "IMAGE_1",
  "value": "image_data",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

