# CreateAllocationSource

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**SubnetId** | **int64** |  | 
**ProviderId** | **int64** |  | 
**Config** | **map[string]interface{}** | The provider&#39;s client reads it | 
**GatewayPlacement** | Pointer to [**AllocationSourceGatewayPlacement**](AllocationSourceGatewayPlacement.md) |  | [optional] 

## Methods

### NewCreateAllocationSource

`func NewCreateAllocationSource(subnetId int64, providerId int64, config map[string]interface{}, ) *CreateAllocationSource`

NewCreateAllocationSource instantiates a new CreateAllocationSource object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewCreateAllocationSourceWithDefaults

`func NewCreateAllocationSourceWithDefaults() *CreateAllocationSource`

NewCreateAllocationSourceWithDefaults instantiates a new CreateAllocationSource object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetSubnetId

`func (o *CreateAllocationSource) GetSubnetId() int64`

GetSubnetId returns the SubnetId field if non-nil, zero value otherwise.

### GetSubnetIdOk

`func (o *CreateAllocationSource) GetSubnetIdOk() (*int64, bool)`

GetSubnetIdOk returns a tuple with the SubnetId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSubnetId

`func (o *CreateAllocationSource) SetSubnetId(v int64)`

SetSubnetId sets SubnetId field to given value.


### GetProviderId

`func (o *CreateAllocationSource) GetProviderId() int64`

GetProviderId returns the ProviderId field if non-nil, zero value otherwise.

### GetProviderIdOk

`func (o *CreateAllocationSource) GetProviderIdOk() (*int64, bool)`

GetProviderIdOk returns a tuple with the ProviderId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProviderId

`func (o *CreateAllocationSource) SetProviderId(v int64)`

SetProviderId sets ProviderId field to given value.


### GetConfig

`func (o *CreateAllocationSource) GetConfig() map[string]interface{}`

GetConfig returns the Config field if non-nil, zero value otherwise.

### GetConfigOk

`func (o *CreateAllocationSource) GetConfigOk() (*map[string]interface{}, bool)`

GetConfigOk returns a tuple with the Config field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetConfig

`func (o *CreateAllocationSource) SetConfig(v map[string]interface{})`

SetConfig sets Config field to given value.


### GetGatewayPlacement

`func (o *CreateAllocationSource) GetGatewayPlacement() AllocationSourceGatewayPlacement`

GetGatewayPlacement returns the GatewayPlacement field if non-nil, zero value otherwise.

### GetGatewayPlacementOk

`func (o *CreateAllocationSource) GetGatewayPlacementOk() (*AllocationSourceGatewayPlacement, bool)`

GetGatewayPlacementOk returns a tuple with the GatewayPlacement field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGatewayPlacement

`func (o *CreateAllocationSource) SetGatewayPlacement(v AllocationSourceGatewayPlacement)`

SetGatewayPlacement sets GatewayPlacement field to given value.

### HasGatewayPlacement

`func (o *CreateAllocationSource) HasGatewayPlacement() bool`

HasGatewayPlacement returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


