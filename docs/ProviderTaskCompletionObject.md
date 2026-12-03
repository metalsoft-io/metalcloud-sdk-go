# ProviderTaskCompletionObject

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Value** | **string** | The allocated value | 
**Locator** | **string** | The object&#39;s id at the provider | 
**AttemptId** | **string** | The attempt id of the task&#39;s payload | 

## Methods

### NewProviderTaskCompletionObject

`func NewProviderTaskCompletionObject(value string, locator string, attemptId string, ) *ProviderTaskCompletionObject`

NewProviderTaskCompletionObject instantiates a new ProviderTaskCompletionObject object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewProviderTaskCompletionObjectWithDefaults

`func NewProviderTaskCompletionObjectWithDefaults() *ProviderTaskCompletionObject`

NewProviderTaskCompletionObjectWithDefaults instantiates a new ProviderTaskCompletionObject object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetValue

`func (o *ProviderTaskCompletionObject) GetValue() string`

GetValue returns the Value field if non-nil, zero value otherwise.

### GetValueOk

`func (o *ProviderTaskCompletionObject) GetValueOk() (*string, bool)`

GetValueOk returns a tuple with the Value field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetValue

`func (o *ProviderTaskCompletionObject) SetValue(v string)`

SetValue sets Value field to given value.


### GetLocator

`func (o *ProviderTaskCompletionObject) GetLocator() string`

GetLocator returns the Locator field if non-nil, zero value otherwise.

### GetLocatorOk

`func (o *ProviderTaskCompletionObject) GetLocatorOk() (*string, bool)`

GetLocatorOk returns a tuple with the Locator field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLocator

`func (o *ProviderTaskCompletionObject) SetLocator(v string)`

SetLocator sets Locator field to given value.


### GetAttemptId

`func (o *ProviderTaskCompletionObject) GetAttemptId() string`

GetAttemptId returns the AttemptId field if non-nil, zero value otherwise.

### GetAttemptIdOk

`func (o *ProviderTaskCompletionObject) GetAttemptIdOk() (*string, bool)`

GetAttemptIdOk returns a tuple with the AttemptId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAttemptId

`func (o *ProviderTaskCompletionObject) SetAttemptId(v string)`

SetAttemptId sets AttemptId field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


