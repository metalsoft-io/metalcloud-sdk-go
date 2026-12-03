# Oidc

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**IssuerUrl** | **string** | OIDC issuer URL — the discovery document is fetched from &lt;issuerUrl&gt;/.well-known/openid-configuration | 
**ClientId** | **string** | OAuth2/OIDC client identifier registered at the identity provider | 
**ClientSecret** | **string** | OAuth2/OIDC client secret (write-only; never returned by the API) | 
**Scopes** | **string** | Space-separated OAuth2 scopes requested at login | 
**RedirectUrl** | **string** | Redirect URI registered at the identity provider (the gateway OIDC callback URL) | 
**PostLogoutRedirectUrl** | Pointer to **string** | URL the identity provider redirects to after RP-initiated logout | [optional] 
**Prompt** | Pointer to **string** | OIDC prompt parameter sent on login requests (&#39;login&#39; forces re-authentication at the IdP) | [optional] 
**ServiceAccountAudience** | Pointer to **string** | Audience that tokens for service accounts must carry; service-account sign-in is off while unset | [optional] 
**ProfileMapping** | [**OidcProfileMapping**](OidcProfileMapping.md) | Mapping of ID token claims to user profile fields | 
**GroupsMapping** | [**[]GroupMapping**](GroupMapping.md) | Mapping of groups claim values to application roles | 

## Methods

### NewOidc

`func NewOidc(issuerUrl string, clientId string, clientSecret string, scopes string, redirectUrl string, profileMapping OidcProfileMapping, groupsMapping []GroupMapping, ) *Oidc`

NewOidc instantiates a new Oidc object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewOidcWithDefaults

`func NewOidcWithDefaults() *Oidc`

NewOidcWithDefaults instantiates a new Oidc object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetIssuerUrl

`func (o *Oidc) GetIssuerUrl() string`

GetIssuerUrl returns the IssuerUrl field if non-nil, zero value otherwise.

### GetIssuerUrlOk

`func (o *Oidc) GetIssuerUrlOk() (*string, bool)`

GetIssuerUrlOk returns a tuple with the IssuerUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIssuerUrl

`func (o *Oidc) SetIssuerUrl(v string)`

SetIssuerUrl sets IssuerUrl field to given value.


### GetClientId

`func (o *Oidc) GetClientId() string`

GetClientId returns the ClientId field if non-nil, zero value otherwise.

### GetClientIdOk

`func (o *Oidc) GetClientIdOk() (*string, bool)`

GetClientIdOk returns a tuple with the ClientId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClientId

`func (o *Oidc) SetClientId(v string)`

SetClientId sets ClientId field to given value.


### GetClientSecret

`func (o *Oidc) GetClientSecret() string`

GetClientSecret returns the ClientSecret field if non-nil, zero value otherwise.

### GetClientSecretOk

`func (o *Oidc) GetClientSecretOk() (*string, bool)`

GetClientSecretOk returns a tuple with the ClientSecret field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClientSecret

`func (o *Oidc) SetClientSecret(v string)`

SetClientSecret sets ClientSecret field to given value.


### GetScopes

`func (o *Oidc) GetScopes() string`

GetScopes returns the Scopes field if non-nil, zero value otherwise.

### GetScopesOk

`func (o *Oidc) GetScopesOk() (*string, bool)`

GetScopesOk returns a tuple with the Scopes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetScopes

`func (o *Oidc) SetScopes(v string)`

SetScopes sets Scopes field to given value.


### GetRedirectUrl

`func (o *Oidc) GetRedirectUrl() string`

GetRedirectUrl returns the RedirectUrl field if non-nil, zero value otherwise.

### GetRedirectUrlOk

`func (o *Oidc) GetRedirectUrlOk() (*string, bool)`

GetRedirectUrlOk returns a tuple with the RedirectUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRedirectUrl

`func (o *Oidc) SetRedirectUrl(v string)`

SetRedirectUrl sets RedirectUrl field to given value.


### GetPostLogoutRedirectUrl

`func (o *Oidc) GetPostLogoutRedirectUrl() string`

GetPostLogoutRedirectUrl returns the PostLogoutRedirectUrl field if non-nil, zero value otherwise.

### GetPostLogoutRedirectUrlOk

`func (o *Oidc) GetPostLogoutRedirectUrlOk() (*string, bool)`

GetPostLogoutRedirectUrlOk returns a tuple with the PostLogoutRedirectUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPostLogoutRedirectUrl

`func (o *Oidc) SetPostLogoutRedirectUrl(v string)`

SetPostLogoutRedirectUrl sets PostLogoutRedirectUrl field to given value.

### HasPostLogoutRedirectUrl

`func (o *Oidc) HasPostLogoutRedirectUrl() bool`

HasPostLogoutRedirectUrl returns a boolean if a field has been set.

### GetPrompt

`func (o *Oidc) GetPrompt() string`

GetPrompt returns the Prompt field if non-nil, zero value otherwise.

### GetPromptOk

`func (o *Oidc) GetPromptOk() (*string, bool)`

GetPromptOk returns a tuple with the Prompt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPrompt

`func (o *Oidc) SetPrompt(v string)`

SetPrompt sets Prompt field to given value.

### HasPrompt

`func (o *Oidc) HasPrompt() bool`

HasPrompt returns a boolean if a field has been set.

### GetServiceAccountAudience

`func (o *Oidc) GetServiceAccountAudience() string`

GetServiceAccountAudience returns the ServiceAccountAudience field if non-nil, zero value otherwise.

### GetServiceAccountAudienceOk

`func (o *Oidc) GetServiceAccountAudienceOk() (*string, bool)`

GetServiceAccountAudienceOk returns a tuple with the ServiceAccountAudience field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetServiceAccountAudience

`func (o *Oidc) SetServiceAccountAudience(v string)`

SetServiceAccountAudience sets ServiceAccountAudience field to given value.

### HasServiceAccountAudience

`func (o *Oidc) HasServiceAccountAudience() bool`

HasServiceAccountAudience returns a boolean if a field has been set.

### GetProfileMapping

`func (o *Oidc) GetProfileMapping() OidcProfileMapping`

GetProfileMapping returns the ProfileMapping field if non-nil, zero value otherwise.

### GetProfileMappingOk

`func (o *Oidc) GetProfileMappingOk() (*OidcProfileMapping, bool)`

GetProfileMappingOk returns a tuple with the ProfileMapping field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProfileMapping

`func (o *Oidc) SetProfileMapping(v OidcProfileMapping)`

SetProfileMapping sets ProfileMapping field to given value.


### GetGroupsMapping

`func (o *Oidc) GetGroupsMapping() []GroupMapping`

GetGroupsMapping returns the GroupsMapping field if non-nil, zero value otherwise.

### GetGroupsMappingOk

`func (o *Oidc) GetGroupsMappingOk() (*[]GroupMapping, bool)`

GetGroupsMappingOk returns a tuple with the GroupsMapping field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGroupsMapping

`func (o *Oidc) SetGroupsMapping(v []GroupMapping)`

SetGroupsMapping sets GroupsMapping field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


