# Institutions

Institutions represent a financial institution.

A single real-world financial institution may have several `institution` objects on the MX platform.

For example, the mortgage division of a financial institution might use a separate system than its everyday banking division, which is different from its credit card division.

For more info, see [Institutions Overview](docs.mx.com/api-reference/reference/institutions).

```php
$institutionsApi = $client->getInstitutionsApi();
```

## Class Name

`InstitutionsApi`

## Methods

* [List Institutions](../../doc/controllers/institutions.md#list-institutions)
* [List Favorite Institutions](../../doc/controllers/institutions.md#list-favorite-institutions)
* [Read Institution](../../doc/controllers/institutions.md#read-institution)
* [List Institution Credentials](../../doc/controllers/institutions.md#list-institution-credentials)


# List Institutions

Lists financial institutions available through the MX platform. This endpoint has been updated in `v20250224` to enhance search and filtering capabilities based on the products supported by each institution.

```php
function listInstitutions(
    string $acceptVersion,
    ?string $name = null,
    ?array $isoCountryCode = null,
    ?int $page = null,
    ?int $recordsPerPage = null,
    ?array $supportedProducts = null
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `name` | `?string` | Query, Optional | This will list only institutions in which the appended string appears. |
| `isoCountryCode` | `?(string[])` | Query, Optional | An array of strings that filters institutions in the widget by the specified country code. Acceptable codes include `US`, `CA`, and `MX` (Mexico). |
| `page` | `?int` | Query, Optional | Results are paginated. Specify current page. |
| `recordsPerPage` | `?int` | Query, Optional | This specifies the number of records to be returned on each page. Defaults to `25`. The valid range is from `10` to `1000`. If the value exceeds `1000`, the default value of `25` will be used instead. |
| `supportedProducts` | [`?(string(SupportedProduct1)[])`](../../doc/models/supported-product-1.md) | Query, Optional | Filters institutions that support specific products. Values may include account_verification, identity_verification, transactions, transaction_history, statements, investments.<br><br>For example, institutions that support account_verification and statements, `?supported_products[]=account_verification&supported_products[]=statements`. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`InstitutionsResponseBody`](../../doc/models/institutions-response-body.md).

## Example Usage

```php
$acceptVersion = 'v20250224';

$name = 'mxbank';

$isoCountryCode = [
    'US',
    'CA'
];

$page = 1;

$recordsPerPage = 10;

$supportedProducts = [
    SupportedProduct1::ACCOUNT_VERIFICATION,
    SupportedProduct1::STATEMENTS
];

$institutionsApi = $client->getInstitutionsApi();
$apiResponse = $institutionsApi->listInstitutions(
    $acceptVersion,
    $name,
    $isoCountryCode,
    $page,
    $recordsPerPage,
    $supportedProducts
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'InstitutionsResponseBody:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```


# List Favorite Institutions

This endpoint returns a paginated list containing institutions that have been set as favorites, sorted by popularity. Please contact MX to set a list of favorites.

```php
function listFavoriteInstitutions(
    ?array $isoCountryCode = null,
    ?int $page = null,
    ?int $recordsPerPage = null
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `isoCountryCode` | `?(string[])` | Query, Optional | An array of strings that filters institutions in the widget by the specified country code. Acceptable codes include `US`, `CA`, and `MX` (Mexico). |
| `page` | `?int` | Query, Optional | Results are paginated. Specify current page. |
| `recordsPerPage` | `?int` | Query, Optional | This specifies the number of records to be returned on each page. Defaults to `25`. The valid range is from `10` to `1000`. If the value exceeds `1000`, the default value of `25` will be used instead. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`InstitutionsResponseBody`](../../doc/models/institutions-response-body.md).

## Example Usage

```php
$isoCountryCode = [
    'US',
    'CA'
];

$page = 1;

$recordsPerPage = 10;

$institutionsApi = $client->getInstitutionsApi();
$apiResponse = $institutionsApi->listFavoriteInstitutions(
    $isoCountryCode,
    $page,
    $recordsPerPage
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'InstitutionsResponseBody:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```


# Read Institution

This endpoint returns information about the institution specified by `institution_code`. The `v20250224` update enhances the granularity of the information provided about the services and products supported by the institution.

```php
function readInstitution(string $acceptVersion, string $institutionCode): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `institutionCode` | `string` | Template, Required | A unique identifier for each institution, defined by MX. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`InstitutionResponseBody`](../../doc/models/institution-response-body.md).

## Example Usage

```php
$acceptVersion = 'v20250224';

$institutionCode = 'mxbank';

$institutionsApi = $client->getInstitutionsApi();
$apiResponse = $institutionsApi->readInstitution(
    $acceptVersion,
    $institutionCode
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'InstitutionResponseBody:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```


# List Institution Credentials

Use this endpoint to see which credentials will be needed to create a member for a specific institution.

Passing an invalid `institution_identifier` returns a `404`.

```php
function listInstitutionCredentials(
    string $acceptVersion,
    string $institutionIdentifier,
    ?int $page = null,
    ?int $recordsPerPage = null
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `institutionIdentifier` | `string` | Template, Required | The identifier for the institution. For this identifier, use either the `institution_code` or the institution `guid`. |
| `page` | `?int` | Query, Optional | Results are paginated. Specify current page. |
| `recordsPerPage` | `?int` | Query, Optional | This specifies the number of records to be returned on each page. Defaults to `25`. The valid range is from `10` to `1000`. If the value exceeds `1000`, the default value of `25` will be used instead. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`CredentialsResponseBody`](../../doc/models/credentials-response-body.md).

## Example Usage

```php
$acceptVersion = 'v20250224';

$institutionIdentifier = 'mxbank';

$page = 1;

$recordsPerPage = 10;

$institutionsApi = $client->getInstitutionsApi();
$apiResponse = $institutionsApi->listInstitutionCredentials(
    $acceptVersion,
    $institutionIdentifier,
    $page,
    $recordsPerPage
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'CredentialsResponseBody:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```

