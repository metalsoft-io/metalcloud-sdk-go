# SystemMonitorAlert

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **int64** |  | 
**MonitorType** | [**SystemMonitorType**](SystemMonitorType.md) |  | 
**Subject** | **string** | What the monitor checked | 
**Status** | **string** |  | 
**Value** | [**SystemMonitorAlertValue**](SystemMonitorAlertValue.md) |  | 
**Message** | **string** |  | 
**Thresholds** | [**SystemMonitorThresholds**](SystemMonitorThresholds.md) | The thresholds the last check was compared against | 
**Details** | Pointer to **map[string]interface{}** |  | [optional] 
**CreatedAt** | **string** | When the alert was first raised | 
**UpdatedAt** | **string** | When the alert was last raised | 

## Methods

### NewSystemMonitorAlert

`func NewSystemMonitorAlert(id int64, monitorType SystemMonitorType, subject string, status string, value SystemMonitorAlertValue, message string, thresholds SystemMonitorThresholds, createdAt string, updatedAt string, ) *SystemMonitorAlert`

NewSystemMonitorAlert instantiates a new SystemMonitorAlert object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewSystemMonitorAlertWithDefaults

`func NewSystemMonitorAlertWithDefaults() *SystemMonitorAlert`

NewSystemMonitorAlertWithDefaults instantiates a new SystemMonitorAlert object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *SystemMonitorAlert) GetId() int64`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *SystemMonitorAlert) GetIdOk() (*int64, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *SystemMonitorAlert) SetId(v int64)`

SetId sets Id field to given value.


### GetMonitorType

`func (o *SystemMonitorAlert) GetMonitorType() SystemMonitorType`

GetMonitorType returns the MonitorType field if non-nil, zero value otherwise.

### GetMonitorTypeOk

`func (o *SystemMonitorAlert) GetMonitorTypeOk() (*SystemMonitorType, bool)`

GetMonitorTypeOk returns a tuple with the MonitorType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMonitorType

`func (o *SystemMonitorAlert) SetMonitorType(v SystemMonitorType)`

SetMonitorType sets MonitorType field to given value.


### GetSubject

`func (o *SystemMonitorAlert) GetSubject() string`

GetSubject returns the Subject field if non-nil, zero value otherwise.

### GetSubjectOk

`func (o *SystemMonitorAlert) GetSubjectOk() (*string, bool)`

GetSubjectOk returns a tuple with the Subject field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSubject

`func (o *SystemMonitorAlert) SetSubject(v string)`

SetSubject sets Subject field to given value.


### GetStatus

`func (o *SystemMonitorAlert) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *SystemMonitorAlert) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *SystemMonitorAlert) SetStatus(v string)`

SetStatus sets Status field to given value.


### GetValue

`func (o *SystemMonitorAlert) GetValue() SystemMonitorAlertValue`

GetValue returns the Value field if non-nil, zero value otherwise.

### GetValueOk

`func (o *SystemMonitorAlert) GetValueOk() (*SystemMonitorAlertValue, bool)`

GetValueOk returns a tuple with the Value field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetValue

`func (o *SystemMonitorAlert) SetValue(v SystemMonitorAlertValue)`

SetValue sets Value field to given value.


### GetMessage

`func (o *SystemMonitorAlert) GetMessage() string`

GetMessage returns the Message field if non-nil, zero value otherwise.

### GetMessageOk

`func (o *SystemMonitorAlert) GetMessageOk() (*string, bool)`

GetMessageOk returns a tuple with the Message field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMessage

`func (o *SystemMonitorAlert) SetMessage(v string)`

SetMessage sets Message field to given value.


### GetThresholds

`func (o *SystemMonitorAlert) GetThresholds() SystemMonitorThresholds`

GetThresholds returns the Thresholds field if non-nil, zero value otherwise.

### GetThresholdsOk

`func (o *SystemMonitorAlert) GetThresholdsOk() (*SystemMonitorThresholds, bool)`

GetThresholdsOk returns a tuple with the Thresholds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetThresholds

`func (o *SystemMonitorAlert) SetThresholds(v SystemMonitorThresholds)`

SetThresholds sets Thresholds field to given value.


### GetDetails

`func (o *SystemMonitorAlert) GetDetails() map[string]interface{}`

GetDetails returns the Details field if non-nil, zero value otherwise.

### GetDetailsOk

`func (o *SystemMonitorAlert) GetDetailsOk() (*map[string]interface{}, bool)`

GetDetailsOk returns a tuple with the Details field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDetails

`func (o *SystemMonitorAlert) SetDetails(v map[string]interface{})`

SetDetails sets Details field to given value.

### HasDetails

`func (o *SystemMonitorAlert) HasDetails() bool`

HasDetails returns a boolean if a field has been set.

### GetCreatedAt

`func (o *SystemMonitorAlert) GetCreatedAt() string`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *SystemMonitorAlert) GetCreatedAtOk() (*string, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *SystemMonitorAlert) SetCreatedAt(v string)`

SetCreatedAt sets CreatedAt field to given value.


### GetUpdatedAt

`func (o *SystemMonitorAlert) GetUpdatedAt() string`

GetUpdatedAt returns the UpdatedAt field if non-nil, zero value otherwise.

### GetUpdatedAtOk

`func (o *SystemMonitorAlert) GetUpdatedAtOk() (*string, bool)`

GetUpdatedAtOk returns a tuple with the UpdatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpdatedAt

`func (o *SystemMonitorAlert) SetUpdatedAt(v string)`

SetUpdatedAt sets UpdatedAt field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


