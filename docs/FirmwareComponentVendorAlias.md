# FirmwareComponentVendorAlias

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Regex** | **string** | Regular expression tested against the component name. | 
**Flags** | Pointer to **string** | Regular expression flags. | [optional] 
**Vendor** | **string** | Vendor reported for matching components. | 

## Methods

### NewFirmwareComponentVendorAlias

`func NewFirmwareComponentVendorAlias(regex string, vendor string, ) *FirmwareComponentVendorAlias`

NewFirmwareComponentVendorAlias instantiates a new FirmwareComponentVendorAlias object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewFirmwareComponentVendorAliasWithDefaults

`func NewFirmwareComponentVendorAliasWithDefaults() *FirmwareComponentVendorAlias`

NewFirmwareComponentVendorAliasWithDefaults instantiates a new FirmwareComponentVendorAlias object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetRegex

`func (o *FirmwareComponentVendorAlias) GetRegex() string`

GetRegex returns the Regex field if non-nil, zero value otherwise.

### GetRegexOk

`func (o *FirmwareComponentVendorAlias) GetRegexOk() (*string, bool)`

GetRegexOk returns a tuple with the Regex field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRegex

`func (o *FirmwareComponentVendorAlias) SetRegex(v string)`

SetRegex sets Regex field to given value.


### GetFlags

`func (o *FirmwareComponentVendorAlias) GetFlags() string`

GetFlags returns the Flags field if non-nil, zero value otherwise.

### GetFlagsOk

`func (o *FirmwareComponentVendorAlias) GetFlagsOk() (*string, bool)`

GetFlagsOk returns a tuple with the Flags field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFlags

`func (o *FirmwareComponentVendorAlias) SetFlags(v string)`

SetFlags sets Flags field to given value.

### HasFlags

`func (o *FirmwareComponentVendorAlias) HasFlags() bool`

HasFlags returns a boolean if a field has been set.

### GetVendor

`func (o *FirmwareComponentVendorAlias) GetVendor() string`

GetVendor returns the Vendor field if non-nil, zero value otherwise.

### GetVendorOk

`func (o *FirmwareComponentVendorAlias) GetVendorOk() (*string, bool)`

GetVendorOk returns a tuple with the Vendor field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVendor

`func (o *FirmwareComponentVendorAlias) SetVendor(v string)`

SetVendor sets Vendor field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


