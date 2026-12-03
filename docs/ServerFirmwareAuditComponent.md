# ServerFirmwareAuditComponent

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ComponentId** | **int64** | The id of the server component. | 
**Name** | **string** | The name of the server component. | 
**Type** | Pointer to **string** | The type of the server component. | [optional] 
**ComponentClass** | Pointer to **string** | The class of the server component, &#x60;other&#x60; when the classifier does not recognize it. | [optional] 
**ComponentVendor** | Pointer to **string** | The hardware vendor of the component. | [optional] 
**ComponentModel** | Pointer to **string** | The hardware model of the component. | [optional] 
**BaseboardId** | Pointer to **string** | The GPU baseboard (HGX tray) the component belongs to. | [optional] 
**CurrentVersion** | Pointer to **string** | The firmware version currently installed. | [optional] 
**TargetVersion** | Pointer to **string** | The firmware version the component is currently set to be upgraded to, if any. | [optional] 
**LatestVersion** | Pointer to **string** | The highest version available in the baseline for this component. | [optional] 
**Status** | **string** | Summary of how the installed version compares to the versions available in the baseline. | 
**MinimumRequiredVersion** | Pointer to **string** | The minimum version the baseline requires for this component, when it defines one. | [optional] 
**BelowMinimumVersion** | Pointer to **bool** | True when the installed version is below the baseline minimum. Absent when the baseline defines no minimum for this component. | [optional] 
**Upgrades** | [**[]ServerFirmwareAuditVersionOption**](ServerFirmwareAuditVersionOption.md) | Versions newer than the installed one, newest first. | 
**Downgrades** | [**[]ServerFirmwareAuditVersionOption**](ServerFirmwareAuditVersionOption.md) | Versions older than the installed one, newest first. | 
**Checks** | Pointer to [**[]FirmwareCheckResult**](FirmwareCheckResult.md) | With includePreflight, for a component with a target version: the outcome of every safety check a firmware job would run on it now, in order. | [optional] 

## Methods

### NewServerFirmwareAuditComponent

`func NewServerFirmwareAuditComponent(componentId int64, name string, status string, upgrades []ServerFirmwareAuditVersionOption, downgrades []ServerFirmwareAuditVersionOption, ) *ServerFirmwareAuditComponent`

NewServerFirmwareAuditComponent instantiates a new ServerFirmwareAuditComponent object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewServerFirmwareAuditComponentWithDefaults

`func NewServerFirmwareAuditComponentWithDefaults() *ServerFirmwareAuditComponent`

NewServerFirmwareAuditComponentWithDefaults instantiates a new ServerFirmwareAuditComponent object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetComponentId

`func (o *ServerFirmwareAuditComponent) GetComponentId() int64`

GetComponentId returns the ComponentId field if non-nil, zero value otherwise.

### GetComponentIdOk

`func (o *ServerFirmwareAuditComponent) GetComponentIdOk() (*int64, bool)`

GetComponentIdOk returns a tuple with the ComponentId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetComponentId

`func (o *ServerFirmwareAuditComponent) SetComponentId(v int64)`

SetComponentId sets ComponentId field to given value.


### GetName

`func (o *ServerFirmwareAuditComponent) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *ServerFirmwareAuditComponent) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *ServerFirmwareAuditComponent) SetName(v string)`

SetName sets Name field to given value.


### GetType

`func (o *ServerFirmwareAuditComponent) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *ServerFirmwareAuditComponent) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *ServerFirmwareAuditComponent) SetType(v string)`

SetType sets Type field to given value.

### HasType

`func (o *ServerFirmwareAuditComponent) HasType() bool`

HasType returns a boolean if a field has been set.

### GetComponentClass

`func (o *ServerFirmwareAuditComponent) GetComponentClass() string`

GetComponentClass returns the ComponentClass field if non-nil, zero value otherwise.

### GetComponentClassOk

`func (o *ServerFirmwareAuditComponent) GetComponentClassOk() (*string, bool)`

GetComponentClassOk returns a tuple with the ComponentClass field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetComponentClass

`func (o *ServerFirmwareAuditComponent) SetComponentClass(v string)`

SetComponentClass sets ComponentClass field to given value.

### HasComponentClass

`func (o *ServerFirmwareAuditComponent) HasComponentClass() bool`

HasComponentClass returns a boolean if a field has been set.

### GetComponentVendor

`func (o *ServerFirmwareAuditComponent) GetComponentVendor() string`

GetComponentVendor returns the ComponentVendor field if non-nil, zero value otherwise.

### GetComponentVendorOk

`func (o *ServerFirmwareAuditComponent) GetComponentVendorOk() (*string, bool)`

GetComponentVendorOk returns a tuple with the ComponentVendor field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetComponentVendor

`func (o *ServerFirmwareAuditComponent) SetComponentVendor(v string)`

SetComponentVendor sets ComponentVendor field to given value.

### HasComponentVendor

`func (o *ServerFirmwareAuditComponent) HasComponentVendor() bool`

HasComponentVendor returns a boolean if a field has been set.

### GetComponentModel

`func (o *ServerFirmwareAuditComponent) GetComponentModel() string`

GetComponentModel returns the ComponentModel field if non-nil, zero value otherwise.

### GetComponentModelOk

`func (o *ServerFirmwareAuditComponent) GetComponentModelOk() (*string, bool)`

GetComponentModelOk returns a tuple with the ComponentModel field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetComponentModel

`func (o *ServerFirmwareAuditComponent) SetComponentModel(v string)`

SetComponentModel sets ComponentModel field to given value.

### HasComponentModel

`func (o *ServerFirmwareAuditComponent) HasComponentModel() bool`

HasComponentModel returns a boolean if a field has been set.

### GetBaseboardId

`func (o *ServerFirmwareAuditComponent) GetBaseboardId() string`

GetBaseboardId returns the BaseboardId field if non-nil, zero value otherwise.

### GetBaseboardIdOk

`func (o *ServerFirmwareAuditComponent) GetBaseboardIdOk() (*string, bool)`

GetBaseboardIdOk returns a tuple with the BaseboardId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBaseboardId

`func (o *ServerFirmwareAuditComponent) SetBaseboardId(v string)`

SetBaseboardId sets BaseboardId field to given value.

### HasBaseboardId

`func (o *ServerFirmwareAuditComponent) HasBaseboardId() bool`

HasBaseboardId returns a boolean if a field has been set.

### GetCurrentVersion

`func (o *ServerFirmwareAuditComponent) GetCurrentVersion() string`

GetCurrentVersion returns the CurrentVersion field if non-nil, zero value otherwise.

### GetCurrentVersionOk

`func (o *ServerFirmwareAuditComponent) GetCurrentVersionOk() (*string, bool)`

GetCurrentVersionOk returns a tuple with the CurrentVersion field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCurrentVersion

`func (o *ServerFirmwareAuditComponent) SetCurrentVersion(v string)`

SetCurrentVersion sets CurrentVersion field to given value.

### HasCurrentVersion

`func (o *ServerFirmwareAuditComponent) HasCurrentVersion() bool`

HasCurrentVersion returns a boolean if a field has been set.

### GetTargetVersion

`func (o *ServerFirmwareAuditComponent) GetTargetVersion() string`

GetTargetVersion returns the TargetVersion field if non-nil, zero value otherwise.

### GetTargetVersionOk

`func (o *ServerFirmwareAuditComponent) GetTargetVersionOk() (*string, bool)`

GetTargetVersionOk returns a tuple with the TargetVersion field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTargetVersion

`func (o *ServerFirmwareAuditComponent) SetTargetVersion(v string)`

SetTargetVersion sets TargetVersion field to given value.

### HasTargetVersion

`func (o *ServerFirmwareAuditComponent) HasTargetVersion() bool`

HasTargetVersion returns a boolean if a field has been set.

### GetLatestVersion

`func (o *ServerFirmwareAuditComponent) GetLatestVersion() string`

GetLatestVersion returns the LatestVersion field if non-nil, zero value otherwise.

### GetLatestVersionOk

`func (o *ServerFirmwareAuditComponent) GetLatestVersionOk() (*string, bool)`

GetLatestVersionOk returns a tuple with the LatestVersion field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLatestVersion

`func (o *ServerFirmwareAuditComponent) SetLatestVersion(v string)`

SetLatestVersion sets LatestVersion field to given value.

### HasLatestVersion

`func (o *ServerFirmwareAuditComponent) HasLatestVersion() bool`

HasLatestVersion returns a boolean if a field has been set.

### GetStatus

`func (o *ServerFirmwareAuditComponent) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *ServerFirmwareAuditComponent) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *ServerFirmwareAuditComponent) SetStatus(v string)`

SetStatus sets Status field to given value.


### GetMinimumRequiredVersion

`func (o *ServerFirmwareAuditComponent) GetMinimumRequiredVersion() string`

GetMinimumRequiredVersion returns the MinimumRequiredVersion field if non-nil, zero value otherwise.

### GetMinimumRequiredVersionOk

`func (o *ServerFirmwareAuditComponent) GetMinimumRequiredVersionOk() (*string, bool)`

GetMinimumRequiredVersionOk returns a tuple with the MinimumRequiredVersion field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMinimumRequiredVersion

`func (o *ServerFirmwareAuditComponent) SetMinimumRequiredVersion(v string)`

SetMinimumRequiredVersion sets MinimumRequiredVersion field to given value.

### HasMinimumRequiredVersion

`func (o *ServerFirmwareAuditComponent) HasMinimumRequiredVersion() bool`

HasMinimumRequiredVersion returns a boolean if a field has been set.

### GetBelowMinimumVersion

`func (o *ServerFirmwareAuditComponent) GetBelowMinimumVersion() bool`

GetBelowMinimumVersion returns the BelowMinimumVersion field if non-nil, zero value otherwise.

### GetBelowMinimumVersionOk

`func (o *ServerFirmwareAuditComponent) GetBelowMinimumVersionOk() (*bool, bool)`

GetBelowMinimumVersionOk returns a tuple with the BelowMinimumVersion field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBelowMinimumVersion

`func (o *ServerFirmwareAuditComponent) SetBelowMinimumVersion(v bool)`

SetBelowMinimumVersion sets BelowMinimumVersion field to given value.

### HasBelowMinimumVersion

`func (o *ServerFirmwareAuditComponent) HasBelowMinimumVersion() bool`

HasBelowMinimumVersion returns a boolean if a field has been set.

### GetUpgrades

`func (o *ServerFirmwareAuditComponent) GetUpgrades() []ServerFirmwareAuditVersionOption`

GetUpgrades returns the Upgrades field if non-nil, zero value otherwise.

### GetUpgradesOk

`func (o *ServerFirmwareAuditComponent) GetUpgradesOk() (*[]ServerFirmwareAuditVersionOption, bool)`

GetUpgradesOk returns a tuple with the Upgrades field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpgrades

`func (o *ServerFirmwareAuditComponent) SetUpgrades(v []ServerFirmwareAuditVersionOption)`

SetUpgrades sets Upgrades field to given value.


### GetDowngrades

`func (o *ServerFirmwareAuditComponent) GetDowngrades() []ServerFirmwareAuditVersionOption`

GetDowngrades returns the Downgrades field if non-nil, zero value otherwise.

### GetDowngradesOk

`func (o *ServerFirmwareAuditComponent) GetDowngradesOk() (*[]ServerFirmwareAuditVersionOption, bool)`

GetDowngradesOk returns a tuple with the Downgrades field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDowngrades

`func (o *ServerFirmwareAuditComponent) SetDowngrades(v []ServerFirmwareAuditVersionOption)`

SetDowngrades sets Downgrades field to given value.


### GetChecks

`func (o *ServerFirmwareAuditComponent) GetChecks() []FirmwareCheckResult`

GetChecks returns the Checks field if non-nil, zero value otherwise.

### GetChecksOk

`func (o *ServerFirmwareAuditComponent) GetChecksOk() (*[]FirmwareCheckResult, bool)`

GetChecksOk returns a tuple with the Checks field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetChecks

`func (o *ServerFirmwareAuditComponent) SetChecks(v []FirmwareCheckResult)`

SetChecks sets Checks field to given value.

### HasChecks

`func (o *ServerFirmwareAuditComponent) HasChecks() bool`

HasChecks returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


