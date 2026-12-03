# AllocationSource

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **int64** |  | 
**Revision** | **int32** | Counts the changes to the source | 
**SubnetId** | **int64** | The subnet pool, or empty top-level subnet, the source serves | 
**Prefix** | **string** | The pool&#39;s or subnet&#39;s canonical prefix | 
**ProviderId** | **int64** |  | 
**Config** | **map[string]interface{}** |  | 
**GatewayPlacement** | [**AllocationSourceGatewayPlacement**](AllocationSourceGatewayPlacement.md) |  | 
**State** | [**AllocationSourceState**](AllocationSourceState.md) | A source stays validating until its validation task is answered | 
**StateMessage** | **string** | Why the source is in its state | 
**ValidatedAt** | **NullableTime** |  | 
**ProviderView** | **map[string]interface{}** | What the provider reported about the pool at its last validation | 
**CreatedAt** | **time.Time** |  | 
**UpdatedAt** | **time.Time** |  | 

## Methods

### NewAllocationSource

`func NewAllocationSource(id int64, revision int32, subnetId int64, prefix string, providerId int64, config map[string]interface{}, gatewayPlacement AllocationSourceGatewayPlacement, state AllocationSourceState, stateMessage string, validatedAt NullableTime, providerView map[string]interface{}, createdAt time.Time, updatedAt time.Time, ) *AllocationSource`

NewAllocationSource instantiates a new AllocationSource object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAllocationSourceWithDefaults

`func NewAllocationSourceWithDefaults() *AllocationSource`

NewAllocationSourceWithDefaults instantiates a new AllocationSource object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *AllocationSource) GetId() int64`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *AllocationSource) GetIdOk() (*int64, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *AllocationSource) SetId(v int64)`

SetId sets Id field to given value.


### GetRevision

`func (o *AllocationSource) GetRevision() int32`

GetRevision returns the Revision field if non-nil, zero value otherwise.

### GetRevisionOk

`func (o *AllocationSource) GetRevisionOk() (*int32, bool)`

GetRevisionOk returns a tuple with the Revision field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRevision

`func (o *AllocationSource) SetRevision(v int32)`

SetRevision sets Revision field to given value.


### GetSubnetId

`func (o *AllocationSource) GetSubnetId() int64`

GetSubnetId returns the SubnetId field if non-nil, zero value otherwise.

### GetSubnetIdOk

`func (o *AllocationSource) GetSubnetIdOk() (*int64, bool)`

GetSubnetIdOk returns a tuple with the SubnetId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSubnetId

`func (o *AllocationSource) SetSubnetId(v int64)`

SetSubnetId sets SubnetId field to given value.


### GetPrefix

`func (o *AllocationSource) GetPrefix() string`

GetPrefix returns the Prefix field if non-nil, zero value otherwise.

### GetPrefixOk

`func (o *AllocationSource) GetPrefixOk() (*string, bool)`

GetPrefixOk returns a tuple with the Prefix field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPrefix

`func (o *AllocationSource) SetPrefix(v string)`

SetPrefix sets Prefix field to given value.


### GetProviderId

`func (o *AllocationSource) GetProviderId() int64`

GetProviderId returns the ProviderId field if non-nil, zero value otherwise.

### GetProviderIdOk

`func (o *AllocationSource) GetProviderIdOk() (*int64, bool)`

GetProviderIdOk returns a tuple with the ProviderId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProviderId

`func (o *AllocationSource) SetProviderId(v int64)`

SetProviderId sets ProviderId field to given value.


### GetConfig

`func (o *AllocationSource) GetConfig() map[string]interface{}`

GetConfig returns the Config field if non-nil, zero value otherwise.

### GetConfigOk

`func (o *AllocationSource) GetConfigOk() (*map[string]interface{}, bool)`

GetConfigOk returns a tuple with the Config field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetConfig

`func (o *AllocationSource) SetConfig(v map[string]interface{})`

SetConfig sets Config field to given value.


### GetGatewayPlacement

`func (o *AllocationSource) GetGatewayPlacement() AllocationSourceGatewayPlacement`

GetGatewayPlacement returns the GatewayPlacement field if non-nil, zero value otherwise.

### GetGatewayPlacementOk

`func (o *AllocationSource) GetGatewayPlacementOk() (*AllocationSourceGatewayPlacement, bool)`

GetGatewayPlacementOk returns a tuple with the GatewayPlacement field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGatewayPlacement

`func (o *AllocationSource) SetGatewayPlacement(v AllocationSourceGatewayPlacement)`

SetGatewayPlacement sets GatewayPlacement field to given value.


### GetState

`func (o *AllocationSource) GetState() AllocationSourceState`

GetState returns the State field if non-nil, zero value otherwise.

### GetStateOk

`func (o *AllocationSource) GetStateOk() (*AllocationSourceState, bool)`

GetStateOk returns a tuple with the State field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetState

`func (o *AllocationSource) SetState(v AllocationSourceState)`

SetState sets State field to given value.


### GetStateMessage

`func (o *AllocationSource) GetStateMessage() string`

GetStateMessage returns the StateMessage field if non-nil, zero value otherwise.

### GetStateMessageOk

`func (o *AllocationSource) GetStateMessageOk() (*string, bool)`

GetStateMessageOk returns a tuple with the StateMessage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStateMessage

`func (o *AllocationSource) SetStateMessage(v string)`

SetStateMessage sets StateMessage field to given value.


### GetValidatedAt

`func (o *AllocationSource) GetValidatedAt() time.Time`

GetValidatedAt returns the ValidatedAt field if non-nil, zero value otherwise.

### GetValidatedAtOk

`func (o *AllocationSource) GetValidatedAtOk() (*time.Time, bool)`

GetValidatedAtOk returns a tuple with the ValidatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetValidatedAt

`func (o *AllocationSource) SetValidatedAt(v time.Time)`

SetValidatedAt sets ValidatedAt field to given value.


### SetValidatedAtNil

`func (o *AllocationSource) SetValidatedAtNil(b bool)`

 SetValidatedAtNil sets the value for ValidatedAt to be an explicit nil

### UnsetValidatedAt
`func (o *AllocationSource) UnsetValidatedAt()`

UnsetValidatedAt ensures that no value is present for ValidatedAt, not even an explicit nil
### GetProviderView

`func (o *AllocationSource) GetProviderView() map[string]interface{}`

GetProviderView returns the ProviderView field if non-nil, zero value otherwise.

### GetProviderViewOk

`func (o *AllocationSource) GetProviderViewOk() (*map[string]interface{}, bool)`

GetProviderViewOk returns a tuple with the ProviderView field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProviderView

`func (o *AllocationSource) SetProviderView(v map[string]interface{})`

SetProviderView sets ProviderView field to given value.


### SetProviderViewNil

`func (o *AllocationSource) SetProviderViewNil(b bool)`

 SetProviderViewNil sets the value for ProviderView to be an explicit nil

### UnsetProviderView
`func (o *AllocationSource) UnsetProviderView()`

UnsetProviderView ensures that no value is present for ProviderView, not even an explicit nil
### GetCreatedAt

`func (o *AllocationSource) GetCreatedAt() time.Time`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *AllocationSource) GetCreatedAtOk() (*time.Time, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *AllocationSource) SetCreatedAt(v time.Time)`

SetCreatedAt sets CreatedAt field to given value.


### GetUpdatedAt

`func (o *AllocationSource) GetUpdatedAt() time.Time`

GetUpdatedAt returns the UpdatedAt field if non-nil, zero value otherwise.

### GetUpdatedAtOk

`func (o *AllocationSource) GetUpdatedAtOk() (*time.Time, bool)`

GetUpdatedAtOk returns a tuple with the UpdatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpdatedAt

`func (o *AllocationSource) SetUpdatedAt(v time.Time)`

SetUpdatedAt sets UpdatedAt field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


