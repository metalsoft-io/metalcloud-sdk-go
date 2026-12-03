# FirmwareJobInfo

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**JobId** | Pointer to **int64** | The id of the job. | [optional] 
**JobGroupId** | Pointer to **int64** | The id of the job group. | [optional] 
**RefusedComponents** | Pointer to [**[]FirmwareJobRefusal**](FirmwareJobRefusal.md) | Components left out of the upgrade by its safety checks, with the reason code of each. | [optional] 

## Methods

### NewFirmwareJobInfo

`func NewFirmwareJobInfo() *FirmwareJobInfo`

NewFirmwareJobInfo instantiates a new FirmwareJobInfo object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewFirmwareJobInfoWithDefaults

`func NewFirmwareJobInfoWithDefaults() *FirmwareJobInfo`

NewFirmwareJobInfoWithDefaults instantiates a new FirmwareJobInfo object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetJobId

`func (o *FirmwareJobInfo) GetJobId() int64`

GetJobId returns the JobId field if non-nil, zero value otherwise.

### GetJobIdOk

`func (o *FirmwareJobInfo) GetJobIdOk() (*int64, bool)`

GetJobIdOk returns a tuple with the JobId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetJobId

`func (o *FirmwareJobInfo) SetJobId(v int64)`

SetJobId sets JobId field to given value.

### HasJobId

`func (o *FirmwareJobInfo) HasJobId() bool`

HasJobId returns a boolean if a field has been set.

### GetJobGroupId

`func (o *FirmwareJobInfo) GetJobGroupId() int64`

GetJobGroupId returns the JobGroupId field if non-nil, zero value otherwise.

### GetJobGroupIdOk

`func (o *FirmwareJobInfo) GetJobGroupIdOk() (*int64, bool)`

GetJobGroupIdOk returns a tuple with the JobGroupId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetJobGroupId

`func (o *FirmwareJobInfo) SetJobGroupId(v int64)`

SetJobGroupId sets JobGroupId field to given value.

### HasJobGroupId

`func (o *FirmwareJobInfo) HasJobGroupId() bool`

HasJobGroupId returns a boolean if a field has been set.

### GetRefusedComponents

`func (o *FirmwareJobInfo) GetRefusedComponents() []FirmwareJobRefusal`

GetRefusedComponents returns the RefusedComponents field if non-nil, zero value otherwise.

### GetRefusedComponentsOk

`func (o *FirmwareJobInfo) GetRefusedComponentsOk() (*[]FirmwareJobRefusal, bool)`

GetRefusedComponentsOk returns a tuple with the RefusedComponents field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRefusedComponents

`func (o *FirmwareJobInfo) SetRefusedComponents(v []FirmwareJobRefusal)`

SetRefusedComponents sets RefusedComponents field to given value.

### HasRefusedComponents

`func (o *FirmwareJobInfo) HasRefusedComponents() bool`

HasRefusedComponents returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


