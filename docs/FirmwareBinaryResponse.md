# FirmwareBinaryResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **int64** | Unique identifier for the firmware binary | 
**CatalogId** | **int64** | Unique identifier for the firmware catalog | 
**ExternalId** | Pointer to **string** | External/vendor identifier for the firmware binary | [optional] 
**VendorInfoUrl** | Pointer to **string** | Vendor URL with information about the firmware binary | [optional] 
**VendorDownloadUrl** | **string** | Vendor download URL for the firmware binary | 
**CacheDownloadUrl** | Pointer to **string** | Local cache download URL for the firmware binary | [optional] 
**Name** | **string** | Name of the firmware binary as specified by the vendor | 
**PackageId** | Pointer to **string** | Vendor package identifier | [optional] 
**PackageVersion** | **string** | Vendor package version | 
**RebootRequired** | **bool** | Indicates if a reboot is required for this binary | 
**UpdateSeverity** | **string** | Severity of the firmware update | 
**VendorSupportedDevices** | [**[]VendorSupportedDevice**](VendorSupportedDevice.md) |  | 
**VendorSupportedSystems** | [**[]ServerFirmwareBinaryVendorSupportedSystems**](ServerFirmwareBinaryVendorSupportedSystems.md) |  | 
**ComponentClass** | Pointer to [**NullableServerComponentClass**](ServerComponentClass.md) | Component class the binary is for, null for binaries that match regardless of class | [optional] 
**ComponentModel** | Pointer to **NullableString** | Model of the device the binary is for | [optional] 
**Prerequisites** | Pointer to [**[]FirmwarePrerequisite**](FirmwarePrerequisite.md) | Versions other components of the server must already have before this binary can be installed | [optional] 
**IsBundle** | **bool** | True when the binary is a multi-component bundle applied through bundleSteps | 
**BundleSteps** | Pointer to [**[]FirmwareBundleStep**](FirmwareBundleStep.md) | Ordered steps of a bundle, null for regular binaries | [optional] 
**Sha256** | Pointer to **NullableString** | SHA-256 checksum of the binary | [optional] 
**VendorReleaseTimestamp** | Pointer to **time.Time** | Vendor release timestamp for the firmware binary | [optional] 
**CreatedTimestamp** | **time.Time** | Timestamp when the firmware binary was created | 
**Catalog** | Pointer to [**FirmwareCatalog**](FirmwareCatalog.md) | Associated firmware catalog | [optional] 

## Methods

### NewFirmwareBinaryResponse

`func NewFirmwareBinaryResponse(id int64, catalogId int64, vendorDownloadUrl string, name string, packageVersion string, rebootRequired bool, updateSeverity string, vendorSupportedDevices []VendorSupportedDevice, vendorSupportedSystems []ServerFirmwareBinaryVendorSupportedSystems, isBundle bool, createdTimestamp time.Time, ) *FirmwareBinaryResponse`

NewFirmwareBinaryResponse instantiates a new FirmwareBinaryResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewFirmwareBinaryResponseWithDefaults

`func NewFirmwareBinaryResponseWithDefaults() *FirmwareBinaryResponse`

NewFirmwareBinaryResponseWithDefaults instantiates a new FirmwareBinaryResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *FirmwareBinaryResponse) GetId() int64`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *FirmwareBinaryResponse) GetIdOk() (*int64, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *FirmwareBinaryResponse) SetId(v int64)`

SetId sets Id field to given value.


### GetCatalogId

`func (o *FirmwareBinaryResponse) GetCatalogId() int64`

GetCatalogId returns the CatalogId field if non-nil, zero value otherwise.

### GetCatalogIdOk

`func (o *FirmwareBinaryResponse) GetCatalogIdOk() (*int64, bool)`

GetCatalogIdOk returns a tuple with the CatalogId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCatalogId

`func (o *FirmwareBinaryResponse) SetCatalogId(v int64)`

SetCatalogId sets CatalogId field to given value.


### GetExternalId

`func (o *FirmwareBinaryResponse) GetExternalId() string`

GetExternalId returns the ExternalId field if non-nil, zero value otherwise.

### GetExternalIdOk

`func (o *FirmwareBinaryResponse) GetExternalIdOk() (*string, bool)`

GetExternalIdOk returns a tuple with the ExternalId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExternalId

`func (o *FirmwareBinaryResponse) SetExternalId(v string)`

SetExternalId sets ExternalId field to given value.

### HasExternalId

`func (o *FirmwareBinaryResponse) HasExternalId() bool`

HasExternalId returns a boolean if a field has been set.

### GetVendorInfoUrl

`func (o *FirmwareBinaryResponse) GetVendorInfoUrl() string`

GetVendorInfoUrl returns the VendorInfoUrl field if non-nil, zero value otherwise.

### GetVendorInfoUrlOk

`func (o *FirmwareBinaryResponse) GetVendorInfoUrlOk() (*string, bool)`

GetVendorInfoUrlOk returns a tuple with the VendorInfoUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVendorInfoUrl

`func (o *FirmwareBinaryResponse) SetVendorInfoUrl(v string)`

SetVendorInfoUrl sets VendorInfoUrl field to given value.

### HasVendorInfoUrl

`func (o *FirmwareBinaryResponse) HasVendorInfoUrl() bool`

HasVendorInfoUrl returns a boolean if a field has been set.

### GetVendorDownloadUrl

`func (o *FirmwareBinaryResponse) GetVendorDownloadUrl() string`

GetVendorDownloadUrl returns the VendorDownloadUrl field if non-nil, zero value otherwise.

### GetVendorDownloadUrlOk

`func (o *FirmwareBinaryResponse) GetVendorDownloadUrlOk() (*string, bool)`

GetVendorDownloadUrlOk returns a tuple with the VendorDownloadUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVendorDownloadUrl

`func (o *FirmwareBinaryResponse) SetVendorDownloadUrl(v string)`

SetVendorDownloadUrl sets VendorDownloadUrl field to given value.


### GetCacheDownloadUrl

`func (o *FirmwareBinaryResponse) GetCacheDownloadUrl() string`

GetCacheDownloadUrl returns the CacheDownloadUrl field if non-nil, zero value otherwise.

### GetCacheDownloadUrlOk

`func (o *FirmwareBinaryResponse) GetCacheDownloadUrlOk() (*string, bool)`

GetCacheDownloadUrlOk returns a tuple with the CacheDownloadUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCacheDownloadUrl

`func (o *FirmwareBinaryResponse) SetCacheDownloadUrl(v string)`

SetCacheDownloadUrl sets CacheDownloadUrl field to given value.

### HasCacheDownloadUrl

`func (o *FirmwareBinaryResponse) HasCacheDownloadUrl() bool`

HasCacheDownloadUrl returns a boolean if a field has been set.

### GetName

`func (o *FirmwareBinaryResponse) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *FirmwareBinaryResponse) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *FirmwareBinaryResponse) SetName(v string)`

SetName sets Name field to given value.


### GetPackageId

`func (o *FirmwareBinaryResponse) GetPackageId() string`

GetPackageId returns the PackageId field if non-nil, zero value otherwise.

### GetPackageIdOk

`func (o *FirmwareBinaryResponse) GetPackageIdOk() (*string, bool)`

GetPackageIdOk returns a tuple with the PackageId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPackageId

`func (o *FirmwareBinaryResponse) SetPackageId(v string)`

SetPackageId sets PackageId field to given value.

### HasPackageId

`func (o *FirmwareBinaryResponse) HasPackageId() bool`

HasPackageId returns a boolean if a field has been set.

### GetPackageVersion

`func (o *FirmwareBinaryResponse) GetPackageVersion() string`

GetPackageVersion returns the PackageVersion field if non-nil, zero value otherwise.

### GetPackageVersionOk

`func (o *FirmwareBinaryResponse) GetPackageVersionOk() (*string, bool)`

GetPackageVersionOk returns a tuple with the PackageVersion field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPackageVersion

`func (o *FirmwareBinaryResponse) SetPackageVersion(v string)`

SetPackageVersion sets PackageVersion field to given value.


### GetRebootRequired

`func (o *FirmwareBinaryResponse) GetRebootRequired() bool`

GetRebootRequired returns the RebootRequired field if non-nil, zero value otherwise.

### GetRebootRequiredOk

`func (o *FirmwareBinaryResponse) GetRebootRequiredOk() (*bool, bool)`

GetRebootRequiredOk returns a tuple with the RebootRequired field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRebootRequired

`func (o *FirmwareBinaryResponse) SetRebootRequired(v bool)`

SetRebootRequired sets RebootRequired field to given value.


### GetUpdateSeverity

`func (o *FirmwareBinaryResponse) GetUpdateSeverity() string`

GetUpdateSeverity returns the UpdateSeverity field if non-nil, zero value otherwise.

### GetUpdateSeverityOk

`func (o *FirmwareBinaryResponse) GetUpdateSeverityOk() (*string, bool)`

GetUpdateSeverityOk returns a tuple with the UpdateSeverity field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpdateSeverity

`func (o *FirmwareBinaryResponse) SetUpdateSeverity(v string)`

SetUpdateSeverity sets UpdateSeverity field to given value.


### GetVendorSupportedDevices

`func (o *FirmwareBinaryResponse) GetVendorSupportedDevices() []VendorSupportedDevice`

GetVendorSupportedDevices returns the VendorSupportedDevices field if non-nil, zero value otherwise.

### GetVendorSupportedDevicesOk

`func (o *FirmwareBinaryResponse) GetVendorSupportedDevicesOk() (*[]VendorSupportedDevice, bool)`

GetVendorSupportedDevicesOk returns a tuple with the VendorSupportedDevices field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVendorSupportedDevices

`func (o *FirmwareBinaryResponse) SetVendorSupportedDevices(v []VendorSupportedDevice)`

SetVendorSupportedDevices sets VendorSupportedDevices field to given value.


### GetVendorSupportedSystems

`func (o *FirmwareBinaryResponse) GetVendorSupportedSystems() []ServerFirmwareBinaryVendorSupportedSystems`

GetVendorSupportedSystems returns the VendorSupportedSystems field if non-nil, zero value otherwise.

### GetVendorSupportedSystemsOk

`func (o *FirmwareBinaryResponse) GetVendorSupportedSystemsOk() (*[]ServerFirmwareBinaryVendorSupportedSystems, bool)`

GetVendorSupportedSystemsOk returns a tuple with the VendorSupportedSystems field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVendorSupportedSystems

`func (o *FirmwareBinaryResponse) SetVendorSupportedSystems(v []ServerFirmwareBinaryVendorSupportedSystems)`

SetVendorSupportedSystems sets VendorSupportedSystems field to given value.


### GetComponentClass

`func (o *FirmwareBinaryResponse) GetComponentClass() ServerComponentClass`

GetComponentClass returns the ComponentClass field if non-nil, zero value otherwise.

### GetComponentClassOk

`func (o *FirmwareBinaryResponse) GetComponentClassOk() (*ServerComponentClass, bool)`

GetComponentClassOk returns a tuple with the ComponentClass field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetComponentClass

`func (o *FirmwareBinaryResponse) SetComponentClass(v ServerComponentClass)`

SetComponentClass sets ComponentClass field to given value.

### HasComponentClass

`func (o *FirmwareBinaryResponse) HasComponentClass() bool`

HasComponentClass returns a boolean if a field has been set.

### SetComponentClassNil

`func (o *FirmwareBinaryResponse) SetComponentClassNil(b bool)`

 SetComponentClassNil sets the value for ComponentClass to be an explicit nil

### UnsetComponentClass
`func (o *FirmwareBinaryResponse) UnsetComponentClass()`

UnsetComponentClass ensures that no value is present for ComponentClass, not even an explicit nil
### GetComponentModel

`func (o *FirmwareBinaryResponse) GetComponentModel() string`

GetComponentModel returns the ComponentModel field if non-nil, zero value otherwise.

### GetComponentModelOk

`func (o *FirmwareBinaryResponse) GetComponentModelOk() (*string, bool)`

GetComponentModelOk returns a tuple with the ComponentModel field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetComponentModel

`func (o *FirmwareBinaryResponse) SetComponentModel(v string)`

SetComponentModel sets ComponentModel field to given value.

### HasComponentModel

`func (o *FirmwareBinaryResponse) HasComponentModel() bool`

HasComponentModel returns a boolean if a field has been set.

### SetComponentModelNil

`func (o *FirmwareBinaryResponse) SetComponentModelNil(b bool)`

 SetComponentModelNil sets the value for ComponentModel to be an explicit nil

### UnsetComponentModel
`func (o *FirmwareBinaryResponse) UnsetComponentModel()`

UnsetComponentModel ensures that no value is present for ComponentModel, not even an explicit nil
### GetPrerequisites

`func (o *FirmwareBinaryResponse) GetPrerequisites() []FirmwarePrerequisite`

GetPrerequisites returns the Prerequisites field if non-nil, zero value otherwise.

### GetPrerequisitesOk

`func (o *FirmwareBinaryResponse) GetPrerequisitesOk() (*[]FirmwarePrerequisite, bool)`

GetPrerequisitesOk returns a tuple with the Prerequisites field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPrerequisites

`func (o *FirmwareBinaryResponse) SetPrerequisites(v []FirmwarePrerequisite)`

SetPrerequisites sets Prerequisites field to given value.

### HasPrerequisites

`func (o *FirmwareBinaryResponse) HasPrerequisites() bool`

HasPrerequisites returns a boolean if a field has been set.

### SetPrerequisitesNil

`func (o *FirmwareBinaryResponse) SetPrerequisitesNil(b bool)`

 SetPrerequisitesNil sets the value for Prerequisites to be an explicit nil

### UnsetPrerequisites
`func (o *FirmwareBinaryResponse) UnsetPrerequisites()`

UnsetPrerequisites ensures that no value is present for Prerequisites, not even an explicit nil
### GetIsBundle

`func (o *FirmwareBinaryResponse) GetIsBundle() bool`

GetIsBundle returns the IsBundle field if non-nil, zero value otherwise.

### GetIsBundleOk

`func (o *FirmwareBinaryResponse) GetIsBundleOk() (*bool, bool)`

GetIsBundleOk returns a tuple with the IsBundle field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsBundle

`func (o *FirmwareBinaryResponse) SetIsBundle(v bool)`

SetIsBundle sets IsBundle field to given value.


### GetBundleSteps

`func (o *FirmwareBinaryResponse) GetBundleSteps() []FirmwareBundleStep`

GetBundleSteps returns the BundleSteps field if non-nil, zero value otherwise.

### GetBundleStepsOk

`func (o *FirmwareBinaryResponse) GetBundleStepsOk() (*[]FirmwareBundleStep, bool)`

GetBundleStepsOk returns a tuple with the BundleSteps field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBundleSteps

`func (o *FirmwareBinaryResponse) SetBundleSteps(v []FirmwareBundleStep)`

SetBundleSteps sets BundleSteps field to given value.

### HasBundleSteps

`func (o *FirmwareBinaryResponse) HasBundleSteps() bool`

HasBundleSteps returns a boolean if a field has been set.

### SetBundleStepsNil

`func (o *FirmwareBinaryResponse) SetBundleStepsNil(b bool)`

 SetBundleStepsNil sets the value for BundleSteps to be an explicit nil

### UnsetBundleSteps
`func (o *FirmwareBinaryResponse) UnsetBundleSteps()`

UnsetBundleSteps ensures that no value is present for BundleSteps, not even an explicit nil
### GetSha256

`func (o *FirmwareBinaryResponse) GetSha256() string`

GetSha256 returns the Sha256 field if non-nil, zero value otherwise.

### GetSha256Ok

`func (o *FirmwareBinaryResponse) GetSha256Ok() (*string, bool)`

GetSha256Ok returns a tuple with the Sha256 field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSha256

`func (o *FirmwareBinaryResponse) SetSha256(v string)`

SetSha256 sets Sha256 field to given value.

### HasSha256

`func (o *FirmwareBinaryResponse) HasSha256() bool`

HasSha256 returns a boolean if a field has been set.

### SetSha256Nil

`func (o *FirmwareBinaryResponse) SetSha256Nil(b bool)`

 SetSha256Nil sets the value for Sha256 to be an explicit nil

### UnsetSha256
`func (o *FirmwareBinaryResponse) UnsetSha256()`

UnsetSha256 ensures that no value is present for Sha256, not even an explicit nil
### GetVendorReleaseTimestamp

`func (o *FirmwareBinaryResponse) GetVendorReleaseTimestamp() time.Time`

GetVendorReleaseTimestamp returns the VendorReleaseTimestamp field if non-nil, zero value otherwise.

### GetVendorReleaseTimestampOk

`func (o *FirmwareBinaryResponse) GetVendorReleaseTimestampOk() (*time.Time, bool)`

GetVendorReleaseTimestampOk returns a tuple with the VendorReleaseTimestamp field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVendorReleaseTimestamp

`func (o *FirmwareBinaryResponse) SetVendorReleaseTimestamp(v time.Time)`

SetVendorReleaseTimestamp sets VendorReleaseTimestamp field to given value.

### HasVendorReleaseTimestamp

`func (o *FirmwareBinaryResponse) HasVendorReleaseTimestamp() bool`

HasVendorReleaseTimestamp returns a boolean if a field has been set.

### GetCreatedTimestamp

`func (o *FirmwareBinaryResponse) GetCreatedTimestamp() time.Time`

GetCreatedTimestamp returns the CreatedTimestamp field if non-nil, zero value otherwise.

### GetCreatedTimestampOk

`func (o *FirmwareBinaryResponse) GetCreatedTimestampOk() (*time.Time, bool)`

GetCreatedTimestampOk returns a tuple with the CreatedTimestamp field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedTimestamp

`func (o *FirmwareBinaryResponse) SetCreatedTimestamp(v time.Time)`

SetCreatedTimestamp sets CreatedTimestamp field to given value.


### GetCatalog

`func (o *FirmwareBinaryResponse) GetCatalog() FirmwareCatalog`

GetCatalog returns the Catalog field if non-nil, zero value otherwise.

### GetCatalogOk

`func (o *FirmwareBinaryResponse) GetCatalogOk() (*FirmwareCatalog, bool)`

GetCatalogOk returns a tuple with the Catalog field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCatalog

`func (o *FirmwareBinaryResponse) SetCatalog(v FirmwareCatalog)`

SetCatalog sets Catalog field to given value.

### HasCatalog

`func (o *FirmwareBinaryResponse) HasCatalog() bool`

HasCatalog returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


