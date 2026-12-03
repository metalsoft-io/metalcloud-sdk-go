# ProviderTaskCompletionSource

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Container** | **string** | The pool&#39;s container at the provider | 
**View** | Pointer to **map[string]interface{}** | Free-form, stored as given | [optional] 
**Findings** | Pointer to [**[]ProviderTaskCompletionFinding**](ProviderTaskCompletionFinding.md) |  | [optional] 

## Methods

### NewProviderTaskCompletionSource

`func NewProviderTaskCompletionSource(container string, ) *ProviderTaskCompletionSource`

NewProviderTaskCompletionSource instantiates a new ProviderTaskCompletionSource object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewProviderTaskCompletionSourceWithDefaults

`func NewProviderTaskCompletionSourceWithDefaults() *ProviderTaskCompletionSource`

NewProviderTaskCompletionSourceWithDefaults instantiates a new ProviderTaskCompletionSource object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetContainer

`func (o *ProviderTaskCompletionSource) GetContainer() string`

GetContainer returns the Container field if non-nil, zero value otherwise.

### GetContainerOk

`func (o *ProviderTaskCompletionSource) GetContainerOk() (*string, bool)`

GetContainerOk returns a tuple with the Container field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContainer

`func (o *ProviderTaskCompletionSource) SetContainer(v string)`

SetContainer sets Container field to given value.


### GetView

`func (o *ProviderTaskCompletionSource) GetView() map[string]interface{}`

GetView returns the View field if non-nil, zero value otherwise.

### GetViewOk

`func (o *ProviderTaskCompletionSource) GetViewOk() (*map[string]interface{}, bool)`

GetViewOk returns a tuple with the View field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetView

`func (o *ProviderTaskCompletionSource) SetView(v map[string]interface{})`

SetView sets View field to given value.

### HasView

`func (o *ProviderTaskCompletionSource) HasView() bool`

HasView returns a boolean if a field has been set.

### GetFindings

`func (o *ProviderTaskCompletionSource) GetFindings() []ProviderTaskCompletionFinding`

GetFindings returns the Findings field if non-nil, zero value otherwise.

### GetFindingsOk

`func (o *ProviderTaskCompletionSource) GetFindingsOk() (*[]ProviderTaskCompletionFinding, bool)`

GetFindingsOk returns a tuple with the Findings field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFindings

`func (o *ProviderTaskCompletionSource) SetFindings(v []ProviderTaskCompletionFinding)`

SetFindings sets Findings field to given value.

### HasFindings

`func (o *ProviderTaskCompletionSource) HasFindings() bool`

HasFindings returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


