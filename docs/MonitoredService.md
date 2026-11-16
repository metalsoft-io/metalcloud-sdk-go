# MonitoredService

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | **string** | Kubernetes service name, or service:port for a container of the ai-agent pod, e.g. ai-agent:monitoring-agent | 
**Status** | [**MonitoredServiceStatus**](MonitoredServiceStatus.md) |  | 
**StatusMessage** | Pointer to **NullableString** | The connection error or the failing readiness checks | [optional] 
**Version** | Pointer to **NullableString** | The version the service reports | [optional] 
**VersionMatches** | Pointer to **NullableBool** | Whether the service runs the license version, null when license runs a develop build | [optional] 
**StatusChangedAt** | **time.Time** | When the status last changed | 
**CheckedAt** | **time.Time** | When the service was last polled | 

## Methods

### NewMonitoredService

`func NewMonitoredService(name string, status MonitoredServiceStatus, statusChangedAt time.Time, checkedAt time.Time, ) *MonitoredService`

NewMonitoredService instantiates a new MonitoredService object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewMonitoredServiceWithDefaults

`func NewMonitoredServiceWithDefaults() *MonitoredService`

NewMonitoredServiceWithDefaults instantiates a new MonitoredService object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetName

`func (o *MonitoredService) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *MonitoredService) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *MonitoredService) SetName(v string)`

SetName sets Name field to given value.


### GetStatus

`func (o *MonitoredService) GetStatus() MonitoredServiceStatus`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *MonitoredService) GetStatusOk() (*MonitoredServiceStatus, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *MonitoredService) SetStatus(v MonitoredServiceStatus)`

SetStatus sets Status field to given value.


### GetStatusMessage

`func (o *MonitoredService) GetStatusMessage() string`

GetStatusMessage returns the StatusMessage field if non-nil, zero value otherwise.

### GetStatusMessageOk

`func (o *MonitoredService) GetStatusMessageOk() (*string, bool)`

GetStatusMessageOk returns a tuple with the StatusMessage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatusMessage

`func (o *MonitoredService) SetStatusMessage(v string)`

SetStatusMessage sets StatusMessage field to given value.

### HasStatusMessage

`func (o *MonitoredService) HasStatusMessage() bool`

HasStatusMessage returns a boolean if a field has been set.

### SetStatusMessageNil

`func (o *MonitoredService) SetStatusMessageNil(b bool)`

 SetStatusMessageNil sets the value for StatusMessage to be an explicit nil

### UnsetStatusMessage
`func (o *MonitoredService) UnsetStatusMessage()`

UnsetStatusMessage ensures that no value is present for StatusMessage, not even an explicit nil
### GetVersion

`func (o *MonitoredService) GetVersion() string`

GetVersion returns the Version field if non-nil, zero value otherwise.

### GetVersionOk

`func (o *MonitoredService) GetVersionOk() (*string, bool)`

GetVersionOk returns a tuple with the Version field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVersion

`func (o *MonitoredService) SetVersion(v string)`

SetVersion sets Version field to given value.

### HasVersion

`func (o *MonitoredService) HasVersion() bool`

HasVersion returns a boolean if a field has been set.

### SetVersionNil

`func (o *MonitoredService) SetVersionNil(b bool)`

 SetVersionNil sets the value for Version to be an explicit nil

### UnsetVersion
`func (o *MonitoredService) UnsetVersion()`

UnsetVersion ensures that no value is present for Version, not even an explicit nil
### GetVersionMatches

`func (o *MonitoredService) GetVersionMatches() bool`

GetVersionMatches returns the VersionMatches field if non-nil, zero value otherwise.

### GetVersionMatchesOk

`func (o *MonitoredService) GetVersionMatchesOk() (*bool, bool)`

GetVersionMatchesOk returns a tuple with the VersionMatches field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVersionMatches

`func (o *MonitoredService) SetVersionMatches(v bool)`

SetVersionMatches sets VersionMatches field to given value.

### HasVersionMatches

`func (o *MonitoredService) HasVersionMatches() bool`

HasVersionMatches returns a boolean if a field has been set.

### SetVersionMatchesNil

`func (o *MonitoredService) SetVersionMatchesNil(b bool)`

 SetVersionMatchesNil sets the value for VersionMatches to be an explicit nil

### UnsetVersionMatches
`func (o *MonitoredService) UnsetVersionMatches()`

UnsetVersionMatches ensures that no value is present for VersionMatches, not even an explicit nil
### GetStatusChangedAt

`func (o *MonitoredService) GetStatusChangedAt() time.Time`

GetStatusChangedAt returns the StatusChangedAt field if non-nil, zero value otherwise.

### GetStatusChangedAtOk

`func (o *MonitoredService) GetStatusChangedAtOk() (*time.Time, bool)`

GetStatusChangedAtOk returns a tuple with the StatusChangedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatusChangedAt

`func (o *MonitoredService) SetStatusChangedAt(v time.Time)`

SetStatusChangedAt sets StatusChangedAt field to given value.


### GetCheckedAt

`func (o *MonitoredService) GetCheckedAt() time.Time`

GetCheckedAt returns the CheckedAt field if non-nil, zero value otherwise.

### GetCheckedAtOk

`func (o *MonitoredService) GetCheckedAtOk() (*time.Time, bool)`

GetCheckedAtOk returns a tuple with the CheckedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCheckedAt

`func (o *MonitoredService) SetCheckedAt(v time.Time)`

SetCheckedAt sets CheckedAt field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


