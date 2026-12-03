# ServerFirmwareAuditPreflight

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**CheckedAt** | **time.Time** | When the checks ran. | 
**JobRefused** | **bool** | True when an upgrade started now would be refused as a whole: the server status, another firmware job, or every component refused. | 
**Checks** | [**[]FirmwareCheckResult**](FirmwareCheckResult.md) | The checks of the whole job: the server status and no other firmware job. | 
**Refusals** | [**[]FirmwareJobRefusal**](FirmwareJobRefusal.md) | The components that would be left out, with why; each component also lists its own checks. | 
**Warnings** | **[]string** | Checks that could not be made; they do not refuse the job. | 
**PlannedJobs** | [**[]ServerFirmwareAuditPlannedJob**](ServerFirmwareAuditPlannedJob.md) | The jobs an upgrade would run, in order, for the components with a target version that pass the checks; listed even when jobRefused, to show the plan once the job-wide refusal is fixed. | 

## Methods

### NewServerFirmwareAuditPreflight

`func NewServerFirmwareAuditPreflight(checkedAt time.Time, jobRefused bool, checks []FirmwareCheckResult, refusals []FirmwareJobRefusal, warnings []string, plannedJobs []ServerFirmwareAuditPlannedJob, ) *ServerFirmwareAuditPreflight`

NewServerFirmwareAuditPreflight instantiates a new ServerFirmwareAuditPreflight object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewServerFirmwareAuditPreflightWithDefaults

`func NewServerFirmwareAuditPreflightWithDefaults() *ServerFirmwareAuditPreflight`

NewServerFirmwareAuditPreflightWithDefaults instantiates a new ServerFirmwareAuditPreflight object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetCheckedAt

`func (o *ServerFirmwareAuditPreflight) GetCheckedAt() time.Time`

GetCheckedAt returns the CheckedAt field if non-nil, zero value otherwise.

### GetCheckedAtOk

`func (o *ServerFirmwareAuditPreflight) GetCheckedAtOk() (*time.Time, bool)`

GetCheckedAtOk returns a tuple with the CheckedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCheckedAt

`func (o *ServerFirmwareAuditPreflight) SetCheckedAt(v time.Time)`

SetCheckedAt sets CheckedAt field to given value.


### GetJobRefused

`func (o *ServerFirmwareAuditPreflight) GetJobRefused() bool`

GetJobRefused returns the JobRefused field if non-nil, zero value otherwise.

### GetJobRefusedOk

`func (o *ServerFirmwareAuditPreflight) GetJobRefusedOk() (*bool, bool)`

GetJobRefusedOk returns a tuple with the JobRefused field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetJobRefused

`func (o *ServerFirmwareAuditPreflight) SetJobRefused(v bool)`

SetJobRefused sets JobRefused field to given value.


### GetChecks

`func (o *ServerFirmwareAuditPreflight) GetChecks() []FirmwareCheckResult`

GetChecks returns the Checks field if non-nil, zero value otherwise.

### GetChecksOk

`func (o *ServerFirmwareAuditPreflight) GetChecksOk() (*[]FirmwareCheckResult, bool)`

GetChecksOk returns a tuple with the Checks field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetChecks

`func (o *ServerFirmwareAuditPreflight) SetChecks(v []FirmwareCheckResult)`

SetChecks sets Checks field to given value.


### GetRefusals

`func (o *ServerFirmwareAuditPreflight) GetRefusals() []FirmwareJobRefusal`

GetRefusals returns the Refusals field if non-nil, zero value otherwise.

### GetRefusalsOk

`func (o *ServerFirmwareAuditPreflight) GetRefusalsOk() (*[]FirmwareJobRefusal, bool)`

GetRefusalsOk returns a tuple with the Refusals field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRefusals

`func (o *ServerFirmwareAuditPreflight) SetRefusals(v []FirmwareJobRefusal)`

SetRefusals sets Refusals field to given value.


### GetWarnings

`func (o *ServerFirmwareAuditPreflight) GetWarnings() []string`

GetWarnings returns the Warnings field if non-nil, zero value otherwise.

### GetWarningsOk

`func (o *ServerFirmwareAuditPreflight) GetWarningsOk() (*[]string, bool)`

GetWarningsOk returns a tuple with the Warnings field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWarnings

`func (o *ServerFirmwareAuditPreflight) SetWarnings(v []string)`

SetWarnings sets Warnings field to given value.


### GetPlannedJobs

`func (o *ServerFirmwareAuditPreflight) GetPlannedJobs() []ServerFirmwareAuditPlannedJob`

GetPlannedJobs returns the PlannedJobs field if non-nil, zero value otherwise.

### GetPlannedJobsOk

`func (o *ServerFirmwareAuditPreflight) GetPlannedJobsOk() (*[]ServerFirmwareAuditPlannedJob, bool)`

GetPlannedJobsOk returns a tuple with the PlannedJobs field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPlannedJobs

`func (o *ServerFirmwareAuditPreflight) SetPlannedJobs(v []ServerFirmwareAuditPlannedJob)`

SetPlannedJobs sets PlannedJobs field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


