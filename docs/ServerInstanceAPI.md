# \ServerInstanceAPI

All URIs are relative to *http://localhost*

Method | HTTP request | Description
------------- | ------------- | -------------
[**CreateServerInstance**](ServerInstanceAPI.md#CreateServerInstance) | **Post** /api/v2/infrastructures/{infrastructureId}/server-instances | Add Server Instance to an infrastructure
[**DeleteServerInstance**](ServerInstanceAPI.md#DeleteServerInstance) | **Delete** /api/v2/server-instances/{serverInstanceId} | Delete Server Instance
[**GetInfrastructureServerInstances**](ServerInstanceAPI.md#GetInfrastructureServerInstances) | **Get** /api/v2/infrastructures/{infrastructureId}/server-instances | List Server Instances for an infrastructure
[**GetPowerFromServerInstance**](ServerInstanceAPI.md#GetPowerFromServerInstance) | **Post** /api/v2/server-instances/{serverInstanceId}/actions/power-get | Get the power status of the Server Instance
[**GetPowerStatusBatch**](ServerInstanceAPI.md#GetPowerStatusBatch) | **Post** /api/v2/infrastructures/{infrastructureId}/actions/power-get | Gets power status of multiple servers
[**GetServerInstance**](ServerInstanceAPI.md#GetServerInstance) | **Get** /api/v2/server-instances/{serverInstanceId} | Get Server Instance details
[**GetServerInstanceConfig**](ServerInstanceAPI.md#GetServerInstanceConfig) | **Get** /api/v2/server-instances/{serverInstanceId}/config | Get Server Instance config details
[**GetServerInstanceCredentials**](ServerInstanceAPI.md#GetServerInstanceCredentials) | **Get** /api/v2/server-instances/{serverInstanceId}/credentials | Get Server Instance credentials
[**GetServerInstanceDrives**](ServerInstanceAPI.md#GetServerInstanceDrives) | **Get** /api/v2/server-instances/{serverInstanceId}/drives | Get Server Instance Drives
[**GetServerInstanceInterface**](ServerInstanceAPI.md#GetServerInstanceInterface) | **Get** /api/v2/server-instances/{serverInstanceId}/interfaces/{interfaceId} | Get Server Instance Interface details
[**GetServerInstanceInterfaces**](ServerInstanceAPI.md#GetServerInstanceInterfaces) | **Get** /api/v2/server-instances/{serverInstanceId}/interfaces | Get Server Instance Interfaces
[**GetServerInstanceOSInstallationData**](ServerInstanceAPI.md#GetServerInstanceOSInstallationData) | **Get** /api/v2/server-instances/{serverInstanceId}/os-installation-data | Get server instance OS installation data
[**GetServerInstanceStatistics**](ServerInstanceAPI.md#GetServerInstanceStatistics) | **Get** /api/v2/server-instances/statistics | Get Server Instance counters
[**GetServerInstanceVariables**](ServerInstanceAPI.md#GetServerInstanceVariables) | **Get** /api/v2/server-instances/{serverInstanceId}/variables | Get server instance variables
[**GetServerInstances**](ServerInstanceAPI.md#GetServerInstances) | **Get** /api/v2/server-instances | List Server Instances
[**ReinstallServerInstanceOS**](ServerInstanceAPI.md#ReinstallServerInstanceOS) | **Post** /api/v2/server-instances/{serverInstanceId}/actions/reinstall-os | Manage the flag to reinstall the operating system on the server
[**ResetServerInstance**](ServerInstanceAPI.md#ResetServerInstance) | **Post** /api/v2/server-instances/{serverInstanceId}/actions/reset | Reset a deployed server
[**SetPowerStatusBatch**](ServerInstanceAPI.md#SetPowerStatusBatch) | **Post** /api/v2/infrastructures/{infrastructureId}/actions/power-set | sets power status of multiple servers
[**SetPowerToServerInstance**](ServerInstanceAPI.md#SetPowerToServerInstance) | **Post** /api/v2/server-instances/{serverInstanceId}/actions/power-set | Set power to the Server Instance
[**UpdateServerInstanceConfig**](ServerInstanceAPI.md#UpdateServerInstanceConfig) | **Patch** /api/v2/server-instances/{serverInstanceId}/config | Update Server Instance configuration
[**UpdateServerInstanceInterfaceConfig**](ServerInstanceAPI.md#UpdateServerInstanceInterfaceConfig) | **Patch** /api/v2/server-instances/{serverInstanceId}/interfaces/{interfaceId}/config | Update Server Instance Interface configuration
[**UpdateServerInstanceMeta**](ServerInstanceAPI.md#UpdateServerInstanceMeta) | **Patch** /api/v2/server-instances/{serverInstanceId}/meta | Update an Server Instance meta information



## CreateServerInstance

> ServerInstance CreateServerInstance(ctx, infrastructureId).ServerInstanceCreate(serverInstanceCreate).Execute()

Add Server Instance to an infrastructure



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
	infrastructureId := int64(789) // int64 | 
	serverInstanceCreate := *openapiclient.NewServerInstanceCreate() // ServerInstanceCreate | The Server Instance to create

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ServerInstanceAPI.CreateServerInstance(context.Background(), infrastructureId).ServerInstanceCreate(serverInstanceCreate).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ServerInstanceAPI.CreateServerInstance``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `CreateServerInstance`: ServerInstance
	fmt.Fprintf(os.Stdout, "Response from `ServerInstanceAPI.CreateServerInstance`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**infrastructureId** | **int64** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateServerInstanceRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **serverInstanceCreate** | [**ServerInstanceCreate**](ServerInstanceCreate.md) | The Server Instance to create | 

### Return type

[**ServerInstance**](ServerInstance.md)

### Authorization

[apiToken](../README.md#apiToken), [JWT](../README.md#JWT)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## DeleteServerInstance

> DeleteServerInstance(ctx, serverInstanceId).IfMatch(ifMatch).Execute()

Delete Server Instance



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
	serverInstanceId := int64(789) // int64 | 
	ifMatch := "ifMatch_example" // string | Entity tag (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	r, err := apiClient.ServerInstanceAPI.DeleteServerInstance(context.Background(), serverInstanceId).IfMatch(ifMatch).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ServerInstanceAPI.DeleteServerInstance``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**serverInstanceId** | **int64** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiDeleteServerInstanceRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **ifMatch** | **string** | Entity tag | 

### Return type

 (empty response body)

### Authorization

[apiToken](../README.md#apiToken), [JWT](../README.md#JWT)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetInfrastructureServerInstances

> ServerInstancePaginatedList GetInfrastructureServerInstances(ctx, infrastructureId).Page(page).Limit(limit).FilterInfrastructureId(filterInfrastructureId).FilterGroupId(filterGroupId).FilterServerId(filterServerId).FilterServiceStatus(filterServiceStatus).FilterOsTemplateId(filterOsTemplateId).FilterConfigServerId(filterConfigServerId).FilterConfigOsTemplateId(filterConfigOsTemplateId).FilterConfigDeployStatus(filterConfigDeployStatus).FilterConfigDeployType(filterConfigDeployType).FilterConfigDeploySkip(filterConfigDeploySkip).SortBy(sortBy).Search(search).SearchBy(searchBy).Execute()

List Server Instances for an infrastructure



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
	infrastructureId := int64(789) // int64 | 
	page := float32(8.14) // float32 | Page number to retrieve. If you provide invalid value the default page number will applied  **Example:** 1   **Default Value:** 1   (optional)
	limit := float32(8.14) // float32 | Number of records per page.   **Example:** 20    **Default Value:** 20    **Max Value:** 100   If provided value is greater than max value, max value will be applied.  (optional)
	filterInfrastructureId := []string{"Inner_example"} // []string | Filter by infrastructureId query param.  **Format:** filter.infrastructureId={$not}:OPERATION:VALUE    **Example:** filter.infrastructureId=$eq:John Doe&filter.infrastructureId=$in:John Doe  **Available Operations** - $eq  - $in  - $and  - $or (optional)
	filterGroupId := []string{"Inner_example"} // []string | Filter by groupId query param.  **Format:** filter.groupId={$not}:OPERATION:VALUE    **Example:** filter.groupId=$eq:John Doe&filter.groupId=$in:John Doe  **Available Operations** - $eq  - $in  - $and  - $or (optional)
	filterServerId := []string{"Inner_example"} // []string | Filter by serverId query param.  **Format:** filter.serverId={$not}:OPERATION:VALUE    **Example:** filter.serverId=$eq:John Doe&filter.serverId=$in:John Doe  **Available Operations** - $eq  - $in  - $null  - $not  - $and  - $or (optional)
	filterServiceStatus := []string{"Inner_example"} // []string | Filter by serviceStatus query param.  **Format:** filter.serviceStatus={$not}:OPERATION:VALUE    **Example:** filter.serviceStatus=$eq:John Doe&filter.serviceStatus=$in:John Doe  **Available Operations** - $eq  - $in  - $not  - $and  - $or (optional)
	filterOsTemplateId := []string{"Inner_example"} // []string | Filter by osTemplateId query param.  **Format:** filter.osTemplateId={$not}:OPERATION:VALUE    **Example:** filter.osTemplateId=$eq:John Doe&filter.osTemplateId=$in:John Doe  **Available Operations** - $eq  - $in  - $null  - $not  - $and  - $or (optional)
	filterConfigServerId := []string{"Inner_example"} // []string | Filter by config.serverId query param.  **Format:** filter.config.serverId={$not}:OPERATION:VALUE    **Example:** filter.config.serverId=$eq:John Doe&filter.config.serverId=$in:John Doe  **Available Operations** - $eq  - $in  - $null  - $not  - $and  - $or (optional)
	filterConfigOsTemplateId := []string{"Inner_example"} // []string | Filter by config.osTemplateId query param.  **Format:** filter.config.osTemplateId={$not}:OPERATION:VALUE    **Example:** filter.config.osTemplateId=$eq:John Doe&filter.config.osTemplateId=$in:John Doe  **Available Operations** - $eq  - $in  - $null  - $not  - $and  - $or (optional)
	filterConfigDeployStatus := []string{"Inner_example"} // []string | Filter by config.deployStatus query param.  **Format:** filter.config.deployStatus={$not}:OPERATION:VALUE    **Example:** filter.config.deployStatus=$eq:John Doe&filter.config.deployStatus=$in:John Doe  **Available Operations** - $eq  - $in  - $not  - $and  - $or (optional)
	filterConfigDeployType := []string{"Inner_example"} // []string | Filter by config.deployType query param.  **Format:** filter.config.deployType={$not}:OPERATION:VALUE    **Example:** filter.config.deployType=$eq:John Doe&filter.config.deployType=$in:John Doe  **Available Operations** - $eq  - $in  - $not  - $and  - $or (optional)
	filterConfigDeploySkip := []string{"Inner_example"} // []string | Filter by config.deploySkip query param.  **Format:** filter.config.deploySkip={$not}:OPERATION:VALUE    **Example:** filter.config.deploySkip=$null:John Doe  **Available Operations** - $null  - $not  - $and  - $or (optional)
	sortBy := []string{"SortBy_example"} // []string | Parameter to sort by. To sort by multiple fields, just provide query param multiple types. The order in url defines an order of sorting  **Format:** {fieldName}:{DIRECTION}   **Example:** sortBy=id:DESC&sortBy=label:DESC   **Default Value:** id:DESC  **Available Fields** - id  - label  (optional)
	search := "search_example" // string | Search term to filter result values  **Example:** John   **Default Value:** No default value   (optional)
	searchBy := []string{"Inner_example"} // []string | List of fields to search by term to filter result values  **Example:** label   **Default Value:** By default all fields mentioned below will be used to search by term  **Available Fields** - label  (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ServerInstanceAPI.GetInfrastructureServerInstances(context.Background(), infrastructureId).Page(page).Limit(limit).FilterInfrastructureId(filterInfrastructureId).FilterGroupId(filterGroupId).FilterServerId(filterServerId).FilterServiceStatus(filterServiceStatus).FilterOsTemplateId(filterOsTemplateId).FilterConfigServerId(filterConfigServerId).FilterConfigOsTemplateId(filterConfigOsTemplateId).FilterConfigDeployStatus(filterConfigDeployStatus).FilterConfigDeployType(filterConfigDeployType).FilterConfigDeploySkip(filterConfigDeploySkip).SortBy(sortBy).Search(search).SearchBy(searchBy).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ServerInstanceAPI.GetInfrastructureServerInstances``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetInfrastructureServerInstances`: ServerInstancePaginatedList
	fmt.Fprintf(os.Stdout, "Response from `ServerInstanceAPI.GetInfrastructureServerInstances`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**infrastructureId** | **int64** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetInfrastructureServerInstancesRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **page** | **float32** | Page number to retrieve. If you provide invalid value the default page number will applied  **Example:** 1   **Default Value:** 1   | 
 **limit** | **float32** | Number of records per page.   **Example:** 20    **Default Value:** 20    **Max Value:** 100   If provided value is greater than max value, max value will be applied.  | 
 **filterInfrastructureId** | **[]string** | Filter by infrastructureId query param.  **Format:** filter.infrastructureId&#x3D;{$not}:OPERATION:VALUE    **Example:** filter.infrastructureId&#x3D;$eq:John Doe&amp;filter.infrastructureId&#x3D;$in:John Doe  **Available Operations** - $eq  - $in  - $and  - $or | 
 **filterGroupId** | **[]string** | Filter by groupId query param.  **Format:** filter.groupId&#x3D;{$not}:OPERATION:VALUE    **Example:** filter.groupId&#x3D;$eq:John Doe&amp;filter.groupId&#x3D;$in:John Doe  **Available Operations** - $eq  - $in  - $and  - $or | 
 **filterServerId** | **[]string** | Filter by serverId query param.  **Format:** filter.serverId&#x3D;{$not}:OPERATION:VALUE    **Example:** filter.serverId&#x3D;$eq:John Doe&amp;filter.serverId&#x3D;$in:John Doe  **Available Operations** - $eq  - $in  - $null  - $not  - $and  - $or | 
 **filterServiceStatus** | **[]string** | Filter by serviceStatus query param.  **Format:** filter.serviceStatus&#x3D;{$not}:OPERATION:VALUE    **Example:** filter.serviceStatus&#x3D;$eq:John Doe&amp;filter.serviceStatus&#x3D;$in:John Doe  **Available Operations** - $eq  - $in  - $not  - $and  - $or | 
 **filterOsTemplateId** | **[]string** | Filter by osTemplateId query param.  **Format:** filter.osTemplateId&#x3D;{$not}:OPERATION:VALUE    **Example:** filter.osTemplateId&#x3D;$eq:John Doe&amp;filter.osTemplateId&#x3D;$in:John Doe  **Available Operations** - $eq  - $in  - $null  - $not  - $and  - $or | 
 **filterConfigServerId** | **[]string** | Filter by config.serverId query param.  **Format:** filter.config.serverId&#x3D;{$not}:OPERATION:VALUE    **Example:** filter.config.serverId&#x3D;$eq:John Doe&amp;filter.config.serverId&#x3D;$in:John Doe  **Available Operations** - $eq  - $in  - $null  - $not  - $and  - $or | 
 **filterConfigOsTemplateId** | **[]string** | Filter by config.osTemplateId query param.  **Format:** filter.config.osTemplateId&#x3D;{$not}:OPERATION:VALUE    **Example:** filter.config.osTemplateId&#x3D;$eq:John Doe&amp;filter.config.osTemplateId&#x3D;$in:John Doe  **Available Operations** - $eq  - $in  - $null  - $not  - $and  - $or | 
 **filterConfigDeployStatus** | **[]string** | Filter by config.deployStatus query param.  **Format:** filter.config.deployStatus&#x3D;{$not}:OPERATION:VALUE    **Example:** filter.config.deployStatus&#x3D;$eq:John Doe&amp;filter.config.deployStatus&#x3D;$in:John Doe  **Available Operations** - $eq  - $in  - $not  - $and  - $or | 
 **filterConfigDeployType** | **[]string** | Filter by config.deployType query param.  **Format:** filter.config.deployType&#x3D;{$not}:OPERATION:VALUE    **Example:** filter.config.deployType&#x3D;$eq:John Doe&amp;filter.config.deployType&#x3D;$in:John Doe  **Available Operations** - $eq  - $in  - $not  - $and  - $or | 
 **filterConfigDeploySkip** | **[]string** | Filter by config.deploySkip query param.  **Format:** filter.config.deploySkip&#x3D;{$not}:OPERATION:VALUE    **Example:** filter.config.deploySkip&#x3D;$null:John Doe  **Available Operations** - $null  - $not  - $and  - $or | 
 **sortBy** | **[]string** | Parameter to sort by. To sort by multiple fields, just provide query param multiple types. The order in url defines an order of sorting  **Format:** {fieldName}:{DIRECTION}   **Example:** sortBy&#x3D;id:DESC&amp;sortBy&#x3D;label:DESC   **Default Value:** id:DESC  **Available Fields** - id  - label  | 
 **search** | **string** | Search term to filter result values  **Example:** John   **Default Value:** No default value   | 
 **searchBy** | **[]string** | List of fields to search by term to filter result values  **Example:** label   **Default Value:** By default all fields mentioned below will be used to search by term  **Available Fields** - label  | 

### Return type

[**ServerInstancePaginatedList**](ServerInstancePaginatedList.md)

### Authorization

[apiToken](../README.md#apiToken), [JWT](../README.md#JWT)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetPowerFromServerInstance

> string GetPowerFromServerInstance(ctx, serverInstanceId).Execute()

Get the power status of the Server Instance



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
	serverInstanceId := int64(789) // int64 | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ServerInstanceAPI.GetPowerFromServerInstance(context.Background(), serverInstanceId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ServerInstanceAPI.GetPowerFromServerInstance``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetPowerFromServerInstance`: string
	fmt.Fprintf(os.Stdout, "Response from `ServerInstanceAPI.GetPowerFromServerInstance`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**serverInstanceId** | **int64** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetPowerFromServerInstanceRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**string**

### Authorization

[apiToken](../README.md#apiToken), [JWT](../README.md#JWT)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetPowerStatusBatch

> map[string]string GetPowerStatusBatch(ctx, infrastructureId).RequestBody(requestBody).Execute()

Gets power status of multiple servers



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
	infrastructureId := int64(789) // int64 | 
	requestBody := []string{"Property_example"} // []string | The list of server instance ids

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ServerInstanceAPI.GetPowerStatusBatch(context.Background(), infrastructureId).RequestBody(requestBody).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ServerInstanceAPI.GetPowerStatusBatch``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetPowerStatusBatch`: map[string]string
	fmt.Fprintf(os.Stdout, "Response from `ServerInstanceAPI.GetPowerStatusBatch`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**infrastructureId** | **int64** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetPowerStatusBatchRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **requestBody** | **[]string** | The list of server instance ids | 

### Return type

**map[string]string**

### Authorization

[apiToken](../README.md#apiToken), [JWT](../README.md#JWT)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetServerInstance

> ServerInstance GetServerInstance(ctx, serverInstanceId).Execute()

Get Server Instance details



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
	serverInstanceId := int64(789) // int64 | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ServerInstanceAPI.GetServerInstance(context.Background(), serverInstanceId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ServerInstanceAPI.GetServerInstance``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetServerInstance`: ServerInstance
	fmt.Fprintf(os.Stdout, "Response from `ServerInstanceAPI.GetServerInstance`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**serverInstanceId** | **int64** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetServerInstanceRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**ServerInstance**](ServerInstance.md)

### Authorization

[apiToken](../README.md#apiToken), [JWT](../README.md#JWT)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetServerInstanceConfig

> ServerInstanceConfiguration GetServerInstanceConfig(ctx, serverInstanceId).Execute()

Get Server Instance config details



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
	serverInstanceId := int64(789) // int64 | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ServerInstanceAPI.GetServerInstanceConfig(context.Background(), serverInstanceId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ServerInstanceAPI.GetServerInstanceConfig``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetServerInstanceConfig`: ServerInstanceConfiguration
	fmt.Fprintf(os.Stdout, "Response from `ServerInstanceAPI.GetServerInstanceConfig`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**serverInstanceId** | **int64** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetServerInstanceConfigRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**ServerInstanceConfiguration**](ServerInstanceConfiguration.md)

### Authorization

[apiToken](../README.md#apiToken), [JWT](../README.md#JWT)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetServerInstanceCredentials

> ServerInstanceCredentials GetServerInstanceCredentials(ctx, serverInstanceId).Execute()

Get Server Instance credentials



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
	serverInstanceId := int64(789) // int64 | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ServerInstanceAPI.GetServerInstanceCredentials(context.Background(), serverInstanceId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ServerInstanceAPI.GetServerInstanceCredentials``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetServerInstanceCredentials`: ServerInstanceCredentials
	fmt.Fprintf(os.Stdout, "Response from `ServerInstanceAPI.GetServerInstanceCredentials`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**serverInstanceId** | **int64** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetServerInstanceCredentialsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**ServerInstanceCredentials**](ServerInstanceCredentials.md)

### Authorization

[apiToken](../README.md#apiToken), [JWT](../README.md#JWT)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetServerInstanceDrives

> DriveList GetServerInstanceDrives(ctx, serverInstanceId).Execute()

Get Server Instance Drives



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
	serverInstanceId := int64(789) // int64 | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ServerInstanceAPI.GetServerInstanceDrives(context.Background(), serverInstanceId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ServerInstanceAPI.GetServerInstanceDrives``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetServerInstanceDrives`: DriveList
	fmt.Fprintf(os.Stdout, "Response from `ServerInstanceAPI.GetServerInstanceDrives`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**serverInstanceId** | **int64** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetServerInstanceDrivesRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**DriveList**](DriveList.md)

### Authorization

[apiToken](../README.md#apiToken), [JWT](../README.md#JWT)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetServerInstanceInterface

> ServerInstanceInterface GetServerInstanceInterface(ctx, serverInstanceId, interfaceId).Execute()

Get Server Instance Interface details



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
	serverInstanceId := int64(789) // int64 | 
	interfaceId := int64(789) // int64 | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ServerInstanceAPI.GetServerInstanceInterface(context.Background(), serverInstanceId, interfaceId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ServerInstanceAPI.GetServerInstanceInterface``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetServerInstanceInterface`: ServerInstanceInterface
	fmt.Fprintf(os.Stdout, "Response from `ServerInstanceAPI.GetServerInstanceInterface`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**serverInstanceId** | **int64** |  | 
**interfaceId** | **int64** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetServerInstanceInterfaceRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------



### Return type

[**ServerInstanceInterface**](ServerInstanceInterface.md)

### Authorization

[apiToken](../README.md#apiToken), [JWT](../README.md#JWT)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetServerInstanceInterfaces

> ServerInstanceInterfacePaginatedList GetServerInstanceInterfaces(ctx, serverInstanceId).Page(page).Limit(limit).FilterInfrastructureId(filterInfrastructureId).FilterServiceStatus(filterServiceStatus).FilterConfigDeployStatus(filterConfigDeployStatus).FilterConfigDeployType(filterConfigDeployType).SortBy(sortBy).Search(search).SearchBy(searchBy).Execute()

Get Server Instance Interfaces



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
	serverInstanceId := int64(789) // int64 | 
	page := float32(8.14) // float32 | Page number to retrieve. If you provide invalid value the default page number will applied  **Example:** 1   **Default Value:** 1   (optional)
	limit := float32(8.14) // float32 | Number of records per page.   **Example:** 20    **Default Value:** 20    **Max Value:** 100   If provided value is greater than max value, max value will be applied.  (optional)
	filterInfrastructureId := []string{"Inner_example"} // []string | Filter by infrastructureId query param.  **Format:** filter.infrastructureId={$not}:OPERATION:VALUE    **Example:** filter.infrastructureId=$eq:John Doe  **Available Operations** - $eq  - $and  - $or (optional)
	filterServiceStatus := []string{"Inner_example"} // []string | Filter by serviceStatus query param.  **Format:** filter.serviceStatus={$not}:OPERATION:VALUE    **Example:** filter.serviceStatus=$eq:John Doe  **Available Operations** - $eq  - $and  - $or (optional)
	filterConfigDeployStatus := []string{"Inner_example"} // []string | Filter by config.deployStatus query param.  **Format:** filter.config.deployStatus={$not}:OPERATION:VALUE    **Example:** filter.config.deployStatus=$eq:John Doe&filter.config.deployStatus=$in:John Doe  **Available Operations** - $eq  - $in  - $and  - $or (optional)
	filterConfigDeployType := []string{"Inner_example"} // []string | Filter by config.deployType query param.  **Format:** filter.config.deployType={$not}:OPERATION:VALUE    **Example:** filter.config.deployType=$eq:John Doe&filter.config.deployType=$in:John Doe  **Available Operations** - $eq  - $in  - $and  - $or (optional)
	sortBy := []string{"SortBy_example"} // []string | Parameter to sort by. To sort by multiple fields, just provide query param multiple types. The order in url defines an order of sorting  **Format:** {fieldName}:{DIRECTION}   **Example:** sortBy=id:DESC&sortBy=infrastructureId:DESC   **Default Value:** id:DESC  **Available Fields** - id  - infrastructureId  - serviceStatus  - config.deployStatus  - config.deployType  (optional)
	search := "search_example" // string | Search term to filter result values  **Example:** John   **Default Value:** No default value   (optional)
	searchBy := []string{"Inner_example"} // []string | List of fields to search by term to filter result values  **Example:** id,label,subdomain,subdomainPermanent,infrastructureId   **Default Value:** By default all fields mentioned below will be used to search by term  **Available Fields** - id  - label  - subdomain  - subdomainPermanent  - infrastructureId  - serviceStatus  - config.deployStatus  - config.deployType  (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ServerInstanceAPI.GetServerInstanceInterfaces(context.Background(), serverInstanceId).Page(page).Limit(limit).FilterInfrastructureId(filterInfrastructureId).FilterServiceStatus(filterServiceStatus).FilterConfigDeployStatus(filterConfigDeployStatus).FilterConfigDeployType(filterConfigDeployType).SortBy(sortBy).Search(search).SearchBy(searchBy).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ServerInstanceAPI.GetServerInstanceInterfaces``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetServerInstanceInterfaces`: ServerInstanceInterfacePaginatedList
	fmt.Fprintf(os.Stdout, "Response from `ServerInstanceAPI.GetServerInstanceInterfaces`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**serverInstanceId** | **int64** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetServerInstanceInterfacesRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **page** | **float32** | Page number to retrieve. If you provide invalid value the default page number will applied  **Example:** 1   **Default Value:** 1   | 
 **limit** | **float32** | Number of records per page.   **Example:** 20    **Default Value:** 20    **Max Value:** 100   If provided value is greater than max value, max value will be applied.  | 
 **filterInfrastructureId** | **[]string** | Filter by infrastructureId query param.  **Format:** filter.infrastructureId&#x3D;{$not}:OPERATION:VALUE    **Example:** filter.infrastructureId&#x3D;$eq:John Doe  **Available Operations** - $eq  - $and  - $or | 
 **filterServiceStatus** | **[]string** | Filter by serviceStatus query param.  **Format:** filter.serviceStatus&#x3D;{$not}:OPERATION:VALUE    **Example:** filter.serviceStatus&#x3D;$eq:John Doe  **Available Operations** - $eq  - $and  - $or | 
 **filterConfigDeployStatus** | **[]string** | Filter by config.deployStatus query param.  **Format:** filter.config.deployStatus&#x3D;{$not}:OPERATION:VALUE    **Example:** filter.config.deployStatus&#x3D;$eq:John Doe&amp;filter.config.deployStatus&#x3D;$in:John Doe  **Available Operations** - $eq  - $in  - $and  - $or | 
 **filterConfigDeployType** | **[]string** | Filter by config.deployType query param.  **Format:** filter.config.deployType&#x3D;{$not}:OPERATION:VALUE    **Example:** filter.config.deployType&#x3D;$eq:John Doe&amp;filter.config.deployType&#x3D;$in:John Doe  **Available Operations** - $eq  - $in  - $and  - $or | 
 **sortBy** | **[]string** | Parameter to sort by. To sort by multiple fields, just provide query param multiple types. The order in url defines an order of sorting  **Format:** {fieldName}:{DIRECTION}   **Example:** sortBy&#x3D;id:DESC&amp;sortBy&#x3D;infrastructureId:DESC   **Default Value:** id:DESC  **Available Fields** - id  - infrastructureId  - serviceStatus  - config.deployStatus  - config.deployType  | 
 **search** | **string** | Search term to filter result values  **Example:** John   **Default Value:** No default value   | 
 **searchBy** | **[]string** | List of fields to search by term to filter result values  **Example:** id,label,subdomain,subdomainPermanent,infrastructureId   **Default Value:** By default all fields mentioned below will be used to search by term  **Available Fields** - id  - label  - subdomain  - subdomainPermanent  - infrastructureId  - serviceStatus  - config.deployStatus  - config.deployType  | 

### Return type

[**ServerInstanceInterfacePaginatedList**](ServerInstanceInterfacePaginatedList.md)

### Authorization

[apiToken](../README.md#apiToken), [JWT](../README.md#JWT)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetServerInstanceOSInstallationData

> ServerInstanceContextOSInstallationData GetServerInstanceOSInstallationData(ctx, serverInstanceId).RemoveEmpty(removeEmpty).Usage(usage).Execute()

Get server instance OS installation data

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
	serverInstanceId := int64(789) // int64 | 
	removeEmpty := int32(56) // int32 | Remove empty fields from the response (optional)
	usage := openapiclient.VariableUsageType("HTTPRequest") // VariableUsageType | Filter by variable usage (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ServerInstanceAPI.GetServerInstanceOSInstallationData(context.Background(), serverInstanceId).RemoveEmpty(removeEmpty).Usage(usage).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ServerInstanceAPI.GetServerInstanceOSInstallationData``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetServerInstanceOSInstallationData`: ServerInstanceContextOSInstallationData
	fmt.Fprintf(os.Stdout, "Response from `ServerInstanceAPI.GetServerInstanceOSInstallationData`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**serverInstanceId** | **int64** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetServerInstanceOSInstallationDataRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **removeEmpty** | **int32** | Remove empty fields from the response | 
 **usage** | [**VariableUsageType**](VariableUsageType.md) | Filter by variable usage | 

### Return type

[**ServerInstanceContextOSInstallationData**](ServerInstanceContextOSInstallationData.md)

### Authorization

[apiToken](../README.md#apiToken), [JWT](../README.md#JWT)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetServerInstanceStatistics

> ServerInstanceStatistics GetServerInstanceStatistics(ctx).Execute()

Get Server Instance counters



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

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ServerInstanceAPI.GetServerInstanceStatistics(context.Background()).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ServerInstanceAPI.GetServerInstanceStatistics``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetServerInstanceStatistics`: ServerInstanceStatistics
	fmt.Fprintf(os.Stdout, "Response from `ServerInstanceAPI.GetServerInstanceStatistics`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiGetServerInstanceStatisticsRequest struct via the builder pattern


### Return type

[**ServerInstanceStatistics**](ServerInstanceStatistics.md)

### Authorization

[apiToken](../README.md#apiToken), [JWT](../README.md#JWT)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetServerInstanceVariables

> ServerInstanceContextVariables GetServerInstanceVariables(ctx, serverInstanceId).Usage(usage).Execute()

Get server instance variables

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
	serverInstanceId := int64(789) // int64 | 
	usage := openapiclient.VariableUsageType("HTTPRequest") // VariableUsageType | Filter by variable usage (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ServerInstanceAPI.GetServerInstanceVariables(context.Background(), serverInstanceId).Usage(usage).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ServerInstanceAPI.GetServerInstanceVariables``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetServerInstanceVariables`: ServerInstanceContextVariables
	fmt.Fprintf(os.Stdout, "Response from `ServerInstanceAPI.GetServerInstanceVariables`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**serverInstanceId** | **int64** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetServerInstanceVariablesRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **usage** | [**VariableUsageType**](VariableUsageType.md) | Filter by variable usage | 

### Return type

[**ServerInstanceContextVariables**](ServerInstanceContextVariables.md)

### Authorization

[apiToken](../README.md#apiToken), [JWT](../README.md#JWT)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetServerInstances

> ServerInstancePaginatedList GetServerInstances(ctx).Page(page).Limit(limit).FilterInfrastructureId(filterInfrastructureId).FilterGroupId(filterGroupId).FilterServerId(filterServerId).FilterServiceStatus(filterServiceStatus).FilterOsTemplateId(filterOsTemplateId).FilterConfigServerId(filterConfigServerId).FilterConfigOsTemplateId(filterConfigOsTemplateId).FilterConfigDeployStatus(filterConfigDeployStatus).FilterConfigDeployType(filterConfigDeployType).FilterConfigDeploySkip(filterConfigDeploySkip).SortBy(sortBy).Search(search).SearchBy(searchBy).Execute()

List Server Instances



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
	filterInfrastructureId := []string{"Inner_example"} // []string | Filter by infrastructureId query param.  **Format:** filter.infrastructureId={$not}:OPERATION:VALUE    **Example:** filter.infrastructureId=$eq:John Doe&filter.infrastructureId=$in:John Doe  **Available Operations** - $eq  - $in  - $and  - $or (optional)
	filterGroupId := []string{"Inner_example"} // []string | Filter by groupId query param.  **Format:** filter.groupId={$not}:OPERATION:VALUE    **Example:** filter.groupId=$eq:John Doe&filter.groupId=$in:John Doe  **Available Operations** - $eq  - $in  - $and  - $or (optional)
	filterServerId := []string{"Inner_example"} // []string | Filter by serverId query param.  **Format:** filter.serverId={$not}:OPERATION:VALUE    **Example:** filter.serverId=$eq:John Doe&filter.serverId=$in:John Doe  **Available Operations** - $eq  - $in  - $null  - $not  - $and  - $or (optional)
	filterServiceStatus := []string{"Inner_example"} // []string | Filter by serviceStatus query param.  **Format:** filter.serviceStatus={$not}:OPERATION:VALUE    **Example:** filter.serviceStatus=$eq:John Doe&filter.serviceStatus=$in:John Doe  **Available Operations** - $eq  - $in  - $not  - $and  - $or (optional)
	filterOsTemplateId := []string{"Inner_example"} // []string | Filter by osTemplateId query param.  **Format:** filter.osTemplateId={$not}:OPERATION:VALUE    **Example:** filter.osTemplateId=$eq:John Doe&filter.osTemplateId=$in:John Doe  **Available Operations** - $eq  - $in  - $null  - $not  - $and  - $or (optional)
	filterConfigServerId := []string{"Inner_example"} // []string | Filter by config.serverId query param.  **Format:** filter.config.serverId={$not}:OPERATION:VALUE    **Example:** filter.config.serverId=$eq:John Doe&filter.config.serverId=$in:John Doe  **Available Operations** - $eq  - $in  - $null  - $not  - $and  - $or (optional)
	filterConfigOsTemplateId := []string{"Inner_example"} // []string | Filter by config.osTemplateId query param.  **Format:** filter.config.osTemplateId={$not}:OPERATION:VALUE    **Example:** filter.config.osTemplateId=$eq:John Doe&filter.config.osTemplateId=$in:John Doe  **Available Operations** - $eq  - $in  - $null  - $not  - $and  - $or (optional)
	filterConfigDeployStatus := []string{"Inner_example"} // []string | Filter by config.deployStatus query param.  **Format:** filter.config.deployStatus={$not}:OPERATION:VALUE    **Example:** filter.config.deployStatus=$eq:John Doe&filter.config.deployStatus=$in:John Doe  **Available Operations** - $eq  - $in  - $not  - $and  - $or (optional)
	filterConfigDeployType := []string{"Inner_example"} // []string | Filter by config.deployType query param.  **Format:** filter.config.deployType={$not}:OPERATION:VALUE    **Example:** filter.config.deployType=$eq:John Doe&filter.config.deployType=$in:John Doe  **Available Operations** - $eq  - $in  - $not  - $and  - $or (optional)
	filterConfigDeploySkip := []string{"Inner_example"} // []string | Filter by config.deploySkip query param.  **Format:** filter.config.deploySkip={$not}:OPERATION:VALUE    **Example:** filter.config.deploySkip=$null:John Doe  **Available Operations** - $null  - $not  - $and  - $or (optional)
	sortBy := []string{"SortBy_example"} // []string | Parameter to sort by. To sort by multiple fields, just provide query param multiple types. The order in url defines an order of sorting  **Format:** {fieldName}:{DIRECTION}   **Example:** sortBy=id:DESC&sortBy=label:DESC   **Default Value:** id:DESC  **Available Fields** - id  - label  (optional)
	search := "search_example" // string | Search term to filter result values  **Example:** John   **Default Value:** No default value   (optional)
	searchBy := []string{"Inner_example"} // []string | List of fields to search by term to filter result values  **Example:** label   **Default Value:** By default all fields mentioned below will be used to search by term  **Available Fields** - label  (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ServerInstanceAPI.GetServerInstances(context.Background()).Page(page).Limit(limit).FilterInfrastructureId(filterInfrastructureId).FilterGroupId(filterGroupId).FilterServerId(filterServerId).FilterServiceStatus(filterServiceStatus).FilterOsTemplateId(filterOsTemplateId).FilterConfigServerId(filterConfigServerId).FilterConfigOsTemplateId(filterConfigOsTemplateId).FilterConfigDeployStatus(filterConfigDeployStatus).FilterConfigDeployType(filterConfigDeployType).FilterConfigDeploySkip(filterConfigDeploySkip).SortBy(sortBy).Search(search).SearchBy(searchBy).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ServerInstanceAPI.GetServerInstances``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetServerInstances`: ServerInstancePaginatedList
	fmt.Fprintf(os.Stdout, "Response from `ServerInstanceAPI.GetServerInstances`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiGetServerInstancesRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **page** | **float32** | Page number to retrieve. If you provide invalid value the default page number will applied  **Example:** 1   **Default Value:** 1   | 
 **limit** | **float32** | Number of records per page.   **Example:** 20    **Default Value:** 20    **Max Value:** 100   If provided value is greater than max value, max value will be applied.  | 
 **filterInfrastructureId** | **[]string** | Filter by infrastructureId query param.  **Format:** filter.infrastructureId&#x3D;{$not}:OPERATION:VALUE    **Example:** filter.infrastructureId&#x3D;$eq:John Doe&amp;filter.infrastructureId&#x3D;$in:John Doe  **Available Operations** - $eq  - $in  - $and  - $or | 
 **filterGroupId** | **[]string** | Filter by groupId query param.  **Format:** filter.groupId&#x3D;{$not}:OPERATION:VALUE    **Example:** filter.groupId&#x3D;$eq:John Doe&amp;filter.groupId&#x3D;$in:John Doe  **Available Operations** - $eq  - $in  - $and  - $or | 
 **filterServerId** | **[]string** | Filter by serverId query param.  **Format:** filter.serverId&#x3D;{$not}:OPERATION:VALUE    **Example:** filter.serverId&#x3D;$eq:John Doe&amp;filter.serverId&#x3D;$in:John Doe  **Available Operations** - $eq  - $in  - $null  - $not  - $and  - $or | 
 **filterServiceStatus** | **[]string** | Filter by serviceStatus query param.  **Format:** filter.serviceStatus&#x3D;{$not}:OPERATION:VALUE    **Example:** filter.serviceStatus&#x3D;$eq:John Doe&amp;filter.serviceStatus&#x3D;$in:John Doe  **Available Operations** - $eq  - $in  - $not  - $and  - $or | 
 **filterOsTemplateId** | **[]string** | Filter by osTemplateId query param.  **Format:** filter.osTemplateId&#x3D;{$not}:OPERATION:VALUE    **Example:** filter.osTemplateId&#x3D;$eq:John Doe&amp;filter.osTemplateId&#x3D;$in:John Doe  **Available Operations** - $eq  - $in  - $null  - $not  - $and  - $or | 
 **filterConfigServerId** | **[]string** | Filter by config.serverId query param.  **Format:** filter.config.serverId&#x3D;{$not}:OPERATION:VALUE    **Example:** filter.config.serverId&#x3D;$eq:John Doe&amp;filter.config.serverId&#x3D;$in:John Doe  **Available Operations** - $eq  - $in  - $null  - $not  - $and  - $or | 
 **filterConfigOsTemplateId** | **[]string** | Filter by config.osTemplateId query param.  **Format:** filter.config.osTemplateId&#x3D;{$not}:OPERATION:VALUE    **Example:** filter.config.osTemplateId&#x3D;$eq:John Doe&amp;filter.config.osTemplateId&#x3D;$in:John Doe  **Available Operations** - $eq  - $in  - $null  - $not  - $and  - $or | 
 **filterConfigDeployStatus** | **[]string** | Filter by config.deployStatus query param.  **Format:** filter.config.deployStatus&#x3D;{$not}:OPERATION:VALUE    **Example:** filter.config.deployStatus&#x3D;$eq:John Doe&amp;filter.config.deployStatus&#x3D;$in:John Doe  **Available Operations** - $eq  - $in  - $not  - $and  - $or | 
 **filterConfigDeployType** | **[]string** | Filter by config.deployType query param.  **Format:** filter.config.deployType&#x3D;{$not}:OPERATION:VALUE    **Example:** filter.config.deployType&#x3D;$eq:John Doe&amp;filter.config.deployType&#x3D;$in:John Doe  **Available Operations** - $eq  - $in  - $not  - $and  - $or | 
 **filterConfigDeploySkip** | **[]string** | Filter by config.deploySkip query param.  **Format:** filter.config.deploySkip&#x3D;{$not}:OPERATION:VALUE    **Example:** filter.config.deploySkip&#x3D;$null:John Doe  **Available Operations** - $null  - $not  - $and  - $or | 
 **sortBy** | **[]string** | Parameter to sort by. To sort by multiple fields, just provide query param multiple types. The order in url defines an order of sorting  **Format:** {fieldName}:{DIRECTION}   **Example:** sortBy&#x3D;id:DESC&amp;sortBy&#x3D;label:DESC   **Default Value:** id:DESC  **Available Fields** - id  - label  | 
 **search** | **string** | Search term to filter result values  **Example:** John   **Default Value:** No default value   | 
 **searchBy** | **[]string** | List of fields to search by term to filter result values  **Example:** label   **Default Value:** By default all fields mentioned below will be used to search by term  **Available Fields** - label  | 

### Return type

[**ServerInstancePaginatedList**](ServerInstancePaginatedList.md)

### Authorization

[apiToken](../README.md#apiToken), [JWT](../README.md#JWT)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ReinstallServerInstanceOS

> ReinstallServerInstanceOS(ctx, serverInstanceId).ServerInstanceReinstallOS(serverInstanceReinstallOS).IfMatch(ifMatch).Execute()

Manage the flag to reinstall the operating system on the server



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
	serverInstanceId := int64(789) // int64 | 
	serverInstanceReinstallOS := *openapiclient.NewServerInstanceReinstallOS(false, false) // ServerInstanceReinstallOS | reinstall OS options
	ifMatch := "ifMatch_example" // string | Entity tag (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	r, err := apiClient.ServerInstanceAPI.ReinstallServerInstanceOS(context.Background(), serverInstanceId).ServerInstanceReinstallOS(serverInstanceReinstallOS).IfMatch(ifMatch).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ServerInstanceAPI.ReinstallServerInstanceOS``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**serverInstanceId** | **int64** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiReinstallServerInstanceOSRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **serverInstanceReinstallOS** | [**ServerInstanceReinstallOS**](ServerInstanceReinstallOS.md) | reinstall OS options | 
 **ifMatch** | **string** | Entity tag | 

### Return type

 (empty response body)

### Authorization

[apiToken](../README.md#apiToken), [JWT](../README.md#JWT)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ResetServerInstance

> ResetServerInstance(ctx, serverInstanceId).IfMatch(ifMatch).Execute()

Reset a deployed server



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
	serverInstanceId := int64(789) // int64 | 
	ifMatch := "ifMatch_example" // string | Entity tag (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	r, err := apiClient.ServerInstanceAPI.ResetServerInstance(context.Background(), serverInstanceId).IfMatch(ifMatch).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ServerInstanceAPI.ResetServerInstance``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**serverInstanceId** | **int64** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiResetServerInstanceRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **ifMatch** | **string** | Entity tag | 

### Return type

 (empty response body)

### Authorization

[apiToken](../README.md#apiToken), [JWT](../README.md#JWT)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## SetPowerStatusBatch

> SetPowerStatusBatch(ctx, infrastructureId).InstancesSetPowerState(instancesSetPowerState).Execute()

sets power status of multiple servers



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
	infrastructureId := int64(789) // int64 | 
	instancesSetPowerState := *openapiclient.NewInstancesSetPowerState([]string{"Instances_example"}, "PowerCommand_example") // InstancesSetPowerState | The list of server instance ids

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	r, err := apiClient.ServerInstanceAPI.SetPowerStatusBatch(context.Background(), infrastructureId).InstancesSetPowerState(instancesSetPowerState).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ServerInstanceAPI.SetPowerStatusBatch``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**infrastructureId** | **int64** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiSetPowerStatusBatchRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **instancesSetPowerState** | [**InstancesSetPowerState**](InstancesSetPowerState.md) | The list of server instance ids | 

### Return type

 (empty response body)

### Authorization

[apiToken](../README.md#apiToken), [JWT](../README.md#JWT)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## SetPowerToServerInstance

> SetPowerToServerInstance(ctx, serverInstanceId).ServerInstancePowerSet(serverInstancePowerSet).IfMatch(ifMatch).Execute()

Set power to the Server Instance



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
	serverInstanceId := int64(789) // int64 | 
	serverInstancePowerSet := *openapiclient.NewServerInstancePowerSet("PowerCommand_example") // ServerInstancePowerSet | 
	ifMatch := "ifMatch_example" // string | Entity tag (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	r, err := apiClient.ServerInstanceAPI.SetPowerToServerInstance(context.Background(), serverInstanceId).ServerInstancePowerSet(serverInstancePowerSet).IfMatch(ifMatch).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ServerInstanceAPI.SetPowerToServerInstance``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**serverInstanceId** | **int64** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiSetPowerToServerInstanceRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **serverInstancePowerSet** | [**ServerInstancePowerSet**](ServerInstancePowerSet.md) |  | 
 **ifMatch** | **string** | Entity tag | 

### Return type

 (empty response body)

### Authorization

[apiToken](../README.md#apiToken), [JWT](../README.md#JWT)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## UpdateServerInstanceConfig

> ServerInstanceConfiguration UpdateServerInstanceConfig(ctx, serverInstanceId).ServerInstanceUpdate(serverInstanceUpdate).IfMatch(ifMatch).Execute()

Update Server Instance configuration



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
	serverInstanceId := int64(789) // int64 | 
	serverInstanceUpdate := *openapiclient.NewServerInstanceUpdate() // ServerInstanceUpdate | The Server Instance configuration changes
	ifMatch := "ifMatch_example" // string | Entity tag (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ServerInstanceAPI.UpdateServerInstanceConfig(context.Background(), serverInstanceId).ServerInstanceUpdate(serverInstanceUpdate).IfMatch(ifMatch).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ServerInstanceAPI.UpdateServerInstanceConfig``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `UpdateServerInstanceConfig`: ServerInstanceConfiguration
	fmt.Fprintf(os.Stdout, "Response from `ServerInstanceAPI.UpdateServerInstanceConfig`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**serverInstanceId** | **int64** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateServerInstanceConfigRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **serverInstanceUpdate** | [**ServerInstanceUpdate**](ServerInstanceUpdate.md) | The Server Instance configuration changes | 
 **ifMatch** | **string** | Entity tag | 

### Return type

[**ServerInstanceConfiguration**](ServerInstanceConfiguration.md)

### Authorization

[apiToken](../README.md#apiToken), [JWT](../README.md#JWT)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## UpdateServerInstanceInterfaceConfig

> ServerInstanceInterfaceConfiguration UpdateServerInstanceInterfaceConfig(ctx, serverInstanceId, interfaceId).ServerInstanceInterfaceUpdate(serverInstanceInterfaceUpdate).IfMatch(ifMatch).Execute()

Update Server Instance Interface configuration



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
	serverInstanceId := int64(789) // int64 | 
	interfaceId := int64(789) // int64 | 
	serverInstanceInterfaceUpdate := *openapiclient.NewServerInstanceInterfaceUpdate() // ServerInstanceInterfaceUpdate | The Server Instance Interface configuration changes
	ifMatch := "ifMatch_example" // string | Entity tag (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ServerInstanceAPI.UpdateServerInstanceInterfaceConfig(context.Background(), serverInstanceId, interfaceId).ServerInstanceInterfaceUpdate(serverInstanceInterfaceUpdate).IfMatch(ifMatch).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ServerInstanceAPI.UpdateServerInstanceInterfaceConfig``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `UpdateServerInstanceInterfaceConfig`: ServerInstanceInterfaceConfiguration
	fmt.Fprintf(os.Stdout, "Response from `ServerInstanceAPI.UpdateServerInstanceInterfaceConfig`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**serverInstanceId** | **int64** |  | 
**interfaceId** | **int64** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateServerInstanceInterfaceConfigRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **serverInstanceInterfaceUpdate** | [**ServerInstanceInterfaceUpdate**](ServerInstanceInterfaceUpdate.md) | The Server Instance Interface configuration changes | 
 **ifMatch** | **string** | Entity tag | 

### Return type

[**ServerInstanceInterfaceConfiguration**](ServerInstanceInterfaceConfiguration.md)

### Authorization

[apiToken](../README.md#apiToken), [JWT](../README.md#JWT)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## UpdateServerInstanceMeta

> UpdateServerInstanceMeta(ctx, serverInstanceId).GenericMeta(genericMeta).Execute()

Update an Server Instance meta information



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
	serverInstanceId := int64(789) // int64 | 
	genericMeta := *openapiclient.NewGenericMeta() // GenericMeta | The Server Instance meta information

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	r, err := apiClient.ServerInstanceAPI.UpdateServerInstanceMeta(context.Background(), serverInstanceId).GenericMeta(genericMeta).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ServerInstanceAPI.UpdateServerInstanceMeta``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**serverInstanceId** | **int64** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateServerInstanceMetaRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **genericMeta** | [**GenericMeta**](GenericMeta.md) | The Server Instance meta information | 

### Return type

 (empty response body)

### Authorization

[apiToken](../README.md#apiToken), [JWT](../README.md#JWT)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

