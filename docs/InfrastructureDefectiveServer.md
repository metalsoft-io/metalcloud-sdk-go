# InfrastructureDefectiveServer

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ServerInstanceId** | **int64** | Id of the Server Instance | 
**ServerInstanceLabel** | **string** | Label of the Server Instance | 
**ServerId** | **int64** | Id of the Server | 
**ServerStatus** | [**ServerStatus**](ServerStatus.md) | Status of the Server | 
**HealthState** | Pointer to [**NullableServerHealthState**](ServerHealthState.md) | Last polled health state of the Server, null if it has never been polled | [optional] 
**HealthLastCheckedTimestamp** | Pointer to **NullableString** | When the health state was last checked, null if it has never been polled | [optional] 
**HealthDetails** | Pointer to **[]string** | Health messages reported by the Server, as reported | [optional] 
**Reason** | **string** | Why the Server is flagged | 
**AllowedActions** | [**[]InfrastructureDeployServerAction**](InfrastructureDeployServerAction.md) | Actions a decision may choose for this Server. Defective or failed Servers can only be skipped. | 

## Methods

### NewInfrastructureDefectiveServer

`func NewInfrastructureDefectiveServer(serverInstanceId int64, serverInstanceLabel string, serverId int64, serverStatus ServerStatus, reason string, allowedActions []InfrastructureDeployServerAction, ) *InfrastructureDefectiveServer`

NewInfrastructureDefectiveServer instantiates a new InfrastructureDefectiveServer object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInfrastructureDefectiveServerWithDefaults

`func NewInfrastructureDefectiveServerWithDefaults() *InfrastructureDefectiveServer`

NewInfrastructureDefectiveServerWithDefaults instantiates a new InfrastructureDefectiveServer object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetServerInstanceId

`func (o *InfrastructureDefectiveServer) GetServerInstanceId() int64`

GetServerInstanceId returns the ServerInstanceId field if non-nil, zero value otherwise.

### GetServerInstanceIdOk

`func (o *InfrastructureDefectiveServer) GetServerInstanceIdOk() (*int64, bool)`

GetServerInstanceIdOk returns a tuple with the ServerInstanceId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetServerInstanceId

`func (o *InfrastructureDefectiveServer) SetServerInstanceId(v int64)`

SetServerInstanceId sets ServerInstanceId field to given value.


### GetServerInstanceLabel

`func (o *InfrastructureDefectiveServer) GetServerInstanceLabel() string`

GetServerInstanceLabel returns the ServerInstanceLabel field if non-nil, zero value otherwise.

### GetServerInstanceLabelOk

`func (o *InfrastructureDefectiveServer) GetServerInstanceLabelOk() (*string, bool)`

GetServerInstanceLabelOk returns a tuple with the ServerInstanceLabel field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetServerInstanceLabel

`func (o *InfrastructureDefectiveServer) SetServerInstanceLabel(v string)`

SetServerInstanceLabel sets ServerInstanceLabel field to given value.


### GetServerId

`func (o *InfrastructureDefectiveServer) GetServerId() int64`

GetServerId returns the ServerId field if non-nil, zero value otherwise.

### GetServerIdOk

`func (o *InfrastructureDefectiveServer) GetServerIdOk() (*int64, bool)`

GetServerIdOk returns a tuple with the ServerId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetServerId

`func (o *InfrastructureDefectiveServer) SetServerId(v int64)`

SetServerId sets ServerId field to given value.


### GetServerStatus

`func (o *InfrastructureDefectiveServer) GetServerStatus() ServerStatus`

GetServerStatus returns the ServerStatus field if non-nil, zero value otherwise.

### GetServerStatusOk

`func (o *InfrastructureDefectiveServer) GetServerStatusOk() (*ServerStatus, bool)`

GetServerStatusOk returns a tuple with the ServerStatus field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetServerStatus

`func (o *InfrastructureDefectiveServer) SetServerStatus(v ServerStatus)`

SetServerStatus sets ServerStatus field to given value.


### GetHealthState

`func (o *InfrastructureDefectiveServer) GetHealthState() ServerHealthState`

GetHealthState returns the HealthState field if non-nil, zero value otherwise.

### GetHealthStateOk

`func (o *InfrastructureDefectiveServer) GetHealthStateOk() (*ServerHealthState, bool)`

GetHealthStateOk returns a tuple with the HealthState field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHealthState

`func (o *InfrastructureDefectiveServer) SetHealthState(v ServerHealthState)`

SetHealthState sets HealthState field to given value.

### HasHealthState

`func (o *InfrastructureDefectiveServer) HasHealthState() bool`

HasHealthState returns a boolean if a field has been set.

### SetHealthStateNil

`func (o *InfrastructureDefectiveServer) SetHealthStateNil(b bool)`

 SetHealthStateNil sets the value for HealthState to be an explicit nil

### UnsetHealthState
`func (o *InfrastructureDefectiveServer) UnsetHealthState()`

UnsetHealthState ensures that no value is present for HealthState, not even an explicit nil
### GetHealthLastCheckedTimestamp

`func (o *InfrastructureDefectiveServer) GetHealthLastCheckedTimestamp() string`

GetHealthLastCheckedTimestamp returns the HealthLastCheckedTimestamp field if non-nil, zero value otherwise.

### GetHealthLastCheckedTimestampOk

`func (o *InfrastructureDefectiveServer) GetHealthLastCheckedTimestampOk() (*string, bool)`

GetHealthLastCheckedTimestampOk returns a tuple with the HealthLastCheckedTimestamp field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHealthLastCheckedTimestamp

`func (o *InfrastructureDefectiveServer) SetHealthLastCheckedTimestamp(v string)`

SetHealthLastCheckedTimestamp sets HealthLastCheckedTimestamp field to given value.

### HasHealthLastCheckedTimestamp

`func (o *InfrastructureDefectiveServer) HasHealthLastCheckedTimestamp() bool`

HasHealthLastCheckedTimestamp returns a boolean if a field has been set.

### SetHealthLastCheckedTimestampNil

`func (o *InfrastructureDefectiveServer) SetHealthLastCheckedTimestampNil(b bool)`

 SetHealthLastCheckedTimestampNil sets the value for HealthLastCheckedTimestamp to be an explicit nil

### UnsetHealthLastCheckedTimestamp
`func (o *InfrastructureDefectiveServer) UnsetHealthLastCheckedTimestamp()`

UnsetHealthLastCheckedTimestamp ensures that no value is present for HealthLastCheckedTimestamp, not even an explicit nil
### GetHealthDetails

`func (o *InfrastructureDefectiveServer) GetHealthDetails() []string`

GetHealthDetails returns the HealthDetails field if non-nil, zero value otherwise.

### GetHealthDetailsOk

`func (o *InfrastructureDefectiveServer) GetHealthDetailsOk() (*[]string, bool)`

GetHealthDetailsOk returns a tuple with the HealthDetails field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHealthDetails

`func (o *InfrastructureDefectiveServer) SetHealthDetails(v []string)`

SetHealthDetails sets HealthDetails field to given value.

### HasHealthDetails

`func (o *InfrastructureDefectiveServer) HasHealthDetails() bool`

HasHealthDetails returns a boolean if a field has been set.

### SetHealthDetailsNil

`func (o *InfrastructureDefectiveServer) SetHealthDetailsNil(b bool)`

 SetHealthDetailsNil sets the value for HealthDetails to be an explicit nil

### UnsetHealthDetails
`func (o *InfrastructureDefectiveServer) UnsetHealthDetails()`

UnsetHealthDetails ensures that no value is present for HealthDetails, not even an explicit nil
### GetReason

`func (o *InfrastructureDefectiveServer) GetReason() string`

GetReason returns the Reason field if non-nil, zero value otherwise.

### GetReasonOk

`func (o *InfrastructureDefectiveServer) GetReasonOk() (*string, bool)`

GetReasonOk returns a tuple with the Reason field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReason

`func (o *InfrastructureDefectiveServer) SetReason(v string)`

SetReason sets Reason field to given value.


### GetAllowedActions

`func (o *InfrastructureDefectiveServer) GetAllowedActions() []InfrastructureDeployServerAction`

GetAllowedActions returns the AllowedActions field if non-nil, zero value otherwise.

### GetAllowedActionsOk

`func (o *InfrastructureDefectiveServer) GetAllowedActionsOk() (*[]InfrastructureDeployServerAction, bool)`

GetAllowedActionsOk returns a tuple with the AllowedActions field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAllowedActions

`func (o *InfrastructureDefectiveServer) SetAllowedActions(v []InfrastructureDeployServerAction)`

SetAllowedActions sets AllowedActions field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


