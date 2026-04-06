
# Goal Response Body

*This model accepts additional fields of type array.*

## Structure

`GoalResponseBody`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `goal` | [`?GoalResponse`](../../doc/models/goal-response.md) | Optional | - | getGoal(): ?GoalResponse | setGoal(?GoalResponse goal): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "goal": {
    "account_guid": "account_guid8",
    "amount": 37.24,
    "completed_at": "completed_at4",
    "current_amount": 130.02,
    "goal_type_name": "SAVE_AMOUNT",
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

