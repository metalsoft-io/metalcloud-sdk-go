# ApiToken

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

## Methods

### NewApiToken

`func NewApiToken(id float32, name string, label string, description NullableString, scope ApiTokenScope, permissions ApiTokenPermissionDocument, createdTimestamp string, regeneratedTimestamp NullableString, expiresTimestamp string, lastUsedTimestamp NullableString, isLegacy bool, status ApiTokenStatus, ) *ApiToken`

NewApiToken instantiates a new ApiToken object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewApiTokenWithDefaults

`func NewApiTokenWithDefaults() *ApiToken`

NewApiTokenWithDefaults instantiates a new ApiToken object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *ApiToken) GetId() float32`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *ApiToken) GetIdOk() (*float32, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *ApiToken) SetId(v float32)`

SetId sets Id field to given value.


### GetName

`func (o *ApiToken) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *ApiToken) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *ApiToken) SetName(v string)`

SetName sets Name field to given value.


### GetLabel

`func (o *ApiToken) GetLabel() string`

GetLabel returns the Label field if non-nil, zero value otherwise.

### GetLabelOk

`func (o *ApiToken) GetLabelOk() (*string, bool)`

GetLabelOk returns a tuple with the Label field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLabel

`func (o *ApiToken) SetLabel(v string)`

SetLabel sets Label field to given value.


### GetDescription

`func (o *ApiToken) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *ApiToken) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *ApiToken) SetDescription(v string)`

SetDescription sets Description field to given value.


### SetDescriptionNil

`func (o *ApiToken) SetDescriptionNil(b bool)`

 SetDescriptionNil sets the value for Description to be an explicit nil

### UnsetDescription
`func (o *ApiToken) UnsetDescription()`

UnsetDescription ensures that no value is present for Description, not even an explicit nil
### GetScope

`func (o *ApiToken) GetScope() ApiTokenScope`

GetScope returns the Scope field if non-nil, zero value otherwise.

### GetScopeOk

`func (o *ApiToken) GetScopeOk() (*ApiTokenScope, bool)`

GetScopeOk returns a tuple with the Scope field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetScope

`func (o *ApiToken) SetScope(v ApiTokenScope)`

SetScope sets Scope field to given value.


### GetPermissions

`func (o *ApiToken) GetPermissions() ApiTokenPermissionDocument`

GetPermissions returns the Permissions field if non-nil, zero value otherwise.

### GetPermissionsOk

`func (o *ApiToken) GetPermissionsOk() (*ApiTokenPermissionDocument, bool)`

GetPermissionsOk returns a tuple with the Permissions field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPermissions

`func (o *ApiToken) SetPermissions(v ApiTokenPermissionDocument)`

SetPermissions sets Permissions field to given value.


### GetCreatedTimestamp

`func (o *ApiToken) GetCreatedTimestamp() string`

GetCreatedTimestamp returns the CreatedTimestamp field if non-nil, zero value otherwise.

### GetCreatedTimestampOk

`func (o *ApiToken) GetCreatedTimestampOk() (*string, bool)`

GetCreatedTimestampOk returns a tuple with the CreatedTimestamp field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedTimestamp

`func (o *ApiToken) SetCreatedTimestamp(v string)`

SetCreatedTimestamp sets CreatedTimestamp field to given value.


### GetRegeneratedTimestamp

`func (o *ApiToken) GetRegeneratedTimestamp() string`

GetRegeneratedTimestamp returns the RegeneratedTimestamp field if non-nil, zero value otherwise.

### GetRegeneratedTimestampOk

`func (o *ApiToken) GetRegeneratedTimestampOk() (*string, bool)`

GetRegeneratedTimestampOk returns a tuple with the RegeneratedTimestamp field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRegeneratedTimestamp

`func (o *ApiToken) SetRegeneratedTimestamp(v string)`

SetRegeneratedTimestamp sets RegeneratedTimestamp field to given value.


### SetRegeneratedTimestampNil

`func (o *ApiToken) SetRegeneratedTimestampNil(b bool)`

 SetRegeneratedTimestampNil sets the value for RegeneratedTimestamp to be an explicit nil

### UnsetRegeneratedTimestamp
`func (o *ApiToken) UnsetRegeneratedTimestamp()`

UnsetRegeneratedTimestamp ensures that no value is present for RegeneratedTimestamp, not even an explicit nil
### GetExpiresTimestamp

`func (o *ApiToken) GetExpiresTimestamp() string`

GetExpiresTimestamp returns the ExpiresTimestamp field if non-nil, zero value otherwise.

### GetExpiresTimestampOk

`func (o *ApiToken) GetExpiresTimestampOk() (*string, bool)`

GetExpiresTimestampOk returns a tuple with the ExpiresTimestamp field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExpiresTimestamp

`func (o *ApiToken) SetExpiresTimestamp(v string)`

SetExpiresTimestamp sets ExpiresTimestamp field to given value.


### GetLastUsedTimestamp

`func (o *ApiToken) GetLastUsedTimestamp() string`

GetLastUsedTimestamp returns the LastUsedTimestamp field if non-nil, zero value otherwise.

### GetLastUsedTimestampOk

`func (o *ApiToken) GetLastUsedTimestampOk() (*string, bool)`

GetLastUsedTimestampOk returns a tuple with the LastUsedTimestamp field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLastUsedTimestamp

`func (o *ApiToken) SetLastUsedTimestamp(v string)`

SetLastUsedTimestamp sets LastUsedTimestamp field to given value.


### SetLastUsedTimestampNil

`func (o *ApiToken) SetLastUsedTimestampNil(b bool)`

 SetLastUsedTimestampNil sets the value for LastUsedTimestamp to be an explicit nil

### UnsetLastUsedTimestamp
`func (o *ApiToken) UnsetLastUsedTimestamp()`

UnsetLastUsedTimestamp ensures that no value is present for LastUsedTimestamp, not even an explicit nil
### GetIsLegacy

`func (o *ApiToken) GetIsLegacy() bool`

GetIsLegacy returns the IsLegacy field if non-nil, zero value otherwise.

### GetIsLegacyOk

`func (o *ApiToken) GetIsLegacyOk() (*bool, bool)`

GetIsLegacyOk returns a tuple with the IsLegacy field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsLegacy

`func (o *ApiToken) SetIsLegacy(v bool)`

SetIsLegacy sets IsLegacy field to given value.


### GetStatus

`func (o *ApiToken) GetStatus() ApiTokenStatus`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *ApiToken) GetStatusOk() (*ApiTokenStatus, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *ApiToken) SetStatus(v ApiTokenStatus)`

SetStatus sets Status field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


