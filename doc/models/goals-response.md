
# Goals Response

*This model accepts additional fields of type array.*

## Structure

`GoalsResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `accountGuid` | `?string` | Optional | The unique identifier for an account. Defined by MX. | getAccountGuid(): ?string | setAccountGuid(?string accountGuid): void |
| `amount` | `?float` | Optional | The amount of the `goal`. | getAmount(): ?float | setAmount(?float amount): void |
| `currentAmount` | `?float` | Optional | The current amount of the `goal`. | getCurrentAmount(): ?float | setCurrentAmount(?float currentAmount): void |
| `guid` | `?string` | Optional | The unique identifier for the goal. Defined by MX. | getGuid(): ?string | setGuid(?string guid): void |
| `goalTypeName` | [`?string(GoalTypeName)`](../../doc/models/goal-type-name.md) | Optional | The type of goal. Can be `SAVE_AMOUNT` or `PAYOFF`. | getGoalTypeName(): ?string | setGoalTypeName(?string goalTypeName): void |
| `metaTypeName` | `?string` | Optional | The category of the goal. | getMetaTypeName(): ?string | setMetaTypeName(?string metaTypeName): void |
| `name` | `?string` | Optional | The name of the goal. | getName(): ?string | setName(?string name): void |
| `completedAt` | `?string` | Optional | Date and time the `goal` was completed, represented in ISO 8601 format with a timestamp. | getCompletedAt(): ?string | setCompletedAt(?string completedAt): void |
| `hasBeenSpent` | `?bool` | Optional | Determines if the goal has been spent. | getHasBeenSpent(): ?bool | setHasBeenSpent(?bool hasBeenSpent): void |
| `isComplete` | `?bool` | Optional | Determines if the goal is complete. | getIsComplete(): ?bool | setIsComplete(?bool isComplete): void |
| `metadata` | `?string` | Optional | Additional information you stored about the `goal`. | getMetadata(): ?string | setMetadata(?string metadata): void |
| `position` | `?int` | Optional | The priority of the goal in relation to multiple goals. | getPosition(): ?int | setPosition(?int position): void |
| `projectedToCompleteAt` | `?string` | Optional | The date on which the project was completed. | getProjectedToCompleteAt(): ?string | setProjectedToCompleteAt(?string projectedToCompleteAt): void |
| `targetedToCompleteAt` | `?string` | Optional | Date and time the goal is to complete, represented in ISO 8601 format with timestamp. Intended for users to set their own goal completion dates. | getTargetedToCompleteAt(): ?string | setTargetedToCompleteAt(?string targetedToCompleteAt): void |
| `trackTypeName` | [`?string(TrackTypeName)`](../../doc/models/track-type-name.md) | Optional | The track of the `goal`. | getTrackTypeName(): ?string | setTrackTypeName(?string trackTypeName): void |
| `userGuid` | `?string` | Optional | The unique identifier for the the user. Defined by MX. | getUserGuid(): ?string | setUserGuid(?string userGuid): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "account_guid": "ACT-06d7f44b-caae-0f6e-1384-01f52e75dcb1",
  "amount": 4500.0,
  "current_amount": 1500.0,
  "guid": "GOL-524ca5db-a2d5-44f3-b048-16de16059024",
  "goal_type_name": "SAVE_AMOUNT",
  "meta_type_name": "VACATION",
  "name": "Save for Europe",
  "completed_at": "08/15/2025 10:30:00",
  "has_been_spent": false,
  "is_complete": false,
  "metadata": "Additional information",
  "position": 3,
  "projected_to_complete_at": "06/14/2022 16:03:53",
  "targeted_to_complete_at": "2026-12-08 00:00:00.000000",
  "track_type_name": "SAVINGS_TRACK",
  "user_guid": "USR-11141024-90b3-1bce-cac9-c06ced52ab4c",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

