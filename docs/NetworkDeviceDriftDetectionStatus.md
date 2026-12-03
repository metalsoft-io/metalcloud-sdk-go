# NetworkDeviceDriftDetectionStatus

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Enabled** | **bool** | Whether the network device&#39;s configuration backups run drift detection, given its own flags and its site&#39;s network device policy | 
**DisabledBy** | **NullableString** | What disables drift detection, the first that applies in this order: a missing site config, which stops the backups themselves; the site&#39;s network device policy turning off backups, then drift detection; the device turning off backups, then drift detection; no connected agent of the site, then none with command execution enabled, which the backups need to reach the device; a device status other than active; or a connectivity error, which keeps the device out of the scheduled backups. The site&#39;s settings come before the device&#39;s, as re-enabling the device alone would not turn drift detection back on, and all the settings come before the site&#39;s agents and the device&#39;s state, which only matter once the settings turn drift detection on. Null when drift detection is enabled. | 
**Message** | **NullableString** | A message to show the user, saying what disables drift detection and how to turn it back on. Null when drift detection is enabled. | 

## Methods

### NewNetworkDeviceDriftDetectionStatus

`func NewNetworkDeviceDriftDetectionStatus(enabled bool, disabledBy NullableString, message NullableString, ) *NetworkDeviceDriftDetectionStatus`

NewNetworkDeviceDriftDetectionStatus instantiates a new NetworkDeviceDriftDetectionStatus object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewNetworkDeviceDriftDetectionStatusWithDefaults

`func NewNetworkDeviceDriftDetectionStatusWithDefaults() *NetworkDeviceDriftDetectionStatus`

NewNetworkDeviceDriftDetectionStatusWithDefaults instantiates a new NetworkDeviceDriftDetectionStatus object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetEnabled

`func (o *NetworkDeviceDriftDetectionStatus) GetEnabled() bool`

GetEnabled returns the Enabled field if non-nil, zero value otherwise.

### GetEnabledOk

`func (o *NetworkDeviceDriftDetectionStatus) GetEnabledOk() (*bool, bool)`

GetEnabledOk returns a tuple with the Enabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnabled

`func (o *NetworkDeviceDriftDetectionStatus) SetEnabled(v bool)`

SetEnabled sets Enabled field to given value.


### GetDisabledBy

`func (o *NetworkDeviceDriftDetectionStatus) GetDisabledBy() string`

GetDisabledBy returns the DisabledBy field if non-nil, zero value otherwise.

### GetDisabledByOk

`func (o *NetworkDeviceDriftDetectionStatus) GetDisabledByOk() (*string, bool)`

GetDisabledByOk returns a tuple with the DisabledBy field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDisabledBy

`func (o *NetworkDeviceDriftDetectionStatus) SetDisabledBy(v string)`

SetDisabledBy sets DisabledBy field to given value.


### SetDisabledByNil

`func (o *NetworkDeviceDriftDetectionStatus) SetDisabledByNil(b bool)`

 SetDisabledByNil sets the value for DisabledBy to be an explicit nil

### UnsetDisabledBy
`func (o *NetworkDeviceDriftDetectionStatus) UnsetDisabledBy()`

UnsetDisabledBy ensures that no value is present for DisabledBy, not even an explicit nil
### GetMessage

`func (o *NetworkDeviceDriftDetectionStatus) GetMessage() string`

GetMessage returns the Message field if non-nil, zero value otherwise.

### GetMessageOk

`func (o *NetworkDeviceDriftDetectionStatus) GetMessageOk() (*string, bool)`

GetMessageOk returns a tuple with the Message field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMessage

`func (o *NetworkDeviceDriftDetectionStatus) SetMessage(v string)`

SetMessage sets Message field to given value.


### SetMessageNil

`func (o *NetworkDeviceDriftDetectionStatus) SetMessageNil(b bool)`

 SetMessageNil sets the value for Message to be an explicit nil

### UnsetMessage
`func (o *NetworkDeviceDriftDetectionStatus) UnsetMessage()`

UnsetMessage ensures that no value is present for Message, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


