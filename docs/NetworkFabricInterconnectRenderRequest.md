# NetworkFabricInterconnectRenderRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**NetworkDeviceIds** | Pointer to **[]int64** | IDs of the border network devices to render the Jinja2 DCI configuration for. If omitted or empty, all network devices on the interconnect links are rendered. | [optional] 
**Mode** | Pointer to [**NetworkFabricInterconnectRenderMode**](NetworkFabricInterconnectRenderMode.md) | Whether to render the configuration pushed when deploying or when detaching the interconnect. Defaults to activate. | [optional] 

## Methods

### NewNetworkFabricInterconnectRenderRequest

`func NewNetworkFabricInterconnectRenderRequest() *NetworkFabricInterconnectRenderRequest`

NewNetworkFabricInterconnectRenderRequest instantiates a new NetworkFabricInterconnectRenderRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewNetworkFabricInterconnectRenderRequestWithDefaults

`func NewNetworkFabricInterconnectRenderRequestWithDefaults() *NetworkFabricInterconnectRenderRequest`

NewNetworkFabricInterconnectRenderRequestWithDefaults instantiates a new NetworkFabricInterconnectRenderRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetNetworkDeviceIds

`func (o *NetworkFabricInterconnectRenderRequest) GetNetworkDeviceIds() []int64`

GetNetworkDeviceIds returns the NetworkDeviceIds field if non-nil, zero value otherwise.

### GetNetworkDeviceIdsOk

`func (o *NetworkFabricInterconnectRenderRequest) GetNetworkDeviceIdsOk() (*[]int64, bool)`

GetNetworkDeviceIdsOk returns a tuple with the NetworkDeviceIds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetworkDeviceIds

`func (o *NetworkFabricInterconnectRenderRequest) SetNetworkDeviceIds(v []int64)`

SetNetworkDeviceIds sets NetworkDeviceIds field to given value.

### HasNetworkDeviceIds

`func (o *NetworkFabricInterconnectRenderRequest) HasNetworkDeviceIds() bool`

HasNetworkDeviceIds returns a boolean if a field has been set.

### GetMode

`func (o *NetworkFabricInterconnectRenderRequest) GetMode() NetworkFabricInterconnectRenderMode`

GetMode returns the Mode field if non-nil, zero value otherwise.

### GetModeOk

`func (o *NetworkFabricInterconnectRenderRequest) GetModeOk() (*NetworkFabricInterconnectRenderMode, bool)`

GetModeOk returns a tuple with the Mode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMode

`func (o *NetworkFabricInterconnectRenderRequest) SetMode(v NetworkFabricInterconnectRenderMode)`

SetMode sets Mode field to given value.

### HasMode

`func (o *NetworkFabricInterconnectRenderRequest) HasMode() bool`

HasMode returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


