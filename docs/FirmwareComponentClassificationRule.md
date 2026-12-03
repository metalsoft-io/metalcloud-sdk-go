# FirmwareComponentClassificationRule

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Field** | [**FirmwareComponentMatchConditionField**](FirmwareComponentMatchConditionField.md) |  | 
**Regex** | **string** | JavaScript regular expression. | 
**Flags** | Pointer to **string** | Regular expression flags. | [optional] 
**Id** | **string** | Unique id of the rule. A custom rule with the id of a default rule replaces it; set &#x60;enabled: false&#x60; on such a rule to switch the default rule off. | 
**Description** | Pointer to **string** | Free text description. | [optional] 
**Enabled** | Pointer to **bool** | False keeps the rule without evaluating it. | [optional] [default to true]
**Vendors** | Pointer to **[]string** | Server vendors the rule applies to (e.g. Dell, HPE, Lenovo, Supermicro). Omitted or &#x60;*&#x60; means all. | [optional] 
**ExcludeVendors** | Pointer to **[]string** | Server vendors the rule never applies to. | [optional] 
**And** | Pointer to [**[]FirmwareComponentMatchCondition**](FirmwareComponentMatchCondition.md) | Further conditions that must all match as well. | [optional] 
**ComponentClass** | **string** | The class assigned to matching components. | 
**Type** | Pointer to **string** | Value of the legacy &#x60;type&#x60; field. Defaults to a label derived from the class. | [optional] 
**ComponentVendor** | Pointer to **string** | Component vendor used when the BMC reports no Manufacturer. | [optional] 
**Model** | Pointer to [**FirmwareComponentModelSource**](FirmwareComponentModelSource.md) |  | [optional] 
**Baseboard** | Pointer to [**FirmwareComponentBaseboardSource**](FirmwareComponentBaseboardSource.md) | Marks matching components as part of a GPU baseboard (HGX tray). | [optional] 
**RedfishTarget** | Pointer to **string** | Template of the update target. Placeholders: {@odata.id}, {Id}, {collection}, {baseboardId}. Defaults to {@odata.id}. | [optional] 
**FirmwareUpdateable** | Pointer to **bool** | Forces the updateable flag, e.g. false for an ERoT that is only updated as part of a bundle. | [optional] 

## Methods

### NewFirmwareComponentClassificationRule

`func NewFirmwareComponentClassificationRule(field FirmwareComponentMatchConditionField, regex string, id string, componentClass string, ) *FirmwareComponentClassificationRule`

NewFirmwareComponentClassificationRule instantiates a new FirmwareComponentClassificationRule object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewFirmwareComponentClassificationRuleWithDefaults

`func NewFirmwareComponentClassificationRuleWithDefaults() *FirmwareComponentClassificationRule`

NewFirmwareComponentClassificationRuleWithDefaults instantiates a new FirmwareComponentClassificationRule object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetField

`func (o *FirmwareComponentClassificationRule) GetField() FirmwareComponentMatchConditionField`

GetField returns the Field field if non-nil, zero value otherwise.

### GetFieldOk

`func (o *FirmwareComponentClassificationRule) GetFieldOk() (*FirmwareComponentMatchConditionField, bool)`

GetFieldOk returns a tuple with the Field field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetField

`func (o *FirmwareComponentClassificationRule) SetField(v FirmwareComponentMatchConditionField)`

SetField sets Field field to given value.


### GetRegex

`func (o *FirmwareComponentClassificationRule) GetRegex() string`

GetRegex returns the Regex field if non-nil, zero value otherwise.

### GetRegexOk

`func (o *FirmwareComponentClassificationRule) GetRegexOk() (*string, bool)`

GetRegexOk returns a tuple with the Regex field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRegex

`func (o *FirmwareComponentClassificationRule) SetRegex(v string)`

SetRegex sets Regex field to given value.


### GetFlags

`func (o *FirmwareComponentClassificationRule) GetFlags() string`

GetFlags returns the Flags field if non-nil, zero value otherwise.

### GetFlagsOk

`func (o *FirmwareComponentClassificationRule) GetFlagsOk() (*string, bool)`

GetFlagsOk returns a tuple with the Flags field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFlags

`func (o *FirmwareComponentClassificationRule) SetFlags(v string)`

SetFlags sets Flags field to given value.

### HasFlags

`func (o *FirmwareComponentClassificationRule) HasFlags() bool`

HasFlags returns a boolean if a field has been set.

### GetId

`func (o *FirmwareComponentClassificationRule) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *FirmwareComponentClassificationRule) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *FirmwareComponentClassificationRule) SetId(v string)`

SetId sets Id field to given value.


### GetDescription

`func (o *FirmwareComponentClassificationRule) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *FirmwareComponentClassificationRule) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *FirmwareComponentClassificationRule) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *FirmwareComponentClassificationRule) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### GetEnabled

`func (o *FirmwareComponentClassificationRule) GetEnabled() bool`

GetEnabled returns the Enabled field if non-nil, zero value otherwise.

### GetEnabledOk

`func (o *FirmwareComponentClassificationRule) GetEnabledOk() (*bool, bool)`

GetEnabledOk returns a tuple with the Enabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnabled

`func (o *FirmwareComponentClassificationRule) SetEnabled(v bool)`

SetEnabled sets Enabled field to given value.

### HasEnabled

`func (o *FirmwareComponentClassificationRule) HasEnabled() bool`

HasEnabled returns a boolean if a field has been set.

### GetVendors

`func (o *FirmwareComponentClassificationRule) GetVendors() []string`

GetVendors returns the Vendors field if non-nil, zero value otherwise.

### GetVendorsOk

`func (o *FirmwareComponentClassificationRule) GetVendorsOk() (*[]string, bool)`

GetVendorsOk returns a tuple with the Vendors field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVendors

`func (o *FirmwareComponentClassificationRule) SetVendors(v []string)`

SetVendors sets Vendors field to given value.

### HasVendors

`func (o *FirmwareComponentClassificationRule) HasVendors() bool`

HasVendors returns a boolean if a field has been set.

### GetExcludeVendors

`func (o *FirmwareComponentClassificationRule) GetExcludeVendors() []string`

GetExcludeVendors returns the ExcludeVendors field if non-nil, zero value otherwise.

### GetExcludeVendorsOk

`func (o *FirmwareComponentClassificationRule) GetExcludeVendorsOk() (*[]string, bool)`

GetExcludeVendorsOk returns a tuple with the ExcludeVendors field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExcludeVendors

`func (o *FirmwareComponentClassificationRule) SetExcludeVendors(v []string)`

SetExcludeVendors sets ExcludeVendors field to given value.

### HasExcludeVendors

`func (o *FirmwareComponentClassificationRule) HasExcludeVendors() bool`

HasExcludeVendors returns a boolean if a field has been set.

### GetAnd

`func (o *FirmwareComponentClassificationRule) GetAnd() []FirmwareComponentMatchCondition`

GetAnd returns the And field if non-nil, zero value otherwise.

### GetAndOk

`func (o *FirmwareComponentClassificationRule) GetAndOk() (*[]FirmwareComponentMatchCondition, bool)`

GetAndOk returns a tuple with the And field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAnd

`func (o *FirmwareComponentClassificationRule) SetAnd(v []FirmwareComponentMatchCondition)`

SetAnd sets And field to given value.

### HasAnd

`func (o *FirmwareComponentClassificationRule) HasAnd() bool`

HasAnd returns a boolean if a field has been set.

### GetComponentClass

`func (o *FirmwareComponentClassificationRule) GetComponentClass() string`

GetComponentClass returns the ComponentClass field if non-nil, zero value otherwise.

### GetComponentClassOk

`func (o *FirmwareComponentClassificationRule) GetComponentClassOk() (*string, bool)`

GetComponentClassOk returns a tuple with the ComponentClass field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetComponentClass

`func (o *FirmwareComponentClassificationRule) SetComponentClass(v string)`

SetComponentClass sets ComponentClass field to given value.


### GetType

`func (o *FirmwareComponentClassificationRule) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *FirmwareComponentClassificationRule) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *FirmwareComponentClassificationRule) SetType(v string)`

SetType sets Type field to given value.

### HasType

`func (o *FirmwareComponentClassificationRule) HasType() bool`

HasType returns a boolean if a field has been set.

### GetComponentVendor

`func (o *FirmwareComponentClassificationRule) GetComponentVendor() string`

GetComponentVendor returns the ComponentVendor field if non-nil, zero value otherwise.

### GetComponentVendorOk

`func (o *FirmwareComponentClassificationRule) GetComponentVendorOk() (*string, bool)`

GetComponentVendorOk returns a tuple with the ComponentVendor field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetComponentVendor

`func (o *FirmwareComponentClassificationRule) SetComponentVendor(v string)`

SetComponentVendor sets ComponentVendor field to given value.

### HasComponentVendor

`func (o *FirmwareComponentClassificationRule) HasComponentVendor() bool`

HasComponentVendor returns a boolean if a field has been set.

### GetModel

`func (o *FirmwareComponentClassificationRule) GetModel() FirmwareComponentModelSource`

GetModel returns the Model field if non-nil, zero value otherwise.

### GetModelOk

`func (o *FirmwareComponentClassificationRule) GetModelOk() (*FirmwareComponentModelSource, bool)`

GetModelOk returns a tuple with the Model field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetModel

`func (o *FirmwareComponentClassificationRule) SetModel(v FirmwareComponentModelSource)`

SetModel sets Model field to given value.

### HasModel

`func (o *FirmwareComponentClassificationRule) HasModel() bool`

HasModel returns a boolean if a field has been set.

### GetBaseboard

`func (o *FirmwareComponentClassificationRule) GetBaseboard() FirmwareComponentBaseboardSource`

GetBaseboard returns the Baseboard field if non-nil, zero value otherwise.

### GetBaseboardOk

`func (o *FirmwareComponentClassificationRule) GetBaseboardOk() (*FirmwareComponentBaseboardSource, bool)`

GetBaseboardOk returns a tuple with the Baseboard field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBaseboard

`func (o *FirmwareComponentClassificationRule) SetBaseboard(v FirmwareComponentBaseboardSource)`

SetBaseboard sets Baseboard field to given value.

### HasBaseboard

`func (o *FirmwareComponentClassificationRule) HasBaseboard() bool`

HasBaseboard returns a boolean if a field has been set.

### GetRedfishTarget

`func (o *FirmwareComponentClassificationRule) GetRedfishTarget() string`

GetRedfishTarget returns the RedfishTarget field if non-nil, zero value otherwise.

### GetRedfishTargetOk

`func (o *FirmwareComponentClassificationRule) GetRedfishTargetOk() (*string, bool)`

GetRedfishTargetOk returns a tuple with the RedfishTarget field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRedfishTarget

`func (o *FirmwareComponentClassificationRule) SetRedfishTarget(v string)`

SetRedfishTarget sets RedfishTarget field to given value.

### HasRedfishTarget

`func (o *FirmwareComponentClassificationRule) HasRedfishTarget() bool`

HasRedfishTarget returns a boolean if a field has been set.

### GetFirmwareUpdateable

`func (o *FirmwareComponentClassificationRule) GetFirmwareUpdateable() bool`

GetFirmwareUpdateable returns the FirmwareUpdateable field if non-nil, zero value otherwise.

### GetFirmwareUpdateableOk

`func (o *FirmwareComponentClassificationRule) GetFirmwareUpdateableOk() (*bool, bool)`

GetFirmwareUpdateableOk returns a tuple with the FirmwareUpdateable field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFirmwareUpdateable

`func (o *FirmwareComponentClassificationRule) SetFirmwareUpdateable(v bool)`

SetFirmwareUpdateable sets FirmwareUpdateable field to given value.

### HasFirmwareUpdateable

`func (o *FirmwareComponentClassificationRule) HasFirmwareUpdateable() bool`

HasFirmwareUpdateable returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


