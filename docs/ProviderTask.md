# ProviderTask

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **string** | The task id, in decimal | 
**Type** | [**ProviderTaskType**](ProviderTaskType.md) |  | 
**Cancelled** | **bool** | An allocate task IPAM cancelled stays listed, cancelled, until a client closes it | 
**CreatedAt** | **time.Time** |  | 
**Allocate** | Pointer to **map[string]interface{}** | Present on an allocate task | [optional] 
**Release** | Pointer to **map[string]interface{}** | Present on a release task | [optional] 
**ValidateSource** | Pointer to **map[string]interface{}** | Present on a validate-source task | [optional] 

## Methods

### NewProviderTask

`func NewProviderTask(id string, type_ ProviderTaskType, cancelled bool, createdAt time.Time, ) *ProviderTask`

NewProviderTask instantiates a new ProviderTask object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewProviderTaskWithDefaults

`func NewProviderTaskWithDefaults() *ProviderTask`

NewProviderTaskWithDefaults instantiates a new ProviderTask object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *ProviderTask) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *ProviderTask) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *ProviderTask) SetId(v string)`

SetId sets Id field to given value.


### GetType

`func (o *ProviderTask) GetType() ProviderTaskType`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *ProviderTask) GetTypeOk() (*ProviderTaskType, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *ProviderTask) SetType(v ProviderTaskType)`

SetType sets Type field to given value.


### GetCancelled

`func (o *ProviderTask) GetCancelled() bool`

GetCancelled returns the Cancelled field if non-nil, zero value otherwise.

### GetCancelledOk

`func (o *ProviderTask) GetCancelledOk() (*bool, bool)`

GetCancelledOk returns a tuple with the Cancelled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCancelled

`func (o *ProviderTask) SetCancelled(v bool)`

SetCancelled sets Cancelled field to given value.


### GetCreatedAt

`func (o *ProviderTask) GetCreatedAt() time.Time`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *ProviderTask) GetCreatedAtOk() (*time.Time, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *ProviderTask) SetCreatedAt(v time.Time)`

SetCreatedAt sets CreatedAt field to given value.


### GetAllocate

`func (o *ProviderTask) GetAllocate() map[string]interface{}`

GetAllocate returns the Allocate field if non-nil, zero value otherwise.

### GetAllocateOk

`func (o *ProviderTask) GetAllocateOk() (*map[string]interface{}, bool)`

GetAllocateOk returns a tuple with the Allocate field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAllocate

`func (o *ProviderTask) SetAllocate(v map[string]interface{})`

SetAllocate sets Allocate field to given value.

### HasAllocate

`func (o *ProviderTask) HasAllocate() bool`

HasAllocate returns a boolean if a field has been set.

### GetRelease

`func (o *ProviderTask) GetRelease() map[string]interface{}`

GetRelease returns the Release field if non-nil, zero value otherwise.

### GetReleaseOk

`func (o *ProviderTask) GetReleaseOk() (*map[string]interface{}, bool)`

GetReleaseOk returns a tuple with the Release field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRelease

`func (o *ProviderTask) SetRelease(v map[string]interface{})`

SetRelease sets Release field to given value.

### HasRelease

`func (o *ProviderTask) HasRelease() bool`

HasRelease returns a boolean if a field has been set.

### GetValidateSource

`func (o *ProviderTask) GetValidateSource() map[string]interface{}`

GetValidateSource returns the ValidateSource field if non-nil, zero value otherwise.

### GetValidateSourceOk

`func (o *ProviderTask) GetValidateSourceOk() (*map[string]interface{}, bool)`

GetValidateSourceOk returns a tuple with the ValidateSource field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetValidateSource

`func (o *ProviderTask) SetValidateSource(v map[string]interface{})`

SetValidateSource sets ValidateSource field to given value.

### HasValidateSource

`func (o *ProviderTask) HasValidateSource() bool`

HasValidateSource returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


