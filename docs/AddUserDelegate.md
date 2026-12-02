# AddUserDelegate

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**UserEmail** | Pointer to **string** | The email of the delegate. Exactly one of userEmail or userId must be provided. | [optional] 
**UserId** | Pointer to **int64** | The id of the delegate. Exactly one of userEmail or userId must be provided. Use userId to reference users without a valid email address (e.g. LDAP users). | [optional] 

## Methods

### NewAddUserDelegate

`func NewAddUserDelegate() *AddUserDelegate`

NewAddUserDelegate instantiates a new AddUserDelegate object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAddUserDelegateWithDefaults

`func NewAddUserDelegateWithDefaults() *AddUserDelegate`

NewAddUserDelegateWithDefaults instantiates a new AddUserDelegate object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetUserEmail

`func (o *AddUserDelegate) GetUserEmail() string`

GetUserEmail returns the UserEmail field if non-nil, zero value otherwise.

### GetUserEmailOk

`func (o *AddUserDelegate) GetUserEmailOk() (*string, bool)`

GetUserEmailOk returns a tuple with the UserEmail field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUserEmail

`func (o *AddUserDelegate) SetUserEmail(v string)`

SetUserEmail sets UserEmail field to given value.

### HasUserEmail

`func (o *AddUserDelegate) HasUserEmail() bool`

HasUserEmail returns a boolean if a field has been set.

### GetUserId

`func (o *AddUserDelegate) GetUserId() int64`

GetUserId returns the UserId field if non-nil, zero value otherwise.

### GetUserIdOk

`func (o *AddUserDelegate) GetUserIdOk() (*int64, bool)`

GetUserIdOk returns a tuple with the UserId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUserId

`func (o *AddUserDelegate) SetUserId(v int64)`

SetUserId sets UserId field to given value.

### HasUserId

`func (o *AddUserDelegate) HasUserId() bool`

HasUserId returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


