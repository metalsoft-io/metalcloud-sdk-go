# ApiTokenGrantable

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Account** | [**[]ApiTokenGrantableSubject**](ApiTokenGrantableSubject.md) | For an account-scope token | 
**System** | Pointer to [**[]ApiTokenGrantableSubject**](ApiTokenGrantableSubject.md) | For a system-scope token; present only when the user holds global_token_write | [optional] 
**AccountPermissions** | [**[]ApiTokenGrantablePermission**](ApiTokenGrantablePermission.md) | The permissions an account-scope token may list: the custom permissions the user holds | 
**SystemPermissions** | Pointer to [**[]ApiTokenGrantablePermission**](ApiTokenGrantablePermission.md) | The permissions a system-scope token may list: every permission the user holds; present only when the user holds global_token_write | [optional] 

## Methods

### NewApiTokenGrantable

`func NewApiTokenGrantable(account []ApiTokenGrantableSubject, accountPermissions []ApiTokenGrantablePermission, ) *ApiTokenGrantable`

NewApiTokenGrantable instantiates a new ApiTokenGrantable object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewApiTokenGrantableWithDefaults

`func NewApiTokenGrantableWithDefaults() *ApiTokenGrantable`

NewApiTokenGrantableWithDefaults instantiates a new ApiTokenGrantable object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAccount

`func (o *ApiTokenGrantable) GetAccount() []ApiTokenGrantableSubject`

GetAccount returns the Account field if non-nil, zero value otherwise.

### GetAccountOk

`func (o *ApiTokenGrantable) GetAccountOk() (*[]ApiTokenGrantableSubject, bool)`

GetAccountOk returns a tuple with the Account field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAccount

`func (o *ApiTokenGrantable) SetAccount(v []ApiTokenGrantableSubject)`

SetAccount sets Account field to given value.


### GetSystem

`func (o *ApiTokenGrantable) GetSystem() []ApiTokenGrantableSubject`

GetSystem returns the System field if non-nil, zero value otherwise.

### GetSystemOk

`func (o *ApiTokenGrantable) GetSystemOk() (*[]ApiTokenGrantableSubject, bool)`

GetSystemOk returns a tuple with the System field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSystem

`func (o *ApiTokenGrantable) SetSystem(v []ApiTokenGrantableSubject)`

SetSystem sets System field to given value.

### HasSystem

`func (o *ApiTokenGrantable) HasSystem() bool`

HasSystem returns a boolean if a field has been set.

### GetAccountPermissions

`func (o *ApiTokenGrantable) GetAccountPermissions() []ApiTokenGrantablePermission`

GetAccountPermissions returns the AccountPermissions field if non-nil, zero value otherwise.

### GetAccountPermissionsOk

`func (o *ApiTokenGrantable) GetAccountPermissionsOk() (*[]ApiTokenGrantablePermission, bool)`

GetAccountPermissionsOk returns a tuple with the AccountPermissions field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAccountPermissions

`func (o *ApiTokenGrantable) SetAccountPermissions(v []ApiTokenGrantablePermission)`

SetAccountPermissions sets AccountPermissions field to given value.


### GetSystemPermissions

`func (o *ApiTokenGrantable) GetSystemPermissions() []ApiTokenGrantablePermission`

GetSystemPermissions returns the SystemPermissions field if non-nil, zero value otherwise.

### GetSystemPermissionsOk

`func (o *ApiTokenGrantable) GetSystemPermissionsOk() (*[]ApiTokenGrantablePermission, bool)`

GetSystemPermissionsOk returns a tuple with the SystemPermissions field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSystemPermissions

`func (o *ApiTokenGrantable) SetSystemPermissions(v []ApiTokenGrantablePermission)`

SetSystemPermissions sets SystemPermissions field to given value.

### HasSystemPermissions

`func (o *ApiTokenGrantable) HasSystemPermissions() bool`

HasSystemPermissions returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


