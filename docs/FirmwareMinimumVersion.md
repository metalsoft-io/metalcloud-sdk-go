# FirmwareMinimumVersion

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ComponentName** | Pointer to **string** | Name of the firmware component (e.g., BMC, RAID Controller, BIOS). Matched loosely against component names. Required unless componentClass is set; with componentClass, it narrows the requirement further. | [optional] 
**ComponentClass** | Pointer to [**ServerComponentClass**](ServerComponentClass.md) | Only components of this class meet the requirement (no name matching needed) | [optional] 
**ComponentModel** | Pointer to **string** | Only components of this model meet the requirement. For gpu the GPU family and variant are compared (H100 PCIe never matches H100 SXM); otherwise the component model must contain it. | [optional] 
**MinimumVersion** | **string** | Minimum required version for this component | 

## Methods

### NewFirmwareMinimumVersion

`func NewFirmwareMinimumVersion(minimumVersion string, ) *FirmwareMinimumVersion`

NewFirmwareMinimumVersion instantiates a new FirmwareMinimumVersion object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewFirmwareMinimumVersionWithDefaults

`func NewFirmwareMinimumVersionWithDefaults() *FirmwareMinimumVersion`

NewFirmwareMinimumVersionWithDefaults instantiates a new FirmwareMinimumVersion object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetComponentName

`func (o *FirmwareMinimumVersion) GetComponentName() string`

GetComponentName returns the ComponentName field if non-nil, zero value otherwise.

### GetComponentNameOk

`func (o *FirmwareMinimumVersion) GetComponentNameOk() (*string, bool)`

GetComponentNameOk returns a tuple with the ComponentName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetComponentName

`func (o *FirmwareMinimumVersion) SetComponentName(v string)`

SetComponentName sets ComponentName field to given value.

### HasComponentName

`func (o *FirmwareMinimumVersion) HasComponentName() bool`

HasComponentName returns a boolean if a field has been set.

### GetComponentClass

`func (o *FirmwareMinimumVersion) GetComponentClass() ServerComponentClass`

GetComponentClass returns the ComponentClass field if non-nil, zero value otherwise.

### GetComponentClassOk

`func (o *FirmwareMinimumVersion) GetComponentClassOk() (*ServerComponentClass, bool)`

GetComponentClassOk returns a tuple with the ComponentClass field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetComponentClass

`func (o *FirmwareMinimumVersion) SetComponentClass(v ServerComponentClass)`

SetComponentClass sets ComponentClass field to given value.

### HasComponentClass

`func (o *FirmwareMinimumVersion) HasComponentClass() bool`

HasComponentClass returns a boolean if a field has been set.

### GetComponentModel

`func (o *FirmwareMinimumVersion) GetComponentModel() string`

GetComponentModel returns the ComponentModel field if non-nil, zero value otherwise.

### GetComponentModelOk

`func (o *FirmwareMinimumVersion) GetComponentModelOk() (*string, bool)`

GetComponentModelOk returns a tuple with the ComponentModel field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetComponentModel

`func (o *FirmwareMinimumVersion) SetComponentModel(v string)`

SetComponentModel sets ComponentModel field to given value.

### HasComponentModel

`func (o *FirmwareMinimumVersion) HasComponentModel() bool`

HasComponentModel returns a boolean if a field has been set.

### GetMinimumVersion

`func (o *FirmwareMinimumVersion) GetMinimumVersion() string`

GetMinimumVersion returns the MinimumVersion field if non-nil, zero value otherwise.

### GetMinimumVersionOk

`func (o *FirmwareMinimumVersion) GetMinimumVersionOk() (*string, bool)`

GetMinimumVersionOk returns a tuple with the MinimumVersion field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMinimumVersion

`func (o *FirmwareMinimumVersion) SetMinimumVersion(v string)`

SetMinimumVersion sets MinimumVersion field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


