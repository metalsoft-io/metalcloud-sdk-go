# ApiTokenSettings

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**DefaultValidityDuration** | **float32** | Validity in seconds offered for a new or regenerated token (apiTokenDefaultValidityDuration) | 
**MaxPerUser** | **float32** | How many API tokens a user may have (apiTokensMaxPerUser) | 
**MaxExpiresTimestamp** | **string** | ISO-8601 timestamp (UTC): the latest expiry a token created or regenerated now may have | 
**Grantable** | [**ApiTokenGrantable**](ApiTokenGrantable.md) | What the rules of a new token may grant, and the permissions it may list, per scope | 

## Methods

### NewApiTokenSettings

`func NewApiTokenSettings(defaultValidityDuration float32, maxPerUser float32, maxExpiresTimestamp string, grantable ApiTokenGrantable, ) *ApiTokenSettings`

NewApiTokenSettings instantiates a new ApiTokenSettings object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewApiTokenSettingsWithDefaults

`func NewApiTokenSettingsWithDefaults() *ApiTokenSettings`

NewApiTokenSettingsWithDefaults instantiates a new ApiTokenSettings object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetDefaultValidityDuration

`func (o *ApiTokenSettings) GetDefaultValidityDuration() float32`

GetDefaultValidityDuration returns the DefaultValidityDuration field if non-nil, zero value otherwise.

### GetDefaultValidityDurationOk

`func (o *ApiTokenSettings) GetDefaultValidityDurationOk() (*float32, bool)`

GetDefaultValidityDurationOk returns a tuple with the DefaultValidityDuration field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDefaultValidityDuration

`func (o *ApiTokenSettings) SetDefaultValidityDuration(v float32)`

SetDefaultValidityDuration sets DefaultValidityDuration field to given value.


### GetMaxPerUser

`func (o *ApiTokenSettings) GetMaxPerUser() float32`

GetMaxPerUser returns the MaxPerUser field if non-nil, zero value otherwise.

### GetMaxPerUserOk

`func (o *ApiTokenSettings) GetMaxPerUserOk() (*float32, bool)`

GetMaxPerUserOk returns a tuple with the MaxPerUser field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMaxPerUser

`func (o *ApiTokenSettings) SetMaxPerUser(v float32)`

SetMaxPerUser sets MaxPerUser field to given value.


### GetMaxExpiresTimestamp

`func (o *ApiTokenSettings) GetMaxExpiresTimestamp() string`

GetMaxExpiresTimestamp returns the MaxExpiresTimestamp field if non-nil, zero value otherwise.

### GetMaxExpiresTimestampOk

`func (o *ApiTokenSettings) GetMaxExpiresTimestampOk() (*string, bool)`

GetMaxExpiresTimestampOk returns a tuple with the MaxExpiresTimestamp field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMaxExpiresTimestamp

`func (o *ApiTokenSettings) SetMaxExpiresTimestamp(v string)`

SetMaxExpiresTimestamp sets MaxExpiresTimestamp field to given value.


### GetGrantable

`func (o *ApiTokenSettings) GetGrantable() ApiTokenGrantable`

GetGrantable returns the Grantable field if non-nil, zero value otherwise.

### GetGrantableOk

`func (o *ApiTokenSettings) GetGrantableOk() (*ApiTokenGrantable, bool)`

GetGrantableOk returns a tuple with the Grantable field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGrantable

`func (o *ApiTokenSettings) SetGrantable(v ApiTokenGrantable)`

SetGrantable sets Grantable field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


