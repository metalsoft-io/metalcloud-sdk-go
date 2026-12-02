# UpdateServer

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ServerTypeId** | Pointer to **int64** | The id of the server type. | [optional] 
**ManagementAddress** | Pointer to **string** | The Management Address of the server. | [optional] 
**RedfishPort** | Pointer to **NullableFloat32** | The port of the Redfish API on the server BMC. When not set, the default HTTPS port is used. | [optional] 
**Username** | Pointer to **string** | The username to use. | [optional] 
**Vendor** | Pointer to **string** | The vendor of the server. | [optional] 
**ServerCleanupPolicyId** | Pointer to **NullableInt64** | The cleanup policy id of the server. | [optional] 
**TargetFirmwareBaselineId** | Pointer to **NullableInt64** | The target firmware baseline id on the server. | [optional] 
**FirmwareBackupEnabled** | Pointer to **bool** | Whether firmware backup is enabled for this server. Combined with the site policy: the backup runs only when both allow it. Disabling it also stops drift detection. Defaults to true. | [optional] [default to true]
**FirmwareDriftDetectionEnabled** | Pointer to **bool** | Whether drift detection is enabled for this server. Gates both checks: the configuration drift alert (this snapshot against the previous one) and the firmware baseline check (installed versions against the baseline minimums). Combined with the site policy: a check runs only when both allow it. Requires firmwareBackupEnabled. Defaults to true. | [optional] [default to true]
**RegistrationProfileId** | Pointer to **int64** | The registration profile id of the server. | [optional] 
**ServerComments** | Pointer to **NullableString** | The comments of the server. | [optional] 
**ChassisRackId** | Pointer to **int64** | The chassis rack id of the server. | [optional] 
**RackName** | Pointer to **string** | The chassis rack name of the server. | [optional] 
**RackPositionUpperUnit** | Pointer to **string** | The chassis rack upper unit position of the server. | [optional] 
**RackPositionLowerUnit** | Pointer to **string** | The chassis rack lower unit position of the server. | [optional] 
**InventoryId** | Pointer to **string** | The inventory id of the server. | [optional] 
**Tags** | Pointer to **[]string** | Tags for the Server. | [optional] 
**ResourcePoolId** | Pointer to **NullableInt64** | Resource Pool ID | [optional] 
**HealthMonitoringEnabled** | Pointer to **bool** | Whether health monitoring is enabled for this server. Combined with the site policy: the server is polled only when both allow it. Defaults to true. | [optional] [default to true]
**FirmwareScheduledUpgradesEnabled** | Pointer to **bool** | Whether scheduled firmware upgrades are enabled for this server. Combined with the site policy: the server is upgraded automatically only when both allow it. Defaults to true. | [optional] [default to true]
**Password** | Pointer to **string** | The password to use. | [optional] 
**ServerStatus** | Pointer to **string** | The status of the server. | [optional] 
**ServerClass** | Pointer to **string** | The server class. | [optional] 
**DpuCredentials** | Pointer to [**[]ServerDPUCredentials**](ServerDPUCredentials.md) | DPU credentials. Only use if the server has a DPU installed. | [optional] 

## Methods

### NewUpdateServer

`func NewUpdateServer() *UpdateServer`

NewUpdateServer instantiates a new UpdateServer object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewUpdateServerWithDefaults

`func NewUpdateServerWithDefaults() *UpdateServer`

NewUpdateServerWithDefaults instantiates a new UpdateServer object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetServerTypeId

`func (o *UpdateServer) GetServerTypeId() int64`

GetServerTypeId returns the ServerTypeId field if non-nil, zero value otherwise.

### GetServerTypeIdOk

`func (o *UpdateServer) GetServerTypeIdOk() (*int64, bool)`

GetServerTypeIdOk returns a tuple with the ServerTypeId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetServerTypeId

`func (o *UpdateServer) SetServerTypeId(v int64)`

SetServerTypeId sets ServerTypeId field to given value.

### HasServerTypeId

`func (o *UpdateServer) HasServerTypeId() bool`

HasServerTypeId returns a boolean if a field has been set.

### GetManagementAddress

`func (o *UpdateServer) GetManagementAddress() string`

GetManagementAddress returns the ManagementAddress field if non-nil, zero value otherwise.

### GetManagementAddressOk

`func (o *UpdateServer) GetManagementAddressOk() (*string, bool)`

GetManagementAddressOk returns a tuple with the ManagementAddress field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetManagementAddress

`func (o *UpdateServer) SetManagementAddress(v string)`

SetManagementAddress sets ManagementAddress field to given value.

### HasManagementAddress

`func (o *UpdateServer) HasManagementAddress() bool`

HasManagementAddress returns a boolean if a field has been set.

### GetRedfishPort

`func (o *UpdateServer) GetRedfishPort() float32`

GetRedfishPort returns the RedfishPort field if non-nil, zero value otherwise.

### GetRedfishPortOk

`func (o *UpdateServer) GetRedfishPortOk() (*float32, bool)`

GetRedfishPortOk returns a tuple with the RedfishPort field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRedfishPort

`func (o *UpdateServer) SetRedfishPort(v float32)`

SetRedfishPort sets RedfishPort field to given value.

### HasRedfishPort

`func (o *UpdateServer) HasRedfishPort() bool`

HasRedfishPort returns a boolean if a field has been set.

### SetRedfishPortNil

`func (o *UpdateServer) SetRedfishPortNil(b bool)`

 SetRedfishPortNil sets the value for RedfishPort to be an explicit nil

### UnsetRedfishPort
`func (o *UpdateServer) UnsetRedfishPort()`

UnsetRedfishPort ensures that no value is present for RedfishPort, not even an explicit nil
### GetUsername

`func (o *UpdateServer) GetUsername() string`

GetUsername returns the Username field if non-nil, zero value otherwise.

### GetUsernameOk

`func (o *UpdateServer) GetUsernameOk() (*string, bool)`

GetUsernameOk returns a tuple with the Username field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUsername

`func (o *UpdateServer) SetUsername(v string)`

SetUsername sets Username field to given value.

### HasUsername

`func (o *UpdateServer) HasUsername() bool`

HasUsername returns a boolean if a field has been set.

### GetVendor

`func (o *UpdateServer) GetVendor() string`

GetVendor returns the Vendor field if non-nil, zero value otherwise.

### GetVendorOk

`func (o *UpdateServer) GetVendorOk() (*string, bool)`

GetVendorOk returns a tuple with the Vendor field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVendor

`func (o *UpdateServer) SetVendor(v string)`

SetVendor sets Vendor field to given value.

### HasVendor

`func (o *UpdateServer) HasVendor() bool`

HasVendor returns a boolean if a field has been set.

### GetServerCleanupPolicyId

`func (o *UpdateServer) GetServerCleanupPolicyId() int64`

GetServerCleanupPolicyId returns the ServerCleanupPolicyId field if non-nil, zero value otherwise.

### GetServerCleanupPolicyIdOk

`func (o *UpdateServer) GetServerCleanupPolicyIdOk() (*int64, bool)`

GetServerCleanupPolicyIdOk returns a tuple with the ServerCleanupPolicyId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetServerCleanupPolicyId

`func (o *UpdateServer) SetServerCleanupPolicyId(v int64)`

SetServerCleanupPolicyId sets ServerCleanupPolicyId field to given value.

### HasServerCleanupPolicyId

`func (o *UpdateServer) HasServerCleanupPolicyId() bool`

HasServerCleanupPolicyId returns a boolean if a field has been set.

### SetServerCleanupPolicyIdNil

`func (o *UpdateServer) SetServerCleanupPolicyIdNil(b bool)`

 SetServerCleanupPolicyIdNil sets the value for ServerCleanupPolicyId to be an explicit nil

### UnsetServerCleanupPolicyId
`func (o *UpdateServer) UnsetServerCleanupPolicyId()`

UnsetServerCleanupPolicyId ensures that no value is present for ServerCleanupPolicyId, not even an explicit nil
### GetTargetFirmwareBaselineId

`func (o *UpdateServer) GetTargetFirmwareBaselineId() int64`

GetTargetFirmwareBaselineId returns the TargetFirmwareBaselineId field if non-nil, zero value otherwise.

### GetTargetFirmwareBaselineIdOk

`func (o *UpdateServer) GetTargetFirmwareBaselineIdOk() (*int64, bool)`

GetTargetFirmwareBaselineIdOk returns a tuple with the TargetFirmwareBaselineId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTargetFirmwareBaselineId

`func (o *UpdateServer) SetTargetFirmwareBaselineId(v int64)`

SetTargetFirmwareBaselineId sets TargetFirmwareBaselineId field to given value.

### HasTargetFirmwareBaselineId

`func (o *UpdateServer) HasTargetFirmwareBaselineId() bool`

HasTargetFirmwareBaselineId returns a boolean if a field has been set.

### SetTargetFirmwareBaselineIdNil

`func (o *UpdateServer) SetTargetFirmwareBaselineIdNil(b bool)`

 SetTargetFirmwareBaselineIdNil sets the value for TargetFirmwareBaselineId to be an explicit nil

### UnsetTargetFirmwareBaselineId
`func (o *UpdateServer) UnsetTargetFirmwareBaselineId()`

UnsetTargetFirmwareBaselineId ensures that no value is present for TargetFirmwareBaselineId, not even an explicit nil
### GetFirmwareBackupEnabled

`func (o *UpdateServer) GetFirmwareBackupEnabled() bool`

GetFirmwareBackupEnabled returns the FirmwareBackupEnabled field if non-nil, zero value otherwise.

### GetFirmwareBackupEnabledOk

`func (o *UpdateServer) GetFirmwareBackupEnabledOk() (*bool, bool)`

GetFirmwareBackupEnabledOk returns a tuple with the FirmwareBackupEnabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFirmwareBackupEnabled

`func (o *UpdateServer) SetFirmwareBackupEnabled(v bool)`

SetFirmwareBackupEnabled sets FirmwareBackupEnabled field to given value.

### HasFirmwareBackupEnabled

`func (o *UpdateServer) HasFirmwareBackupEnabled() bool`

HasFirmwareBackupEnabled returns a boolean if a field has been set.

### GetFirmwareDriftDetectionEnabled

`func (o *UpdateServer) GetFirmwareDriftDetectionEnabled() bool`

GetFirmwareDriftDetectionEnabled returns the FirmwareDriftDetectionEnabled field if non-nil, zero value otherwise.

### GetFirmwareDriftDetectionEnabledOk

`func (o *UpdateServer) GetFirmwareDriftDetectionEnabledOk() (*bool, bool)`

GetFirmwareDriftDetectionEnabledOk returns a tuple with the FirmwareDriftDetectionEnabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFirmwareDriftDetectionEnabled

`func (o *UpdateServer) SetFirmwareDriftDetectionEnabled(v bool)`

SetFirmwareDriftDetectionEnabled sets FirmwareDriftDetectionEnabled field to given value.

### HasFirmwareDriftDetectionEnabled

`func (o *UpdateServer) HasFirmwareDriftDetectionEnabled() bool`

HasFirmwareDriftDetectionEnabled returns a boolean if a field has been set.

### GetRegistrationProfileId

`func (o *UpdateServer) GetRegistrationProfileId() int64`

GetRegistrationProfileId returns the RegistrationProfileId field if non-nil, zero value otherwise.

### GetRegistrationProfileIdOk

`func (o *UpdateServer) GetRegistrationProfileIdOk() (*int64, bool)`

GetRegistrationProfileIdOk returns a tuple with the RegistrationProfileId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRegistrationProfileId

`func (o *UpdateServer) SetRegistrationProfileId(v int64)`

SetRegistrationProfileId sets RegistrationProfileId field to given value.

### HasRegistrationProfileId

`func (o *UpdateServer) HasRegistrationProfileId() bool`

HasRegistrationProfileId returns a boolean if a field has been set.

### GetServerComments

`func (o *UpdateServer) GetServerComments() string`

GetServerComments returns the ServerComments field if non-nil, zero value otherwise.

### GetServerCommentsOk

`func (o *UpdateServer) GetServerCommentsOk() (*string, bool)`

GetServerCommentsOk returns a tuple with the ServerComments field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetServerComments

`func (o *UpdateServer) SetServerComments(v string)`

SetServerComments sets ServerComments field to given value.

### HasServerComments

`func (o *UpdateServer) HasServerComments() bool`

HasServerComments returns a boolean if a field has been set.

### SetServerCommentsNil

`func (o *UpdateServer) SetServerCommentsNil(b bool)`

 SetServerCommentsNil sets the value for ServerComments to be an explicit nil

### UnsetServerComments
`func (o *UpdateServer) UnsetServerComments()`

UnsetServerComments ensures that no value is present for ServerComments, not even an explicit nil
### GetChassisRackId

`func (o *UpdateServer) GetChassisRackId() int64`

GetChassisRackId returns the ChassisRackId field if non-nil, zero value otherwise.

### GetChassisRackIdOk

`func (o *UpdateServer) GetChassisRackIdOk() (*int64, bool)`

GetChassisRackIdOk returns a tuple with the ChassisRackId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetChassisRackId

`func (o *UpdateServer) SetChassisRackId(v int64)`

SetChassisRackId sets ChassisRackId field to given value.

### HasChassisRackId

`func (o *UpdateServer) HasChassisRackId() bool`

HasChassisRackId returns a boolean if a field has been set.

### GetRackName

`func (o *UpdateServer) GetRackName() string`

GetRackName returns the RackName field if non-nil, zero value otherwise.

### GetRackNameOk

`func (o *UpdateServer) GetRackNameOk() (*string, bool)`

GetRackNameOk returns a tuple with the RackName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRackName

`func (o *UpdateServer) SetRackName(v string)`

SetRackName sets RackName field to given value.

### HasRackName

`func (o *UpdateServer) HasRackName() bool`

HasRackName returns a boolean if a field has been set.

### GetRackPositionUpperUnit

`func (o *UpdateServer) GetRackPositionUpperUnit() string`

GetRackPositionUpperUnit returns the RackPositionUpperUnit field if non-nil, zero value otherwise.

### GetRackPositionUpperUnitOk

`func (o *UpdateServer) GetRackPositionUpperUnitOk() (*string, bool)`

GetRackPositionUpperUnitOk returns a tuple with the RackPositionUpperUnit field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRackPositionUpperUnit

`func (o *UpdateServer) SetRackPositionUpperUnit(v string)`

SetRackPositionUpperUnit sets RackPositionUpperUnit field to given value.

### HasRackPositionUpperUnit

`func (o *UpdateServer) HasRackPositionUpperUnit() bool`

HasRackPositionUpperUnit returns a boolean if a field has been set.

### GetRackPositionLowerUnit

`func (o *UpdateServer) GetRackPositionLowerUnit() string`

GetRackPositionLowerUnit returns the RackPositionLowerUnit field if non-nil, zero value otherwise.

### GetRackPositionLowerUnitOk

`func (o *UpdateServer) GetRackPositionLowerUnitOk() (*string, bool)`

GetRackPositionLowerUnitOk returns a tuple with the RackPositionLowerUnit field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRackPositionLowerUnit

`func (o *UpdateServer) SetRackPositionLowerUnit(v string)`

SetRackPositionLowerUnit sets RackPositionLowerUnit field to given value.

### HasRackPositionLowerUnit

`func (o *UpdateServer) HasRackPositionLowerUnit() bool`

HasRackPositionLowerUnit returns a boolean if a field has been set.

### GetInventoryId

`func (o *UpdateServer) GetInventoryId() string`

GetInventoryId returns the InventoryId field if non-nil, zero value otherwise.

### GetInventoryIdOk

`func (o *UpdateServer) GetInventoryIdOk() (*string, bool)`

GetInventoryIdOk returns a tuple with the InventoryId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInventoryId

`func (o *UpdateServer) SetInventoryId(v string)`

SetInventoryId sets InventoryId field to given value.

### HasInventoryId

`func (o *UpdateServer) HasInventoryId() bool`

HasInventoryId returns a boolean if a field has been set.

### GetTags

`func (o *UpdateServer) GetTags() []string`

GetTags returns the Tags field if non-nil, zero value otherwise.

### GetTagsOk

`func (o *UpdateServer) GetTagsOk() (*[]string, bool)`

GetTagsOk returns a tuple with the Tags field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTags

`func (o *UpdateServer) SetTags(v []string)`

SetTags sets Tags field to given value.

### HasTags

`func (o *UpdateServer) HasTags() bool`

HasTags returns a boolean if a field has been set.

### GetResourcePoolId

`func (o *UpdateServer) GetResourcePoolId() int64`

GetResourcePoolId returns the ResourcePoolId field if non-nil, zero value otherwise.

### GetResourcePoolIdOk

`func (o *UpdateServer) GetResourcePoolIdOk() (*int64, bool)`

GetResourcePoolIdOk returns a tuple with the ResourcePoolId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetResourcePoolId

`func (o *UpdateServer) SetResourcePoolId(v int64)`

SetResourcePoolId sets ResourcePoolId field to given value.

### HasResourcePoolId

`func (o *UpdateServer) HasResourcePoolId() bool`

HasResourcePoolId returns a boolean if a field has been set.

### SetResourcePoolIdNil

`func (o *UpdateServer) SetResourcePoolIdNil(b bool)`

 SetResourcePoolIdNil sets the value for ResourcePoolId to be an explicit nil

### UnsetResourcePoolId
`func (o *UpdateServer) UnsetResourcePoolId()`

UnsetResourcePoolId ensures that no value is present for ResourcePoolId, not even an explicit nil
### GetHealthMonitoringEnabled

`func (o *UpdateServer) GetHealthMonitoringEnabled() bool`

GetHealthMonitoringEnabled returns the HealthMonitoringEnabled field if non-nil, zero value otherwise.

### GetHealthMonitoringEnabledOk

`func (o *UpdateServer) GetHealthMonitoringEnabledOk() (*bool, bool)`

GetHealthMonitoringEnabledOk returns a tuple with the HealthMonitoringEnabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHealthMonitoringEnabled

`func (o *UpdateServer) SetHealthMonitoringEnabled(v bool)`

SetHealthMonitoringEnabled sets HealthMonitoringEnabled field to given value.

### HasHealthMonitoringEnabled

`func (o *UpdateServer) HasHealthMonitoringEnabled() bool`

HasHealthMonitoringEnabled returns a boolean if a field has been set.

### GetFirmwareScheduledUpgradesEnabled

`func (o *UpdateServer) GetFirmwareScheduledUpgradesEnabled() bool`

GetFirmwareScheduledUpgradesEnabled returns the FirmwareScheduledUpgradesEnabled field if non-nil, zero value otherwise.

### GetFirmwareScheduledUpgradesEnabledOk

`func (o *UpdateServer) GetFirmwareScheduledUpgradesEnabledOk() (*bool, bool)`

GetFirmwareScheduledUpgradesEnabledOk returns a tuple with the FirmwareScheduledUpgradesEnabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFirmwareScheduledUpgradesEnabled

`func (o *UpdateServer) SetFirmwareScheduledUpgradesEnabled(v bool)`

SetFirmwareScheduledUpgradesEnabled sets FirmwareScheduledUpgradesEnabled field to given value.

### HasFirmwareScheduledUpgradesEnabled

`func (o *UpdateServer) HasFirmwareScheduledUpgradesEnabled() bool`

HasFirmwareScheduledUpgradesEnabled returns a boolean if a field has been set.

### GetPassword

`func (o *UpdateServer) GetPassword() string`

GetPassword returns the Password field if non-nil, zero value otherwise.

### GetPasswordOk

`func (o *UpdateServer) GetPasswordOk() (*string, bool)`

GetPasswordOk returns a tuple with the Password field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPassword

`func (o *UpdateServer) SetPassword(v string)`

SetPassword sets Password field to given value.

### HasPassword

`func (o *UpdateServer) HasPassword() bool`

HasPassword returns a boolean if a field has been set.

### GetServerStatus

`func (o *UpdateServer) GetServerStatus() string`

GetServerStatus returns the ServerStatus field if non-nil, zero value otherwise.

### GetServerStatusOk

`func (o *UpdateServer) GetServerStatusOk() (*string, bool)`

GetServerStatusOk returns a tuple with the ServerStatus field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetServerStatus

`func (o *UpdateServer) SetServerStatus(v string)`

SetServerStatus sets ServerStatus field to given value.

### HasServerStatus

`func (o *UpdateServer) HasServerStatus() bool`

HasServerStatus returns a boolean if a field has been set.

### GetServerClass

`func (o *UpdateServer) GetServerClass() string`

GetServerClass returns the ServerClass field if non-nil, zero value otherwise.

### GetServerClassOk

`func (o *UpdateServer) GetServerClassOk() (*string, bool)`

GetServerClassOk returns a tuple with the ServerClass field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetServerClass

`func (o *UpdateServer) SetServerClass(v string)`

SetServerClass sets ServerClass field to given value.

### HasServerClass

`func (o *UpdateServer) HasServerClass() bool`

HasServerClass returns a boolean if a field has been set.

### GetDpuCredentials

`func (o *UpdateServer) GetDpuCredentials() []ServerDPUCredentials`

GetDpuCredentials returns the DpuCredentials field if non-nil, zero value otherwise.

### GetDpuCredentialsOk

`func (o *UpdateServer) GetDpuCredentialsOk() (*[]ServerDPUCredentials, bool)`

GetDpuCredentialsOk returns a tuple with the DpuCredentials field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDpuCredentials

`func (o *UpdateServer) SetDpuCredentials(v []ServerDPUCredentials)`

SetDpuCredentials sets DpuCredentials field to given value.

### HasDpuCredentials

`func (o *UpdateServer) HasDpuCredentials() bool`

HasDpuCredentials returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


