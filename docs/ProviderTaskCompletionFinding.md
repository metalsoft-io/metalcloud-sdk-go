# ProviderTaskCompletionFinding

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Severity** | [**ProviderTaskFindingSeverity**](ProviderTaskFindingSeverity.md) |  | 
**Code** | **string** |  | 
**Message** | **string** |  | 

## Methods

### NewProviderTaskCompletionFinding

`func NewProviderTaskCompletionFinding(severity ProviderTaskFindingSeverity, code string, message string, ) *ProviderTaskCompletionFinding`

NewProviderTaskCompletionFinding instantiates a new ProviderTaskCompletionFinding object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewProviderTaskCompletionFindingWithDefaults

`func NewProviderTaskCompletionFindingWithDefaults() *ProviderTaskCompletionFinding`

NewProviderTaskCompletionFindingWithDefaults instantiates a new ProviderTaskCompletionFinding object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetSeverity

`func (o *ProviderTaskCompletionFinding) GetSeverity() ProviderTaskFindingSeverity`

GetSeverity returns the Severity field if non-nil, zero value otherwise.

### GetSeverityOk

`func (o *ProviderTaskCompletionFinding) GetSeverityOk() (*ProviderTaskFindingSeverity, bool)`

GetSeverityOk returns a tuple with the Severity field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSeverity

`func (o *ProviderTaskCompletionFinding) SetSeverity(v ProviderTaskFindingSeverity)`

SetSeverity sets Severity field to given value.


### GetCode

`func (o *ProviderTaskCompletionFinding) GetCode() string`

GetCode returns the Code field if non-nil, zero value otherwise.

### GetCodeOk

`func (o *ProviderTaskCompletionFinding) GetCodeOk() (*string, bool)`

GetCodeOk returns a tuple with the Code field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCode

`func (o *ProviderTaskCompletionFinding) SetCode(v string)`

SetCode sets Code field to given value.


### GetMessage

`func (o *ProviderTaskCompletionFinding) GetMessage() string`

GetMessage returns the Message field if non-nil, zero value otherwise.

### GetMessageOk

`func (o *ProviderTaskCompletionFinding) GetMessageOk() (*string, bool)`

GetMessageOk returns a tuple with the Message field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMessage

`func (o *ProviderTaskCompletionFinding) SetMessage(v string)`

SetMessage sets Message field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


