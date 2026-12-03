# CliLoginRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**UserCode** | **string** | The code of the request, XXXX-XXXX | 
**ClientName** | **string** | The name of the client that asked to sign in | 
**ClientVersion** | **string** | The version of the client | 
**RequestIp** | **string** | The IP address the request came from | 
**UserAgent** | **string** | The user agent the request came with | 
**CreatedTimestamp** | **string** | ISO-8601 timestamp (UTC) when the request was made | 
**ExpiresTimestamp** | **string** | ISO-8601 timestamp (UTC) when the request expires | 

## Methods

### NewCliLoginRequest

`func NewCliLoginRequest(userCode string, clientName string, clientVersion string, requestIp string, userAgent string, createdTimestamp string, expiresTimestamp string, ) *CliLoginRequest`

NewCliLoginRequest instantiates a new CliLoginRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewCliLoginRequestWithDefaults

`func NewCliLoginRequestWithDefaults() *CliLoginRequest`

NewCliLoginRequestWithDefaults instantiates a new CliLoginRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetUserCode

`func (o *CliLoginRequest) GetUserCode() string`

GetUserCode returns the UserCode field if non-nil, zero value otherwise.

### GetUserCodeOk

`func (o *CliLoginRequest) GetUserCodeOk() (*string, bool)`

GetUserCodeOk returns a tuple with the UserCode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUserCode

`func (o *CliLoginRequest) SetUserCode(v string)`

SetUserCode sets UserCode field to given value.


### GetClientName

`func (o *CliLoginRequest) GetClientName() string`

GetClientName returns the ClientName field if non-nil, zero value otherwise.

### GetClientNameOk

`func (o *CliLoginRequest) GetClientNameOk() (*string, bool)`

GetClientNameOk returns a tuple with the ClientName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClientName

`func (o *CliLoginRequest) SetClientName(v string)`

SetClientName sets ClientName field to given value.


### GetClientVersion

`func (o *CliLoginRequest) GetClientVersion() string`

GetClientVersion returns the ClientVersion field if non-nil, zero value otherwise.

### GetClientVersionOk

`func (o *CliLoginRequest) GetClientVersionOk() (*string, bool)`

GetClientVersionOk returns a tuple with the ClientVersion field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClientVersion

`func (o *CliLoginRequest) SetClientVersion(v string)`

SetClientVersion sets ClientVersion field to given value.


### GetRequestIp

`func (o *CliLoginRequest) GetRequestIp() string`

GetRequestIp returns the RequestIp field if non-nil, zero value otherwise.

### GetRequestIpOk

`func (o *CliLoginRequest) GetRequestIpOk() (*string, bool)`

GetRequestIpOk returns a tuple with the RequestIp field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRequestIp

`func (o *CliLoginRequest) SetRequestIp(v string)`

SetRequestIp sets RequestIp field to given value.


### GetUserAgent

`func (o *CliLoginRequest) GetUserAgent() string`

GetUserAgent returns the UserAgent field if non-nil, zero value otherwise.

### GetUserAgentOk

`func (o *CliLoginRequest) GetUserAgentOk() (*string, bool)`

GetUserAgentOk returns a tuple with the UserAgent field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUserAgent

`func (o *CliLoginRequest) SetUserAgent(v string)`

SetUserAgent sets UserAgent field to given value.


### GetCreatedTimestamp

`func (o *CliLoginRequest) GetCreatedTimestamp() string`

GetCreatedTimestamp returns the CreatedTimestamp field if non-nil, zero value otherwise.

### GetCreatedTimestampOk

`func (o *CliLoginRequest) GetCreatedTimestampOk() (*string, bool)`

GetCreatedTimestampOk returns a tuple with the CreatedTimestamp field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedTimestamp

`func (o *CliLoginRequest) SetCreatedTimestamp(v string)`

SetCreatedTimestamp sets CreatedTimestamp field to given value.


### GetExpiresTimestamp

`func (o *CliLoginRequest) GetExpiresTimestamp() string`

GetExpiresTimestamp returns the ExpiresTimestamp field if non-nil, zero value otherwise.

### GetExpiresTimestampOk

`func (o *CliLoginRequest) GetExpiresTimestampOk() (*string, bool)`

GetExpiresTimestampOk returns a tuple with the ExpiresTimestamp field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExpiresTimestamp

`func (o *CliLoginRequest) SetExpiresTimestamp(v string)`

SetExpiresTimestamp sets ExpiresTimestamp field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


