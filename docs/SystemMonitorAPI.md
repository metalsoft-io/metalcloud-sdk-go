# \SystemMonitorAPI

All URIs are relative to *http://localhost*

Method | HTTP request | Description
------------- | ------------- | -------------
[**GetSystemMonitor**](SystemMonitorAPI.md#GetSystemMonitor) | **Get** /api/v2/system-monitors/{id} | Get a system monitor
[**GetSystemMonitorAlerts**](SystemMonitorAPI.md#GetSystemMonitorAlerts) | **Get** /api/v2/system-monitors/alerts | Get the active system monitor alerts
[**GetSystemMonitors**](SystemMonitorAPI.md#GetSystemMonitors) | **Get** /api/v2/system-monitors | Get all system monitors
[**UpdateSystemMonitor**](SystemMonitorAPI.md#UpdateSystemMonitor) | **Patch** /api/v2/system-monitors/{id} | Update the thresholds of a system monitor



## GetSystemMonitor

> SystemMonitor GetSystemMonitor(ctx, id).Execute()

Get a system monitor

### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/metalsoft-io/metalcloud-sdk-go"
)

func main() {
	id := int64(789) // int64 | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.SystemMonitorAPI.GetSystemMonitor(context.Background(), id).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `SystemMonitorAPI.GetSystemMonitor``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetSystemMonitor`: SystemMonitor
	fmt.Fprintf(os.Stdout, "Response from `SystemMonitorAPI.GetSystemMonitor`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **int64** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetSystemMonitorRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**SystemMonitor**](SystemMonitor.md)

### Authorization

[apiToken](../README.md#apiToken), [JWT](../README.md#JWT)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetSystemMonitorAlerts

> SystemMonitorAlertList GetSystemMonitorAlerts(ctx).Page(page).Limit(limit).FilterId(filterId).FilterMonitorType(filterMonitorType).FilterSubject(filterSubject).FilterStatus(filterStatus).SortBy(sortBy).Search(search).SearchBy(searchBy).Execute()

Get the active system monitor alerts



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/metalsoft-io/metalcloud-sdk-go"
)

func main() {
	page := float32(8.14) // float32 | Page number to retrieve. If you provide invalid value the default page number will applied  **Example:** 1   **Default Value:** 1   (optional)
	limit := float32(8.14) // float32 | Number of records per page.   **Example:** 20    **Default Value:** 20    **Max Value:** 100   If provided value is greater than max value, max value will be applied.  (optional)
	filterId := []string{"Inner_example"} // []string | Filter by id query param.  **Format:** filter.id={$not}:OPERATION:VALUE    **Example:** filter.id=$eq:John Doe&filter.id=$in:John Doe  **Available Operations** - $eq  - $in  - $and  - $or (optional)
	filterMonitorType := []string{"Inner_example"} // []string | Filter by monitorType query param.  **Format:** filter.monitorType={$not}:OPERATION:VALUE    **Example:** filter.monitorType=$eq:John Doe&filter.monitorType=$in:John Doe  **Available Operations** - $eq  - $in  - $and  - $or (optional)
	filterSubject := []string{"Inner_example"} // []string | Filter by subject query param.  **Format:** filter.subject={$not}:OPERATION:VALUE    **Example:** filter.subject=$eq:John Doe&filter.subject=$in:John Doe  **Available Operations** - $eq  - $in  - $and  - $or (optional)
	filterStatus := []string{"Inner_example"} // []string | Filter by status query param.  **Format:** filter.status={$not}:OPERATION:VALUE    **Example:** filter.status=$eq:John Doe&filter.status=$in:John Doe  **Available Operations** - $eq  - $in  - $and  - $or (optional)
	sortBy := []string{"SortBy_example"} // []string | Parameter to sort by. To sort by multiple fields, just provide query param multiple types. The order in url defines an order of sorting  **Format:** {fieldName}:{DIRECTION}   **Example:** sortBy=id:DESC&sortBy=monitorType:DESC   **Default Value:** id:ASC  **Available Fields** - id  - monitorType  - status  - createdAt  - updatedAt  (optional)
	search := "search_example" // string | Search term to filter result values  **Example:** John   **Default Value:** No default value   (optional)
	searchBy := []string{"Inner_example"} // []string | List of fields to search by term to filter result values  **Example:** monitorType,subject   **Default Value:** By default all fields mentioned below will be used to search by term  **Available Fields** - monitorType  - subject  (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.SystemMonitorAPI.GetSystemMonitorAlerts(context.Background()).Page(page).Limit(limit).FilterId(filterId).FilterMonitorType(filterMonitorType).FilterSubject(filterSubject).FilterStatus(filterStatus).SortBy(sortBy).Search(search).SearchBy(searchBy).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `SystemMonitorAPI.GetSystemMonitorAlerts``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetSystemMonitorAlerts`: SystemMonitorAlertList
	fmt.Fprintf(os.Stdout, "Response from `SystemMonitorAPI.GetSystemMonitorAlerts`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiGetSystemMonitorAlertsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **page** | **float32** | Page number to retrieve. If you provide invalid value the default page number will applied  **Example:** 1   **Default Value:** 1   | 
 **limit** | **float32** | Number of records per page.   **Example:** 20    **Default Value:** 20    **Max Value:** 100   If provided value is greater than max value, max value will be applied.  | 
 **filterId** | **[]string** | Filter by id query param.  **Format:** filter.id&#x3D;{$not}:OPERATION:VALUE    **Example:** filter.id&#x3D;$eq:John Doe&amp;filter.id&#x3D;$in:John Doe  **Available Operations** - $eq  - $in  - $and  - $or | 
 **filterMonitorType** | **[]string** | Filter by monitorType query param.  **Format:** filter.monitorType&#x3D;{$not}:OPERATION:VALUE    **Example:** filter.monitorType&#x3D;$eq:John Doe&amp;filter.monitorType&#x3D;$in:John Doe  **Available Operations** - $eq  - $in  - $and  - $or | 
 **filterSubject** | **[]string** | Filter by subject query param.  **Format:** filter.subject&#x3D;{$not}:OPERATION:VALUE    **Example:** filter.subject&#x3D;$eq:John Doe&amp;filter.subject&#x3D;$in:John Doe  **Available Operations** - $eq  - $in  - $and  - $or | 
 **filterStatus** | **[]string** | Filter by status query param.  **Format:** filter.status&#x3D;{$not}:OPERATION:VALUE    **Example:** filter.status&#x3D;$eq:John Doe&amp;filter.status&#x3D;$in:John Doe  **Available Operations** - $eq  - $in  - $and  - $or | 
 **sortBy** | **[]string** | Parameter to sort by. To sort by multiple fields, just provide query param multiple types. The order in url defines an order of sorting  **Format:** {fieldName}:{DIRECTION}   **Example:** sortBy&#x3D;id:DESC&amp;sortBy&#x3D;monitorType:DESC   **Default Value:** id:ASC  **Available Fields** - id  - monitorType  - status  - createdAt  - updatedAt  | 
 **search** | **string** | Search term to filter result values  **Example:** John   **Default Value:** No default value   | 
 **searchBy** | **[]string** | List of fields to search by term to filter result values  **Example:** monitorType,subject   **Default Value:** By default all fields mentioned below will be used to search by term  **Available Fields** - monitorType  - subject  | 

### Return type

[**SystemMonitorAlertList**](SystemMonitorAlertList.md)

### Authorization

[apiToken](../README.md#apiToken), [JWT](../README.md#JWT)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetSystemMonitors

> SystemMonitorList GetSystemMonitors(ctx).Page(page).Limit(limit).FilterId(filterId).FilterType(filterType).SortBy(sortBy).Search(search).SearchBy(searchBy).Execute()

Get all system monitors



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/metalsoft-io/metalcloud-sdk-go"
)

func main() {
	page := float32(8.14) // float32 | Page number to retrieve. If you provide invalid value the default page number will applied  **Example:** 1   **Default Value:** 1   (optional)
	limit := float32(8.14) // float32 | Number of records per page.   **Example:** 20    **Default Value:** 20    **Max Value:** 100   If provided value is greater than max value, max value will be applied.  (optional)
	filterId := []string{"Inner_example"} // []string | Filter by id query param.  **Format:** filter.id={$not}:OPERATION:VALUE    **Example:** filter.id=$eq:John Doe&filter.id=$in:John Doe  **Available Operations** - $eq  - $in  - $and  - $or (optional)
	filterType := []string{"Inner_example"} // []string | Filter by type query param.  **Format:** filter.type={$not}:OPERATION:VALUE    **Example:** filter.type=$eq:John Doe&filter.type=$in:John Doe  **Available Operations** - $eq  - $in  - $and  - $or (optional)
	sortBy := []string{"SortBy_example"} // []string | Parameter to sort by. To sort by multiple fields, just provide query param multiple types. The order in url defines an order of sorting  **Format:** {fieldName}:{DIRECTION}   **Example:** sortBy=id:DESC&sortBy=type:DESC   **Default Value:** id:ASC  **Available Fields** - id  - type  (optional)
	search := "search_example" // string | Search term to filter result values  **Example:** John   **Default Value:** No default value   (optional)
	searchBy := []string{"Inner_example"} // []string | List of fields to search by term to filter result values  **Example:** type   **Default Value:** By default all fields mentioned below will be used to search by term  **Available Fields** - type  (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.SystemMonitorAPI.GetSystemMonitors(context.Background()).Page(page).Limit(limit).FilterId(filterId).FilterType(filterType).SortBy(sortBy).Search(search).SearchBy(searchBy).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `SystemMonitorAPI.GetSystemMonitors``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetSystemMonitors`: SystemMonitorList
	fmt.Fprintf(os.Stdout, "Response from `SystemMonitorAPI.GetSystemMonitors`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiGetSystemMonitorsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **page** | **float32** | Page number to retrieve. If you provide invalid value the default page number will applied  **Example:** 1   **Default Value:** 1   | 
 **limit** | **float32** | Number of records per page.   **Example:** 20    **Default Value:** 20    **Max Value:** 100   If provided value is greater than max value, max value will be applied.  | 
 **filterId** | **[]string** | Filter by id query param.  **Format:** filter.id&#x3D;{$not}:OPERATION:VALUE    **Example:** filter.id&#x3D;$eq:John Doe&amp;filter.id&#x3D;$in:John Doe  **Available Operations** - $eq  - $in  - $and  - $or | 
 **filterType** | **[]string** | Filter by type query param.  **Format:** filter.type&#x3D;{$not}:OPERATION:VALUE    **Example:** filter.type&#x3D;$eq:John Doe&amp;filter.type&#x3D;$in:John Doe  **Available Operations** - $eq  - $in  - $and  - $or | 
 **sortBy** | **[]string** | Parameter to sort by. To sort by multiple fields, just provide query param multiple types. The order in url defines an order of sorting  **Format:** {fieldName}:{DIRECTION}   **Example:** sortBy&#x3D;id:DESC&amp;sortBy&#x3D;type:DESC   **Default Value:** id:ASC  **Available Fields** - id  - type  | 
 **search** | **string** | Search term to filter result values  **Example:** John   **Default Value:** No default value   | 
 **searchBy** | **[]string** | List of fields to search by term to filter result values  **Example:** type   **Default Value:** By default all fields mentioned below will be used to search by term  **Available Fields** - type  | 

### Return type

[**SystemMonitorList**](SystemMonitorList.md)

### Authorization

[apiToken](../README.md#apiToken), [JWT](../README.md#JWT)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## UpdateSystemMonitor

> SystemMonitor UpdateSystemMonitor(ctx, id).SystemMonitorUpdate(systemMonitorUpdate).Execute()

Update the thresholds of a system monitor



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/metalsoft-io/metalcloud-sdk-go"
)

func main() {
	id := int64(789) // int64 | 
	systemMonitorUpdate := *openapiclient.NewSystemMonitorUpdate(*openapiclient.NewSystemMonitorThresholds(openapiclient.SystemMonitorThresholds_warning{ArrayOfString: new([]string)}, openapiclient.SystemMonitorThresholds_warning{ArrayOfString: new([]string)})) // SystemMonitorUpdate | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.SystemMonitorAPI.UpdateSystemMonitor(context.Background(), id).SystemMonitorUpdate(systemMonitorUpdate).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `SystemMonitorAPI.UpdateSystemMonitor``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `UpdateSystemMonitor`: SystemMonitor
	fmt.Fprintf(os.Stdout, "Response from `SystemMonitorAPI.UpdateSystemMonitor`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **int64** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateSystemMonitorRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **systemMonitorUpdate** | [**SystemMonitorUpdate**](SystemMonitorUpdate.md) |  | 

### Return type

[**SystemMonitor**](SystemMonitor.md)

### Authorization

[apiToken](../README.md#apiToken), [JWT](../README.md#JWT)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

