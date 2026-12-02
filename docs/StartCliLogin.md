# StartCliLogin

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ClientName** | **string** | The name of the client, shown to the user who approves: the hostname of the machine | 
**ClientVersion** | **string** | The version of the client | 

## Methods

### NewStartCliLogin

`func NewStartCliLogin(clientName string, clientVersion string, ) *StartCliLogin`

NewStartCliLogin instantiates a new StartCliLogin object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewStartCliLoginWithDefaults

`func NewStartCliLoginWithDefaults() *StartCliLogin`

NewStartCliLoginWithDefaults instantiates a new StartCliLogin object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetClientName

`func (o *StartCliLogin) GetClientName() string`

GetClientName returns the ClientName field if non-nil, zero value otherwise.

### GetClientNameOk

`func (o *StartCliLogin) GetClientNameOk() (*string, bool)`

GetClientNameOk returns a tuple with the ClientName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClientName

`func (o *StartCliLogin) SetClientName(v string)`

SetClientName sets ClientName field to given value.


### GetClientVersion

`func (o *StartCliLogin) GetClientVersion() string`

GetClientVersion returns the ClientVersion field if non-nil, zero value otherwise.

### GetClientVersionOk

`func (o *StartCliLogin) GetClientVersionOk() (*string, bool)`

GetClientVersionOk returns a tuple with the ClientVersion field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClientVersion

`func (o *StartCliLogin) SetClientVersion(v string)`

SetClientVersion sets ClientVersion field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


