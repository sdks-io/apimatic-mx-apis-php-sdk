# Members

Members represent the connection between an end user and a financial institution. This institution may represent your institution or another one from which MX is aggregating data.

For more info, see [Members Overview](docs.mx.com/api-reference/reference/members).

```php
$membersApi = $client->getMembersApi();
```

## Class Name

`MembersApi`

## Methods

* [List Members](../../doc/controllers/members.md#list-members)
* [Create Member](../../doc/controllers/members.md#create-member)
* [Delete Member](../../doc/controllers/members.md#delete-member)
* [Read Member](../../doc/controllers/members.md#read-member)
* [Update Member](../../doc/controllers/members.md#update-member)
* [Aggregate Member](../../doc/controllers/members.md#aggregate-member)
* [Aggregate All Members](../../doc/controllers/members.md#aggregate-all-members)
* [List Member Challenges](../../doc/controllers/members.md#list-member-challenges)
* [Check Balances](../../doc/controllers/members.md#check-balances)
* [List Member Credentials](../../doc/controllers/members.md#list-member-credentials)
* [Identify Member](../../doc/controllers/members.md#identify-member)
* [Resume Aggregation](../../doc/controllers/members.md#resume-aggregation)
* [Read Member Status](../../doc/controllers/members.md#read-member-status)
* [Verify Member](../../doc/controllers/members.md#verify-member)


# List Members

This endpoint returns an array which contains information on every member associated with a specific user.

```php
function listMembers(
    string $acceptVersion,
    string $userIdentifier,
    ?int $page = null,
    ?int $recordsPerPage = null,
    ?string $useCase = null
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userIdentifier` | `string` | Template, Required | Use either the user `id` you defined or the MX-defined user `guid`. See [MX-Defined GUIDs vs IDs Defined by You​](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |
| `page` | `?int` | Query, Optional | Results are paginated. Specify current page. |
| `recordsPerPage` | `?int` | Query, Optional | This specifies the number of records to be returned on each page. Defaults to `25`. The valid range is from `10` to `1000`. If the value exceeds `1000`, the default value of `25` will be used instead. |
| `useCase` | `?string` | Query, Optional | The use case associated with the member. Valid values are `PFM` and `MONEY_MOVEMENT`. For example, you can append either `?use_case=PFM` or `?use_case=MONEY_MOVEMENT`. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`MembersResponseBody`](../../doc/models/members-response-body.md).

## Example Usage

```php
$acceptVersion = 'v20250224';

$userIdentifier = 'user_identifier6';

$page = 1;

$recordsPerPage = 10;

$membersApi = $client->getMembersApi();
$apiResponse = $membersApi->listMembers(
    $acceptVersion,
    $userIdentifier,
    $page,
    $recordsPerPage
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'MembersResponseBody:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```


# Create Member

This endpoint allows you to create a new member using the required parameters `institution_code`, `credentials` (if creating a non-OAuth member), and `data_request.products`. When creating a non-OAuth member, include the correct type of credential required by the financial institution and provided by the user. You can find out which credential type is required with the `/institutions/{institution_code}/credentials` endpoint. Once you successfully create a member, MX will immediately validate the provided credentials and attempt to aggregate data. A status of 200 indicates the member was created successfully, and no aggregation was requested. A status of 201 indicates the member was created, but a product within `data_request` failed to aggregate. A status of 202 indicates the member was successfully created, and standard aggregation (no `data_request`) was requested (does not indicate success or failure).

```php
function createMember(
    string $acceptVersion,
    string $userIdentifier,
    MemberCreateRequestBody $body,
    ?string $xCallbackPayload = null
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userIdentifier` | `string` | Template, Required | Use either the user `id` you defined or the MX-defined user `guid`. See [MX-Defined GUIDs vs IDs Defined by You​](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |
| `body` | [`MemberCreateRequestBody`](../../doc/models/member-create-request-body.md) | Body, Required | Member object to be created |
| `xCallbackPayload` | `?string` | Header, Optional | The base64 encoded string defined in this header will be returned in the [Member](/resources/webhooks/member/) and [Member Data Updated](/resources/webhooks/member/#member-data-updated) webhooks. This allows you to trace user interactions and workflows initiated externally and internally in the MX Platform. Max 1024 characters. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`MemberResponseBody`](../../doc/models/member-response-body.md).

## Example Usage

```php
$acceptVersion = 'v20250224';

$userIdentifier = 'user_identifier6';

$body = MemberCreateRequestBodyBuilder::init()
    ->clientRedirectUrl('https://{yoursite.com}')
    ->enableApp2App(false)
    ->referralSource('APP')
    ->build();

$xCallbackPayload = '813e50bd-4a7e-4517-b6bb-9eef65a68cbd';

$membersApi = $client->getMembersApi();
$apiResponse = $membersApi->createMember(
    $acceptVersion,
    $userIdentifier,
    $body,
    $xCallbackPayload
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


# Delete Member

Accessing this endpoint will permanently delete a member.

```php
function deleteMember(string $acceptVersion, string $memberIdentifier, string $userIdentifier): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `memberIdentifier` | `string` | Template, Required | Use either the member `id` you defined or the MX-defined member `guid`. See [MX-Defined GUIDs vs IDs Defined by You](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |
| `userIdentifier` | `string` | Template, Required | Use either the user `id` you defined or the MX-defined user `guid`. See [MX-Defined GUIDs vs IDs Defined by You​](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$acceptVersion = 'v20250224';

$memberIdentifier = 'member_identifier8';

$userIdentifier = 'user_identifier6';

$membersApi = $client->getMembersApi();
$apiResponse = $membersApi->deleteMember(
    $acceptVersion,
    $memberIdentifier,
    $userIdentifier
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


# Read Member

Use this endpoint to read the attributes of a specific member.

```php
function readMember(string $acceptVersion, string $memberIdentifier, string $userIdentifier): ApiResponse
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

$membersApi = $client->getMembersApi();
$apiResponse = $membersApi->readMember(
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


# Update Member

Use this endpoint to update a members attributes. Only the credentials, id, and metadata parameters can be updated. To get a list of the required credentials for the member, use the list member credentials endpoint.

```php
function updateMember(
    string $acceptVersion,
    string $memberIdentifier,
    string $userIdentifier,
    MemberUpdateRequestBody $body,
    ?string $xCallbackPayload = null
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `memberIdentifier` | `string` | Template, Required | Use either the member `id` you defined or the MX-defined member `guid`. See [MX-Defined GUIDs vs IDs Defined by You](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |
| `userIdentifier` | `string` | Template, Required | Use either the user `id` you defined or the MX-defined user `guid`. See [MX-Defined GUIDs vs IDs Defined by You​](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |
| `body` | [`MemberUpdateRequestBody`](../../doc/models/member-update-request-body.md) | Body, Required | Member object to be updated (While no single parameter is required, the request body can't be empty) |
| `xCallbackPayload` | `?string` | Header, Optional | The base64 encoded string defined in this header will be returned in the [Member](/resources/webhooks/member/) and [Member Data Updated](/resources/webhooks/member/#member-data-updated) webhooks. This allows you to trace user interactions and workflows initiated externally and internally in the MX Platform. Max 1024 characters. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`MemberResponseBody`](../../doc/models/member-response-body.md).

## Example Usage

```php
$acceptVersion = 'v20250224';

$memberIdentifier = 'member_identifier8';

$userIdentifier = 'user_identifier6';

$body = MemberUpdateRequestBodyBuilder::init()->build();

$xCallbackPayload = '813e50bd-4a7e-4517-b6bb-9eef65a68cbd';

$membersApi = $client->getMembersApi();
$apiResponse = $membersApi->updateMember(
    $acceptVersion,
    $memberIdentifier,
    $userIdentifier,
    $body,
    $xCallbackPayload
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


# Aggregate Member

Calling this endpoint initiates an aggregation event for the member. This brings in the latest account and transaction data from the connected institution. If this data has recently been updated, MX may not initiate an aggregation event.

```php
function aggregateMember(
    string $acceptVersion,
    string $memberIdentifier,
    string $userIdentifier,
    ?string $xCallbackPayload = null
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `memberIdentifier` | `string` | Template, Required | Use either the member `id` you defined or the MX-defined member `guid`. See [MX-Defined GUIDs vs IDs Defined by You](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |
| `userIdentifier` | `string` | Template, Required | Use either the user `id` you defined or the MX-defined user `guid`. See [MX-Defined GUIDs vs IDs Defined by You​](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |
| `xCallbackPayload` | `?string` | Header, Optional | The base64 encoded string defined in this header will be returned in the [Member](/resources/webhooks/member/) and [Member Data Updated](/resources/webhooks/member/#member-data-updated) webhooks. This allows you to trace user interactions and workflows initiated externally and internally in the MX Platform. Max 1024 characters. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`MemberResponseBody`](../../doc/models/member-response-body.md).

## Example Usage

```php
$acceptVersion = 'v20250224';

$memberIdentifier = 'member_identifier8';

$userIdentifier = 'user_identifier6';

$xCallbackPayload = '813e50bd-4a7e-4517-b6bb-9eef65a68cbd';

$membersApi = $client->getMembersApi();
$apiResponse = $membersApi->aggregateMember(
    $acceptVersion,
    $memberIdentifier,
    $userIdentifier,
    $xCallbackPayload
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


# Aggregate All Members

This endpoint will kick off a new aggregation job for each member which belongs to the user. If you've set the `use_cases` field when creating the member, then the member's use case must be set to `PFM`, otherwise a 403 will return. The response will include important information about the members' aggregations including the `is_being_aggregated` and `connection_status` fields. Aggregations can take some time to finish; you can use the the read member or list members endpoints to track the status and completion of each individual aggregation as it progresses.

```php
function aggregateAllMembers(string $acceptVersion, string $userIdentifier): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userIdentifier` | `string` | Template, Required | Use either the user `id` you defined or the MX-defined user `guid`. See [MX-Defined GUIDs vs IDs Defined by You​](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`MembersResponseBody`](../../doc/models/members-response-body.md).

## Example Usage

```php
$acceptVersion = 'v20250224';

$userIdentifier = 'user_identifier6';

$membersApi = $client->getMembersApi();
$apiResponse = $membersApi->aggregateAllMembers(
    $acceptVersion,
    $userIdentifier
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'MembersResponseBody:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```


# List Member Challenges

Use this endpoint for information on what multi-factor authentication challenges need to be answered in order to aggregate a member. If the aggregation is not challenged, i.e., the member does not have a connection status of `CHALLENGED`, then code `204 No Content` will be returned. If the aggregation has been challenged, i.e., the member does have a connection status of `CHALLENGED`, then code `200 OK` will be returned - along with the corresponding credentials.

```php
function listMemberChallenges(
    string $acceptVersion,
    string $memberIdentifier,
    string $userIdentifier,
    ?int $page = null,
    ?int $recordsPerPage = null
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `memberIdentifier` | `string` | Template, Required | Use either the member `id` you defined or the MX-defined member `guid`. See [MX-Defined GUIDs vs IDs Defined by You](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |
| `userIdentifier` | `string` | Template, Required | Use either the user `id` you defined or the MX-defined user `guid`. See [MX-Defined GUIDs vs IDs Defined by You​](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |
| `page` | `?int` | Query, Optional | Results are paginated. Specify current page. |
| `recordsPerPage` | `?int` | Query, Optional | This specifies the number of records to be returned on each page. Defaults to `25`. The valid range is from `10` to `1000`. If the value exceeds `1000`, the default value of `25` will be used instead. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`ChallengesResponseBody`](../../doc/models/challenges-response-body.md).

## Example Usage

```php
$acceptVersion = 'v20250224';

$memberIdentifier = 'member_identifier8';

$userIdentifier = 'user_identifier6';

$page = 1;

$recordsPerPage = 10;

$membersApi = $client->getMembersApi();
$apiResponse = $membersApi->listMemberChallenges(
    $acceptVersion,
    $memberIdentifier,
    $userIdentifier,
    $page,
    $recordsPerPage
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'ChallengesResponseBody:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```


# Check Balances

This endpoint operates much like the aggregate member endpoint except that it gathers only account balance information; it does not gather any transaction data.

```php
function checkBalances(string $acceptVersion, string $memberIdentifier, string $userIdentifier): ApiResponse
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

$membersApi = $client->getMembersApi();
$apiResponse = $membersApi->checkBalances(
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


# List Member Credentials

This endpoint returns an array which contains information on every non-MFA credential associated with a specific member.

```php
function listMemberCredentials(
    string $acceptVersion,
    string $memberIdentifier,
    string $userIdentifier,
    ?int $page = null,
    ?int $recordsPerPage = null
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `memberIdentifier` | `string` | Template, Required | Use either the member `id` you defined or the MX-defined member `guid`. See [MX-Defined GUIDs vs IDs Defined by You](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |
| `userIdentifier` | `string` | Template, Required | Use either the user `id` you defined or the MX-defined user `guid`. See [MX-Defined GUIDs vs IDs Defined by You​](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |
| `page` | `?int` | Query, Optional | Results are paginated. Specify current page. |
| `recordsPerPage` | `?int` | Query, Optional | This specifies the number of records to be returned on each page. Defaults to `25`. The valid range is from `10` to `1000`. If the value exceeds `1000`, the default value of `25` will be used instead. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`CredentialsResponseBody`](../../doc/models/credentials-response-body.md).

## Example Usage

```php
$acceptVersion = 'v20250224';

$memberIdentifier = 'member_identifier8';

$userIdentifier = 'user_identifier6';

$page = 1;

$recordsPerPage = 10;

$membersApi = $client->getMembersApi();
$apiResponse = $membersApi->listMemberCredentials(
    $acceptVersion,
    $memberIdentifier,
    $userIdentifier,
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


# Identify Member

The identify endpoint begins an identification process for an already-existing member.

```php
function identifyMember(string $acceptVersion, string $memberIdentifier, string $userIdentifier): ApiResponse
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

$membersApi = $client->getMembersApi();
$apiResponse = $membersApi->identifyMember(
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


# Resume Aggregation

This endpoint answers the challenges needed when a member has been challenged by multi-factor authentication.

```php
function resumeAggregation(
    string $acceptVersion,
    string $memberIdentifier,
    string $userIdentifier,
    MemberResumeRequestBody $body
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `memberIdentifier` | `string` | Template, Required | Use either the member `id` you defined or the MX-defined member `guid`. See [MX-Defined GUIDs vs IDs Defined by You](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |
| `userIdentifier` | `string` | Template, Required | Use either the user `id` you defined or the MX-defined user `guid`. See [MX-Defined GUIDs vs IDs Defined by You​](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |
| `body` | [`MemberResumeRequestBody`](../../doc/models/member-resume-request-body.md) | Body, Required | Member object with MFA challenge answers |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`MemberResponseBody`](../../doc/models/member-response-body.md).

## Example Usage

```php
$acceptVersion = 'v20250224';

$memberIdentifier = 'member_identifier8';

$userIdentifier = 'user_identifier6';

$body = MemberResumeRequestBodyBuilder::init()->build();

$membersApi = $client->getMembersApi();
$apiResponse = $membersApi->resumeAggregation(
    $acceptVersion,
    $memberIdentifier,
    $userIdentifier,
    $body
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


# Read Member Status

This endpoint provides the status of the members most recent aggregation event. The results returned by this endpoint should determine what you do next in order to successfully aggregate a member.

```php
function readMemberStatus(string $acceptVersion, string $memberIdentifier, string $userIdentifier): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `memberIdentifier` | `string` | Template, Required | Use either the member `id` you defined or the MX-defined member `guid`. See [MX-Defined GUIDs vs IDs Defined by You](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |
| `userIdentifier` | `string` | Template, Required | Use either the user `id` you defined or the MX-defined user `guid`. See [MX-Defined GUIDs vs IDs Defined by You​](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`MemberStatusResponseBody`](../../doc/models/member-status-response-body.md).

## Example Usage

```php
$acceptVersion = 'v20250224';

$memberIdentifier = 'member_identifier8';

$userIdentifier = 'user_identifier6';

$membersApi = $client->getMembersApi();
$apiResponse = $membersApi->readMemberStatus(
    $acceptVersion,
    $memberIdentifier,
    $userIdentifier
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'MemberStatusResponseBody:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```


# Verify Member

The verify endpoint begins a verification process for a member.

```php
function verifyMember(
    string $acceptVersion,
    string $memberIdentifier,
    string $userIdentifier,
    ?string $xCallbackPayload = null
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `memberIdentifier` | `string` | Template, Required | Use either the member `id` you defined or the MX-defined member `guid`. See [MX-Defined GUIDs vs IDs Defined by You](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |
| `userIdentifier` | `string` | Template, Required | Use either the user `id` you defined or the MX-defined user `guid`. See [MX-Defined GUIDs vs IDs Defined by You​](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |
| `xCallbackPayload` | `?string` | Header, Optional | The base64 encoded string defined in this header will be returned in the [Member](/resources/webhooks/member/) and [Member Data Updated](/resources/webhooks/member/#member-data-updated) webhooks. This allows you to trace user interactions and workflows initiated externally and internally in the MX Platform. Max 1024 characters. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`MemberResponseBody`](../../doc/models/member-response-body.md).

## Example Usage

```php
$acceptVersion = 'v20250224';

$memberIdentifier = 'member_identifier8';

$userIdentifier = 'user_identifier6';

$xCallbackPayload = '813e50bd-4a7e-4517-b6bb-9eef65a68cbd';

$membersApi = $client->getMembersApi();
$apiResponse = $membersApi->verifyMember(
    $acceptVersion,
    $memberIdentifier,
    $userIdentifier,
    $xCallbackPayload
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

