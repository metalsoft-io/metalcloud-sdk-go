# ApiTokenGrantableSubject

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Subject** | **string** | Policy subject; all stands for every subject | 
**Actions** | **[]string** | The actions a token rule may grant on the subject | 

## Methods

### NewApiTokenGrantableSubject

`func NewApiTokenGrantableSubject(subject string, actions []string, ) *ApiTokenGrantableSubject`

NewApiTokenGrantableSubject instantiates a new ApiTokenGrantableSubject object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewApiTokenGrantableSubjectWithDefaults

`func NewApiTokenGrantableSubjectWithDefaults() *ApiTokenGrantableSubject`

NewApiTokenGrantableSubjectWithDefaults instantiates a new ApiTokenGrantableSubject object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetSubject

`func (o *ApiTokenGrantableSubject) GetSubject() string`

GetSubject returns the Subject field if non-nil, zero value otherwise.

### GetSubjectOk

`func (o *ApiTokenGrantableSubject) GetSubjectOk() (*string, bool)`

GetSubjectOk returns a tuple with the Subject field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSubject

`func (o *ApiTokenGrantableSubject) SetSubject(v string)`

SetSubject sets Subject field to given value.


### GetActions

`func (o *ApiTokenGrantableSubject) GetActions() []string`

GetActions returns the Actions field if non-nil, zero value otherwise.

### GetActionsOk

`func (o *ApiTokenGrantableSubject) GetActionsOk() (*[]string, bool)`

GetActionsOk returns a tuple with the Actions field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetActions

`func (o *ApiTokenGrantableSubject) SetActions(v []string)`

SetActions sets Actions field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


