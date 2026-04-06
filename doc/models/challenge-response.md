
# Challenge Response

*This model accepts additional fields of type array.*

## Structure

`ChallengeResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `fieldName` | `?string` | Optional | - | getFieldName(): ?string | setFieldName(?string fieldName): void |
| `guid` | `?string` | Optional | - | getGuid(): ?string | setGuid(?string guid): void |
| `imageData` | `?string` | Optional | - | getImageData(): ?string | setImageData(?string imageData): void |
| `imageOptions` | [`?(ImageOptionResponse[])`](../../doc/models/image-option-response.md) | Optional | - | getImageOptions(): ?array | setImageOptions(?array imageOptions): void |
| `label` | `?string` | Optional | - | getLabel(): ?string | setLabel(?string label): void |
| `options` | [`?(OptionResponse[])`](../../doc/models/option-response.md) | Optional | - | getOptions(): ?array | setOptions(?array options): void |
| `type` | `?string` | Optional | - | getType(): ?string | setType(?string type): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "field_name": "Who is this guy?",
  "guid": "CRD-ce76d2e3-86bd-ec4a-ec52-eb53b5194bf5",
  "image_data": "Who is this guy?",
  "label": "Who is this guy?",
  "type": "IMAGE_DATA",
  "image_options": [
    {
      "data_uri": "data_uri0",
      "guid": "guid6",
      "label": "label2",
      "value": "value4",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "data_uri": "data_uri0",
      "guid": "guid6",
      "label": "label2",
      "value": "value4",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

