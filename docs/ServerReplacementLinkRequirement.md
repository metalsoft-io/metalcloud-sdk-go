# ServerReplacementLinkRequirement

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**LogicalNetworkId** | **int64** | The logical network the link carries. | 
**FabricId** | **int64** | The fabric of the logical network. | 
**FabricSwitchIds** | **[]int64** | The switches of the fabric. | 
**ServerOnly** | **bool** | Whether the network reaches the server without switch configuration. | 
**LinkCount** | **int32** | How many links the old server had to the network. | 
**Lagged** | **bool** | Whether the links form a LAG. | 
**MultiSwitch** | **bool** | Whether the links span two switches. | 
**MinSpeedMbps** | **int32** | The slowest link speed, in Mbps. | 
**RedundancyGroupIndexes** | **[]int32** | The redundancy groups of server-only links. | 

## Methods

### NewServerReplacementLinkRequirement

`func NewServerReplacementLinkRequirement(logicalNetworkId int64, fabricId int64, fabricSwitchIds []int64, serverOnly bool, linkCount int32, lagged bool, multiSwitch bool, minSpeedMbps int32, redundancyGroupIndexes []int32, ) *ServerReplacementLinkRequirement`

NewServerReplacementLinkRequirement instantiates a new ServerReplacementLinkRequirement object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewServerReplacementLinkRequirementWithDefaults

`func NewServerReplacementLinkRequirementWithDefaults() *ServerReplacementLinkRequirement`

NewServerReplacementLinkRequirementWithDefaults instantiates a new ServerReplacementLinkRequirement object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetLogicalNetworkId

`func (o *ServerReplacementLinkRequirement) GetLogicalNetworkId() int64`

GetLogicalNetworkId returns the LogicalNetworkId field if non-nil, zero value otherwise.

### GetLogicalNetworkIdOk

`func (o *ServerReplacementLinkRequirement) GetLogicalNetworkIdOk() (*int64, bool)`

GetLogicalNetworkIdOk returns a tuple with the LogicalNetworkId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLogicalNetworkId

`func (o *ServerReplacementLinkRequirement) SetLogicalNetworkId(v int64)`

SetLogicalNetworkId sets LogicalNetworkId field to given value.


### GetFabricId

`func (o *ServerReplacementLinkRequirement) GetFabricId() int64`

GetFabricId returns the FabricId field if non-nil, zero value otherwise.

### GetFabricIdOk

`func (o *ServerReplacementLinkRequirement) GetFabricIdOk() (*int64, bool)`

GetFabricIdOk returns a tuple with the FabricId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFabricId

`func (o *ServerReplacementLinkRequirement) SetFabricId(v int64)`

SetFabricId sets FabricId field to given value.


### GetFabricSwitchIds

`func (o *ServerReplacementLinkRequirement) GetFabricSwitchIds() []int64`

GetFabricSwitchIds returns the FabricSwitchIds field if non-nil, zero value otherwise.

### GetFabricSwitchIdsOk

`func (o *ServerReplacementLinkRequirement) GetFabricSwitchIdsOk() (*[]int64, bool)`

GetFabricSwitchIdsOk returns a tuple with the FabricSwitchIds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFabricSwitchIds

`func (o *ServerReplacementLinkRequirement) SetFabricSwitchIds(v []int64)`

SetFabricSwitchIds sets FabricSwitchIds field to given value.


### GetServerOnly

`func (o *ServerReplacementLinkRequirement) GetServerOnly() bool`

GetServerOnly returns the ServerOnly field if non-nil, zero value otherwise.

### GetServerOnlyOk

`func (o *ServerReplacementLinkRequirement) GetServerOnlyOk() (*bool, bool)`

GetServerOnlyOk returns a tuple with the ServerOnly field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetServerOnly

`func (o *ServerReplacementLinkRequirement) SetServerOnly(v bool)`

SetServerOnly sets ServerOnly field to given value.


### GetLinkCount

`func (o *ServerReplacementLinkRequirement) GetLinkCount() int32`

GetLinkCount returns the LinkCount field if non-nil, zero value otherwise.

### GetLinkCountOk

`func (o *ServerReplacementLinkRequirement) GetLinkCountOk() (*int32, bool)`

GetLinkCountOk returns a tuple with the LinkCount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLinkCount

`func (o *ServerReplacementLinkRequirement) SetLinkCount(v int32)`

SetLinkCount sets LinkCount field to given value.


### GetLagged

`func (o *ServerReplacementLinkRequirement) GetLagged() bool`

GetLagged returns the Lagged field if non-nil, zero value otherwise.

### GetLaggedOk

`func (o *ServerReplacementLinkRequirement) GetLaggedOk() (*bool, bool)`

GetLaggedOk returns a tuple with the Lagged field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLagged

`func (o *ServerReplacementLinkRequirement) SetLagged(v bool)`

SetLagged sets Lagged field to given value.


### GetMultiSwitch

`func (o *ServerReplacementLinkRequirement) GetMultiSwitch() bool`

GetMultiSwitch returns the MultiSwitch field if non-nil, zero value otherwise.

### GetMultiSwitchOk

`func (o *ServerReplacementLinkRequirement) GetMultiSwitchOk() (*bool, bool)`

GetMultiSwitchOk returns a tuple with the MultiSwitch field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMultiSwitch

`func (o *ServerReplacementLinkRequirement) SetMultiSwitch(v bool)`

SetMultiSwitch sets MultiSwitch field to given value.


### GetMinSpeedMbps

`func (o *ServerReplacementLinkRequirement) GetMinSpeedMbps() int32`

GetMinSpeedMbps returns the MinSpeedMbps field if non-nil, zero value otherwise.

### GetMinSpeedMbpsOk

`func (o *ServerReplacementLinkRequirement) GetMinSpeedMbpsOk() (*int32, bool)`

GetMinSpeedMbpsOk returns a tuple with the MinSpeedMbps field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMinSpeedMbps

`func (o *ServerReplacementLinkRequirement) SetMinSpeedMbps(v int32)`

SetMinSpeedMbps sets MinSpeedMbps field to given value.


### GetRedundancyGroupIndexes

`func (o *ServerReplacementLinkRequirement) GetRedundancyGroupIndexes() []int32`

GetRedundancyGroupIndexes returns the RedundancyGroupIndexes field if non-nil, zero value otherwise.

### GetRedundancyGroupIndexesOk

`func (o *ServerReplacementLinkRequirement) GetRedundancyGroupIndexesOk() (*[]int32, bool)`

GetRedundancyGroupIndexesOk returns a tuple with the RedundancyGroupIndexes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRedundancyGroupIndexes

`func (o *ServerReplacementLinkRequirement) SetRedundancyGroupIndexes(v []int32)`

SetRedundancyGroupIndexes sets RedundancyGroupIndexes field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


