# CliLoginStarted

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**DeviceCode** | **string** | Secret of the client; it polls with it. Shown to nobody | 
**UserCode** | **string** | The code the user checks in the browser, XXXX-XXXX | 
**VerificationUri** | **string** | The page where the user approves the sign-in | 
**VerificationUriComplete** | **string** | The same page with the user code filled in | 
**ExpiresIn** | **int64** | Seconds the request stays valid | 
**Interval** | **int64** | Minimum seconds between two polls | 

## Methods

### NewCliLoginStarted

`func NewCliLoginStarted(deviceCode string, userCode string, verificationUri string, verificationUriComplete string, expiresIn int64, interval int64, ) *CliLoginStarted`

NewCliLoginStarted instantiates a new CliLoginStarted object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewCliLoginStartedWithDefaults

`func NewCliLoginStartedWithDefaults() *CliLoginStarted`

NewCliLoginStartedWithDefaults instantiates a new CliLoginStarted object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetDeviceCode

`func (o *CliLoginStarted) GetDeviceCode() string`

GetDeviceCode returns the DeviceCode field if non-nil, zero value otherwise.

### GetDeviceCodeOk

`func (o *CliLoginStarted) GetDeviceCodeOk() (*string, bool)`

GetDeviceCodeOk returns a tuple with the DeviceCode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDeviceCode

`func (o *CliLoginStarted) SetDeviceCode(v string)`

SetDeviceCode sets DeviceCode field to given value.


### GetUserCode

`func (o *CliLoginStarted) GetUserCode() string`

GetUserCode returns the UserCode field if non-nil, zero value otherwise.

### GetUserCodeOk

`func (o *CliLoginStarted) GetUserCodeOk() (*string, bool)`

GetUserCodeOk returns a tuple with the UserCode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUserCode

`func (o *CliLoginStarted) SetUserCode(v string)`

SetUserCode sets UserCode field to given value.


### GetVerificationUri

`func (o *CliLoginStarted) GetVerificationUri() string`

GetVerificationUri returns the VerificationUri field if non-nil, zero value otherwise.

### GetVerificationUriOk

`func (o *CliLoginStarted) GetVerificationUriOk() (*string, bool)`

GetVerificationUriOk returns a tuple with the VerificationUri field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVerificationUri

`func (o *CliLoginStarted) SetVerificationUri(v string)`

SetVerificationUri sets VerificationUri field to given value.


### GetVerificationUriComplete

`func (o *CliLoginStarted) GetVerificationUriComplete() string`

GetVerificationUriComplete returns the VerificationUriComplete field if non-nil, zero value otherwise.

### GetVerificationUriCompleteOk

`func (o *CliLoginStarted) GetVerificationUriCompleteOk() (*string, bool)`

GetVerificationUriCompleteOk returns a tuple with the VerificationUriComplete field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVerificationUriComplete

`func (o *CliLoginStarted) SetVerificationUriComplete(v string)`

SetVerificationUriComplete sets VerificationUriComplete field to given value.


### GetExpiresIn

`func (o *CliLoginStarted) GetExpiresIn() int64`

GetExpiresIn returns the ExpiresIn field if non-nil, zero value otherwise.

### GetExpiresInOk

`func (o *CliLoginStarted) GetExpiresInOk() (*int64, bool)`

GetExpiresInOk returns a tuple with the ExpiresIn field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExpiresIn

`func (o *CliLoginStarted) SetExpiresIn(v int64)`

SetExpiresIn sets ExpiresIn field to given value.


### GetInterval

`func (o *CliLoginStarted) GetInterval() int64`

GetInterval returns the Interval field if non-nil, zero value otherwise.

### GetIntervalOk

`func (o *CliLoginStarted) GetIntervalOk() (*int64, bool)`

GetIntervalOk returns a tuple with the Interval field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInterval

`func (o *CliLoginStarted) SetInterval(v int64)`

SetInterval sets Interval field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


