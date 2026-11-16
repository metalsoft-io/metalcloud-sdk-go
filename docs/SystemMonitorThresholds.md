# SystemMonitorThresholds

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Warning** | [**SystemMonitorThresholdsWarning**](SystemMonitorThresholdsWarning.md) |  | 
**Critical** | [**SystemMonitorThresholdsWarning**](SystemMonitorThresholdsWarning.md) |  | 

## Methods

### NewSystemMonitorThresholds

`func NewSystemMonitorThresholds(warning SystemMonitorThresholdsWarning, critical SystemMonitorThresholdsWarning, ) *SystemMonitorThresholds`

NewSystemMonitorThresholds instantiates a new SystemMonitorThresholds object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewSystemMonitorThresholdsWithDefaults

`func NewSystemMonitorThresholdsWithDefaults() *SystemMonitorThresholds`

NewSystemMonitorThresholdsWithDefaults instantiates a new SystemMonitorThresholds object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetWarning

`func (o *SystemMonitorThresholds) GetWarning() SystemMonitorThresholdsWarning`

GetWarning returns the Warning field if non-nil, zero value otherwise.

### GetWarningOk

`func (o *SystemMonitorThresholds) GetWarningOk() (*SystemMonitorThresholdsWarning, bool)`

GetWarningOk returns a tuple with the Warning field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWarning

`func (o *SystemMonitorThresholds) SetWarning(v SystemMonitorThresholdsWarning)`

SetWarning sets Warning field to given value.


### GetCritical

`func (o *SystemMonitorThresholds) GetCritical() SystemMonitorThresholdsWarning`

GetCritical returns the Critical field if non-nil, zero value otherwise.

### GetCriticalOk

`func (o *SystemMonitorThresholds) GetCriticalOk() (*SystemMonitorThresholdsWarning, bool)`

GetCriticalOk returns a tuple with the Critical field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCritical

`func (o *SystemMonitorThresholds) SetCritical(v SystemMonitorThresholdsWarning)`

SetCritical sets Critical field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


