# RegenerateApiToken

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ExpiresTimestamp** | **time.Time** | ISO-8601 timestamp when the regenerated token expires, e.g. 2027-01-01T00:00:00Z; in the future, at most 5 years ahead. A date alone means midnight UTC; a time without an offset is read as UTC. | 

## Methods

### NewRegenerateApiToken

`func NewRegenerateApiToken(expiresTimestamp time.Time, ) *RegenerateApiToken`

NewRegenerateApiToken instantiates a new RegenerateApiToken object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewRegenerateApiTokenWithDefaults

`func NewRegenerateApiTokenWithDefaults() *RegenerateApiToken`

NewRegenerateApiTokenWithDefaults instantiates a new RegenerateApiToken object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetExpiresTimestamp

`func (o *RegenerateApiToken) GetExpiresTimestamp() time.Time`

GetExpiresTimestamp returns the ExpiresTimestamp field if non-nil, zero value otherwise.

### GetExpiresTimestampOk

`func (o *RegenerateApiToken) GetExpiresTimestampOk() (*time.Time, bool)`

GetExpiresTimestampOk returns a tuple with the ExpiresTimestamp field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExpiresTimestamp

`func (o *RegenerateApiToken) SetExpiresTimestamp(v time.Time)`

SetExpiresTimestamp sets ExpiresTimestamp field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


