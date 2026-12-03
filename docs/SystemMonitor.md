# SystemMonitor

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **int64** |  | 
**Type** | [**SystemMonitorType**](SystemMonitorType.md) |  | 
**Thresholds** | [**SystemMonitorThresholds**](SystemMonitorThresholds.md) |  | 
**Metric** | **string** | The observed metric the thresholds are compared against | 
**ValueType** | [**SystemMonitorValueType**](SystemMonitorValueType.md) |  | 
**Operator** | [**SystemMonitorOperator**](SystemMonitorOperator.md) | A status applies when &#x60;metric &lt;operator&gt; threshold&#x60;; critical is evaluated before warning | 
**Unit** | Pointer to **string** | Unit of the metric and thresholds, e.g. days or percent | [optional] 
**AllowedValues** | Pointer to **[]string** | The values a string list threshold may contain | [optional] 
**Configurable** | **bool** | Whether the thresholds can be updated | 

## Methods

### NewSystemMonitor

`func NewSystemMonitor(id int64, type_ SystemMonitorType, thresholds SystemMonitorThresholds, metric string, valueType SystemMonitorValueType, operator SystemMonitorOperator, configurable bool, ) *SystemMonitor`

NewSystemMonitor instantiates a new SystemMonitor object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewSystemMonitorWithDefaults

`func NewSystemMonitorWithDefaults() *SystemMonitor`

NewSystemMonitorWithDefaults instantiates a new SystemMonitor object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *SystemMonitor) GetId() int64`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *SystemMonitor) GetIdOk() (*int64, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *SystemMonitor) SetId(v int64)`

SetId sets Id field to given value.


### GetType

`func (o *SystemMonitor) GetType() SystemMonitorType`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *SystemMonitor) GetTypeOk() (*SystemMonitorType, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *SystemMonitor) SetType(v SystemMonitorType)`

SetType sets Type field to given value.


### GetThresholds

`func (o *SystemMonitor) GetThresholds() SystemMonitorThresholds`

GetThresholds returns the Thresholds field if non-nil, zero value otherwise.

### GetThresholdsOk

`func (o *SystemMonitor) GetThresholdsOk() (*SystemMonitorThresholds, bool)`

GetThresholdsOk returns a tuple with the Thresholds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetThresholds

`func (o *SystemMonitor) SetThresholds(v SystemMonitorThresholds)`

SetThresholds sets Thresholds field to given value.


### GetMetric

`func (o *SystemMonitor) GetMetric() string`

GetMetric returns the Metric field if non-nil, zero value otherwise.

### GetMetricOk

`func (o *SystemMonitor) GetMetricOk() (*string, bool)`

GetMetricOk returns a tuple with the Metric field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMetric

`func (o *SystemMonitor) SetMetric(v string)`

SetMetric sets Metric field to given value.


### GetValueType

`func (o *SystemMonitor) GetValueType() SystemMonitorValueType`

GetValueType returns the ValueType field if non-nil, zero value otherwise.

### GetValueTypeOk

`func (o *SystemMonitor) GetValueTypeOk() (*SystemMonitorValueType, bool)`

GetValueTypeOk returns a tuple with the ValueType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetValueType

`func (o *SystemMonitor) SetValueType(v SystemMonitorValueType)`

SetValueType sets ValueType field to given value.


### GetOperator

`func (o *SystemMonitor) GetOperator() SystemMonitorOperator`

GetOperator returns the Operator field if non-nil, zero value otherwise.

### GetOperatorOk

`func (o *SystemMonitor) GetOperatorOk() (*SystemMonitorOperator, bool)`

GetOperatorOk returns a tuple with the Operator field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOperator

`func (o *SystemMonitor) SetOperator(v SystemMonitorOperator)`

SetOperator sets Operator field to given value.


### GetUnit

`func (o *SystemMonitor) GetUnit() string`

GetUnit returns the Unit field if non-nil, zero value otherwise.

### GetUnitOk

`func (o *SystemMonitor) GetUnitOk() (*string, bool)`

GetUnitOk returns a tuple with the Unit field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUnit

`func (o *SystemMonitor) SetUnit(v string)`

SetUnit sets Unit field to given value.

### HasUnit

`func (o *SystemMonitor) HasUnit() bool`

HasUnit returns a boolean if a field has been set.

### GetAllowedValues

`func (o *SystemMonitor) GetAllowedValues() []string`

GetAllowedValues returns the AllowedValues field if non-nil, zero value otherwise.

### GetAllowedValuesOk

`func (o *SystemMonitor) GetAllowedValuesOk() (*[]string, bool)`

GetAllowedValuesOk returns a tuple with the AllowedValues field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAllowedValues

`func (o *SystemMonitor) SetAllowedValues(v []string)`

SetAllowedValues sets AllowedValues field to given value.

### HasAllowedValues

`func (o *SystemMonitor) HasAllowedValues() bool`

HasAllowedValues returns a boolean if a field has been set.

### GetConfigurable

`func (o *SystemMonitor) GetConfigurable() bool`

GetConfigurable returns the Configurable field if non-nil, zero value otherwise.

### GetConfigurableOk

`func (o *SystemMonitor) GetConfigurableOk() (*bool, bool)`

GetConfigurableOk returns a tuple with the Configurable field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetConfigurable

`func (o *SystemMonitor) SetConfigurable(v bool)`

SetConfigurable sets Configurable field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


