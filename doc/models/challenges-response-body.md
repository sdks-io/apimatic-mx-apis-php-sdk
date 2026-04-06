
# Challenges Response Body

*This model accepts additional fields of type array.*

## Structure

`ChallengesResponseBody`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `challenges` | [`?(ChallengeResponse[])`](../../doc/models/challenge-response.md) | Optional | - | getChallenges(): ?array | setChallenges(?array challenges): void |
| `pagination` | [`?PaginationResponse`](../../doc/models/pagination-response.md) | Optional | - | getPagination(): ?PaginationResponse | setPagination(?PaginationResponse pagination): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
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
  "pagination": {
    "current_page": 76,
    "per_page": 54,
    "total_entries": 184,
    "total_pages": 88,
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

