
# Member Status Response

*This model accepts additional fields of type array.*

## Structure

`MemberStatusResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `aggregatedAt` | `?string` | Optional | The date and time the most recent aggregation-type job was started, given in ISO 8601 format with a time component.<br><br>A job will automatically be started when a member is created or its credentials are updated, unless the `skip_aggregation` parameter is used.<br><br>Jobs can also be started via manual aggregations, background aggregations, API endpoints, or when opening an MX widget.<br><br>A job can be a normal aggregation, or a premium job such as identification, verification, fetching statements, or fetching an extended transaction history.<br><br>If a member is deleted and then re-created with the `skip_aggregation` parameter set to `true` or if it is re-created within the throttle window (typically three hours), the previous value will be returned. | getAggregatedAt(): ?string | setAggregatedAt(?string aggregatedAt): void |
| `challenges` | [`?(ChallengeResponse[])`](../../doc/models/challenge-response.md) | Optional | - | getChallenges(): ?array | setChallenges(?array challenges): void |
| `connectionStatus` | [`?string(ConnectionStatus)`](../../doc/models/connection-status.md) | Optional | The status of a user's connection to an institution. See [Member Connection Status](/api-reference/platform-api/reference/members#member-connection-statuses). | getConnectionStatus(): ?string | setConnectionStatus(?string connectionStatus): void |
| `guid` | `?string` | Optional | The unique identifier for the member. Defined by MX. | getGuid(): ?string | setGuid(?string guid): void |
| `hasProcessedAccountNumbers` | `?bool` | Optional | Indicates whether the member has processed account numbers. | getHasProcessedAccountNumbers(): ?bool | setHasProcessedAccountNumbers(?bool hasProcessedAccountNumbers): void |
| `hasProcessedAccounts` | `?bool` | Optional | Indicates whether the member has processed accounts. | getHasProcessedAccounts(): ?bool | setHasProcessedAccounts(?bool hasProcessedAccounts): void |
| `hasProcessedTransactions` | `?bool` | Optional | Indicates whether the member has processed transactions. | getHasProcessedTransactions(): ?bool | setHasProcessedTransactions(?bool hasProcessedTransactions): void |
| `isAuthenticated` | `?bool` | Optional | - | getIsAuthenticated(): ?bool | setIsAuthenticated(?bool isAuthenticated): void |
| `isBeingAggregated` | `?bool` | Optional | - | getIsBeingAggregated(): ?bool | setIsBeingAggregated(?bool isBeingAggregated): void |
| `successfullyAggregatedAt` | `?string` | Optional | The date and time when the member was last successfully aggregated, represented in ISO 8601 format with a timestamp. | getSuccessfullyAggregatedAt(): ?string | setSuccessfullyAggregatedAt(?string successfullyAggregatedAt): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "aggregated_at": "10/13/2016 18:07:57",
  "connection_status": "CONNECTED",
  "guid": "MBR-7c6f361b-e582-15b6-60c0-358f12466b4b",
  "has_processed_account_numbers": true,
  "has_processed_accounts": true,
  "has_processed_transactions": false,
  "is_authenticated": false,
  "is_being_aggregated": false,
  "successfully_aggregated_at": "10/13/2016 17:57:38",
  "challenges": [
    {
      "field_name": "field_name2",
      "guid": "guid2",
      "image_data": "image_data8",
      "image_options": [
        {
          "data_uri": "data_uri0",
          "guid": "guid6",
          "label": "label2",
          "value": "value4",
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        {
          "data_uri": "data_uri0",
          "guid": "guid6",
          "label": "label2",
          "value": "value4",
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        {
          "data_uri": "data_uri0",
          "guid": "guid6",
          "label": "label2",
          "value": "value4",
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        }
      ],
      "label": "label8",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "field_name": "field_name2",
      "guid": "guid2",
      "image_data": "image_data8",
      "image_options": [
        {
          "data_uri": "data_uri0",
          "guid": "guid6",
          "label": "label2",
          "value": "value4",
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        {
          "data_uri": "data_uri0",
          "guid": "guid6",
          "label": "label2",
          "value": "value4",
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        {
          "data_uri": "data_uri0",
          "guid": "guid6",
          "label": "label2",
          "value": "value4",
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        }
      ],
      "label": "label8",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "field_name": "field_name2",
      "guid": "guid2",
      "image_data": "image_data8",
      "image_options": [
        {
          "data_uri": "data_uri0",
          "guid": "guid6",
          "label": "label2",
          "value": "value4",
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        {
          "data_uri": "data_uri0",
          "guid": "guid6",
          "label": "label2",
          "value": "value4",
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        {
          "data_uri": "data_uri0",
          "guid": "guid6",
          "label": "label2",
          "value": "value4",
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        }
      ],
      "label": "label8",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

