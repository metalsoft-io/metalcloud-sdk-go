# InfrastructureDeployServerDecision

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ServerId** | **int64** | Id of the flagged Server | 
**Action** | [**InfrastructureDeployServerAction**](InfrastructureDeployServerAction.md) | What the deployment does with the Server. Must be one of its allowedActions. | 
**ServerStatus** | [**ServerStatus**](ServerStatus.md) | The Server status the decision was made on, copied from the conflict response | 
**HealthState** | Pointer to [**NullableServerHealthState**](ServerHealthState.md) | The Server health state the decision was made on, copied from the conflict response | [optional] 

## Methods

### NewInfrastructureDeployServerDecision

`func NewInfrastructureDeployServerDecision(serverId int64, action InfrastructureDeployServerAction, serverStatus ServerStatus, ) *InfrastructureDeployServerDecision`

NewInfrastructureDeployServerDecision instantiates a new InfrastructureDeployServerDecision object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInfrastructureDeployServerDecisionWithDefaults

`func NewInfrastructureDeployServerDecisionWithDefaults() *InfrastructureDeployServerDecision`

NewInfrastructureDeployServerDecisionWithDefaults instantiates a new InfrastructureDeployServerDecision object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetServerId

`func (o *InfrastructureDeployServerDecision) GetServerId() int64`

GetServerId returns the ServerId field if non-nil, zero value otherwise.

### GetServerIdOk

`func (o *InfrastructureDeployServerDecision) GetServerIdOk() (*int64, bool)`

GetServerIdOk returns a tuple with the ServerId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetServerId

`func (o *InfrastructureDeployServerDecision) SetServerId(v int64)`

SetServerId sets ServerId field to given value.


### GetAction

`func (o *InfrastructureDeployServerDecision) GetAction() InfrastructureDeployServerAction`

GetAction returns the Action field if non-nil, zero value otherwise.

### GetActionOk

`func (o *InfrastructureDeployServerDecision) GetActionOk() (*InfrastructureDeployServerAction, bool)`

GetActionOk returns a tuple with the Action field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAction

`func (o *InfrastructureDeployServerDecision) SetAction(v InfrastructureDeployServerAction)`

SetAction sets Action field to given value.


### GetServerStatus

`func (o *InfrastructureDeployServerDecision) GetServerStatus() ServerStatus`

GetServerStatus returns the ServerStatus field if non-nil, zero value otherwise.

### GetServerStatusOk

`func (o *InfrastructureDeployServerDecision) GetServerStatusOk() (*ServerStatus, bool)`

GetServerStatusOk returns a tuple with the ServerStatus field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetServerStatus

`func (o *InfrastructureDeployServerDecision) SetServerStatus(v ServerStatus)`

SetServerStatus sets ServerStatus field to given value.


### GetHealthState

`func (o *InfrastructureDeployServerDecision) GetHealthState() ServerHealthState`

GetHealthState returns the HealthState field if non-nil, zero value otherwise.

### GetHealthStateOk

`func (o *InfrastructureDeployServerDecision) GetHealthStateOk() (*ServerHealthState, bool)`

GetHealthStateOk returns a tuple with the HealthState field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHealthState

`func (o *InfrastructureDeployServerDecision) SetHealthState(v ServerHealthState)`

SetHealthState sets HealthState field to given value.

### HasHealthState

`func (o *InfrastructureDeployServerDecision) HasHealthState() bool`

HasHealthState returns a boolean if a field has been set.

### SetHealthStateNil

`func (o *InfrastructureDeployServerDecision) SetHealthStateNil(b bool)`

 SetHealthStateNil sets the value for HealthState to be an explicit nil

### UnsetHealthState
`func (o *InfrastructureDeployServerDecision) UnsetHealthState()`

UnsetHealthState ensures that no value is present for HealthState, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


