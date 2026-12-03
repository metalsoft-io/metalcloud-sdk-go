# ServerVariables

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ServerId** | **int64** | The id of the server. | 
**Revision** | **int64** | Revision number | 
**ServerTypeId** | Pointer to **int64** | The id of the server type. | [optional] 
**SiteId** | **int64** | The site id where the server is located. | 
**DatacenterName** | **string** | The name of the datacenter where the server is located. | 
**ServerUUID** | Pointer to **string** | The UUID of the server. | [optional] 
**SerialNumber** | Pointer to **string** | The Serial Number of the server. | [optional] 
**ManagementAddress** | Pointer to **string** | The Management Address of the server. | [optional] 
**RedfishPort** | Pointer to **NullableFloat32** | The port of the Redfish API on the server BMC. When not set, the default HTTPS port is used. | [optional] 
**Username** | Pointer to **string** | The username to use. | [optional] 
**IpmiVersion** | Pointer to **string** | The ipmi version of the server. | [optional] 
**RamGbytes** | Pointer to **float32** | The RAM GB of the server. | [optional] 
**ProcessorCount** | Pointer to **float32** | The processor count of the server. | [optional] 
**ProcessorCoreMhz** | Pointer to **float32** | The processor core Mhz of the server. | [optional] 
**ProcessorCoreCount** | Pointer to **float32** | The processor core count of the server. | [optional] 
**ProcessorName** | Pointer to **string** | The processor name of the server. | [optional] 
**ProcessorCpuMark** | Pointer to **float32** | The processor cpu mark of the server. | [optional] 
**ProcessorThreads** | Pointer to **float32** | The processor threads of the server. | [optional] 
**DiskCount** | Pointer to **float32** | The disk count of the server. | [optional] 
**MgmtSnmpPort** | Pointer to **float32** | The management snmp port of the server. | [optional] 
**BmcMacAddress** | Pointer to **string** | The MAC address of the server. | [optional] 
**BdkDebug** | **float32** | The BDK debug flag. | 
**ServerMetricsMetadata** | Pointer to [**map[string][]ServerMetricsInfo**](array.md) | The metrics metadata of the server. | [optional] 
**InstanceCustomInfo** | Pointer to **map[string]interface{}** | The instance custom info of the server. | [optional] 
**CustomInfo** | Pointer to **map[string]interface{}** | The custom info of the server. | [optional] 
**DpuInfo** | Pointer to [**[]ServerDPUInfo**](ServerDPUInfo.md) | DPU information. Only present if the server has a DPU installed. | [optional] 
**Vendor** | Pointer to **string** | The vendor of the server. | [optional] 
**VendorSkuId** | Pointer to **string** | The vendor sku id of the server. | [optional] 
**Model** | Pointer to **string** | The model of the server. | [optional] 
**VncPort** | Pointer to **float32** | The VNC port of the server. | [optional] 
**IsBasicCampusEndpoint** | Pointer to **float32** | Flag to indicate if the server is basic campus endpoint. | [optional] 
**ServerCleanupPolicyId** | Pointer to **NullableInt64** | The cleanup policy id of the server. | [optional] 
**CurrentFirmwareBaselineId** | Pointer to **NullableInt64** | The last applied firmware baseline id on the server. | [optional] 
**TargetFirmwareBaselineId** | Pointer to **NullableInt64** | The target firmware baseline id on the server. | [optional] 
**FirmwareBaselineComplianceStatus** | Pointer to **string** | Whether the server firmware meets the minimum versions of its configured baseline. Judged only against the baseline — independent of whether the configuration has drifted. | [optional] 
**DriftDetectionSyncStatus** | Pointer to **string** | Whether the server configuration still matches the accepted snapshot. Set out_of_sync when an unplanned change is detected, in_sync when a planned change completes or the target is synced. Says nothing about baseline compliance — see firmwareBaselineComplianceStatus. | [optional] 
**DriftDetectionTargetSnapshotId** | Pointer to **string** | The OID of the git snapshot accepted as the drift-detection target. | [optional] 
**FirmwareBackupEnabled** | Pointer to **bool** | Whether firmware backup is enabled for this server. Combined with the site policy: the backup runs only when both allow it. Disabling it also stops drift detection. Defaults to true. | [optional] [default to true]
**FirmwareDriftDetectionEnabled** | Pointer to **bool** | Whether drift detection is enabled for this server. Gates both checks: the configuration drift alert (this snapshot against the previous one) and the firmware baseline check (installed versions against the baseline minimums). Combined with the site policy: a check runs only when both allow it. Requires firmwareBackupEnabled. Defaults to true. | [optional] [default to true]
**RegistrationProfileId** | Pointer to **int64** | The registration profile id of the server. | [optional] 
**RequiresReRegister** | **float32** | Flag to indicate if the server required re-registration. | 
**ServerSupportsSol** | Pointer to **float32** | Flag to indicate if the supports SOL. | [optional] 
**ServerSupportsVirtualMedia** | Pointer to **float32** | Flag to indicate if the supports Virtual Media. | [optional] 
**ServerSupportsOobProvisioning** | Pointer to **float32** | Flag to indicate if the supports OOB provisioning. | [optional] 
**ServerIsProduction** | Pointer to **float32** | Flag to indicate if the server was added as a production (brownfield) server. | [optional] 
**BootingCustomIsoInProgress** | Pointer to **float32** | Flag to indicate if the server is booting a custom iso. | [optional] 
**BiosInfo** | Pointer to [**ServerBiosInfo**](ServerBiosInfo.md) | The bios info of the server. | [optional] 
**VendorInfo** | Pointer to [**ServerVendorInfo**](ServerVendorInfo.md) | The vendor info of the server. | [optional] 
**RegistrationResult** | Pointer to [**ServerRegistrationResult**](ServerRegistrationResult.md) | The registration result of the server. | [optional] 
**ServerClass** | **string** | The class of the server. | 
**ServerStatus** | **string** | The status of the server. | 
**ServerComments** | Pointer to **NullableString** | The comments of the server. | [optional] 
**ServerCapacityMbps** | Pointer to **float32** | The capacity mbps of the server. | [optional] 
**ServerDiskWipe** | Pointer to **float32** | Flag to indicate if the disks need to be wiped. | [optional] 
**RequiresManualCleaning** | Pointer to **float32** | Flag to indicate if the server requires manual cleaning. | [optional] 
**ServerDiskCount** | Pointer to **float32** | The number of disks of the server. | [optional] 
**AdministrationState** | **string** | The administration state of the server. | 
**ServerDhcpStatus** | **string** | The DHCP status of the server. | 
**GpuCount** | Pointer to **float32** | The GPU count of the server. | [optional] 
**GpuInfo** | Pointer to [**[]ServerGpuInfo**](ServerGpuInfo.md) | The GPU info of the server. | [optional] 
**Submodel** | Pointer to **string** | The submodel of the server. | [optional] 
**SupportsFcProvisioning** | **float32** | Flag to indicate if the server supports FC provisioning. | 
**BootLastUpdateTimestamp** | Pointer to **string** | The last boot update timestamp of the server. | [optional] 
**RegisteredTimestamp** | Pointer to **string** | The registration timestamp of the server. | [optional] 
**ServerCreatedTimestamp** | **string** | The creation timestamp of the server. | 
**PowerStatus** | **string** | The power status of the server. | 
**PowerStatusLastUpdateTimestamp** | **string** | The last power update timestamp of the server. | 
**ServerAllocationTimestamp** | Pointer to **string** | The timestamp when the server was allocated. | [optional] 
**JobInfo** | Pointer to [**JobInfo**](JobInfo.md) |  | [optional] 
**ManagementAddressClaim** | Pointer to [**NullableManagementAddressClaimState**](ManagementAddressClaimState.md) | State of the claim that books the management address; null when the address is not claim-backed. Filled by the list and get endpoints; read only. | [optional] 
**ChassisRackId** | Pointer to **int64** | The chassis rack id of the server. | [optional] 
**RackName** | Pointer to **string** | The chassis rack name of the server. | [optional] 
**RackPositionUpperUnit** | Pointer to **string** | The chassis rack upper unit position of the server. | [optional] 
**RackPositionLowerUnit** | Pointer to **string** | The chassis rack lower unit position of the server. | [optional] 
**InventoryId** | Pointer to **string** | The inventory id of the server. | [optional] 
**IpmiCredentialsNeedUpdate** | Pointer to **float32** | Flag to indicate if the server needs an update of the IPMI credentials. | [optional] 
**Interfaces** | Pointer to [**[]ServerInterface**](ServerInterface.md) | The interfaces of the server. | [optional] 
**Disks** | Pointer to [**[]ServerDisk**](ServerDisk.md) | The disks of the server. | [optional] 
**StorageControllers** | Pointer to [**[]ServerStorageController**](ServerStorageController.md) | The storage controllers of the server. | [optional] 
**Tags** | Pointer to **[]string** | Tags for the Server. | [optional] 
**ResourcePoolId** | Pointer to **NullableInt64** | Resource Pool ID | [optional] 
**AllocationInfo** | Pointer to [**ServerAllocationInfo**](ServerAllocationInfo.md) | The server instance. | [optional] 
**ExtensionInfo** | Pointer to [**ExtensionExecutionInfo**](ExtensionExecutionInfo.md) | The extension execution info of the server. | [optional] 
**HealthState** | Pointer to **string** | The health state of the server. | [optional] 
**HealthDetails** | Pointer to **[]string** | The health details of the server. | [optional] 
**HealthLastCheckedTimestamp** | Pointer to **string** | The timestamp of the last successful health check. | [optional] 
**HealthMonitoringEnabled** | Pointer to **bool** | Whether health monitoring is enabled for this server. Combined with the site policy: the server is polled only when both allow it. Defaults to true. | [optional] [default to true]
**FirmwareScheduledUpgradesEnabled** | Pointer to **bool** | Whether scheduled firmware upgrades are enabled for this server. Combined with the site policy: the server is upgraded automatically only when both allow it. Defaults to true. | [optional] [default to true]
**PasswordEncrypted** | Pointer to **string** | The ipmi password encrypted. | [optional] 
**MgmtSnmpPasswordEncrypted** | Pointer to **string** | The management SNMP password encrypted. | [optional] 
**VncPasswordEncrypted** | Pointer to **string** | The VNC password encrypted. | [optional] 

## Methods

### NewServerVariables

`func NewServerVariables(serverId int64, revision int64, siteId int64, datacenterName string, bdkDebug float32, requiresReRegister float32, serverClass string, serverStatus string, administrationState string, serverDhcpStatus string, supportsFcProvisioning float32, serverCreatedTimestamp string, powerStatus string, powerStatusLastUpdateTimestamp string, ) *ServerVariables`

NewServerVariables instantiates a new ServerVariables object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewServerVariablesWithDefaults

`func NewServerVariablesWithDefaults() *ServerVariables`

NewServerVariablesWithDefaults instantiates a new ServerVariables object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetServerId

`func (o *ServerVariables) GetServerId() int64`

GetServerId returns the ServerId field if non-nil, zero value otherwise.

### GetServerIdOk

`func (o *ServerVariables) GetServerIdOk() (*int64, bool)`

GetServerIdOk returns a tuple with the ServerId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetServerId

`func (o *ServerVariables) SetServerId(v int64)`

SetServerId sets ServerId field to given value.


### GetRevision

`func (o *ServerVariables) GetRevision() int64`

GetRevision returns the Revision field if non-nil, zero value otherwise.

### GetRevisionOk

`func (o *ServerVariables) GetRevisionOk() (*int64, bool)`

GetRevisionOk returns a tuple with the Revision field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRevision

`func (o *ServerVariables) SetRevision(v int64)`

SetRevision sets Revision field to given value.


### GetServerTypeId

`func (o *ServerVariables) GetServerTypeId() int64`

GetServerTypeId returns the ServerTypeId field if non-nil, zero value otherwise.

### GetServerTypeIdOk

`func (o *ServerVariables) GetServerTypeIdOk() (*int64, bool)`

GetServerTypeIdOk returns a tuple with the ServerTypeId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetServerTypeId

`func (o *ServerVariables) SetServerTypeId(v int64)`

SetServerTypeId sets ServerTypeId field to given value.

### HasServerTypeId

`func (o *ServerVariables) HasServerTypeId() bool`

HasServerTypeId returns a boolean if a field has been set.

### GetSiteId

`func (o *ServerVariables) GetSiteId() int64`

GetSiteId returns the SiteId field if non-nil, zero value otherwise.

### GetSiteIdOk

`func (o *ServerVariables) GetSiteIdOk() (*int64, bool)`

GetSiteIdOk returns a tuple with the SiteId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSiteId

`func (o *ServerVariables) SetSiteId(v int64)`

SetSiteId sets SiteId field to given value.


### GetDatacenterName

`func (o *ServerVariables) GetDatacenterName() string`

GetDatacenterName returns the DatacenterName field if non-nil, zero value otherwise.

### GetDatacenterNameOk

`func (o *ServerVariables) GetDatacenterNameOk() (*string, bool)`

GetDatacenterNameOk returns a tuple with the DatacenterName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDatacenterName

`func (o *ServerVariables) SetDatacenterName(v string)`

SetDatacenterName sets DatacenterName field to given value.


### GetServerUUID

`func (o *ServerVariables) GetServerUUID() string`

GetServerUUID returns the ServerUUID field if non-nil, zero value otherwise.

### GetServerUUIDOk

`func (o *ServerVariables) GetServerUUIDOk() (*string, bool)`

GetServerUUIDOk returns a tuple with the ServerUUID field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetServerUUID

`func (o *ServerVariables) SetServerUUID(v string)`

SetServerUUID sets ServerUUID field to given value.

### HasServerUUID

`func (o *ServerVariables) HasServerUUID() bool`

HasServerUUID returns a boolean if a field has been set.

### GetSerialNumber

`func (o *ServerVariables) GetSerialNumber() string`

GetSerialNumber returns the SerialNumber field if non-nil, zero value otherwise.

### GetSerialNumberOk

`func (o *ServerVariables) GetSerialNumberOk() (*string, bool)`

GetSerialNumberOk returns a tuple with the SerialNumber field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSerialNumber

`func (o *ServerVariables) SetSerialNumber(v string)`

SetSerialNumber sets SerialNumber field to given value.

### HasSerialNumber

`func (o *ServerVariables) HasSerialNumber() bool`

HasSerialNumber returns a boolean if a field has been set.

### GetManagementAddress

`func (o *ServerVariables) GetManagementAddress() string`

GetManagementAddress returns the ManagementAddress field if non-nil, zero value otherwise.

### GetManagementAddressOk

`func (o *ServerVariables) GetManagementAddressOk() (*string, bool)`

GetManagementAddressOk returns a tuple with the ManagementAddress field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetManagementAddress

`func (o *ServerVariables) SetManagementAddress(v string)`

SetManagementAddress sets ManagementAddress field to given value.

### HasManagementAddress

`func (o *ServerVariables) HasManagementAddress() bool`

HasManagementAddress returns a boolean if a field has been set.

### GetRedfishPort

`func (o *ServerVariables) GetRedfishPort() float32`

GetRedfishPort returns the RedfishPort field if non-nil, zero value otherwise.

### GetRedfishPortOk

`func (o *ServerVariables) GetRedfishPortOk() (*float32, bool)`

GetRedfishPortOk returns a tuple with the RedfishPort field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRedfishPort

`func (o *ServerVariables) SetRedfishPort(v float32)`

SetRedfishPort sets RedfishPort field to given value.

### HasRedfishPort

`func (o *ServerVariables) HasRedfishPort() bool`

HasRedfishPort returns a boolean if a field has been set.

### SetRedfishPortNil

`func (o *ServerVariables) SetRedfishPortNil(b bool)`

 SetRedfishPortNil sets the value for RedfishPort to be an explicit nil

### UnsetRedfishPort
`func (o *ServerVariables) UnsetRedfishPort()`

UnsetRedfishPort ensures that no value is present for RedfishPort, not even an explicit nil
### GetUsername

`func (o *ServerVariables) GetUsername() string`

GetUsername returns the Username field if non-nil, zero value otherwise.

### GetUsernameOk

`func (o *ServerVariables) GetUsernameOk() (*string, bool)`

GetUsernameOk returns a tuple with the Username field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUsername

`func (o *ServerVariables) SetUsername(v string)`

SetUsername sets Username field to given value.

### HasUsername

`func (o *ServerVariables) HasUsername() bool`

HasUsername returns a boolean if a field has been set.

### GetIpmiVersion

`func (o *ServerVariables) GetIpmiVersion() string`

GetIpmiVersion returns the IpmiVersion field if non-nil, zero value otherwise.

### GetIpmiVersionOk

`func (o *ServerVariables) GetIpmiVersionOk() (*string, bool)`

GetIpmiVersionOk returns a tuple with the IpmiVersion field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIpmiVersion

`func (o *ServerVariables) SetIpmiVersion(v string)`

SetIpmiVersion sets IpmiVersion field to given value.

### HasIpmiVersion

`func (o *ServerVariables) HasIpmiVersion() bool`

HasIpmiVersion returns a boolean if a field has been set.

### GetRamGbytes

`func (o *ServerVariables) GetRamGbytes() float32`

GetRamGbytes returns the RamGbytes field if non-nil, zero value otherwise.

### GetRamGbytesOk

`func (o *ServerVariables) GetRamGbytesOk() (*float32, bool)`

GetRamGbytesOk returns a tuple with the RamGbytes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRamGbytes

`func (o *ServerVariables) SetRamGbytes(v float32)`

SetRamGbytes sets RamGbytes field to given value.

### HasRamGbytes

`func (o *ServerVariables) HasRamGbytes() bool`

HasRamGbytes returns a boolean if a field has been set.

### GetProcessorCount

`func (o *ServerVariables) GetProcessorCount() float32`

GetProcessorCount returns the ProcessorCount field if non-nil, zero value otherwise.

### GetProcessorCountOk

`func (o *ServerVariables) GetProcessorCountOk() (*float32, bool)`

GetProcessorCountOk returns a tuple with the ProcessorCount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProcessorCount

`func (o *ServerVariables) SetProcessorCount(v float32)`

SetProcessorCount sets ProcessorCount field to given value.

### HasProcessorCount

`func (o *ServerVariables) HasProcessorCount() bool`

HasProcessorCount returns a boolean if a field has been set.

### GetProcessorCoreMhz

`func (o *ServerVariables) GetProcessorCoreMhz() float32`

GetProcessorCoreMhz returns the ProcessorCoreMhz field if non-nil, zero value otherwise.

### GetProcessorCoreMhzOk

`func (o *ServerVariables) GetProcessorCoreMhzOk() (*float32, bool)`

GetProcessorCoreMhzOk returns a tuple with the ProcessorCoreMhz field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProcessorCoreMhz

`func (o *ServerVariables) SetProcessorCoreMhz(v float32)`

SetProcessorCoreMhz sets ProcessorCoreMhz field to given value.

### HasProcessorCoreMhz

`func (o *ServerVariables) HasProcessorCoreMhz() bool`

HasProcessorCoreMhz returns a boolean if a field has been set.

### GetProcessorCoreCount

`func (o *ServerVariables) GetProcessorCoreCount() float32`

GetProcessorCoreCount returns the ProcessorCoreCount field if non-nil, zero value otherwise.

### GetProcessorCoreCountOk

`func (o *ServerVariables) GetProcessorCoreCountOk() (*float32, bool)`

GetProcessorCoreCountOk returns a tuple with the ProcessorCoreCount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProcessorCoreCount

`func (o *ServerVariables) SetProcessorCoreCount(v float32)`

SetProcessorCoreCount sets ProcessorCoreCount field to given value.

### HasProcessorCoreCount

`func (o *ServerVariables) HasProcessorCoreCount() bool`

HasProcessorCoreCount returns a boolean if a field has been set.

### GetProcessorName

`func (o *ServerVariables) GetProcessorName() string`

GetProcessorName returns the ProcessorName field if non-nil, zero value otherwise.

### GetProcessorNameOk

`func (o *ServerVariables) GetProcessorNameOk() (*string, bool)`

GetProcessorNameOk returns a tuple with the ProcessorName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProcessorName

`func (o *ServerVariables) SetProcessorName(v string)`

SetProcessorName sets ProcessorName field to given value.

### HasProcessorName

`func (o *ServerVariables) HasProcessorName() bool`

HasProcessorName returns a boolean if a field has been set.

### GetProcessorCpuMark

`func (o *ServerVariables) GetProcessorCpuMark() float32`

GetProcessorCpuMark returns the ProcessorCpuMark field if non-nil, zero value otherwise.

### GetProcessorCpuMarkOk

`func (o *ServerVariables) GetProcessorCpuMarkOk() (*float32, bool)`

GetProcessorCpuMarkOk returns a tuple with the ProcessorCpuMark field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProcessorCpuMark

`func (o *ServerVariables) SetProcessorCpuMark(v float32)`

SetProcessorCpuMark sets ProcessorCpuMark field to given value.

### HasProcessorCpuMark

`func (o *ServerVariables) HasProcessorCpuMark() bool`

HasProcessorCpuMark returns a boolean if a field has been set.

### GetProcessorThreads

`func (o *ServerVariables) GetProcessorThreads() float32`

GetProcessorThreads returns the ProcessorThreads field if non-nil, zero value otherwise.

### GetProcessorThreadsOk

`func (o *ServerVariables) GetProcessorThreadsOk() (*float32, bool)`

GetProcessorThreadsOk returns a tuple with the ProcessorThreads field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProcessorThreads

`func (o *ServerVariables) SetProcessorThreads(v float32)`

SetProcessorThreads sets ProcessorThreads field to given value.

### HasProcessorThreads

`func (o *ServerVariables) HasProcessorThreads() bool`

HasProcessorThreads returns a boolean if a field has been set.

### GetDiskCount

`func (o *ServerVariables) GetDiskCount() float32`

GetDiskCount returns the DiskCount field if non-nil, zero value otherwise.

### GetDiskCountOk

`func (o *ServerVariables) GetDiskCountOk() (*float32, bool)`

GetDiskCountOk returns a tuple with the DiskCount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDiskCount

`func (o *ServerVariables) SetDiskCount(v float32)`

SetDiskCount sets DiskCount field to given value.

### HasDiskCount

`func (o *ServerVariables) HasDiskCount() bool`

HasDiskCount returns a boolean if a field has been set.

### GetMgmtSnmpPort

`func (o *ServerVariables) GetMgmtSnmpPort() float32`

GetMgmtSnmpPort returns the MgmtSnmpPort field if non-nil, zero value otherwise.

### GetMgmtSnmpPortOk

`func (o *ServerVariables) GetMgmtSnmpPortOk() (*float32, bool)`

GetMgmtSnmpPortOk returns a tuple with the MgmtSnmpPort field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMgmtSnmpPort

`func (o *ServerVariables) SetMgmtSnmpPort(v float32)`

SetMgmtSnmpPort sets MgmtSnmpPort field to given value.

### HasMgmtSnmpPort

`func (o *ServerVariables) HasMgmtSnmpPort() bool`

HasMgmtSnmpPort returns a boolean if a field has been set.

### GetBmcMacAddress

`func (o *ServerVariables) GetBmcMacAddress() string`

GetBmcMacAddress returns the BmcMacAddress field if non-nil, zero value otherwise.

### GetBmcMacAddressOk

`func (o *ServerVariables) GetBmcMacAddressOk() (*string, bool)`

GetBmcMacAddressOk returns a tuple with the BmcMacAddress field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBmcMacAddress

`func (o *ServerVariables) SetBmcMacAddress(v string)`

SetBmcMacAddress sets BmcMacAddress field to given value.

### HasBmcMacAddress

`func (o *ServerVariables) HasBmcMacAddress() bool`

HasBmcMacAddress returns a boolean if a field has been set.

### GetBdkDebug

`func (o *ServerVariables) GetBdkDebug() float32`

GetBdkDebug returns the BdkDebug field if non-nil, zero value otherwise.

### GetBdkDebugOk

`func (o *ServerVariables) GetBdkDebugOk() (*float32, bool)`

GetBdkDebugOk returns a tuple with the BdkDebug field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBdkDebug

`func (o *ServerVariables) SetBdkDebug(v float32)`

SetBdkDebug sets BdkDebug field to given value.


### GetServerMetricsMetadata

`func (o *ServerVariables) GetServerMetricsMetadata() map[string][]ServerMetricsInfo`

GetServerMetricsMetadata returns the ServerMetricsMetadata field if non-nil, zero value otherwise.

### GetServerMetricsMetadataOk

`func (o *ServerVariables) GetServerMetricsMetadataOk() (*map[string][]ServerMetricsInfo, bool)`

GetServerMetricsMetadataOk returns a tuple with the ServerMetricsMetadata field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetServerMetricsMetadata

`func (o *ServerVariables) SetServerMetricsMetadata(v map[string][]ServerMetricsInfo)`

SetServerMetricsMetadata sets ServerMetricsMetadata field to given value.

### HasServerMetricsMetadata

`func (o *ServerVariables) HasServerMetricsMetadata() bool`

HasServerMetricsMetadata returns a boolean if a field has been set.

### GetInstanceCustomInfo

`func (o *ServerVariables) GetInstanceCustomInfo() map[string]interface{}`

GetInstanceCustomInfo returns the InstanceCustomInfo field if non-nil, zero value otherwise.

### GetInstanceCustomInfoOk

`func (o *ServerVariables) GetInstanceCustomInfoOk() (*map[string]interface{}, bool)`

GetInstanceCustomInfoOk returns a tuple with the InstanceCustomInfo field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInstanceCustomInfo

`func (o *ServerVariables) SetInstanceCustomInfo(v map[string]interface{})`

SetInstanceCustomInfo sets InstanceCustomInfo field to given value.

### HasInstanceCustomInfo

`func (o *ServerVariables) HasInstanceCustomInfo() bool`

HasInstanceCustomInfo returns a boolean if a field has been set.

### GetCustomInfo

`func (o *ServerVariables) GetCustomInfo() map[string]interface{}`

GetCustomInfo returns the CustomInfo field if non-nil, zero value otherwise.

### GetCustomInfoOk

`func (o *ServerVariables) GetCustomInfoOk() (*map[string]interface{}, bool)`

GetCustomInfoOk returns a tuple with the CustomInfo field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCustomInfo

`func (o *ServerVariables) SetCustomInfo(v map[string]interface{})`

SetCustomInfo sets CustomInfo field to given value.

### HasCustomInfo

`func (o *ServerVariables) HasCustomInfo() bool`

HasCustomInfo returns a boolean if a field has been set.

### GetDpuInfo

`func (o *ServerVariables) GetDpuInfo() []ServerDPUInfo`

GetDpuInfo returns the DpuInfo field if non-nil, zero value otherwise.

### GetDpuInfoOk

`func (o *ServerVariables) GetDpuInfoOk() (*[]ServerDPUInfo, bool)`

GetDpuInfoOk returns a tuple with the DpuInfo field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDpuInfo

`func (o *ServerVariables) SetDpuInfo(v []ServerDPUInfo)`

SetDpuInfo sets DpuInfo field to given value.

### HasDpuInfo

`func (o *ServerVariables) HasDpuInfo() bool`

HasDpuInfo returns a boolean if a field has been set.

### GetVendor

`func (o *ServerVariables) GetVendor() string`

GetVendor returns the Vendor field if non-nil, zero value otherwise.

### GetVendorOk

`func (o *ServerVariables) GetVendorOk() (*string, bool)`

GetVendorOk returns a tuple with the Vendor field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVendor

`func (o *ServerVariables) SetVendor(v string)`

SetVendor sets Vendor field to given value.

### HasVendor

`func (o *ServerVariables) HasVendor() bool`

HasVendor returns a boolean if a field has been set.

### GetVendorSkuId

`func (o *ServerVariables) GetVendorSkuId() string`

GetVendorSkuId returns the VendorSkuId field if non-nil, zero value otherwise.

### GetVendorSkuIdOk

`func (o *ServerVariables) GetVendorSkuIdOk() (*string, bool)`

GetVendorSkuIdOk returns a tuple with the VendorSkuId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVendorSkuId

`func (o *ServerVariables) SetVendorSkuId(v string)`

SetVendorSkuId sets VendorSkuId field to given value.

### HasVendorSkuId

`func (o *ServerVariables) HasVendorSkuId() bool`

HasVendorSkuId returns a boolean if a field has been set.

### GetModel

`func (o *ServerVariables) GetModel() string`

GetModel returns the Model field if non-nil, zero value otherwise.

### GetModelOk

`func (o *ServerVariables) GetModelOk() (*string, bool)`

GetModelOk returns a tuple with the Model field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetModel

`func (o *ServerVariables) SetModel(v string)`

SetModel sets Model field to given value.

### HasModel

`func (o *ServerVariables) HasModel() bool`

HasModel returns a boolean if a field has been set.

### GetVncPort

`func (o *ServerVariables) GetVncPort() float32`

GetVncPort returns the VncPort field if non-nil, zero value otherwise.

### GetVncPortOk

`func (o *ServerVariables) GetVncPortOk() (*float32, bool)`

GetVncPortOk returns a tuple with the VncPort field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVncPort

`func (o *ServerVariables) SetVncPort(v float32)`

SetVncPort sets VncPort field to given value.

### HasVncPort

`func (o *ServerVariables) HasVncPort() bool`

HasVncPort returns a boolean if a field has been set.

### GetIsBasicCampusEndpoint

`func (o *ServerVariables) GetIsBasicCampusEndpoint() float32`

GetIsBasicCampusEndpoint returns the IsBasicCampusEndpoint field if non-nil, zero value otherwise.

### GetIsBasicCampusEndpointOk

`func (o *ServerVariables) GetIsBasicCampusEndpointOk() (*float32, bool)`

GetIsBasicCampusEndpointOk returns a tuple with the IsBasicCampusEndpoint field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsBasicCampusEndpoint

`func (o *ServerVariables) SetIsBasicCampusEndpoint(v float32)`

SetIsBasicCampusEndpoint sets IsBasicCampusEndpoint field to given value.

### HasIsBasicCampusEndpoint

`func (o *ServerVariables) HasIsBasicCampusEndpoint() bool`

HasIsBasicCampusEndpoint returns a boolean if a field has been set.

### GetServerCleanupPolicyId

`func (o *ServerVariables) GetServerCleanupPolicyId() int64`

GetServerCleanupPolicyId returns the ServerCleanupPolicyId field if non-nil, zero value otherwise.

### GetServerCleanupPolicyIdOk

`func (o *ServerVariables) GetServerCleanupPolicyIdOk() (*int64, bool)`

GetServerCleanupPolicyIdOk returns a tuple with the ServerCleanupPolicyId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetServerCleanupPolicyId

`func (o *ServerVariables) SetServerCleanupPolicyId(v int64)`

SetServerCleanupPolicyId sets ServerCleanupPolicyId field to given value.

### HasServerCleanupPolicyId

`func (o *ServerVariables) HasServerCleanupPolicyId() bool`

HasServerCleanupPolicyId returns a boolean if a field has been set.

### SetServerCleanupPolicyIdNil

`func (o *ServerVariables) SetServerCleanupPolicyIdNil(b bool)`

 SetServerCleanupPolicyIdNil sets the value for ServerCleanupPolicyId to be an explicit nil

### UnsetServerCleanupPolicyId
`func (o *ServerVariables) UnsetServerCleanupPolicyId()`

UnsetServerCleanupPolicyId ensures that no value is present for ServerCleanupPolicyId, not even an explicit nil
### GetCurrentFirmwareBaselineId

`func (o *ServerVariables) GetCurrentFirmwareBaselineId() int64`

GetCurrentFirmwareBaselineId returns the CurrentFirmwareBaselineId field if non-nil, zero value otherwise.

### GetCurrentFirmwareBaselineIdOk

`func (o *ServerVariables) GetCurrentFirmwareBaselineIdOk() (*int64, bool)`

GetCurrentFirmwareBaselineIdOk returns a tuple with the CurrentFirmwareBaselineId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCurrentFirmwareBaselineId

`func (o *ServerVariables) SetCurrentFirmwareBaselineId(v int64)`

SetCurrentFirmwareBaselineId sets CurrentFirmwareBaselineId field to given value.

### HasCurrentFirmwareBaselineId

`func (o *ServerVariables) HasCurrentFirmwareBaselineId() bool`

HasCurrentFirmwareBaselineId returns a boolean if a field has been set.

### SetCurrentFirmwareBaselineIdNil

`func (o *ServerVariables) SetCurrentFirmwareBaselineIdNil(b bool)`

 SetCurrentFirmwareBaselineIdNil sets the value for CurrentFirmwareBaselineId to be an explicit nil

### UnsetCurrentFirmwareBaselineId
`func (o *ServerVariables) UnsetCurrentFirmwareBaselineId()`

UnsetCurrentFirmwareBaselineId ensures that no value is present for CurrentFirmwareBaselineId, not even an explicit nil
### GetTargetFirmwareBaselineId

`func (o *ServerVariables) GetTargetFirmwareBaselineId() int64`

GetTargetFirmwareBaselineId returns the TargetFirmwareBaselineId field if non-nil, zero value otherwise.

### GetTargetFirmwareBaselineIdOk

`func (o *ServerVariables) GetTargetFirmwareBaselineIdOk() (*int64, bool)`

GetTargetFirmwareBaselineIdOk returns a tuple with the TargetFirmwareBaselineId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTargetFirmwareBaselineId

`func (o *ServerVariables) SetTargetFirmwareBaselineId(v int64)`

SetTargetFirmwareBaselineId sets TargetFirmwareBaselineId field to given value.

### HasTargetFirmwareBaselineId

`func (o *ServerVariables) HasTargetFirmwareBaselineId() bool`

HasTargetFirmwareBaselineId returns a boolean if a field has been set.

### SetTargetFirmwareBaselineIdNil

`func (o *ServerVariables) SetTargetFirmwareBaselineIdNil(b bool)`

 SetTargetFirmwareBaselineIdNil sets the value for TargetFirmwareBaselineId to be an explicit nil

### UnsetTargetFirmwareBaselineId
`func (o *ServerVariables) UnsetTargetFirmwareBaselineId()`

UnsetTargetFirmwareBaselineId ensures that no value is present for TargetFirmwareBaselineId, not even an explicit nil
### GetFirmwareBaselineComplianceStatus

`func (o *ServerVariables) GetFirmwareBaselineComplianceStatus() string`

GetFirmwareBaselineComplianceStatus returns the FirmwareBaselineComplianceStatus field if non-nil, zero value otherwise.

### GetFirmwareBaselineComplianceStatusOk

`func (o *ServerVariables) GetFirmwareBaselineComplianceStatusOk() (*string, bool)`

GetFirmwareBaselineComplianceStatusOk returns a tuple with the FirmwareBaselineComplianceStatus field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFirmwareBaselineComplianceStatus

`func (o *ServerVariables) SetFirmwareBaselineComplianceStatus(v string)`

SetFirmwareBaselineComplianceStatus sets FirmwareBaselineComplianceStatus field to given value.

### HasFirmwareBaselineComplianceStatus

`func (o *ServerVariables) HasFirmwareBaselineComplianceStatus() bool`

HasFirmwareBaselineComplianceStatus returns a boolean if a field has been set.

### GetDriftDetectionSyncStatus

`func (o *ServerVariables) GetDriftDetectionSyncStatus() string`

GetDriftDetectionSyncStatus returns the DriftDetectionSyncStatus field if non-nil, zero value otherwise.

### GetDriftDetectionSyncStatusOk

`func (o *ServerVariables) GetDriftDetectionSyncStatusOk() (*string, bool)`

GetDriftDetectionSyncStatusOk returns a tuple with the DriftDetectionSyncStatus field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDriftDetectionSyncStatus

`func (o *ServerVariables) SetDriftDetectionSyncStatus(v string)`

SetDriftDetectionSyncStatus sets DriftDetectionSyncStatus field to given value.

### HasDriftDetectionSyncStatus

`func (o *ServerVariables) HasDriftDetectionSyncStatus() bool`

HasDriftDetectionSyncStatus returns a boolean if a field has been set.

### GetDriftDetectionTargetSnapshotId

`func (o *ServerVariables) GetDriftDetectionTargetSnapshotId() string`

GetDriftDetectionTargetSnapshotId returns the DriftDetectionTargetSnapshotId field if non-nil, zero value otherwise.

### GetDriftDetectionTargetSnapshotIdOk

`func (o *ServerVariables) GetDriftDetectionTargetSnapshotIdOk() (*string, bool)`

GetDriftDetectionTargetSnapshotIdOk returns a tuple with the DriftDetectionTargetSnapshotId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDriftDetectionTargetSnapshotId

`func (o *ServerVariables) SetDriftDetectionTargetSnapshotId(v string)`

SetDriftDetectionTargetSnapshotId sets DriftDetectionTargetSnapshotId field to given value.

### HasDriftDetectionTargetSnapshotId

`func (o *ServerVariables) HasDriftDetectionTargetSnapshotId() bool`

HasDriftDetectionTargetSnapshotId returns a boolean if a field has been set.

### GetFirmwareBackupEnabled

`func (o *ServerVariables) GetFirmwareBackupEnabled() bool`

GetFirmwareBackupEnabled returns the FirmwareBackupEnabled field if non-nil, zero value otherwise.

### GetFirmwareBackupEnabledOk

`func (o *ServerVariables) GetFirmwareBackupEnabledOk() (*bool, bool)`

GetFirmwareBackupEnabledOk returns a tuple with the FirmwareBackupEnabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFirmwareBackupEnabled

`func (o *ServerVariables) SetFirmwareBackupEnabled(v bool)`

SetFirmwareBackupEnabled sets FirmwareBackupEnabled field to given value.

### HasFirmwareBackupEnabled

`func (o *ServerVariables) HasFirmwareBackupEnabled() bool`

HasFirmwareBackupEnabled returns a boolean if a field has been set.

### GetFirmwareDriftDetectionEnabled

`func (o *ServerVariables) GetFirmwareDriftDetectionEnabled() bool`

GetFirmwareDriftDetectionEnabled returns the FirmwareDriftDetectionEnabled field if non-nil, zero value otherwise.

### GetFirmwareDriftDetectionEnabledOk

`func (o *ServerVariables) GetFirmwareDriftDetectionEnabledOk() (*bool, bool)`

GetFirmwareDriftDetectionEnabledOk returns a tuple with the FirmwareDriftDetectionEnabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFirmwareDriftDetectionEnabled

`func (o *ServerVariables) SetFirmwareDriftDetectionEnabled(v bool)`

SetFirmwareDriftDetectionEnabled sets FirmwareDriftDetectionEnabled field to given value.

### HasFirmwareDriftDetectionEnabled

`func (o *ServerVariables) HasFirmwareDriftDetectionEnabled() bool`

HasFirmwareDriftDetectionEnabled returns a boolean if a field has been set.

### GetRegistrationProfileId

`func (o *ServerVariables) GetRegistrationProfileId() int64`

GetRegistrationProfileId returns the RegistrationProfileId field if non-nil, zero value otherwise.

### GetRegistrationProfileIdOk

`func (o *ServerVariables) GetRegistrationProfileIdOk() (*int64, bool)`

GetRegistrationProfileIdOk returns a tuple with the RegistrationProfileId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRegistrationProfileId

`func (o *ServerVariables) SetRegistrationProfileId(v int64)`

SetRegistrationProfileId sets RegistrationProfileId field to given value.

### HasRegistrationProfileId

`func (o *ServerVariables) HasRegistrationProfileId() bool`

HasRegistrationProfileId returns a boolean if a field has been set.

### GetRequiresReRegister

`func (o *ServerVariables) GetRequiresReRegister() float32`

GetRequiresReRegister returns the RequiresReRegister field if non-nil, zero value otherwise.

### GetRequiresReRegisterOk

`func (o *ServerVariables) GetRequiresReRegisterOk() (*float32, bool)`

GetRequiresReRegisterOk returns a tuple with the RequiresReRegister field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRequiresReRegister

`func (o *ServerVariables) SetRequiresReRegister(v float32)`

SetRequiresReRegister sets RequiresReRegister field to given value.


### GetServerSupportsSol

`func (o *ServerVariables) GetServerSupportsSol() float32`

GetServerSupportsSol returns the ServerSupportsSol field if non-nil, zero value otherwise.

### GetServerSupportsSolOk

`func (o *ServerVariables) GetServerSupportsSolOk() (*float32, bool)`

GetServerSupportsSolOk returns a tuple with the ServerSupportsSol field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetServerSupportsSol

`func (o *ServerVariables) SetServerSupportsSol(v float32)`

SetServerSupportsSol sets ServerSupportsSol field to given value.

### HasServerSupportsSol

`func (o *ServerVariables) HasServerSupportsSol() bool`

HasServerSupportsSol returns a boolean if a field has been set.

### GetServerSupportsVirtualMedia

`func (o *ServerVariables) GetServerSupportsVirtualMedia() float32`

GetServerSupportsVirtualMedia returns the ServerSupportsVirtualMedia field if non-nil, zero value otherwise.

### GetServerSupportsVirtualMediaOk

`func (o *ServerVariables) GetServerSupportsVirtualMediaOk() (*float32, bool)`

GetServerSupportsVirtualMediaOk returns a tuple with the ServerSupportsVirtualMedia field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetServerSupportsVirtualMedia

`func (o *ServerVariables) SetServerSupportsVirtualMedia(v float32)`

SetServerSupportsVirtualMedia sets ServerSupportsVirtualMedia field to given value.

### HasServerSupportsVirtualMedia

`func (o *ServerVariables) HasServerSupportsVirtualMedia() bool`

HasServerSupportsVirtualMedia returns a boolean if a field has been set.

### GetServerSupportsOobProvisioning

`func (o *ServerVariables) GetServerSupportsOobProvisioning() float32`

GetServerSupportsOobProvisioning returns the ServerSupportsOobProvisioning field if non-nil, zero value otherwise.

### GetServerSupportsOobProvisioningOk

`func (o *ServerVariables) GetServerSupportsOobProvisioningOk() (*float32, bool)`

GetServerSupportsOobProvisioningOk returns a tuple with the ServerSupportsOobProvisioning field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetServerSupportsOobProvisioning

`func (o *ServerVariables) SetServerSupportsOobProvisioning(v float32)`

SetServerSupportsOobProvisioning sets ServerSupportsOobProvisioning field to given value.

### HasServerSupportsOobProvisioning

`func (o *ServerVariables) HasServerSupportsOobProvisioning() bool`

HasServerSupportsOobProvisioning returns a boolean if a field has been set.

### GetServerIsProduction

`func (o *ServerVariables) GetServerIsProduction() float32`

GetServerIsProduction returns the ServerIsProduction field if non-nil, zero value otherwise.

### GetServerIsProductionOk

`func (o *ServerVariables) GetServerIsProductionOk() (*float32, bool)`

GetServerIsProductionOk returns a tuple with the ServerIsProduction field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetServerIsProduction

`func (o *ServerVariables) SetServerIsProduction(v float32)`

SetServerIsProduction sets ServerIsProduction field to given value.

### HasServerIsProduction

`func (o *ServerVariables) HasServerIsProduction() bool`

HasServerIsProduction returns a boolean if a field has been set.

### GetBootingCustomIsoInProgress

`func (o *ServerVariables) GetBootingCustomIsoInProgress() float32`

GetBootingCustomIsoInProgress returns the BootingCustomIsoInProgress field if non-nil, zero value otherwise.

### GetBootingCustomIsoInProgressOk

`func (o *ServerVariables) GetBootingCustomIsoInProgressOk() (*float32, bool)`

GetBootingCustomIsoInProgressOk returns a tuple with the BootingCustomIsoInProgress field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBootingCustomIsoInProgress

`func (o *ServerVariables) SetBootingCustomIsoInProgress(v float32)`

SetBootingCustomIsoInProgress sets BootingCustomIsoInProgress field to given value.

### HasBootingCustomIsoInProgress

`func (o *ServerVariables) HasBootingCustomIsoInProgress() bool`

HasBootingCustomIsoInProgress returns a boolean if a field has been set.

### GetBiosInfo

`func (o *ServerVariables) GetBiosInfo() ServerBiosInfo`

GetBiosInfo returns the BiosInfo field if non-nil, zero value otherwise.

### GetBiosInfoOk

`func (o *ServerVariables) GetBiosInfoOk() (*ServerBiosInfo, bool)`

GetBiosInfoOk returns a tuple with the BiosInfo field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBiosInfo

`func (o *ServerVariables) SetBiosInfo(v ServerBiosInfo)`

SetBiosInfo sets BiosInfo field to given value.

### HasBiosInfo

`func (o *ServerVariables) HasBiosInfo() bool`

HasBiosInfo returns a boolean if a field has been set.

### GetVendorInfo

`func (o *ServerVariables) GetVendorInfo() ServerVendorInfo`

GetVendorInfo returns the VendorInfo field if non-nil, zero value otherwise.

### GetVendorInfoOk

`func (o *ServerVariables) GetVendorInfoOk() (*ServerVendorInfo, bool)`

GetVendorInfoOk returns a tuple with the VendorInfo field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVendorInfo

`func (o *ServerVariables) SetVendorInfo(v ServerVendorInfo)`

SetVendorInfo sets VendorInfo field to given value.

### HasVendorInfo

`func (o *ServerVariables) HasVendorInfo() bool`

HasVendorInfo returns a boolean if a field has been set.

### GetRegistrationResult

`func (o *ServerVariables) GetRegistrationResult() ServerRegistrationResult`

GetRegistrationResult returns the RegistrationResult field if non-nil, zero value otherwise.

### GetRegistrationResultOk

`func (o *ServerVariables) GetRegistrationResultOk() (*ServerRegistrationResult, bool)`

GetRegistrationResultOk returns a tuple with the RegistrationResult field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRegistrationResult

`func (o *ServerVariables) SetRegistrationResult(v ServerRegistrationResult)`

SetRegistrationResult sets RegistrationResult field to given value.

### HasRegistrationResult

`func (o *ServerVariables) HasRegistrationResult() bool`

HasRegistrationResult returns a boolean if a field has been set.

### GetServerClass

`func (o *ServerVariables) GetServerClass() string`

GetServerClass returns the ServerClass field if non-nil, zero value otherwise.

### GetServerClassOk

`func (o *ServerVariables) GetServerClassOk() (*string, bool)`

GetServerClassOk returns a tuple with the ServerClass field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetServerClass

`func (o *ServerVariables) SetServerClass(v string)`

SetServerClass sets ServerClass field to given value.


### GetServerStatus

`func (o *ServerVariables) GetServerStatus() string`

GetServerStatus returns the ServerStatus field if non-nil, zero value otherwise.

### GetServerStatusOk

`func (o *ServerVariables) GetServerStatusOk() (*string, bool)`

GetServerStatusOk returns a tuple with the ServerStatus field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetServerStatus

`func (o *ServerVariables) SetServerStatus(v string)`

SetServerStatus sets ServerStatus field to given value.


### GetServerComments

`func (o *ServerVariables) GetServerComments() string`

GetServerComments returns the ServerComments field if non-nil, zero value otherwise.

### GetServerCommentsOk

`func (o *ServerVariables) GetServerCommentsOk() (*string, bool)`

GetServerCommentsOk returns a tuple with the ServerComments field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetServerComments

`func (o *ServerVariables) SetServerComments(v string)`

SetServerComments sets ServerComments field to given value.

### HasServerComments

`func (o *ServerVariables) HasServerComments() bool`

HasServerComments returns a boolean if a field has been set.

### SetServerCommentsNil

`func (o *ServerVariables) SetServerCommentsNil(b bool)`

 SetServerCommentsNil sets the value for ServerComments to be an explicit nil

### UnsetServerComments
`func (o *ServerVariables) UnsetServerComments()`

UnsetServerComments ensures that no value is present for ServerComments, not even an explicit nil
### GetServerCapacityMbps

`func (o *ServerVariables) GetServerCapacityMbps() float32`

GetServerCapacityMbps returns the ServerCapacityMbps field if non-nil, zero value otherwise.

### GetServerCapacityMbpsOk

`func (o *ServerVariables) GetServerCapacityMbpsOk() (*float32, bool)`

GetServerCapacityMbpsOk returns a tuple with the ServerCapacityMbps field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetServerCapacityMbps

`func (o *ServerVariables) SetServerCapacityMbps(v float32)`

SetServerCapacityMbps sets ServerCapacityMbps field to given value.

### HasServerCapacityMbps

`func (o *ServerVariables) HasServerCapacityMbps() bool`

HasServerCapacityMbps returns a boolean if a field has been set.

### GetServerDiskWipe

`func (o *ServerVariables) GetServerDiskWipe() float32`

GetServerDiskWipe returns the ServerDiskWipe field if non-nil, zero value otherwise.

### GetServerDiskWipeOk

`func (o *ServerVariables) GetServerDiskWipeOk() (*float32, bool)`

GetServerDiskWipeOk returns a tuple with the ServerDiskWipe field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetServerDiskWipe

`func (o *ServerVariables) SetServerDiskWipe(v float32)`

SetServerDiskWipe sets ServerDiskWipe field to given value.

### HasServerDiskWipe

`func (o *ServerVariables) HasServerDiskWipe() bool`

HasServerDiskWipe returns a boolean if a field has been set.

### GetRequiresManualCleaning

`func (o *ServerVariables) GetRequiresManualCleaning() float32`

GetRequiresManualCleaning returns the RequiresManualCleaning field if non-nil, zero value otherwise.

### GetRequiresManualCleaningOk

`func (o *ServerVariables) GetRequiresManualCleaningOk() (*float32, bool)`

GetRequiresManualCleaningOk returns a tuple with the RequiresManualCleaning field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRequiresManualCleaning

`func (o *ServerVariables) SetRequiresManualCleaning(v float32)`

SetRequiresManualCleaning sets RequiresManualCleaning field to given value.

### HasRequiresManualCleaning

`func (o *ServerVariables) HasRequiresManualCleaning() bool`

HasRequiresManualCleaning returns a boolean if a field has been set.

### GetServerDiskCount

`func (o *ServerVariables) GetServerDiskCount() float32`

GetServerDiskCount returns the ServerDiskCount field if non-nil, zero value otherwise.

### GetServerDiskCountOk

`func (o *ServerVariables) GetServerDiskCountOk() (*float32, bool)`

GetServerDiskCountOk returns a tuple with the ServerDiskCount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetServerDiskCount

`func (o *ServerVariables) SetServerDiskCount(v float32)`

SetServerDiskCount sets ServerDiskCount field to given value.

### HasServerDiskCount

`func (o *ServerVariables) HasServerDiskCount() bool`

HasServerDiskCount returns a boolean if a field has been set.

### GetAdministrationState

`func (o *ServerVariables) GetAdministrationState() string`

GetAdministrationState returns the AdministrationState field if non-nil, zero value otherwise.

### GetAdministrationStateOk

`func (o *ServerVariables) GetAdministrationStateOk() (*string, bool)`

GetAdministrationStateOk returns a tuple with the AdministrationState field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAdministrationState

`func (o *ServerVariables) SetAdministrationState(v string)`

SetAdministrationState sets AdministrationState field to given value.


### GetServerDhcpStatus

`func (o *ServerVariables) GetServerDhcpStatus() string`

GetServerDhcpStatus returns the ServerDhcpStatus field if non-nil, zero value otherwise.

### GetServerDhcpStatusOk

`func (o *ServerVariables) GetServerDhcpStatusOk() (*string, bool)`

GetServerDhcpStatusOk returns a tuple with the ServerDhcpStatus field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetServerDhcpStatus

`func (o *ServerVariables) SetServerDhcpStatus(v string)`

SetServerDhcpStatus sets ServerDhcpStatus field to given value.


### GetGpuCount

`func (o *ServerVariables) GetGpuCount() float32`

GetGpuCount returns the GpuCount field if non-nil, zero value otherwise.

### GetGpuCountOk

`func (o *ServerVariables) GetGpuCountOk() (*float32, bool)`

GetGpuCountOk returns a tuple with the GpuCount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGpuCount

`func (o *ServerVariables) SetGpuCount(v float32)`

SetGpuCount sets GpuCount field to given value.

### HasGpuCount

`func (o *ServerVariables) HasGpuCount() bool`

HasGpuCount returns a boolean if a field has been set.

### GetGpuInfo

`func (o *ServerVariables) GetGpuInfo() []ServerGpuInfo`

GetGpuInfo returns the GpuInfo field if non-nil, zero value otherwise.

### GetGpuInfoOk

`func (o *ServerVariables) GetGpuInfoOk() (*[]ServerGpuInfo, bool)`

GetGpuInfoOk returns a tuple with the GpuInfo field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGpuInfo

`func (o *ServerVariables) SetGpuInfo(v []ServerGpuInfo)`

SetGpuInfo sets GpuInfo field to given value.

### HasGpuInfo

`func (o *ServerVariables) HasGpuInfo() bool`

HasGpuInfo returns a boolean if a field has been set.

### GetSubmodel

`func (o *ServerVariables) GetSubmodel() string`

GetSubmodel returns the Submodel field if non-nil, zero value otherwise.

### GetSubmodelOk

`func (o *ServerVariables) GetSubmodelOk() (*string, bool)`

GetSubmodelOk returns a tuple with the Submodel field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSubmodel

`func (o *ServerVariables) SetSubmodel(v string)`

SetSubmodel sets Submodel field to given value.

### HasSubmodel

`func (o *ServerVariables) HasSubmodel() bool`

HasSubmodel returns a boolean if a field has been set.

### GetSupportsFcProvisioning

`func (o *ServerVariables) GetSupportsFcProvisioning() float32`

GetSupportsFcProvisioning returns the SupportsFcProvisioning field if non-nil, zero value otherwise.

### GetSupportsFcProvisioningOk

`func (o *ServerVariables) GetSupportsFcProvisioningOk() (*float32, bool)`

GetSupportsFcProvisioningOk returns a tuple with the SupportsFcProvisioning field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSupportsFcProvisioning

`func (o *ServerVariables) SetSupportsFcProvisioning(v float32)`

SetSupportsFcProvisioning sets SupportsFcProvisioning field to given value.


### GetBootLastUpdateTimestamp

`func (o *ServerVariables) GetBootLastUpdateTimestamp() string`

GetBootLastUpdateTimestamp returns the BootLastUpdateTimestamp field if non-nil, zero value otherwise.

### GetBootLastUpdateTimestampOk

`func (o *ServerVariables) GetBootLastUpdateTimestampOk() (*string, bool)`

GetBootLastUpdateTimestampOk returns a tuple with the BootLastUpdateTimestamp field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBootLastUpdateTimestamp

`func (o *ServerVariables) SetBootLastUpdateTimestamp(v string)`

SetBootLastUpdateTimestamp sets BootLastUpdateTimestamp field to given value.

### HasBootLastUpdateTimestamp

`func (o *ServerVariables) HasBootLastUpdateTimestamp() bool`

HasBootLastUpdateTimestamp returns a boolean if a field has been set.

### GetRegisteredTimestamp

`func (o *ServerVariables) GetRegisteredTimestamp() string`

GetRegisteredTimestamp returns the RegisteredTimestamp field if non-nil, zero value otherwise.

### GetRegisteredTimestampOk

`func (o *ServerVariables) GetRegisteredTimestampOk() (*string, bool)`

GetRegisteredTimestampOk returns a tuple with the RegisteredTimestamp field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRegisteredTimestamp

`func (o *ServerVariables) SetRegisteredTimestamp(v string)`

SetRegisteredTimestamp sets RegisteredTimestamp field to given value.

### HasRegisteredTimestamp

`func (o *ServerVariables) HasRegisteredTimestamp() bool`

HasRegisteredTimestamp returns a boolean if a field has been set.

### GetServerCreatedTimestamp

`func (o *ServerVariables) GetServerCreatedTimestamp() string`

GetServerCreatedTimestamp returns the ServerCreatedTimestamp field if non-nil, zero value otherwise.

### GetServerCreatedTimestampOk

`func (o *ServerVariables) GetServerCreatedTimestampOk() (*string, bool)`

GetServerCreatedTimestampOk returns a tuple with the ServerCreatedTimestamp field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetServerCreatedTimestamp

`func (o *ServerVariables) SetServerCreatedTimestamp(v string)`

SetServerCreatedTimestamp sets ServerCreatedTimestamp field to given value.


### GetPowerStatus

`func (o *ServerVariables) GetPowerStatus() string`

GetPowerStatus returns the PowerStatus field if non-nil, zero value otherwise.

### GetPowerStatusOk

`func (o *ServerVariables) GetPowerStatusOk() (*string, bool)`

GetPowerStatusOk returns a tuple with the PowerStatus field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPowerStatus

`func (o *ServerVariables) SetPowerStatus(v string)`

SetPowerStatus sets PowerStatus field to given value.


### GetPowerStatusLastUpdateTimestamp

`func (o *ServerVariables) GetPowerStatusLastUpdateTimestamp() string`

GetPowerStatusLastUpdateTimestamp returns the PowerStatusLastUpdateTimestamp field if non-nil, zero value otherwise.

### GetPowerStatusLastUpdateTimestampOk

`func (o *ServerVariables) GetPowerStatusLastUpdateTimestampOk() (*string, bool)`

GetPowerStatusLastUpdateTimestampOk returns a tuple with the PowerStatusLastUpdateTimestamp field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPowerStatusLastUpdateTimestamp

`func (o *ServerVariables) SetPowerStatusLastUpdateTimestamp(v string)`

SetPowerStatusLastUpdateTimestamp sets PowerStatusLastUpdateTimestamp field to given value.


### GetServerAllocationTimestamp

`func (o *ServerVariables) GetServerAllocationTimestamp() string`

GetServerAllocationTimestamp returns the ServerAllocationTimestamp field if non-nil, zero value otherwise.

### GetServerAllocationTimestampOk

`func (o *ServerVariables) GetServerAllocationTimestampOk() (*string, bool)`

GetServerAllocationTimestampOk returns a tuple with the ServerAllocationTimestamp field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetServerAllocationTimestamp

`func (o *ServerVariables) SetServerAllocationTimestamp(v string)`

SetServerAllocationTimestamp sets ServerAllocationTimestamp field to given value.

### HasServerAllocationTimestamp

`func (o *ServerVariables) HasServerAllocationTimestamp() bool`

HasServerAllocationTimestamp returns a boolean if a field has been set.

### GetJobInfo

`func (o *ServerVariables) GetJobInfo() JobInfo`

GetJobInfo returns the JobInfo field if non-nil, zero value otherwise.

### GetJobInfoOk

`func (o *ServerVariables) GetJobInfoOk() (*JobInfo, bool)`

GetJobInfoOk returns a tuple with the JobInfo field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetJobInfo

`func (o *ServerVariables) SetJobInfo(v JobInfo)`

SetJobInfo sets JobInfo field to given value.

### HasJobInfo

`func (o *ServerVariables) HasJobInfo() bool`

HasJobInfo returns a boolean if a field has been set.

### GetManagementAddressClaim

`func (o *ServerVariables) GetManagementAddressClaim() ManagementAddressClaimState`

GetManagementAddressClaim returns the ManagementAddressClaim field if non-nil, zero value otherwise.

### GetManagementAddressClaimOk

`func (o *ServerVariables) GetManagementAddressClaimOk() (*ManagementAddressClaimState, bool)`

GetManagementAddressClaimOk returns a tuple with the ManagementAddressClaim field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetManagementAddressClaim

`func (o *ServerVariables) SetManagementAddressClaim(v ManagementAddressClaimState)`

SetManagementAddressClaim sets ManagementAddressClaim field to given value.

### HasManagementAddressClaim

`func (o *ServerVariables) HasManagementAddressClaim() bool`

HasManagementAddressClaim returns a boolean if a field has been set.

### SetManagementAddressClaimNil

`func (o *ServerVariables) SetManagementAddressClaimNil(b bool)`

 SetManagementAddressClaimNil sets the value for ManagementAddressClaim to be an explicit nil

### UnsetManagementAddressClaim
`func (o *ServerVariables) UnsetManagementAddressClaim()`

UnsetManagementAddressClaim ensures that no value is present for ManagementAddressClaim, not even an explicit nil
### GetChassisRackId

`func (o *ServerVariables) GetChassisRackId() int64`

GetChassisRackId returns the ChassisRackId field if non-nil, zero value otherwise.

### GetChassisRackIdOk

`func (o *ServerVariables) GetChassisRackIdOk() (*int64, bool)`

GetChassisRackIdOk returns a tuple with the ChassisRackId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetChassisRackId

`func (o *ServerVariables) SetChassisRackId(v int64)`

SetChassisRackId sets ChassisRackId field to given value.

### HasChassisRackId

`func (o *ServerVariables) HasChassisRackId() bool`

HasChassisRackId returns a boolean if a field has been set.

### GetRackName

`func (o *ServerVariables) GetRackName() string`

GetRackName returns the RackName field if non-nil, zero value otherwise.

### GetRackNameOk

`func (o *ServerVariables) GetRackNameOk() (*string, bool)`

GetRackNameOk returns a tuple with the RackName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRackName

`func (o *ServerVariables) SetRackName(v string)`

SetRackName sets RackName field to given value.

### HasRackName

`func (o *ServerVariables) HasRackName() bool`

HasRackName returns a boolean if a field has been set.

### GetRackPositionUpperUnit

`func (o *ServerVariables) GetRackPositionUpperUnit() string`

GetRackPositionUpperUnit returns the RackPositionUpperUnit field if non-nil, zero value otherwise.

### GetRackPositionUpperUnitOk

`func (o *ServerVariables) GetRackPositionUpperUnitOk() (*string, bool)`

GetRackPositionUpperUnitOk returns a tuple with the RackPositionUpperUnit field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRackPositionUpperUnit

`func (o *ServerVariables) SetRackPositionUpperUnit(v string)`

SetRackPositionUpperUnit sets RackPositionUpperUnit field to given value.

### HasRackPositionUpperUnit

`func (o *ServerVariables) HasRackPositionUpperUnit() bool`

HasRackPositionUpperUnit returns a boolean if a field has been set.

### GetRackPositionLowerUnit

`func (o *ServerVariables) GetRackPositionLowerUnit() string`

GetRackPositionLowerUnit returns the RackPositionLowerUnit field if non-nil, zero value otherwise.

### GetRackPositionLowerUnitOk

`func (o *ServerVariables) GetRackPositionLowerUnitOk() (*string, bool)`

GetRackPositionLowerUnitOk returns a tuple with the RackPositionLowerUnit field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRackPositionLowerUnit

`func (o *ServerVariables) SetRackPositionLowerUnit(v string)`

SetRackPositionLowerUnit sets RackPositionLowerUnit field to given value.

### HasRackPositionLowerUnit

`func (o *ServerVariables) HasRackPositionLowerUnit() bool`

HasRackPositionLowerUnit returns a boolean if a field has been set.

### GetInventoryId

`func (o *ServerVariables) GetInventoryId() string`

GetInventoryId returns the InventoryId field if non-nil, zero value otherwise.

### GetInventoryIdOk

`func (o *ServerVariables) GetInventoryIdOk() (*string, bool)`

GetInventoryIdOk returns a tuple with the InventoryId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInventoryId

`func (o *ServerVariables) SetInventoryId(v string)`

SetInventoryId sets InventoryId field to given value.

### HasInventoryId

`func (o *ServerVariables) HasInventoryId() bool`

HasInventoryId returns a boolean if a field has been set.

### GetIpmiCredentialsNeedUpdate

`func (o *ServerVariables) GetIpmiCredentialsNeedUpdate() float32`

GetIpmiCredentialsNeedUpdate returns the IpmiCredentialsNeedUpdate field if non-nil, zero value otherwise.

### GetIpmiCredentialsNeedUpdateOk

`func (o *ServerVariables) GetIpmiCredentialsNeedUpdateOk() (*float32, bool)`

GetIpmiCredentialsNeedUpdateOk returns a tuple with the IpmiCredentialsNeedUpdate field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIpmiCredentialsNeedUpdate

`func (o *ServerVariables) SetIpmiCredentialsNeedUpdate(v float32)`

SetIpmiCredentialsNeedUpdate sets IpmiCredentialsNeedUpdate field to given value.

### HasIpmiCredentialsNeedUpdate

`func (o *ServerVariables) HasIpmiCredentialsNeedUpdate() bool`

HasIpmiCredentialsNeedUpdate returns a boolean if a field has been set.

### GetInterfaces

`func (o *ServerVariables) GetInterfaces() []ServerInterface`

GetInterfaces returns the Interfaces field if non-nil, zero value otherwise.

### GetInterfacesOk

`func (o *ServerVariables) GetInterfacesOk() (*[]ServerInterface, bool)`

GetInterfacesOk returns a tuple with the Interfaces field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInterfaces

`func (o *ServerVariables) SetInterfaces(v []ServerInterface)`

SetInterfaces sets Interfaces field to given value.

### HasInterfaces

`func (o *ServerVariables) HasInterfaces() bool`

HasInterfaces returns a boolean if a field has been set.

### GetDisks

`func (o *ServerVariables) GetDisks() []ServerDisk`

GetDisks returns the Disks field if non-nil, zero value otherwise.

### GetDisksOk

`func (o *ServerVariables) GetDisksOk() (*[]ServerDisk, bool)`

GetDisksOk returns a tuple with the Disks field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDisks

`func (o *ServerVariables) SetDisks(v []ServerDisk)`

SetDisks sets Disks field to given value.

### HasDisks

`func (o *ServerVariables) HasDisks() bool`

HasDisks returns a boolean if a field has been set.

### GetStorageControllers

`func (o *ServerVariables) GetStorageControllers() []ServerStorageController`

GetStorageControllers returns the StorageControllers field if non-nil, zero value otherwise.

### GetStorageControllersOk

`func (o *ServerVariables) GetStorageControllersOk() (*[]ServerStorageController, bool)`

GetStorageControllersOk returns a tuple with the StorageControllers field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStorageControllers

`func (o *ServerVariables) SetStorageControllers(v []ServerStorageController)`

SetStorageControllers sets StorageControllers field to given value.

### HasStorageControllers

`func (o *ServerVariables) HasStorageControllers() bool`

HasStorageControllers returns a boolean if a field has been set.

### GetTags

`func (o *ServerVariables) GetTags() []string`

GetTags returns the Tags field if non-nil, zero value otherwise.

### GetTagsOk

`func (o *ServerVariables) GetTagsOk() (*[]string, bool)`

GetTagsOk returns a tuple with the Tags field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTags

`func (o *ServerVariables) SetTags(v []string)`

SetTags sets Tags field to given value.

### HasTags

`func (o *ServerVariables) HasTags() bool`

HasTags returns a boolean if a field has been set.

### GetResourcePoolId

`func (o *ServerVariables) GetResourcePoolId() int64`

GetResourcePoolId returns the ResourcePoolId field if non-nil, zero value otherwise.

### GetResourcePoolIdOk

`func (o *ServerVariables) GetResourcePoolIdOk() (*int64, bool)`

GetResourcePoolIdOk returns a tuple with the ResourcePoolId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetResourcePoolId

`func (o *ServerVariables) SetResourcePoolId(v int64)`

SetResourcePoolId sets ResourcePoolId field to given value.

### HasResourcePoolId

`func (o *ServerVariables) HasResourcePoolId() bool`

HasResourcePoolId returns a boolean if a field has been set.

### SetResourcePoolIdNil

`func (o *ServerVariables) SetResourcePoolIdNil(b bool)`

 SetResourcePoolIdNil sets the value for ResourcePoolId to be an explicit nil

### UnsetResourcePoolId
`func (o *ServerVariables) UnsetResourcePoolId()`

UnsetResourcePoolId ensures that no value is present for ResourcePoolId, not even an explicit nil
### GetAllocationInfo

`func (o *ServerVariables) GetAllocationInfo() ServerAllocationInfo`

GetAllocationInfo returns the AllocationInfo field if non-nil, zero value otherwise.

### GetAllocationInfoOk

`func (o *ServerVariables) GetAllocationInfoOk() (*ServerAllocationInfo, bool)`

GetAllocationInfoOk returns a tuple with the AllocationInfo field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAllocationInfo

`func (o *ServerVariables) SetAllocationInfo(v ServerAllocationInfo)`

SetAllocationInfo sets AllocationInfo field to given value.

### HasAllocationInfo

`func (o *ServerVariables) HasAllocationInfo() bool`

HasAllocationInfo returns a boolean if a field has been set.

### GetExtensionInfo

`func (o *ServerVariables) GetExtensionInfo() ExtensionExecutionInfo`

GetExtensionInfo returns the ExtensionInfo field if non-nil, zero value otherwise.

### GetExtensionInfoOk

`func (o *ServerVariables) GetExtensionInfoOk() (*ExtensionExecutionInfo, bool)`

GetExtensionInfoOk returns a tuple with the ExtensionInfo field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExtensionInfo

`func (o *ServerVariables) SetExtensionInfo(v ExtensionExecutionInfo)`

SetExtensionInfo sets ExtensionInfo field to given value.

### HasExtensionInfo

`func (o *ServerVariables) HasExtensionInfo() bool`

HasExtensionInfo returns a boolean if a field has been set.

### GetHealthState

`func (o *ServerVariables) GetHealthState() string`

GetHealthState returns the HealthState field if non-nil, zero value otherwise.

### GetHealthStateOk

`func (o *ServerVariables) GetHealthStateOk() (*string, bool)`

GetHealthStateOk returns a tuple with the HealthState field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHealthState

`func (o *ServerVariables) SetHealthState(v string)`

SetHealthState sets HealthState field to given value.

### HasHealthState

`func (o *ServerVariables) HasHealthState() bool`

HasHealthState returns a boolean if a field has been set.

### GetHealthDetails

`func (o *ServerVariables) GetHealthDetails() []string`

GetHealthDetails returns the HealthDetails field if non-nil, zero value otherwise.

### GetHealthDetailsOk

`func (o *ServerVariables) GetHealthDetailsOk() (*[]string, bool)`

GetHealthDetailsOk returns a tuple with the HealthDetails field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHealthDetails

`func (o *ServerVariables) SetHealthDetails(v []string)`

SetHealthDetails sets HealthDetails field to given value.

### HasHealthDetails

`func (o *ServerVariables) HasHealthDetails() bool`

HasHealthDetails returns a boolean if a field has been set.

### GetHealthLastCheckedTimestamp

`func (o *ServerVariables) GetHealthLastCheckedTimestamp() string`

GetHealthLastCheckedTimestamp returns the HealthLastCheckedTimestamp field if non-nil, zero value otherwise.

### GetHealthLastCheckedTimestampOk

`func (o *ServerVariables) GetHealthLastCheckedTimestampOk() (*string, bool)`

GetHealthLastCheckedTimestampOk returns a tuple with the HealthLastCheckedTimestamp field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHealthLastCheckedTimestamp

`func (o *ServerVariables) SetHealthLastCheckedTimestamp(v string)`

SetHealthLastCheckedTimestamp sets HealthLastCheckedTimestamp field to given value.

### HasHealthLastCheckedTimestamp

`func (o *ServerVariables) HasHealthLastCheckedTimestamp() bool`

HasHealthLastCheckedTimestamp returns a boolean if a field has been set.

### GetHealthMonitoringEnabled

`func (o *ServerVariables) GetHealthMonitoringEnabled() bool`

GetHealthMonitoringEnabled returns the HealthMonitoringEnabled field if non-nil, zero value otherwise.

### GetHealthMonitoringEnabledOk

`func (o *ServerVariables) GetHealthMonitoringEnabledOk() (*bool, bool)`

GetHealthMonitoringEnabledOk returns a tuple with the HealthMonitoringEnabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHealthMonitoringEnabled

`func (o *ServerVariables) SetHealthMonitoringEnabled(v bool)`

SetHealthMonitoringEnabled sets HealthMonitoringEnabled field to given value.

### HasHealthMonitoringEnabled

`func (o *ServerVariables) HasHealthMonitoringEnabled() bool`

HasHealthMonitoringEnabled returns a boolean if a field has been set.

### GetFirmwareScheduledUpgradesEnabled

`func (o *ServerVariables) GetFirmwareScheduledUpgradesEnabled() bool`

GetFirmwareScheduledUpgradesEnabled returns the FirmwareScheduledUpgradesEnabled field if non-nil, zero value otherwise.

### GetFirmwareScheduledUpgradesEnabledOk

`func (o *ServerVariables) GetFirmwareScheduledUpgradesEnabledOk() (*bool, bool)`

GetFirmwareScheduledUpgradesEnabledOk returns a tuple with the FirmwareScheduledUpgradesEnabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFirmwareScheduledUpgradesEnabled

`func (o *ServerVariables) SetFirmwareScheduledUpgradesEnabled(v bool)`

SetFirmwareScheduledUpgradesEnabled sets FirmwareScheduledUpgradesEnabled field to given value.

### HasFirmwareScheduledUpgradesEnabled

`func (o *ServerVariables) HasFirmwareScheduledUpgradesEnabled() bool`

HasFirmwareScheduledUpgradesEnabled returns a boolean if a field has been set.

### GetPasswordEncrypted

`func (o *ServerVariables) GetPasswordEncrypted() string`

GetPasswordEncrypted returns the PasswordEncrypted field if non-nil, zero value otherwise.

### GetPasswordEncryptedOk

`func (o *ServerVariables) GetPasswordEncryptedOk() (*string, bool)`

GetPasswordEncryptedOk returns a tuple with the PasswordEncrypted field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPasswordEncrypted

`func (o *ServerVariables) SetPasswordEncrypted(v string)`

SetPasswordEncrypted sets PasswordEncrypted field to given value.

### HasPasswordEncrypted

`func (o *ServerVariables) HasPasswordEncrypted() bool`

HasPasswordEncrypted returns a boolean if a field has been set.

### GetMgmtSnmpPasswordEncrypted

`func (o *ServerVariables) GetMgmtSnmpPasswordEncrypted() string`

GetMgmtSnmpPasswordEncrypted returns the MgmtSnmpPasswordEncrypted field if non-nil, zero value otherwise.

### GetMgmtSnmpPasswordEncryptedOk

`func (o *ServerVariables) GetMgmtSnmpPasswordEncryptedOk() (*string, bool)`

GetMgmtSnmpPasswordEncryptedOk returns a tuple with the MgmtSnmpPasswordEncrypted field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMgmtSnmpPasswordEncrypted

`func (o *ServerVariables) SetMgmtSnmpPasswordEncrypted(v string)`

SetMgmtSnmpPasswordEncrypted sets MgmtSnmpPasswordEncrypted field to given value.

### HasMgmtSnmpPasswordEncrypted

`func (o *ServerVariables) HasMgmtSnmpPasswordEncrypted() bool`

HasMgmtSnmpPasswordEncrypted returns a boolean if a field has been set.

### GetVncPasswordEncrypted

`func (o *ServerVariables) GetVncPasswordEncrypted() string`

GetVncPasswordEncrypted returns the VncPasswordEncrypted field if non-nil, zero value otherwise.

### GetVncPasswordEncryptedOk

`func (o *ServerVariables) GetVncPasswordEncryptedOk() (*string, bool)`

GetVncPasswordEncryptedOk returns a tuple with the VncPasswordEncrypted field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVncPasswordEncrypted

`func (o *ServerVariables) SetVncPasswordEncrypted(v string)`

SetVncPasswordEncrypted sets VncPasswordEncrypted field to given value.

### HasVncPasswordEncrypted

`func (o *ServerVariables) HasVncPasswordEncrypted() bool`

HasVncPasswordEncrypted returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


