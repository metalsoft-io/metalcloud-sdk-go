# CreateServer

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**SiteId** | **int64** | The site id where the server is located. | 
**ServerUUID** | Pointer to **string** | The UUID of the server. | [optional] 
**SerialNumber** | Pointer to **string** | The Serial Number of the server. | [optional] 
**ManagementAddress** | Pointer to **string** | The Management Address of the server. | [optional] 
**RedfishPort** | Pointer to **NullableFloat32** | The port of the Redfish API on the server BMC. When not set, the default HTTPS port is used. | [optional] 
**Username** | Pointer to **string** | The username to use. | [optional] 
**BmcMacAddress** | Pointer to **string** | The MAC address of the server. | [optional] 
**Vendor** | Pointer to **string** | The vendor of the server. | [optional] 
**Model** | Pointer to **string** | The model of the server. | [optional] 
**RegistrationProfileId** | Pointer to **int64** | The registration profile id of the server. | [optional] 
**Password** | Pointer to **string** | The password to use. | [optional] 
**DpuCredentials** | Pointer to [**[]ServerDPUCredentials**](ServerDPUCredentials.md) | DPU credentials. Only use if the server has a DPU installed. | [optional] 
**ServerStatus** | Pointer to **string** | The status of the server being created. If not provided, defaults to \&quot;registering\&quot;. | [optional] 

## Methods

### NewCreateServer

`func NewCreateServer(siteId int64, ) *CreateServer`

NewCreateServer instantiates a new CreateServer object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewCreateServerWithDefaults

`func NewCreateServerWithDefaults() *CreateServer`

NewCreateServerWithDefaults instantiates a new CreateServer object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetSiteId

`func (o *CreateServer) GetSiteId() int64`

GetSiteId returns the SiteId field if non-nil, zero value otherwise.

### GetSiteIdOk

`func (o *CreateServer) GetSiteIdOk() (*int64, bool)`

GetSiteIdOk returns a tuple with the SiteId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSiteId

`func (o *CreateServer) SetSiteId(v int64)`

SetSiteId sets SiteId field to given value.


### GetServerUUID

`func (o *CreateServer) GetServerUUID() string`

GetServerUUID returns the ServerUUID field if non-nil, zero value otherwise.

### GetServerUUIDOk

`func (o *CreateServer) GetServerUUIDOk() (*string, bool)`

GetServerUUIDOk returns a tuple with the ServerUUID field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetServerUUID

`func (o *CreateServer) SetServerUUID(v string)`

SetServerUUID sets ServerUUID field to given value.

### HasServerUUID

`func (o *CreateServer) HasServerUUID() bool`

HasServerUUID returns a boolean if a field has been set.

### GetSerialNumber

`func (o *CreateServer) GetSerialNumber() string`

GetSerialNumber returns the SerialNumber field if non-nil, zero value otherwise.

### GetSerialNumberOk

`func (o *CreateServer) GetSerialNumberOk() (*string, bool)`

GetSerialNumberOk returns a tuple with the SerialNumber field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSerialNumber

`func (o *CreateServer) SetSerialNumber(v string)`

SetSerialNumber sets SerialNumber field to given value.

### HasSerialNumber

`func (o *CreateServer) HasSerialNumber() bool`

HasSerialNumber returns a boolean if a field has been set.

### GetManagementAddress

`func (o *CreateServer) GetManagementAddress() string`

GetManagementAddress returns the ManagementAddress field if non-nil, zero value otherwise.

### GetManagementAddressOk

`func (o *CreateServer) GetManagementAddressOk() (*string, bool)`

GetManagementAddressOk returns a tuple with the ManagementAddress field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetManagementAddress

`func (o *CreateServer) SetManagementAddress(v string)`

SetManagementAddress sets ManagementAddress field to given value.

### HasManagementAddress

`func (o *CreateServer) HasManagementAddress() bool`

HasManagementAddress returns a boolean if a field has been set.

### GetRedfishPort

`func (o *CreateServer) GetRedfishPort() float32`

GetRedfishPort returns the RedfishPort field if non-nil, zero value otherwise.

### GetRedfishPortOk

`func (o *CreateServer) GetRedfishPortOk() (*float32, bool)`

GetRedfishPortOk returns a tuple with the RedfishPort field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRedfishPort

`func (o *CreateServer) SetRedfishPort(v float32)`

SetRedfishPort sets RedfishPort field to given value.

### HasRedfishPort

`func (o *CreateServer) HasRedfishPort() bool`

HasRedfishPort returns a boolean if a field has been set.

### SetRedfishPortNil

`func (o *CreateServer) SetRedfishPortNil(b bool)`

 SetRedfishPortNil sets the value for RedfishPort to be an explicit nil

### UnsetRedfishPort
`func (o *CreateServer) UnsetRedfishPort()`

UnsetRedfishPort ensures that no value is present for RedfishPort, not even an explicit nil
### GetUsername

`func (o *CreateServer) GetUsername() string`

GetUsername returns the Username field if non-nil, zero value otherwise.

### GetUsernameOk

`func (o *CreateServer) GetUsernameOk() (*string, bool)`

GetUsernameOk returns a tuple with the Username field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUsername

`func (o *CreateServer) SetUsername(v string)`

SetUsername sets Username field to given value.

### HasUsername

`func (o *CreateServer) HasUsername() bool`

HasUsername returns a boolean if a field has been set.

### GetBmcMacAddress

`func (o *CreateServer) GetBmcMacAddress() string`

GetBmcMacAddress returns the BmcMacAddress field if non-nil, zero value otherwise.

### GetBmcMacAddressOk

`func (o *CreateServer) GetBmcMacAddressOk() (*string, bool)`

GetBmcMacAddressOk returns a tuple with the BmcMacAddress field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBmcMacAddress

`func (o *CreateServer) SetBmcMacAddress(v string)`

SetBmcMacAddress sets BmcMacAddress field to given value.

### HasBmcMacAddress

`func (o *CreateServer) HasBmcMacAddress() bool`

HasBmcMacAddress returns a boolean if a field has been set.

### GetVendor

`func (o *CreateServer) GetVendor() string`

GetVendor returns the Vendor field if non-nil, zero value otherwise.

### GetVendorOk

`func (o *CreateServer) GetVendorOk() (*string, bool)`

GetVendorOk returns a tuple with the Vendor field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVendor

`func (o *CreateServer) SetVendor(v string)`

SetVendor sets Vendor field to given value.

### HasVendor

`func (o *CreateServer) HasVendor() bool`

HasVendor returns a boolean if a field has been set.

### GetModel

`func (o *CreateServer) GetModel() string`

GetModel returns the Model field if non-nil, zero value otherwise.

### GetModelOk

`func (o *CreateServer) GetModelOk() (*string, bool)`

GetModelOk returns a tuple with the Model field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetModel

`func (o *CreateServer) SetModel(v string)`

SetModel sets Model field to given value.

### HasModel

`func (o *CreateServer) HasModel() bool`

HasModel returns a boolean if a field has been set.

### GetRegistrationProfileId

`func (o *CreateServer) GetRegistrationProfileId() int64`

GetRegistrationProfileId returns the RegistrationProfileId field if non-nil, zero value otherwise.

### GetRegistrationProfileIdOk

`func (o *CreateServer) GetRegistrationProfileIdOk() (*int64, bool)`

GetRegistrationProfileIdOk returns a tuple with the RegistrationProfileId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRegistrationProfileId

`func (o *CreateServer) SetRegistrationProfileId(v int64)`

SetRegistrationProfileId sets RegistrationProfileId field to given value.

### HasRegistrationProfileId

`func (o *CreateServer) HasRegistrationProfileId() bool`

HasRegistrationProfileId returns a boolean if a field has been set.

### GetPassword

`func (o *CreateServer) GetPassword() string`

GetPassword returns the Password field if non-nil, zero value otherwise.

### GetPasswordOk

`func (o *CreateServer) GetPasswordOk() (*string, bool)`

GetPasswordOk returns a tuple with the Password field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPassword

`func (o *CreateServer) SetPassword(v string)`

SetPassword sets Password field to given value.

### HasPassword

`func (o *CreateServer) HasPassword() bool`

HasPassword returns a boolean if a field has been set.

### GetDpuCredentials

`func (o *CreateServer) GetDpuCredentials() []ServerDPUCredentials`

GetDpuCredentials returns the DpuCredentials field if non-nil, zero value otherwise.

### GetDpuCredentialsOk

`func (o *CreateServer) GetDpuCredentialsOk() (*[]ServerDPUCredentials, bool)`

GetDpuCredentialsOk returns a tuple with the DpuCredentials field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDpuCredentials

`func (o *CreateServer) SetDpuCredentials(v []ServerDPUCredentials)`

SetDpuCredentials sets DpuCredentials field to given value.

### HasDpuCredentials

`func (o *CreateServer) HasDpuCredentials() bool`

HasDpuCredentials returns a boolean if a field has been set.

### GetServerStatus

`func (o *CreateServer) GetServerStatus() string`

GetServerStatus returns the ServerStatus field if non-nil, zero value otherwise.

### GetServerStatusOk

`func (o *CreateServer) GetServerStatusOk() (*string, bool)`

GetServerStatusOk returns a tuple with the ServerStatus field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetServerStatus

`func (o *CreateServer) SetServerStatus(v string)`

SetServerStatus sets ServerStatus field to given value.

### HasServerStatus

`func (o *CreateServer) HasServerStatus() bool`

HasServerStatus returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


