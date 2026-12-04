# VendorSupportedDevice

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **string** | Vendor device id of the device, e.g. Dell device id | 
**Model** | **string** | Model name of the device, e.g. R240 (Dell) | 
**Pci** | Pointer to [**PciIds**](PciIds.md) | PCI ids of the device (Dell PCIInfo, HPE PCI target) | [optional] 
**DeviceClass** | Pointer to **string** | HPE device class UUID of the package | [optional] 

## Methods

### NewVendorSupportedDevice

`func NewVendorSupportedDevice(id string, model string, ) *VendorSupportedDevice`

NewVendorSupportedDevice instantiates a new VendorSupportedDevice object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewVendorSupportedDeviceWithDefaults

`func NewVendorSupportedDeviceWithDefaults() *VendorSupportedDevice`

NewVendorSupportedDeviceWithDefaults instantiates a new VendorSupportedDevice object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *VendorSupportedDevice) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *VendorSupportedDevice) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *VendorSupportedDevice) SetId(v string)`

SetId sets Id field to given value.


### GetModel

`func (o *VendorSupportedDevice) GetModel() string`

GetModel returns the Model field if non-nil, zero value otherwise.

### GetModelOk

`func (o *VendorSupportedDevice) GetModelOk() (*string, bool)`

GetModelOk returns a tuple with the Model field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetModel

`func (o *VendorSupportedDevice) SetModel(v string)`

SetModel sets Model field to given value.


### GetPci

`func (o *VendorSupportedDevice) GetPci() PciIds`

GetPci returns the Pci field if non-nil, zero value otherwise.

### GetPciOk

`func (o *VendorSupportedDevice) GetPciOk() (*PciIds, bool)`

GetPciOk returns a tuple with the Pci field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPci

`func (o *VendorSupportedDevice) SetPci(v PciIds)`

SetPci sets Pci field to given value.

### HasPci

`func (o *VendorSupportedDevice) HasPci() bool`

HasPci returns a boolean if a field has been set.

### GetDeviceClass

`func (o *VendorSupportedDevice) GetDeviceClass() string`

GetDeviceClass returns the DeviceClass field if non-nil, zero value otherwise.

### GetDeviceClassOk

`func (o *VendorSupportedDevice) GetDeviceClassOk() (*string, bool)`

GetDeviceClassOk returns a tuple with the DeviceClass field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDeviceClass

`func (o *VendorSupportedDevice) SetDeviceClass(v string)`

SetDeviceClass sets DeviceClass field to given value.

### HasDeviceClass

`func (o *VendorSupportedDevice) HasDeviceClass() bool`

HasDeviceClass returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


