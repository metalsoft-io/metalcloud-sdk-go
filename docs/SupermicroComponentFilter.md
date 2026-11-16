# SupermicroComponentFilter

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ComponentClass** | Pointer to [**ServerComponentClass**](ServerComponentClass.md) | Class of the server component, as assigned by the firmware component classifier | [optional] 
**ComponentModel** | Pointer to **string** | Model of the server component | [optional] 
**Pci** | Pointer to [**PciIds**](PciIds.md) | PCI ids of the server component | [optional] 
**Vendor** | **string** | Discriminator field set to supermicro | 
**Id** | **int64** | ID of the Supermicro component filter | 
**ComponentId** | **string** | Component ID for Supermicro | 
**ServerModel** | **string** | Server model for Supermicro | 

## Methods

### NewSupermicroComponentFilter

`func NewSupermicroComponentFilter(vendor string, id int64, componentId string, serverModel string, ) *SupermicroComponentFilter`

NewSupermicroComponentFilter instantiates a new SupermicroComponentFilter object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewSupermicroComponentFilterWithDefaults

`func NewSupermicroComponentFilterWithDefaults() *SupermicroComponentFilter`

NewSupermicroComponentFilterWithDefaults instantiates a new SupermicroComponentFilter object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetComponentClass

`func (o *SupermicroComponentFilter) GetComponentClass() ServerComponentClass`

GetComponentClass returns the ComponentClass field if non-nil, zero value otherwise.

### GetComponentClassOk

`func (o *SupermicroComponentFilter) GetComponentClassOk() (*ServerComponentClass, bool)`

GetComponentClassOk returns a tuple with the ComponentClass field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetComponentClass

`func (o *SupermicroComponentFilter) SetComponentClass(v ServerComponentClass)`

SetComponentClass sets ComponentClass field to given value.

### HasComponentClass

`func (o *SupermicroComponentFilter) HasComponentClass() bool`

HasComponentClass returns a boolean if a field has been set.

### GetComponentModel

`func (o *SupermicroComponentFilter) GetComponentModel() string`

GetComponentModel returns the ComponentModel field if non-nil, zero value otherwise.

### GetComponentModelOk

`func (o *SupermicroComponentFilter) GetComponentModelOk() (*string, bool)`

GetComponentModelOk returns a tuple with the ComponentModel field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetComponentModel

`func (o *SupermicroComponentFilter) SetComponentModel(v string)`

SetComponentModel sets ComponentModel field to given value.

### HasComponentModel

`func (o *SupermicroComponentFilter) HasComponentModel() bool`

HasComponentModel returns a boolean if a field has been set.

### GetPci

`func (o *SupermicroComponentFilter) GetPci() PciIds`

GetPci returns the Pci field if non-nil, zero value otherwise.

### GetPciOk

`func (o *SupermicroComponentFilter) GetPciOk() (*PciIds, bool)`

GetPciOk returns a tuple with the Pci field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPci

`func (o *SupermicroComponentFilter) SetPci(v PciIds)`

SetPci sets Pci field to given value.

### HasPci

`func (o *SupermicroComponentFilter) HasPci() bool`

HasPci returns a boolean if a field has been set.

### GetVendor

`func (o *SupermicroComponentFilter) GetVendor() string`

GetVendor returns the Vendor field if non-nil, zero value otherwise.

### GetVendorOk

`func (o *SupermicroComponentFilter) GetVendorOk() (*string, bool)`

GetVendorOk returns a tuple with the Vendor field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVendor

`func (o *SupermicroComponentFilter) SetVendor(v string)`

SetVendor sets Vendor field to given value.


### GetId

`func (o *SupermicroComponentFilter) GetId() int64`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *SupermicroComponentFilter) GetIdOk() (*int64, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *SupermicroComponentFilter) SetId(v int64)`

SetId sets Id field to given value.


### GetComponentId

`func (o *SupermicroComponentFilter) GetComponentId() string`

GetComponentId returns the ComponentId field if non-nil, zero value otherwise.

### GetComponentIdOk

`func (o *SupermicroComponentFilter) GetComponentIdOk() (*string, bool)`

GetComponentIdOk returns a tuple with the ComponentId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetComponentId

`func (o *SupermicroComponentFilter) SetComponentId(v string)`

SetComponentId sets ComponentId field to given value.


### GetServerModel

`func (o *SupermicroComponentFilter) GetServerModel() string`

GetServerModel returns the ServerModel field if non-nil, zero value otherwise.

### GetServerModelOk

`func (o *SupermicroComponentFilter) GetServerModelOk() (*string, bool)`

GetServerModelOk returns a tuple with the ServerModel field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetServerModel

`func (o *SupermicroComponentFilter) SetServerModel(v string)`

SetServerModel sets ServerModel field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


