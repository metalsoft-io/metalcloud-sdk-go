# OrchestratorConfiguration

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**RemoteWrite** | Pointer to [**RemoteWriteConfiguration**](RemoteWriteConfiguration.md) |  | [optional] 

## Methods

### NewOrchestratorConfiguration

`func NewOrchestratorConfiguration() *OrchestratorConfiguration`

NewOrchestratorConfiguration instantiates a new OrchestratorConfiguration object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewOrchestratorConfigurationWithDefaults

`func NewOrchestratorConfigurationWithDefaults() *OrchestratorConfiguration`

NewOrchestratorConfigurationWithDefaults instantiates a new OrchestratorConfiguration object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetRemoteWrite

`func (o *OrchestratorConfiguration) GetRemoteWrite() RemoteWriteConfiguration`

GetRemoteWrite returns the RemoteWrite field if non-nil, zero value otherwise.

### GetRemoteWriteOk

`func (o *OrchestratorConfiguration) GetRemoteWriteOk() (*RemoteWriteConfiguration, bool)`

GetRemoteWriteOk returns a tuple with the RemoteWrite field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRemoteWrite

`func (o *OrchestratorConfiguration) SetRemoteWrite(v RemoteWriteConfiguration)`

SetRemoteWrite sets RemoteWrite field to given value.

### HasRemoteWrite

`func (o *OrchestratorConfiguration) HasRemoteWrite() bool`

HasRemoteWrite returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


