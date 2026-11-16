# HpeComponentFilter

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ComponentClass** | Pointer to [**ServerComponentClass**](ServerComponentClass.md) | Class of the server component, as assigned by the firmware component classifier | [optional] 
**ComponentModel** | Pointer to **string** | Model of the server component | [optional] 
**Pci** | Pointer to [**PciIds**](PciIds.md) | PCI ids of the server component | [optional] 
**Vendor** | **string** | Discriminator field set to hpe | 
**Id** | **int64** | ID of the HP component filter | 
**DeviceClass** | **string** | Device class for HP | 
**Targets** | **[]string** | Targets for HP | 

## Methods

### NewHpeComponentFilter

`func NewHpeComponentFilter(vendor string, id int64, deviceClass string, targets []string, ) *HpeComponentFilter`

NewHpeComponentFilter instantiates a new HpeComponentFilter object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewHpeComponentFilterWithDefaults

`func NewHpeComponentFilterWithDefaults() *HpeComponentFilter`

NewHpeComponentFilterWithDefaults instantiates a new HpeComponentFilter object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetComponentClass

`func (o *HpeComponentFilter) GetComponentClass() ServerComponentClass`

GetComponentClass returns the ComponentClass field if non-nil, zero value otherwise.

### GetComponentClassOk

`func (o *HpeComponentFilter) GetComponentClassOk() (*ServerComponentClass, bool)`

GetComponentClassOk returns a tuple with the ComponentClass field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetComponentClass

`func (o *HpeComponentFilter) SetComponentClass(v ServerComponentClass)`

SetComponentClass sets ComponentClass field to given value.

### HasComponentClass

`func (o *HpeComponentFilter) HasComponentClass() bool`

HasComponentClass returns a boolean if a field has been set.

### GetComponentModel

`func (o *HpeComponentFilter) GetComponentModel() string`

GetComponentModel returns the ComponentModel field if non-nil, zero value otherwise.

### GetComponentModelOk

`func (o *HpeComponentFilter) GetComponentModelOk() (*string, bool)`

GetComponentModelOk returns a tuple with the ComponentModel field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetComponentModel

`func (o *HpeComponentFilter) SetComponentModel(v string)`

SetComponentModel sets ComponentModel field to given value.

### HasComponentModel

`func (o *HpeComponentFilter) HasComponentModel() bool`

HasComponentModel returns a boolean if a field has been set.

### GetPci

`func (o *HpeComponentFilter) GetPci() PciIds`

GetPci returns the Pci field if non-nil, zero value otherwise.

### GetPciOk

`func (o *HpeComponentFilter) GetPciOk() (*PciIds, bool)`

GetPciOk returns a tuple with the Pci field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPci

`func (o *HpeComponentFilter) SetPci(v PciIds)`

SetPci sets Pci field to given value.

### HasPci

`func (o *HpeComponentFilter) HasPci() bool`

HasPci returns a boolean if a field has been set.

### GetVendor

`func (o *HpeComponentFilter) GetVendor() string`

GetVendor returns the Vendor field if non-nil, zero value otherwise.

### GetVendorOk

`func (o *HpeComponentFilter) GetVendorOk() (*string, bool)`

GetVendorOk returns a tuple with the Vendor field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVendor

`func (o *HpeComponentFilter) SetVendor(v string)`

SetVendor sets Vendor field to given value.


### GetId

`func (o *HpeComponentFilter) GetId() int64`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *HpeComponentFilter) GetIdOk() (*int64, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *HpeComponentFilter) SetId(v int64)`

SetId sets Id field to given value.


### GetDeviceClass

`func (o *HpeComponentFilter) GetDeviceClass() string`

GetDeviceClass returns the DeviceClass field if non-nil, zero value otherwise.

### GetDeviceClassOk

`func (o *HpeComponentFilter) GetDeviceClassOk() (*string, bool)`

GetDeviceClassOk returns a tuple with the DeviceClass field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDeviceClass

`func (o *HpeComponentFilter) SetDeviceClass(v string)`

SetDeviceClass sets DeviceClass field to given value.


### GetTargets

`func (o *HpeComponentFilter) GetTargets() []string`

GetTargets returns the Targets field if non-nil, zero value otherwise.

### GetTargetsOk

`func (o *HpeComponentFilter) GetTargetsOk() (*[]string, bool)`

GetTargetsOk returns a tuple with the Targets field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTargets

`func (o *HpeComponentFilter) SetTargets(v []string)`

SetTargets sets Targets field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


