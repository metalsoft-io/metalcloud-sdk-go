# ServerCleanupPolicy

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **int64** | Server cleanup policy id | 
**Label** | **string** | Server cleanup policy label | 
**CleanupDrivesForOobEnabledServer** | **float32** | Cleanup drives for oob enabled server | 
**ClearTpm** | **float32** | Whether to clear TPM | 
**RecreateRaid** | **float32** | Recreate raid | 
**ResetRaidControllers** | **float32** | Reset raid controllers to default | 
**DisableEmbeddedNics** | **float32** | Disable embedded nics | 
**ShutdownSwitchInterfaces** | Pointer to **float32** | Whether to shutdown the switch interfaces connected to the server when the server is not used | [optional] [default to 1]
**RaidOneDrive** | **string** | Raid one drive | 
**RaidTwoDrives** | **string** | Raid two drives | 
**RaidEvenNumberMoreThanTwoDrives** | **string** | Raid even number more than two drives | 
**RaidOddNumberMoreThanOneDrive** | **string** | Raid odd number more than one drive | 
**CreatedTimestamp** | **time.Time** | Created timestamp | 
**UpdatedTimestamp** | **time.Time** | Updated timestamp | 
**SkipRaidActions** | **[]string** | Skip raid actions | 
**Links** | Pointer to [**[]Link**](Link.md) | Reference links | [optional] 

## Methods

### NewServerCleanupPolicy

`func NewServerCleanupPolicy(id int64, label string, cleanupDrivesForOobEnabledServer float32, clearTpm float32, recreateRaid float32, resetRaidControllers float32, disableEmbeddedNics float32, raidOneDrive string, raidTwoDrives string, raidEvenNumberMoreThanTwoDrives string, raidOddNumberMoreThanOneDrive string, createdTimestamp time.Time, updatedTimestamp time.Time, skipRaidActions []string, ) *ServerCleanupPolicy`

NewServerCleanupPolicy instantiates a new ServerCleanupPolicy object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewServerCleanupPolicyWithDefaults

`func NewServerCleanupPolicyWithDefaults() *ServerCleanupPolicy`

NewServerCleanupPolicyWithDefaults instantiates a new ServerCleanupPolicy object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *ServerCleanupPolicy) GetId() int64`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *ServerCleanupPolicy) GetIdOk() (*int64, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *ServerCleanupPolicy) SetId(v int64)`

SetId sets Id field to given value.


### GetLabel

`func (o *ServerCleanupPolicy) GetLabel() string`

GetLabel returns the Label field if non-nil, zero value otherwise.

### GetLabelOk

`func (o *ServerCleanupPolicy) GetLabelOk() (*string, bool)`

GetLabelOk returns a tuple with the Label field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLabel

`func (o *ServerCleanupPolicy) SetLabel(v string)`

SetLabel sets Label field to given value.


### GetCleanupDrivesForOobEnabledServer

`func (o *ServerCleanupPolicy) GetCleanupDrivesForOobEnabledServer() float32`

GetCleanupDrivesForOobEnabledServer returns the CleanupDrivesForOobEnabledServer field if non-nil, zero value otherwise.

### GetCleanupDrivesForOobEnabledServerOk

`func (o *ServerCleanupPolicy) GetCleanupDrivesForOobEnabledServerOk() (*float32, bool)`

GetCleanupDrivesForOobEnabledServerOk returns a tuple with the CleanupDrivesForOobEnabledServer field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCleanupDrivesForOobEnabledServer

`func (o *ServerCleanupPolicy) SetCleanupDrivesForOobEnabledServer(v float32)`

SetCleanupDrivesForOobEnabledServer sets CleanupDrivesForOobEnabledServer field to given value.


### GetClearTpm

`func (o *ServerCleanupPolicy) GetClearTpm() float32`

GetClearTpm returns the ClearTpm field if non-nil, zero value otherwise.

### GetClearTpmOk

`func (o *ServerCleanupPolicy) GetClearTpmOk() (*float32, bool)`

GetClearTpmOk returns a tuple with the ClearTpm field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClearTpm

`func (o *ServerCleanupPolicy) SetClearTpm(v float32)`

SetClearTpm sets ClearTpm field to given value.


### GetRecreateRaid

`func (o *ServerCleanupPolicy) GetRecreateRaid() float32`

GetRecreateRaid returns the RecreateRaid field if non-nil, zero value otherwise.

### GetRecreateRaidOk

`func (o *ServerCleanupPolicy) GetRecreateRaidOk() (*float32, bool)`

GetRecreateRaidOk returns a tuple with the RecreateRaid field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRecreateRaid

`func (o *ServerCleanupPolicy) SetRecreateRaid(v float32)`

SetRecreateRaid sets RecreateRaid field to given value.


### GetResetRaidControllers

`func (o *ServerCleanupPolicy) GetResetRaidControllers() float32`

GetResetRaidControllers returns the ResetRaidControllers field if non-nil, zero value otherwise.

### GetResetRaidControllersOk

`func (o *ServerCleanupPolicy) GetResetRaidControllersOk() (*float32, bool)`

GetResetRaidControllersOk returns a tuple with the ResetRaidControllers field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetResetRaidControllers

`func (o *ServerCleanupPolicy) SetResetRaidControllers(v float32)`

SetResetRaidControllers sets ResetRaidControllers field to given value.


### GetDisableEmbeddedNics

`func (o *ServerCleanupPolicy) GetDisableEmbeddedNics() float32`

GetDisableEmbeddedNics returns the DisableEmbeddedNics field if non-nil, zero value otherwise.

### GetDisableEmbeddedNicsOk

`func (o *ServerCleanupPolicy) GetDisableEmbeddedNicsOk() (*float32, bool)`

GetDisableEmbeddedNicsOk returns a tuple with the DisableEmbeddedNics field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDisableEmbeddedNics

`func (o *ServerCleanupPolicy) SetDisableEmbeddedNics(v float32)`

SetDisableEmbeddedNics sets DisableEmbeddedNics field to given value.


### GetShutdownSwitchInterfaces

`func (o *ServerCleanupPolicy) GetShutdownSwitchInterfaces() float32`

GetShutdownSwitchInterfaces returns the ShutdownSwitchInterfaces field if non-nil, zero value otherwise.

### GetShutdownSwitchInterfacesOk

`func (o *ServerCleanupPolicy) GetShutdownSwitchInterfacesOk() (*float32, bool)`

GetShutdownSwitchInterfacesOk returns a tuple with the ShutdownSwitchInterfaces field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetShutdownSwitchInterfaces

`func (o *ServerCleanupPolicy) SetShutdownSwitchInterfaces(v float32)`

SetShutdownSwitchInterfaces sets ShutdownSwitchInterfaces field to given value.

### HasShutdownSwitchInterfaces

`func (o *ServerCleanupPolicy) HasShutdownSwitchInterfaces() bool`

HasShutdownSwitchInterfaces returns a boolean if a field has been set.

### GetRaidOneDrive

`func (o *ServerCleanupPolicy) GetRaidOneDrive() string`

GetRaidOneDrive returns the RaidOneDrive field if non-nil, zero value otherwise.

### GetRaidOneDriveOk

`func (o *ServerCleanupPolicy) GetRaidOneDriveOk() (*string, bool)`

GetRaidOneDriveOk returns a tuple with the RaidOneDrive field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRaidOneDrive

`func (o *ServerCleanupPolicy) SetRaidOneDrive(v string)`

SetRaidOneDrive sets RaidOneDrive field to given value.


### GetRaidTwoDrives

`func (o *ServerCleanupPolicy) GetRaidTwoDrives() string`

GetRaidTwoDrives returns the RaidTwoDrives field if non-nil, zero value otherwise.

### GetRaidTwoDrivesOk

`func (o *ServerCleanupPolicy) GetRaidTwoDrivesOk() (*string, bool)`

GetRaidTwoDrivesOk returns a tuple with the RaidTwoDrives field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRaidTwoDrives

`func (o *ServerCleanupPolicy) SetRaidTwoDrives(v string)`

SetRaidTwoDrives sets RaidTwoDrives field to given value.


### GetRaidEvenNumberMoreThanTwoDrives

`func (o *ServerCleanupPolicy) GetRaidEvenNumberMoreThanTwoDrives() string`

GetRaidEvenNumberMoreThanTwoDrives returns the RaidEvenNumberMoreThanTwoDrives field if non-nil, zero value otherwise.

### GetRaidEvenNumberMoreThanTwoDrivesOk

`func (o *ServerCleanupPolicy) GetRaidEvenNumberMoreThanTwoDrivesOk() (*string, bool)`

GetRaidEvenNumberMoreThanTwoDrivesOk returns a tuple with the RaidEvenNumberMoreThanTwoDrives field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRaidEvenNumberMoreThanTwoDrives

`func (o *ServerCleanupPolicy) SetRaidEvenNumberMoreThanTwoDrives(v string)`

SetRaidEvenNumberMoreThanTwoDrives sets RaidEvenNumberMoreThanTwoDrives field to given value.


### GetRaidOddNumberMoreThanOneDrive

`func (o *ServerCleanupPolicy) GetRaidOddNumberMoreThanOneDrive() string`

GetRaidOddNumberMoreThanOneDrive returns the RaidOddNumberMoreThanOneDrive field if non-nil, zero value otherwise.

### GetRaidOddNumberMoreThanOneDriveOk

`func (o *ServerCleanupPolicy) GetRaidOddNumberMoreThanOneDriveOk() (*string, bool)`

GetRaidOddNumberMoreThanOneDriveOk returns a tuple with the RaidOddNumberMoreThanOneDrive field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRaidOddNumberMoreThanOneDrive

`func (o *ServerCleanupPolicy) SetRaidOddNumberMoreThanOneDrive(v string)`

SetRaidOddNumberMoreThanOneDrive sets RaidOddNumberMoreThanOneDrive field to given value.


### GetCreatedTimestamp

`func (o *ServerCleanupPolicy) GetCreatedTimestamp() time.Time`

GetCreatedTimestamp returns the CreatedTimestamp field if non-nil, zero value otherwise.

### GetCreatedTimestampOk

`func (o *ServerCleanupPolicy) GetCreatedTimestampOk() (*time.Time, bool)`

GetCreatedTimestampOk returns a tuple with the CreatedTimestamp field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedTimestamp

`func (o *ServerCleanupPolicy) SetCreatedTimestamp(v time.Time)`

SetCreatedTimestamp sets CreatedTimestamp field to given value.


### GetUpdatedTimestamp

`func (o *ServerCleanupPolicy) GetUpdatedTimestamp() time.Time`

GetUpdatedTimestamp returns the UpdatedTimestamp field if non-nil, zero value otherwise.

### GetUpdatedTimestampOk

`func (o *ServerCleanupPolicy) GetUpdatedTimestampOk() (*time.Time, bool)`

GetUpdatedTimestampOk returns a tuple with the UpdatedTimestamp field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpdatedTimestamp

`func (o *ServerCleanupPolicy) SetUpdatedTimestamp(v time.Time)`

SetUpdatedTimestamp sets UpdatedTimestamp field to given value.


### GetSkipRaidActions

`func (o *ServerCleanupPolicy) GetSkipRaidActions() []string`

GetSkipRaidActions returns the SkipRaidActions field if non-nil, zero value otherwise.

### GetSkipRaidActionsOk

`func (o *ServerCleanupPolicy) GetSkipRaidActionsOk() (*[]string, bool)`

GetSkipRaidActionsOk returns a tuple with the SkipRaidActions field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSkipRaidActions

`func (o *ServerCleanupPolicy) SetSkipRaidActions(v []string)`

SetSkipRaidActions sets SkipRaidActions field to given value.


### GetLinks

`func (o *ServerCleanupPolicy) GetLinks() []Link`

GetLinks returns the Links field if non-nil, zero value otherwise.

### GetLinksOk

`func (o *ServerCleanupPolicy) GetLinksOk() (*[]Link, bool)`

GetLinksOk returns a tuple with the Links field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLinks

`func (o *ServerCleanupPolicy) SetLinks(v []Link)`

SetLinks sets Links field to given value.

### HasLinks

`func (o *ServerCleanupPolicy) HasLinks() bool`

HasLinks returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


