# FirmwareComponentMatchReport

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ComponentId** | **int64** | Server component id | 
**ComponentName** | Pointer to **string** | Server component name | [optional] 
**Vendor** | **string** | Catalog vendor the component was searched in | 
**Identity** | **map[string]interface{}** | What the search used to identify the component: componentClass, componentModel, pci and the vendor identifiers (componentId, deviceClass, targets, componentName, submodel, ...) | 
**Matched** | [**[]FirmwareBinaryMatch**](FirmwareBinaryMatch.md) |  | 
**Rejected** | [**[]FirmwareBinaryMatch**](FirmwareBinaryMatch.md) | Binaries that passed the vendor identifier check but were rejected by a later rule (component class, PCI ids, model, supported system) | 
**Note** | Pointer to **string** | Set when the component was not searched at all | [optional] 

## Methods

### NewFirmwareComponentMatchReport

`func NewFirmwareComponentMatchReport(componentId int64, vendor string, identity map[string]interface{}, matched []FirmwareBinaryMatch, rejected []FirmwareBinaryMatch, ) *FirmwareComponentMatchReport`

NewFirmwareComponentMatchReport instantiates a new FirmwareComponentMatchReport object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewFirmwareComponentMatchReportWithDefaults

`func NewFirmwareComponentMatchReportWithDefaults() *FirmwareComponentMatchReport`

NewFirmwareComponentMatchReportWithDefaults instantiates a new FirmwareComponentMatchReport object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetComponentId

`func (o *FirmwareComponentMatchReport) GetComponentId() int64`

GetComponentId returns the ComponentId field if non-nil, zero value otherwise.

### GetComponentIdOk

`func (o *FirmwareComponentMatchReport) GetComponentIdOk() (*int64, bool)`

GetComponentIdOk returns a tuple with the ComponentId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetComponentId

`func (o *FirmwareComponentMatchReport) SetComponentId(v int64)`

SetComponentId sets ComponentId field to given value.


### GetComponentName

`func (o *FirmwareComponentMatchReport) GetComponentName() string`

GetComponentName returns the ComponentName field if non-nil, zero value otherwise.

### GetComponentNameOk

`func (o *FirmwareComponentMatchReport) GetComponentNameOk() (*string, bool)`

GetComponentNameOk returns a tuple with the ComponentName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetComponentName

`func (o *FirmwareComponentMatchReport) SetComponentName(v string)`

SetComponentName sets ComponentName field to given value.

### HasComponentName

`func (o *FirmwareComponentMatchReport) HasComponentName() bool`

HasComponentName returns a boolean if a field has been set.

### GetVendor

`func (o *FirmwareComponentMatchReport) GetVendor() string`

GetVendor returns the Vendor field if non-nil, zero value otherwise.

### GetVendorOk

`func (o *FirmwareComponentMatchReport) GetVendorOk() (*string, bool)`

GetVendorOk returns a tuple with the Vendor field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVendor

`func (o *FirmwareComponentMatchReport) SetVendor(v string)`

SetVendor sets Vendor field to given value.


### GetIdentity

`func (o *FirmwareComponentMatchReport) GetIdentity() map[string]interface{}`

GetIdentity returns the Identity field if non-nil, zero value otherwise.

### GetIdentityOk

`func (o *FirmwareComponentMatchReport) GetIdentityOk() (*map[string]interface{}, bool)`

GetIdentityOk returns a tuple with the Identity field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIdentity

`func (o *FirmwareComponentMatchReport) SetIdentity(v map[string]interface{})`

SetIdentity sets Identity field to given value.


### GetMatched

`func (o *FirmwareComponentMatchReport) GetMatched() []FirmwareBinaryMatch`

GetMatched returns the Matched field if non-nil, zero value otherwise.

### GetMatchedOk

`func (o *FirmwareComponentMatchReport) GetMatchedOk() (*[]FirmwareBinaryMatch, bool)`

GetMatchedOk returns a tuple with the Matched field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMatched

`func (o *FirmwareComponentMatchReport) SetMatched(v []FirmwareBinaryMatch)`

SetMatched sets Matched field to given value.


### GetRejected

`func (o *FirmwareComponentMatchReport) GetRejected() []FirmwareBinaryMatch`

GetRejected returns the Rejected field if non-nil, zero value otherwise.

### GetRejectedOk

`func (o *FirmwareComponentMatchReport) GetRejectedOk() (*[]FirmwareBinaryMatch, bool)`

GetRejectedOk returns a tuple with the Rejected field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRejected

`func (o *FirmwareComponentMatchReport) SetRejected(v []FirmwareBinaryMatch)`

SetRejected sets Rejected field to given value.


### GetNote

`func (o *FirmwareComponentMatchReport) GetNote() string`

GetNote returns the Note field if non-nil, zero value otherwise.

### GetNoteOk

`func (o *FirmwareComponentMatchReport) GetNoteOk() (*string, bool)`

GetNoteOk returns a tuple with the Note field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNote

`func (o *FirmwareComponentMatchReport) SetNote(v string)`

SetNote sets Note field to given value.

### HasNote

`func (o *FirmwareComponentMatchReport) HasNote() bool`

HasNote returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


