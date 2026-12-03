# ApiTokenGrantablePermission

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | **string** | Permission name, as the token document lists it | 
**Label** | **string** | Permission label; the name when the permission catalog lacks it | 
**Description** | Pointer to **string** | What the permission grants | [optional] 

## Methods

### NewApiTokenGrantablePermission

`func NewApiTokenGrantablePermission(name string, label string, ) *ApiTokenGrantablePermission`

NewApiTokenGrantablePermission instantiates a new ApiTokenGrantablePermission object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewApiTokenGrantablePermissionWithDefaults

`func NewApiTokenGrantablePermissionWithDefaults() *ApiTokenGrantablePermission`

NewApiTokenGrantablePermissionWithDefaults instantiates a new ApiTokenGrantablePermission object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetName

`func (o *ApiTokenGrantablePermission) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *ApiTokenGrantablePermission) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *ApiTokenGrantablePermission) SetName(v string)`

SetName sets Name field to given value.


### GetLabel

`func (o *ApiTokenGrantablePermission) GetLabel() string`

GetLabel returns the Label field if non-nil, zero value otherwise.

### GetLabelOk

`func (o *ApiTokenGrantablePermission) GetLabelOk() (*string, bool)`

GetLabelOk returns a tuple with the Label field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLabel

`func (o *ApiTokenGrantablePermission) SetLabel(v string)`

SetLabel sets Label field to given value.


### GetDescription

`func (o *ApiTokenGrantablePermission) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *ApiTokenGrantablePermission) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *ApiTokenGrantablePermission) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *ApiTokenGrantablePermission) HasDescription() bool`

HasDescription returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


