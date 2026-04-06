
# Insight Response

*This model accepts additional fields of type array.*

## Structure

`InsightResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `activeAt` | `?string` | Optional | The date and time when the insight was activated, represented in ISO 8601 format with a timestamp. | getActiveAt(): ?string | setActiveAt(?string activeAt): void |
| `clientGuid` | `?string` | Optional | The unique identifier for the client associated with the insight. Defined by MX. | getClientGuid(): ?string | setClientGuid(?string clientGuid): void |
| `createdAt` | `?string` | Optional | The date and time the insight was created, represented in ISO 8601 format with a timestamp. | getCreatedAt(): ?string | setCreatedAt(?string createdAt): void |
| `ctaClickedAt` | `?string` | Optional | The date and time when a call-to-action was clicked, represented in ISO 8601 format with a timestamp. | getCtaClickedAt(): ?string | setCtaClickedAt(?string ctaClickedAt): void |
| `description` | `?string` | Optional | The human-readable information being delivered to the end user. | getDescription(): ?string | setDescription(?string description): void |
| `guid` | `?string` | Optional | The unique identifier for the `insight`. Defined by MX. | getGuid(): ?string | setGuid(?string guid): void |
| `hasAssociatedAccounts` | `?bool` | Optional | Indicates whether there are accounts associated with the insight. | getHasAssociatedAccounts(): ?bool | setHasAssociatedAccounts(?bool hasAssociatedAccounts): void |
| `hasAssociatedCategories` | `?bool` | Optional | Indicates whether there are categories associated with the insight. | getHasAssociatedCategories(): ?bool | setHasAssociatedCategories(?bool hasAssociatedCategories): void |
| `hasAssociatedMerchants` | `?bool` | Optional | Indicates whether there are merchants associated with the insight. | getHasAssociatedMerchants(): ?bool | setHasAssociatedMerchants(?bool hasAssociatedMerchants): void |
| `hasAssociatedScheduledPayments` | `?bool` | Optional | Indicates whether there are scheduled payments associated with the insight. | getHasAssociatedScheduledPayments(): ?bool | setHasAssociatedScheduledPayments(?bool hasAssociatedScheduledPayments): void |
| `hasAssociatedTransactions` | `?bool` | Optional | Indicates whether there are transactions associated with the insight. | getHasAssociatedTransactions(): ?bool | setHasAssociatedTransactions(?bool hasAssociatedTransactions): void |
| `hasBeenDisplayed` | `?bool` | Optional | Indicates whether the insight has been shown to the end user. | getHasBeenDisplayed(): ?bool | setHasBeenDisplayed(?bool hasBeenDisplayed): void |
| `isDismissed` | `?bool` | Optional | Indicates whether the insight has been dismissed by the user. | getIsDismissed(): ?bool | setIsDismissed(?bool isDismissed): void |
| `microCallToAction` | `?string` | Optional | A short call-to-action text for prompting user engagement. | getMicroCallToAction(): ?string | setMicroCallToAction(?string microCallToAction): void |
| `microDescription` | `?string` | Optional | A shorter version (300 characters or less) of `description`. This is the insight's description we display to the end user in the Micro Widget | getMicroDescription(): ?string | setMicroDescription(?string microDescription): void |
| `microTitle` | `?string` | Optional | A shorter version (60 characters or less) of `title`. This is the insight's title we display to the end user in the Micro Widget. For example, `Price Increase` or `Paycheck Deposit`. | getMicroTitle(): ?string | setMicroTitle(?string microTitle): void |
| `template` | `?string` | Optional | A short label for the type of `insight` being delivered, for example, `SubscriptionPriceIncrease` or `MonthlyCategoryTotal`. | getTemplate(): ?string | setTemplate(?string template): void |
| `title` | `?string` | Optional | The title for the specific `insight`, for example, `Price Increase` or `Paycheck Deposit`. | getTitle(): ?string | setTitle(?string title): void |
| `updatedAt` | `?string` | Optional | The date and time the resource was last updated in ISO 8601 format with a timestamp.<br><br>For categories, this field will always be `null` when `is_default` is `true`. | getUpdatedAt(): ?string | setUpdatedAt(?string updatedAt): void |
| `userGuid` | `?string` | Optional | The unique identifier for the user. Defined by MX. | getUserGuid(): ?string | setUserGuid(?string userGuid): void |
| `userId` | `?string` | Optional | The unique partner-defined identifier for the user. | getUserId(): ?string | setUserId(?string userId): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "active_at": "01/07/2022 12:00:00",
  "client_guid": "CLT-abcd-1234",
  "created_at": "02/13/2025 18:08:00",
  "cta_clicked_at": "01/13/2022 18:13:51",
  "description": "Gold's Gym charged you $36.71 more this month than normal. Did you upgrade your service?",
  "guid": "BET-abcd-1234",
  "has_associated_accounts": false,
  "has_associated_categories": false,
  "has_associated_merchants": false,
  "has_associated_scheduled_payments": false,
  "has_associated_transactions": true,
  "has_been_displayed": true,
  "is_dismissed": false,
  "micro_call_to_action": "Learn more",
  "micro_description": "Netflix charged you $5.00 more this month than normal.",
  "micro_title": "Price Increase",
  "template": "SubscriptionPriceIncrease",
  "title": "Price increase",
  "updated_at": "02/13/2025 18:09:00",
  "user_guid": "USR-fa7537f3-48aa-a683-a02a-b18940482f54",
  "user_id": "u-1234",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

