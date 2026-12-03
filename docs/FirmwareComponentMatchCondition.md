# FirmwareComponentMatchCondition

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Field** | [**FirmwareComponentMatchConditionField**](FirmwareComponentMatchConditionField.md) |  | 
**Regex** | **string** | JavaScript regular expression. | 
**Flags** | Pointer to **string** | Regular expression flags. | [optional] 

## Methods

### NewFirmwareComponentMatchCondition

`func NewFirmwareComponentMatchCondition(field FirmwareComponentMatchConditionField, regex string, ) *FirmwareComponentMatchCondition`

NewFirmwareComponentMatchCondition instantiates a new FirmwareComponentMatchCondition object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewFirmwareComponentMatchConditionWithDefaults

`func NewFirmwareComponentMatchConditionWithDefaults() *FirmwareComponentMatchCondition`

NewFirmwareComponentMatchConditionWithDefaults instantiates a new FirmwareComponentMatchCondition object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetField

`func (o *FirmwareComponentMatchCondition) GetField() FirmwareComponentMatchConditionField`

GetField returns the Field field if non-nil, zero value otherwise.

### GetFieldOk

`func (o *FirmwareComponentMatchCondition) GetFieldOk() (*FirmwareComponentMatchConditionField, bool)`

GetFieldOk returns a tuple with the Field field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetField

`func (o *FirmwareComponentMatchCondition) SetField(v FirmwareComponentMatchConditionField)`

SetField sets Field field to given value.


### GetRegex

`func (o *FirmwareComponentMatchCondition) GetRegex() string`

GetRegex returns the Regex field if non-nil, zero value otherwise.

### GetRegexOk

`func (o *FirmwareComponentMatchCondition) GetRegexOk() (*string, bool)`

GetRegexOk returns a tuple with the Regex field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRegex

`func (o *FirmwareComponentMatchCondition) SetRegex(v string)`

SetRegex sets Regex field to given value.


### GetFlags

`func (o *FirmwareComponentMatchCondition) GetFlags() string`

GetFlags returns the Flags field if non-nil, zero value otherwise.

### GetFlagsOk

`func (o *FirmwareComponentMatchCondition) GetFlagsOk() (*string, bool)`

GetFlagsOk returns a tuple with the Flags field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFlags

`func (o *FirmwareComponentMatchCondition) SetFlags(v string)`

SetFlags sets Flags field to given value.

### HasFlags

`func (o *FirmwareComponentMatchCondition) HasFlags() bool`

HasFlags returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


