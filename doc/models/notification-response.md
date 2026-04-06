
# Notification Response

*This model accepts additional fields of type array.*

## Structure

`NotificationResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `channel` | [`?string(Channel)`](../../doc/models/channel.md) | Optional | The way the notification will be delivered to the user.<br><br>All notifications created through the API will be of notification type `API_NOTIFICATION`, channel `PUSH`, and will not be associated to an entity. No other channels are supported. | getChannel(): ?string | setChannel(?string channel): void |
| `content` | `?string` | Optional | The main body of the notification text sent to the user. | getContent(): ?string | setContent(?string content): void |
| `createdAt` | `?string` | Optional | The date and time the notification was created, represented in ISO 8601 format with a timestamp. | getCreatedAt(): ?string | setCreatedAt(?string createdAt): void |
| `deepLinkGuid` | `?array` | Optional | The unique identifier for objects that directly trigger a notification. For example, `TRANSACTION_FEE_CHARGE` and `TRANSACTION_EXPENSE_LARGE` notification types will have a transaction guid in this field. | getDeepLinkGuid(): ?array | setDeepLinkGuid(?array deepLinkGuid): void |
| `deliveredAt` | `?array` | Optional | Date and time the notification was delivered, represented in ISO 8601 format with timestamp. | getDeliveredAt(): ?array | setDeliveredAt(?array deliveredAt): void |
| `entityGuid` | `?array` | Optional | The unique identifier of the entity that the notification is attached to. | getEntityGuid(): ?array | setEntityGuid(?array entityGuid): void |
| `guid` | `?array` | Optional | Unique identifier for the notification. Defined by MX. | getGuid(): ?array | setGuid(?array guid): void |
| `hasBeenDelivered` | `?array` | Optional | Indicates if the notification has been delivered to the user. | getHasBeenDelivered(): ?array | setHasBeenDelivered(?array hasBeenDelivered): void |
| `hasBeenViewed` | `?array` | Optional | Indicates if the notification has been viewed by the user. | getHasBeenViewed(): ?array | setHasBeenViewed(?array hasBeenViewed): void |
| `notificationType` | `?array` | Optional | The type of notification. See [Notification Types](/api-reference/platform-api/reference/notifications-fields#notification-types). | getNotificationType(): ?array | setNotificationType(?array notificationType): void |
| `subject` | `?array` | Optional | The notification summary text. Usually the same text used for “in-app” or SMS notifications. | getSubject(): ?array | setSubject(?array subject): void |
| `threshold` | `?array` | Optional | - | getThreshold(): ?array | setThreshold(?array threshold): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "channel": "EMAIL",
  "content": "You're projected to spend $1,920.07 more than you've budgeted for Fees & Charges. You've already spent $325.67 of $716.00.",
  "created_at": "02/13/2025 18:08:00",
  "deep_link_guid": "BGT-e386a323-e452-47f2-b2fd-1ac3c18533de",
  "entity_guid": "BGT-e386a323-e452-47f2-b2fd-1ac3c18533de",
  "guid": "NTF-b53294f5-2356-4782-9f81-ae064c42b40a",
  "has_been_delivered": true,
  "has_been_viewed": false,
  "notification_type": 2,
  "subject": "Your Fees & Charges budget projection",
  "threshold": 325,
  "delivered_at": {
    "key1": "val1",
    "key2": "val2"
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

