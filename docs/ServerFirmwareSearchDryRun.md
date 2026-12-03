# ServerFirmwareSearchDryRun

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**BaselineId** | Pointer to **int64** | Baseline to search instead of the one assigned to the server | [optional] 
**CatalogIds** | Pointer to **[]float32** | Catalogs to search instead of a baseline, e.g. a new catalog that no baseline references yet | [optional] 
**IncludeAllVersions** | Pointer to **bool** | Return every matching version instead of only the newest | [optional] [default to true]

## Methods

### NewServerFirmwareSearchDryRun

`func NewServerFirmwareSearchDryRun() *ServerFirmwareSearchDryRun`

NewServerFirmwareSearchDryRun instantiates a new ServerFirmwareSearchDryRun object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewServerFirmwareSearchDryRunWithDefaults

`func NewServerFirmwareSearchDryRunWithDefaults() *ServerFirmwareSearchDryRun`

NewServerFirmwareSearchDryRunWithDefaults instantiates a new ServerFirmwareSearchDryRun object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetBaselineId

`func (o *ServerFirmwareSearchDryRun) GetBaselineId() int64`

GetBaselineId returns the BaselineId field if non-nil, zero value otherwise.

### GetBaselineIdOk

`func (o *ServerFirmwareSearchDryRun) GetBaselineIdOk() (*int64, bool)`

GetBaselineIdOk returns a tuple with the BaselineId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBaselineId

`func (o *ServerFirmwareSearchDryRun) SetBaselineId(v int64)`

SetBaselineId sets BaselineId field to given value.

### HasBaselineId

`func (o *ServerFirmwareSearchDryRun) HasBaselineId() bool`

HasBaselineId returns a boolean if a field has been set.

### GetCatalogIds

`func (o *ServerFirmwareSearchDryRun) GetCatalogIds() []float32`

GetCatalogIds returns the CatalogIds field if non-nil, zero value otherwise.

### GetCatalogIdsOk

`func (o *ServerFirmwareSearchDryRun) GetCatalogIdsOk() (*[]float32, bool)`

GetCatalogIdsOk returns a tuple with the CatalogIds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCatalogIds

`func (o *ServerFirmwareSearchDryRun) SetCatalogIds(v []float32)`

SetCatalogIds sets CatalogIds field to given value.

### HasCatalogIds

`func (o *ServerFirmwareSearchDryRun) HasCatalogIds() bool`

HasCatalogIds returns a boolean if a field has been set.

### GetIncludeAllVersions

`func (o *ServerFirmwareSearchDryRun) GetIncludeAllVersions() bool`

GetIncludeAllVersions returns the IncludeAllVersions field if non-nil, zero value otherwise.

### GetIncludeAllVersionsOk

`func (o *ServerFirmwareSearchDryRun) GetIncludeAllVersionsOk() (*bool, bool)`

GetIncludeAllVersionsOk returns a tuple with the IncludeAllVersions field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIncludeAllVersions

`func (o *ServerFirmwareSearchDryRun) SetIncludeAllVersions(v bool)`

SetIncludeAllVersions sets IncludeAllVersions field to given value.

### HasIncludeAllVersions

`func (o *ServerFirmwareSearchDryRun) HasIncludeAllVersions() bool`

HasIncludeAllVersions returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


