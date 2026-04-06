
# Ach Response

*This model accepts additional fields of type array.*

## Structure

`AchResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `accountGuid` | `?string` | Optional | The unique identifier for an account. Defined by MX. | getAccountGuid(): ?string | setAccountGuid(?string accountGuid): void |
| `accountNumberLastFour` | `?string` | Optional | The last 4 digits of the account number used for the transaction by the Originating Depository Financial Institution (ODFI). | getAccountNumberLastFour(): ?string | setAccountNumberLastFour(?string accountNumberLastFour): void |
| `accountType` | [`?string(AccountType)`](../../doc/models/account-type.md) | Optional | The type of account. Some account types may include subtypes. | getAccountType(): ?string | setAccountType(?string accountType): void |
| `achInitiatedAt` | `?string` | Optional | The date and time when the transaction was initiated by the Originating Depository Financial Institution (ODFI) in ISO 8601 format without timestamp. | getAchInitiatedAt(): ?string | setAchInitiatedAt(?string achInitiatedAt): void |
| `clientGuid` | `?string` | Optional | The unique identifier for the client associated with the insight. Defined by MX. | getClientGuid(): ?string | setClientGuid(?string clientGuid): void |
| `correctedAccountNumber` | `?string` | Optional | The account number correction reported by the RDFI. Populate only if the `resolution_code` is `NOTICE_OF_CHANGE`. | getCorrectedAccountNumber(): ?string | setCorrectedAccountNumber(?string correctedAccountNumber): void |
| `correctedRoutingNumber` | `?string` | Optional | The routing number correction reported by the RDFI. Populated only if the `resolution_code` is `NOTICE_OF_CHANGE`. Must be a valid 9-digit routing number format. | getCorrectedRoutingNumber(): ?string | setCorrectedRoutingNumber(?string correctedRoutingNumber): void |
| `createdAt` | `?string` | Optional | The date and time the ACH return was created, represented in ISO 8601 format with a timestamp. | getCreatedAt(): ?string | setCreatedAt(?string createdAt): void |
| `guid` | `?string` | Optional | The unique identifier for the ACH return record. Defined by MX. | getGuid(): ?string | setGuid(?string guid): void |
| `id` | `?string` | Optional | Client-defined identifier for this specific return submission. Allows you to track and reference your requests. | getId(): ?string | setId(?string id): void |
| `institutionGuid` | `?string` | Optional | The unique identifier for an institution. Defined by MX. | getInstitutionGuid(): ?string | setInstitutionGuid(?string institutionGuid): void |
| `investigationNotes` | `?string` | Optional | Notes added by Product Support during investigation of the ACH return. | getInvestigationNotes(): ?string | setInvestigationNotes(?string investigationNotes): void |
| `memberGuid` | `?string` | Optional | The unique identifier for the member. Defined by MX. | getMemberGuid(): ?string | setMemberGuid(?string memberGuid): void |
| `processingErrors` | `?string` | Optional | Any errors that occurred during processing. | getProcessingErrors(): ?string | setProcessingErrors(?string processingErrors): void |
| `resolutionCode` | `?string` | Optional | A short, machine-readable code that categorizes the type of resolution or reason for the status. See [Resolution Codes](/api-reference/platform-api/reference/ach-return-fields#resolution-codes) for a complete list. | getResolutionCode(): ?string | setResolutionCode(?string resolutionCode): void |
| `resolutionDetail` | `?string` | Optional | A more detailed, human-readable message providing context and next steps related to the `return_status` and `resolution_code`. | getResolutionDetail(): ?string | setResolutionDetail(?string resolutionDetail): void |
| `resolvedStatusAt` | `?string` | Optional | Date and time when the return was marked as resolved. | getResolvedStatusAt(): ?string | setResolvedStatusAt(?string resolvedStatusAt): void |
| `returnCode` | `?string` | Optional | The associated ACH return codes and notice of change codes (for example, R02, R03, R04, R05, R20, NOC). See [Return Codes](/api-reference/platform-api/reference/ach-return-fields#return-codes) for a complete list | getReturnCode(): ?string | setReturnCode(?string returnCode): void |
| `returnNotes` | `?string` | Optional | Notes that you set to inform MX on internal ACH processing. | getReturnNotes(): ?string | setReturnNotes(?string returnNotes): void |
| `returnAccountNumber` | `?string` | Optional | Incorrect account number used in the ACH transaction. | getReturnAccountNumber(): ?string | setReturnAccountNumber(?string returnAccountNumber): void |
| `returnRoutingNumber` | `?string` | Optional | Incorrect routing number used in the ACH transaction. | getReturnRoutingNumber(): ?string | setReturnRoutingNumber(?string returnRoutingNumber): void |
| `returnStatus` | `?string` | Optional | The current processing status of the ACH return. See [Return Status](/api-reference/platform-api/reference/ach-return-fields#return-status) for a complete list of statuses. | getReturnStatus(): ?string | setReturnStatus(?string returnStatus): void |
| `returnedAt` | `?string` | Optional | The date and time when the return was reported by the Receiving Financial Depository Institution (RDFI) in ISO 8601 format without timestamp. | getReturnedAt(): ?string | setReturnedAt(?string returnedAt): void |
| `secCode` | `?string` | Optional | The three-letter SEC code (Standard Entry Class Code) describing how a payment was authorized (for example, `WEB`). See [SEC Codes](/api-reference/platform-api/reference/ach-return-fields#sec-codes) for a complete list. | getSecCode(): ?string | setSecCode(?string secCode): void |
| `startedProcessingAt` | `?string` | Optional | Date and time when MX started processing the return. | getStartedProcessingAt(): ?string | setStartedProcessingAt(?string startedProcessingAt): void |
| `submittedAt` | `?string` | Optional | Date and time when the record was submitted through the API. | getSubmittedAt(): ?string | setSubmittedAt(?string submittedAt): void |
| `transactionAmount` | `?float` | Optional | The amount of the transaction. | getTransactionAmount(): ?float | setTransactionAmount(?float transactionAmount): void |
| `updatedAt` | `?string` | Optional | Date and time when the ACH return record was last updated. | getUpdatedAt(): ?string | setUpdatedAt(?string updatedAt): void |
| `userGuid` | `?string` | Optional | The unique identifier for the user. Defined by MX. | getUserGuid(): ?string | setUserGuid(?string userGuid): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "account_guid": "ACT-06d7f44b-caae-0f6e-1384-01f52e75dcb1",
  "account_number_last_four": "1234",
  "account_type": "CHECKING",
  "ach_initiated_at": "02/13/2025 18:08:00",
  "client_guid": "CLT-abcd-1234",
  "created_at": "02/13/2025 18:08:00",
  "guid": "ACH-d74cb14f-fd0a-449f-991b-e0362a63d9c6",
  "id": "client_ach_return_id_1234",
  "institution_guid": "INS-34r4f44b-cfge-0f6e-3484-21f47e45tfv7",
  "member_guid": "MBR-7c6f361b-e582-15b6-60c0-358f12466b4b",
  "return_code": "R01",
  "return_status": "SUBMITTED",
  "returned_at": "02/13/2025 18:09:00",
  "sec_code": "PPD",
  "transaction_amount": 225.84,
  "updated_at": "null",
  "user_guid": "USR-fa7537f3-48aa-a683-a02a-b18940482f54",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

