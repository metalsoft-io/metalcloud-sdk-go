# StoragePoolOSInstallationData

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **int64** | The storage pool ID | 
**Driver** | **string** | Storage driver | 
**MdmVirtualIps** | Pointer to **[]string** | MDM Virtual IPs (for certain storages like Dell PowerFlex) | [optional] 

## Methods

### NewStoragePoolOSInstallationData

`func NewStoragePoolOSInstallationData(id int64, driver string, ) *StoragePoolOSInstallationData`

NewStoragePoolOSInstallationData instantiates a new StoragePoolOSInstallationData object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewStoragePoolOSInstallationDataWithDefaults

`func NewStoragePoolOSInstallationDataWithDefaults() *StoragePoolOSInstallationData`

NewStoragePoolOSInstallationDataWithDefaults instantiates a new StoragePoolOSInstallationData object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *StoragePoolOSInstallationData) GetId() int64`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *StoragePoolOSInstallationData) GetIdOk() (*int64, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *StoragePoolOSInstallationData) SetId(v int64)`

SetId sets Id field to given value.


### GetDriver

`func (o *StoragePoolOSInstallationData) GetDriver() string`

GetDriver returns the Driver field if non-nil, zero value otherwise.

### GetDriverOk

`func (o *StoragePoolOSInstallationData) GetDriverOk() (*string, bool)`

GetDriverOk returns a tuple with the Driver field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDriver

`func (o *StoragePoolOSInstallationData) SetDriver(v string)`

SetDriver sets Driver field to given value.


### GetMdmVirtualIps

`func (o *StoragePoolOSInstallationData) GetMdmVirtualIps() []string`

GetMdmVirtualIps returns the MdmVirtualIps field if non-nil, zero value otherwise.

### GetMdmVirtualIpsOk

`func (o *StoragePoolOSInstallationData) GetMdmVirtualIpsOk() (*[]string, bool)`

GetMdmVirtualIpsOk returns a tuple with the MdmVirtualIps field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMdmVirtualIps

`func (o *StoragePoolOSInstallationData) SetMdmVirtualIps(v []string)`

SetMdmVirtualIps sets MdmVirtualIps field to given value.

### HasMdmVirtualIps

`func (o *StoragePoolOSInstallationData) HasMdmVirtualIps() bool`

HasMdmVirtualIps returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


