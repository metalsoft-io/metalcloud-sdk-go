# BatchScheduleServerFirmwareUpgradeDtoResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Failed** | **map[string]interface{}** | The error message for the failed firmware upgrade of a server. | 
**Successful** | **[]int64** | The list of server ids for which the firmware upgrade was successfully scheduled. | 

## Methods

### NewBatchScheduleServerFirmwareUpgradeDtoResponse

`func NewBatchScheduleServerFirmwareUpgradeDtoResponse(failed map[string]interface{}, successful []int64, ) *BatchScheduleServerFirmwareUpgradeDtoResponse`

NewBatchScheduleServerFirmwareUpgradeDtoResponse instantiates a new BatchScheduleServerFirmwareUpgradeDtoResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewBatchScheduleServerFirmwareUpgradeDtoResponseWithDefaults

`func NewBatchScheduleServerFirmwareUpgradeDtoResponseWithDefaults() *BatchScheduleServerFirmwareUpgradeDtoResponse`

NewBatchScheduleServerFirmwareUpgradeDtoResponseWithDefaults instantiates a new BatchScheduleServerFirmwareUpgradeDtoResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetFailed

`func (o *BatchScheduleServerFirmwareUpgradeDtoResponse) GetFailed() map[string]interface{}`

GetFailed returns the Failed field if non-nil, zero value otherwise.

### GetFailedOk

`func (o *BatchScheduleServerFirmwareUpgradeDtoResponse) GetFailedOk() (*map[string]interface{}, bool)`

GetFailedOk returns a tuple with the Failed field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFailed

`func (o *BatchScheduleServerFirmwareUpgradeDtoResponse) SetFailed(v map[string]interface{})`

SetFailed sets Failed field to given value.


### GetSuccessful

`func (o *BatchScheduleServerFirmwareUpgradeDtoResponse) GetSuccessful() []int64`

GetSuccessful returns the Successful field if non-nil, zero value otherwise.

### GetSuccessfulOk

`func (o *BatchScheduleServerFirmwareUpgradeDtoResponse) GetSuccessfulOk() (*[]int64, bool)`

GetSuccessfulOk returns a tuple with the Successful field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSuccessful

`func (o *BatchScheduleServerFirmwareUpgradeDtoResponse) SetSuccessful(v []int64)`

SetSuccessful sets Successful field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


