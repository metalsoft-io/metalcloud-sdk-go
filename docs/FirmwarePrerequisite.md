# FirmwarePrerequisite

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Platform** | Pointer to **string** | Server platform the prerequisite applies to (server vendor and model, e.g. \&quot;NVIDIA DGXH100\&quot;); omitted means every platform. Versions of host components are only comparable within a platform. | [optional] 
**ComponentClass** | [**ServerComponentClass**](ServerComponentClass.md) | Class of the server component that must be at the minimum version | 
**ComponentModel** | Pointer to **string** | Narrows the prerequisite to components of this model | [optional] 
**ComponentName** | Pointer to **string** | Narrows the prerequisite to components with this name (same name match as baseline requirements) | [optional] 
**MinimumVersion** | **string** | Minimum installed version | 

## Methods

### NewFirmwarePrerequisite

`func NewFirmwarePrerequisite(componentClass ServerComponentClass, minimumVersion string, ) *FirmwarePrerequisite`

NewFirmwarePrerequisite instantiates a new FirmwarePrerequisite object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewFirmwarePrerequisiteWithDefaults

`func NewFirmwarePrerequisiteWithDefaults() *FirmwarePrerequisite`

NewFirmwarePrerequisiteWithDefaults instantiates a new FirmwarePrerequisite object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetPlatform

`func (o *FirmwarePrerequisite) GetPlatform() string`

GetPlatform returns the Platform field if non-nil, zero value otherwise.

### GetPlatformOk

`func (o *FirmwarePrerequisite) GetPlatformOk() (*string, bool)`

GetPlatformOk returns a tuple with the Platform field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPlatform

`func (o *FirmwarePrerequisite) SetPlatform(v string)`

SetPlatform sets Platform field to given value.

### HasPlatform

`func (o *FirmwarePrerequisite) HasPlatform() bool`

HasPlatform returns a boolean if a field has been set.

### GetComponentClass

`func (o *FirmwarePrerequisite) GetComponentClass() ServerComponentClass`

GetComponentClass returns the ComponentClass field if non-nil, zero value otherwise.

### GetComponentClassOk

`func (o *FirmwarePrerequisite) GetComponentClassOk() (*ServerComponentClass, bool)`

GetComponentClassOk returns a tuple with the ComponentClass field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetComponentClass

`func (o *FirmwarePrerequisite) SetComponentClass(v ServerComponentClass)`

SetComponentClass sets ComponentClass field to given value.


### GetComponentModel

`func (o *FirmwarePrerequisite) GetComponentModel() string`

GetComponentModel returns the ComponentModel field if non-nil, zero value otherwise.

### GetComponentModelOk

`func (o *FirmwarePrerequisite) GetComponentModelOk() (*string, bool)`

GetComponentModelOk returns a tuple with the ComponentModel field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetComponentModel

`func (o *FirmwarePrerequisite) SetComponentModel(v string)`

SetComponentModel sets ComponentModel field to given value.

### HasComponentModel

`func (o *FirmwarePrerequisite) HasComponentModel() bool`

HasComponentModel returns a boolean if a field has been set.

### GetComponentName

`func (o *FirmwarePrerequisite) GetComponentName() string`

GetComponentName returns the ComponentName field if non-nil, zero value otherwise.

### GetComponentNameOk

`func (o *FirmwarePrerequisite) GetComponentNameOk() (*string, bool)`

GetComponentNameOk returns a tuple with the ComponentName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetComponentName

`func (o *FirmwarePrerequisite) SetComponentName(v string)`

SetComponentName sets ComponentName field to given value.

### HasComponentName

`func (o *FirmwarePrerequisite) HasComponentName() bool`

HasComponentName returns a boolean if a field has been set.

### GetMinimumVersion

`func (o *FirmwarePrerequisite) GetMinimumVersion() string`

GetMinimumVersion returns the MinimumVersion field if non-nil, zero value otherwise.

### GetMinimumVersionOk

`func (o *FirmwarePrerequisite) GetMinimumVersionOk() (*string, bool)`

GetMinimumVersionOk returns a tuple with the MinimumVersion field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMinimumVersion

`func (o *FirmwarePrerequisite) SetMinimumVersion(v string)`

SetMinimumVersion sets MinimumVersion field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


