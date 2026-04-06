
# Investment Holdings Deactivation

*This model accepts additional fields of type array.*

## Structure

`InvestmentHoldingsDeactivation`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `message` | `?array` | Optional | - | getMessage(): ?array | setMessage(?array message): void |
| `status` | `?array` | Optional | - | getStatus(): ?array | setStatus(?array status): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "message": "Successfully deactivated user from billing",
  "status": 200,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

