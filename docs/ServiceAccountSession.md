# ServiceAccountSession

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Token** | **string** | The session token; send it as \&quot;Authorization: Bearer\&quot; on API calls | 
**ExpiresTimestamp** | **string** | ISO-8601 timestamp (UTC) when the session expires | 

## Methods

### NewServiceAccountSession

`func NewServiceAccountSession(token string, expiresTimestamp string, ) *ServiceAccountSession`

NewServiceAccountSession instantiates a new ServiceAccountSession object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewServiceAccountSessionWithDefaults

`func NewServiceAccountSessionWithDefaults() *ServiceAccountSession`

NewServiceAccountSessionWithDefaults instantiates a new ServiceAccountSession object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetToken

`func (o *ServiceAccountSession) GetToken() string`

GetToken returns the Token field if non-nil, zero value otherwise.

### GetTokenOk

`func (o *ServiceAccountSession) GetTokenOk() (*string, bool)`

GetTokenOk returns a tuple with the Token field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetToken

`func (o *ServiceAccountSession) SetToken(v string)`

SetToken sets Token field to given value.


### GetExpiresTimestamp

`func (o *ServiceAccountSession) GetExpiresTimestamp() string`

GetExpiresTimestamp returns the ExpiresTimestamp field if non-nil, zero value otherwise.

### GetExpiresTimestampOk

`func (o *ServiceAccountSession) GetExpiresTimestampOk() (*string, bool)`

GetExpiresTimestampOk returns a tuple with the ExpiresTimestamp field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExpiresTimestamp

`func (o *ServiceAccountSession) SetExpiresTimestamp(v string)`

SetExpiresTimestamp sets ExpiresTimestamp field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


