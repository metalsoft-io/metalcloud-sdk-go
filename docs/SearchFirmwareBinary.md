# SearchFirmwareBinary

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Vendor** | **string** |  | 
**BaselineIds** | Pointer to **[]string** |  | [optional] 
**CatalogIds** | Pointer to **[]float32** | Used to validate a catalog that no baseline references yet. baselineIds is ignored when catalogIds is set, and the response has no baseline. | [optional] 
**Explain** | Pointer to **bool** | Adds matchReport to the response: per component, the binaries that matched and the rules used, and the binaries that were rejected and why | [optional] [default to false]
**ServerComponentFilter** | Pointer to [**[]SearchFirmwareBinaryServerComponentFilterDataItem**](SearchFirmwareBinaryServerComponentFilterDataItem.md) | Array of server component filters. Each item is a vendor specific filter. An empty array or omitting the field resolves the whole baseline. | [optional] 

## Methods

### NewSearchFirmwareBinary

`func NewSearchFirmwareBinary(vendor string, ) *SearchFirmwareBinary`

NewSearchFirmwareBinary instantiates a new SearchFirmwareBinary object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewSearchFirmwareBinaryWithDefaults

`func NewSearchFirmwareBinaryWithDefaults() *SearchFirmwareBinary`

NewSearchFirmwareBinaryWithDefaults instantiates a new SearchFirmwareBinary object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetVendor

`func (o *SearchFirmwareBinary) GetVendor() string`

GetVendor returns the Vendor field if non-nil, zero value otherwise.

### GetVendorOk

`func (o *SearchFirmwareBinary) GetVendorOk() (*string, bool)`

GetVendorOk returns a tuple with the Vendor field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVendor

`func (o *SearchFirmwareBinary) SetVendor(v string)`

SetVendor sets Vendor field to given value.


### GetBaselineIds

`func (o *SearchFirmwareBinary) GetBaselineIds() []string`

GetBaselineIds returns the BaselineIds field if non-nil, zero value otherwise.

### GetBaselineIdsOk

`func (o *SearchFirmwareBinary) GetBaselineIdsOk() (*[]string, bool)`

GetBaselineIdsOk returns a tuple with the BaselineIds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBaselineIds

`func (o *SearchFirmwareBinary) SetBaselineIds(v []string)`

SetBaselineIds sets BaselineIds field to given value.

### HasBaselineIds

`func (o *SearchFirmwareBinary) HasBaselineIds() bool`

HasBaselineIds returns a boolean if a field has been set.

### GetCatalogIds

`func (o *SearchFirmwareBinary) GetCatalogIds() []float32`

GetCatalogIds returns the CatalogIds field if non-nil, zero value otherwise.

### GetCatalogIdsOk

`func (o *SearchFirmwareBinary) GetCatalogIdsOk() (*[]float32, bool)`

GetCatalogIdsOk returns a tuple with the CatalogIds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCatalogIds

`func (o *SearchFirmwareBinary) SetCatalogIds(v []float32)`

SetCatalogIds sets CatalogIds field to given value.

### HasCatalogIds

`func (o *SearchFirmwareBinary) HasCatalogIds() bool`

HasCatalogIds returns a boolean if a field has been set.

### GetExplain

`func (o *SearchFirmwareBinary) GetExplain() bool`

GetExplain returns the Explain field if non-nil, zero value otherwise.

### GetExplainOk

`func (o *SearchFirmwareBinary) GetExplainOk() (*bool, bool)`

GetExplainOk returns a tuple with the Explain field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExplain

`func (o *SearchFirmwareBinary) SetExplain(v bool)`

SetExplain sets Explain field to given value.

### HasExplain

`func (o *SearchFirmwareBinary) HasExplain() bool`

HasExplain returns a boolean if a field has been set.

### GetServerComponentFilter

`func (o *SearchFirmwareBinary) GetServerComponentFilter() []SearchFirmwareBinaryServerComponentFilterDataItem`

GetServerComponentFilter returns the ServerComponentFilter field if non-nil, zero value otherwise.

### GetServerComponentFilterOk

`func (o *SearchFirmwareBinary) GetServerComponentFilterOk() (*[]SearchFirmwareBinaryServerComponentFilterDataItem, bool)`

GetServerComponentFilterOk returns a tuple with the ServerComponentFilter field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetServerComponentFilter

`func (o *SearchFirmwareBinary) SetServerComponentFilter(v []SearchFirmwareBinaryServerComponentFilterDataItem)`

SetServerComponentFilter sets ServerComponentFilter field to given value.

### HasServerComponentFilter

`func (o *SearchFirmwareBinary) HasServerComponentFilter() bool`

HasServerComponentFilter returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


