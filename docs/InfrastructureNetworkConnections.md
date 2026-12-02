# InfrastructureNetworkConnections

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ServerInstanceGroups** | [**[]ServerInstanceGroupNetworkConnections**](ServerInstanceGroupNetworkConnections.md) | The network connections of each server instance group of the infrastructure | 
**VmInstanceGroups** | [**[]VMInstanceGroupNetworkConnections**](VMInstanceGroupNetworkConnections.md) | The network connections of each VM instance group of the infrastructure | 
**ContainerInstanceGroups** | [**[]ContainerInstanceGroupNetworkConnections**](ContainerInstanceGroupNetworkConnections.md) | The network connections of each container instance group of the infrastructure | 
**EndpointInstanceGroups** | [**[]EndpointInstanceGroupNetworkConnections**](EndpointInstanceGroupNetworkConnections.md) | The network connections of each endpoint instance group of the infrastructure | 

## Methods

### NewInfrastructureNetworkConnections

`func NewInfrastructureNetworkConnections(serverInstanceGroups []ServerInstanceGroupNetworkConnections, vmInstanceGroups []VMInstanceGroupNetworkConnections, containerInstanceGroups []ContainerInstanceGroupNetworkConnections, endpointInstanceGroups []EndpointInstanceGroupNetworkConnections, ) *InfrastructureNetworkConnections`

NewInfrastructureNetworkConnections instantiates a new InfrastructureNetworkConnections object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInfrastructureNetworkConnectionsWithDefaults

`func NewInfrastructureNetworkConnectionsWithDefaults() *InfrastructureNetworkConnections`

NewInfrastructureNetworkConnectionsWithDefaults instantiates a new InfrastructureNetworkConnections object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetServerInstanceGroups

`func (o *InfrastructureNetworkConnections) GetServerInstanceGroups() []ServerInstanceGroupNetworkConnections`

GetServerInstanceGroups returns the ServerInstanceGroups field if non-nil, zero value otherwise.

### GetServerInstanceGroupsOk

`func (o *InfrastructureNetworkConnections) GetServerInstanceGroupsOk() (*[]ServerInstanceGroupNetworkConnections, bool)`

GetServerInstanceGroupsOk returns a tuple with the ServerInstanceGroups field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetServerInstanceGroups

`func (o *InfrastructureNetworkConnections) SetServerInstanceGroups(v []ServerInstanceGroupNetworkConnections)`

SetServerInstanceGroups sets ServerInstanceGroups field to given value.


### GetVmInstanceGroups

`func (o *InfrastructureNetworkConnections) GetVmInstanceGroups() []VMInstanceGroupNetworkConnections`

GetVmInstanceGroups returns the VmInstanceGroups field if non-nil, zero value otherwise.

### GetVmInstanceGroupsOk

`func (o *InfrastructureNetworkConnections) GetVmInstanceGroupsOk() (*[]VMInstanceGroupNetworkConnections, bool)`

GetVmInstanceGroupsOk returns a tuple with the VmInstanceGroups field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVmInstanceGroups

`func (o *InfrastructureNetworkConnections) SetVmInstanceGroups(v []VMInstanceGroupNetworkConnections)`

SetVmInstanceGroups sets VmInstanceGroups field to given value.


### GetContainerInstanceGroups

`func (o *InfrastructureNetworkConnections) GetContainerInstanceGroups() []ContainerInstanceGroupNetworkConnections`

GetContainerInstanceGroups returns the ContainerInstanceGroups field if non-nil, zero value otherwise.

### GetContainerInstanceGroupsOk

`func (o *InfrastructureNetworkConnections) GetContainerInstanceGroupsOk() (*[]ContainerInstanceGroupNetworkConnections, bool)`

GetContainerInstanceGroupsOk returns a tuple with the ContainerInstanceGroups field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContainerInstanceGroups

`func (o *InfrastructureNetworkConnections) SetContainerInstanceGroups(v []ContainerInstanceGroupNetworkConnections)`

SetContainerInstanceGroups sets ContainerInstanceGroups field to given value.


### GetEndpointInstanceGroups

`func (o *InfrastructureNetworkConnections) GetEndpointInstanceGroups() []EndpointInstanceGroupNetworkConnections`

GetEndpointInstanceGroups returns the EndpointInstanceGroups field if non-nil, zero value otherwise.

### GetEndpointInstanceGroupsOk

`func (o *InfrastructureNetworkConnections) GetEndpointInstanceGroupsOk() (*[]EndpointInstanceGroupNetworkConnections, bool)`

GetEndpointInstanceGroupsOk returns a tuple with the EndpointInstanceGroups field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEndpointInstanceGroups

`func (o *InfrastructureNetworkConnections) SetEndpointInstanceGroups(v []EndpointInstanceGroupNetworkConnections)`

SetEndpointInstanceGroups sets EndpointInstanceGroups field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


