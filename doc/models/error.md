
# Error

*This model accepts additional fields of type array.*

## Structure

`Error`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `errorType` | `?string` | Optional | The type of error that occurred. | getErrorType(): ?string | setErrorType(?string errorType): void |
| `errorCode` | `?string` | Optional | The specific error code. | getErrorCode(): ?string | setErrorCode(?string errorCode): void |
| `errorMessage` | `?string` | Optional | A human-readable message describing the error. | getErrorMessage(): ?string | setErrorMessage(?string errorMessage): void |
| `userMessage` | `?string` | Optional | A human-readable message intended for the end user. | getUserMessage(): ?string | setUserMessage(?string userMessage): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "error_type": "MEMBER",
  "error_code": "REQUEST_FAILED",
  "error_message": "There was an error attempting to process your request. The Member was created but we were unable to fulfill the data request.",
  "user_message": "We're having trouble connecting right now. Please try again later.",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

