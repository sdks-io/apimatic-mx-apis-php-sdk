# Taggings

Tags and taggings are two resources in the MX Platform API that, when used together, give end users more control over organizing their transactions.

A tag is a custom label that can be applied to a transaction.

After you create a tag, use it for tagging. This means you should actually apply the tag to a particular transaction.

Together, they're a powerful tool for personalization, customization, and money management.

For a guide on creating a tag and then applying it to a specific transaction with a tagging, see [Custom Tags and Taggings](docs.mx.com/products/experience/pfm/integration-guides/personalization/).

```php
$taggingsApi = $client->getTaggingsApi();
```

## Class Name

`TaggingsApi`

## Methods

* [List Taggings](../../doc/controllers/taggings.md#list-taggings)
* [Create Tagging](../../doc/controllers/taggings.md#create-tagging)
* [Delete Tagging](../../doc/controllers/taggings.md#delete-tagging)
* [Read Tagging](../../doc/controllers/taggings.md#read-tagging)
* [Update Tagging](../../doc/controllers/taggings.md#update-tagging)


# List Taggings

Use this endpoint to retrieve a list of all the taggings associated with a specific user.

```php
function listTaggings(
    string $acceptVersion,
    string $userGuid,
    ?int $page = null,
    ?int $recordsPerPage = null
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `page` | `?int` | Query, Optional | Results are paginated. Specify current page. |
| `recordsPerPage` | `?int` | Query, Optional | This specifies the number of records to be returned on each page. Defaults to `25`. The valid range is from `10` to `1000`. If the value exceeds `1000`, the default value of `25` will be used instead. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`TaggingsResponseBody`](../../doc/models/taggings-response-body.md).

## Example Usage

```php
$acceptVersion = 'v20250224';

$userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

$page = 1;

$recordsPerPage = 10;

$taggingsApi = $client->getTaggingsApi();
$apiResponse = $taggingsApi->listTaggings(
    $acceptVersion,
    $userGuid,
    $page,
    $recordsPerPage
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'TaggingsResponseBody:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```


# Create Tagging

Use this endpoint to create a new association between a tag and a particular transaction, according to their unique GUIDs.

```php
function createTagging(string $acceptVersion, string $userGuid, TaggingCreateRequestBody $body): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `body` | [`TaggingCreateRequestBody`](../../doc/models/tagging-create-request-body.md) | Body, Required | Tagging object to be created with required parameters (tag_guid and transaction_guid) |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`TaggingResponseBody`](../../doc/models/tagging-response-body.md).

## Example Usage

```php
$acceptVersion = 'v20250224';

$userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

$body = TaggingCreateRequestBodyBuilder::init()->build();

$taggingsApi = $client->getTaggingsApi();
$apiResponse = $taggingsApi->createTagging(
    $acceptVersion,
    $userGuid,
    $body
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'TaggingResponseBody:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```


# Delete Tagging

Use this endpoint to delete a tagging according to its unique GUID. If successful, the API will respond with an empty body and a status of 204 NO Content.

```php
function deleteTagging(string $acceptVersion, string $taggingGuid, string $userGuid): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `taggingGuid` | `string` | Template, Required | The unique id for a `tagging`. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$acceptVersion = 'v20250224';

$taggingGuid = 'TGN-007f5486-17e1-45fc-8b87-8f03984430fe';

$userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

$taggingsApi = $client->getTaggingsApi();
$apiResponse = $taggingsApi->deleteTagging(
    $acceptVersion,
    $taggingGuid,
    $userGuid
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'void:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```


# Read Tagging

Use this endpoint to read the attributes of a `tagging` according to its unique GUID.

```php
function readTagging(string $acceptVersion, string $taggingGuid, string $userGuid): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `taggingGuid` | `string` | Template, Required | The unique id for a `tagging`. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`TaggingResponseBody`](../../doc/models/tagging-response-body.md).

## Example Usage

```php
$acceptVersion = 'v20250224';

$taggingGuid = 'TGN-007f5486-17e1-45fc-8b87-8f03984430fe';

$userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

$taggingsApi = $client->getTaggingsApi();
$apiResponse = $taggingsApi->readTagging(
    $acceptVersion,
    $taggingGuid,
    $userGuid
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'TaggingResponseBody:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```


# Update Tagging

Use this endpoint to update a tagging.

```php
function updateTagging(
    string $acceptVersion,
    string $taggingGuid,
    string $userGuid,
    TaggingUpdateRequestBody $body
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `taggingGuid` | `string` | Template, Required | The unique id for a `tagging`. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `body` | [`TaggingUpdateRequestBody`](../../doc/models/tagging-update-request-body.md) | Body, Required | Tagging object to be updated with required parameter (tag_guid) |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`TaggingResponseBody`](../../doc/models/tagging-response-body.md).

## Example Usage

```php
$acceptVersion = 'v20250224';

$taggingGuid = 'TGN-007f5486-17e1-45fc-8b87-8f03984430fe';

$userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

$body = TaggingUpdateRequestBodyBuilder::init()->build();

$taggingsApi = $client->getTaggingsApi();
$apiResponse = $taggingsApi->updateTagging(
    $acceptVersion,
    $taggingGuid,
    $userGuid,
    $body
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'TaggingResponseBody:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```

