# ServiceMonitor

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**LicenseVersion** | **string** | The license version the service versions are compared with | 
**IntervalSeconds** | **int32** | Seconds between polls | 
**Services** | [**[]MonitoredService**](MonitoredService.md) |  | 

## Methods

### NewServiceMonitor

`func NewServiceMonitor(licenseVersion string, intervalSeconds int32, services []MonitoredService, ) *ServiceMonitor`

NewServiceMonitor instantiates a new ServiceMonitor object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewServiceMonitorWithDefaults

`func NewServiceMonitorWithDefaults() *ServiceMonitor`

NewServiceMonitorWithDefaults instantiates a new ServiceMonitor object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetLicenseVersion

`func (o *ServiceMonitor) GetLicenseVersion() string`

GetLicenseVersion returns the LicenseVersion field if non-nil, zero value otherwise.

### GetLicenseVersionOk

`func (o *ServiceMonitor) GetLicenseVersionOk() (*string, bool)`

GetLicenseVersionOk returns a tuple with the LicenseVersion field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLicenseVersion

`func (o *ServiceMonitor) SetLicenseVersion(v string)`

SetLicenseVersion sets LicenseVersion field to given value.


### GetIntervalSeconds

`func (o *ServiceMonitor) GetIntervalSeconds() int32`

GetIntervalSeconds returns the IntervalSeconds field if non-nil, zero value otherwise.

### GetIntervalSecondsOk

`func (o *ServiceMonitor) GetIntervalSecondsOk() (*int32, bool)`

GetIntervalSecondsOk returns a tuple with the IntervalSeconds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIntervalSeconds

`func (o *ServiceMonitor) SetIntervalSeconds(v int32)`

SetIntervalSeconds sets IntervalSeconds field to given value.


### GetServices

`func (o *ServiceMonitor) GetServices() []MonitoredService`

GetServices returns the Services field if non-nil, zero value otherwise.

### GetServicesOk

`func (o *ServiceMonitor) GetServicesOk() (*[]MonitoredService, bool)`

GetServicesOk returns a tuple with the Services field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetServices

`func (o *ServiceMonitor) SetServices(v []MonitoredService)`

SetServices sets Services field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


