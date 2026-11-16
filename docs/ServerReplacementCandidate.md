# ServerReplacementCandidate

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ServerId** | **int64** | The candidate server. | 
**ServerTypeId** | Pointer to **NullableInt64** | The server type of the candidate. | [optional] 
**SerialNumber** | Pointer to **NullableString** | The serial number of the candidate. | [optional] 
**ManagementAddress** | Pointer to **NullableString** | The management address of the candidate. | [optional] 
**Eligible** | **bool** | Whether the server can replace the old one. | 
**Downgrade** | **bool** | Whether the replace needs the downgrade accepted. | 
**Rank** | Pointer to **NullableInt32** | The rank among eligible servers, 1 being best. | [optional] 
**SkipReasons** | **[]string** | Why the server cannot replace the old one. | 
**Warnings** | **[]string** | What the downgrade loses. | 

## Methods

### NewServerReplacementCandidate

`func NewServerReplacementCandidate(serverId int64, eligible bool, downgrade bool, skipReasons []string, warnings []string, ) *ServerReplacementCandidate`

NewServerReplacementCandidate instantiates a new ServerReplacementCandidate object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewServerReplacementCandidateWithDefaults

`func NewServerReplacementCandidateWithDefaults() *ServerReplacementCandidate`

NewServerReplacementCandidateWithDefaults instantiates a new ServerReplacementCandidate object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetServerId

`func (o *ServerReplacementCandidate) GetServerId() int64`

GetServerId returns the ServerId field if non-nil, zero value otherwise.

### GetServerIdOk

`func (o *ServerReplacementCandidate) GetServerIdOk() (*int64, bool)`

GetServerIdOk returns a tuple with the ServerId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetServerId

`func (o *ServerReplacementCandidate) SetServerId(v int64)`

SetServerId sets ServerId field to given value.


### GetServerTypeId

`func (o *ServerReplacementCandidate) GetServerTypeId() int64`

GetServerTypeId returns the ServerTypeId field if non-nil, zero value otherwise.

### GetServerTypeIdOk

`func (o *ServerReplacementCandidate) GetServerTypeIdOk() (*int64, bool)`

GetServerTypeIdOk returns a tuple with the ServerTypeId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetServerTypeId

`func (o *ServerReplacementCandidate) SetServerTypeId(v int64)`

SetServerTypeId sets ServerTypeId field to given value.

### HasServerTypeId

`func (o *ServerReplacementCandidate) HasServerTypeId() bool`

HasServerTypeId returns a boolean if a field has been set.

### SetServerTypeIdNil

`func (o *ServerReplacementCandidate) SetServerTypeIdNil(b bool)`

 SetServerTypeIdNil sets the value for ServerTypeId to be an explicit nil

### UnsetServerTypeId
`func (o *ServerReplacementCandidate) UnsetServerTypeId()`

UnsetServerTypeId ensures that no value is present for ServerTypeId, not even an explicit nil
### GetSerialNumber

`func (o *ServerReplacementCandidate) GetSerialNumber() string`

GetSerialNumber returns the SerialNumber field if non-nil, zero value otherwise.

### GetSerialNumberOk

`func (o *ServerReplacementCandidate) GetSerialNumberOk() (*string, bool)`

GetSerialNumberOk returns a tuple with the SerialNumber field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSerialNumber

`func (o *ServerReplacementCandidate) SetSerialNumber(v string)`

SetSerialNumber sets SerialNumber field to given value.

### HasSerialNumber

`func (o *ServerReplacementCandidate) HasSerialNumber() bool`

HasSerialNumber returns a boolean if a field has been set.

### SetSerialNumberNil

`func (o *ServerReplacementCandidate) SetSerialNumberNil(b bool)`

 SetSerialNumberNil sets the value for SerialNumber to be an explicit nil

### UnsetSerialNumber
`func (o *ServerReplacementCandidate) UnsetSerialNumber()`

UnsetSerialNumber ensures that no value is present for SerialNumber, not even an explicit nil
### GetManagementAddress

`func (o *ServerReplacementCandidate) GetManagementAddress() string`

GetManagementAddress returns the ManagementAddress field if non-nil, zero value otherwise.

### GetManagementAddressOk

`func (o *ServerReplacementCandidate) GetManagementAddressOk() (*string, bool)`

GetManagementAddressOk returns a tuple with the ManagementAddress field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetManagementAddress

`func (o *ServerReplacementCandidate) SetManagementAddress(v string)`

SetManagementAddress sets ManagementAddress field to given value.

### HasManagementAddress

`func (o *ServerReplacementCandidate) HasManagementAddress() bool`

HasManagementAddress returns a boolean if a field has been set.

### SetManagementAddressNil

`func (o *ServerReplacementCandidate) SetManagementAddressNil(b bool)`

 SetManagementAddressNil sets the value for ManagementAddress to be an explicit nil

### UnsetManagementAddress
`func (o *ServerReplacementCandidate) UnsetManagementAddress()`

UnsetManagementAddress ensures that no value is present for ManagementAddress, not even an explicit nil
### GetEligible

`func (o *ServerReplacementCandidate) GetEligible() bool`

GetEligible returns the Eligible field if non-nil, zero value otherwise.

### GetEligibleOk

`func (o *ServerReplacementCandidate) GetEligibleOk() (*bool, bool)`

GetEligibleOk returns a tuple with the Eligible field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEligible

`func (o *ServerReplacementCandidate) SetEligible(v bool)`

SetEligible sets Eligible field to given value.


### GetDowngrade

`func (o *ServerReplacementCandidate) GetDowngrade() bool`

GetDowngrade returns the Downgrade field if non-nil, zero value otherwise.

### GetDowngradeOk

`func (o *ServerReplacementCandidate) GetDowngradeOk() (*bool, bool)`

GetDowngradeOk returns a tuple with the Downgrade field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDowngrade

`func (o *ServerReplacementCandidate) SetDowngrade(v bool)`

SetDowngrade sets Downgrade field to given value.


### GetRank

`func (o *ServerReplacementCandidate) GetRank() int32`

GetRank returns the Rank field if non-nil, zero value otherwise.

### GetRankOk

`func (o *ServerReplacementCandidate) GetRankOk() (*int32, bool)`

GetRankOk returns a tuple with the Rank field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRank

`func (o *ServerReplacementCandidate) SetRank(v int32)`

SetRank sets Rank field to given value.

### HasRank

`func (o *ServerReplacementCandidate) HasRank() bool`

HasRank returns a boolean if a field has been set.

### SetRankNil

`func (o *ServerReplacementCandidate) SetRankNil(b bool)`

 SetRankNil sets the value for Rank to be an explicit nil

### UnsetRank
`func (o *ServerReplacementCandidate) UnsetRank()`

UnsetRank ensures that no value is present for Rank, not even an explicit nil
### GetSkipReasons

`func (o *ServerReplacementCandidate) GetSkipReasons() []string`

GetSkipReasons returns the SkipReasons field if non-nil, zero value otherwise.

### GetSkipReasonsOk

`func (o *ServerReplacementCandidate) GetSkipReasonsOk() (*[]string, bool)`

GetSkipReasonsOk returns a tuple with the SkipReasons field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSkipReasons

`func (o *ServerReplacementCandidate) SetSkipReasons(v []string)`

SetSkipReasons sets SkipReasons field to given value.


### GetWarnings

`func (o *ServerReplacementCandidate) GetWarnings() []string`

GetWarnings returns the Warnings field if non-nil, zero value otherwise.

### GetWarningsOk

`func (o *ServerReplacementCandidate) GetWarningsOk() (*[]string, bool)`

GetWarningsOk returns a tuple with the Warnings field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWarnings

`func (o *ServerReplacementCandidate) SetWarnings(v []string)`

SetWarnings sets Warnings field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


