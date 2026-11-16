# ServerInstanceDeploySkip

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**DeploymentId** | **int64** | Id of the deployment that decided to leave the Server untouched | 
**ServerId** | **int64** | Id of the Server that is being left untouched | 
**Reason** | **string** | Why the Server is being left untouched | 

## Methods

### NewServerInstanceDeploySkip

`func NewServerInstanceDeploySkip(deploymentId int64, serverId int64, reason string, ) *ServerInstanceDeploySkip`

NewServerInstanceDeploySkip instantiates a new ServerInstanceDeploySkip object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewServerInstanceDeploySkipWithDefaults

`func NewServerInstanceDeploySkipWithDefaults() *ServerInstanceDeploySkip`

NewServerInstanceDeploySkipWithDefaults instantiates a new ServerInstanceDeploySkip object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetDeploymentId

`func (o *ServerInstanceDeploySkip) GetDeploymentId() int64`

GetDeploymentId returns the DeploymentId field if non-nil, zero value otherwise.

### GetDeploymentIdOk

`func (o *ServerInstanceDeploySkip) GetDeploymentIdOk() (*int64, bool)`

GetDeploymentIdOk returns a tuple with the DeploymentId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDeploymentId

`func (o *ServerInstanceDeploySkip) SetDeploymentId(v int64)`

SetDeploymentId sets DeploymentId field to given value.


### GetServerId

`func (o *ServerInstanceDeploySkip) GetServerId() int64`

GetServerId returns the ServerId field if non-nil, zero value otherwise.

### GetServerIdOk

`func (o *ServerInstanceDeploySkip) GetServerIdOk() (*int64, bool)`

GetServerIdOk returns a tuple with the ServerId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetServerId

`func (o *ServerInstanceDeploySkip) SetServerId(v int64)`

SetServerId sets ServerId field to given value.


### GetReason

`func (o *ServerInstanceDeploySkip) GetReason() string`

GetReason returns the Reason field if non-nil, zero value otherwise.

### GetReasonOk

`func (o *ServerInstanceDeploySkip) GetReasonOk() (*string, bool)`

GetReasonOk returns a tuple with the Reason field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReason

`func (o *ServerInstanceDeploySkip) SetReason(v string)`

SetReason sets Reason field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


