# ApiTokenCreated

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **float32** | API token id | 
**Name** | **string** | Display name of the token | 
**Label** | **string** | Unique (per user) label of the token | 
**Description** | **NullableString** | Free-text description of the token | 
**Scope** | [**ApiTokenScope**](ApiTokenScope.md) | Whether the token acts as the account or the system | 
**Permissions** | [**ApiTokenPermissionDocument**](ApiTokenPermissionDocument.md) | What the token may do | 
**CreatedTimestamp** | **string** | ISO-8601 timestamp (UTC) when the token was created | 
**RegeneratedTimestamp** | **NullableString** | ISO-8601 timestamp (UTC) of the last regeneration, if any | 
**ExpiresTimestamp** | **string** | ISO-8601 timestamp (UTC) when the token expires | 
**LastUsedTimestamp** | **NullableString** | ISO-8601 timestamp (UTC) of the last use the gateway recorded, at most once an hour; null if never used | 
**IsLegacy** | **bool** | Whether the token was migrated from the legacy per-user API key | 
**Status** | [**ApiTokenStatus**](ApiTokenStatus.md) | Current status of the token | 
**Token** | **string** | The token value; shown only in this response | 

## Methods

### NewApiTokenCreated

`func NewApiTokenCreated(id float32, name string, label string, description NullableString, scope ApiTokenScope, permissions ApiTokenPermissionDocument, createdTimestamp string, regeneratedTimestamp NullableString, expiresTimestamp string, lastUsedTimestamp NullableString, isLegacy bool, status ApiTokenStatus, token string, ) *ApiTokenCreated`

NewApiTokenCreated instantiates a new ApiTokenCreated object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewApiTokenCreatedWithDefaults

`func NewApiTokenCreatedWithDefaults() *ApiTokenCreated`

NewApiTokenCreatedWithDefaults instantiates a new ApiTokenCreated object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *ApiTokenCreated) GetId() float32`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *ApiTokenCreated) GetIdOk() (*float32, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *ApiTokenCreated) SetId(v float32)`

SetId sets Id field to given value.


### GetName

`func (o *ApiTokenCreated) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *ApiTokenCreated) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *ApiTokenCreated) SetName(v string)`

SetName sets Name field to given value.


### GetLabel

`func (o *ApiTokenCreated) GetLabel() string`

GetLabel returns the Label field if non-nil, zero value otherwise.

### GetLabelOk

`func (o *ApiTokenCreated) GetLabelOk() (*string, bool)`

GetLabelOk returns a tuple with the Label field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLabel

`func (o *ApiTokenCreated) SetLabel(v string)`

SetLabel sets Label field to given value.


### GetDescription

`func (o *ApiTokenCreated) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *ApiTokenCreated) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *ApiTokenCreated) SetDescription(v string)`

SetDescription sets Description field to given value.


### SetDescriptionNil

`func (o *ApiTokenCreated) SetDescriptionNil(b bool)`

 SetDescriptionNil sets the value for Description to be an explicit nil

### UnsetDescription
`func (o *ApiTokenCreated) UnsetDescription()`

UnsetDescription ensures that no value is present for Description, not even an explicit nil
### GetScope

`func (o *ApiTokenCreated) GetScope() ApiTokenScope`

GetScope returns the Scope field if non-nil, zero value otherwise.

### GetScopeOk

`func (o *ApiTokenCreated) GetScopeOk() (*ApiTokenScope, bool)`

GetScopeOk returns a tuple with the Scope field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetScope

`func (o *ApiTokenCreated) SetScope(v ApiTokenScope)`

SetScope sets Scope field to given value.


### GetPermissions

`func (o *ApiTokenCreated) GetPermissions() ApiTokenPermissionDocument`

GetPermissions returns the Permissions field if non-nil, zero value otherwise.

### GetPermissionsOk

`func (o *ApiTokenCreated) GetPermissionsOk() (*ApiTokenPermissionDocument, bool)`

GetPermissionsOk returns a tuple with the Permissions field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPermissions

`func (o *ApiTokenCreated) SetPermissions(v ApiTokenPermissionDocument)`

SetPermissions sets Permissions field to given value.


### GetCreatedTimestamp

`func (o *ApiTokenCreated) GetCreatedTimestamp() string`

GetCreatedTimestamp returns the CreatedTimestamp field if non-nil, zero value otherwise.

### GetCreatedTimestampOk

`func (o *ApiTokenCreated) GetCreatedTimestampOk() (*string, bool)`

GetCreatedTimestampOk returns a tuple with the CreatedTimestamp field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedTimestamp

`func (o *ApiTokenCreated) SetCreatedTimestamp(v string)`

SetCreatedTimestamp sets CreatedTimestamp field to given value.


### GetRegeneratedTimestamp

`func (o *ApiTokenCreated) GetRegeneratedTimestamp() string`

GetRegeneratedTimestamp returns the RegeneratedTimestamp field if non-nil, zero value otherwise.

### GetRegeneratedTimestampOk

`func (o *ApiTokenCreated) GetRegeneratedTimestampOk() (*string, bool)`

GetRegeneratedTimestampOk returns a tuple with the RegeneratedTimestamp field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRegeneratedTimestamp

`func (o *ApiTokenCreated) SetRegeneratedTimestamp(v string)`

SetRegeneratedTimestamp sets RegeneratedTimestamp field to given value.


### SetRegeneratedTimestampNil

`func (o *ApiTokenCreated) SetRegeneratedTimestampNil(b bool)`

 SetRegeneratedTimestampNil sets the value for RegeneratedTimestamp to be an explicit nil

### UnsetRegeneratedTimestamp
`func (o *ApiTokenCreated) UnsetRegeneratedTimestamp()`

UnsetRegeneratedTimestamp ensures that no value is present for RegeneratedTimestamp, not even an explicit nil
### GetExpiresTimestamp

`func (o *ApiTokenCreated) GetExpiresTimestamp() string`

GetExpiresTimestamp returns the ExpiresTimestamp field if non-nil, zero value otherwise.

### GetExpiresTimestampOk

`func (o *ApiTokenCreated) GetExpiresTimestampOk() (*string, bool)`

GetExpiresTimestampOk returns a tuple with the ExpiresTimestamp field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExpiresTimestamp

`func (o *ApiTokenCreated) SetExpiresTimestamp(v string)`

SetExpiresTimestamp sets ExpiresTimestamp field to given value.


### GetLastUsedTimestamp

`func (o *ApiTokenCreated) GetLastUsedTimestamp() string`

GetLastUsedTimestamp returns the LastUsedTimestamp field if non-nil, zero value otherwise.

### GetLastUsedTimestampOk

`func (o *ApiTokenCreated) GetLastUsedTimestampOk() (*string, bool)`

GetLastUsedTimestampOk returns a tuple with the LastUsedTimestamp field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLastUsedTimestamp

`func (o *ApiTokenCreated) SetLastUsedTimestamp(v string)`

SetLastUsedTimestamp sets LastUsedTimestamp field to given value.


### SetLastUsedTimestampNil

`func (o *ApiTokenCreated) SetLastUsedTimestampNil(b bool)`

 SetLastUsedTimestampNil sets the value for LastUsedTimestamp to be an explicit nil

### UnsetLastUsedTimestamp
`func (o *ApiTokenCreated) UnsetLastUsedTimestamp()`

UnsetLastUsedTimestamp ensures that no value is present for LastUsedTimestamp, not even an explicit nil
### GetIsLegacy

`func (o *ApiTokenCreated) GetIsLegacy() bool`

GetIsLegacy returns the IsLegacy field if non-nil, zero value otherwise.

### GetIsLegacyOk

`func (o *ApiTokenCreated) GetIsLegacyOk() (*bool, bool)`

GetIsLegacyOk returns a tuple with the IsLegacy field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsLegacy

`func (o *ApiTokenCreated) SetIsLegacy(v bool)`

SetIsLegacy sets IsLegacy field to given value.


### GetStatus

`func (o *ApiTokenCreated) GetStatus() ApiTokenStatus`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *ApiTokenCreated) GetStatusOk() (*ApiTokenStatus, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *ApiTokenCreated) SetStatus(v ApiTokenStatus)`

SetStatus sets Status field to given value.


### GetToken

`func (o *ApiTokenCreated) GetToken() string`

GetToken returns the Token field if non-nil, zero value otherwise.

### GetTokenOk

`func (o *ApiTokenCreated) GetTokenOk() (*string, bool)`

GetTokenOk returns a tuple with the Token field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetToken

`func (o *ApiTokenCreated) SetToken(v string)`

SetToken sets Token field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


