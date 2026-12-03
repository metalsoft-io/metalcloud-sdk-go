# NetworkDeviceCredentials

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Username** | **string** |  | 
**Password** | **string** |  | 
**SnmpPassword** | Pointer to **string** | The SNMP password of the network device. | [optional] 
**ApiUsername** | Pointer to **string** | The username to access the network device API, if different from the management username. | [optional] 
**ApiPassword** | Pointer to **string** | The password to access the network device API, if different from the management password. | [optional] 

## Methods

### NewNetworkDeviceCredentials

`func NewNetworkDeviceCredentials(username string, password string, ) *NetworkDeviceCredentials`

NewNetworkDeviceCredentials instantiates a new NetworkDeviceCredentials object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewNetworkDeviceCredentialsWithDefaults

`func NewNetworkDeviceCredentialsWithDefaults() *NetworkDeviceCredentials`

NewNetworkDeviceCredentialsWithDefaults instantiates a new NetworkDeviceCredentials object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetUsername

`func (o *NetworkDeviceCredentials) GetUsername() string`

GetUsername returns the Username field if non-nil, zero value otherwise.

### GetUsernameOk

`func (o *NetworkDeviceCredentials) GetUsernameOk() (*string, bool)`

GetUsernameOk returns a tuple with the Username field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUsername

`func (o *NetworkDeviceCredentials) SetUsername(v string)`

SetUsername sets Username field to given value.


### GetPassword

`func (o *NetworkDeviceCredentials) GetPassword() string`

GetPassword returns the Password field if non-nil, zero value otherwise.

### GetPasswordOk

`func (o *NetworkDeviceCredentials) GetPasswordOk() (*string, bool)`

GetPasswordOk returns a tuple with the Password field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPassword

`func (o *NetworkDeviceCredentials) SetPassword(v string)`

SetPassword sets Password field to given value.


### GetSnmpPassword

`func (o *NetworkDeviceCredentials) GetSnmpPassword() string`

GetSnmpPassword returns the SnmpPassword field if non-nil, zero value otherwise.

### GetSnmpPasswordOk

`func (o *NetworkDeviceCredentials) GetSnmpPasswordOk() (*string, bool)`

GetSnmpPasswordOk returns a tuple with the SnmpPassword field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSnmpPassword

`func (o *NetworkDeviceCredentials) SetSnmpPassword(v string)`

SetSnmpPassword sets SnmpPassword field to given value.

### HasSnmpPassword

`func (o *NetworkDeviceCredentials) HasSnmpPassword() bool`

HasSnmpPassword returns a boolean if a field has been set.

### GetApiUsername

`func (o *NetworkDeviceCredentials) GetApiUsername() string`

GetApiUsername returns the ApiUsername field if non-nil, zero value otherwise.

### GetApiUsernameOk

`func (o *NetworkDeviceCredentials) GetApiUsernameOk() (*string, bool)`

GetApiUsernameOk returns a tuple with the ApiUsername field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetApiUsername

`func (o *NetworkDeviceCredentials) SetApiUsername(v string)`

SetApiUsername sets ApiUsername field to given value.

### HasApiUsername

`func (o *NetworkDeviceCredentials) HasApiUsername() bool`

HasApiUsername returns a boolean if a field has been set.

### GetApiPassword

`func (o *NetworkDeviceCredentials) GetApiPassword() string`

GetApiPassword returns the ApiPassword field if non-nil, zero value otherwise.

### GetApiPasswordOk

`func (o *NetworkDeviceCredentials) GetApiPasswordOk() (*string, bool)`

GetApiPasswordOk returns a tuple with the ApiPassword field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetApiPassword

`func (o *NetworkDeviceCredentials) SetApiPassword(v string)`

SetApiPassword sets ApiPassword field to given value.

### HasApiPassword

`func (o *NetworkDeviceCredentials) HasApiPassword() bool`

HasApiPassword returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


