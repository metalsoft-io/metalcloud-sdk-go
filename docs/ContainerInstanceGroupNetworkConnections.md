# ContainerInstanceGroupNetworkConnections

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **string** | The container instance group ID. | 
**Connections** | [**[]ContainerInstanceGroupNetworkConnection**](ContainerInstanceGroupNetworkConnection.md) | The network connections of the container instance group | 

## Methods

### NewContainerInstanceGroupNetworkConnections

`func NewContainerInstanceGroupNetworkConnections(id string, connections []ContainerInstanceGroupNetworkConnection, ) *ContainerInstanceGroupNetworkConnections`

NewContainerInstanceGroupNetworkConnections instantiates a new ContainerInstanceGroupNetworkConnections object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewContainerInstanceGroupNetworkConnectionsWithDefaults

`func NewContainerInstanceGroupNetworkConnectionsWithDefaults() *ContainerInstanceGroupNetworkConnections`

NewContainerInstanceGroupNetworkConnectionsWithDefaults instantiates a new ContainerInstanceGroupNetworkConnections object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *ContainerInstanceGroupNetworkConnections) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *ContainerInstanceGroupNetworkConnections) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *ContainerInstanceGroupNetworkConnections) SetId(v string)`

SetId sets Id field to given value.


### GetConnections

`func (o *ContainerInstanceGroupNetworkConnections) GetConnections() []ContainerInstanceGroupNetworkConnection`

GetConnections returns the Connections field if non-nil, zero value otherwise.

### GetConnectionsOk

`func (o *ContainerInstanceGroupNetworkConnections) GetConnectionsOk() (*[]ContainerInstanceGroupNetworkConnection, bool)`

GetConnectionsOk returns a tuple with the Connections field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetConnections

`func (o *ContainerInstanceGroupNetworkConnections) SetConnections(v []ContainerInstanceGroupNetworkConnection)`

SetConnections sets Connections field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


