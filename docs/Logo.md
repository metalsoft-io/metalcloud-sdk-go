# Logo

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Light** | Pointer to **string** | Logo for light backgrounds (base64 SVG) | [optional] 
**Dark** | Pointer to **string** | Logo for dark backgrounds (base64 SVG) | [optional] 
**Email** | Pointer to **string** | Logo for email templates (base64 SVG) | [optional] 

## Methods

### NewLogo

`func NewLogo() *Logo`

NewLogo instantiates a new Logo object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewLogoWithDefaults

`func NewLogoWithDefaults() *Logo`

NewLogoWithDefaults instantiates a new Logo object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetLight

`func (o *Logo) GetLight() string`

GetLight returns the Light field if non-nil, zero value otherwise.

### GetLightOk

`func (o *Logo) GetLightOk() (*string, bool)`

GetLightOk returns a tuple with the Light field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLight

`func (o *Logo) SetLight(v string)`

SetLight sets Light field to given value.

### HasLight

`func (o *Logo) HasLight() bool`

HasLight returns a boolean if a field has been set.

### GetDark

`func (o *Logo) GetDark() string`

GetDark returns the Dark field if non-nil, zero value otherwise.

### GetDarkOk

`func (o *Logo) GetDarkOk() (*string, bool)`

GetDarkOk returns a tuple with the Dark field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDark

`func (o *Logo) SetDark(v string)`

SetDark sets Dark field to given value.

### HasDark

`func (o *Logo) HasDark() bool`

HasDark returns a boolean if a field has been set.

### GetEmail

`func (o *Logo) GetEmail() string`

GetEmail returns the Email field if non-nil, zero value otherwise.

### GetEmailOk

`func (o *Logo) GetEmailOk() (*string, bool)`

GetEmailOk returns a tuple with the Email field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEmail

`func (o *Logo) SetEmail(v string)`

SetEmail sets Email field to given value.

### HasEmail

`func (o *Logo) HasEmail() bool`

HasEmail returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


