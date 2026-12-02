# UpdateAllocationSource

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Config** | Pointer to **map[string]interface{}** |  | [optional] 
**GatewayPlacement** | Pointer to [**AllocationSourceGatewayPlacement**](AllocationSourceGatewayPlacement.md) |  | [optional] 
**Enabled** | Pointer to **bool** |  | [optional] 

## Methods

### NewUpdateAllocationSource

`func NewUpdateAllocationSource() *UpdateAllocationSource`

NewUpdateAllocationSource instantiates a new UpdateAllocationSource object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewUpdateAllocationSourceWithDefaults

`func NewUpdateAllocationSourceWithDefaults() *UpdateAllocationSource`

NewUpdateAllocationSourceWithDefaults instantiates a new UpdateAllocationSource object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetConfig

`func (o *UpdateAllocationSource) GetConfig() map[string]interface{}`

GetConfig returns the Config field if non-nil, zero value otherwise.

### GetConfigOk

`func (o *UpdateAllocationSource) GetConfigOk() (*map[string]interface{}, bool)`

GetConfigOk returns a tuple with the Config field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetConfig

`func (o *UpdateAllocationSource) SetConfig(v map[string]interface{})`

SetConfig sets Config field to given value.

### HasConfig

`func (o *UpdateAllocationSource) HasConfig() bool`

HasConfig returns a boolean if a field has been set.

### GetGatewayPlacement

`func (o *UpdateAllocationSource) GetGatewayPlacement() AllocationSourceGatewayPlacement`

GetGatewayPlacement returns the GatewayPlacement field if non-nil, zero value otherwise.

### GetGatewayPlacementOk

`func (o *UpdateAllocationSource) GetGatewayPlacementOk() (*AllocationSourceGatewayPlacement, bool)`

GetGatewayPlacementOk returns a tuple with the GatewayPlacement field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGatewayPlacement

`func (o *UpdateAllocationSource) SetGatewayPlacement(v AllocationSourceGatewayPlacement)`

SetGatewayPlacement sets GatewayPlacement field to given value.

### HasGatewayPlacement

`func (o *UpdateAllocationSource) HasGatewayPlacement() bool`

HasGatewayPlacement returns a boolean if a field has been set.

### GetEnabled

`func (o *UpdateAllocationSource) GetEnabled() bool`

GetEnabled returns the Enabled field if non-nil, zero value otherwise.

### GetEnabledOk

`func (o *UpdateAllocationSource) GetEnabledOk() (*bool, bool)`

GetEnabledOk returns a tuple with the Enabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnabled

`func (o *UpdateAllocationSource) SetEnabled(v bool)`

SetEnabled sets Enabled field to given value.

### HasEnabled

`func (o *UpdateAllocationSource) HasEnabled() bool`

HasEnabled returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


