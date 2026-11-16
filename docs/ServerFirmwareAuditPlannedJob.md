# ServerFirmwareAuditPlannedJob

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ComponentIds** | **[]int64** | The components the job would update. | 
**ComponentNames** | **[]string** | Their names. | 
**TargetVersion** | **string** | The target version. | 
**BundleId** | Pointer to **string** | The firmware bundle, for a bundle step job. | [optional] 
**BundleName** | Pointer to **string** | The name of the bundle. | [optional] 
**StepIndex** | Pointer to **int32** | Position of the step job in the bundle, starting at 1. | [optional] 
**StepCount** | Pointer to **int32** | Number of step jobs of the bundle. | [optional] 
**StepIds** | Pointer to **[]string** | The manifest steps the job runs. | [optional] 
**Activations** | Pointer to **[]string** | How the step job activates the firmware, in order. | [optional] 

## Methods

### NewServerFirmwareAuditPlannedJob

`func NewServerFirmwareAuditPlannedJob(componentIds []int64, componentNames []string, targetVersion string, ) *ServerFirmwareAuditPlannedJob`

NewServerFirmwareAuditPlannedJob instantiates a new ServerFirmwareAuditPlannedJob object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewServerFirmwareAuditPlannedJobWithDefaults

`func NewServerFirmwareAuditPlannedJobWithDefaults() *ServerFirmwareAuditPlannedJob`

NewServerFirmwareAuditPlannedJobWithDefaults instantiates a new ServerFirmwareAuditPlannedJob object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetComponentIds

`func (o *ServerFirmwareAuditPlannedJob) GetComponentIds() []int64`

GetComponentIds returns the ComponentIds field if non-nil, zero value otherwise.

### GetComponentIdsOk

`func (o *ServerFirmwareAuditPlannedJob) GetComponentIdsOk() (*[]int64, bool)`

GetComponentIdsOk returns a tuple with the ComponentIds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetComponentIds

`func (o *ServerFirmwareAuditPlannedJob) SetComponentIds(v []int64)`

SetComponentIds sets ComponentIds field to given value.


### GetComponentNames

`func (o *ServerFirmwareAuditPlannedJob) GetComponentNames() []string`

GetComponentNames returns the ComponentNames field if non-nil, zero value otherwise.

### GetComponentNamesOk

`func (o *ServerFirmwareAuditPlannedJob) GetComponentNamesOk() (*[]string, bool)`

GetComponentNamesOk returns a tuple with the ComponentNames field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetComponentNames

`func (o *ServerFirmwareAuditPlannedJob) SetComponentNames(v []string)`

SetComponentNames sets ComponentNames field to given value.


### GetTargetVersion

`func (o *ServerFirmwareAuditPlannedJob) GetTargetVersion() string`

GetTargetVersion returns the TargetVersion field if non-nil, zero value otherwise.

### GetTargetVersionOk

`func (o *ServerFirmwareAuditPlannedJob) GetTargetVersionOk() (*string, bool)`

GetTargetVersionOk returns a tuple with the TargetVersion field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTargetVersion

`func (o *ServerFirmwareAuditPlannedJob) SetTargetVersion(v string)`

SetTargetVersion sets TargetVersion field to given value.


### GetBundleId

`func (o *ServerFirmwareAuditPlannedJob) GetBundleId() string`

GetBundleId returns the BundleId field if non-nil, zero value otherwise.

### GetBundleIdOk

`func (o *ServerFirmwareAuditPlannedJob) GetBundleIdOk() (*string, bool)`

GetBundleIdOk returns a tuple with the BundleId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBundleId

`func (o *ServerFirmwareAuditPlannedJob) SetBundleId(v string)`

SetBundleId sets BundleId field to given value.

### HasBundleId

`func (o *ServerFirmwareAuditPlannedJob) HasBundleId() bool`

HasBundleId returns a boolean if a field has been set.

### GetBundleName

`func (o *ServerFirmwareAuditPlannedJob) GetBundleName() string`

GetBundleName returns the BundleName field if non-nil, zero value otherwise.

### GetBundleNameOk

`func (o *ServerFirmwareAuditPlannedJob) GetBundleNameOk() (*string, bool)`

GetBundleNameOk returns a tuple with the BundleName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBundleName

`func (o *ServerFirmwareAuditPlannedJob) SetBundleName(v string)`

SetBundleName sets BundleName field to given value.

### HasBundleName

`func (o *ServerFirmwareAuditPlannedJob) HasBundleName() bool`

HasBundleName returns a boolean if a field has been set.

### GetStepIndex

`func (o *ServerFirmwareAuditPlannedJob) GetStepIndex() int32`

GetStepIndex returns the StepIndex field if non-nil, zero value otherwise.

### GetStepIndexOk

`func (o *ServerFirmwareAuditPlannedJob) GetStepIndexOk() (*int32, bool)`

GetStepIndexOk returns a tuple with the StepIndex field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStepIndex

`func (o *ServerFirmwareAuditPlannedJob) SetStepIndex(v int32)`

SetStepIndex sets StepIndex field to given value.

### HasStepIndex

`func (o *ServerFirmwareAuditPlannedJob) HasStepIndex() bool`

HasStepIndex returns a boolean if a field has been set.

### GetStepCount

`func (o *ServerFirmwareAuditPlannedJob) GetStepCount() int32`

GetStepCount returns the StepCount field if non-nil, zero value otherwise.

### GetStepCountOk

`func (o *ServerFirmwareAuditPlannedJob) GetStepCountOk() (*int32, bool)`

GetStepCountOk returns a tuple with the StepCount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStepCount

`func (o *ServerFirmwareAuditPlannedJob) SetStepCount(v int32)`

SetStepCount sets StepCount field to given value.

### HasStepCount

`func (o *ServerFirmwareAuditPlannedJob) HasStepCount() bool`

HasStepCount returns a boolean if a field has been set.

### GetStepIds

`func (o *ServerFirmwareAuditPlannedJob) GetStepIds() []string`

GetStepIds returns the StepIds field if non-nil, zero value otherwise.

### GetStepIdsOk

`func (o *ServerFirmwareAuditPlannedJob) GetStepIdsOk() (*[]string, bool)`

GetStepIdsOk returns a tuple with the StepIds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStepIds

`func (o *ServerFirmwareAuditPlannedJob) SetStepIds(v []string)`

SetStepIds sets StepIds field to given value.

### HasStepIds

`func (o *ServerFirmwareAuditPlannedJob) HasStepIds() bool`

HasStepIds returns a boolean if a field has been set.

### GetActivations

`func (o *ServerFirmwareAuditPlannedJob) GetActivations() []string`

GetActivations returns the Activations field if non-nil, zero value otherwise.

### GetActivationsOk

`func (o *ServerFirmwareAuditPlannedJob) GetActivationsOk() (*[]string, bool)`

GetActivationsOk returns a tuple with the Activations field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetActivations

`func (o *ServerFirmwareAuditPlannedJob) SetActivations(v []string)`

SetActivations sets Activations field to given value.

### HasActivations

`func (o *ServerFirmwareAuditPlannedJob) HasActivations() bool`

HasActivations returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


