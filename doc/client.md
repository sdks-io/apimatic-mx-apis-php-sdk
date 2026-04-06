
# Client Class Documentation

The following parameters are configurable for the API Client:

| Parameter | Type | Description |
|  --- | --- | --- |
| environment | [`Environment`](../README.md#environments) | The API environment. <br> **Default: `Environment.PRODUCTION`** |
| timeout | `int` | Timeout for API calls in seconds.<br>*Default*: `30` |
| enableRetries | `bool` | Whether to enable retries and backoff feature.<br>*Default*: `false` |
| numberOfRetries | `int` | The number of retries to make.<br>*Default*: `0` |
| retryInterval | `float` | The retry time interval between the endpoint calls.<br>*Default*: `1` |
| backOffFactor | `float` | Exponential backoff factor to increase interval between retries.<br>*Default*: `2` |
| maximumRetryWaitTime | `int` | The maximum wait time in seconds for overall retrying requests.<br>*Default*: `0` |
| retryOnTimeout | `bool` | Whether to retry on request timeout.<br>*Default*: `true` |
| httpStatusCodesToRetry | `array` | Http status codes to retry against.<br>*Default*: `408, 413, 429, 500, 502, 503, 504, 521, 522, 524` |
| httpMethodsToRetry | `array` | Http methods to retry against.<br>*Default*: `'GET', 'PUT'` |
| loggingConfiguration | [`LoggingConfigurationBuilder`](../doc/logging-configuration-builder.md) | Represents the logging configurations for API calls |
| proxyConfiguration | [`ProxyConfigurationBuilder`](../doc/proxy-configuration-builder.md) | Represents the proxy configurations for API calls |
| basicAuthCredentials | [`BasicAuthCredentials`](auth/basic-authentication.md) | The Credentials Setter for Basic Authentication |
| bearerAuthCredentials | [`BearerAuthCredentials`](auth/oauth-2-bearer-token.md) | The Credentials Setter for OAuth 2 Bearer token |

The API client can be initialized as follows:

```php
use MxPlatformApiLib\Logging\LoggingConfigurationBuilder;
use MxPlatformApiLib\Logging\RequestLoggingConfigurationBuilder;
use MxPlatformApiLib\Logging\ResponseLoggingConfigurationBuilder;
use Psr\Log\LogLevel;
use MxPlatformApiLib\Environment;
use MxPlatformApiLib\Authentication\BasicAuthCredentialsBuilder;
use MxPlatformApiLib\Authentication\BearerAuthCredentialsBuilder;
use MxPlatformApiLib\MxPlatformApiClientBuilder;

$client = MxPlatformApiClientBuilder::init()
    ->basicAuthCredentials(
        BasicAuthCredentialsBuilder::init(
            'Username',
            'Password'
        )
    )
    ->bearerAuthCredentials(
        BearerAuthCredentialsBuilder::init(
            'AccessToken'
        )
    )
    ->environment(Environment::PRODUCTION)
    ->loggingConfiguration(
        LoggingConfigurationBuilder::init()
            ->level(LogLevel::INFO)
            ->requestConfiguration(RequestLoggingConfigurationBuilder::init()->body(true))
            ->responseConfiguration(ResponseLoggingConfigurationBuilder::init()->headers(true))
    )
    ->build();
```

## MX Platform API Client

The gateway for the SDK. This class acts as a factory for the Apis and also holds the configuration of the SDK.

## Apis

| Name | Description |
|  --- | --- |
| getAccountsApi() | Gets AccountsApi |
| getAchReturnApi() | Gets AchReturnApi |
| getBudgetsApi() | Gets BudgetsApi |
| getCategoriesApi() | Gets CategoriesApi |
| getGoalsApi() | Gets GoalsApi |
| getInsightsApi() | Gets InsightsApi |
| getInstitutionsApi() | Gets InstitutionsApi |
| getInvestmentHoldingsApi() | Gets InvestmentHoldingsApi |
| getMembersApi() | Gets MembersApi |
| getMerchantsApi() | Gets MerchantsApi |
| getMicrodepositsApi() | Gets MicrodepositsApi |
| getMonthlyCashFlowProfileApi() | Gets MonthlyCashFlowProfileApi |
| getNotificationsApi() | Gets NotificationsApi |
| getProcessorTokenApi() | Gets ProcessorTokenApi |
| getRewardsApi() | Gets RewardsApi |
| getSpendingPlanApi() | Gets SpendingPlanApi |
| getStatementsApi() | Gets StatementsApi |
| getTaggingsApi() | Gets TaggingsApi |
| getTagsApi() | Gets TagsApi |
| getTransactionRulesApi() | Gets TransactionRulesApi |
| getTransactionsApi() | Gets TransactionsApi |
| getUsersApi() | Gets UsersApi |
| getVerifiableCredentialsApi() | Gets VerifiableCredentialsApi |
| getWidgetsApi() | Gets WidgetsApi |
| getManagedDataDeprecatedApi() | Gets ManagedDataDeprecatedApi |
| getJobsApi() | Gets JobsApi |

