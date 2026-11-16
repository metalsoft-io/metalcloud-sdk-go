# GenerateFirmwareUpgradeAudit

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ServerIds** | Pointer to **[]int64** | The list of server ids for which firmware upgrade audit should be generated. Cannot be used with vendorPattern/modelPattern. | [optional] 
**VendorPattern** | Pointer to **string** | Vendor name pattern to match servers (e.g., \&quot;HPE\&quot;, \&quot;Dell\&quot;). Used with modelPattern. Cannot be used with serverIds. | [optional] 
**ModelPattern** | Pointer to **string** | Model name pattern with wildcards to match servers (e.g., \&quot;DL360*\&quot;, \&quot;*Gen10\&quot;, \&quot;PowerEdge.*\&quot;). Used with vendorPattern. Cannot be used with serverIds. | [optional] 
**IncludePreflight** | Pointer to **bool** | Also run, without changing anything, the safety checks an upgrade of the components with a target version would run now (including the live BMC checks), and list the jobs it would create. Slower: it reads every server&#39;s BMC. | [optional] [default to false]

## Methods

### NewGenerateFirmwareUpgradeAudit

`func NewGenerateFirmwareUpgradeAudit() *GenerateFirmwareUpgradeAudit`

NewGenerateFirmwareUpgradeAudit instantiates a new GenerateFirmwareUpgradeAudit object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewGenerateFirmwareUpgradeAuditWithDefaults

`func NewGenerateFirmwareUpgradeAuditWithDefaults() *GenerateFirmwareUpgradeAudit`

NewGenerateFirmwareUpgradeAuditWithDefaults instantiates a new GenerateFirmwareUpgradeAudit object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetServerIds

`func (o *GenerateFirmwareUpgradeAudit) GetServerIds() []int64`

GetServerIds returns the ServerIds field if non-nil, zero value otherwise.

### GetServerIdsOk

`func (o *GenerateFirmwareUpgradeAudit) GetServerIdsOk() (*[]int64, bool)`

GetServerIdsOk returns a tuple with the ServerIds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetServerIds

`func (o *GenerateFirmwareUpgradeAudit) SetServerIds(v []int64)`

SetServerIds sets ServerIds field to given value.

### HasServerIds

`func (o *GenerateFirmwareUpgradeAudit) HasServerIds() bool`

HasServerIds returns a boolean if a field has been set.

### GetVendorPattern

`func (o *GenerateFirmwareUpgradeAudit) GetVendorPattern() string`

GetVendorPattern returns the VendorPattern field if non-nil, zero value otherwise.

### GetVendorPatternOk

`func (o *GenerateFirmwareUpgradeAudit) GetVendorPatternOk() (*string, bool)`

GetVendorPatternOk returns a tuple with the VendorPattern field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVendorPattern

`func (o *GenerateFirmwareUpgradeAudit) SetVendorPattern(v string)`

SetVendorPattern sets VendorPattern field to given value.

### HasVendorPattern

`func (o *GenerateFirmwareUpgradeAudit) HasVendorPattern() bool`

HasVendorPattern returns a boolean if a field has been set.

### GetModelPattern

`func (o *GenerateFirmwareUpgradeAudit) GetModelPattern() string`

GetModelPattern returns the ModelPattern field if non-nil, zero value otherwise.

### GetModelPatternOk

`func (o *GenerateFirmwareUpgradeAudit) GetModelPatternOk() (*string, bool)`

GetModelPatternOk returns a tuple with the ModelPattern field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetModelPattern

`func (o *GenerateFirmwareUpgradeAudit) SetModelPattern(v string)`

SetModelPattern sets ModelPattern field to given value.

### HasModelPattern

`func (o *GenerateFirmwareUpgradeAudit) HasModelPattern() bool`

HasModelPattern returns a boolean if a field has been set.

### GetIncludePreflight

`func (o *GenerateFirmwareUpgradeAudit) GetIncludePreflight() bool`

GetIncludePreflight returns the IncludePreflight field if non-nil, zero value otherwise.

### GetIncludePreflightOk

`func (o *GenerateFirmwareUpgradeAudit) GetIncludePreflightOk() (*bool, bool)`

GetIncludePreflightOk returns a tuple with the IncludePreflight field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIncludePreflight

`func (o *GenerateFirmwareUpgradeAudit) SetIncludePreflight(v bool)`

SetIncludePreflight sets IncludePreflight field to given value.

### HasIncludePreflight

`func (o *GenerateFirmwareUpgradeAudit) HasIncludePreflight() bool`

HasIncludePreflight returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


