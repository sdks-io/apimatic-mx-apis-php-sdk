# Statements

With Statements, you can retrieve a user's monthly account statements in PDF format. This data can be used for solutions like personal financial management or risk analysis.

```php
$statementsApi = $client->getStatementsApi();
```

## Class Name

`StatementsApi`

## Methods

* [Fetch Statements](../../doc/controllers/statements.md#fetch-statements)
* [List Statements by Member](../../doc/controllers/statements.md#list-statements-by-member)
* [Read Statement by Member](../../doc/controllers/statements.md#read-statement-by-member)
* [Download Statement PDF](../../doc/controllers/statements.md#download-statement-pdf)


# Fetch Statements

Use this endpoint to fetch the statements associated with a particular member.

```php
function fetchStatements(string $acceptVersion, string $memberIdentifier, string $userIdentifier): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `memberIdentifier` | `string` | Template, Required | Use either the member `id` you defined or the MX-defined member `guid`. See [MX-Defined GUIDs vs IDs Defined by You](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |
| `userIdentifier` | `string` | Template, Required | Use either the user `id` you defined or the MX-defined user `guid`. See [MX-Defined GUIDs vs IDs Defined by You​](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`MemberResponseBody`](../../doc/models/member-response-body.md).

## Example Usage

```php
$acceptVersion = 'v20250224';

$memberIdentifier = 'member_identifier8';

$userIdentifier = 'user_identifier6';

$statementsApi = $client->getStatementsApi();
$apiResponse = $statementsApi->fetchStatements(
    $acceptVersion,
    $memberIdentifier,
    $userIdentifier
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'MemberResponseBody:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```


# List Statements by Member

Use this endpoint to get an array of available statements.

```php
function listStatementsByMember(
    string $acceptVersion,
    string $memberGuid,
    string $userGuid,
    ?int $page = null,
    ?int $recordsPerPage = null
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `memberGuid` | `string` | Template, Required | The unique id for a `member`. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `page` | `?int` | Query, Optional | Results are paginated. Specify current page. |
| `recordsPerPage` | `?int` | Query, Optional | This specifies the number of records to be returned on each page. Defaults to `25`. The valid range is from `10` to `1000`. If the value exceeds `1000`, the default value of `25` will be used instead. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`StatementsResponseBody`](../../doc/models/statements-response-body.md).

## Example Usage

```php
$acceptVersion = 'v20250224';

$memberGuid = 'MBR-7c6f361b-e582-15b6-60c0-358f12466b4b';

$userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

$page = 1;

$recordsPerPage = 10;

$statementsApi = $client->getStatementsApi();
$apiResponse = $statementsApi->listStatementsByMember(
    $acceptVersion,
    $memberGuid,
    $userGuid,
    $page,
    $recordsPerPage
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'StatementsResponseBody:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```


# Read Statement by Member

Use this endpoint to read a JSON representation of the statement.

```php
function readStatementByMember(
    string $acceptVersion,
    string $memberGuid,
    string $statementGuid,
    string $userGuid
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `memberGuid` | `string` | Template, Required | The unique id for a `member`. |
| `statementGuid` | `string` | Template, Required | The unique id for a `statement`. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`StatementResponseBody`](../../doc/models/statement-response-body.md).

## Example Usage

```php
$acceptVersion = 'v20250224';

$memberGuid = 'MBR-7c6f361b-e582-15b6-60c0-358f12466b4b';

$statementGuid = 'STA-737a344b-caae-0f6e-1384-01f52e75dcb1';

$userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

$statementsApi = $client->getStatementsApi();
$apiResponse = $statementsApi->readStatementByMember(
    $acceptVersion,
    $memberGuid,
    $statementGuid,
    $userGuid
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'StatementResponseBody:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```


# Download Statement PDF

Use this endpoint to download a specified statement PDF.

```php
function downloadStatementPdf(
    string $acceptVersion,
    string $memberGuid,
    string $statementGuid,
    string $userGuid
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `memberGuid` | `string` | Template, Required | The unique id for a `member`. |
| `statementGuid` | `string` | Template, Required | The unique id for a `statement`. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type `mixed`.

## Example Usage

```php
$acceptVersion = 'v20250224';

$memberGuid = 'MBR-7c6f361b-e582-15b6-60c0-358f12466b4b';

$statementGuid = 'STA-737a344b-caae-0f6e-1384-01f52e75dcb1';

$userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

$statementsApi = $client->getStatementsApi();
$apiResponse = $statementsApi->downloadStatementPdf(
    $acceptVersion,
    $memberGuid,
    $statementGuid,
    $userGuid
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'mixed:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```

