# Notifications

You can only use notifications endpoints if you’re using the MX mobile application.

All notifications created through the API will be of notification type `API_NOTIFICATION`, channel `PUSH`, and will not be associated to an entity. No other channels are supported.

The read and list endpoints can return any notification associated with the `user`, including notifications created by MX for other channels besides `PUSH`.

```php
$notificationsApi = $client->getNotificationsApi();
```

## Class Name

`NotificationsApi`

## Methods

* [Create Notification](../../doc/controllers/notifications.md#create-notification)
* [List Notifications](../../doc/controllers/notifications.md#list-notifications)
* [Read Notifications](../../doc/controllers/notifications.md#read-notifications)


# Create Notification

All notifications created through the API will be of notification type `API_NOTIFICATION`, channel `PUSH`, and will not be associated to an entity.  No other channels are supported.  This will only have an effect for clients using an MX mobile application.

```php
function createNotification(string $userGuid, string $acceptVersion, NotificationRequestBody $body): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `body` | [`NotificationRequestBody`](../../doc/models/notification-request-body.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`NotificationResponseBody`](../../doc/models/notification-response-body.md).

## Example Usage

```php
$userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

$acceptVersion = 'v20250224';

$body = NotificationRequestBodyBuilder::init()->build();

$notificationsApi = $client->getNotificationsApi();
$apiResponse = $notificationsApi->createNotification(
    $userGuid,
    $acceptVersion,
    $body
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'NotificationResponseBody:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```


# List Notifications

All notifications for the user can be listed, including notifications created by MX for other channels besides `PUSH`.

```php
function listNotifications(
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

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`NotificationsResponseBody`](../../doc/models/notifications-response-body.md).

## Example Usage

```php
$acceptVersion = 'v20250224';

$userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

$page = 1;

$recordsPerPage = 10;

$notificationsApi = $client->getNotificationsApi();
$apiResponse = $notificationsApi->listNotifications(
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
    echo 'NotificationsResponseBody:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```


# Read Notifications

Can pull up any notification associated with the user, including notifications created by MX for other channels besides `PUSH`.

```php
function readNotifications(string $userGuid, string $notificationGuid, string $acceptVersion): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `notificationGuid` | `string` | Template, Required | The unique identifier for notifications. Defined by MX. |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`NotificationResponseBody`](../../doc/models/notification-response-body.md).

## Example Usage

```php
$userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

$notificationGuid = 'NTF-b53294f5-2356-4782-9f81-ae064c42b40a';

$acceptVersion = 'v20250224';

$notificationsApi = $client->getNotificationsApi();
$apiResponse = $notificationsApi->readNotifications(
    $userGuid,
    $notificationGuid,
    $acceptVersion
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'NotificationResponseBody:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```

