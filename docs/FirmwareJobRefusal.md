# FirmwareJobRefusal

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ComponentId** | Pointer to **int32** | The refused component; absent when the whole job is refused. | [optional] 
**ComponentName** | Pointer to **string** |  | [optional] 
**ReasonCode** | [**FirmwareJobRefusalReason**](FirmwareJobRefusalReason.md) |  | 
**Message** | **string** |  | 

## Methods

### NewFirmwareJobRefusal

`func NewFirmwareJobRefusal(reasonCode FirmwareJobRefusalReason, message string, ) *FirmwareJobRefusal`

NewFirmwareJobRefusal instantiates a new FirmwareJobRefusal object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewFirmwareJobRefusalWithDefaults

`func NewFirmwareJobRefusalWithDefaults() *FirmwareJobRefusal`

NewFirmwareJobRefusalWithDefaults instantiates a new FirmwareJobRefusal object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetComponentId

`func (o *FirmwareJobRefusal) GetComponentId() int32`

GetComponentId returns the ComponentId field if non-nil, zero value otherwise.

### GetComponentIdOk

`func (o *FirmwareJobRefusal) GetComponentIdOk() (*int32, bool)`

GetComponentIdOk returns a tuple with the ComponentId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetComponentId

`func (o *FirmwareJobRefusal) SetComponentId(v int32)`

SetComponentId sets ComponentId field to given value.

### HasComponentId

`func (o *FirmwareJobRefusal) HasComponentId() bool`

HasComponentId returns a boolean if a field has been set.

### GetComponentName

`func (o *FirmwareJobRefusal) GetComponentName() string`

GetComponentName returns the ComponentName field if non-nil, zero value otherwise.

### GetComponentNameOk

`func (o *FirmwareJobRefusal) GetComponentNameOk() (*string, bool)`

GetComponentNameOk returns a tuple with the ComponentName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetComponentName

`func (o *FirmwareJobRefusal) SetComponentName(v string)`

SetComponentName sets ComponentName field to given value.

### HasComponentName

`func (o *FirmwareJobRefusal) HasComponentName() bool`

HasComponentName returns a boolean if a field has been set.

### GetReasonCode

`func (o *FirmwareJobRefusal) GetReasonCode() FirmwareJobRefusalReason`

GetReasonCode returns the ReasonCode field if non-nil, zero value otherwise.

### GetReasonCodeOk

`func (o *FirmwareJobRefusal) GetReasonCodeOk() (*FirmwareJobRefusalReason, bool)`

GetReasonCodeOk returns a tuple with the ReasonCode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReasonCode

`func (o *FirmwareJobRefusal) SetReasonCode(v FirmwareJobRefusalReason)`

SetReasonCode sets ReasonCode field to given value.


### GetMessage

`func (o *FirmwareJobRefusal) GetMessage() string`

GetMessage returns the Message field if non-nil, zero value otherwise.

### GetMessageOk

`func (o *FirmwareJobRefusal) GetMessageOk() (*string, bool)`

GetMessageOk returns a tuple with the Message field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMessage

`func (o *FirmwareJobRefusal) SetMessage(v string)`

SetMessage sets Message field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


