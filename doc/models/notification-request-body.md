
# Notification Request Body

*This model accepts additional fields of type array.*

## Structure

`NotificationRequestBody`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `notification` | [`?NotificationRequest`](../../doc/models/notification-request.md) | Optional | - | getNotification(): ?NotificationRequest | setNotification(?NotificationRequest notification): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "notification": {
    "content": "content6",
    "subject": "subject4",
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

