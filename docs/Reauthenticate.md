# Reauthenticate

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Password** | Pointer to **string** | The current password of the user | [optional] 
**AuthenticatorCode** | Pointer to **string** | Authenticator (2FA) code of the user | [optional] 

## Methods

### NewReauthenticate

`func NewReauthenticate() *Reauthenticate`

NewReauthenticate instantiates a new Reauthenticate object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewReauthenticateWithDefaults

`func NewReauthenticateWithDefaults() *Reauthenticate`

NewReauthenticateWithDefaults instantiates a new Reauthenticate object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetPassword

`func (o *Reauthenticate) GetPassword() string`

GetPassword returns the Password field if non-nil, zero value otherwise.

### GetPasswordOk

`func (o *Reauthenticate) GetPasswordOk() (*string, bool)`

GetPasswordOk returns a tuple with the Password field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPassword

`func (o *Reauthenticate) SetPassword(v string)`

SetPassword sets Password field to given value.

### HasPassword

`func (o *Reauthenticate) HasPassword() bool`

HasPassword returns a boolean if a field has been set.

### GetAuthenticatorCode

`func (o *Reauthenticate) GetAuthenticatorCode() string`

GetAuthenticatorCode returns the AuthenticatorCode field if non-nil, zero value otherwise.

### GetAuthenticatorCodeOk

`func (o *Reauthenticate) GetAuthenticatorCodeOk() (*string, bool)`

GetAuthenticatorCodeOk returns a tuple with the AuthenticatorCode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAuthenticatorCode

`func (o *Reauthenticate) SetAuthenticatorCode(v string)`

SetAuthenticatorCode sets AuthenticatorCode field to given value.

### HasAuthenticatorCode

`func (o *Reauthenticate) HasAuthenticatorCode() bool`

HasAuthenticatorCode returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


