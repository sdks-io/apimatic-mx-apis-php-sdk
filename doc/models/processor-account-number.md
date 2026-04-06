
# Processor Account Number

*This model accepts additional fields of type array.*

## Structure

`ProcessorAccountNumber`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `accountNumber` | `?int` | Optional | The banking account number associated with a particular account. | getAccountNumber(): ?int | setAccountNumber(?int accountNumber): void |
| `guid` | `?string` | Optional | The unique identifier for the account number. Defined by MX. | getGuid(): ?string | setGuid(?string guid): void |
| `institutionNumber` | `?array` | Optional | The three-digit number identifying a Canadian banking institution. | getInstitutionNumber(): ?array | setInstitutionNumber(?array institutionNumber): void |
| `loanGuarantor` | `?array` | Optional | The guarantor of the student loan. | getLoanGuarantor(): ?array | setLoanGuarantor(?array loanGuarantor): void |
| `loanReferenceNumber` | `?array` | Optional | The reference number for the student loan. | getLoanReferenceNumber(): ?array | setLoanReferenceNumber(?array loanReferenceNumber): void |
| `passedValidation` | `?array` | Optional | Indicates whether the account number has passed validation. | getPassedValidation(): ?array | setPassedValidation(?array passedValidation): void |
| `routingNumber` | `?int` | Optional | The routing number for the `account`. | getRoutingNumber(): ?int | setRoutingNumber(?int routingNumber): void |
| `sequenceNumber` | `?array` | Optional | The sequence number for the account. | getSequenceNumber(): ?array | setSequenceNumber(?array sequenceNumber): void |
| `transitNumber` | `?array` | Optional | The five-digit number identifying the branch of a Canadian financial institution. | getTransitNumber(): ?array | setTransitNumber(?array transitNumber): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "account_number": 6366816006,
  "guid": "ACN-68c0b681-78c2-4731-9b41-d6e8ae2846cf",
  "passed_validation": true,
  "routing_number": 242564563,
  "institution_number": {
    "key1": "val1",
    "key2": "val2"
  },
  "loan_guarantor": {
    "key1": "val1",
    "key2": "val2"
  },
  "loan_reference_number": {
    "key1": "val1",
    "key2": "val2"
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

