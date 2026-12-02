# PolicyEntry

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Subject** | **[]string** | Policy subject(s) | 
**Action** | **[]string** | Policy action(s) | 
**Conditions** | Pointer to **string** | Policy condition(s): a JSON object in MongoDB query syntax on the properties the API returns for the object, limiting the policy to the matching objects, e.g. {\&quot;id\&quot;: 5}, or {\&quot;serverId\&quot;: 5} for a server. Each key is a property, or a dot path to a nested one; its value is a literal or an object of operators, e.g. {\&quot;id\&quot;: {\&quot;$in\&quot;: [5, 6]}}. Operators: $eq, $ne, $lt, $lte, $gt, $gte, $in, $nin, $exists, $regex, $options, $elemMatch, $size, $all; others, including $and, $or, $nor and $not, are refused: for alternatives, add one policy per alternative. Placeholders, as the whole value: {{userId}} (the user&#39;s ID), {{accountId}} (the user&#39;s account ID), e.g. {\&quot;infrastructure.userIdOwner\&quot;: \&quot;{{userId}}\&quot;}. Not supported on subjects AI, Cluster, Configuration, ContainerInstanceCredentials, ExternalIpam, License, Role, EndpointInterface, UtilizationReport, VmInstanceCredentials, VmPoolCredentials, Workflow, NetworkDeviceDefaultSecrets, NetworkEndpointGroupLogicalNetwork, all. | [optional] 
**Fields** | Pointer to **[]string** | Policy field(s), with the update action only: the properties of the object the policy lets the user change, or for a deny forbids changing, with the properties nested under them; dot paths for nested properties, CASL * (one level) and ** (any depth) patterns. Checked on the routes that change properties of the object, including those that set one (e.g. a shared secret); actions and sub-resources (e.g. archive, power, interfaces) need the update action itself. In a nested object an update sends, the properties it leaves out count as changed. On the routes that change the config or meta of an object (…/config, …/meta), a property is named by its path in the object (config.label, meta.name) or by its name alone (label, name): a deny on either forbids changing it, a grant of either allows it. Not supported on subjects AI, BucketCredentials, Cluster, Configuration, ContainerInstanceCredentials, DeviceAuthProviderCredentials, Drive, Event, ExtensionInstanceCredentials, ExternalIpam, FirmwareUpgrade, JobQueue, License, Role, ServerCredentials, ServerInstanceCredentials, EndpointInterface, StorageCredentials, SwitchCredentials, TemplateCredentials, UtilizationReport, VmInstanceCredentials, VmPoolCredentials, Workflow, NetworkDeviceDefaultSecrets, NetworkEndpointGroupLogicalNetwork, all. | [optional] 
**Inverted** | Pointer to **bool** | Indicates whether rule allows or forbids something | [optional] 

## Methods

### NewPolicyEntry

`func NewPolicyEntry(subject []string, action []string, ) *PolicyEntry`

NewPolicyEntry instantiates a new PolicyEntry object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPolicyEntryWithDefaults

`func NewPolicyEntryWithDefaults() *PolicyEntry`

NewPolicyEntryWithDefaults instantiates a new PolicyEntry object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetSubject

`func (o *PolicyEntry) GetSubject() []string`

GetSubject returns the Subject field if non-nil, zero value otherwise.

### GetSubjectOk

`func (o *PolicyEntry) GetSubjectOk() (*[]string, bool)`

GetSubjectOk returns a tuple with the Subject field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSubject

`func (o *PolicyEntry) SetSubject(v []string)`

SetSubject sets Subject field to given value.


### GetAction

`func (o *PolicyEntry) GetAction() []string`

GetAction returns the Action field if non-nil, zero value otherwise.

### GetActionOk

`func (o *PolicyEntry) GetActionOk() (*[]string, bool)`

GetActionOk returns a tuple with the Action field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAction

`func (o *PolicyEntry) SetAction(v []string)`

SetAction sets Action field to given value.


### GetConditions

`func (o *PolicyEntry) GetConditions() string`

GetConditions returns the Conditions field if non-nil, zero value otherwise.

### GetConditionsOk

`func (o *PolicyEntry) GetConditionsOk() (*string, bool)`

GetConditionsOk returns a tuple with the Conditions field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetConditions

`func (o *PolicyEntry) SetConditions(v string)`

SetConditions sets Conditions field to given value.

### HasConditions

`func (o *PolicyEntry) HasConditions() bool`

HasConditions returns a boolean if a field has been set.

### GetFields

`func (o *PolicyEntry) GetFields() []string`

GetFields returns the Fields field if non-nil, zero value otherwise.

### GetFieldsOk

`func (o *PolicyEntry) GetFieldsOk() (*[]string, bool)`

GetFieldsOk returns a tuple with the Fields field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFields

`func (o *PolicyEntry) SetFields(v []string)`

SetFields sets Fields field to given value.

### HasFields

`func (o *PolicyEntry) HasFields() bool`

HasFields returns a boolean if a field has been set.

### GetInverted

`func (o *PolicyEntry) GetInverted() bool`

GetInverted returns the Inverted field if non-nil, zero value otherwise.

### GetInvertedOk

`func (o *PolicyEntry) GetInvertedOk() (*bool, bool)`

GetInvertedOk returns a tuple with the Inverted field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInverted

`func (o *PolicyEntry) SetInverted(v bool)`

SetInverted sets Inverted field to given value.

### HasInverted

`func (o *PolicyEntry) HasInverted() bool`

HasInverted returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


