# FirmwareComponentClassificationConfiguration

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**DefaultRules** | Pointer to [**[]FirmwareComponentClassificationRule**](FirmwareComponentClassificationRule.md) | The built-in rules of the installed release. Read-only: ignored on PUT and PATCH, and rewritten by the inventory microservice on every start. Override a default rule with a custom rule that has the same id. | [optional] [readonly] 
**DefaultVendorAliases** | Pointer to [**[]FirmwareComponentVendorAlias**](FirmwareComponentVendorAlias.md) | The built-in vendor aliases of the installed release. Read-only, like defaultRules. | [optional] [readonly] 
**CustomRules** | Pointer to [**[]FirmwareComponentClassificationRule**](FirmwareComponentClassificationRule.md) | Rules added by an administrator. Evaluated before defaultRules, in order; the first matching rule decides the class. Never changed by an upgrade. | [optional] 
**CustomVendorAliases** | Pointer to [**[]FirmwareComponentVendorAlias**](FirmwareComponentVendorAlias.md) | Vendor aliases added by an administrator, evaluated before defaultVendorAliases. | [optional] 

## Methods

### NewFirmwareComponentClassificationConfiguration

`func NewFirmwareComponentClassificationConfiguration() *FirmwareComponentClassificationConfiguration`

NewFirmwareComponentClassificationConfiguration instantiates a new FirmwareComponentClassificationConfiguration object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewFirmwareComponentClassificationConfigurationWithDefaults

`func NewFirmwareComponentClassificationConfigurationWithDefaults() *FirmwareComponentClassificationConfiguration`

NewFirmwareComponentClassificationConfigurationWithDefaults instantiates a new FirmwareComponentClassificationConfiguration object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetDefaultRules

`func (o *FirmwareComponentClassificationConfiguration) GetDefaultRules() []FirmwareComponentClassificationRule`

GetDefaultRules returns the DefaultRules field if non-nil, zero value otherwise.

### GetDefaultRulesOk

`func (o *FirmwareComponentClassificationConfiguration) GetDefaultRulesOk() (*[]FirmwareComponentClassificationRule, bool)`

GetDefaultRulesOk returns a tuple with the DefaultRules field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDefaultRules

`func (o *FirmwareComponentClassificationConfiguration) SetDefaultRules(v []FirmwareComponentClassificationRule)`

SetDefaultRules sets DefaultRules field to given value.

### HasDefaultRules

`func (o *FirmwareComponentClassificationConfiguration) HasDefaultRules() bool`

HasDefaultRules returns a boolean if a field has been set.

### GetDefaultVendorAliases

`func (o *FirmwareComponentClassificationConfiguration) GetDefaultVendorAliases() []FirmwareComponentVendorAlias`

GetDefaultVendorAliases returns the DefaultVendorAliases field if non-nil, zero value otherwise.

### GetDefaultVendorAliasesOk

`func (o *FirmwareComponentClassificationConfiguration) GetDefaultVendorAliasesOk() (*[]FirmwareComponentVendorAlias, bool)`

GetDefaultVendorAliasesOk returns a tuple with the DefaultVendorAliases field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDefaultVendorAliases

`func (o *FirmwareComponentClassificationConfiguration) SetDefaultVendorAliases(v []FirmwareComponentVendorAlias)`

SetDefaultVendorAliases sets DefaultVendorAliases field to given value.

### HasDefaultVendorAliases

`func (o *FirmwareComponentClassificationConfiguration) HasDefaultVendorAliases() bool`

HasDefaultVendorAliases returns a boolean if a field has been set.

### GetCustomRules

`func (o *FirmwareComponentClassificationConfiguration) GetCustomRules() []FirmwareComponentClassificationRule`

GetCustomRules returns the CustomRules field if non-nil, zero value otherwise.

### GetCustomRulesOk

`func (o *FirmwareComponentClassificationConfiguration) GetCustomRulesOk() (*[]FirmwareComponentClassificationRule, bool)`

GetCustomRulesOk returns a tuple with the CustomRules field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCustomRules

`func (o *FirmwareComponentClassificationConfiguration) SetCustomRules(v []FirmwareComponentClassificationRule)`

SetCustomRules sets CustomRules field to given value.

### HasCustomRules

`func (o *FirmwareComponentClassificationConfiguration) HasCustomRules() bool`

HasCustomRules returns a boolean if a field has been set.

### GetCustomVendorAliases

`func (o *FirmwareComponentClassificationConfiguration) GetCustomVendorAliases() []FirmwareComponentVendorAlias`

GetCustomVendorAliases returns the CustomVendorAliases field if non-nil, zero value otherwise.

### GetCustomVendorAliasesOk

`func (o *FirmwareComponentClassificationConfiguration) GetCustomVendorAliasesOk() (*[]FirmwareComponentVendorAlias, bool)`

GetCustomVendorAliasesOk returns a tuple with the CustomVendorAliases field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCustomVendorAliases

`func (o *FirmwareComponentClassificationConfiguration) SetCustomVendorAliases(v []FirmwareComponentVendorAlias)`

SetCustomVendorAliases sets CustomVendorAliases field to given value.

### HasCustomVendorAliases

`func (o *FirmwareComponentClassificationConfiguration) HasCustomVendorAliases() bool`

HasCustomVendorAliases returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


