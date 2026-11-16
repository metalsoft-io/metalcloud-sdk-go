# VMPoolPolicy

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**HealthMonitoringEnabled** | Pointer to **bool** | Whether periodic VM Pool health monitoring (checking VM Pool and its Hosts and raising health             state change events) is enabled for the site. Gates the site&#39;s system-defined VM Pool health poll             scheduled task. Defaults to true. | [optional] [default to true]

## Methods

### NewVMPoolPolicy

`func NewVMPoolPolicy() *VMPoolPolicy`

NewVMPoolPolicy instantiates a new VMPoolPolicy object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewVMPoolPolicyWithDefaults

`func NewVMPoolPolicyWithDefaults() *VMPoolPolicy`

NewVMPoolPolicyWithDefaults instantiates a new VMPoolPolicy object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetHealthMonitoringEnabled

`func (o *VMPoolPolicy) GetHealthMonitoringEnabled() bool`

GetHealthMonitoringEnabled returns the HealthMonitoringEnabled field if non-nil, zero value otherwise.

### GetHealthMonitoringEnabledOk

`func (o *VMPoolPolicy) GetHealthMonitoringEnabledOk() (*bool, bool)`

GetHealthMonitoringEnabledOk returns a tuple with the HealthMonitoringEnabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHealthMonitoringEnabled

`func (o *VMPoolPolicy) SetHealthMonitoringEnabled(v bool)`

SetHealthMonitoringEnabled sets HealthMonitoringEnabled field to given value.

### HasHealthMonitoringEnabled

`func (o *VMPoolPolicy) HasHealthMonitoringEnabled() bool`

HasHealthMonitoringEnabled returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


