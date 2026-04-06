
# Job Response

*This model accepts additional fields of type array.*

## Structure

`JobResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `createdAt` | `?string` | Optional | The date and time the institution was created, represented in ISO 8601 format with a timestamp. | getCreatedAt(): ?string | setCreatedAt(?string createdAt): void |
| `errorMessage` | `?string` | Optional | If the job returns an error, this field will contain the message of the error. | getErrorMessage(): ?string | setErrorMessage(?string errorMessage): void |
| `errorMessageCode` | `?string` | Optional | Date and time the job finished, represented in ISO 8601 format with timestamp. | getErrorMessageCode(): ?string | setErrorMessageCode(?string errorMessageCode): void |
| `finishedAt` | `?string` | Optional | The date and time the job finished, represented in ISO 8601 format with a timestamp. | getFinishedAt(): ?string | setFinishedAt(?string finishedAt): void |
| `institutionGuid` | `?string` | Optional | Unique identifier for the institution the job is attached to. Defined by MX. | getInstitutionGuid(): ?string | setInstitutionGuid(?string institutionGuid): void |
| `isAuthenticated` | `?bool` | Optional | If the member's credentials have been authenticated, this field will be true. Otherwise, this field will be false. | getIsAuthenticated(): ?bool | setIsAuthenticated(?bool isAuthenticated): void |
| `memberGuid` | `?string` | Optional | Unique identifier for the member the job is attached to. Defined by MX. | getMemberGuid(): ?string | setMemberGuid(?string memberGuid): void |
| `startedAt` | `?string` | Optional | Date and time the job started, represented in ISO 8601 format with timestamp. | getStartedAt(): ?string | setStartedAt(?string startedAt): void |
| `status` | `?int` | Optional | The status of the job. | getStatus(): ?int | setStatus(?int status): void |
| `statusName` | `?array` | Optional | The name of the status. | getStatusName(): ?array | setStatusName(?array statusName): void |
| `updatedAt` | `?string` | Optional | Date and time the job was updated, represented in ISO 8601 format with timestamp. | getUpdatedAt(): ?string | setUpdatedAt(?string updatedAt): void |
| `userGuid` | `?string` | Optional | Unique identifier for the user the job is attached to. Defined by MX. | getUserGuid(): ?string | setUserGuid(?string userGuid): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "created_at": "02/13/2025 18:08:00",
  "finished_at": "06/16/2022 18:42:43",
  "institution_guid": "INS-1572a04c-912b-59bf-5841-332c7dfafaef",
  "is_authenticated": true,
  "member_guid": "MBR-84ca0882-ad6c-4f10-817f-c8c0de7424fa",
  "started_at": "06/16/2022 18:42:30",
  "status": 6,
  "status_name": "COMPLETED",
  "updated_at": "06/16/2022 18:42:43",
  "user_guid": "USR-11141024-90b3-1bce-cac9-c06ced52ab4c",
  "error_message": "error_message6",
  "error_message_code": "error_message_code6",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

