
# Widget Response Body

*This model accepts additional fields of type array.*

## Structure

`WidgetResponseBody`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `widgetUrl` | [`?WidgetResponse`](../../doc/models/widget-response.md) | Optional | - | getWidgetUrl(): ?WidgetResponse | setWidgetUrl(?WidgetResponse widgetUrl): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "widget_url": {
    "type": "trends_widget",
    "url": "url6",
    "user_id": "user_id0",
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

