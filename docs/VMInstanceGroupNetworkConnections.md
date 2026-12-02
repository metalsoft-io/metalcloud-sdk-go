# VMInstanceGroupNetworkConnections

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **string** | The VM instance group ID. | 
**Connections** | [**[]VMInstanceGroupNetworkConnection**](VMInstanceGroupNetworkConnection.md) | The network connections of the VM instance group | 

## Methods

### NewVMInstanceGroupNetworkConnections

`func NewVMInstanceGroupNetworkConnections(id string, connections []VMInstanceGroupNetworkConnection, ) *VMInstanceGroupNetworkConnections`

NewVMInstanceGroupNetworkConnections instantiates a new VMInstanceGroupNetworkConnections object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewVMInstanceGroupNetworkConnectionsWithDefaults

`func NewVMInstanceGroupNetworkConnectionsWithDefaults() *VMInstanceGroupNetworkConnections`

NewVMInstanceGroupNetworkConnectionsWithDefaults instantiates a new VMInstanceGroupNetworkConnections object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *VMInstanceGroupNetworkConnections) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *VMInstanceGroupNetworkConnections) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *VMInstanceGroupNetworkConnections) SetId(v string)`

SetId sets Id field to given value.


### GetConnections

`func (o *VMInstanceGroupNetworkConnections) GetConnections() []VMInstanceGroupNetworkConnection`

GetConnections returns the Connections field if non-nil, zero value otherwise.

### GetConnectionsOk

`func (o *VMInstanceGroupNetworkConnections) GetConnectionsOk() (*[]VMInstanceGroupNetworkConnection, bool)`

GetConnectionsOk returns a tuple with the Connections field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetConnections

`func (o *VMInstanceGroupNetworkConnections) SetConnections(v []VMInstanceGroupNetworkConnection)`

SetConnections sets Connections field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


