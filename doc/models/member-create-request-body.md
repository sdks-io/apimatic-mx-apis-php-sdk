
# Member Create Request Body

*This model accepts additional fields of type array.*

## Structure

`MemberCreateRequestBody`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `clientRedirectUrl` | `?string` | Optional | This determines the redirect destination at the end of OAuth when used with `is_mobile_webview: true` or `oauth_referral_source: 'APP'`. | getClientRedirectUrl(): ?string | setClientRedirectUrl(?string clientRedirectUrl): void |
| `dataRequest` | [`?DataRequest`](../../doc/models/data-request.md) | Optional | Contains a products array that specifies the products you want to aggregate. | getDataRequest(): ?DataRequest | setDataRequest(?DataRequest dataRequest): void |
| `enableApp2App` | `?bool` | Optional | This indicates whether OAuth app2app behavior is enabled for institutions that support it. Defaults to `true`. When set to `false`, any `oauth_window_uri` generated will **not** direct the end user to the institution's mobile application. This setting is not persistent. This setting currently only affects Chase institutions. | getEnableApp2App(): ?bool | setEnableApp2App(?bool enableApp2App): void |
| `member` | [`?MemberCreateRequest`](../../doc/models/member-create-request.md) | Optional | - | getMember(): ?MemberCreateRequest | setMember(?MemberCreateRequest member): void |
| `referralSource` | `?string` | Optional | - | getReferralSource(): ?string | setReferralSource(?string referralSource): void |
| `uiMessageWebviewUrlScheme` | `?string` | Optional | A client-defined scheme used in OAuth redirects in WebViews. Defaults to `mx`. | getUiMessageWebviewUrlScheme(): ?string | setUiMessageWebviewUrlScheme(?string uiMessageWebviewUrlScheme): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "client_redirect_url": "https://{yoursite.com}",
  "enable_app2app": false,
  "referral_source": "APP",
  "data_request": {
    "products": [
      "identity_verification"
    ],
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "member": {
    "background_aggregation_is_disabled": false,
    "credentials": [
      {
        "guid": "guid0",
        "value": "value8",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      {
        "guid": "guid0",
        "value": "value8",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      }
    ],
    "id": "id6",
    "institution_code": "institution_code0",
    "is_oauth": false,
    "metadata": "metadata0",
    "use_cases": [
      "MONEY_MOVEMENT"
    ],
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

