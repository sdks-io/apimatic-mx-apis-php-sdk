
# Budget Create Request

*This model accepts additional fields of type array.*

## Structure

`BudgetCreateRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `categoryGuid` | `string` | Required | The unique identifier for the category. | getCategoryGuid(): string | setCategoryGuid(string categoryGuid): void |
| `parentGuid` | `string` | Required | Unique identifier of the parent budget. This is only required when creating a budget on a sub-category. | getParentGuid(): string | setParentGuid(string parentGuid): void |
| `amount` | `?int` | Optional | Amount of the budget. | getAmount(): ?int | setAmount(?int amount): void |
| `metadata` | `?string` | Optional | Additional information you can store on the `budget`. | getMetadata(): ?string | setMetadata(?string metadata): void |
| `skipWebhook` | `?bool` | Optional | When set to true, this parameter will prevent a webhook from being triggered by the request. | getSkipWebhook(): ?bool | setSkipWebhook(?bool skipWebhook): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "category_guid": "CAT-b6d61a19-30a7-e852-2703-bdfb4072289e",
  "parent_guid": "BGT-6be44a91-e105-f68a-4770-8c7c0a5c9778",
  "amount": 1000,
  "metadata": "Additional information",
  "skip_webhook": true,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

