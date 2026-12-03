# CompleteProviderTask

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Result** | [**ProviderTaskResult**](ProviderTaskResult.md) |  | 
**Object** | Pointer to [**ProviderTaskCompletionObject**](ProviderTaskCompletionObject.md) |  | [optional] 
**Source** | Pointer to [**ProviderTaskCompletionSource**](ProviderTaskCompletionSource.md) |  | [optional] 
**AlreadyGone** | Pointer to **bool** | For a release task: the object was already gone | [optional] 
**Failure** | Pointer to [**ProviderTaskCompletionFailure**](ProviderTaskCompletionFailure.md) |  | [optional] 

## Methods

### NewCompleteProviderTask

`func NewCompleteProviderTask(result ProviderTaskResult, ) *CompleteProviderTask`

NewCompleteProviderTask instantiates a new CompleteProviderTask object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewCompleteProviderTaskWithDefaults

`func NewCompleteProviderTaskWithDefaults() *CompleteProviderTask`

NewCompleteProviderTaskWithDefaults instantiates a new CompleteProviderTask object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetResult

`func (o *CompleteProviderTask) GetResult() ProviderTaskResult`

GetResult returns the Result field if non-nil, zero value otherwise.

### GetResultOk

`func (o *CompleteProviderTask) GetResultOk() (*ProviderTaskResult, bool)`

GetResultOk returns a tuple with the Result field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetResult

`func (o *CompleteProviderTask) SetResult(v ProviderTaskResult)`

SetResult sets Result field to given value.


### GetObject

`func (o *CompleteProviderTask) GetObject() ProviderTaskCompletionObject`

GetObject returns the Object field if non-nil, zero value otherwise.

### GetObjectOk

`func (o *CompleteProviderTask) GetObjectOk() (*ProviderTaskCompletionObject, bool)`

GetObjectOk returns a tuple with the Object field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetObject

`func (o *CompleteProviderTask) SetObject(v ProviderTaskCompletionObject)`

SetObject sets Object field to given value.

### HasObject

`func (o *CompleteProviderTask) HasObject() bool`

HasObject returns a boolean if a field has been set.

### GetSource

`func (o *CompleteProviderTask) GetSource() ProviderTaskCompletionSource`

GetSource returns the Source field if non-nil, zero value otherwise.

### GetSourceOk

`func (o *CompleteProviderTask) GetSourceOk() (*ProviderTaskCompletionSource, bool)`

GetSourceOk returns a tuple with the Source field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSource

`func (o *CompleteProviderTask) SetSource(v ProviderTaskCompletionSource)`

SetSource sets Source field to given value.

### HasSource

`func (o *CompleteProviderTask) HasSource() bool`

HasSource returns a boolean if a field has been set.

### GetAlreadyGone

`func (o *CompleteProviderTask) GetAlreadyGone() bool`

GetAlreadyGone returns the AlreadyGone field if non-nil, zero value otherwise.

### GetAlreadyGoneOk

`func (o *CompleteProviderTask) GetAlreadyGoneOk() (*bool, bool)`

GetAlreadyGoneOk returns a tuple with the AlreadyGone field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAlreadyGone

`func (o *CompleteProviderTask) SetAlreadyGone(v bool)`

SetAlreadyGone sets AlreadyGone field to given value.

### HasAlreadyGone

`func (o *CompleteProviderTask) HasAlreadyGone() bool`

HasAlreadyGone returns a boolean if a field has been set.

### GetFailure

`func (o *CompleteProviderTask) GetFailure() ProviderTaskCompletionFailure`

GetFailure returns the Failure field if non-nil, zero value otherwise.

### GetFailureOk

`func (o *CompleteProviderTask) GetFailureOk() (*ProviderTaskCompletionFailure, bool)`

GetFailureOk returns a tuple with the Failure field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFailure

`func (o *CompleteProviderTask) SetFailure(v ProviderTaskCompletionFailure)`

SetFailure sets Failure field to given value.

### HasFailure

`func (o *CompleteProviderTask) HasFailure() bool`

HasFailure returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


