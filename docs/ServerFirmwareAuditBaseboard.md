# ServerFirmwareAuditBaseboard

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**BaseboardId** | **string** | The GPU baseboard (HGX tray). | 
**ComponentIds** | **[]int64** | The updateable components on it. | 
**ComponentClasses** | **[]string** | The classes of those components. | 

## Methods

### NewServerFirmwareAuditBaseboard

`func NewServerFirmwareAuditBaseboard(baseboardId string, componentIds []int64, componentClasses []string, ) *ServerFirmwareAuditBaseboard`

NewServerFirmwareAuditBaseboard instantiates a new ServerFirmwareAuditBaseboard object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewServerFirmwareAuditBaseboardWithDefaults

`func NewServerFirmwareAuditBaseboardWithDefaults() *ServerFirmwareAuditBaseboard`

NewServerFirmwareAuditBaseboardWithDefaults instantiates a new ServerFirmwareAuditBaseboard object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetBaseboardId

`func (o *ServerFirmwareAuditBaseboard) GetBaseboardId() string`

GetBaseboardId returns the BaseboardId field if non-nil, zero value otherwise.

### GetBaseboardIdOk

`func (o *ServerFirmwareAuditBaseboard) GetBaseboardIdOk() (*string, bool)`

GetBaseboardIdOk returns a tuple with the BaseboardId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBaseboardId

`func (o *ServerFirmwareAuditBaseboard) SetBaseboardId(v string)`

SetBaseboardId sets BaseboardId field to given value.


### GetComponentIds

`func (o *ServerFirmwareAuditBaseboard) GetComponentIds() []int64`

GetComponentIds returns the ComponentIds field if non-nil, zero value otherwise.

### GetComponentIdsOk

`func (o *ServerFirmwareAuditBaseboard) GetComponentIdsOk() (*[]int64, bool)`

GetComponentIdsOk returns a tuple with the ComponentIds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetComponentIds

`func (o *ServerFirmwareAuditBaseboard) SetComponentIds(v []int64)`

SetComponentIds sets ComponentIds field to given value.


### GetComponentClasses

`func (o *ServerFirmwareAuditBaseboard) GetComponentClasses() []string`

GetComponentClasses returns the ComponentClasses field if non-nil, zero value otherwise.

### GetComponentClassesOk

`func (o *ServerFirmwareAuditBaseboard) GetComponentClassesOk() (*[]string, bool)`

GetComponentClassesOk returns a tuple with the ComponentClasses field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetComponentClasses

`func (o *ServerFirmwareAuditBaseboard) SetComponentClasses(v []string)`

SetComponentClasses sets ComponentClasses field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


