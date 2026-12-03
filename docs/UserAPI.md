# \UserAPI

All URIs are relative to *http://localhost*

Method | HTTP request | Description
------------- | ------------- | -------------
[**ApproveCliLoginRequest**](UserAPI.md#ApproveCliLoginRequest) | **Post** /api/v2/user/cli-login/{userCode}/actions/approve | Approve a CLI sign-in request: the CLI gets a session of the user
[**CreateUserApiToken**](UserAPI.md#CreateUserApiToken) | **Post** /api/v2/user/api-tokens | Create an API token for the user
[**DeleteUserApiToken**](UserAPI.md#DeleteUserApiToken) | **Delete** /api/v2/user/api-tokens/{apiTokenId} | Delete an API token of the user
[**DenyCliLoginRequest**](UserAPI.md#DenyCliLoginRequest) | **Post** /api/v2/user/cli-login/{userCode}/actions/deny | Deny a CLI sign-in request
[**DisableUser2FA**](UserAPI.md#DisableUser2FA) | **Post** /api/v2/user/actions/2fa-disable | Disable 2FA
[**EnableUser2FA**](UserAPI.md#EnableUser2FA) | **Post** /api/v2/user/actions/2fa-enable | Enable 2FA
[**GenerateUser2FASecret**](UserAPI.md#GenerateUser2FASecret) | **Post** /api/v2/user/actions/2fa-generate | Generate 2FA secret
[**GetCliLoginRequest**](UserAPI.md#GetCliLoginRequest) | **Get** /api/v2/user/cli-login/{userCode} | Show a CLI sign-in request to the user who is asked to approve it
[**GetUserApiToken**](UserAPI.md#GetUserApiToken) | **Get** /api/v2/user/api-tokens/{apiTokenId} | Get an API token of the user
[**GetUserApiTokenSettings**](UserAPI.md#GetUserApiTokenSettings) | **Get** /api/v2/user/api-tokens/settings | The API token settings the user needs to create or regenerate a token
[**GetUserPermissions**](UserAPI.md#GetUserPermissions) | **Get** /api/v2/user/permissions | Get the permissions of the logged in user
[**HandleEmailVerify**](UserAPI.md#HandleEmailVerify) | **Get** /api/v2/user/actions/verify-email | Handle user email verify action
[**HandleUserResetPassword**](UserAPI.md#HandleUserResetPassword) | **Get** /api/v2/user/actions/reset-password | Handle user reset password action
[**InitiateEmailChange**](UserAPI.md#InitiateEmailChange) | **Post** /api/v2/user/actions/initiate-email-change | Initiates the user email change
[**InitiatePasswordReset**](UserAPI.md#InitiatePasswordReset) | **Post** /api/v2/user/actions/initiate-password-reset | Initiate reset user password
[**ListUserApiTokens**](UserAPI.md#ListUserApiTokens) | **Get** /api/v2/user/api-tokens | List the API tokens of the user
[**ReauthenticateUser**](UserAPI.md#ReauthenticateUser) | **Post** /api/v2/user/actions/reauthenticate | Prove the identity of the signed-in user again
[**ReauthenticateUserOidc**](UserAPI.md#ReauthenticateUserOidc) | **Get** /api/v2/user/actions/reauthenticate/oidc | Prove the identity of the signed-in OIDC user again
[**ReauthenticateUserSaml**](UserAPI.md#ReauthenticateUserSaml) | **Post** /api/v2/user/actions/reauthenticate/saml | Prove the identity of the signed-in SAML user again
[**RegenerateUserApiToken**](UserAPI.md#RegenerateUserApiToken) | **Post** /api/v2/user/api-tokens/{apiTokenId}/actions/regenerate | Regenerate the value of an API token of the user
[**RegenerateUserJwtSalt**](UserAPI.md#RegenerateUserJwtSalt) | **Post** /api/v2/user/actions/regenerate-jwt-salt | Regenerate user JWT salt. Also logs out all user sessions.
[**UpdateUserPassword**](UserAPI.md#UpdateUserPassword) | **Post** /api/v2/user/actions/change-password | Change user password



## ApproveCliLoginRequest

> ApproveCliLoginRequest(ctx, userCode).Execute()

Approve a CLI sign-in request: the CLI gets a session of the user



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/metalsoft-io/metalcloud-sdk-go"
)

func main() {
	userCode := "userCode_example" // string | The code the CLI shows, XXXX-XXXX

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	r, err := apiClient.UserAPI.ApproveCliLoginRequest(context.Background(), userCode).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `UserAPI.ApproveCliLoginRequest``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**userCode** | **string** | The code the CLI shows, XXXX-XXXX | 

### Other Parameters

Other parameters are passed through a pointer to a apiApproveCliLoginRequestRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

 (empty response body)

### Authorization

[JWT](../README.md#JWT)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## CreateUserApiToken

> ApiTokenCreated CreateUserApiToken(ctx).CreateApiToken(createApiToken).Execute()

Create an API token for the user



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
    "time"
	openapiclient "github.com/metalsoft-io/metalcloud-sdk-go"
)

func main() {
	createApiToken := *openapiclient.NewCreateApiToken("Name_example", time.Now(), *openapiclient.NewApiTokenPermissionDocument([]string{"Permissions_example"}, []openapiclient.PolicyEntry{*openapiclient.NewPolicyEntry([]string{"Subject_example"}, []string{"Action_example"})})) // CreateApiToken | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.UserAPI.CreateUserApiToken(context.Background()).CreateApiToken(createApiToken).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `UserAPI.CreateUserApiToken``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `CreateUserApiToken`: ApiTokenCreated
	fmt.Fprintf(os.Stdout, "Response from `UserAPI.CreateUserApiToken`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateUserApiTokenRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createApiToken** | [**CreateApiToken**](CreateApiToken.md) |  | 

### Return type

[**ApiTokenCreated**](ApiTokenCreated.md)

### Authorization

[JWT](../README.md#JWT)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## DeleteUserApiToken

> DeleteUserApiToken(ctx, apiTokenId).Execute()

Delete an API token of the user

### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/metalsoft-io/metalcloud-sdk-go"
)

func main() {
	apiTokenId := int64(789) // int64 | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	r, err := apiClient.UserAPI.DeleteUserApiToken(context.Background(), apiTokenId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `UserAPI.DeleteUserApiToken``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**apiTokenId** | **int64** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiDeleteUserApiTokenRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

 (empty response body)

### Authorization

[JWT](../README.md#JWT)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## DenyCliLoginRequest

> DenyCliLoginRequest(ctx, userCode).Execute()

Deny a CLI sign-in request

### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/metalsoft-io/metalcloud-sdk-go"
)

func main() {
	userCode := "userCode_example" // string | The code the CLI shows, XXXX-XXXX

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	r, err := apiClient.UserAPI.DenyCliLoginRequest(context.Background(), userCode).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `UserAPI.DenyCliLoginRequest``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**userCode** | **string** | The code the CLI shows, XXXX-XXXX | 

### Other Parameters

Other parameters are passed through a pointer to a apiDenyCliLoginRequestRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

 (empty response body)

### Authorization

[JWT](../README.md#JWT)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## DisableUser2FA

> DisableUser2FA(ctx).IfMatch(ifMatch).Execute()

Disable 2FA

### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/metalsoft-io/metalcloud-sdk-go"
)

func main() {
	ifMatch := "ifMatch_example" // string | Entity tag (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	r, err := apiClient.UserAPI.DisableUser2FA(context.Background()).IfMatch(ifMatch).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `UserAPI.DisableUser2FA``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiDisableUser2FARequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ifMatch** | **string** | Entity tag | 

### Return type

 (empty response body)

### Authorization

[JWT](../README.md#JWT)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## EnableUser2FA

> RecoveryCodes EnableUser2FA(ctx).TwoFactorAuthenticationToken(twoFactorAuthenticationToken).IfMatch(ifMatch).Execute()

Enable 2FA

### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/metalsoft-io/metalcloud-sdk-go"
)

func main() {
	twoFactorAuthenticationToken := *openapiclient.NewTwoFactorAuthenticationToken() // TwoFactorAuthenticationToken | 
	ifMatch := "ifMatch_example" // string | Entity tag (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.UserAPI.EnableUser2FA(context.Background()).TwoFactorAuthenticationToken(twoFactorAuthenticationToken).IfMatch(ifMatch).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `UserAPI.EnableUser2FA``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `EnableUser2FA`: RecoveryCodes
	fmt.Fprintf(os.Stdout, "Response from `UserAPI.EnableUser2FA`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiEnableUser2FARequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **twoFactorAuthenticationToken** | [**TwoFactorAuthenticationToken**](TwoFactorAuthenticationToken.md) |  | 
 **ifMatch** | **string** | Entity tag | 

### Return type

[**RecoveryCodes**](RecoveryCodes.md)

### Authorization

[JWT](../README.md#JWT)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GenerateUser2FASecret

> TwoFactorAuthenticationSecret GenerateUser2FASecret(ctx).Execute()

Generate 2FA secret

### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/metalsoft-io/metalcloud-sdk-go"
)

func main() {

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.UserAPI.GenerateUser2FASecret(context.Background()).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `UserAPI.GenerateUser2FASecret``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GenerateUser2FASecret`: TwoFactorAuthenticationSecret
	fmt.Fprintf(os.Stdout, "Response from `UserAPI.GenerateUser2FASecret`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiGenerateUser2FASecretRequest struct via the builder pattern


### Return type

[**TwoFactorAuthenticationSecret**](TwoFactorAuthenticationSecret.md)

### Authorization

[JWT](../README.md#JWT)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetCliLoginRequest

> CliLoginRequest GetCliLoginRequest(ctx, userCode).Execute()

Show a CLI sign-in request to the user who is asked to approve it



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/metalsoft-io/metalcloud-sdk-go"
)

func main() {
	userCode := "userCode_example" // string | The code the CLI shows, XXXX-XXXX

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.UserAPI.GetCliLoginRequest(context.Background(), userCode).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `UserAPI.GetCliLoginRequest``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetCliLoginRequest`: CliLoginRequest
	fmt.Fprintf(os.Stdout, "Response from `UserAPI.GetCliLoginRequest`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**userCode** | **string** | The code the CLI shows, XXXX-XXXX | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetCliLoginRequestRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**CliLoginRequest**](CliLoginRequest.md)

### Authorization

[JWT](../README.md#JWT)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetUserApiToken

> ApiToken GetUserApiToken(ctx, apiTokenId).Execute()

Get an API token of the user

### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/metalsoft-io/metalcloud-sdk-go"
)

func main() {
	apiTokenId := int64(789) // int64 | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.UserAPI.GetUserApiToken(context.Background(), apiTokenId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `UserAPI.GetUserApiToken``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetUserApiToken`: ApiToken
	fmt.Fprintf(os.Stdout, "Response from `UserAPI.GetUserApiToken`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**apiTokenId** | **int64** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetUserApiTokenRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**ApiToken**](ApiToken.md)

### Authorization

[JWT](../README.md#JWT)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetUserApiTokenSettings

> ApiTokenSettings GetUserApiTokenSettings(ctx).Execute()

The API token settings the user needs to create or regenerate a token



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/metalsoft-io/metalcloud-sdk-go"
)

func main() {

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.UserAPI.GetUserApiTokenSettings(context.Background()).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `UserAPI.GetUserApiTokenSettings``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetUserApiTokenSettings`: ApiTokenSettings
	fmt.Fprintf(os.Stdout, "Response from `UserAPI.GetUserApiTokenSettings`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiGetUserApiTokenSettingsRequest struct via the builder pattern


### Return type

[**ApiTokenSettings**](ApiTokenSettings.md)

### Authorization

[JWT](../README.md#JWT)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetUserPermissions

> UserPermissions GetUserPermissions(ctx).Execute()

Get the permissions of the logged in user

### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/metalsoft-io/metalcloud-sdk-go"
)

func main() {

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.UserAPI.GetUserPermissions(context.Background()).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `UserAPI.GetUserPermissions``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetUserPermissions`: UserPermissions
	fmt.Fprintf(os.Stdout, "Response from `UserAPI.GetUserPermissions`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiGetUserPermissionsRequest struct via the builder pattern


### Return type

[**UserPermissions**](UserPermissions.md)

### Authorization

[apiToken](../README.md#apiToken), [JWT](../README.md#JWT)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## HandleEmailVerify

> HandleEmailVerify(ctx).Token(token).Execute()

Handle user email verify action



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/metalsoft-io/metalcloud-sdk-go"
)

func main() {
	token := "token_example" // string | The encrypted request token.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	r, err := apiClient.UserAPI.HandleEmailVerify(context.Background()).Token(token).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `UserAPI.HandleEmailVerify``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiHandleEmailVerifyRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **token** | **string** | The encrypted request token. | 

### Return type

 (empty response body)

### Authorization

[apiToken](../README.md#apiToken), [JWT](../README.md#JWT)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## HandleUserResetPassword

> HandleUserResetPassword(ctx).Token(token).Execute()

Handle user reset password action



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/metalsoft-io/metalcloud-sdk-go"
)

func main() {
	token := "token_example" // string | The encrypted request token.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	r, err := apiClient.UserAPI.HandleUserResetPassword(context.Background()).Token(token).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `UserAPI.HandleUserResetPassword``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiHandleUserResetPasswordRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **token** | **string** | The encrypted request token. | 

### Return type

 (empty response body)

### Authorization

[apiToken](../README.md#apiToken), [JWT](../README.md#JWT)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## InitiateEmailChange

> User InitiateEmailChange(ctx).ChangeUserEmail(changeUserEmail).Execute()

Initiates the user email change

### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/metalsoft-io/metalcloud-sdk-go"
)

func main() {
	changeUserEmail := *openapiclient.NewChangeUserEmail("Email_example") // ChangeUserEmail | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.UserAPI.InitiateEmailChange(context.Background()).ChangeUserEmail(changeUserEmail).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `UserAPI.InitiateEmailChange``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `InitiateEmailChange`: User
	fmt.Fprintf(os.Stdout, "Response from `UserAPI.InitiateEmailChange`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiInitiateEmailChangeRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **changeUserEmail** | [**ChangeUserEmail**](ChangeUserEmail.md) |  | 

### Return type

[**User**](User.md)

### Authorization

[JWT](../README.md#JWT)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## InitiatePasswordReset

> InitiatePasswordReset(ctx).PasswordReset(passwordReset).Execute()

Initiate reset user password



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/metalsoft-io/metalcloud-sdk-go"
)

func main() {
	passwordReset := *openapiclient.NewPasswordReset("Email_example") // PasswordReset | The password reset request

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	r, err := apiClient.UserAPI.InitiatePasswordReset(context.Background()).PasswordReset(passwordReset).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `UserAPI.InitiatePasswordReset``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiInitiatePasswordResetRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **passwordReset** | [**PasswordReset**](PasswordReset.md) | The password reset request | 

### Return type

 (empty response body)

### Authorization

[apiToken](../README.md#apiToken), [JWT](../README.md#JWT)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListUserApiTokens

> []ApiToken ListUserApiTokens(ctx).Execute()

List the API tokens of the user

### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/metalsoft-io/metalcloud-sdk-go"
)

func main() {

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.UserAPI.ListUserApiTokens(context.Background()).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `UserAPI.ListUserApiTokens``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListUserApiTokens`: []ApiToken
	fmt.Fprintf(os.Stdout, "Response from `UserAPI.ListUserApiTokens`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiListUserApiTokensRequest struct via the builder pattern


### Return type

[**[]ApiToken**](ApiToken.md)

### Authorization

[JWT](../README.md#JWT)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ReauthenticateUser

> ReauthenticateUser(ctx).Reauthenticate(reauthenticate).Execute()

Prove the identity of the signed-in user again



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/metalsoft-io/metalcloud-sdk-go"
)

func main() {
	reauthenticate := *openapiclient.NewReauthenticate() // Reauthenticate | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	r, err := apiClient.UserAPI.ReauthenticateUser(context.Background()).Reauthenticate(reauthenticate).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `UserAPI.ReauthenticateUser``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiReauthenticateUserRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **reauthenticate** | [**Reauthenticate**](Reauthenticate.md) |  | 

### Return type

 (empty response body)

### Authorization

[JWT](../README.md#JWT)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ReauthenticateUserOidc

> ReauthenticateUserOidc(ctx).ReturnTo(returnTo).Execute()

Prove the identity of the signed-in OIDC user again



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/metalsoft-io/metalcloud-sdk-go"
)

func main() {
	returnTo := "returnTo_example" // string | A path on this site, starting with a single \"/\"

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	r, err := apiClient.UserAPI.ReauthenticateUserOidc(context.Background()).ReturnTo(returnTo).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `UserAPI.ReauthenticateUserOidc``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiReauthenticateUserOidcRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **returnTo** | **string** | A path on this site, starting with a single \&quot;/\&quot; | 

### Return type

 (empty response body)

### Authorization

[JWT](../README.md#JWT)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ReauthenticateUserSaml

> ReauthenticateUserSaml(ctx).ReturnTo(returnTo).Execute()

Prove the identity of the signed-in SAML user again



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/metalsoft-io/metalcloud-sdk-go"
)

func main() {
	returnTo := "returnTo_example" // string | A path on this site, starting with a single \"/\"

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	r, err := apiClient.UserAPI.ReauthenticateUserSaml(context.Background()).ReturnTo(returnTo).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `UserAPI.ReauthenticateUserSaml``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiReauthenticateUserSamlRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **returnTo** | **string** | A path on this site, starting with a single \&quot;/\&quot; | 

### Return type

 (empty response body)

### Authorization

[JWT](../README.md#JWT)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## RegenerateUserApiToken

> ApiTokenCreated RegenerateUserApiToken(ctx, apiTokenId).RegenerateApiToken(regenerateApiToken).Execute()

Regenerate the value of an API token of the user



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
    "time"
	openapiclient "github.com/metalsoft-io/metalcloud-sdk-go"
)

func main() {
	apiTokenId := int64(789) // int64 | 
	regenerateApiToken := *openapiclient.NewRegenerateApiToken(time.Now()) // RegenerateApiToken | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.UserAPI.RegenerateUserApiToken(context.Background(), apiTokenId).RegenerateApiToken(regenerateApiToken).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `UserAPI.RegenerateUserApiToken``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `RegenerateUserApiToken`: ApiTokenCreated
	fmt.Fprintf(os.Stdout, "Response from `UserAPI.RegenerateUserApiToken`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**apiTokenId** | **int64** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiRegenerateUserApiTokenRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **regenerateApiToken** | [**RegenerateApiToken**](RegenerateApiToken.md) |  | 

### Return type

[**ApiTokenCreated**](ApiTokenCreated.md)

### Authorization

[JWT](../README.md#JWT)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## RegenerateUserJwtSalt

> User RegenerateUserJwtSalt(ctx).IfMatch(ifMatch).Execute()

Regenerate user JWT salt. Also logs out all user sessions.

### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/metalsoft-io/metalcloud-sdk-go"
)

func main() {
	ifMatch := "ifMatch_example" // string | Entity tag (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.UserAPI.RegenerateUserJwtSalt(context.Background()).IfMatch(ifMatch).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `UserAPI.RegenerateUserJwtSalt``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `RegenerateUserJwtSalt`: User
	fmt.Fprintf(os.Stdout, "Response from `UserAPI.RegenerateUserJwtSalt`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiRegenerateUserJwtSaltRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ifMatch** | **string** | Entity tag | 

### Return type

[**User**](User.md)

### Authorization

[JWT](../README.md#JWT)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## UpdateUserPassword

> User UpdateUserPassword(ctx).UserUpdatePassword(userUpdatePassword).IfMatch(ifMatch).Execute()

Change user password

### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/metalsoft-io/metalcloud-sdk-go"
)

func main() {
	userUpdatePassword := *openapiclient.NewUserUpdatePassword("NewPassword_example") // UserUpdatePassword | 
	ifMatch := "ifMatch_example" // string | Entity tag (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.UserAPI.UpdateUserPassword(context.Background()).UserUpdatePassword(userUpdatePassword).IfMatch(ifMatch).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `UserAPI.UpdateUserPassword``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `UpdateUserPassword`: User
	fmt.Fprintf(os.Stdout, "Response from `UserAPI.UpdateUserPassword`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiUpdateUserPasswordRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **userUpdatePassword** | [**UserUpdatePassword**](UserUpdatePassword.md) |  | 
 **ifMatch** | **string** | Entity tag | 

### Return type

[**User**](User.md)

### Authorization

[JWT](../README.md#JWT)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

