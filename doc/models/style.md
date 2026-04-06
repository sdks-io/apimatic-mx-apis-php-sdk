
# Style

Contains fields to customize the appearance of a widget.

*This model accepts additional fields of type array.*

## Structure

`Style`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `fontName` | `string` | Required | Sets the widget's font. Pass any Google font to change it. | getFontName(): string | setFontName(string fontName): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "font_name": "Roboto",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

