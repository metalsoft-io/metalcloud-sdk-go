# \ExternalIPAMAPI

All URIs are relative to *http://localhost*

Method | HTTP request | Description
------------- | ------------- | -------------
[**CompleteProviderTask**](ExternalIPAMAPI.md#CompleteProviderTask) | **Post** /api/v2/ipam/allocation-providers/{providerId}/tasks/{taskId}/actions/complete | Report the outcome of a task
[**CreateAllocationProvider**](ExternalIPAMAPI.md#CreateAllocationProvider) | **Post** /api/v2/ipam/allocation-providers | Create an allocation provider
[**CreateAllocationSource**](ExternalIPAMAPI.md#CreateAllocationSource) | **Post** /api/v2/ipam/allocation-sources | Create an allocation source
[**DeleteAllocationProvider**](ExternalIPAMAPI.md#DeleteAllocationProvider) | **Delete** /api/v2/ipam/allocation-providers/{providerId} | Delete an allocation provider
[**DeleteAllocationSource**](ExternalIPAMAPI.md#DeleteAllocationSource) | **Delete** /api/v2/ipam/allocation-sources/{sourceId} | Delete an allocation source
[**GetAllocationProvider**](ExternalIPAMAPI.md#GetAllocationProvider) | **Get** /api/v2/ipam/allocation-providers/{providerId} | Retrieve an allocation provider
[**GetAllocationProviders**](ExternalIPAMAPI.md#GetAllocationProviders) | **Get** /api/v2/ipam/allocation-providers | List allocation providers
[**GetAllocationSource**](ExternalIPAMAPI.md#GetAllocationSource) | **Get** /api/v2/ipam/allocation-sources/{sourceId} | Retrieve an allocation source
[**GetAllocationSources**](ExternalIPAMAPI.md#GetAllocationSources) | **Get** /api/v2/ipam/allocation-sources | List allocation sources
[**GetProviderTask**](ExternalIPAMAPI.md#GetProviderTask) | **Get** /api/v2/ipam/allocation-providers/{providerId}/tasks/{taskId} | Retrieve a task of an allocation provider
[**GetProviderTasks**](ExternalIPAMAPI.md#GetProviderTasks) | **Get** /api/v2/ipam/allocation-providers/{providerId}/tasks | List the open tasks of an allocation provider
[**UpdateAllocationProvider**](ExternalIPAMAPI.md#UpdateAllocationProvider) | **Patch** /api/v2/ipam/allocation-providers/{providerId} | Update an allocation provider
[**UpdateAllocationSource**](ExternalIPAMAPI.md#UpdateAllocationSource) | **Patch** /api/v2/ipam/allocation-sources/{sourceId} | Update an allocation source
[**ValidateAllocationSource**](ExternalIPAMAPI.md#ValidateAllocationSource) | **Post** /api/v2/ipam/allocation-sources/{sourceId}/actions/validate | Validate an allocation source



## CompleteProviderTask

> ProviderTaskCompletion CompleteProviderTask(ctx, providerId, taskId).CompleteProviderTask(completeProviderTask).Execute()

Report the outcome of a task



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
	providerId := int64(789) // int64 | 
	taskId := int64(789) // int64 | 
	completeProviderTask := *openapiclient.NewCompleteProviderTask(openapiclient.ProviderTaskResult("fulfilled")) // CompleteProviderTask | The outcome

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ExternalIPAMAPI.CompleteProviderTask(context.Background(), providerId, taskId).CompleteProviderTask(completeProviderTask).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ExternalIPAMAPI.CompleteProviderTask``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `CompleteProviderTask`: ProviderTaskCompletion
	fmt.Fprintf(os.Stdout, "Response from `ExternalIPAMAPI.CompleteProviderTask`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**providerId** | **int64** |  | 
**taskId** | **int64** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCompleteProviderTaskRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **completeProviderTask** | [**CompleteProviderTask**](CompleteProviderTask.md) | The outcome | 

### Return type

[**ProviderTaskCompletion**](ProviderTaskCompletion.md)

### Authorization

[apiToken](../README.md#apiToken), [JWT](../README.md#JWT)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## CreateAllocationProvider

> AllocationProvider CreateAllocationProvider(ctx).CreateAllocationProvider(createAllocationProvider).Execute()

Create an allocation provider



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
	createAllocationProvider := *openapiclient.NewCreateAllocationProvider("Name_example") // CreateAllocationProvider | The allocation provider to create

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ExternalIPAMAPI.CreateAllocationProvider(context.Background()).CreateAllocationProvider(createAllocationProvider).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ExternalIPAMAPI.CreateAllocationProvider``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `CreateAllocationProvider`: AllocationProvider
	fmt.Fprintf(os.Stdout, "Response from `ExternalIPAMAPI.CreateAllocationProvider`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateAllocationProviderRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createAllocationProvider** | [**CreateAllocationProvider**](CreateAllocationProvider.md) | The allocation provider to create | 

### Return type

[**AllocationProvider**](AllocationProvider.md)

### Authorization

[apiToken](../README.md#apiToken), [JWT](../README.md#JWT)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## CreateAllocationSource

> AllocationSource CreateAllocationSource(ctx).CreateAllocationSource(createAllocationSource).Execute()

Create an allocation source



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
	createAllocationSource := *openapiclient.NewCreateAllocationSource(int64(123), int64(123), map[string]interface{}{"key": interface{}(123)}) // CreateAllocationSource | The allocation source to create

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ExternalIPAMAPI.CreateAllocationSource(context.Background()).CreateAllocationSource(createAllocationSource).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ExternalIPAMAPI.CreateAllocationSource``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `CreateAllocationSource`: AllocationSource
	fmt.Fprintf(os.Stdout, "Response from `ExternalIPAMAPI.CreateAllocationSource`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateAllocationSourceRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createAllocationSource** | [**CreateAllocationSource**](CreateAllocationSource.md) | The allocation source to create | 

### Return type

[**AllocationSource**](AllocationSource.md)

### Authorization

[apiToken](../README.md#apiToken), [JWT](../README.md#JWT)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## DeleteAllocationProvider

> DeleteAllocationProvider(ctx, providerId).Execute()

Delete an allocation provider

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
	providerId := int64(789) // int64 | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	r, err := apiClient.ExternalIPAMAPI.DeleteAllocationProvider(context.Background(), providerId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ExternalIPAMAPI.DeleteAllocationProvider``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**providerId** | **int64** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiDeleteAllocationProviderRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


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


## DeleteAllocationSource

> DeleteAllocationSource(ctx, sourceId).Execute()

Delete an allocation source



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
	sourceId := int64(789) // int64 | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	r, err := apiClient.ExternalIPAMAPI.DeleteAllocationSource(context.Background(), sourceId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ExternalIPAMAPI.DeleteAllocationSource``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**sourceId** | **int64** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiDeleteAllocationSourceRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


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


## GetAllocationProvider

> AllocationProvider GetAllocationProvider(ctx, providerId).Execute()

Retrieve an allocation provider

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
	providerId := int64(789) // int64 | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ExternalIPAMAPI.GetAllocationProvider(context.Background(), providerId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ExternalIPAMAPI.GetAllocationProvider``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetAllocationProvider`: AllocationProvider
	fmt.Fprintf(os.Stdout, "Response from `ExternalIPAMAPI.GetAllocationProvider`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**providerId** | **int64** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetAllocationProviderRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**AllocationProvider**](AllocationProvider.md)

### Authorization

[apiToken](../README.md#apiToken), [JWT](../README.md#JWT)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetAllocationProviders

> AllocationProviderList GetAllocationProviders(ctx).Execute()

List allocation providers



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
	resp, r, err := apiClient.ExternalIPAMAPI.GetAllocationProviders(context.Background()).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ExternalIPAMAPI.GetAllocationProviders``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetAllocationProviders`: AllocationProviderList
	fmt.Fprintf(os.Stdout, "Response from `ExternalIPAMAPI.GetAllocationProviders`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiGetAllocationProvidersRequest struct via the builder pattern


### Return type

[**AllocationProviderList**](AllocationProviderList.md)

### Authorization

[apiToken](../README.md#apiToken), [JWT](../README.md#JWT)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetAllocationSource

> AllocationSource GetAllocationSource(ctx, sourceId).Execute()

Retrieve an allocation source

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
	sourceId := int64(789) // int64 | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ExternalIPAMAPI.GetAllocationSource(context.Background(), sourceId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ExternalIPAMAPI.GetAllocationSource``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetAllocationSource`: AllocationSource
	fmt.Fprintf(os.Stdout, "Response from `ExternalIPAMAPI.GetAllocationSource`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**sourceId** | **int64** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetAllocationSourceRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**AllocationSource**](AllocationSource.md)

### Authorization

[apiToken](../README.md#apiToken), [JWT](../README.md#JWT)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetAllocationSources

> AllocationSourceList GetAllocationSources(ctx).Execute()

List allocation sources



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
	resp, r, err := apiClient.ExternalIPAMAPI.GetAllocationSources(context.Background()).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ExternalIPAMAPI.GetAllocationSources``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetAllocationSources`: AllocationSourceList
	fmt.Fprintf(os.Stdout, "Response from `ExternalIPAMAPI.GetAllocationSources`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiGetAllocationSourcesRequest struct via the builder pattern


### Return type

[**AllocationSourceList**](AllocationSourceList.md)

### Authorization

[apiToken](../README.md#apiToken), [JWT](../README.md#JWT)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetProviderTask

> ProviderTask GetProviderTask(ctx, providerId, taskId).Execute()

Retrieve a task of an allocation provider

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
	providerId := int64(789) // int64 | 
	taskId := int64(789) // int64 | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ExternalIPAMAPI.GetProviderTask(context.Background(), providerId, taskId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ExternalIPAMAPI.GetProviderTask``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetProviderTask`: ProviderTask
	fmt.Fprintf(os.Stdout, "Response from `ExternalIPAMAPI.GetProviderTask`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**providerId** | **int64** |  | 
**taskId** | **int64** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetProviderTaskRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------



### Return type

[**ProviderTask**](ProviderTask.md)

### Authorization

[apiToken](../README.md#apiToken), [JWT](../README.md#JWT)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetProviderTasks

> ProviderTaskList GetProviderTasks(ctx, providerId).AfterId(afterId).Limit(limit).Execute()

List the open tasks of an allocation provider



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
	providerId := int64(789) // int64 | 
	afterId := int32(56) // int32 | Only the tasks after this task id (optional)
	limit := int32(56) // int32 | How many tasks at most, 1 to 500 (IPAM defaults it to 100 and judges the range) (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ExternalIPAMAPI.GetProviderTasks(context.Background(), providerId).AfterId(afterId).Limit(limit).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ExternalIPAMAPI.GetProviderTasks``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetProviderTasks`: ProviderTaskList
	fmt.Fprintf(os.Stdout, "Response from `ExternalIPAMAPI.GetProviderTasks`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**providerId** | **int64** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetProviderTasksRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **afterId** | **int32** | Only the tasks after this task id | 
 **limit** | **int32** | How many tasks at most, 1 to 500 (IPAM defaults it to 100 and judges the range) | 

### Return type

[**ProviderTaskList**](ProviderTaskList.md)

### Authorization

[apiToken](../README.md#apiToken), [JWT](../README.md#JWT)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## UpdateAllocationProvider

> AllocationProvider UpdateAllocationProvider(ctx, providerId).UpdateAllocationProvider(updateAllocationProvider).Execute()

Update an allocation provider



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
	providerId := int64(789) // int64 | 
	updateAllocationProvider := *openapiclient.NewUpdateAllocationProvider() // UpdateAllocationProvider | The changes

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ExternalIPAMAPI.UpdateAllocationProvider(context.Background(), providerId).UpdateAllocationProvider(updateAllocationProvider).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ExternalIPAMAPI.UpdateAllocationProvider``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `UpdateAllocationProvider`: AllocationProvider
	fmt.Fprintf(os.Stdout, "Response from `ExternalIPAMAPI.UpdateAllocationProvider`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**providerId** | **int64** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateAllocationProviderRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **updateAllocationProvider** | [**UpdateAllocationProvider**](UpdateAllocationProvider.md) | The changes | 

### Return type

[**AllocationProvider**](AllocationProvider.md)

### Authorization

[apiToken](../README.md#apiToken), [JWT](../README.md#JWT)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## UpdateAllocationSource

> AllocationSource UpdateAllocationSource(ctx, sourceId).UpdateAllocationSource(updateAllocationSource).Execute()

Update an allocation source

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
	sourceId := int64(789) // int64 | 
	updateAllocationSource := *openapiclient.NewUpdateAllocationSource() // UpdateAllocationSource | The changes

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ExternalIPAMAPI.UpdateAllocationSource(context.Background(), sourceId).UpdateAllocationSource(updateAllocationSource).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ExternalIPAMAPI.UpdateAllocationSource``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `UpdateAllocationSource`: AllocationSource
	fmt.Fprintf(os.Stdout, "Response from `ExternalIPAMAPI.UpdateAllocationSource`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**sourceId** | **int64** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateAllocationSourceRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **updateAllocationSource** | [**UpdateAllocationSource**](UpdateAllocationSource.md) | The changes | 

### Return type

[**AllocationSource**](AllocationSource.md)

### Authorization

[apiToken](../README.md#apiToken), [JWT](../README.md#JWT)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ValidateAllocationSource

> AllocationSource ValidateAllocationSource(ctx, sourceId).Execute()

Validate an allocation source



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
	sourceId := int64(789) // int64 | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ExternalIPAMAPI.ValidateAllocationSource(context.Background(), sourceId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ExternalIPAMAPI.ValidateAllocationSource``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ValidateAllocationSource`: AllocationSource
	fmt.Fprintf(os.Stdout, "Response from `ExternalIPAMAPI.ValidateAllocationSource`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**sourceId** | **int64** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiValidateAllocationSourceRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**AllocationSource**](AllocationSource.md)

### Authorization

[apiToken](../README.md#apiToken), [JWT](../README.md#JWT)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

