# FirmwareBundleStep

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **string** | Step identifier, unique within the bundle. Referenced by dependsOnStep. | 
**ComponentClass** | [**ServerComponentClass**](ServerComponentClass.md) | Class of the server components this step updates | 
**TargetPattern** | **string** | Regular expression matched against the Redfish member id of the component | 
**PackageFile** | **string** | Package file applied by this step. When it differs from the bundle file it is the externalId of a separate firmware binary in the same catalog. | 
**PackageVersion** | **string** | Firmware version installed by this step | 
**Sha256** | **string** | SHA-256 checksum of the package file | 
**Activation** | [**FirmwareBundleStepActivation**](FirmwareBundleStepActivation.md) | Action required to activate the firmware after this step | 
**VerifyVersion** | Pointer to **string** | Version the component reports in FirmwareInventory once this step is active (e.g. \&quot;96.00.9F.00.01\&quot; for a GPU VBIOS step of bundle 25.06.1). The step fails when the BMC reports another version after activation. | [optional] 
**DependsOnStep** | Pointer to **NullableString** | Id of the step that must be applied and active before this one. When any step sets it, the bundle runs in manifest order instead of the default HGX order. | [optional] 

## Methods

### NewFirmwareBundleStep

`func NewFirmwareBundleStep(id string, componentClass ServerComponentClass, targetPattern string, packageFile string, packageVersion string, sha256 string, activation FirmwareBundleStepActivation, ) *FirmwareBundleStep`

NewFirmwareBundleStep instantiates a new FirmwareBundleStep object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewFirmwareBundleStepWithDefaults

`func NewFirmwareBundleStepWithDefaults() *FirmwareBundleStep`

NewFirmwareBundleStepWithDefaults instantiates a new FirmwareBundleStep object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *FirmwareBundleStep) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *FirmwareBundleStep) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *FirmwareBundleStep) SetId(v string)`

SetId sets Id field to given value.


### GetComponentClass

`func (o *FirmwareBundleStep) GetComponentClass() ServerComponentClass`

GetComponentClass returns the ComponentClass field if non-nil, zero value otherwise.

### GetComponentClassOk

`func (o *FirmwareBundleStep) GetComponentClassOk() (*ServerComponentClass, bool)`

GetComponentClassOk returns a tuple with the ComponentClass field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetComponentClass

`func (o *FirmwareBundleStep) SetComponentClass(v ServerComponentClass)`

SetComponentClass sets ComponentClass field to given value.


### GetTargetPattern

`func (o *FirmwareBundleStep) GetTargetPattern() string`

GetTargetPattern returns the TargetPattern field if non-nil, zero value otherwise.

### GetTargetPatternOk

`func (o *FirmwareBundleStep) GetTargetPatternOk() (*string, bool)`

GetTargetPatternOk returns a tuple with the TargetPattern field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTargetPattern

`func (o *FirmwareBundleStep) SetTargetPattern(v string)`

SetTargetPattern sets TargetPattern field to given value.


### GetPackageFile

`func (o *FirmwareBundleStep) GetPackageFile() string`

GetPackageFile returns the PackageFile field if non-nil, zero value otherwise.

### GetPackageFileOk

`func (o *FirmwareBundleStep) GetPackageFileOk() (*string, bool)`

GetPackageFileOk returns a tuple with the PackageFile field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPackageFile

`func (o *FirmwareBundleStep) SetPackageFile(v string)`

SetPackageFile sets PackageFile field to given value.


### GetPackageVersion

`func (o *FirmwareBundleStep) GetPackageVersion() string`

GetPackageVersion returns the PackageVersion field if non-nil, zero value otherwise.

### GetPackageVersionOk

`func (o *FirmwareBundleStep) GetPackageVersionOk() (*string, bool)`

GetPackageVersionOk returns a tuple with the PackageVersion field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPackageVersion

`func (o *FirmwareBundleStep) SetPackageVersion(v string)`

SetPackageVersion sets PackageVersion field to given value.


### GetSha256

`func (o *FirmwareBundleStep) GetSha256() string`

GetSha256 returns the Sha256 field if non-nil, zero value otherwise.

### GetSha256Ok

`func (o *FirmwareBundleStep) GetSha256Ok() (*string, bool)`

GetSha256Ok returns a tuple with the Sha256 field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSha256

`func (o *FirmwareBundleStep) SetSha256(v string)`

SetSha256 sets Sha256 field to given value.


### GetActivation

`func (o *FirmwareBundleStep) GetActivation() FirmwareBundleStepActivation`

GetActivation returns the Activation field if non-nil, zero value otherwise.

### GetActivationOk

`func (o *FirmwareBundleStep) GetActivationOk() (*FirmwareBundleStepActivation, bool)`

GetActivationOk returns a tuple with the Activation field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetActivation

`func (o *FirmwareBundleStep) SetActivation(v FirmwareBundleStepActivation)`

SetActivation sets Activation field to given value.


### GetVerifyVersion

`func (o *FirmwareBundleStep) GetVerifyVersion() string`

GetVerifyVersion returns the VerifyVersion field if non-nil, zero value otherwise.

### GetVerifyVersionOk

`func (o *FirmwareBundleStep) GetVerifyVersionOk() (*string, bool)`

GetVerifyVersionOk returns a tuple with the VerifyVersion field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVerifyVersion

`func (o *FirmwareBundleStep) SetVerifyVersion(v string)`

SetVerifyVersion sets VerifyVersion field to given value.

### HasVerifyVersion

`func (o *FirmwareBundleStep) HasVerifyVersion() bool`

HasVerifyVersion returns a boolean if a field has been set.

### GetDependsOnStep

`func (o *FirmwareBundleStep) GetDependsOnStep() string`

GetDependsOnStep returns the DependsOnStep field if non-nil, zero value otherwise.

### GetDependsOnStepOk

`func (o *FirmwareBundleStep) GetDependsOnStepOk() (*string, bool)`

GetDependsOnStepOk returns a tuple with the DependsOnStep field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDependsOnStep

`func (o *FirmwareBundleStep) SetDependsOnStep(v string)`

SetDependsOnStep sets DependsOnStep field to given value.

### HasDependsOnStep

`func (o *FirmwareBundleStep) HasDependsOnStep() bool`

HasDependsOnStep returns a boolean if a field has been set.

### SetDependsOnStepNil

`func (o *FirmwareBundleStep) SetDependsOnStepNil(b bool)`

 SetDependsOnStepNil sets the value for DependsOnStep to be an explicit nil

### UnsetDependsOnStep
`func (o *FirmwareBundleStep) UnsetDependsOnStep()`

UnsetDependsOnStep ensures that no value is present for DependsOnStep, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


