# CreateServerResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ServerId** | **int64** | The id of the server. | 
**Revision** | **int64** | Revision number | 
**Links** | Pointer to [**[]Link**](Link.md) | Reference links | [optional] 

## Methods

### NewCreateServerResponse

`func NewCreateServerResponse(serverId int64, revision int64, ) *CreateServerResponse`

NewCreateServerResponse instantiates a new CreateServerResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewCreateServerResponseWithDefaults

`func NewCreateServerResponseWithDefaults() *CreateServerResponse`

NewCreateServerResponseWithDefaults instantiates a new CreateServerResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetServerId

`func (o *CreateServerResponse) GetServerId() int64`

GetServerId returns the ServerId field if non-nil, zero value otherwise.

### GetServerIdOk

`func (o *CreateServerResponse) GetServerIdOk() (*int64, bool)`

GetServerIdOk returns a tuple with the ServerId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetServerId

`func (o *CreateServerResponse) SetServerId(v int64)`

SetServerId sets ServerId field to given value.


### GetRevision

`func (o *CreateServerResponse) GetRevision() int64`

GetRevision returns the Revision field if non-nil, zero value otherwise.

### GetRevisionOk

`func (o *CreateServerResponse) GetRevisionOk() (*int64, bool)`

GetRevisionOk returns a tuple with the Revision field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRevision

`func (o *CreateServerResponse) SetRevision(v int64)`

SetRevision sets Revision field to given value.


### GetLinks

`func (o *CreateServerResponse) GetLinks() []Link`

GetLinks returns the Links field if non-nil, zero value otherwise.

### GetLinksOk

`func (o *CreateServerResponse) GetLinksOk() (*[]Link, bool)`

GetLinksOk returns a tuple with the Links field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLinks

`func (o *CreateServerResponse) SetLinks(v []Link)`

SetLinks sets Links field to given value.

### HasLinks

`func (o *CreateServerResponse) HasLinks() bool`

HasLinks returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


