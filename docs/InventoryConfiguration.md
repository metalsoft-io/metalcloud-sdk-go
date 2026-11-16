# InventoryConfiguration

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**FirmwareComponentClassification** | Pointer to [**FirmwareComponentClassificationConfiguration**](FirmwareComponentClassificationConfiguration.md) | Rules that classify the firmware components reported by server BMCs (GPU, HGX tray, BIOS, ...). | [optional] 

## Methods

### NewInventoryConfiguration

`func NewInventoryConfiguration() *InventoryConfiguration`

NewInventoryConfiguration instantiates a new InventoryConfiguration object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInventoryConfigurationWithDefaults

`func NewInventoryConfigurationWithDefaults() *InventoryConfiguration`

NewInventoryConfigurationWithDefaults instantiates a new InventoryConfiguration object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetFirmwareComponentClassification

`func (o *InventoryConfiguration) GetFirmwareComponentClassification() FirmwareComponentClassificationConfiguration`

GetFirmwareComponentClassification returns the FirmwareComponentClassification field if non-nil, zero value otherwise.

### GetFirmwareComponentClassificationOk

`func (o *InventoryConfiguration) GetFirmwareComponentClassificationOk() (*FirmwareComponentClassificationConfiguration, bool)`

GetFirmwareComponentClassificationOk returns a tuple with the FirmwareComponentClassification field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFirmwareComponentClassification

`func (o *InventoryConfiguration) SetFirmwareComponentClassification(v FirmwareComponentClassificationConfiguration)`

SetFirmwareComponentClassification sets FirmwareComponentClassification field to given value.

### HasFirmwareComponentClassification

`func (o *InventoryConfiguration) HasFirmwareComponentClassification() bool`

HasFirmwareComponentClassification returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


