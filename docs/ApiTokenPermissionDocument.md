# ApiTokenPermissionDocument

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Permissions** | **[]string** | Permission labels granted to the token | 
**Policies** | [**[]PolicyEntry**](PolicyEntry.md) | Policy entries granted to the token | 

## Methods

### NewApiTokenPermissionDocument

`func NewApiTokenPermissionDocument(permissions []string, policies []PolicyEntry, ) *ApiTokenPermissionDocument`

NewApiTokenPermissionDocument instantiates a new ApiTokenPermissionDocument object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewApiTokenPermissionDocumentWithDefaults

`func NewApiTokenPermissionDocumentWithDefaults() *ApiTokenPermissionDocument`

NewApiTokenPermissionDocumentWithDefaults instantiates a new ApiTokenPermissionDocument object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetPermissions

`func (o *ApiTokenPermissionDocument) GetPermissions() []string`

GetPermissions returns the Permissions field if non-nil, zero value otherwise.

### GetPermissionsOk

`func (o *ApiTokenPermissionDocument) GetPermissionsOk() (*[]string, bool)`

GetPermissionsOk returns a tuple with the Permissions field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPermissions

`func (o *ApiTokenPermissionDocument) SetPermissions(v []string)`

SetPermissions sets Permissions field to given value.


### GetPolicies

`func (o *ApiTokenPermissionDocument) GetPolicies() []PolicyEntry`

GetPolicies returns the Policies field if non-nil, zero value otherwise.

### GetPoliciesOk

`func (o *ApiTokenPermissionDocument) GetPoliciesOk() (*[]PolicyEntry, bool)`

GetPoliciesOk returns a tuple with the Policies field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPolicies

`func (o *ApiTokenPermissionDocument) SetPolicies(v []PolicyEntry)`

SetPolicies sets Policies field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


