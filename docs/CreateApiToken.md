# CreateApiToken

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | **string** | Display name of the token | 
**Label** | Pointer to **string** | Unique (per user) label: a lowercase letter, then lowercase letters, digits and single hyphens, ending with a letter or digit. Derived from the name when omitted; when that label is taken, -2, -3, … is appended. | [optional] 
**Description** | Pointer to **string** | Free-text description of the token | [optional] 
**Scope** | Pointer to [**ApiTokenScope**](ApiTokenScope.md) | account (default) or system; system needs the global_token_write permission | [optional] 
**ExpiresTimestamp** | **time.Time** | ISO-8601 timestamp when the token expires, e.g. 2027-01-01T00:00:00Z; in the future, at most 5 years ahead. A date alone means midnight UTC; a time without an offset is read as UTC. | 
**Permissions** | [**ApiTokenPermissionDocument**](ApiTokenPermissionDocument.md) | What the token may do. The role of the owner must hold every permission listed; an account-scope token may list only custom permissions, a system-scope one built-in permissions too. | 

## Methods

### NewCreateApiToken

`func NewCreateApiToken(name string, expiresTimestamp time.Time, permissions ApiTokenPermissionDocument, ) *CreateApiToken`

NewCreateApiToken instantiates a new CreateApiToken object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewCreateApiTokenWithDefaults

`func NewCreateApiTokenWithDefaults() *CreateApiToken`

NewCreateApiTokenWithDefaults instantiates a new CreateApiToken object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetName

`func (o *CreateApiToken) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *CreateApiToken) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *CreateApiToken) SetName(v string)`

SetName sets Name field to given value.


### GetLabel

`func (o *CreateApiToken) GetLabel() string`

GetLabel returns the Label field if non-nil, zero value otherwise.

### GetLabelOk

`func (o *CreateApiToken) GetLabelOk() (*string, bool)`

GetLabelOk returns a tuple with the Label field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLabel

`func (o *CreateApiToken) SetLabel(v string)`

SetLabel sets Label field to given value.

### HasLabel

`func (o *CreateApiToken) HasLabel() bool`

HasLabel returns a boolean if a field has been set.

### GetDescription

`func (o *CreateApiToken) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *CreateApiToken) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *CreateApiToken) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *CreateApiToken) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### GetScope

`func (o *CreateApiToken) GetScope() ApiTokenScope`

GetScope returns the Scope field if non-nil, zero value otherwise.

### GetScopeOk

`func (o *CreateApiToken) GetScopeOk() (*ApiTokenScope, bool)`

GetScopeOk returns a tuple with the Scope field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetScope

`func (o *CreateApiToken) SetScope(v ApiTokenScope)`

SetScope sets Scope field to given value.

### HasScope

`func (o *CreateApiToken) HasScope() bool`

HasScope returns a boolean if a field has been set.

### GetExpiresTimestamp

`func (o *CreateApiToken) GetExpiresTimestamp() time.Time`

GetExpiresTimestamp returns the ExpiresTimestamp field if non-nil, zero value otherwise.

### GetExpiresTimestampOk

`func (o *CreateApiToken) GetExpiresTimestampOk() (*time.Time, bool)`

GetExpiresTimestampOk returns a tuple with the ExpiresTimestamp field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExpiresTimestamp

`func (o *CreateApiToken) SetExpiresTimestamp(v time.Time)`

SetExpiresTimestamp sets ExpiresTimestamp field to given value.


### GetPermissions

`func (o *CreateApiToken) GetPermissions() ApiTokenPermissionDocument`

GetPermissions returns the Permissions field if non-nil, zero value otherwise.

### GetPermissionsOk

`func (o *CreateApiToken) GetPermissionsOk() (*ApiTokenPermissionDocument, bool)`

GetPermissionsOk returns a tuple with the Permissions field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPermissions

`func (o *CreateApiToken) SetPermissions(v ApiTokenPermissionDocument)`

SetPermissions sets Permissions field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


