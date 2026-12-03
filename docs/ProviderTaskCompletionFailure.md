# ProviderTaskCompletionFailure

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Code** | **string** |  | 
**Retryable** | **bool** | IPAM queues another attempt after a back-off when true | 
**Message** | **string** |  | 

## Methods

### NewProviderTaskCompletionFailure

`func NewProviderTaskCompletionFailure(code string, retryable bool, message string, ) *ProviderTaskCompletionFailure`

NewProviderTaskCompletionFailure instantiates a new ProviderTaskCompletionFailure object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewProviderTaskCompletionFailureWithDefaults

`func NewProviderTaskCompletionFailureWithDefaults() *ProviderTaskCompletionFailure`

NewProviderTaskCompletionFailureWithDefaults instantiates a new ProviderTaskCompletionFailure object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetCode

`func (o *ProviderTaskCompletionFailure) GetCode() string`

GetCode returns the Code field if non-nil, zero value otherwise.

### GetCodeOk

`func (o *ProviderTaskCompletionFailure) GetCodeOk() (*string, bool)`

GetCodeOk returns a tuple with the Code field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCode

`func (o *ProviderTaskCompletionFailure) SetCode(v string)`

SetCode sets Code field to given value.


### GetRetryable

`func (o *ProviderTaskCompletionFailure) GetRetryable() bool`

GetRetryable returns the Retryable field if non-nil, zero value otherwise.

### GetRetryableOk

`func (o *ProviderTaskCompletionFailure) GetRetryableOk() (*bool, bool)`

GetRetryableOk returns a tuple with the Retryable field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRetryable

`func (o *ProviderTaskCompletionFailure) SetRetryable(v bool)`

SetRetryable sets Retryable field to given value.


### GetMessage

`func (o *ProviderTaskCompletionFailure) GetMessage() string`

GetMessage returns the Message field if non-nil, zero value otherwise.

### GetMessageOk

`func (o *ProviderTaskCompletionFailure) GetMessageOk() (*string, bool)`

GetMessageOk returns a tuple with the Message field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMessage

`func (o *ProviderTaskCompletionFailure) SetMessage(v string)`

SetMessage sets Message field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


