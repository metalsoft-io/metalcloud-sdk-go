# CliLoginToken

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Status** | **string** | Whether the user approved the sign-in | 
**Token** | Pointer to **string** | The session token; returned once, when approved | [optional] 
**ExpiresTimestamp** | Pointer to **string** | ISO-8601 timestamp (UTC) when the session expires | [optional] 
**User** | Pointer to [**CliLoginTokenUser**](CliLoginTokenUser.md) | Who the session belongs to | [optional] 

## Methods

### NewCliLoginToken

`func NewCliLoginToken(status string, ) *CliLoginToken`

NewCliLoginToken instantiates a new CliLoginToken object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewCliLoginTokenWithDefaults

`func NewCliLoginTokenWithDefaults() *CliLoginToken`

NewCliLoginTokenWithDefaults instantiates a new CliLoginToken object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetStatus

`func (o *CliLoginToken) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *CliLoginToken) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *CliLoginToken) SetStatus(v string)`

SetStatus sets Status field to given value.


### GetToken

`func (o *CliLoginToken) GetToken() string`

GetToken returns the Token field if non-nil, zero value otherwise.

### GetTokenOk

`func (o *CliLoginToken) GetTokenOk() (*string, bool)`

GetTokenOk returns a tuple with the Token field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetToken

`func (o *CliLoginToken) SetToken(v string)`

SetToken sets Token field to given value.

### HasToken

`func (o *CliLoginToken) HasToken() bool`

HasToken returns a boolean if a field has been set.

### GetExpiresTimestamp

`func (o *CliLoginToken) GetExpiresTimestamp() string`

GetExpiresTimestamp returns the ExpiresTimestamp field if non-nil, zero value otherwise.

### GetExpiresTimestampOk

`func (o *CliLoginToken) GetExpiresTimestampOk() (*string, bool)`

GetExpiresTimestampOk returns a tuple with the ExpiresTimestamp field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExpiresTimestamp

`func (o *CliLoginToken) SetExpiresTimestamp(v string)`

SetExpiresTimestamp sets ExpiresTimestamp field to given value.

### HasExpiresTimestamp

`func (o *CliLoginToken) HasExpiresTimestamp() bool`

HasExpiresTimestamp returns a boolean if a field has been set.

### GetUser

`func (o *CliLoginToken) GetUser() CliLoginTokenUser`

GetUser returns the User field if non-nil, zero value otherwise.

### GetUserOk

`func (o *CliLoginToken) GetUserOk() (*CliLoginTokenUser, bool)`

GetUserOk returns a tuple with the User field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUser

`func (o *CliLoginToken) SetUser(v CliLoginTokenUser)`

SetUser sets User field to given value.

### HasUser

`func (o *CliLoginToken) HasUser() bool`

HasUser returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


