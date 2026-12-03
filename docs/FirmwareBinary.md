# FirmwareBinary

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **int64** |  | 
**CatalogId** | **int64** |  | 
**ExternalId** | Pointer to **string** |  | [optional] 
**VendorInfoUrl** | Pointer to **string** |  | [optional] 
**VendorDownloadUrl** | **string** |  | 
**CacheDownloadUrl** | Pointer to **string** |  | [optional] 
**Name** | **string** |  | 
**PackageId** | Pointer to **string** |  | [optional] 
**PackageVersion** | Pointer to **string** |  | [optional] 
**RebootRequired** | **bool** |  | 
**UpdateSeverity** | **string** |  | 
**VendorSupportedDevices** | [**[]VendorSupportedDevice**](VendorSupportedDevice.md) |  | 
**VendorSupportedSystems** | [**[]ServerFirmwareBinaryVendorSupportedSystems**](ServerFirmwareBinaryVendorSupportedSystems.md) |  | 
**ComponentClass** | Pointer to [**ServerComponentClass**](ServerComponentClass.md) | When set, the binary only matches server components of this class; GPU binaries also need matching PCI ids or a compatible model. Binaries without a class match as before. | [optional] 
**ComponentModel** | Pointer to **string** |  | [optional] 
**Prerequisites** | Pointer to [**[]FirmwarePrerequisite**](FirmwarePrerequisite.md) | Versions other components of the server must already have, e.g. a minimum host BIOS for an HGX bundle. The binary is not scheduled while any prerequisite of its platform is unmet. | [optional] 
**IsBundle** | Pointer to **bool** | True when the binary is a multi-component bundle (e.g. an NVIDIA HGX .fwpkg) applied through the ordered bundleSteps | [optional] [default to false]
**BundleSteps** | Pointer to [**[]FirmwareBundleStep**](FirmwareBundleStep.md) | Ordered steps of a bundle. Required when isBundle is true, not allowed otherwise. A bundle upgrade runs one job per package delivery: steps whose components share a packageFile and Redfish target are delivered once, and their activations run once, in the order bmc_reset, hgx_reset, host_reset, chassis_power_cycle (host_reset is skipped when a power cycle follows). Jobs follow dependsOnStep when the steps declare it, otherwise the default HGX order by component class: gpu_erot, hgx_hmc, hgx_fpga, pcie_switch, pcie_retimer, nvswitch, gpu. A failed job stops the bundle; retrying it continues, skipping it abandons the remaining steps. | [optional] 
**Sha256** | Pointer to **string** |  | [optional] 
**VendorReleaseTimestamp** | Pointer to **time.Time** |  | [optional] 
**Links** | [**[]Link**](Link.md) | Links to other resources | 

## Methods

### NewFirmwareBinary

`func NewFirmwareBinary(id int64, catalogId int64, vendorDownloadUrl string, name string, rebootRequired bool, updateSeverity string, vendorSupportedDevices []VendorSupportedDevice, vendorSupportedSystems []ServerFirmwareBinaryVendorSupportedSystems, links []Link, ) *FirmwareBinary`

NewFirmwareBinary instantiates a new FirmwareBinary object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewFirmwareBinaryWithDefaults

`func NewFirmwareBinaryWithDefaults() *FirmwareBinary`

NewFirmwareBinaryWithDefaults instantiates a new FirmwareBinary object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *FirmwareBinary) GetId() int64`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *FirmwareBinary) GetIdOk() (*int64, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *FirmwareBinary) SetId(v int64)`

SetId sets Id field to given value.


### GetCatalogId

`func (o *FirmwareBinary) GetCatalogId() int64`

GetCatalogId returns the CatalogId field if non-nil, zero value otherwise.

### GetCatalogIdOk

`func (o *FirmwareBinary) GetCatalogIdOk() (*int64, bool)`

GetCatalogIdOk returns a tuple with the CatalogId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCatalogId

`func (o *FirmwareBinary) SetCatalogId(v int64)`

SetCatalogId sets CatalogId field to given value.


### GetExternalId

`func (o *FirmwareBinary) GetExternalId() string`

GetExternalId returns the ExternalId field if non-nil, zero value otherwise.

### GetExternalIdOk

`func (o *FirmwareBinary) GetExternalIdOk() (*string, bool)`

GetExternalIdOk returns a tuple with the ExternalId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExternalId

`func (o *FirmwareBinary) SetExternalId(v string)`

SetExternalId sets ExternalId field to given value.

### HasExternalId

`func (o *FirmwareBinary) HasExternalId() bool`

HasExternalId returns a boolean if a field has been set.

### GetVendorInfoUrl

`func (o *FirmwareBinary) GetVendorInfoUrl() string`

GetVendorInfoUrl returns the VendorInfoUrl field if non-nil, zero value otherwise.

### GetVendorInfoUrlOk

`func (o *FirmwareBinary) GetVendorInfoUrlOk() (*string, bool)`

GetVendorInfoUrlOk returns a tuple with the VendorInfoUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVendorInfoUrl

`func (o *FirmwareBinary) SetVendorInfoUrl(v string)`

SetVendorInfoUrl sets VendorInfoUrl field to given value.

### HasVendorInfoUrl

`func (o *FirmwareBinary) HasVendorInfoUrl() bool`

HasVendorInfoUrl returns a boolean if a field has been set.

### GetVendorDownloadUrl

`func (o *FirmwareBinary) GetVendorDownloadUrl() string`

GetVendorDownloadUrl returns the VendorDownloadUrl field if non-nil, zero value otherwise.

### GetVendorDownloadUrlOk

`func (o *FirmwareBinary) GetVendorDownloadUrlOk() (*string, bool)`

GetVendorDownloadUrlOk returns a tuple with the VendorDownloadUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVendorDownloadUrl

`func (o *FirmwareBinary) SetVendorDownloadUrl(v string)`

SetVendorDownloadUrl sets VendorDownloadUrl field to given value.


### GetCacheDownloadUrl

`func (o *FirmwareBinary) GetCacheDownloadUrl() string`

GetCacheDownloadUrl returns the CacheDownloadUrl field if non-nil, zero value otherwise.

### GetCacheDownloadUrlOk

`func (o *FirmwareBinary) GetCacheDownloadUrlOk() (*string, bool)`

GetCacheDownloadUrlOk returns a tuple with the CacheDownloadUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCacheDownloadUrl

`func (o *FirmwareBinary) SetCacheDownloadUrl(v string)`

SetCacheDownloadUrl sets CacheDownloadUrl field to given value.

### HasCacheDownloadUrl

`func (o *FirmwareBinary) HasCacheDownloadUrl() bool`

HasCacheDownloadUrl returns a boolean if a field has been set.

### GetName

`func (o *FirmwareBinary) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *FirmwareBinary) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *FirmwareBinary) SetName(v string)`

SetName sets Name field to given value.


### GetPackageId

`func (o *FirmwareBinary) GetPackageId() string`

GetPackageId returns the PackageId field if non-nil, zero value otherwise.

### GetPackageIdOk

`func (o *FirmwareBinary) GetPackageIdOk() (*string, bool)`

GetPackageIdOk returns a tuple with the PackageId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPackageId

`func (o *FirmwareBinary) SetPackageId(v string)`

SetPackageId sets PackageId field to given value.

### HasPackageId

`func (o *FirmwareBinary) HasPackageId() bool`

HasPackageId returns a boolean if a field has been set.

### GetPackageVersion

`func (o *FirmwareBinary) GetPackageVersion() string`

GetPackageVersion returns the PackageVersion field if non-nil, zero value otherwise.

### GetPackageVersionOk

`func (o *FirmwareBinary) GetPackageVersionOk() (*string, bool)`

GetPackageVersionOk returns a tuple with the PackageVersion field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPackageVersion

`func (o *FirmwareBinary) SetPackageVersion(v string)`

SetPackageVersion sets PackageVersion field to given value.

### HasPackageVersion

`func (o *FirmwareBinary) HasPackageVersion() bool`

HasPackageVersion returns a boolean if a field has been set.

### GetRebootRequired

`func (o *FirmwareBinary) GetRebootRequired() bool`

GetRebootRequired returns the RebootRequired field if non-nil, zero value otherwise.

### GetRebootRequiredOk

`func (o *FirmwareBinary) GetRebootRequiredOk() (*bool, bool)`

GetRebootRequiredOk returns a tuple with the RebootRequired field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRebootRequired

`func (o *FirmwareBinary) SetRebootRequired(v bool)`

SetRebootRequired sets RebootRequired field to given value.


### GetUpdateSeverity

`func (o *FirmwareBinary) GetUpdateSeverity() string`

GetUpdateSeverity returns the UpdateSeverity field if non-nil, zero value otherwise.

### GetUpdateSeverityOk

`func (o *FirmwareBinary) GetUpdateSeverityOk() (*string, bool)`

GetUpdateSeverityOk returns a tuple with the UpdateSeverity field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpdateSeverity

`func (o *FirmwareBinary) SetUpdateSeverity(v string)`

SetUpdateSeverity sets UpdateSeverity field to given value.


### GetVendorSupportedDevices

`func (o *FirmwareBinary) GetVendorSupportedDevices() []VendorSupportedDevice`

GetVendorSupportedDevices returns the VendorSupportedDevices field if non-nil, zero value otherwise.

### GetVendorSupportedDevicesOk

`func (o *FirmwareBinary) GetVendorSupportedDevicesOk() (*[]VendorSupportedDevice, bool)`

GetVendorSupportedDevicesOk returns a tuple with the VendorSupportedDevices field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVendorSupportedDevices

`func (o *FirmwareBinary) SetVendorSupportedDevices(v []VendorSupportedDevice)`

SetVendorSupportedDevices sets VendorSupportedDevices field to given value.


### GetVendorSupportedSystems

`func (o *FirmwareBinary) GetVendorSupportedSystems() []ServerFirmwareBinaryVendorSupportedSystems`

GetVendorSupportedSystems returns the VendorSupportedSystems field if non-nil, zero value otherwise.

### GetVendorSupportedSystemsOk

`func (o *FirmwareBinary) GetVendorSupportedSystemsOk() (*[]ServerFirmwareBinaryVendorSupportedSystems, bool)`

GetVendorSupportedSystemsOk returns a tuple with the VendorSupportedSystems field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVendorSupportedSystems

`func (o *FirmwareBinary) SetVendorSupportedSystems(v []ServerFirmwareBinaryVendorSupportedSystems)`

SetVendorSupportedSystems sets VendorSupportedSystems field to given value.


### GetComponentClass

`func (o *FirmwareBinary) GetComponentClass() ServerComponentClass`

GetComponentClass returns the ComponentClass field if non-nil, zero value otherwise.

### GetComponentClassOk

`func (o *FirmwareBinary) GetComponentClassOk() (*ServerComponentClass, bool)`

GetComponentClassOk returns a tuple with the ComponentClass field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetComponentClass

`func (o *FirmwareBinary) SetComponentClass(v ServerComponentClass)`

SetComponentClass sets ComponentClass field to given value.

### HasComponentClass

`func (o *FirmwareBinary) HasComponentClass() bool`

HasComponentClass returns a boolean if a field has been set.

### GetComponentModel

`func (o *FirmwareBinary) GetComponentModel() string`

GetComponentModel returns the ComponentModel field if non-nil, zero value otherwise.

### GetComponentModelOk

`func (o *FirmwareBinary) GetComponentModelOk() (*string, bool)`

GetComponentModelOk returns a tuple with the ComponentModel field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetComponentModel

`func (o *FirmwareBinary) SetComponentModel(v string)`

SetComponentModel sets ComponentModel field to given value.

### HasComponentModel

`func (o *FirmwareBinary) HasComponentModel() bool`

HasComponentModel returns a boolean if a field has been set.

### GetPrerequisites

`func (o *FirmwareBinary) GetPrerequisites() []FirmwarePrerequisite`

GetPrerequisites returns the Prerequisites field if non-nil, zero value otherwise.

### GetPrerequisitesOk

`func (o *FirmwareBinary) GetPrerequisitesOk() (*[]FirmwarePrerequisite, bool)`

GetPrerequisitesOk returns a tuple with the Prerequisites field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPrerequisites

`func (o *FirmwareBinary) SetPrerequisites(v []FirmwarePrerequisite)`

SetPrerequisites sets Prerequisites field to given value.

### HasPrerequisites

`func (o *FirmwareBinary) HasPrerequisites() bool`

HasPrerequisites returns a boolean if a field has been set.

### GetIsBundle

`func (o *FirmwareBinary) GetIsBundle() bool`

GetIsBundle returns the IsBundle field if non-nil, zero value otherwise.

### GetIsBundleOk

`func (o *FirmwareBinary) GetIsBundleOk() (*bool, bool)`

GetIsBundleOk returns a tuple with the IsBundle field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsBundle

`func (o *FirmwareBinary) SetIsBundle(v bool)`

SetIsBundle sets IsBundle field to given value.

### HasIsBundle

`func (o *FirmwareBinary) HasIsBundle() bool`

HasIsBundle returns a boolean if a field has been set.

### GetBundleSteps

`func (o *FirmwareBinary) GetBundleSteps() []FirmwareBundleStep`

GetBundleSteps returns the BundleSteps field if non-nil, zero value otherwise.

### GetBundleStepsOk

`func (o *FirmwareBinary) GetBundleStepsOk() (*[]FirmwareBundleStep, bool)`

GetBundleStepsOk returns a tuple with the BundleSteps field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBundleSteps

`func (o *FirmwareBinary) SetBundleSteps(v []FirmwareBundleStep)`

SetBundleSteps sets BundleSteps field to given value.

### HasBundleSteps

`func (o *FirmwareBinary) HasBundleSteps() bool`

HasBundleSteps returns a boolean if a field has been set.

### GetSha256

`func (o *FirmwareBinary) GetSha256() string`

GetSha256 returns the Sha256 field if non-nil, zero value otherwise.

### GetSha256Ok

`func (o *FirmwareBinary) GetSha256Ok() (*string, bool)`

GetSha256Ok returns a tuple with the Sha256 field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSha256

`func (o *FirmwareBinary) SetSha256(v string)`

SetSha256 sets Sha256 field to given value.

### HasSha256

`func (o *FirmwareBinary) HasSha256() bool`

HasSha256 returns a boolean if a field has been set.

### GetVendorReleaseTimestamp

`func (o *FirmwareBinary) GetVendorReleaseTimestamp() time.Time`

GetVendorReleaseTimestamp returns the VendorReleaseTimestamp field if non-nil, zero value otherwise.

### GetVendorReleaseTimestampOk

`func (o *FirmwareBinary) GetVendorReleaseTimestampOk() (*time.Time, bool)`

GetVendorReleaseTimestampOk returns a tuple with the VendorReleaseTimestamp field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVendorReleaseTimestamp

`func (o *FirmwareBinary) SetVendorReleaseTimestamp(v time.Time)`

SetVendorReleaseTimestamp sets VendorReleaseTimestamp field to given value.

### HasVendorReleaseTimestamp

`func (o *FirmwareBinary) HasVendorReleaseTimestamp() bool`

HasVendorReleaseTimestamp returns a boolean if a field has been set.

### GetLinks

`func (o *FirmwareBinary) GetLinks() []Link`

GetLinks returns the Links field if non-nil, zero value otherwise.

### GetLinksOk

`func (o *FirmwareBinary) GetLinksOk() (*[]Link, bool)`

GetLinksOk returns a tuple with the Links field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLinks

`func (o *FirmwareBinary) SetLinks(v []Link)`

SetLinks sets Links field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


