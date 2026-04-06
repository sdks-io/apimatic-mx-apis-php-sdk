
# Category Update Request

*This model accepts additional fields of type array.*

## Structure

`CategoryUpdateRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `metadata` | `?string` | Optional | Additional information you can store on the `category`. | getMetadata(): ?string | setMetadata(?string metadata): void |
| `name` | `?string` | Optional | The name of the category. | getName(): ?string | setName(?string name): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "metadata": "some metadata",
  "name": "Web shopping",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

