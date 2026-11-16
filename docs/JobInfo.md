# JobInfo

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**JobId** | Pointer to **int64** | The id of the job. | [optional] 
**JobGroupId** | Pointer to **int64** | The id of the job group. | [optional] 

## Methods

### NewJobInfo

`func NewJobInfo() *JobInfo`

NewJobInfo instantiates a new JobInfo object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewJobInfoWithDefaults

`func NewJobInfoWithDefaults() *JobInfo`

NewJobInfoWithDefaults instantiates a new JobInfo object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetJobId

`func (o *JobInfo) GetJobId() int64`

GetJobId returns the JobId field if non-nil, zero value otherwise.

### GetJobIdOk

`func (o *JobInfo) GetJobIdOk() (*int64, bool)`

GetJobIdOk returns a tuple with the JobId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetJobId

`func (o *JobInfo) SetJobId(v int64)`

SetJobId sets JobId field to given value.

### HasJobId

`func (o *JobInfo) HasJobId() bool`

HasJobId returns a boolean if a field has been set.

### GetJobGroupId

`func (o *JobInfo) GetJobGroupId() int64`

GetJobGroupId returns the JobGroupId field if non-nil, zero value otherwise.

### GetJobGroupIdOk

`func (o *JobInfo) GetJobGroupIdOk() (*int64, bool)`

GetJobGroupIdOk returns a tuple with the JobGroupId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetJobGroupId

`func (o *JobInfo) SetJobGroupId(v int64)`

SetJobGroupId sets JobGroupId field to given value.

### HasJobGroupId

`func (o *JobInfo) HasJobGroupId() bool`

HasJobGroupId returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


