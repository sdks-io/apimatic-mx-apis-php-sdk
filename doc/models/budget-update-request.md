
# Budget Update Request

*This model accepts additional fields of type array.*

## Structure

`BudgetUpdateRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `amount` | `?int` | Optional | Amount of the budget. | getAmount(): ?int | setAmount(?int amount): void |
| `metadata` | `?string` | Optional | Additional information you can store on the `budget`. | getMetadata(): ?string | setMetadata(?string metadata): void |
| `skipWebhook` | `?bool` | Optional | When set to true, this parameter will prevent a webhook from being triggered by the request. | getSkipWebhook(): ?bool | setSkipWebhook(?bool skipWebhook): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "amount": 1000,
  "metadata": "Additional information",
  "skip_webhook": true,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

