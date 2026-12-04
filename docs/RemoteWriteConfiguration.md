# RemoteWriteConfiguration

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Enabled** | **bool** | Send out-of-band server metrics to the remote-write endpoint | 
**Url** | **string** | Prometheus remote-write URL, e.g. https://prometheus.example.com/api/v1/write | 
**AuthType** | **string** | How the requests authenticate | 
**BasicAuthUsername** | **string** | Basic auth user name (authType basic) | 
**BasicAuthPassword** | **string** | Basic auth password (authType basic; write-only, never returned by the API) | 
**BearerToken** | **string** | Bearer token (authType bearer; write-only, never returned by the API) | 
**TlsCa** | **string** | PEM contents of the CA that signed the receiver certificate (https URLs only) | 

## Methods

### NewRemoteWriteConfiguration

`func NewRemoteWriteConfiguration(enabled bool, url string, authType string, basicAuthUsername string, basicAuthPassword string, bearerToken string, tlsCa string, ) *RemoteWriteConfiguration`

NewRemoteWriteConfiguration instantiates a new RemoteWriteConfiguration object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewRemoteWriteConfigurationWithDefaults

`func NewRemoteWriteConfigurationWithDefaults() *RemoteWriteConfiguration`

NewRemoteWriteConfigurationWithDefaults instantiates a new RemoteWriteConfiguration object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetEnabled

`func (o *RemoteWriteConfiguration) GetEnabled() bool`

GetEnabled returns the Enabled field if non-nil, zero value otherwise.

### GetEnabledOk

`func (o *RemoteWriteConfiguration) GetEnabledOk() (*bool, bool)`

GetEnabledOk returns a tuple with the Enabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnabled

`func (o *RemoteWriteConfiguration) SetEnabled(v bool)`

SetEnabled sets Enabled field to given value.


### GetUrl

`func (o *RemoteWriteConfiguration) GetUrl() string`

GetUrl returns the Url field if non-nil, zero value otherwise.

### GetUrlOk

`func (o *RemoteWriteConfiguration) GetUrlOk() (*string, bool)`

GetUrlOk returns a tuple with the Url field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUrl

`func (o *RemoteWriteConfiguration) SetUrl(v string)`

SetUrl sets Url field to given value.


### GetAuthType

`func (o *RemoteWriteConfiguration) GetAuthType() string`

GetAuthType returns the AuthType field if non-nil, zero value otherwise.

### GetAuthTypeOk

`func (o *RemoteWriteConfiguration) GetAuthTypeOk() (*string, bool)`

GetAuthTypeOk returns a tuple with the AuthType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAuthType

`func (o *RemoteWriteConfiguration) SetAuthType(v string)`

SetAuthType sets AuthType field to given value.


### GetBasicAuthUsername

`func (o *RemoteWriteConfiguration) GetBasicAuthUsername() string`

GetBasicAuthUsername returns the BasicAuthUsername field if non-nil, zero value otherwise.

### GetBasicAuthUsernameOk

`func (o *RemoteWriteConfiguration) GetBasicAuthUsernameOk() (*string, bool)`

GetBasicAuthUsernameOk returns a tuple with the BasicAuthUsername field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBasicAuthUsername

`func (o *RemoteWriteConfiguration) SetBasicAuthUsername(v string)`

SetBasicAuthUsername sets BasicAuthUsername field to given value.


### GetBasicAuthPassword

`func (o *RemoteWriteConfiguration) GetBasicAuthPassword() string`

GetBasicAuthPassword returns the BasicAuthPassword field if non-nil, zero value otherwise.

### GetBasicAuthPasswordOk

`func (o *RemoteWriteConfiguration) GetBasicAuthPasswordOk() (*string, bool)`

GetBasicAuthPasswordOk returns a tuple with the BasicAuthPassword field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBasicAuthPassword

`func (o *RemoteWriteConfiguration) SetBasicAuthPassword(v string)`

SetBasicAuthPassword sets BasicAuthPassword field to given value.


### GetBearerToken

`func (o *RemoteWriteConfiguration) GetBearerToken() string`

GetBearerToken returns the BearerToken field if non-nil, zero value otherwise.

### GetBearerTokenOk

`func (o *RemoteWriteConfiguration) GetBearerTokenOk() (*string, bool)`

GetBearerTokenOk returns a tuple with the BearerToken field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBearerToken

`func (o *RemoteWriteConfiguration) SetBearerToken(v string)`

SetBearerToken sets BearerToken field to given value.


### GetTlsCa

`func (o *RemoteWriteConfiguration) GetTlsCa() string`

GetTlsCa returns the TlsCa field if non-nil, zero value otherwise.

### GetTlsCaOk

`func (o *RemoteWriteConfiguration) GetTlsCaOk() (*string, bool)`

GetTlsCaOk returns a tuple with the TlsCa field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTlsCa

`func (o *RemoteWriteConfiguration) SetTlsCa(v string)`

SetTlsCa sets TlsCa field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


