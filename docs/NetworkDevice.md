# NetworkDevice

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **string** | Unique identifier for the network device. | 
**Revision** | **int64** | Revision number | 
**Status** | **string** | Current status of the network device | 
**VendorId** | **int64** | Vendor ID of the network device | 
**SiteId** | **int64** | Site ID | 
**IdentifierString** | **string** | Hostname of the network device | 
**ApplyIdentifierAsHostnameOnNextDeploy** | **bool** | One-shot: when true, the next fabric deploy pushes identifierString as the switch system hostname (Cumulus Linux only) and the flag is cleared again after the successful push. | [default to false]
**Description** | **string** | Description of the network device | 
**ChassisIdentifier** | **string** | Chassis identifier of the network device | 
**Country** | **string** | Country of the network device | 
**City** | **string** | City of the network device | 
**DatacenterMeta** | **string** | Datacenter metadata | 
**DatacenterRoom** | **string** | Room in the datacenter where the network device is located | 
**DatacenterRack** | **string** | Rack in the datacenter where the network device is located | 
**RackPositionUpperUnit** | **float32** | Upper rack position in the datacenter | 
**RackPositionLowerUnit** | **float32** | Lower rack position in the datacenter | 
**ManagementAddress** | **string** | Management address of the network device | 
**ManagementAddressPrefixLength** | **float32** | Prefix length of the management address | 
**ManagementAddressGateway** | **string** | Management gateway address | 
**ManagementPort** | **float32** | Management port of the network device | 
**SyslogEnabled** | **float32** | Is the network device syslog enabled | 
**SnmpServiceEnabled** | **bool** | Is the network device SNMP service enabled | 
**SnmpMonitoringEnabled** | **bool** | Is the network device SNMP monitoring enabled | 
**Username** | **string** | Username used to connect to the network device | 
**ApiUsername** | Pointer to **string** | The username to access the network device API, if different from the management username. | [optional] 
**ManagementMacAddress** | **string** | MAC address of the management interface | 
**SerialNumber** | **string** | Serial number of the network device | 
**Driver** | [**NetworkDeviceDriver**](NetworkDeviceDriver.md) | Driver software used to communicate with the network device | 
**Position** | **string** | The physical or logical position of the network device in the network topology. | 
**BackupEnabled** | **bool** | Whether backup is enabled on the device | 
**DriftDetectionEnabled** | **bool** | Whether drift detection is enabled on the device | 
**DriftDetectionSyncStatus** | **string** | Whether the network device is in sync with the expected configuration. | 
**DriftDetectionTargetSnapshotId** | Pointer to **string** | ID of the snapshot used as a target for drift detection. | [optional] 
**ServerId** | Pointer to **int64** | ID of the associated server if this network device is directly connected to a server. Applicable for Network Devices of type DPU | [optional] 
**NumaNode** | Pointer to **float32** | NUMA node of the network device for optimal resource allocation | [optional] 
**OrderIndex** | **float32** | Order index of the network device | 
**OsTemplateId** | Pointer to **NullableInt64** | OS template used for the zero-touch installation (ONIE install method). | [optional] 
**Tags** | **[]string** | Tags associated with the network device for categorization and filtering | 
**TagsMap** | **map[string]string** | Key/value tags (key-map). The forthcoming replacement for the legacy string[] &#x60;tags&#x60;; both are populated independently for now. Edited on this object via PATCH (a null value deletes a key) — same mechanism as annotations. | 
**ReadyForInitialConfiguration** | **float32** | Whether the device is ready for initial configuration | 
**BootstrapReadinessCheckInProgress** | **float32** | Whether bootstrap readiness check is in progress | 
**SubnetOobId** | **int64** | Subnet ID for OOB management | 
**SubnetOobIndex** | **float32** | Subnet OOB index | 
**RequiresOsInstall** | **bool** | Whether the device requires OS installation | 
**BootstrapExpectedPartnerHostname** | **string** | Expected partner hostname during bootstrap | 
**LoopbackAddressIpv4** | Pointer to **string** | Loopback IPv4 address | [optional] 
**LoopbackAddressIpv6** | **string** | Loopback IPv6 address | 
**Asn** | **int64** | Autonomous System Number of the network device | 
**VtepAddressIpv4** | Pointer to **string** | VTEP IPv4 address | [optional] 
**VtepAddressIpv6** | **string** | VTEP IPv6 address | 
**ExternalVtepAddressIpv4** | Pointer to **string** | External VTEP IPv4 address | [optional] 
**VariablesMaterializedForOSAssets** | **map[string]interface{}** | Variables materialized for OS assets | 
**SecretsMaterializedForOSAssets** | **map[string]interface{}** | Secrets materialized for OS assets | 
**BootstrapReadinessCheckResult** | **map[string]interface{}** | Bootstrap readiness check result | 
**IsGateway** | **bool** | Whether the network device is a gateway | 
**ExtensionInfo** | Pointer to [**ExtensionExecutionInfo**](ExtensionExecutionInfo.md) | The extension execution info of the network device. | [optional] 
**OngoingJobGroups** | Pointer to [**[]ExtensionExecutionInfo**](ExtensionExecutionInfo.md) | The ongoing job groups of the network device. | [optional] 
**VmPoolId** | Pointer to **int64** | ID of the VM pool associated with the network device. | [optional] 
**SwitchControllerId** | Pointer to **int64** | ID of the network device controller if any. | [optional] 
**ExternalId** | Pointer to **string** | External ID of the network device. | [optional] 
**CustomVariables** | Pointer to **map[string]interface{}** | Custom variables for the network device | [optional] 
**SnmpPort** | Pointer to **float32** | SNMP port of the network device | [optional] 
**SnmpSystemContact** | Pointer to **string** | SNMP system contact for the network device | [optional] 
**SnmpVersion** | Pointer to **float32** | SNMP version used by the network device | [optional] 
**HealthStatus** | Pointer to [**NullableNetworkDeviceHealthStatus**](NetworkDeviceHealthStatus.md) | Health status of the network device | [optional] 
**HealthDetails** | Pointer to **map[string]interface{}** | Detailed health check results of the network device | [optional] 
**HealthLastCheckedTimestamp** | Pointer to **NullableTime** | Timestamp of the last health check | [optional] 
**ConnectivityError** | Pointer to **NullableString** | The error of the last operation or check that could not reach the network device or use its management API: device down, timeout, credentials rejected, management protocol not enabled. Set only while the device is active or registration_failed; a registration that failed on reachability or credentials sets it to the failure reason. Deploys skip the device until a periodic check succeeds and clears it; it is also cleared when the device moves to any status but active. Null when there is no known connectivity problem. | [optional] 
**ConnectivityErrorTimestamp** | Pointer to **NullableTime** | When the connectivity error was first recorded | [optional] 
**AuthenticationOptions** | Pointer to [**[]NetworkDeviceAuthOption**](NetworkDeviceAuthOption.md) | Ordered list of authentication options. Credentials are resolved from the first active entry. | [optional] 
**PortCount** | **int32** | Total count of network device ports | 
**Links** | Pointer to [**[]Link**](Link.md) | Reference links | [optional] 
**ManagementAddressClaim** | Pointer to [**NullableManagementAddressClaimState**](ManagementAddressClaimState.md) | State of the claim that books the management address; null when the address is not claim-backed. Filled by the list and get endpoints; read only. | [optional] 

## Methods

### NewNetworkDevice

`func NewNetworkDevice(id string, revision int64, status string, vendorId int64, siteId int64, identifierString string, applyIdentifierAsHostnameOnNextDeploy bool, description string, chassisIdentifier string, country string, city string, datacenterMeta string, datacenterRoom string, datacenterRack string, rackPositionUpperUnit float32, rackPositionLowerUnit float32, managementAddress string, managementAddressPrefixLength float32, managementAddressGateway string, managementPort float32, syslogEnabled float32, snmpServiceEnabled bool, snmpMonitoringEnabled bool, username string, managementMacAddress string, serialNumber string, driver NetworkDeviceDriver, position string, backupEnabled bool, driftDetectionEnabled bool, driftDetectionSyncStatus string, orderIndex float32, tags []string, tagsMap map[string]string, readyForInitialConfiguration float32, bootstrapReadinessCheckInProgress float32, subnetOobId int64, subnetOobIndex float32, requiresOsInstall bool, bootstrapExpectedPartnerHostname string, loopbackAddressIpv6 string, asn int64, vtepAddressIpv6 string, variablesMaterializedForOSAssets map[string]interface{}, secretsMaterializedForOSAssets map[string]interface{}, bootstrapReadinessCheckResult map[string]interface{}, isGateway bool, portCount int32, ) *NetworkDevice`

NewNetworkDevice instantiates a new NetworkDevice object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewNetworkDeviceWithDefaults

`func NewNetworkDeviceWithDefaults() *NetworkDevice`

NewNetworkDeviceWithDefaults instantiates a new NetworkDevice object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *NetworkDevice) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *NetworkDevice) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *NetworkDevice) SetId(v string)`

SetId sets Id field to given value.


### GetRevision

`func (o *NetworkDevice) GetRevision() int64`

GetRevision returns the Revision field if non-nil, zero value otherwise.

### GetRevisionOk

`func (o *NetworkDevice) GetRevisionOk() (*int64, bool)`

GetRevisionOk returns a tuple with the Revision field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRevision

`func (o *NetworkDevice) SetRevision(v int64)`

SetRevision sets Revision field to given value.


### GetStatus

`func (o *NetworkDevice) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *NetworkDevice) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *NetworkDevice) SetStatus(v string)`

SetStatus sets Status field to given value.


### GetVendorId

`func (o *NetworkDevice) GetVendorId() int64`

GetVendorId returns the VendorId field if non-nil, zero value otherwise.

### GetVendorIdOk

`func (o *NetworkDevice) GetVendorIdOk() (*int64, bool)`

GetVendorIdOk returns a tuple with the VendorId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVendorId

`func (o *NetworkDevice) SetVendorId(v int64)`

SetVendorId sets VendorId field to given value.


### GetSiteId

`func (o *NetworkDevice) GetSiteId() int64`

GetSiteId returns the SiteId field if non-nil, zero value otherwise.

### GetSiteIdOk

`func (o *NetworkDevice) GetSiteIdOk() (*int64, bool)`

GetSiteIdOk returns a tuple with the SiteId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSiteId

`func (o *NetworkDevice) SetSiteId(v int64)`

SetSiteId sets SiteId field to given value.


### GetIdentifierString

`func (o *NetworkDevice) GetIdentifierString() string`

GetIdentifierString returns the IdentifierString field if non-nil, zero value otherwise.

### GetIdentifierStringOk

`func (o *NetworkDevice) GetIdentifierStringOk() (*string, bool)`

GetIdentifierStringOk returns a tuple with the IdentifierString field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIdentifierString

`func (o *NetworkDevice) SetIdentifierString(v string)`

SetIdentifierString sets IdentifierString field to given value.


### GetApplyIdentifierAsHostnameOnNextDeploy

`func (o *NetworkDevice) GetApplyIdentifierAsHostnameOnNextDeploy() bool`

GetApplyIdentifierAsHostnameOnNextDeploy returns the ApplyIdentifierAsHostnameOnNextDeploy field if non-nil, zero value otherwise.

### GetApplyIdentifierAsHostnameOnNextDeployOk

`func (o *NetworkDevice) GetApplyIdentifierAsHostnameOnNextDeployOk() (*bool, bool)`

GetApplyIdentifierAsHostnameOnNextDeployOk returns a tuple with the ApplyIdentifierAsHostnameOnNextDeploy field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetApplyIdentifierAsHostnameOnNextDeploy

`func (o *NetworkDevice) SetApplyIdentifierAsHostnameOnNextDeploy(v bool)`

SetApplyIdentifierAsHostnameOnNextDeploy sets ApplyIdentifierAsHostnameOnNextDeploy field to given value.


### GetDescription

`func (o *NetworkDevice) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *NetworkDevice) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *NetworkDevice) SetDescription(v string)`

SetDescription sets Description field to given value.


### GetChassisIdentifier

`func (o *NetworkDevice) GetChassisIdentifier() string`

GetChassisIdentifier returns the ChassisIdentifier field if non-nil, zero value otherwise.

### GetChassisIdentifierOk

`func (o *NetworkDevice) GetChassisIdentifierOk() (*string, bool)`

GetChassisIdentifierOk returns a tuple with the ChassisIdentifier field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetChassisIdentifier

`func (o *NetworkDevice) SetChassisIdentifier(v string)`

SetChassisIdentifier sets ChassisIdentifier field to given value.


### GetCountry

`func (o *NetworkDevice) GetCountry() string`

GetCountry returns the Country field if non-nil, zero value otherwise.

### GetCountryOk

`func (o *NetworkDevice) GetCountryOk() (*string, bool)`

GetCountryOk returns a tuple with the Country field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCountry

`func (o *NetworkDevice) SetCountry(v string)`

SetCountry sets Country field to given value.


### GetCity

`func (o *NetworkDevice) GetCity() string`

GetCity returns the City field if non-nil, zero value otherwise.

### GetCityOk

`func (o *NetworkDevice) GetCityOk() (*string, bool)`

GetCityOk returns a tuple with the City field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCity

`func (o *NetworkDevice) SetCity(v string)`

SetCity sets City field to given value.


### GetDatacenterMeta

`func (o *NetworkDevice) GetDatacenterMeta() string`

GetDatacenterMeta returns the DatacenterMeta field if non-nil, zero value otherwise.

### GetDatacenterMetaOk

`func (o *NetworkDevice) GetDatacenterMetaOk() (*string, bool)`

GetDatacenterMetaOk returns a tuple with the DatacenterMeta field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDatacenterMeta

`func (o *NetworkDevice) SetDatacenterMeta(v string)`

SetDatacenterMeta sets DatacenterMeta field to given value.


### GetDatacenterRoom

`func (o *NetworkDevice) GetDatacenterRoom() string`

GetDatacenterRoom returns the DatacenterRoom field if non-nil, zero value otherwise.

### GetDatacenterRoomOk

`func (o *NetworkDevice) GetDatacenterRoomOk() (*string, bool)`

GetDatacenterRoomOk returns a tuple with the DatacenterRoom field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDatacenterRoom

`func (o *NetworkDevice) SetDatacenterRoom(v string)`

SetDatacenterRoom sets DatacenterRoom field to given value.


### GetDatacenterRack

`func (o *NetworkDevice) GetDatacenterRack() string`

GetDatacenterRack returns the DatacenterRack field if non-nil, zero value otherwise.

### GetDatacenterRackOk

`func (o *NetworkDevice) GetDatacenterRackOk() (*string, bool)`

GetDatacenterRackOk returns a tuple with the DatacenterRack field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDatacenterRack

`func (o *NetworkDevice) SetDatacenterRack(v string)`

SetDatacenterRack sets DatacenterRack field to given value.


### GetRackPositionUpperUnit

`func (o *NetworkDevice) GetRackPositionUpperUnit() float32`

GetRackPositionUpperUnit returns the RackPositionUpperUnit field if non-nil, zero value otherwise.

### GetRackPositionUpperUnitOk

`func (o *NetworkDevice) GetRackPositionUpperUnitOk() (*float32, bool)`

GetRackPositionUpperUnitOk returns a tuple with the RackPositionUpperUnit field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRackPositionUpperUnit

`func (o *NetworkDevice) SetRackPositionUpperUnit(v float32)`

SetRackPositionUpperUnit sets RackPositionUpperUnit field to given value.


### GetRackPositionLowerUnit

`func (o *NetworkDevice) GetRackPositionLowerUnit() float32`

GetRackPositionLowerUnit returns the RackPositionLowerUnit field if non-nil, zero value otherwise.

### GetRackPositionLowerUnitOk

`func (o *NetworkDevice) GetRackPositionLowerUnitOk() (*float32, bool)`

GetRackPositionLowerUnitOk returns a tuple with the RackPositionLowerUnit field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRackPositionLowerUnit

`func (o *NetworkDevice) SetRackPositionLowerUnit(v float32)`

SetRackPositionLowerUnit sets RackPositionLowerUnit field to given value.


### GetManagementAddress

`func (o *NetworkDevice) GetManagementAddress() string`

GetManagementAddress returns the ManagementAddress field if non-nil, zero value otherwise.

### GetManagementAddressOk

`func (o *NetworkDevice) GetManagementAddressOk() (*string, bool)`

GetManagementAddressOk returns a tuple with the ManagementAddress field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetManagementAddress

`func (o *NetworkDevice) SetManagementAddress(v string)`

SetManagementAddress sets ManagementAddress field to given value.


### GetManagementAddressPrefixLength

`func (o *NetworkDevice) GetManagementAddressPrefixLength() float32`

GetManagementAddressPrefixLength returns the ManagementAddressPrefixLength field if non-nil, zero value otherwise.

### GetManagementAddressPrefixLengthOk

`func (o *NetworkDevice) GetManagementAddressPrefixLengthOk() (*float32, bool)`

GetManagementAddressPrefixLengthOk returns a tuple with the ManagementAddressPrefixLength field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetManagementAddressPrefixLength

`func (o *NetworkDevice) SetManagementAddressPrefixLength(v float32)`

SetManagementAddressPrefixLength sets ManagementAddressPrefixLength field to given value.


### GetManagementAddressGateway

`func (o *NetworkDevice) GetManagementAddressGateway() string`

GetManagementAddressGateway returns the ManagementAddressGateway field if non-nil, zero value otherwise.

### GetManagementAddressGatewayOk

`func (o *NetworkDevice) GetManagementAddressGatewayOk() (*string, bool)`

GetManagementAddressGatewayOk returns a tuple with the ManagementAddressGateway field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetManagementAddressGateway

`func (o *NetworkDevice) SetManagementAddressGateway(v string)`

SetManagementAddressGateway sets ManagementAddressGateway field to given value.


### GetManagementPort

`func (o *NetworkDevice) GetManagementPort() float32`

GetManagementPort returns the ManagementPort field if non-nil, zero value otherwise.

### GetManagementPortOk

`func (o *NetworkDevice) GetManagementPortOk() (*float32, bool)`

GetManagementPortOk returns a tuple with the ManagementPort field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetManagementPort

`func (o *NetworkDevice) SetManagementPort(v float32)`

SetManagementPort sets ManagementPort field to given value.


### GetSyslogEnabled

`func (o *NetworkDevice) GetSyslogEnabled() float32`

GetSyslogEnabled returns the SyslogEnabled field if non-nil, zero value otherwise.

### GetSyslogEnabledOk

`func (o *NetworkDevice) GetSyslogEnabledOk() (*float32, bool)`

GetSyslogEnabledOk returns a tuple with the SyslogEnabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSyslogEnabled

`func (o *NetworkDevice) SetSyslogEnabled(v float32)`

SetSyslogEnabled sets SyslogEnabled field to given value.


### GetSnmpServiceEnabled

`func (o *NetworkDevice) GetSnmpServiceEnabled() bool`

GetSnmpServiceEnabled returns the SnmpServiceEnabled field if non-nil, zero value otherwise.

### GetSnmpServiceEnabledOk

`func (o *NetworkDevice) GetSnmpServiceEnabledOk() (*bool, bool)`

GetSnmpServiceEnabledOk returns a tuple with the SnmpServiceEnabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSnmpServiceEnabled

`func (o *NetworkDevice) SetSnmpServiceEnabled(v bool)`

SetSnmpServiceEnabled sets SnmpServiceEnabled field to given value.


### GetSnmpMonitoringEnabled

`func (o *NetworkDevice) GetSnmpMonitoringEnabled() bool`

GetSnmpMonitoringEnabled returns the SnmpMonitoringEnabled field if non-nil, zero value otherwise.

### GetSnmpMonitoringEnabledOk

`func (o *NetworkDevice) GetSnmpMonitoringEnabledOk() (*bool, bool)`

GetSnmpMonitoringEnabledOk returns a tuple with the SnmpMonitoringEnabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSnmpMonitoringEnabled

`func (o *NetworkDevice) SetSnmpMonitoringEnabled(v bool)`

SetSnmpMonitoringEnabled sets SnmpMonitoringEnabled field to given value.


### GetUsername

`func (o *NetworkDevice) GetUsername() string`

GetUsername returns the Username field if non-nil, zero value otherwise.

### GetUsernameOk

`func (o *NetworkDevice) GetUsernameOk() (*string, bool)`

GetUsernameOk returns a tuple with the Username field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUsername

`func (o *NetworkDevice) SetUsername(v string)`

SetUsername sets Username field to given value.


### GetApiUsername

`func (o *NetworkDevice) GetApiUsername() string`

GetApiUsername returns the ApiUsername field if non-nil, zero value otherwise.

### GetApiUsernameOk

`func (o *NetworkDevice) GetApiUsernameOk() (*string, bool)`

GetApiUsernameOk returns a tuple with the ApiUsername field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetApiUsername

`func (o *NetworkDevice) SetApiUsername(v string)`

SetApiUsername sets ApiUsername field to given value.

### HasApiUsername

`func (o *NetworkDevice) HasApiUsername() bool`

HasApiUsername returns a boolean if a field has been set.

### GetManagementMacAddress

`func (o *NetworkDevice) GetManagementMacAddress() string`

GetManagementMacAddress returns the ManagementMacAddress field if non-nil, zero value otherwise.

### GetManagementMacAddressOk

`func (o *NetworkDevice) GetManagementMacAddressOk() (*string, bool)`

GetManagementMacAddressOk returns a tuple with the ManagementMacAddress field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetManagementMacAddress

`func (o *NetworkDevice) SetManagementMacAddress(v string)`

SetManagementMacAddress sets ManagementMacAddress field to given value.


### GetSerialNumber

`func (o *NetworkDevice) GetSerialNumber() string`

GetSerialNumber returns the SerialNumber field if non-nil, zero value otherwise.

### GetSerialNumberOk

`func (o *NetworkDevice) GetSerialNumberOk() (*string, bool)`

GetSerialNumberOk returns a tuple with the SerialNumber field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSerialNumber

`func (o *NetworkDevice) SetSerialNumber(v string)`

SetSerialNumber sets SerialNumber field to given value.


### GetDriver

`func (o *NetworkDevice) GetDriver() NetworkDeviceDriver`

GetDriver returns the Driver field if non-nil, zero value otherwise.

### GetDriverOk

`func (o *NetworkDevice) GetDriverOk() (*NetworkDeviceDriver, bool)`

GetDriverOk returns a tuple with the Driver field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDriver

`func (o *NetworkDevice) SetDriver(v NetworkDeviceDriver)`

SetDriver sets Driver field to given value.


### GetPosition

`func (o *NetworkDevice) GetPosition() string`

GetPosition returns the Position field if non-nil, zero value otherwise.

### GetPositionOk

`func (o *NetworkDevice) GetPositionOk() (*string, bool)`

GetPositionOk returns a tuple with the Position field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPosition

`func (o *NetworkDevice) SetPosition(v string)`

SetPosition sets Position field to given value.


### GetBackupEnabled

`func (o *NetworkDevice) GetBackupEnabled() bool`

GetBackupEnabled returns the BackupEnabled field if non-nil, zero value otherwise.

### GetBackupEnabledOk

`func (o *NetworkDevice) GetBackupEnabledOk() (*bool, bool)`

GetBackupEnabledOk returns a tuple with the BackupEnabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBackupEnabled

`func (o *NetworkDevice) SetBackupEnabled(v bool)`

SetBackupEnabled sets BackupEnabled field to given value.


### GetDriftDetectionEnabled

`func (o *NetworkDevice) GetDriftDetectionEnabled() bool`

GetDriftDetectionEnabled returns the DriftDetectionEnabled field if non-nil, zero value otherwise.

### GetDriftDetectionEnabledOk

`func (o *NetworkDevice) GetDriftDetectionEnabledOk() (*bool, bool)`

GetDriftDetectionEnabledOk returns a tuple with the DriftDetectionEnabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDriftDetectionEnabled

`func (o *NetworkDevice) SetDriftDetectionEnabled(v bool)`

SetDriftDetectionEnabled sets DriftDetectionEnabled field to given value.


### GetDriftDetectionSyncStatus

`func (o *NetworkDevice) GetDriftDetectionSyncStatus() string`

GetDriftDetectionSyncStatus returns the DriftDetectionSyncStatus field if non-nil, zero value otherwise.

### GetDriftDetectionSyncStatusOk

`func (o *NetworkDevice) GetDriftDetectionSyncStatusOk() (*string, bool)`

GetDriftDetectionSyncStatusOk returns a tuple with the DriftDetectionSyncStatus field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDriftDetectionSyncStatus

`func (o *NetworkDevice) SetDriftDetectionSyncStatus(v string)`

SetDriftDetectionSyncStatus sets DriftDetectionSyncStatus field to given value.


### GetDriftDetectionTargetSnapshotId

`func (o *NetworkDevice) GetDriftDetectionTargetSnapshotId() string`

GetDriftDetectionTargetSnapshotId returns the DriftDetectionTargetSnapshotId field if non-nil, zero value otherwise.

### GetDriftDetectionTargetSnapshotIdOk

`func (o *NetworkDevice) GetDriftDetectionTargetSnapshotIdOk() (*string, bool)`

GetDriftDetectionTargetSnapshotIdOk returns a tuple with the DriftDetectionTargetSnapshotId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDriftDetectionTargetSnapshotId

`func (o *NetworkDevice) SetDriftDetectionTargetSnapshotId(v string)`

SetDriftDetectionTargetSnapshotId sets DriftDetectionTargetSnapshotId field to given value.

### HasDriftDetectionTargetSnapshotId

`func (o *NetworkDevice) HasDriftDetectionTargetSnapshotId() bool`

HasDriftDetectionTargetSnapshotId returns a boolean if a field has been set.

### GetServerId

`func (o *NetworkDevice) GetServerId() int64`

GetServerId returns the ServerId field if non-nil, zero value otherwise.

### GetServerIdOk

`func (o *NetworkDevice) GetServerIdOk() (*int64, bool)`

GetServerIdOk returns a tuple with the ServerId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetServerId

`func (o *NetworkDevice) SetServerId(v int64)`

SetServerId sets ServerId field to given value.

### HasServerId

`func (o *NetworkDevice) HasServerId() bool`

HasServerId returns a boolean if a field has been set.

### GetNumaNode

`func (o *NetworkDevice) GetNumaNode() float32`

GetNumaNode returns the NumaNode field if non-nil, zero value otherwise.

### GetNumaNodeOk

`func (o *NetworkDevice) GetNumaNodeOk() (*float32, bool)`

GetNumaNodeOk returns a tuple with the NumaNode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNumaNode

`func (o *NetworkDevice) SetNumaNode(v float32)`

SetNumaNode sets NumaNode field to given value.

### HasNumaNode

`func (o *NetworkDevice) HasNumaNode() bool`

HasNumaNode returns a boolean if a field has been set.

### GetOrderIndex

`func (o *NetworkDevice) GetOrderIndex() float32`

GetOrderIndex returns the OrderIndex field if non-nil, zero value otherwise.

### GetOrderIndexOk

`func (o *NetworkDevice) GetOrderIndexOk() (*float32, bool)`

GetOrderIndexOk returns a tuple with the OrderIndex field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOrderIndex

`func (o *NetworkDevice) SetOrderIndex(v float32)`

SetOrderIndex sets OrderIndex field to given value.


### GetOsTemplateId

`func (o *NetworkDevice) GetOsTemplateId() int64`

GetOsTemplateId returns the OsTemplateId field if non-nil, zero value otherwise.

### GetOsTemplateIdOk

`func (o *NetworkDevice) GetOsTemplateIdOk() (*int64, bool)`

GetOsTemplateIdOk returns a tuple with the OsTemplateId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOsTemplateId

`func (o *NetworkDevice) SetOsTemplateId(v int64)`

SetOsTemplateId sets OsTemplateId field to given value.

### HasOsTemplateId

`func (o *NetworkDevice) HasOsTemplateId() bool`

HasOsTemplateId returns a boolean if a field has been set.

### SetOsTemplateIdNil

`func (o *NetworkDevice) SetOsTemplateIdNil(b bool)`

 SetOsTemplateIdNil sets the value for OsTemplateId to be an explicit nil

### UnsetOsTemplateId
`func (o *NetworkDevice) UnsetOsTemplateId()`

UnsetOsTemplateId ensures that no value is present for OsTemplateId, not even an explicit nil
### GetTags

`func (o *NetworkDevice) GetTags() []string`

GetTags returns the Tags field if non-nil, zero value otherwise.

### GetTagsOk

`func (o *NetworkDevice) GetTagsOk() (*[]string, bool)`

GetTagsOk returns a tuple with the Tags field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTags

`func (o *NetworkDevice) SetTags(v []string)`

SetTags sets Tags field to given value.


### SetTagsNil

`func (o *NetworkDevice) SetTagsNil(b bool)`

 SetTagsNil sets the value for Tags to be an explicit nil

### UnsetTags
`func (o *NetworkDevice) UnsetTags()`

UnsetTags ensures that no value is present for Tags, not even an explicit nil
### GetTagsMap

`func (o *NetworkDevice) GetTagsMap() map[string]string`

GetTagsMap returns the TagsMap field if non-nil, zero value otherwise.

### GetTagsMapOk

`func (o *NetworkDevice) GetTagsMapOk() (*map[string]string, bool)`

GetTagsMapOk returns a tuple with the TagsMap field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTagsMap

`func (o *NetworkDevice) SetTagsMap(v map[string]string)`

SetTagsMap sets TagsMap field to given value.


### GetReadyForInitialConfiguration

`func (o *NetworkDevice) GetReadyForInitialConfiguration() float32`

GetReadyForInitialConfiguration returns the ReadyForInitialConfiguration field if non-nil, zero value otherwise.

### GetReadyForInitialConfigurationOk

`func (o *NetworkDevice) GetReadyForInitialConfigurationOk() (*float32, bool)`

GetReadyForInitialConfigurationOk returns a tuple with the ReadyForInitialConfiguration field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReadyForInitialConfiguration

`func (o *NetworkDevice) SetReadyForInitialConfiguration(v float32)`

SetReadyForInitialConfiguration sets ReadyForInitialConfiguration field to given value.


### GetBootstrapReadinessCheckInProgress

`func (o *NetworkDevice) GetBootstrapReadinessCheckInProgress() float32`

GetBootstrapReadinessCheckInProgress returns the BootstrapReadinessCheckInProgress field if non-nil, zero value otherwise.

### GetBootstrapReadinessCheckInProgressOk

`func (o *NetworkDevice) GetBootstrapReadinessCheckInProgressOk() (*float32, bool)`

GetBootstrapReadinessCheckInProgressOk returns a tuple with the BootstrapReadinessCheckInProgress field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBootstrapReadinessCheckInProgress

`func (o *NetworkDevice) SetBootstrapReadinessCheckInProgress(v float32)`

SetBootstrapReadinessCheckInProgress sets BootstrapReadinessCheckInProgress field to given value.


### GetSubnetOobId

`func (o *NetworkDevice) GetSubnetOobId() int64`

GetSubnetOobId returns the SubnetOobId field if non-nil, zero value otherwise.

### GetSubnetOobIdOk

`func (o *NetworkDevice) GetSubnetOobIdOk() (*int64, bool)`

GetSubnetOobIdOk returns a tuple with the SubnetOobId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSubnetOobId

`func (o *NetworkDevice) SetSubnetOobId(v int64)`

SetSubnetOobId sets SubnetOobId field to given value.


### GetSubnetOobIndex

`func (o *NetworkDevice) GetSubnetOobIndex() float32`

GetSubnetOobIndex returns the SubnetOobIndex field if non-nil, zero value otherwise.

### GetSubnetOobIndexOk

`func (o *NetworkDevice) GetSubnetOobIndexOk() (*float32, bool)`

GetSubnetOobIndexOk returns a tuple with the SubnetOobIndex field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSubnetOobIndex

`func (o *NetworkDevice) SetSubnetOobIndex(v float32)`

SetSubnetOobIndex sets SubnetOobIndex field to given value.


### GetRequiresOsInstall

`func (o *NetworkDevice) GetRequiresOsInstall() bool`

GetRequiresOsInstall returns the RequiresOsInstall field if non-nil, zero value otherwise.

### GetRequiresOsInstallOk

`func (o *NetworkDevice) GetRequiresOsInstallOk() (*bool, bool)`

GetRequiresOsInstallOk returns a tuple with the RequiresOsInstall field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRequiresOsInstall

`func (o *NetworkDevice) SetRequiresOsInstall(v bool)`

SetRequiresOsInstall sets RequiresOsInstall field to given value.


### GetBootstrapExpectedPartnerHostname

`func (o *NetworkDevice) GetBootstrapExpectedPartnerHostname() string`

GetBootstrapExpectedPartnerHostname returns the BootstrapExpectedPartnerHostname field if non-nil, zero value otherwise.

### GetBootstrapExpectedPartnerHostnameOk

`func (o *NetworkDevice) GetBootstrapExpectedPartnerHostnameOk() (*string, bool)`

GetBootstrapExpectedPartnerHostnameOk returns a tuple with the BootstrapExpectedPartnerHostname field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBootstrapExpectedPartnerHostname

`func (o *NetworkDevice) SetBootstrapExpectedPartnerHostname(v string)`

SetBootstrapExpectedPartnerHostname sets BootstrapExpectedPartnerHostname field to given value.


### GetLoopbackAddressIpv4

`func (o *NetworkDevice) GetLoopbackAddressIpv4() string`

GetLoopbackAddressIpv4 returns the LoopbackAddressIpv4 field if non-nil, zero value otherwise.

### GetLoopbackAddressIpv4Ok

`func (o *NetworkDevice) GetLoopbackAddressIpv4Ok() (*string, bool)`

GetLoopbackAddressIpv4Ok returns a tuple with the LoopbackAddressIpv4 field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLoopbackAddressIpv4

`func (o *NetworkDevice) SetLoopbackAddressIpv4(v string)`

SetLoopbackAddressIpv4 sets LoopbackAddressIpv4 field to given value.

### HasLoopbackAddressIpv4

`func (o *NetworkDevice) HasLoopbackAddressIpv4() bool`

HasLoopbackAddressIpv4 returns a boolean if a field has been set.

### GetLoopbackAddressIpv6

`func (o *NetworkDevice) GetLoopbackAddressIpv6() string`

GetLoopbackAddressIpv6 returns the LoopbackAddressIpv6 field if non-nil, zero value otherwise.

### GetLoopbackAddressIpv6Ok

`func (o *NetworkDevice) GetLoopbackAddressIpv6Ok() (*string, bool)`

GetLoopbackAddressIpv6Ok returns a tuple with the LoopbackAddressIpv6 field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLoopbackAddressIpv6

`func (o *NetworkDevice) SetLoopbackAddressIpv6(v string)`

SetLoopbackAddressIpv6 sets LoopbackAddressIpv6 field to given value.


### GetAsn

`func (o *NetworkDevice) GetAsn() int64`

GetAsn returns the Asn field if non-nil, zero value otherwise.

### GetAsnOk

`func (o *NetworkDevice) GetAsnOk() (*int64, bool)`

GetAsnOk returns a tuple with the Asn field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAsn

`func (o *NetworkDevice) SetAsn(v int64)`

SetAsn sets Asn field to given value.


### GetVtepAddressIpv4

`func (o *NetworkDevice) GetVtepAddressIpv4() string`

GetVtepAddressIpv4 returns the VtepAddressIpv4 field if non-nil, zero value otherwise.

### GetVtepAddressIpv4Ok

`func (o *NetworkDevice) GetVtepAddressIpv4Ok() (*string, bool)`

GetVtepAddressIpv4Ok returns a tuple with the VtepAddressIpv4 field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVtepAddressIpv4

`func (o *NetworkDevice) SetVtepAddressIpv4(v string)`

SetVtepAddressIpv4 sets VtepAddressIpv4 field to given value.

### HasVtepAddressIpv4

`func (o *NetworkDevice) HasVtepAddressIpv4() bool`

HasVtepAddressIpv4 returns a boolean if a field has been set.

### GetVtepAddressIpv6

`func (o *NetworkDevice) GetVtepAddressIpv6() string`

GetVtepAddressIpv6 returns the VtepAddressIpv6 field if non-nil, zero value otherwise.

### GetVtepAddressIpv6Ok

`func (o *NetworkDevice) GetVtepAddressIpv6Ok() (*string, bool)`

GetVtepAddressIpv6Ok returns a tuple with the VtepAddressIpv6 field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVtepAddressIpv6

`func (o *NetworkDevice) SetVtepAddressIpv6(v string)`

SetVtepAddressIpv6 sets VtepAddressIpv6 field to given value.


### GetExternalVtepAddressIpv4

`func (o *NetworkDevice) GetExternalVtepAddressIpv4() string`

GetExternalVtepAddressIpv4 returns the ExternalVtepAddressIpv4 field if non-nil, zero value otherwise.

### GetExternalVtepAddressIpv4Ok

`func (o *NetworkDevice) GetExternalVtepAddressIpv4Ok() (*string, bool)`

GetExternalVtepAddressIpv4Ok returns a tuple with the ExternalVtepAddressIpv4 field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExternalVtepAddressIpv4

`func (o *NetworkDevice) SetExternalVtepAddressIpv4(v string)`

SetExternalVtepAddressIpv4 sets ExternalVtepAddressIpv4 field to given value.

### HasExternalVtepAddressIpv4

`func (o *NetworkDevice) HasExternalVtepAddressIpv4() bool`

HasExternalVtepAddressIpv4 returns a boolean if a field has been set.

### GetVariablesMaterializedForOSAssets

`func (o *NetworkDevice) GetVariablesMaterializedForOSAssets() map[string]interface{}`

GetVariablesMaterializedForOSAssets returns the VariablesMaterializedForOSAssets field if non-nil, zero value otherwise.

### GetVariablesMaterializedForOSAssetsOk

`func (o *NetworkDevice) GetVariablesMaterializedForOSAssetsOk() (*map[string]interface{}, bool)`

GetVariablesMaterializedForOSAssetsOk returns a tuple with the VariablesMaterializedForOSAssets field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVariablesMaterializedForOSAssets

`func (o *NetworkDevice) SetVariablesMaterializedForOSAssets(v map[string]interface{})`

SetVariablesMaterializedForOSAssets sets VariablesMaterializedForOSAssets field to given value.


### GetSecretsMaterializedForOSAssets

`func (o *NetworkDevice) GetSecretsMaterializedForOSAssets() map[string]interface{}`

GetSecretsMaterializedForOSAssets returns the SecretsMaterializedForOSAssets field if non-nil, zero value otherwise.

### GetSecretsMaterializedForOSAssetsOk

`func (o *NetworkDevice) GetSecretsMaterializedForOSAssetsOk() (*map[string]interface{}, bool)`

GetSecretsMaterializedForOSAssetsOk returns a tuple with the SecretsMaterializedForOSAssets field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSecretsMaterializedForOSAssets

`func (o *NetworkDevice) SetSecretsMaterializedForOSAssets(v map[string]interface{})`

SetSecretsMaterializedForOSAssets sets SecretsMaterializedForOSAssets field to given value.


### GetBootstrapReadinessCheckResult

`func (o *NetworkDevice) GetBootstrapReadinessCheckResult() map[string]interface{}`

GetBootstrapReadinessCheckResult returns the BootstrapReadinessCheckResult field if non-nil, zero value otherwise.

### GetBootstrapReadinessCheckResultOk

`func (o *NetworkDevice) GetBootstrapReadinessCheckResultOk() (*map[string]interface{}, bool)`

GetBootstrapReadinessCheckResultOk returns a tuple with the BootstrapReadinessCheckResult field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBootstrapReadinessCheckResult

`func (o *NetworkDevice) SetBootstrapReadinessCheckResult(v map[string]interface{})`

SetBootstrapReadinessCheckResult sets BootstrapReadinessCheckResult field to given value.


### GetIsGateway

`func (o *NetworkDevice) GetIsGateway() bool`

GetIsGateway returns the IsGateway field if non-nil, zero value otherwise.

### GetIsGatewayOk

`func (o *NetworkDevice) GetIsGatewayOk() (*bool, bool)`

GetIsGatewayOk returns a tuple with the IsGateway field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsGateway

`func (o *NetworkDevice) SetIsGateway(v bool)`

SetIsGateway sets IsGateway field to given value.


### GetExtensionInfo

`func (o *NetworkDevice) GetExtensionInfo() ExtensionExecutionInfo`

GetExtensionInfo returns the ExtensionInfo field if non-nil, zero value otherwise.

### GetExtensionInfoOk

`func (o *NetworkDevice) GetExtensionInfoOk() (*ExtensionExecutionInfo, bool)`

GetExtensionInfoOk returns a tuple with the ExtensionInfo field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExtensionInfo

`func (o *NetworkDevice) SetExtensionInfo(v ExtensionExecutionInfo)`

SetExtensionInfo sets ExtensionInfo field to given value.

### HasExtensionInfo

`func (o *NetworkDevice) HasExtensionInfo() bool`

HasExtensionInfo returns a boolean if a field has been set.

### GetOngoingJobGroups

`func (o *NetworkDevice) GetOngoingJobGroups() []ExtensionExecutionInfo`

GetOngoingJobGroups returns the OngoingJobGroups field if non-nil, zero value otherwise.

### GetOngoingJobGroupsOk

`func (o *NetworkDevice) GetOngoingJobGroupsOk() (*[]ExtensionExecutionInfo, bool)`

GetOngoingJobGroupsOk returns a tuple with the OngoingJobGroups field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOngoingJobGroups

`func (o *NetworkDevice) SetOngoingJobGroups(v []ExtensionExecutionInfo)`

SetOngoingJobGroups sets OngoingJobGroups field to given value.

### HasOngoingJobGroups

`func (o *NetworkDevice) HasOngoingJobGroups() bool`

HasOngoingJobGroups returns a boolean if a field has been set.

### GetVmPoolId

`func (o *NetworkDevice) GetVmPoolId() int64`

GetVmPoolId returns the VmPoolId field if non-nil, zero value otherwise.

### GetVmPoolIdOk

`func (o *NetworkDevice) GetVmPoolIdOk() (*int64, bool)`

GetVmPoolIdOk returns a tuple with the VmPoolId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVmPoolId

`func (o *NetworkDevice) SetVmPoolId(v int64)`

SetVmPoolId sets VmPoolId field to given value.

### HasVmPoolId

`func (o *NetworkDevice) HasVmPoolId() bool`

HasVmPoolId returns a boolean if a field has been set.

### GetSwitchControllerId

`func (o *NetworkDevice) GetSwitchControllerId() int64`

GetSwitchControllerId returns the SwitchControllerId field if non-nil, zero value otherwise.

### GetSwitchControllerIdOk

`func (o *NetworkDevice) GetSwitchControllerIdOk() (*int64, bool)`

GetSwitchControllerIdOk returns a tuple with the SwitchControllerId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSwitchControllerId

`func (o *NetworkDevice) SetSwitchControllerId(v int64)`

SetSwitchControllerId sets SwitchControllerId field to given value.

### HasSwitchControllerId

`func (o *NetworkDevice) HasSwitchControllerId() bool`

HasSwitchControllerId returns a boolean if a field has been set.

### GetExternalId

`func (o *NetworkDevice) GetExternalId() string`

GetExternalId returns the ExternalId field if non-nil, zero value otherwise.

### GetExternalIdOk

`func (o *NetworkDevice) GetExternalIdOk() (*string, bool)`

GetExternalIdOk returns a tuple with the ExternalId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExternalId

`func (o *NetworkDevice) SetExternalId(v string)`

SetExternalId sets ExternalId field to given value.

### HasExternalId

`func (o *NetworkDevice) HasExternalId() bool`

HasExternalId returns a boolean if a field has been set.

### GetCustomVariables

`func (o *NetworkDevice) GetCustomVariables() map[string]interface{}`

GetCustomVariables returns the CustomVariables field if non-nil, zero value otherwise.

### GetCustomVariablesOk

`func (o *NetworkDevice) GetCustomVariablesOk() (*map[string]interface{}, bool)`

GetCustomVariablesOk returns a tuple with the CustomVariables field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCustomVariables

`func (o *NetworkDevice) SetCustomVariables(v map[string]interface{})`

SetCustomVariables sets CustomVariables field to given value.

### HasCustomVariables

`func (o *NetworkDevice) HasCustomVariables() bool`

HasCustomVariables returns a boolean if a field has been set.

### GetSnmpPort

`func (o *NetworkDevice) GetSnmpPort() float32`

GetSnmpPort returns the SnmpPort field if non-nil, zero value otherwise.

### GetSnmpPortOk

`func (o *NetworkDevice) GetSnmpPortOk() (*float32, bool)`

GetSnmpPortOk returns a tuple with the SnmpPort field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSnmpPort

`func (o *NetworkDevice) SetSnmpPort(v float32)`

SetSnmpPort sets SnmpPort field to given value.

### HasSnmpPort

`func (o *NetworkDevice) HasSnmpPort() bool`

HasSnmpPort returns a boolean if a field has been set.

### GetSnmpSystemContact

`func (o *NetworkDevice) GetSnmpSystemContact() string`

GetSnmpSystemContact returns the SnmpSystemContact field if non-nil, zero value otherwise.

### GetSnmpSystemContactOk

`func (o *NetworkDevice) GetSnmpSystemContactOk() (*string, bool)`

GetSnmpSystemContactOk returns a tuple with the SnmpSystemContact field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSnmpSystemContact

`func (o *NetworkDevice) SetSnmpSystemContact(v string)`

SetSnmpSystemContact sets SnmpSystemContact field to given value.

### HasSnmpSystemContact

`func (o *NetworkDevice) HasSnmpSystemContact() bool`

HasSnmpSystemContact returns a boolean if a field has been set.

### GetSnmpVersion

`func (o *NetworkDevice) GetSnmpVersion() float32`

GetSnmpVersion returns the SnmpVersion field if non-nil, zero value otherwise.

### GetSnmpVersionOk

`func (o *NetworkDevice) GetSnmpVersionOk() (*float32, bool)`

GetSnmpVersionOk returns a tuple with the SnmpVersion field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSnmpVersion

`func (o *NetworkDevice) SetSnmpVersion(v float32)`

SetSnmpVersion sets SnmpVersion field to given value.

### HasSnmpVersion

`func (o *NetworkDevice) HasSnmpVersion() bool`

HasSnmpVersion returns a boolean if a field has been set.

### GetHealthStatus

`func (o *NetworkDevice) GetHealthStatus() NetworkDeviceHealthStatus`

GetHealthStatus returns the HealthStatus field if non-nil, zero value otherwise.

### GetHealthStatusOk

`func (o *NetworkDevice) GetHealthStatusOk() (*NetworkDeviceHealthStatus, bool)`

GetHealthStatusOk returns a tuple with the HealthStatus field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHealthStatus

`func (o *NetworkDevice) SetHealthStatus(v NetworkDeviceHealthStatus)`

SetHealthStatus sets HealthStatus field to given value.

### HasHealthStatus

`func (o *NetworkDevice) HasHealthStatus() bool`

HasHealthStatus returns a boolean if a field has been set.

### SetHealthStatusNil

`func (o *NetworkDevice) SetHealthStatusNil(b bool)`

 SetHealthStatusNil sets the value for HealthStatus to be an explicit nil

### UnsetHealthStatus
`func (o *NetworkDevice) UnsetHealthStatus()`

UnsetHealthStatus ensures that no value is present for HealthStatus, not even an explicit nil
### GetHealthDetails

`func (o *NetworkDevice) GetHealthDetails() map[string]interface{}`

GetHealthDetails returns the HealthDetails field if non-nil, zero value otherwise.

### GetHealthDetailsOk

`func (o *NetworkDevice) GetHealthDetailsOk() (*map[string]interface{}, bool)`

GetHealthDetailsOk returns a tuple with the HealthDetails field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHealthDetails

`func (o *NetworkDevice) SetHealthDetails(v map[string]interface{})`

SetHealthDetails sets HealthDetails field to given value.

### HasHealthDetails

`func (o *NetworkDevice) HasHealthDetails() bool`

HasHealthDetails returns a boolean if a field has been set.

### SetHealthDetailsNil

`func (o *NetworkDevice) SetHealthDetailsNil(b bool)`

 SetHealthDetailsNil sets the value for HealthDetails to be an explicit nil

### UnsetHealthDetails
`func (o *NetworkDevice) UnsetHealthDetails()`

UnsetHealthDetails ensures that no value is present for HealthDetails, not even an explicit nil
### GetHealthLastCheckedTimestamp

`func (o *NetworkDevice) GetHealthLastCheckedTimestamp() time.Time`

GetHealthLastCheckedTimestamp returns the HealthLastCheckedTimestamp field if non-nil, zero value otherwise.

### GetHealthLastCheckedTimestampOk

`func (o *NetworkDevice) GetHealthLastCheckedTimestampOk() (*time.Time, bool)`

GetHealthLastCheckedTimestampOk returns a tuple with the HealthLastCheckedTimestamp field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHealthLastCheckedTimestamp

`func (o *NetworkDevice) SetHealthLastCheckedTimestamp(v time.Time)`

SetHealthLastCheckedTimestamp sets HealthLastCheckedTimestamp field to given value.

### HasHealthLastCheckedTimestamp

`func (o *NetworkDevice) HasHealthLastCheckedTimestamp() bool`

HasHealthLastCheckedTimestamp returns a boolean if a field has been set.

### SetHealthLastCheckedTimestampNil

`func (o *NetworkDevice) SetHealthLastCheckedTimestampNil(b bool)`

 SetHealthLastCheckedTimestampNil sets the value for HealthLastCheckedTimestamp to be an explicit nil

### UnsetHealthLastCheckedTimestamp
`func (o *NetworkDevice) UnsetHealthLastCheckedTimestamp()`

UnsetHealthLastCheckedTimestamp ensures that no value is present for HealthLastCheckedTimestamp, not even an explicit nil
### GetConnectivityError

`func (o *NetworkDevice) GetConnectivityError() string`

GetConnectivityError returns the ConnectivityError field if non-nil, zero value otherwise.

### GetConnectivityErrorOk

`func (o *NetworkDevice) GetConnectivityErrorOk() (*string, bool)`

GetConnectivityErrorOk returns a tuple with the ConnectivityError field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetConnectivityError

`func (o *NetworkDevice) SetConnectivityError(v string)`

SetConnectivityError sets ConnectivityError field to given value.

### HasConnectivityError

`func (o *NetworkDevice) HasConnectivityError() bool`

HasConnectivityError returns a boolean if a field has been set.

### SetConnectivityErrorNil

`func (o *NetworkDevice) SetConnectivityErrorNil(b bool)`

 SetConnectivityErrorNil sets the value for ConnectivityError to be an explicit nil

### UnsetConnectivityError
`func (o *NetworkDevice) UnsetConnectivityError()`

UnsetConnectivityError ensures that no value is present for ConnectivityError, not even an explicit nil
### GetConnectivityErrorTimestamp

`func (o *NetworkDevice) GetConnectivityErrorTimestamp() time.Time`

GetConnectivityErrorTimestamp returns the ConnectivityErrorTimestamp field if non-nil, zero value otherwise.

### GetConnectivityErrorTimestampOk

`func (o *NetworkDevice) GetConnectivityErrorTimestampOk() (*time.Time, bool)`

GetConnectivityErrorTimestampOk returns a tuple with the ConnectivityErrorTimestamp field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetConnectivityErrorTimestamp

`func (o *NetworkDevice) SetConnectivityErrorTimestamp(v time.Time)`

SetConnectivityErrorTimestamp sets ConnectivityErrorTimestamp field to given value.

### HasConnectivityErrorTimestamp

`func (o *NetworkDevice) HasConnectivityErrorTimestamp() bool`

HasConnectivityErrorTimestamp returns a boolean if a field has been set.

### SetConnectivityErrorTimestampNil

`func (o *NetworkDevice) SetConnectivityErrorTimestampNil(b bool)`

 SetConnectivityErrorTimestampNil sets the value for ConnectivityErrorTimestamp to be an explicit nil

### UnsetConnectivityErrorTimestamp
`func (o *NetworkDevice) UnsetConnectivityErrorTimestamp()`

UnsetConnectivityErrorTimestamp ensures that no value is present for ConnectivityErrorTimestamp, not even an explicit nil
### GetAuthenticationOptions

`func (o *NetworkDevice) GetAuthenticationOptions() []NetworkDeviceAuthOption`

GetAuthenticationOptions returns the AuthenticationOptions field if non-nil, zero value otherwise.

### GetAuthenticationOptionsOk

`func (o *NetworkDevice) GetAuthenticationOptionsOk() (*[]NetworkDeviceAuthOption, bool)`

GetAuthenticationOptionsOk returns a tuple with the AuthenticationOptions field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAuthenticationOptions

`func (o *NetworkDevice) SetAuthenticationOptions(v []NetworkDeviceAuthOption)`

SetAuthenticationOptions sets AuthenticationOptions field to given value.

### HasAuthenticationOptions

`func (o *NetworkDevice) HasAuthenticationOptions() bool`

HasAuthenticationOptions returns a boolean if a field has been set.

### GetPortCount

`func (o *NetworkDevice) GetPortCount() int32`

GetPortCount returns the PortCount field if non-nil, zero value otherwise.

### GetPortCountOk

`func (o *NetworkDevice) GetPortCountOk() (*int32, bool)`

GetPortCountOk returns a tuple with the PortCount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPortCount

`func (o *NetworkDevice) SetPortCount(v int32)`

SetPortCount sets PortCount field to given value.


### GetLinks

`func (o *NetworkDevice) GetLinks() []Link`

GetLinks returns the Links field if non-nil, zero value otherwise.

### GetLinksOk

`func (o *NetworkDevice) GetLinksOk() (*[]Link, bool)`

GetLinksOk returns a tuple with the Links field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLinks

`func (o *NetworkDevice) SetLinks(v []Link)`

SetLinks sets Links field to given value.

### HasLinks

`func (o *NetworkDevice) HasLinks() bool`

HasLinks returns a boolean if a field has been set.

### GetManagementAddressClaim

`func (o *NetworkDevice) GetManagementAddressClaim() ManagementAddressClaimState`

GetManagementAddressClaim returns the ManagementAddressClaim field if non-nil, zero value otherwise.

### GetManagementAddressClaimOk

`func (o *NetworkDevice) GetManagementAddressClaimOk() (*ManagementAddressClaimState, bool)`

GetManagementAddressClaimOk returns a tuple with the ManagementAddressClaim field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetManagementAddressClaim

`func (o *NetworkDevice) SetManagementAddressClaim(v ManagementAddressClaimState)`

SetManagementAddressClaim sets ManagementAddressClaim field to given value.

### HasManagementAddressClaim

`func (o *NetworkDevice) HasManagementAddressClaim() bool`

HasManagementAddressClaim returns a boolean if a field has been set.

### SetManagementAddressClaimNil

`func (o *NetworkDevice) SetManagementAddressClaimNil(b bool)`

 SetManagementAddressClaimNil sets the value for ManagementAddressClaim to be an explicit nil

### UnsetManagementAddressClaim
`func (o *NetworkDevice) UnsetManagementAddressClaim()`

UnsetManagementAddressClaim ensures that no value is present for ManagementAddressClaim, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


