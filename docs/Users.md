# Users

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**UsersProvider** | [**UsersProvider**](UsersProvider.md) | Enabled authentication provider flags | 
**DefaultUserProvider** | [**UserProviderName**](UserProviderName.md) | Default authentication provider for new users | 
**UserProviders** | [**[]UserProvider**](UserProvider.md) | Per-provider authentication configuration | 
**MaxFailedLoginAttempts** | **int64** | Maximum consecutive failed login attempts before temporary lockout | 
**MaxFailedLoginAttemptsPerIp** | **int64** | Maximum failed login attempts from a single IP address, across all accounts, before that address is temporarily blocked. 0 (the default) disables it. Enable only after TRUSTED_PROXY_HOPS is correct for the deployment: until then every request carries the proxy address, and the limit would block all users at once. 50 is a reasonable value once enabled. | 
**FailedLoginAttemptsTTL** | **int64** | Duration in seconds for the failed login attempt counter to reset | 
**UserCacheTTL** | **int64** | Duration in seconds to cache user data in memory | 
**MaxUserSessionDuration** | **int64** | Maximum session duration in seconds before forced re-authentication | 
**SessionInactivityTimeoutDuration** | **int64** | Idle timeout in seconds after which an inactive session expires | 
**MaxActiveLoginSessions** | **int64** | Maximum number of concurrent active login sessions per user; a login exceeding the limit logs out the oldest session | 
**PasswordRegex** | **string** | Regular expression pattern that passwords must match | 
**PasswordAllowedSpecialCharacters** | **string** | Characters allowed as special characters in passwords | 
**PasswordMinLength** | **int64** | Minimum password length | 
**PasswordMaxLength** | **int64** | Maximum password length | 
**PasswordMinSpecialCharacters** | **int64** | Minimum number of special characters required in passwords | 
**PasswordMinUppercaseCharacters** | **int64** | Minimum number of uppercase characters required in passwords | 
**PasswordMinLowercaseCharacters** | **int64** | Minimum number of lowercase characters required in passwords | 
**PasswordMinDigits** | **int64** | Minimum number of digits required in passwords | 
**PasswordReuseLockoutDuration** | **int64** | Duration in seconds during which a previously used password cannot be reused | 
**PasswordValidityDuration** | **int64** | Duration in seconds after which passwords expire; 0 means passwords never expire | 
**ApiKeyValidityDuration** | **int64** | Duration in seconds after which user API keys expire; 0 means API keys never expire. Can be overridden per account and per user. Accepted range: 0 - 4294967295. | 
**ApiTokenDefaultValidityDuration** | **int64** | Default validity in seconds offered for a new API token. Accepted range: 3600 - 157680000 (5 years). | 
**ApiTokensMaxPerUser** | **int64** | Maximum number of API tokens a user may own. Accepted range: 1 - 100. | 
**ApiTokenOwnerInactivityDuration** | **int64** | Seconds without an owner sign-in after which the owner&#39;s API tokens are paused; 0 turns the rule off. Accepted: 0, or 86400 - 157680000. | 
**ApiTokenExpiryWarningDays** | **int64** | Days before an API token expires at which its owner is warned; 0 turns the warning off. Accepted range: 0 - 90. | 
**ApiTokenNotificationEmails** | **[]string** | Addresses that receive one daily digest of API tokens that are expiring, expired, about to be paused or paused | 
**CookieExpirationBufferDuration** | **int64** | Seconds added to the JWT exp beyond the session expiration to absorb client/server clock skew; kept small because session invalidation is enforced server-side | 
**RequireEmailVerification** | **bool** | Whether a newly created built-in user must verify their email before the account can be used; not enforced while email delivery is disabled | 
**CaptchaEnabled** | **bool** | Whether CAPTCHA verification is required on the login page | 
**CaptchaVerifyUrl** | **string** | CAPTCHA server-side verification endpoint URL | 
**CaptchaVerifyProxy** | Pointer to **string** | Optional forward proxy (e.g. http://proxy:3128) for outbound CAPTCHA verification requests; empty means a direct connection | [optional] 
**CaptchaWidgets** | Pointer to **map[string]interface{}** | CAPTCHA widget configurations keyed by widget identifier | [optional] 

## Methods

### NewUsers

`func NewUsers(usersProvider UsersProvider, defaultUserProvider UserProviderName, userProviders []UserProvider, maxFailedLoginAttempts int64, maxFailedLoginAttemptsPerIp int64, failedLoginAttemptsTTL int64, userCacheTTL int64, maxUserSessionDuration int64, sessionInactivityTimeoutDuration int64, maxActiveLoginSessions int64, passwordRegex string, passwordAllowedSpecialCharacters string, passwordMinLength int64, passwordMaxLength int64, passwordMinSpecialCharacters int64, passwordMinUppercaseCharacters int64, passwordMinLowercaseCharacters int64, passwordMinDigits int64, passwordReuseLockoutDuration int64, passwordValidityDuration int64, apiKeyValidityDuration int64, apiTokenDefaultValidityDuration int64, apiTokensMaxPerUser int64, apiTokenOwnerInactivityDuration int64, apiTokenExpiryWarningDays int64, apiTokenNotificationEmails []string, cookieExpirationBufferDuration int64, requireEmailVerification bool, captchaEnabled bool, captchaVerifyUrl string, ) *Users`

NewUsers instantiates a new Users object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewUsersWithDefaults

`func NewUsersWithDefaults() *Users`

NewUsersWithDefaults instantiates a new Users object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetUsersProvider

`func (o *Users) GetUsersProvider() UsersProvider`

GetUsersProvider returns the UsersProvider field if non-nil, zero value otherwise.

### GetUsersProviderOk

`func (o *Users) GetUsersProviderOk() (*UsersProvider, bool)`

GetUsersProviderOk returns a tuple with the UsersProvider field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUsersProvider

`func (o *Users) SetUsersProvider(v UsersProvider)`

SetUsersProvider sets UsersProvider field to given value.


### GetDefaultUserProvider

`func (o *Users) GetDefaultUserProvider() UserProviderName`

GetDefaultUserProvider returns the DefaultUserProvider field if non-nil, zero value otherwise.

### GetDefaultUserProviderOk

`func (o *Users) GetDefaultUserProviderOk() (*UserProviderName, bool)`

GetDefaultUserProviderOk returns a tuple with the DefaultUserProvider field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDefaultUserProvider

`func (o *Users) SetDefaultUserProvider(v UserProviderName)`

SetDefaultUserProvider sets DefaultUserProvider field to given value.


### GetUserProviders

`func (o *Users) GetUserProviders() []UserProvider`

GetUserProviders returns the UserProviders field if non-nil, zero value otherwise.

### GetUserProvidersOk

`func (o *Users) GetUserProvidersOk() (*[]UserProvider, bool)`

GetUserProvidersOk returns a tuple with the UserProviders field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUserProviders

`func (o *Users) SetUserProviders(v []UserProvider)`

SetUserProviders sets UserProviders field to given value.


### GetMaxFailedLoginAttempts

`func (o *Users) GetMaxFailedLoginAttempts() int64`

GetMaxFailedLoginAttempts returns the MaxFailedLoginAttempts field if non-nil, zero value otherwise.

### GetMaxFailedLoginAttemptsOk

`func (o *Users) GetMaxFailedLoginAttemptsOk() (*int64, bool)`

GetMaxFailedLoginAttemptsOk returns a tuple with the MaxFailedLoginAttempts field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMaxFailedLoginAttempts

`func (o *Users) SetMaxFailedLoginAttempts(v int64)`

SetMaxFailedLoginAttempts sets MaxFailedLoginAttempts field to given value.


### GetMaxFailedLoginAttemptsPerIp

`func (o *Users) GetMaxFailedLoginAttemptsPerIp() int64`

GetMaxFailedLoginAttemptsPerIp returns the MaxFailedLoginAttemptsPerIp field if non-nil, zero value otherwise.

### GetMaxFailedLoginAttemptsPerIpOk

`func (o *Users) GetMaxFailedLoginAttemptsPerIpOk() (*int64, bool)`

GetMaxFailedLoginAttemptsPerIpOk returns a tuple with the MaxFailedLoginAttemptsPerIp field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMaxFailedLoginAttemptsPerIp

`func (o *Users) SetMaxFailedLoginAttemptsPerIp(v int64)`

SetMaxFailedLoginAttemptsPerIp sets MaxFailedLoginAttemptsPerIp field to given value.


### GetFailedLoginAttemptsTTL

`func (o *Users) GetFailedLoginAttemptsTTL() int64`

GetFailedLoginAttemptsTTL returns the FailedLoginAttemptsTTL field if non-nil, zero value otherwise.

### GetFailedLoginAttemptsTTLOk

`func (o *Users) GetFailedLoginAttemptsTTLOk() (*int64, bool)`

GetFailedLoginAttemptsTTLOk returns a tuple with the FailedLoginAttemptsTTL field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFailedLoginAttemptsTTL

`func (o *Users) SetFailedLoginAttemptsTTL(v int64)`

SetFailedLoginAttemptsTTL sets FailedLoginAttemptsTTL field to given value.


### GetUserCacheTTL

`func (o *Users) GetUserCacheTTL() int64`

GetUserCacheTTL returns the UserCacheTTL field if non-nil, zero value otherwise.

### GetUserCacheTTLOk

`func (o *Users) GetUserCacheTTLOk() (*int64, bool)`

GetUserCacheTTLOk returns a tuple with the UserCacheTTL field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUserCacheTTL

`func (o *Users) SetUserCacheTTL(v int64)`

SetUserCacheTTL sets UserCacheTTL field to given value.


### GetMaxUserSessionDuration

`func (o *Users) GetMaxUserSessionDuration() int64`

GetMaxUserSessionDuration returns the MaxUserSessionDuration field if non-nil, zero value otherwise.

### GetMaxUserSessionDurationOk

`func (o *Users) GetMaxUserSessionDurationOk() (*int64, bool)`

GetMaxUserSessionDurationOk returns a tuple with the MaxUserSessionDuration field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMaxUserSessionDuration

`func (o *Users) SetMaxUserSessionDuration(v int64)`

SetMaxUserSessionDuration sets MaxUserSessionDuration field to given value.


### GetSessionInactivityTimeoutDuration

`func (o *Users) GetSessionInactivityTimeoutDuration() int64`

GetSessionInactivityTimeoutDuration returns the SessionInactivityTimeoutDuration field if non-nil, zero value otherwise.

### GetSessionInactivityTimeoutDurationOk

`func (o *Users) GetSessionInactivityTimeoutDurationOk() (*int64, bool)`

GetSessionInactivityTimeoutDurationOk returns a tuple with the SessionInactivityTimeoutDuration field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSessionInactivityTimeoutDuration

`func (o *Users) SetSessionInactivityTimeoutDuration(v int64)`

SetSessionInactivityTimeoutDuration sets SessionInactivityTimeoutDuration field to given value.


### GetMaxActiveLoginSessions

`func (o *Users) GetMaxActiveLoginSessions() int64`

GetMaxActiveLoginSessions returns the MaxActiveLoginSessions field if non-nil, zero value otherwise.

### GetMaxActiveLoginSessionsOk

`func (o *Users) GetMaxActiveLoginSessionsOk() (*int64, bool)`

GetMaxActiveLoginSessionsOk returns a tuple with the MaxActiveLoginSessions field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMaxActiveLoginSessions

`func (o *Users) SetMaxActiveLoginSessions(v int64)`

SetMaxActiveLoginSessions sets MaxActiveLoginSessions field to given value.


### GetPasswordRegex

`func (o *Users) GetPasswordRegex() string`

GetPasswordRegex returns the PasswordRegex field if non-nil, zero value otherwise.

### GetPasswordRegexOk

`func (o *Users) GetPasswordRegexOk() (*string, bool)`

GetPasswordRegexOk returns a tuple with the PasswordRegex field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPasswordRegex

`func (o *Users) SetPasswordRegex(v string)`

SetPasswordRegex sets PasswordRegex field to given value.


### GetPasswordAllowedSpecialCharacters

`func (o *Users) GetPasswordAllowedSpecialCharacters() string`

GetPasswordAllowedSpecialCharacters returns the PasswordAllowedSpecialCharacters field if non-nil, zero value otherwise.

### GetPasswordAllowedSpecialCharactersOk

`func (o *Users) GetPasswordAllowedSpecialCharactersOk() (*string, bool)`

GetPasswordAllowedSpecialCharactersOk returns a tuple with the PasswordAllowedSpecialCharacters field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPasswordAllowedSpecialCharacters

`func (o *Users) SetPasswordAllowedSpecialCharacters(v string)`

SetPasswordAllowedSpecialCharacters sets PasswordAllowedSpecialCharacters field to given value.


### GetPasswordMinLength

`func (o *Users) GetPasswordMinLength() int64`

GetPasswordMinLength returns the PasswordMinLength field if non-nil, zero value otherwise.

### GetPasswordMinLengthOk

`func (o *Users) GetPasswordMinLengthOk() (*int64, bool)`

GetPasswordMinLengthOk returns a tuple with the PasswordMinLength field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPasswordMinLength

`func (o *Users) SetPasswordMinLength(v int64)`

SetPasswordMinLength sets PasswordMinLength field to given value.


### GetPasswordMaxLength

`func (o *Users) GetPasswordMaxLength() int64`

GetPasswordMaxLength returns the PasswordMaxLength field if non-nil, zero value otherwise.

### GetPasswordMaxLengthOk

`func (o *Users) GetPasswordMaxLengthOk() (*int64, bool)`

GetPasswordMaxLengthOk returns a tuple with the PasswordMaxLength field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPasswordMaxLength

`func (o *Users) SetPasswordMaxLength(v int64)`

SetPasswordMaxLength sets PasswordMaxLength field to given value.


### GetPasswordMinSpecialCharacters

`func (o *Users) GetPasswordMinSpecialCharacters() int64`

GetPasswordMinSpecialCharacters returns the PasswordMinSpecialCharacters field if non-nil, zero value otherwise.

### GetPasswordMinSpecialCharactersOk

`func (o *Users) GetPasswordMinSpecialCharactersOk() (*int64, bool)`

GetPasswordMinSpecialCharactersOk returns a tuple with the PasswordMinSpecialCharacters field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPasswordMinSpecialCharacters

`func (o *Users) SetPasswordMinSpecialCharacters(v int64)`

SetPasswordMinSpecialCharacters sets PasswordMinSpecialCharacters field to given value.


### GetPasswordMinUppercaseCharacters

`func (o *Users) GetPasswordMinUppercaseCharacters() int64`

GetPasswordMinUppercaseCharacters returns the PasswordMinUppercaseCharacters field if non-nil, zero value otherwise.

### GetPasswordMinUppercaseCharactersOk

`func (o *Users) GetPasswordMinUppercaseCharactersOk() (*int64, bool)`

GetPasswordMinUppercaseCharactersOk returns a tuple with the PasswordMinUppercaseCharacters field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPasswordMinUppercaseCharacters

`func (o *Users) SetPasswordMinUppercaseCharacters(v int64)`

SetPasswordMinUppercaseCharacters sets PasswordMinUppercaseCharacters field to given value.


### GetPasswordMinLowercaseCharacters

`func (o *Users) GetPasswordMinLowercaseCharacters() int64`

GetPasswordMinLowercaseCharacters returns the PasswordMinLowercaseCharacters field if non-nil, zero value otherwise.

### GetPasswordMinLowercaseCharactersOk

`func (o *Users) GetPasswordMinLowercaseCharactersOk() (*int64, bool)`

GetPasswordMinLowercaseCharactersOk returns a tuple with the PasswordMinLowercaseCharacters field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPasswordMinLowercaseCharacters

`func (o *Users) SetPasswordMinLowercaseCharacters(v int64)`

SetPasswordMinLowercaseCharacters sets PasswordMinLowercaseCharacters field to given value.


### GetPasswordMinDigits

`func (o *Users) GetPasswordMinDigits() int64`

GetPasswordMinDigits returns the PasswordMinDigits field if non-nil, zero value otherwise.

### GetPasswordMinDigitsOk

`func (o *Users) GetPasswordMinDigitsOk() (*int64, bool)`

GetPasswordMinDigitsOk returns a tuple with the PasswordMinDigits field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPasswordMinDigits

`func (o *Users) SetPasswordMinDigits(v int64)`

SetPasswordMinDigits sets PasswordMinDigits field to given value.


### GetPasswordReuseLockoutDuration

`func (o *Users) GetPasswordReuseLockoutDuration() int64`

GetPasswordReuseLockoutDuration returns the PasswordReuseLockoutDuration field if non-nil, zero value otherwise.

### GetPasswordReuseLockoutDurationOk

`func (o *Users) GetPasswordReuseLockoutDurationOk() (*int64, bool)`

GetPasswordReuseLockoutDurationOk returns a tuple with the PasswordReuseLockoutDuration field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPasswordReuseLockoutDuration

`func (o *Users) SetPasswordReuseLockoutDuration(v int64)`

SetPasswordReuseLockoutDuration sets PasswordReuseLockoutDuration field to given value.


### GetPasswordValidityDuration

`func (o *Users) GetPasswordValidityDuration() int64`

GetPasswordValidityDuration returns the PasswordValidityDuration field if non-nil, zero value otherwise.

### GetPasswordValidityDurationOk

`func (o *Users) GetPasswordValidityDurationOk() (*int64, bool)`

GetPasswordValidityDurationOk returns a tuple with the PasswordValidityDuration field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPasswordValidityDuration

`func (o *Users) SetPasswordValidityDuration(v int64)`

SetPasswordValidityDuration sets PasswordValidityDuration field to given value.


### GetApiKeyValidityDuration

`func (o *Users) GetApiKeyValidityDuration() int64`

GetApiKeyValidityDuration returns the ApiKeyValidityDuration field if non-nil, zero value otherwise.

### GetApiKeyValidityDurationOk

`func (o *Users) GetApiKeyValidityDurationOk() (*int64, bool)`

GetApiKeyValidityDurationOk returns a tuple with the ApiKeyValidityDuration field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetApiKeyValidityDuration

`func (o *Users) SetApiKeyValidityDuration(v int64)`

SetApiKeyValidityDuration sets ApiKeyValidityDuration field to given value.


### GetApiTokenDefaultValidityDuration

`func (o *Users) GetApiTokenDefaultValidityDuration() int64`

GetApiTokenDefaultValidityDuration returns the ApiTokenDefaultValidityDuration field if non-nil, zero value otherwise.

### GetApiTokenDefaultValidityDurationOk

`func (o *Users) GetApiTokenDefaultValidityDurationOk() (*int64, bool)`

GetApiTokenDefaultValidityDurationOk returns a tuple with the ApiTokenDefaultValidityDuration field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetApiTokenDefaultValidityDuration

`func (o *Users) SetApiTokenDefaultValidityDuration(v int64)`

SetApiTokenDefaultValidityDuration sets ApiTokenDefaultValidityDuration field to given value.


### GetApiTokensMaxPerUser

`func (o *Users) GetApiTokensMaxPerUser() int64`

GetApiTokensMaxPerUser returns the ApiTokensMaxPerUser field if non-nil, zero value otherwise.

### GetApiTokensMaxPerUserOk

`func (o *Users) GetApiTokensMaxPerUserOk() (*int64, bool)`

GetApiTokensMaxPerUserOk returns a tuple with the ApiTokensMaxPerUser field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetApiTokensMaxPerUser

`func (o *Users) SetApiTokensMaxPerUser(v int64)`

SetApiTokensMaxPerUser sets ApiTokensMaxPerUser field to given value.


### GetApiTokenOwnerInactivityDuration

`func (o *Users) GetApiTokenOwnerInactivityDuration() int64`

GetApiTokenOwnerInactivityDuration returns the ApiTokenOwnerInactivityDuration field if non-nil, zero value otherwise.

### GetApiTokenOwnerInactivityDurationOk

`func (o *Users) GetApiTokenOwnerInactivityDurationOk() (*int64, bool)`

GetApiTokenOwnerInactivityDurationOk returns a tuple with the ApiTokenOwnerInactivityDuration field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetApiTokenOwnerInactivityDuration

`func (o *Users) SetApiTokenOwnerInactivityDuration(v int64)`

SetApiTokenOwnerInactivityDuration sets ApiTokenOwnerInactivityDuration field to given value.


### GetApiTokenExpiryWarningDays

`func (o *Users) GetApiTokenExpiryWarningDays() int64`

GetApiTokenExpiryWarningDays returns the ApiTokenExpiryWarningDays field if non-nil, zero value otherwise.

### GetApiTokenExpiryWarningDaysOk

`func (o *Users) GetApiTokenExpiryWarningDaysOk() (*int64, bool)`

GetApiTokenExpiryWarningDaysOk returns a tuple with the ApiTokenExpiryWarningDays field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetApiTokenExpiryWarningDays

`func (o *Users) SetApiTokenExpiryWarningDays(v int64)`

SetApiTokenExpiryWarningDays sets ApiTokenExpiryWarningDays field to given value.


### GetApiTokenNotificationEmails

`func (o *Users) GetApiTokenNotificationEmails() []string`

GetApiTokenNotificationEmails returns the ApiTokenNotificationEmails field if non-nil, zero value otherwise.

### GetApiTokenNotificationEmailsOk

`func (o *Users) GetApiTokenNotificationEmailsOk() (*[]string, bool)`

GetApiTokenNotificationEmailsOk returns a tuple with the ApiTokenNotificationEmails field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetApiTokenNotificationEmails

`func (o *Users) SetApiTokenNotificationEmails(v []string)`

SetApiTokenNotificationEmails sets ApiTokenNotificationEmails field to given value.


### GetCookieExpirationBufferDuration

`func (o *Users) GetCookieExpirationBufferDuration() int64`

GetCookieExpirationBufferDuration returns the CookieExpirationBufferDuration field if non-nil, zero value otherwise.

### GetCookieExpirationBufferDurationOk

`func (o *Users) GetCookieExpirationBufferDurationOk() (*int64, bool)`

GetCookieExpirationBufferDurationOk returns a tuple with the CookieExpirationBufferDuration field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCookieExpirationBufferDuration

`func (o *Users) SetCookieExpirationBufferDuration(v int64)`

SetCookieExpirationBufferDuration sets CookieExpirationBufferDuration field to given value.


### GetRequireEmailVerification

`func (o *Users) GetRequireEmailVerification() bool`

GetRequireEmailVerification returns the RequireEmailVerification field if non-nil, zero value otherwise.

### GetRequireEmailVerificationOk

`func (o *Users) GetRequireEmailVerificationOk() (*bool, bool)`

GetRequireEmailVerificationOk returns a tuple with the RequireEmailVerification field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRequireEmailVerification

`func (o *Users) SetRequireEmailVerification(v bool)`

SetRequireEmailVerification sets RequireEmailVerification field to given value.


### GetCaptchaEnabled

`func (o *Users) GetCaptchaEnabled() bool`

GetCaptchaEnabled returns the CaptchaEnabled field if non-nil, zero value otherwise.

### GetCaptchaEnabledOk

`func (o *Users) GetCaptchaEnabledOk() (*bool, bool)`

GetCaptchaEnabledOk returns a tuple with the CaptchaEnabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCaptchaEnabled

`func (o *Users) SetCaptchaEnabled(v bool)`

SetCaptchaEnabled sets CaptchaEnabled field to given value.


### GetCaptchaVerifyUrl

`func (o *Users) GetCaptchaVerifyUrl() string`

GetCaptchaVerifyUrl returns the CaptchaVerifyUrl field if non-nil, zero value otherwise.

### GetCaptchaVerifyUrlOk

`func (o *Users) GetCaptchaVerifyUrlOk() (*string, bool)`

GetCaptchaVerifyUrlOk returns a tuple with the CaptchaVerifyUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCaptchaVerifyUrl

`func (o *Users) SetCaptchaVerifyUrl(v string)`

SetCaptchaVerifyUrl sets CaptchaVerifyUrl field to given value.


### GetCaptchaVerifyProxy

`func (o *Users) GetCaptchaVerifyProxy() string`

GetCaptchaVerifyProxy returns the CaptchaVerifyProxy field if non-nil, zero value otherwise.

### GetCaptchaVerifyProxyOk

`func (o *Users) GetCaptchaVerifyProxyOk() (*string, bool)`

GetCaptchaVerifyProxyOk returns a tuple with the CaptchaVerifyProxy field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCaptchaVerifyProxy

`func (o *Users) SetCaptchaVerifyProxy(v string)`

SetCaptchaVerifyProxy sets CaptchaVerifyProxy field to given value.

### HasCaptchaVerifyProxy

`func (o *Users) HasCaptchaVerifyProxy() bool`

HasCaptchaVerifyProxy returns a boolean if a field has been set.

### GetCaptchaWidgets

`func (o *Users) GetCaptchaWidgets() map[string]interface{}`

GetCaptchaWidgets returns the CaptchaWidgets field if non-nil, zero value otherwise.

### GetCaptchaWidgetsOk

`func (o *Users) GetCaptchaWidgetsOk() (*map[string]interface{}, bool)`

GetCaptchaWidgetsOk returns a tuple with the CaptchaWidgets field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCaptchaWidgets

`func (o *Users) SetCaptchaWidgets(v map[string]interface{})`

SetCaptchaWidgets sets CaptchaWidgets field to given value.

### HasCaptchaWidgets

`func (o *Users) HasCaptchaWidgets() bool`

HasCaptchaWidgets returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


