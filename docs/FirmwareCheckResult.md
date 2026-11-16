# FirmwareCheckResult

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Check** | [**FirmwareCheck**](FirmwareCheck.md) | The safety check. | 
**Status** | [**FirmwareCheckStatus**](FirmwareCheckStatus.md) | Its outcome. | 
**ComponentId** | Pointer to **int64** | The component checked; absent for a check of the whole job. | [optional] 
**ComponentName** | Pointer to **string** | The name of the component checked. | [optional] 
**ReasonCode** | Pointer to [**FirmwareJobRefusalReason**](FirmwareJobRefusalReason.md) | Why it refused, when it did. | [optional] 
**Message** | Pointer to **string** | What the check found, when it refused or could not check. | [optional] 

## Methods

### NewFirmwareCheckResult

`func NewFirmwareCheckResult(check FirmwareCheck, status FirmwareCheckStatus, ) *FirmwareCheckResult`

NewFirmwareCheckResult instantiates a new FirmwareCheckResult object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewFirmwareCheckResultWithDefaults

`func NewFirmwareCheckResultWithDefaults() *FirmwareCheckResult`

NewFirmwareCheckResultWithDefaults instantiates a new FirmwareCheckResult object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetCheck

`func (o *FirmwareCheckResult) GetCheck() FirmwareCheck`

GetCheck returns the Check field if non-nil, zero value otherwise.

### GetCheckOk

`func (o *FirmwareCheckResult) GetCheckOk() (*FirmwareCheck, bool)`

GetCheckOk returns a tuple with the Check field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCheck

`func (o *FirmwareCheckResult) SetCheck(v FirmwareCheck)`

SetCheck sets Check field to given value.


### GetStatus

`func (o *FirmwareCheckResult) GetStatus() FirmwareCheckStatus`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *FirmwareCheckResult) GetStatusOk() (*FirmwareCheckStatus, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *FirmwareCheckResult) SetStatus(v FirmwareCheckStatus)`

SetStatus sets Status field to given value.


### GetComponentId

`func (o *FirmwareCheckResult) GetComponentId() int64`

GetComponentId returns the ComponentId field if non-nil, zero value otherwise.

### GetComponentIdOk

`func (o *FirmwareCheckResult) GetComponentIdOk() (*int64, bool)`

GetComponentIdOk returns a tuple with the ComponentId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetComponentId

`func (o *FirmwareCheckResult) SetComponentId(v int64)`

SetComponentId sets ComponentId field to given value.

### HasComponentId

`func (o *FirmwareCheckResult) HasComponentId() bool`

HasComponentId returns a boolean if a field has been set.

### GetComponentName

`func (o *FirmwareCheckResult) GetComponentName() string`

GetComponentName returns the ComponentName field if non-nil, zero value otherwise.

### GetComponentNameOk

`func (o *FirmwareCheckResult) GetComponentNameOk() (*string, bool)`

GetComponentNameOk returns a tuple with the ComponentName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetComponentName

`func (o *FirmwareCheckResult) SetComponentName(v string)`

SetComponentName sets ComponentName field to given value.

### HasComponentName

`func (o *FirmwareCheckResult) HasComponentName() bool`

HasComponentName returns a boolean if a field has been set.

### GetReasonCode

`func (o *FirmwareCheckResult) GetReasonCode() FirmwareJobRefusalReason`

GetReasonCode returns the ReasonCode field if non-nil, zero value otherwise.

### GetReasonCodeOk

`func (o *FirmwareCheckResult) GetReasonCodeOk() (*FirmwareJobRefusalReason, bool)`

GetReasonCodeOk returns a tuple with the ReasonCode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReasonCode

`func (o *FirmwareCheckResult) SetReasonCode(v FirmwareJobRefusalReason)`

SetReasonCode sets ReasonCode field to given value.

### HasReasonCode

`func (o *FirmwareCheckResult) HasReasonCode() bool`

HasReasonCode returns a boolean if a field has been set.

### GetMessage

`func (o *FirmwareCheckResult) GetMessage() string`

GetMessage returns the Message field if non-nil, zero value otherwise.

### GetMessageOk

`func (o *FirmwareCheckResult) GetMessageOk() (*string, bool)`

GetMessageOk returns a tuple with the Message field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMessage

`func (o *FirmwareCheckResult) SetMessage(v string)`

SetMessage sets Message field to given value.

### HasMessage

`func (o *FirmwareCheckResult) HasMessage() bool`

HasMessage returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


