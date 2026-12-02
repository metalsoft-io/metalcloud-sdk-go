# ServerInstanceGroupNetworkConnections

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **string** | The server instance group ID. | 
**Connections** | [**[]ServerInstanceGroupNetworkConnection**](ServerInstanceGroupNetworkConnection.md) | The network connections of the server instance group | 

## Methods

### NewServerInstanceGroupNetworkConnections

`func NewServerInstanceGroupNetworkConnections(id string, connections []ServerInstanceGroupNetworkConnection, ) *ServerInstanceGroupNetworkConnections`

NewServerInstanceGroupNetworkConnections instantiates a new ServerInstanceGroupNetworkConnections object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewServerInstanceGroupNetworkConnectionsWithDefaults

`func NewServerInstanceGroupNetworkConnectionsWithDefaults() *ServerInstanceGroupNetworkConnections`

NewServerInstanceGroupNetworkConnectionsWithDefaults instantiates a new ServerInstanceGroupNetworkConnections object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *ServerInstanceGroupNetworkConnections) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *ServerInstanceGroupNetworkConnections) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *ServerInstanceGroupNetworkConnections) SetId(v string)`

SetId sets Id field to given value.


### GetConnections

`func (o *ServerInstanceGroupNetworkConnections) GetConnections() []ServerInstanceGroupNetworkConnection`

GetConnections returns the Connections field if non-nil, zero value otherwise.

### GetConnectionsOk

`func (o *ServerInstanceGroupNetworkConnections) GetConnectionsOk() (*[]ServerInstanceGroupNetworkConnection, bool)`

GetConnectionsOk returns a tuple with the Connections field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetConnections

`func (o *ServerInstanceGroupNetworkConnections) SetConnections(v []ServerInstanceGroupNetworkConnection)`

SetConnections sets Connections field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


