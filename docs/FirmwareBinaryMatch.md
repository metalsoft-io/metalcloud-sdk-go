# FirmwareBinaryMatch

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**BinaryId** | **int64** |  | 
**CatalogId** | **int64** |  | 
**Name** | **string** |  | 
**PackageVersion** | Pointer to **string** | The version the binary installs on this component: for an NVIDIA bundle, the version of the step that updates it | [optional] 
**BundleVersion** | Pointer to **string** | The release of an NVIDIA bundle | [optional] 
**Rules** | [**[]FirmwareMatchRule**](FirmwareMatchRule.md) | Rules that matched, in the order they were evaluated | 
**Reason** | Pointer to **string** | Why the binary was rejected; only set for rejected binaries | [optional] 

## Methods

### NewFirmwareBinaryMatch

`func NewFirmwareBinaryMatch(binaryId int64, catalogId int64, name string, rules []FirmwareMatchRule, ) *FirmwareBinaryMatch`

NewFirmwareBinaryMatch instantiates a new FirmwareBinaryMatch object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewFirmwareBinaryMatchWithDefaults

`func NewFirmwareBinaryMatchWithDefaults() *FirmwareBinaryMatch`

NewFirmwareBinaryMatchWithDefaults instantiates a new FirmwareBinaryMatch object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetBinaryId

`func (o *FirmwareBinaryMatch) GetBinaryId() int64`

GetBinaryId returns the BinaryId field if non-nil, zero value otherwise.

### GetBinaryIdOk

`func (o *FirmwareBinaryMatch) GetBinaryIdOk() (*int64, bool)`

GetBinaryIdOk returns a tuple with the BinaryId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBinaryId

`func (o *FirmwareBinaryMatch) SetBinaryId(v int64)`

SetBinaryId sets BinaryId field to given value.


### GetCatalogId

`func (o *FirmwareBinaryMatch) GetCatalogId() int64`

GetCatalogId returns the CatalogId field if non-nil, zero value otherwise.

### GetCatalogIdOk

`func (o *FirmwareBinaryMatch) GetCatalogIdOk() (*int64, bool)`

GetCatalogIdOk returns a tuple with the CatalogId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCatalogId

`func (o *FirmwareBinaryMatch) SetCatalogId(v int64)`

SetCatalogId sets CatalogId field to given value.


### GetName

`func (o *FirmwareBinaryMatch) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *FirmwareBinaryMatch) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *FirmwareBinaryMatch) SetName(v string)`

SetName sets Name field to given value.


### GetPackageVersion

`func (o *FirmwareBinaryMatch) GetPackageVersion() string`

GetPackageVersion returns the PackageVersion field if non-nil, zero value otherwise.

### GetPackageVersionOk

`func (o *FirmwareBinaryMatch) GetPackageVersionOk() (*string, bool)`

GetPackageVersionOk returns a tuple with the PackageVersion field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPackageVersion

`func (o *FirmwareBinaryMatch) SetPackageVersion(v string)`

SetPackageVersion sets PackageVersion field to given value.

### HasPackageVersion

`func (o *FirmwareBinaryMatch) HasPackageVersion() bool`

HasPackageVersion returns a boolean if a field has been set.

### GetBundleVersion

`func (o *FirmwareBinaryMatch) GetBundleVersion() string`

GetBundleVersion returns the BundleVersion field if non-nil, zero value otherwise.

### GetBundleVersionOk

`func (o *FirmwareBinaryMatch) GetBundleVersionOk() (*string, bool)`

GetBundleVersionOk returns a tuple with the BundleVersion field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBundleVersion

`func (o *FirmwareBinaryMatch) SetBundleVersion(v string)`

SetBundleVersion sets BundleVersion field to given value.

### HasBundleVersion

`func (o *FirmwareBinaryMatch) HasBundleVersion() bool`

HasBundleVersion returns a boolean if a field has been set.

### GetRules

`func (o *FirmwareBinaryMatch) GetRules() []FirmwareMatchRule`

GetRules returns the Rules field if non-nil, zero value otherwise.

### GetRulesOk

`func (o *FirmwareBinaryMatch) GetRulesOk() (*[]FirmwareMatchRule, bool)`

GetRulesOk returns a tuple with the Rules field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRules

`func (o *FirmwareBinaryMatch) SetRules(v []FirmwareMatchRule)`

SetRules sets Rules field to given value.


### GetReason

`func (o *FirmwareBinaryMatch) GetReason() string`

GetReason returns the Reason field if non-nil, zero value otherwise.

### GetReasonOk

`func (o *FirmwareBinaryMatch) GetReasonOk() (*string, bool)`

GetReasonOk returns a tuple with the Reason field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReason

`func (o *FirmwareBinaryMatch) SetReason(v string)`

SetReason sets Reason field to given value.

### HasReason

`func (o *FirmwareBinaryMatch) HasReason() bool`

HasReason returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


