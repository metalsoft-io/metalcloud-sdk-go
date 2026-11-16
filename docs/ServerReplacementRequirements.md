# ServerReplacementRequirements

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**OldServerId** | **int64** | The server being replaced. | 
**ServerTypeId** | Pointer to **NullableInt64** | The server type the instance was ordered with. | [optional] 
**MinRamGbytes** | **float32** | The minimum RAM, in GB. | 
**MinCores** | **int32** | The minimum number of CPU cores. | 
**Architecture** | Pointer to **NullableString** | The CPU architecture, x86_64 or arm64. | [optional] 
**GpuModels** | **map[string]int32** | How many GPUs of each model are needed. | 
**DiskSizesByType** | **map[string][]float32** | The old server disk sizes in GB, largest first, for each disk type. | 
**LocalDisksRequired** | **bool** | Whether the disks are a hard requirement rather than a downgrade warning. | 
**CustomStorageProfile** | Pointer to [**NullableServerInstanceStorageProfile**](ServerInstanceStorageProfile.md) | The custom storage profile. | [optional] 
**MinFibreChannelPorts** | **int32** | The minimum number of Fibre Channel ports. | 
**Links** | [**[]ServerReplacementLinkRequirement**](ServerReplacementLinkRequirement.md) | The network links to reproduce. | 

## Methods

### NewServerReplacementRequirements

`func NewServerReplacementRequirements(oldServerId int64, minRamGbytes float32, minCores int32, gpuModels map[string]int32, diskSizesByType map[string][]float32, localDisksRequired bool, minFibreChannelPorts int32, links []ServerReplacementLinkRequirement, ) *ServerReplacementRequirements`

NewServerReplacementRequirements instantiates a new ServerReplacementRequirements object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewServerReplacementRequirementsWithDefaults

`func NewServerReplacementRequirementsWithDefaults() *ServerReplacementRequirements`

NewServerReplacementRequirementsWithDefaults instantiates a new ServerReplacementRequirements object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetOldServerId

`func (o *ServerReplacementRequirements) GetOldServerId() int64`

GetOldServerId returns the OldServerId field if non-nil, zero value otherwise.

### GetOldServerIdOk

`func (o *ServerReplacementRequirements) GetOldServerIdOk() (*int64, bool)`

GetOldServerIdOk returns a tuple with the OldServerId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOldServerId

`func (o *ServerReplacementRequirements) SetOldServerId(v int64)`

SetOldServerId sets OldServerId field to given value.


### GetServerTypeId

`func (o *ServerReplacementRequirements) GetServerTypeId() int64`

GetServerTypeId returns the ServerTypeId field if non-nil, zero value otherwise.

### GetServerTypeIdOk

`func (o *ServerReplacementRequirements) GetServerTypeIdOk() (*int64, bool)`

GetServerTypeIdOk returns a tuple with the ServerTypeId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetServerTypeId

`func (o *ServerReplacementRequirements) SetServerTypeId(v int64)`

SetServerTypeId sets ServerTypeId field to given value.

### HasServerTypeId

`func (o *ServerReplacementRequirements) HasServerTypeId() bool`

HasServerTypeId returns a boolean if a field has been set.

### SetServerTypeIdNil

`func (o *ServerReplacementRequirements) SetServerTypeIdNil(b bool)`

 SetServerTypeIdNil sets the value for ServerTypeId to be an explicit nil

### UnsetServerTypeId
`func (o *ServerReplacementRequirements) UnsetServerTypeId()`

UnsetServerTypeId ensures that no value is present for ServerTypeId, not even an explicit nil
### GetMinRamGbytes

`func (o *ServerReplacementRequirements) GetMinRamGbytes() float32`

GetMinRamGbytes returns the MinRamGbytes field if non-nil, zero value otherwise.

### GetMinRamGbytesOk

`func (o *ServerReplacementRequirements) GetMinRamGbytesOk() (*float32, bool)`

GetMinRamGbytesOk returns a tuple with the MinRamGbytes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMinRamGbytes

`func (o *ServerReplacementRequirements) SetMinRamGbytes(v float32)`

SetMinRamGbytes sets MinRamGbytes field to given value.


### GetMinCores

`func (o *ServerReplacementRequirements) GetMinCores() int32`

GetMinCores returns the MinCores field if non-nil, zero value otherwise.

### GetMinCoresOk

`func (o *ServerReplacementRequirements) GetMinCoresOk() (*int32, bool)`

GetMinCoresOk returns a tuple with the MinCores field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMinCores

`func (o *ServerReplacementRequirements) SetMinCores(v int32)`

SetMinCores sets MinCores field to given value.


### GetArchitecture

`func (o *ServerReplacementRequirements) GetArchitecture() string`

GetArchitecture returns the Architecture field if non-nil, zero value otherwise.

### GetArchitectureOk

`func (o *ServerReplacementRequirements) GetArchitectureOk() (*string, bool)`

GetArchitectureOk returns a tuple with the Architecture field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetArchitecture

`func (o *ServerReplacementRequirements) SetArchitecture(v string)`

SetArchitecture sets Architecture field to given value.

### HasArchitecture

`func (o *ServerReplacementRequirements) HasArchitecture() bool`

HasArchitecture returns a boolean if a field has been set.

### SetArchitectureNil

`func (o *ServerReplacementRequirements) SetArchitectureNil(b bool)`

 SetArchitectureNil sets the value for Architecture to be an explicit nil

### UnsetArchitecture
`func (o *ServerReplacementRequirements) UnsetArchitecture()`

UnsetArchitecture ensures that no value is present for Architecture, not even an explicit nil
### GetGpuModels

`func (o *ServerReplacementRequirements) GetGpuModels() map[string]int32`

GetGpuModels returns the GpuModels field if non-nil, zero value otherwise.

### GetGpuModelsOk

`func (o *ServerReplacementRequirements) GetGpuModelsOk() (*map[string]int32, bool)`

GetGpuModelsOk returns a tuple with the GpuModels field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGpuModels

`func (o *ServerReplacementRequirements) SetGpuModels(v map[string]int32)`

SetGpuModels sets GpuModels field to given value.


### GetDiskSizesByType

`func (o *ServerReplacementRequirements) GetDiskSizesByType() map[string][]float32`

GetDiskSizesByType returns the DiskSizesByType field if non-nil, zero value otherwise.

### GetDiskSizesByTypeOk

`func (o *ServerReplacementRequirements) GetDiskSizesByTypeOk() (*map[string][]float32, bool)`

GetDiskSizesByTypeOk returns a tuple with the DiskSizesByType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDiskSizesByType

`func (o *ServerReplacementRequirements) SetDiskSizesByType(v map[string][]float32)`

SetDiskSizesByType sets DiskSizesByType field to given value.


### GetLocalDisksRequired

`func (o *ServerReplacementRequirements) GetLocalDisksRequired() bool`

GetLocalDisksRequired returns the LocalDisksRequired field if non-nil, zero value otherwise.

### GetLocalDisksRequiredOk

`func (o *ServerReplacementRequirements) GetLocalDisksRequiredOk() (*bool, bool)`

GetLocalDisksRequiredOk returns a tuple with the LocalDisksRequired field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLocalDisksRequired

`func (o *ServerReplacementRequirements) SetLocalDisksRequired(v bool)`

SetLocalDisksRequired sets LocalDisksRequired field to given value.


### GetCustomStorageProfile

`func (o *ServerReplacementRequirements) GetCustomStorageProfile() ServerInstanceStorageProfile`

GetCustomStorageProfile returns the CustomStorageProfile field if non-nil, zero value otherwise.

### GetCustomStorageProfileOk

`func (o *ServerReplacementRequirements) GetCustomStorageProfileOk() (*ServerInstanceStorageProfile, bool)`

GetCustomStorageProfileOk returns a tuple with the CustomStorageProfile field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCustomStorageProfile

`func (o *ServerReplacementRequirements) SetCustomStorageProfile(v ServerInstanceStorageProfile)`

SetCustomStorageProfile sets CustomStorageProfile field to given value.

### HasCustomStorageProfile

`func (o *ServerReplacementRequirements) HasCustomStorageProfile() bool`

HasCustomStorageProfile returns a boolean if a field has been set.

### SetCustomStorageProfileNil

`func (o *ServerReplacementRequirements) SetCustomStorageProfileNil(b bool)`

 SetCustomStorageProfileNil sets the value for CustomStorageProfile to be an explicit nil

### UnsetCustomStorageProfile
`func (o *ServerReplacementRequirements) UnsetCustomStorageProfile()`

UnsetCustomStorageProfile ensures that no value is present for CustomStorageProfile, not even an explicit nil
### GetMinFibreChannelPorts

`func (o *ServerReplacementRequirements) GetMinFibreChannelPorts() int32`

GetMinFibreChannelPorts returns the MinFibreChannelPorts field if non-nil, zero value otherwise.

### GetMinFibreChannelPortsOk

`func (o *ServerReplacementRequirements) GetMinFibreChannelPortsOk() (*int32, bool)`

GetMinFibreChannelPortsOk returns a tuple with the MinFibreChannelPorts field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMinFibreChannelPorts

`func (o *ServerReplacementRequirements) SetMinFibreChannelPorts(v int32)`

SetMinFibreChannelPorts sets MinFibreChannelPorts field to given value.


### GetLinks

`func (o *ServerReplacementRequirements) GetLinks() []ServerReplacementLinkRequirement`

GetLinks returns the Links field if non-nil, zero value otherwise.

### GetLinksOk

`func (o *ServerReplacementRequirements) GetLinksOk() (*[]ServerReplacementLinkRequirement, bool)`

GetLinksOk returns a tuple with the Links field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLinks

`func (o *ServerReplacementRequirements) SetLinks(v []ServerReplacementLinkRequirement)`

SetLinks sets Links field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


