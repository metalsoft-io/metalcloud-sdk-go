# FirmwareComponentModelSource

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Field** | [**FirmwareComponentModelSourceField**](FirmwareComponentModelSourceField.md) |  | 
**Regex** | Pointer to **string** | Keeps capture group 1 of this regular expression. | [optional] 
**Flags** | Pointer to **string** | Regular expression flags. | [optional] 

## Methods

### NewFirmwareComponentModelSource

`func NewFirmwareComponentModelSource(field FirmwareComponentModelSourceField, ) *FirmwareComponentModelSource`

NewFirmwareComponentModelSource instantiates a new FirmwareComponentModelSource object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewFirmwareComponentModelSourceWithDefaults

`func NewFirmwareComponentModelSourceWithDefaults() *FirmwareComponentModelSource`

NewFirmwareComponentModelSourceWithDefaults instantiates a new FirmwareComponentModelSource object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetField

`func (o *FirmwareComponentModelSource) GetField() FirmwareComponentModelSourceField`

GetField returns the Field field if non-nil, zero value otherwise.

### GetFieldOk

`func (o *FirmwareComponentModelSource) GetFieldOk() (*FirmwareComponentModelSourceField, bool)`

GetFieldOk returns a tuple with the Field field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetField

`func (o *FirmwareComponentModelSource) SetField(v FirmwareComponentModelSourceField)`

SetField sets Field field to given value.


### GetRegex

`func (o *FirmwareComponentModelSource) GetRegex() string`

GetRegex returns the Regex field if non-nil, zero value otherwise.

### GetRegexOk

`func (o *FirmwareComponentModelSource) GetRegexOk() (*string, bool)`

GetRegexOk returns a tuple with the Regex field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRegex

`func (o *FirmwareComponentModelSource) SetRegex(v string)`

SetRegex sets Regex field to given value.

### HasRegex

`func (o *FirmwareComponentModelSource) HasRegex() bool`

HasRegex returns a boolean if a field has been set.

### GetFlags

`func (o *FirmwareComponentModelSource) GetFlags() string`

GetFlags returns the Flags field if non-nil, zero value otherwise.

### GetFlagsOk

`func (o *FirmwareComponentModelSource) GetFlagsOk() (*string, bool)`

GetFlagsOk returns a tuple with the Flags field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFlags

`func (o *FirmwareComponentModelSource) SetFlags(v string)`

SetFlags sets Flags field to given value.

### HasFlags

`func (o *FirmwareComponentModelSource) HasFlags() bool`

HasFlags returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


