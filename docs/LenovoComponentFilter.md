# LenovoComponentFilter

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ComponentClass** | Pointer to [**ServerComponentClass**](ServerComponentClass.md) | Class of the server component, as assigned by the firmware component classifier | [optional] 
**ComponentModel** | Pointer to **string** | Model of the server component | [optional] 
**Pci** | Pointer to [**PciIds**](PciIds.md) | PCI ids of the server component | [optional] 
**Vendor** | **string** | Discriminator field set to lenovo | 
**Id** | **int64** | ID of the Lenovo component filter | 
**Submodel** | **string** | Submodel for Lenovo | 
**SerialNumber** | **string** | Serial number for Lenovo | 
**ComponentName** | **string** | Component name for Lenovo; gpu takes the binaries declared for GPUs (componentClass gpu) | 

## Methods

### NewLenovoComponentFilter

`func NewLenovoComponentFilter(vendor string, id int64, submodel string, serialNumber string, componentName string, ) *LenovoComponentFilter`

NewLenovoComponentFilter instantiates a new LenovoComponentFilter object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewLenovoComponentFilterWithDefaults

`func NewLenovoComponentFilterWithDefaults() *LenovoComponentFilter`

NewLenovoComponentFilterWithDefaults instantiates a new LenovoComponentFilter object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetComponentClass

`func (o *LenovoComponentFilter) GetComponentClass() ServerComponentClass`

GetComponentClass returns the ComponentClass field if non-nil, zero value otherwise.

### GetComponentClassOk

`func (o *LenovoComponentFilter) GetComponentClassOk() (*ServerComponentClass, bool)`

GetComponentClassOk returns a tuple with the ComponentClass field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetComponentClass

`func (o *LenovoComponentFilter) SetComponentClass(v ServerComponentClass)`

SetComponentClass sets ComponentClass field to given value.

### HasComponentClass

`func (o *LenovoComponentFilter) HasComponentClass() bool`

HasComponentClass returns a boolean if a field has been set.

### GetComponentModel

`func (o *LenovoComponentFilter) GetComponentModel() string`

GetComponentModel returns the ComponentModel field if non-nil, zero value otherwise.

### GetComponentModelOk

`func (o *LenovoComponentFilter) GetComponentModelOk() (*string, bool)`

GetComponentModelOk returns a tuple with the ComponentModel field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetComponentModel

`func (o *LenovoComponentFilter) SetComponentModel(v string)`

SetComponentModel sets ComponentModel field to given value.

### HasComponentModel

`func (o *LenovoComponentFilter) HasComponentModel() bool`

HasComponentModel returns a boolean if a field has been set.

### GetPci

`func (o *LenovoComponentFilter) GetPci() PciIds`

GetPci returns the Pci field if non-nil, zero value otherwise.

### GetPciOk

`func (o *LenovoComponentFilter) GetPciOk() (*PciIds, bool)`

GetPciOk returns a tuple with the Pci field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPci

`func (o *LenovoComponentFilter) SetPci(v PciIds)`

SetPci sets Pci field to given value.

### HasPci

`func (o *LenovoComponentFilter) HasPci() bool`

HasPci returns a boolean if a field has been set.

### GetVendor

`func (o *LenovoComponentFilter) GetVendor() string`

GetVendor returns the Vendor field if non-nil, zero value otherwise.

### GetVendorOk

`func (o *LenovoComponentFilter) GetVendorOk() (*string, bool)`

GetVendorOk returns a tuple with the Vendor field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVendor

`func (o *LenovoComponentFilter) SetVendor(v string)`

SetVendor sets Vendor field to given value.


### GetId

`func (o *LenovoComponentFilter) GetId() int64`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *LenovoComponentFilter) GetIdOk() (*int64, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *LenovoComponentFilter) SetId(v int64)`

SetId sets Id field to given value.


### GetSubmodel

`func (o *LenovoComponentFilter) GetSubmodel() string`

GetSubmodel returns the Submodel field if non-nil, zero value otherwise.

### GetSubmodelOk

`func (o *LenovoComponentFilter) GetSubmodelOk() (*string, bool)`

GetSubmodelOk returns a tuple with the Submodel field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSubmodel

`func (o *LenovoComponentFilter) SetSubmodel(v string)`

SetSubmodel sets Submodel field to given value.


### GetSerialNumber

`func (o *LenovoComponentFilter) GetSerialNumber() string`

GetSerialNumber returns the SerialNumber field if non-nil, zero value otherwise.

### GetSerialNumberOk

`func (o *LenovoComponentFilter) GetSerialNumberOk() (*string, bool)`

GetSerialNumberOk returns a tuple with the SerialNumber field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSerialNumber

`func (o *LenovoComponentFilter) SetSerialNumber(v string)`

SetSerialNumber sets SerialNumber field to given value.


### GetComponentName

`func (o *LenovoComponentFilter) GetComponentName() string`

GetComponentName returns the ComponentName field if non-nil, zero value otherwise.

### GetComponentNameOk

`func (o *LenovoComponentFilter) GetComponentNameOk() (*string, bool)`

GetComponentNameOk returns a tuple with the ComponentName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetComponentName

`func (o *LenovoComponentFilter) SetComponentName(v string)`

SetComponentName sets ComponentName field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


