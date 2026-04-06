
# Member Response with Job Error

*This model accepts additional fields of type array.*

## Structure

`MemberResponseWithJobError`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `aggregatedAt` | `?string` | Optional | The date and time the most recent aggregation-type job was started, given in ISO 8601 format with a time component.<br><br>A job will automatically be started when a member is created or its credentials are updated, unless the `skip_aggregation` parameter is used.<br><br>Jobs can also be started via manual aggregations, background aggregations, API endpoints, or when opening an MX widget.<br><br>A job can be a normal aggregation, or a premium job such as identification, verification, fetching statements, or fetching an extended transaction history.<br><br>If a member is deleted and then re-created with the `skip_aggregation` parameter set to `true` or if it is re-created within the throttle window (typically three hours), the previous value will be returned. | getAggregatedAt(): ?string | setAggregatedAt(?string aggregatedAt): void |
| `backgroundAggregationIsDisabled` | `?bool` | Optional | Indicates whether background aggregation is disabled for the `member`. | getBackgroundAggregationIsDisabled(): ?bool | setBackgroundAggregationIsDisabled(?bool backgroundAggregationIsDisabled): void |
| `connectionStatus` | [`?string(ConnectionStatus)`](../../doc/models/connection-status.md) | Optional | The status of a user's connection to an institution. See [Member Connection Status](/api-reference/platform-api/reference/members#member-connection-statuses). | getConnectionStatus(): ?string | setConnectionStatus(?string connectionStatus): void |
| `connectionStatusMessage` | `?string` | Optional | A human-readable message describing the connection status. See [Member Connection Status](/api-reference/platform-api/reference/members#member-connection-statuses). | getConnectionStatusMessage(): ?string | setConnectionStatusMessage(?string connectionStatusMessage): void |
| `error` | [`?Error`](../../doc/models/error.md) | Optional | - | getError(): ?Error | setError(?Error error): void |
| `guid` | `?string` | Optional | The unique identifier for the member. Defined by MX. | getGuid(): ?string | setGuid(?string guid): void |
| `id` | `?string` | Optional | The unique partner-defined identifier for the member. | getId(): ?string | setId(?string id): void |
| `institutionCode` | `?string` | Optional | The code identifying a financial institution. | getInstitutionCode(): ?string | setInstitutionCode(?string institutionCode): void |
| `institutionGuid` | `?string` | Optional | The unique identifier for the institution. Defined by MX. | getInstitutionGuid(): ?string | setInstitutionGuid(?string institutionGuid): void |
| `isBeingAggregated` | `?bool` | Optional | Indicates whether the member was being aggregated at the time of the request. | getIsBeingAggregated(): ?bool | setIsBeingAggregated(?bool isBeingAggregated): void |
| `isManagedByUser` | `?bool` | Optional | Indicates whether the member is managed by the user or the MX partner. Members created with the managed member feature will have this field set to `false`. | getIsManagedByUser(): ?bool | setIsManagedByUser(?bool isManagedByUser): void |
| `isManual` | `?bool` | Optional | Indicates whether the transaction was manually created or belongs to a manual account. | getIsManual(): ?bool | setIsManual(?bool isManual): void |
| `isOauth` | `?bool` | Optional | Indicates whether the member uses OAuth to authenticate. Defaults to `false`. | getIsOauth(): ?bool | setIsOauth(?bool isOauth): void |
| `metadata` | `?string` | Optional | Additional information you stored about the `member`. | getMetadata(): ?string | setMetadata(?string metadata): void |
| `mostRecentJobDetailCode` | `?int` | Optional | (Deprecated) This field is no longer used and will be removed at a future date. | getMostRecentJobDetailCode(): ?int | setMostRecentJobDetailCode(?int mostRecentJobDetailCode): void |
| `mostRecentJobDetailText` | `?bool` | Optional | (Deprecated) This field is no longer used and will be removed at a future date. | getMostRecentJobDetailText(): ?bool | setMostRecentJobDetailText(?bool mostRecentJobDetailText): void |
| `mostRecentJobGuid` | `?string` | Optional | The unique identifier for the most recent job. Defined by MX. | getMostRecentJobGuid(): ?string | setMostRecentJobGuid(?string mostRecentJobGuid): void |
| `name` | `?string` | Optional | The name of the `member`. | getName(): ?string | setName(?string name): void |
| `needsUpdatedCredentials` | `?bool` | Optional | Internal field used by MX in some circumstances. When set to `true`, MX will not attempt to aggregate the member. It will be set to `false` automatically when the member's credentials are updated. | getNeedsUpdatedCredentials(): ?bool | setNeedsUpdatedCredentials(?bool needsUpdatedCredentials): void |
| `oauthWindowUri` | `?string` | Optional | When connecting a member using OAuth, this field will contain the URL to send the user to in order to authenticate, otherwise it will be blank. | getOauthWindowUri(): ?string | setOauthWindowUri(?string oauthWindowUri): void |
| `successfullyAggregatedAt` | `?string` | Optional | The date and time when the member was last successfully aggregated, represented in ISO 8601 format with a timestamp. | getSuccessfullyAggregatedAt(): ?string | setSuccessfullyAggregatedAt(?string successfullyAggregatedAt): void |
| `useCases` | [`?(string(UseCase)[])`](../../doc/models/use-case.md) | Optional | The use case associated with the member. Valid values are `PFM` and/or `MONEY_MOVEMENT`. Only set this if you've met with MX and have opted in to using this field. | getUseCases(): ?array | setUseCases(?array useCases): void |
| `userGuid` | `?string` | Optional | The unique identifier for the user. Defined by MX. | getUserGuid(): ?string | setUserGuid(?string userGuid): void |
| `userId` | `?string` | Optional | The unique partner-defined identifier for the user. | getUserId(): ?string | setUserId(?string userId): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "aggregated_at": "10/13/2016 18:07:57",
  "background_aggregation_is_disabled": false,
  "connection_status": "CONNECTED",
  "connection_status_message": "Connected to MX Bank",
  "guid": "MBR-7c6f361b-e582-15b6-60c0-358f12466b4b",
  "id": "unique_id",
  "institution_code": "mxbank",
  "institution_guid": "INST-12345678-90ab-cdef-1234-567890abcdef",
  "is_being_aggregated": false,
  "is_managed_by_user": false,
  "is_manual": false,
  "is_oauth": false,
  "metadata": "\\\"credentials_last_refreshed_at\\\": \\\"2015-10-15\\",
  "most_recent_job_guid": "JOB-12345678-90ab-cdef-1234-567890abcdef",
  "name": "MX Bank",
  "needs_updated_credentials": false,
  "oauth_window_uri": "https://mxbank.mx.com/oauth/authorize?client_id=b8OikQ4Ep3NuSUrQ13DdvFuwpNx-qqoAsJDVAQCyLkQ&redirect_uri=https%3A%2F%2Fint-app.moneydesktop.com%2Foauth%2Fredirect_from&response_type=code&scope=openid&state=d745bd4ee6f0f9c184757f574bcc2df2",
  "successfully_aggregated_at": "10/13/2016 17:57:38",
  "use_cases": [
    "PFM"
  ],
  "user_guid": "USR-fa7537f3-48aa-a683-a02a-b18940482f54",
  "user_id": "u-1234",
  "error": {
    "error_type": "error_type2",
    "error_code": "error_code6",
    "error_message": "error_message6",
    "user_message": "user_message2",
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

