# ServerReplacementCandidates

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**InstanceId** | **int64** | The instance that uses the server. | 
**Requirements** | [**ServerReplacementRequirements**](ServerReplacementRequirements.md) | What a replacement must provide. | 
**Candidates** | [**[]ServerReplacementCandidate**](ServerReplacementCandidate.md) | Eligible servers best first, then the others. | 

## Methods

### NewServerReplacementCandidates

`func NewServerReplacementCandidates(instanceId int64, requirements ServerReplacementRequirements, candidates []ServerReplacementCandidate, ) *ServerReplacementCandidates`

NewServerReplacementCandidates instantiates a new ServerReplacementCandidates object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewServerReplacementCandidatesWithDefaults

`func NewServerReplacementCandidatesWithDefaults() *ServerReplacementCandidates`

NewServerReplacementCandidatesWithDefaults instantiates a new ServerReplacementCandidates object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetInstanceId

`func (o *ServerReplacementCandidates) GetInstanceId() int64`

GetInstanceId returns the InstanceId field if non-nil, zero value otherwise.

### GetInstanceIdOk

`func (o *ServerReplacementCandidates) GetInstanceIdOk() (*int64, bool)`

GetInstanceIdOk returns a tuple with the InstanceId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInstanceId

`func (o *ServerReplacementCandidates) SetInstanceId(v int64)`

SetInstanceId sets InstanceId field to given value.


### GetRequirements

`func (o *ServerReplacementCandidates) GetRequirements() ServerReplacementRequirements`

GetRequirements returns the Requirements field if non-nil, zero value otherwise.

### GetRequirementsOk

`func (o *ServerReplacementCandidates) GetRequirementsOk() (*ServerReplacementRequirements, bool)`

GetRequirementsOk returns a tuple with the Requirements field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRequirements

`func (o *ServerReplacementCandidates) SetRequirements(v ServerReplacementRequirements)`

SetRequirements sets Requirements field to given value.


### GetCandidates

`func (o *ServerReplacementCandidates) GetCandidates() []ServerReplacementCandidate`

GetCandidates returns the Candidates field if non-nil, zero value otherwise.

### GetCandidatesOk

`func (o *ServerReplacementCandidates) GetCandidatesOk() (*[]ServerReplacementCandidate, bool)`

GetCandidatesOk returns a tuple with the Candidates field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCandidates

`func (o *ServerReplacementCandidates) SetCandidates(v []ServerReplacementCandidate)`

SetCandidates sets Candidates field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


