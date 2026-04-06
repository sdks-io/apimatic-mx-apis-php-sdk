
# Category Create Request

*This model accepts additional fields of type array.*

## Structure

`CategoryCreateRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `metadata` | `?string` | Optional | Additional information you can store on the `category`. | getMetadata(): ?string | setMetadata(?string metadata): void |
| `name` | `string` | Required | The name of the category. | getName(): string | setName(string name): void |
| `parentGuid` | `string` | Required | The unique identifier for the parent category. | getParentGuid(): string | setParentGuid(string parentGuid): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "metadata": "some metadata",
  "name": "Online Shopping",
  "parent_guid": "CAT-aad51b46-d6f7-3da5-fd6e-492328b3023f",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

