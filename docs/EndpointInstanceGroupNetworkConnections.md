# EndpointInstanceGroupNetworkConnections

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **string** | The endpoint instance group ID. | 
**Connections** | [**[]EndpointInstanceGroupNetworkConnection**](EndpointInstanceGroupNetworkConnection.md) | The network connections of the endpoint instance group | 

## Methods

### NewEndpointInstanceGroupNetworkConnections

`func NewEndpointInstanceGroupNetworkConnections(id string, connections []EndpointInstanceGroupNetworkConnection, ) *EndpointInstanceGroupNetworkConnections`

NewEndpointInstanceGroupNetworkConnections instantiates a new EndpointInstanceGroupNetworkConnections object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewEndpointInstanceGroupNetworkConnectionsWithDefaults

`func NewEndpointInstanceGroupNetworkConnectionsWithDefaults() *EndpointInstanceGroupNetworkConnections`

NewEndpointInstanceGroupNetworkConnectionsWithDefaults instantiates a new EndpointInstanceGroupNetworkConnections object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *EndpointInstanceGroupNetworkConnections) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *EndpointInstanceGroupNetworkConnections) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *EndpointInstanceGroupNetworkConnections) SetId(v string)`

SetId sets Id field to given value.


### GetConnections

`func (o *EndpointInstanceGroupNetworkConnections) GetConnections() []EndpointInstanceGroupNetworkConnection`

GetConnections returns the Connections field if non-nil, zero value otherwise.

### GetConnectionsOk

`func (o *EndpointInstanceGroupNetworkConnections) GetConnectionsOk() (*[]EndpointInstanceGroupNetworkConnection, bool)`

GetConnectionsOk returns a tuple with the Connections field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetConnections

`func (o *EndpointInstanceGroupNetworkConnections) SetConnections(v []EndpointInstanceGroupNetworkConnection)`

SetConnections sets Connections field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


