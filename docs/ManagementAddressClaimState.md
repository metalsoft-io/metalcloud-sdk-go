# ManagementAddressClaimState

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ClaimBacked** | **bool** | False: the address is not claim-backed, the other fields are empty. | 
**Status** | Pointer to **NullableString** | The status of the generation shown: the pending one when a newer one is live or failed. | [optional] 
**StatusReason** | Pointer to **NullableString** | Why the generation is in its status. | [optional] 
**StatusMessage** | Pointer to **NullableString** |  | [optional] 
**Conditions** | [**[]ManagementAddressClaimCondition**](ManagementAddressClaimCondition.md) |  | 
**Address** | Pointer to **NullableString** | The address the record holds now (the current generation), without a prefix length. | [optional] 
**PendingAddress** | Pointer to **NullableString** | The address a pending generation books or holds (an edit not applied yet). | [optional] 
**FailedAt** | Pointer to **NullableTime** | When the shown generation failed (ISO 8601); null unless it failed. | [optional] 

## Methods

### NewManagementAddressClaimState

`func NewManagementAddressClaimState(claimBacked bool, conditions []ManagementAddressClaimCondition, ) *ManagementAddressClaimState`

NewManagementAddressClaimState instantiates a new ManagementAddressClaimState object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewManagementAddressClaimStateWithDefaults

`func NewManagementAddressClaimStateWithDefaults() *ManagementAddressClaimState`

NewManagementAddressClaimStateWithDefaults instantiates a new ManagementAddressClaimState object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetClaimBacked

`func (o *ManagementAddressClaimState) GetClaimBacked() bool`

GetClaimBacked returns the ClaimBacked field if non-nil, zero value otherwise.

### GetClaimBackedOk

`func (o *ManagementAddressClaimState) GetClaimBackedOk() (*bool, bool)`

GetClaimBackedOk returns a tuple with the ClaimBacked field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClaimBacked

`func (o *ManagementAddressClaimState) SetClaimBacked(v bool)`

SetClaimBacked sets ClaimBacked field to given value.


### GetStatus

`func (o *ManagementAddressClaimState) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *ManagementAddressClaimState) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *ManagementAddressClaimState) SetStatus(v string)`

SetStatus sets Status field to given value.

### HasStatus

`func (o *ManagementAddressClaimState) HasStatus() bool`

HasStatus returns a boolean if a field has been set.

### SetStatusNil

`func (o *ManagementAddressClaimState) SetStatusNil(b bool)`

 SetStatusNil sets the value for Status to be an explicit nil

### UnsetStatus
`func (o *ManagementAddressClaimState) UnsetStatus()`

UnsetStatus ensures that no value is present for Status, not even an explicit nil
### GetStatusReason

`func (o *ManagementAddressClaimState) GetStatusReason() string`

GetStatusReason returns the StatusReason field if non-nil, zero value otherwise.

### GetStatusReasonOk

`func (o *ManagementAddressClaimState) GetStatusReasonOk() (*string, bool)`

GetStatusReasonOk returns a tuple with the StatusReason field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatusReason

`func (o *ManagementAddressClaimState) SetStatusReason(v string)`

SetStatusReason sets StatusReason field to given value.

### HasStatusReason

`func (o *ManagementAddressClaimState) HasStatusReason() bool`

HasStatusReason returns a boolean if a field has been set.

### SetStatusReasonNil

`func (o *ManagementAddressClaimState) SetStatusReasonNil(b bool)`

 SetStatusReasonNil sets the value for StatusReason to be an explicit nil

### UnsetStatusReason
`func (o *ManagementAddressClaimState) UnsetStatusReason()`

UnsetStatusReason ensures that no value is present for StatusReason, not even an explicit nil
### GetStatusMessage

`func (o *ManagementAddressClaimState) GetStatusMessage() string`

GetStatusMessage returns the StatusMessage field if non-nil, zero value otherwise.

### GetStatusMessageOk

`func (o *ManagementAddressClaimState) GetStatusMessageOk() (*string, bool)`

GetStatusMessageOk returns a tuple with the StatusMessage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatusMessage

`func (o *ManagementAddressClaimState) SetStatusMessage(v string)`

SetStatusMessage sets StatusMessage field to given value.

### HasStatusMessage

`func (o *ManagementAddressClaimState) HasStatusMessage() bool`

HasStatusMessage returns a boolean if a field has been set.

### SetStatusMessageNil

`func (o *ManagementAddressClaimState) SetStatusMessageNil(b bool)`

 SetStatusMessageNil sets the value for StatusMessage to be an explicit nil

### UnsetStatusMessage
`func (o *ManagementAddressClaimState) UnsetStatusMessage()`

UnsetStatusMessage ensures that no value is present for StatusMessage, not even an explicit nil
### GetConditions

`func (o *ManagementAddressClaimState) GetConditions() []ManagementAddressClaimCondition`

GetConditions returns the Conditions field if non-nil, zero value otherwise.

### GetConditionsOk

`func (o *ManagementAddressClaimState) GetConditionsOk() (*[]ManagementAddressClaimCondition, bool)`

GetConditionsOk returns a tuple with the Conditions field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetConditions

`func (o *ManagementAddressClaimState) SetConditions(v []ManagementAddressClaimCondition)`

SetConditions sets Conditions field to given value.


### GetAddress

`func (o *ManagementAddressClaimState) GetAddress() string`

GetAddress returns the Address field if non-nil, zero value otherwise.

### GetAddressOk

`func (o *ManagementAddressClaimState) GetAddressOk() (*string, bool)`

GetAddressOk returns a tuple with the Address field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAddress

`func (o *ManagementAddressClaimState) SetAddress(v string)`

SetAddress sets Address field to given value.

### HasAddress

`func (o *ManagementAddressClaimState) HasAddress() bool`

HasAddress returns a boolean if a field has been set.

### SetAddressNil

`func (o *ManagementAddressClaimState) SetAddressNil(b bool)`

 SetAddressNil sets the value for Address to be an explicit nil

### UnsetAddress
`func (o *ManagementAddressClaimState) UnsetAddress()`

UnsetAddress ensures that no value is present for Address, not even an explicit nil
### GetPendingAddress

`func (o *ManagementAddressClaimState) GetPendingAddress() string`

GetPendingAddress returns the PendingAddress field if non-nil, zero value otherwise.

### GetPendingAddressOk

`func (o *ManagementAddressClaimState) GetPendingAddressOk() (*string, bool)`

GetPendingAddressOk returns a tuple with the PendingAddress field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPendingAddress

`func (o *ManagementAddressClaimState) SetPendingAddress(v string)`

SetPendingAddress sets PendingAddress field to given value.

### HasPendingAddress

`func (o *ManagementAddressClaimState) HasPendingAddress() bool`

HasPendingAddress returns a boolean if a field has been set.

### SetPendingAddressNil

`func (o *ManagementAddressClaimState) SetPendingAddressNil(b bool)`

 SetPendingAddressNil sets the value for PendingAddress to be an explicit nil

### UnsetPendingAddress
`func (o *ManagementAddressClaimState) UnsetPendingAddress()`

UnsetPendingAddress ensures that no value is present for PendingAddress, not even an explicit nil
### GetFailedAt

`func (o *ManagementAddressClaimState) GetFailedAt() time.Time`

GetFailedAt returns the FailedAt field if non-nil, zero value otherwise.

### GetFailedAtOk

`func (o *ManagementAddressClaimState) GetFailedAtOk() (*time.Time, bool)`

GetFailedAtOk returns a tuple with the FailedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFailedAt

`func (o *ManagementAddressClaimState) SetFailedAt(v time.Time)`

SetFailedAt sets FailedAt field to given value.

### HasFailedAt

`func (o *ManagementAddressClaimState) HasFailedAt() bool`

HasFailedAt returns a boolean if a field has been set.

### SetFailedAtNil

`func (o *ManagementAddressClaimState) SetFailedAtNil(b bool)`

 SetFailedAtNil sets the value for FailedAt to be an explicit nil

### UnsetFailedAt
`func (o *ManagementAddressClaimState) UnsetFailedAt()`

UnsetFailedAt ensures that no value is present for FailedAt, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


