# NvidiaComponentFilter

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Vendor** | **string** | Discriminator field set to nvidia | 
**Id** | **int64** | ID of the server component | 
**ComponentClass** | [**ServerComponentClass**](ServerComponentClass.md) | Class of the server component, as assigned by the firmware component classifier | 
**RedfishMemberId** | **string** | Redfish member id of the component in the firmware inventory, matched against the bundle step target patterns | 
**BaseboardId** | Pointer to **string** | GPU baseboard (HGX tray) the component belongs to | [optional] 
**Platform** | **string** | Server platform: server vendor and model, e.g. \&quot;NVIDIA DGXH100\&quot;. Matched against the bundle supported systems ignoring case and whitespace (\&quot;NVIDIA DGX H100\&quot; is the same platform). | 

## Methods

### NewNvidiaComponentFilter

`func NewNvidiaComponentFilter(vendor string, id int64, componentClass ServerComponentClass, redfishMemberId string, platform string, ) *NvidiaComponentFilter`

NewNvidiaComponentFilter instantiates a new NvidiaComponentFilter object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewNvidiaComponentFilterWithDefaults

`func NewNvidiaComponentFilterWithDefaults() *NvidiaComponentFilter`

NewNvidiaComponentFilterWithDefaults instantiates a new NvidiaComponentFilter object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetVendor

`func (o *NvidiaComponentFilter) GetVendor() string`

GetVendor returns the Vendor field if non-nil, zero value otherwise.

### GetVendorOk

`func (o *NvidiaComponentFilter) GetVendorOk() (*string, bool)`

GetVendorOk returns a tuple with the Vendor field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVendor

`func (o *NvidiaComponentFilter) SetVendor(v string)`

SetVendor sets Vendor field to given value.


### GetId

`func (o *NvidiaComponentFilter) GetId() int64`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *NvidiaComponentFilter) GetIdOk() (*int64, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *NvidiaComponentFilter) SetId(v int64)`

SetId sets Id field to given value.


### GetComponentClass

`func (o *NvidiaComponentFilter) GetComponentClass() ServerComponentClass`

GetComponentClass returns the ComponentClass field if non-nil, zero value otherwise.

### GetComponentClassOk

`func (o *NvidiaComponentFilter) GetComponentClassOk() (*ServerComponentClass, bool)`

GetComponentClassOk returns a tuple with the ComponentClass field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetComponentClass

`func (o *NvidiaComponentFilter) SetComponentClass(v ServerComponentClass)`

SetComponentClass sets ComponentClass field to given value.


### GetRedfishMemberId

`func (o *NvidiaComponentFilter) GetRedfishMemberId() string`

GetRedfishMemberId returns the RedfishMemberId field if non-nil, zero value otherwise.

### GetRedfishMemberIdOk

`func (o *NvidiaComponentFilter) GetRedfishMemberIdOk() (*string, bool)`

GetRedfishMemberIdOk returns a tuple with the RedfishMemberId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRedfishMemberId

`func (o *NvidiaComponentFilter) SetRedfishMemberId(v string)`

SetRedfishMemberId sets RedfishMemberId field to given value.


### GetBaseboardId

`func (o *NvidiaComponentFilter) GetBaseboardId() string`

GetBaseboardId returns the BaseboardId field if non-nil, zero value otherwise.

### GetBaseboardIdOk

`func (o *NvidiaComponentFilter) GetBaseboardIdOk() (*string, bool)`

GetBaseboardIdOk returns a tuple with the BaseboardId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBaseboardId

`func (o *NvidiaComponentFilter) SetBaseboardId(v string)`

SetBaseboardId sets BaseboardId field to given value.

### HasBaseboardId

`func (o *NvidiaComponentFilter) HasBaseboardId() bool`

HasBaseboardId returns a boolean if a field has been set.

### GetPlatform

`func (o *NvidiaComponentFilter) GetPlatform() string`

GetPlatform returns the Platform field if non-nil, zero value otherwise.

### GetPlatformOk

`func (o *NvidiaComponentFilter) GetPlatformOk() (*string, bool)`

GetPlatformOk returns a tuple with the Platform field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPlatform

`func (o *NvidiaComponentFilter) SetPlatform(v string)`

SetPlatform sets Platform field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


