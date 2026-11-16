# ServerReplacement

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**InstanceId** | **int64** | The instance whose server is replaced. | 
**ReplacedServerId** | **int64** | The server being replaced. | 
**ReplacementServerId** | **int64** | The server replacing it. | 
**JobGroupId** | Pointer to **int64** | The job group of the infrastructure deploy that moves the instance. | [optional] 

## Methods

### NewServerReplacement

`func NewServerReplacement(instanceId int64, replacedServerId int64, replacementServerId int64, ) *ServerReplacement`

NewServerReplacement instantiates a new ServerReplacement object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewServerReplacementWithDefaults

`func NewServerReplacementWithDefaults() *ServerReplacement`

NewServerReplacementWithDefaults instantiates a new ServerReplacement object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetInstanceId

`func (o *ServerReplacement) GetInstanceId() int64`

GetInstanceId returns the InstanceId field if non-nil, zero value otherwise.

### GetInstanceIdOk

`func (o *ServerReplacement) GetInstanceIdOk() (*int64, bool)`

GetInstanceIdOk returns a tuple with the InstanceId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInstanceId

`func (o *ServerReplacement) SetInstanceId(v int64)`

SetInstanceId sets InstanceId field to given value.


### GetReplacedServerId

`func (o *ServerReplacement) GetReplacedServerId() int64`

GetReplacedServerId returns the ReplacedServerId field if non-nil, zero value otherwise.

### GetReplacedServerIdOk

`func (o *ServerReplacement) GetReplacedServerIdOk() (*int64, bool)`

GetReplacedServerIdOk returns a tuple with the ReplacedServerId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReplacedServerId

`func (o *ServerReplacement) SetReplacedServerId(v int64)`

SetReplacedServerId sets ReplacedServerId field to given value.


### GetReplacementServerId

`func (o *ServerReplacement) GetReplacementServerId() int64`

GetReplacementServerId returns the ReplacementServerId field if non-nil, zero value otherwise.

### GetReplacementServerIdOk

`func (o *ServerReplacement) GetReplacementServerIdOk() (*int64, bool)`

GetReplacementServerIdOk returns a tuple with the ReplacementServerId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReplacementServerId

`func (o *ServerReplacement) SetReplacementServerId(v int64)`

SetReplacementServerId sets ReplacementServerId field to given value.


### GetJobGroupId

`func (o *ServerReplacement) GetJobGroupId() int64`

GetJobGroupId returns the JobGroupId field if non-nil, zero value otherwise.

### GetJobGroupIdOk

`func (o *ServerReplacement) GetJobGroupIdOk() (*int64, bool)`

GetJobGroupIdOk returns a tuple with the JobGroupId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetJobGroupId

`func (o *ServerReplacement) SetJobGroupId(v int64)`

SetJobGroupId sets JobGroupId field to given value.

### HasJobGroupId

`func (o *ServerReplacement) HasJobGroupId() bool`

HasJobGroupId returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


