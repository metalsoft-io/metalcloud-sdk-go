# ReplaceServer

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ReplacementServerId** | **int64** | The server to put in its place, one of its replacement candidates. | 
**AcceptDowngrade** | Pointer to **bool** | Accept a replacement with less RAM, cores or disk than the instance had. | [optional] [default to false]

## Methods

### NewReplaceServer

`func NewReplaceServer(replacementServerId int64, ) *ReplaceServer`

NewReplaceServer instantiates a new ReplaceServer object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewReplaceServerWithDefaults

`func NewReplaceServerWithDefaults() *ReplaceServer`

NewReplaceServerWithDefaults instantiates a new ReplaceServer object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetReplacementServerId

`func (o *ReplaceServer) GetReplacementServerId() int64`

GetReplacementServerId returns the ReplacementServerId field if non-nil, zero value otherwise.

### GetReplacementServerIdOk

`func (o *ReplaceServer) GetReplacementServerIdOk() (*int64, bool)`

GetReplacementServerIdOk returns a tuple with the ReplacementServerId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReplacementServerId

`func (o *ReplaceServer) SetReplacementServerId(v int64)`

SetReplacementServerId sets ReplacementServerId field to given value.


### GetAcceptDowngrade

`func (o *ReplaceServer) GetAcceptDowngrade() bool`

GetAcceptDowngrade returns the AcceptDowngrade field if non-nil, zero value otherwise.

### GetAcceptDowngradeOk

`func (o *ReplaceServer) GetAcceptDowngradeOk() (*bool, bool)`

GetAcceptDowngradeOk returns a tuple with the AcceptDowngrade field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAcceptDowngrade

`func (o *ReplaceServer) SetAcceptDowngrade(v bool)`

SetAcceptDowngrade sets AcceptDowngrade field to given value.

### HasAcceptDowngrade

`func (o *ReplaceServer) HasAcceptDowngrade() bool`

HasAcceptDowngrade returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


