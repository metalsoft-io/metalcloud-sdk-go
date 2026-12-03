# \ServerAPI

All URIs are relative to *http://localhost*

Method | HTTP request | Description
------------- | ------------- | -------------
[**AcknowledgeServerDrift**](ServerAPI.md#AcknowledgeServerDrift) | **Post** /api/v2/servers/{serverId}/drift-history/{driftId}/actions/acknowledge | Acknowledge a server drift
[**ArchiveServer**](ServerAPI.md#ArchiveServer) | **Post** /api/v2/servers/{serverId}/actions/archive | Archives a Server
[**CleanupReplacedServer**](ServerAPI.md#CleanupReplacedServer) | **Post** /api/v2/servers/{serverId}/actions/cleanup | Cleans a server that was replaced in its instance
[**ConnectServerInterface**](ServerAPI.md#ConnectServerInterface) | **Post** /api/v2/servers/{serverId}/actions/connect-interface | Connects a server interface to a switch
[**CreateServer**](ServerAPI.md#CreateServer) | **Post** /api/v2/servers | Create a new server
[**DeleteServer**](ServerAPI.md#DeleteServer) | **Delete** /api/v2/servers/{serverId} | Deletes a Server
[**EnableServerSyslog**](ServerAPI.md#EnableServerSyslog) | **Post** /api/v2/servers/{serverId}/actions/syslog-subscribe | Enables remote syslog for a server
[**GetServerCapabilities**](ServerAPI.md#GetServerCapabilities) | **Get** /api/v2/servers/{serverId}/capabilities | Get Server capabilities
[**GetServerCredentials**](ServerAPI.md#GetServerCredentials) | **Get** /api/v2/servers/{serverId}/credentials | Get Server credentials
[**GetServerDriftHistory**](ServerAPI.md#GetServerDriftHistory) | **Get** /api/v2/servers/{serverId}/drift-history | Get drift history for a specific server
[**GetServerDriftHistoryById**](ServerAPI.md#GetServerDriftHistoryById) | **Get** /api/v2/servers/{serverId}/drift-history/{driftId} | Get a specific drift history for a specific server
[**GetServerInfo**](ServerAPI.md#GetServerInfo) | **Get** /api/v2/servers/{serverId} | Get Server information
[**GetServerPowerStatus**](ServerAPI.md#GetServerPowerStatus) | **Post** /api/v2/servers/{serverId}/actions/get-power | Gets the power state of a server
[**GetServerRemoteConsoleInfo**](ServerAPI.md#GetServerRemoteConsoleInfo) | **Get** /api/v2/servers/{serverId}/remote-console-info | Get Remote Console information
[**GetServerReplacementCandidates**](ServerAPI.md#GetServerReplacementCandidates) | **Get** /api/v2/servers/{serverId}/replacement-candidates | Lists the servers that can replace this server in its instance
[**GetServerSnapshots**](ServerAPI.md#GetServerSnapshots) | **Get** /api/v2/servers/{serverId}/snapshots | Get server backup snapshots
[**GetServerVNCInfo**](ServerAPI.md#GetServerVNCInfo) | **Get** /api/v2/servers/{serverId}/vnc-info | Get VNC information
[**GetServers**](ServerAPI.md#GetServers) | **Get** /api/v2/servers | Get a list of Servers
[**GetServersStatistics**](ServerAPI.md#GetServersStatistics) | **Get** /api/v2/servers/statistics | Get Servers statistics
[**IdentifyServer**](ServerAPI.md#IdentifyServer) | **Post** /api/v2/servers/{serverId}/actions/identify-server | identify the server chassis by blinking the LED
[**ReRegisterServer**](ServerAPI.md#ReRegisterServer) | **Post** /api/v2/servers/{serverId}/actions/re-register | Re-register a server
[**RegisterProductionServer**](ServerAPI.md#RegisterProductionServer) | **Post** /api/v2/servers/actions/register-production | Initialize a production (live) server
[**RegisterServer**](ServerAPI.md#RegisterServer) | **Post** /api/v2/servers/{serverId}/actions/register | Register a server
[**ReplaceServer**](ServerAPI.md#ReplaceServer) | **Post** /api/v2/servers/{serverId}/actions/replace | Replaces this server in its instance
[**ResetServerToFactoryDefaults**](ServerAPI.md#ResetServerToFactoryDefaults) | **Post** /api/v2/servers/{serverId}/actions/factory-reset | Resets a server to factory defaults
[**ServerHardwareRescan**](ServerAPI.md#ServerHardwareRescan) | **Post** /api/v2/servers/{serverId}/actions/hardware-rescan | Hardware rescan a server
[**ServerSyncTargetSnapshotWithLatestSnapshot**](ServerAPI.md#ServerSyncTargetSnapshotWithLatestSnapshot) | **Post** /api/v2/servers/{serverId}/actions/sync-target-snapshot-with-latest-snapshot | Accept the current server configuration as the drift-detection target
[**SetRegistrationReadyServer**](ServerAPI.md#SetRegistrationReadyServer) | **Post** /api/v2/servers/{serverId}/actions/set-registration-ready | Set server status to registration ready
[**SetServerInterfacesDefaultFabric**](ServerAPI.md#SetServerInterfacesDefaultFabric) | **Post** /api/v2/servers/{serverId}/actions/set-interfaces-default-fabric | Sets the default fabric for the specified server interfaces
[**SetServerInterfacesRedundancyGroup**](ServerAPI.md#SetServerInterfacesRedundancyGroup) | **Post** /api/v2/servers/{serverId}/actions/set-interfaces-redundancy-group | Sets the redundancy group index for the specified server interfaces
[**SetServerPowerState**](ServerAPI.md#SetServerPowerState) | **Post** /api/v2/servers/{serverId}/actions/set-power | Sets the power state of a server
[**UpdateServer**](ServerAPI.md#UpdateServer) | **Patch** /api/v2/servers/{serverId} | Updates the server information
[**UpdateServerEnableSnmp**](ServerAPI.md#UpdateServerEnableSnmp) | **Post** /api/v2/servers/{serverId}/actions/enable-snmp | Enables SNMP on a Server
[**UpdateServerIpmiCredentials**](ServerAPI.md#UpdateServerIpmiCredentials) | **Post** /api/v2/servers/{serverId}/actions/update-ipmi-credentials | Update Server ipmi credentials



## AcknowledgeServerDrift

> ServerDriftHistory AcknowledgeServerDrift(ctx, serverId, driftId).Execute()

Acknowledge a server drift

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
	serverId := int64(789) // int64 | Server ID
	driftId := int64(789) // int64 | Server drift history ID

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ServerAPI.AcknowledgeServerDrift(context.Background(), serverId, driftId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ServerAPI.AcknowledgeServerDrift``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `AcknowledgeServerDrift`: ServerDriftHistory
	fmt.Fprintf(os.Stdout, "Response from `ServerAPI.AcknowledgeServerDrift`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**serverId** | **int64** | Server ID | 
**driftId** | **int64** | Server drift history ID | 

### Other Parameters

Other parameters are passed through a pointer to a apiAcknowledgeServerDriftRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------



### Return type

[**ServerDriftHistory**](ServerDriftHistory.md)

### Authorization

[apiToken](../README.md#apiToken), [JWT](../README.md#JWT)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ArchiveServer

> ArchiveServer(ctx, serverId).IfMatch(ifMatch).Execute()

Archives a Server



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
	serverId := int64(789) // int64 | 
	ifMatch := "ifMatch_example" // string | Entity tag (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	r, err := apiClient.ServerAPI.ArchiveServer(context.Background(), serverId).IfMatch(ifMatch).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ServerAPI.ArchiveServer``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**serverId** | **int64** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiArchiveServerRequest struct via the builder pattern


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


## CleanupReplacedServer

> JobInfo CleanupReplacedServer(ctx, serverId).Execute()

Cleans a server that was replaced in its instance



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
	serverId := int64(789) // int64 | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ServerAPI.CleanupReplacedServer(context.Background(), serverId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ServerAPI.CleanupReplacedServer``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `CleanupReplacedServer`: JobInfo
	fmt.Fprintf(os.Stdout, "Response from `ServerAPI.CleanupReplacedServer`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**serverId** | **int64** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCleanupReplacedServerRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**JobInfo**](JobInfo.md)

### Authorization

[apiToken](../README.md#apiToken), [JWT](../README.md#JWT)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ConnectServerInterface

> ConnectServerInterface(ctx, serverId).ServerConnectInterface(serverConnectInterface).Execute()

Connects a server interface to a switch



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
	serverId := int64(789) // int64 | 
	serverConnectInterface := *openapiclient.NewServerConnectInterface(int64(1), "Ethernet1/1", "switch1.example.com") // ServerConnectInterface | The server interface connection options

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	r, err := apiClient.ServerAPI.ConnectServerInterface(context.Background(), serverId).ServerConnectInterface(serverConnectInterface).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ServerAPI.ConnectServerInterface``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**serverId** | **int64** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiConnectServerInterfaceRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **serverConnectInterface** | [**ServerConnectInterface**](ServerConnectInterface.md) | The server interface connection options | 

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


## CreateServer

> CreateServerResponse CreateServer(ctx).CreateServer(createServer).Execute()

Create a new server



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
	createServer := *openapiclient.NewCreateServer(int64(123)) // CreateServer | The server registration information

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ServerAPI.CreateServer(context.Background()).CreateServer(createServer).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ServerAPI.CreateServer``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `CreateServer`: CreateServerResponse
	fmt.Fprintf(os.Stdout, "Response from `ServerAPI.CreateServer`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateServerRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createServer** | [**CreateServer**](CreateServer.md) | The server registration information | 

### Return type

[**CreateServerResponse**](CreateServerResponse.md)

### Authorization

[apiToken](../README.md#apiToken), [JWT](../README.md#JWT)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## DeleteServer

> DeleteServer(ctx, serverId).IfMatch(ifMatch).Execute()

Deletes a Server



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
	serverId := int64(789) // int64 | 
	ifMatch := "ifMatch_example" // string | Entity tag (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	r, err := apiClient.ServerAPI.DeleteServer(context.Background(), serverId).IfMatch(ifMatch).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ServerAPI.DeleteServer``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**serverId** | **int64** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiDeleteServerRequest struct via the builder pattern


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


## EnableServerSyslog

> JobInfo EnableServerSyslog(ctx, serverId).IfMatch(ifMatch).Execute()

Enables remote syslog for a server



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
	serverId := int64(789) // int64 | 
	ifMatch := "ifMatch_example" // string | Entity tag (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ServerAPI.EnableServerSyslog(context.Background(), serverId).IfMatch(ifMatch).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ServerAPI.EnableServerSyslog``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `EnableServerSyslog`: JobInfo
	fmt.Fprintf(os.Stdout, "Response from `ServerAPI.EnableServerSyslog`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**serverId** | **int64** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiEnableServerSyslogRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **ifMatch** | **string** | Entity tag | 

### Return type

[**JobInfo**](JobInfo.md)

### Authorization

[apiToken](../README.md#apiToken), [JWT](../README.md#JWT)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetServerCapabilities

> ServerCapabilities GetServerCapabilities(ctx, serverId).Execute()

Get Server capabilities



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
	serverId := int64(789) // int64 | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ServerAPI.GetServerCapabilities(context.Background(), serverId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ServerAPI.GetServerCapabilities``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetServerCapabilities`: ServerCapabilities
	fmt.Fprintf(os.Stdout, "Response from `ServerAPI.GetServerCapabilities`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**serverId** | **int64** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetServerCapabilitiesRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**ServerCapabilities**](ServerCapabilities.md)

### Authorization

[apiToken](../README.md#apiToken), [JWT](../README.md#JWT)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetServerCredentials

> ServerCredentials GetServerCredentials(ctx, serverId).Execute()

Get Server credentials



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
	serverId := int64(789) // int64 | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ServerAPI.GetServerCredentials(context.Background(), serverId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ServerAPI.GetServerCredentials``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetServerCredentials`: ServerCredentials
	fmt.Fprintf(os.Stdout, "Response from `ServerAPI.GetServerCredentials`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**serverId** | **int64** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetServerCredentialsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**ServerCredentials**](ServerCredentials.md)

### Authorization

[apiToken](../README.md#apiToken), [JWT](../README.md#JWT)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetServerDriftHistory

> ServerDriftHistoryPaginatedList GetServerDriftHistory(ctx, serverId).Page(page).Limit(limit).FilterId(filterId).FilterSnapshotId(filterSnapshotId).FilterAcknowledgedBy(filterAcknowledgedBy).SortBy(sortBy).Search(search).SearchBy(searchBy).Execute()

Get drift history for a specific server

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
	serverId := int64(789) // int64 | 
	page := float32(8.14) // float32 | Page number to retrieve. If you provide invalid value the default page number will applied  **Example:** 1   **Default Value:** 1   (optional)
	limit := float32(8.14) // float32 | Number of records per page.   **Example:** 20    **Default Value:** 20    **Max Value:** 100   If provided value is greater than max value, max value will be applied.  (optional)
	filterId := []string{"Inner_example"} // []string | Filter by id query param.  **Format:** filter.id={$not}:OPERATION:VALUE    **Example:** filter.id=$btw:John Doe&filter.id=$contains:John Doe  **Available Operations** - $eq  - $gt  - $gte  - $in  - $null  - $lt  - $lte  - $btw  - $ilike  - $sw  - $contains  - $not  - $and  - $or (optional)
	filterSnapshotId := []string{"Inner_example"} // []string | Filter by snapshotId query param.  **Format:** filter.snapshotId={$not}:OPERATION:VALUE    **Example:** filter.snapshotId=$btw:John Doe&filter.snapshotId=$contains:John Doe  **Available Operations** - $eq  - $gt  - $gte  - $in  - $null  - $lt  - $lte  - $btw  - $ilike  - $sw  - $contains  - $not  - $and  - $or (optional)
	filterAcknowledgedBy := []string{"Inner_example"} // []string | Filter by acknowledgedBy query param.  **Format:** filter.acknowledgedBy={$not}:OPERATION:VALUE    **Example:** filter.acknowledgedBy=$btw:John Doe&filter.acknowledgedBy=$contains:John Doe  **Available Operations** - $eq  - $gt  - $gte  - $in  - $null  - $lt  - $lte  - $btw  - $ilike  - $sw  - $contains  - $not  - $and  - $or (optional)
	sortBy := []string{"SortBy_example"} // []string | Parameter to sort by. To sort by multiple fields, just provide query param multiple types. The order in url defines an order of sorting  **Format:** {fieldName}:{DIRECTION}   **Example:** sortBy=id:DESC&sortBy=snapshotId:DESC   **Default Value:** id:ASC  **Available Fields** - id  - snapshotId  - acknowledgedBy  (optional)
	search := "search_example" // string | Search term to filter result values  **Example:** John   **Default Value:** No default value   (optional)
	searchBy := []string{"Inner_example"} // []string | List of fields to search by term to filter result values  **Example:** id,snapshotId,acknowledgedBy   **Default Value:** By default all fields mentioned below will be used to search by term  **Available Fields** - id  - snapshotId  - acknowledgedBy  (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ServerAPI.GetServerDriftHistory(context.Background(), serverId).Page(page).Limit(limit).FilterId(filterId).FilterSnapshotId(filterSnapshotId).FilterAcknowledgedBy(filterAcknowledgedBy).SortBy(sortBy).Search(search).SearchBy(searchBy).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ServerAPI.GetServerDriftHistory``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetServerDriftHistory`: ServerDriftHistoryPaginatedList
	fmt.Fprintf(os.Stdout, "Response from `ServerAPI.GetServerDriftHistory`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**serverId** | **int64** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetServerDriftHistoryRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **page** | **float32** | Page number to retrieve. If you provide invalid value the default page number will applied  **Example:** 1   **Default Value:** 1   | 
 **limit** | **float32** | Number of records per page.   **Example:** 20    **Default Value:** 20    **Max Value:** 100   If provided value is greater than max value, max value will be applied.  | 
 **filterId** | **[]string** | Filter by id query param.  **Format:** filter.id&#x3D;{$not}:OPERATION:VALUE    **Example:** filter.id&#x3D;$btw:John Doe&amp;filter.id&#x3D;$contains:John Doe  **Available Operations** - $eq  - $gt  - $gte  - $in  - $null  - $lt  - $lte  - $btw  - $ilike  - $sw  - $contains  - $not  - $and  - $or | 
 **filterSnapshotId** | **[]string** | Filter by snapshotId query param.  **Format:** filter.snapshotId&#x3D;{$not}:OPERATION:VALUE    **Example:** filter.snapshotId&#x3D;$btw:John Doe&amp;filter.snapshotId&#x3D;$contains:John Doe  **Available Operations** - $eq  - $gt  - $gte  - $in  - $null  - $lt  - $lte  - $btw  - $ilike  - $sw  - $contains  - $not  - $and  - $or | 
 **filterAcknowledgedBy** | **[]string** | Filter by acknowledgedBy query param.  **Format:** filter.acknowledgedBy&#x3D;{$not}:OPERATION:VALUE    **Example:** filter.acknowledgedBy&#x3D;$btw:John Doe&amp;filter.acknowledgedBy&#x3D;$contains:John Doe  **Available Operations** - $eq  - $gt  - $gte  - $in  - $null  - $lt  - $lte  - $btw  - $ilike  - $sw  - $contains  - $not  - $and  - $or | 
 **sortBy** | **[]string** | Parameter to sort by. To sort by multiple fields, just provide query param multiple types. The order in url defines an order of sorting  **Format:** {fieldName}:{DIRECTION}   **Example:** sortBy&#x3D;id:DESC&amp;sortBy&#x3D;snapshotId:DESC   **Default Value:** id:ASC  **Available Fields** - id  - snapshotId  - acknowledgedBy  | 
 **search** | **string** | Search term to filter result values  **Example:** John   **Default Value:** No default value   | 
 **searchBy** | **[]string** | List of fields to search by term to filter result values  **Example:** id,snapshotId,acknowledgedBy   **Default Value:** By default all fields mentioned below will be used to search by term  **Available Fields** - id  - snapshotId  - acknowledgedBy  | 

### Return type

[**ServerDriftHistoryPaginatedList**](ServerDriftHistoryPaginatedList.md)

### Authorization

[apiToken](../README.md#apiToken), [JWT](../README.md#JWT)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetServerDriftHistoryById

> ServerDriftHistory GetServerDriftHistoryById(ctx, serverId, driftId).Execute()

Get a specific drift history for a specific server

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
	serverId := int64(789) // int64 | 
	driftId := int64(789) // int64 | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ServerAPI.GetServerDriftHistoryById(context.Background(), serverId, driftId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ServerAPI.GetServerDriftHistoryById``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetServerDriftHistoryById`: ServerDriftHistory
	fmt.Fprintf(os.Stdout, "Response from `ServerAPI.GetServerDriftHistoryById`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**serverId** | **int64** |  | 
**driftId** | **int64** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetServerDriftHistoryByIdRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------



### Return type

[**ServerDriftHistory**](ServerDriftHistory.md)

### Authorization

[apiToken](../README.md#apiToken), [JWT](../README.md#JWT)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetServerInfo

> Server GetServerInfo(ctx, serverId).Execute()

Get Server information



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
	serverId := int64(789) // int64 | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ServerAPI.GetServerInfo(context.Background(), serverId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ServerAPI.GetServerInfo``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetServerInfo`: Server
	fmt.Fprintf(os.Stdout, "Response from `ServerAPI.GetServerInfo`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**serverId** | **int64** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetServerInfoRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**Server**](Server.md)

### Authorization

[apiToken](../README.md#apiToken), [JWT](../README.md#JWT)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetServerPowerStatus

> string GetServerPowerStatus(ctx, serverId).Execute()

Gets the power state of a server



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
	serverId := int64(789) // int64 | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ServerAPI.GetServerPowerStatus(context.Background(), serverId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ServerAPI.GetServerPowerStatus``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetServerPowerStatus`: string
	fmt.Fprintf(os.Stdout, "Response from `ServerAPI.GetServerPowerStatus`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**serverId** | **int64** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetServerPowerStatusRequest struct via the builder pattern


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


## GetServerRemoteConsoleInfo

> RemoteConsoleInfo GetServerRemoteConsoleInfo(ctx, serverId).Execute()

Get Remote Console information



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
	serverId := int64(789) // int64 | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ServerAPI.GetServerRemoteConsoleInfo(context.Background(), serverId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ServerAPI.GetServerRemoteConsoleInfo``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetServerRemoteConsoleInfo`: RemoteConsoleInfo
	fmt.Fprintf(os.Stdout, "Response from `ServerAPI.GetServerRemoteConsoleInfo`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**serverId** | **int64** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetServerRemoteConsoleInfoRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**RemoteConsoleInfo**](RemoteConsoleInfo.md)

### Authorization

[apiToken](../README.md#apiToken), [JWT](../README.md#JWT)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetServerReplacementCandidates

> ServerReplacementCandidates GetServerReplacementCandidates(ctx, serverId).Execute()

Lists the servers that can replace this server in its instance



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
	serverId := int64(789) // int64 | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ServerAPI.GetServerReplacementCandidates(context.Background(), serverId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ServerAPI.GetServerReplacementCandidates``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetServerReplacementCandidates`: ServerReplacementCandidates
	fmt.Fprintf(os.Stdout, "Response from `ServerAPI.GetServerReplacementCandidates`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**serverId** | **int64** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetServerReplacementCandidatesRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**ServerReplacementCandidates**](ServerReplacementCandidates.md)

### Authorization

[apiToken](../README.md#apiToken), [JWT](../README.md#JWT)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetServerSnapshots

> ServerSnapshotPaginatedList GetServerSnapshots(ctx, serverId).Page(page).Limit(limit).Kind(kind).Search(search).Execute()

Get server backup snapshots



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
	serverId := int64(789) // int64 | 
	page := float32(8.14) // float32 | Page number (1-based) (optional) (default to 1)
	limit := float32(8.14) // float32 | Number of items per page (optional) (default to 20)
	kind := "kind_example" // string | Filter snapshots by commit kind (optional)
	search := "search_example" // string | Search term matched as a case-insensitive substring against oid and message (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ServerAPI.GetServerSnapshots(context.Background(), serverId).Page(page).Limit(limit).Kind(kind).Search(search).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ServerAPI.GetServerSnapshots``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetServerSnapshots`: ServerSnapshotPaginatedList
	fmt.Fprintf(os.Stdout, "Response from `ServerAPI.GetServerSnapshots`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**serverId** | **int64** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetServerSnapshotsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **page** | **float32** | Page number (1-based) | [default to 1]
 **limit** | **float32** | Number of items per page | [default to 20]
 **kind** | **string** | Filter snapshots by commit kind | 
 **search** | **string** | Search term matched as a case-insensitive substring against oid and message | 

### Return type

[**ServerSnapshotPaginatedList**](ServerSnapshotPaginatedList.md)

### Authorization

[apiToken](../README.md#apiToken), [JWT](../README.md#JWT)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetServerVNCInfo

> ServerVNCInfo GetServerVNCInfo(ctx, serverId).Execute()

Get VNC information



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
	serverId := int64(789) // int64 | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ServerAPI.GetServerVNCInfo(context.Background(), serverId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ServerAPI.GetServerVNCInfo``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetServerVNCInfo`: ServerVNCInfo
	fmt.Fprintf(os.Stdout, "Response from `ServerAPI.GetServerVNCInfo`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**serverId** | **int64** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetServerVNCInfoRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**ServerVNCInfo**](ServerVNCInfo.md)

### Authorization

[apiToken](../README.md#apiToken), [JWT](../README.md#JWT)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetServers

> ServerPaginatedList GetServers(ctx).Page(page).Limit(limit).FilterServerTypeId(filterServerTypeId).FilterServerId(filterServerId).FilterSiteId(filterSiteId).FilterVendor(filterVendor).FilterSerialNumber(filterSerialNumber).FilterManagementAddress(filterManagementAddress).FilterModel(filterModel).FilterAdministrationState(filterAdministrationState).FilterServerDiskWipe(filterServerDiskWipe).FilterPowerStatus(filterPowerStatus).FilterServerDhcpStatus(filterServerDhcpStatus).FilterServerClass(filterServerClass).FilterServerStatus(filterServerStatus).FilterRequiresManualCleaning(filterRequiresManualCleaning).FilterHealthState(filterHealthState).FilterDriftDetectionSyncStatus(filterDriftDetectionSyncStatus).FilterFirmwareBaselineComplianceStatus(filterFirmwareBaselineComplianceStatus).FilterFirmwareBackupEnabled(filterFirmwareBackupEnabled).FilterFirmwareDriftDetectionEnabled(filterFirmwareDriftDetectionEnabled).FilterHealthMonitoringEnabled(filterHealthMonitoringEnabled).FilterFirmwareScheduledUpgradesEnabled(filterFirmwareScheduledUpgradesEnabled).FilterTags(filterTags).FilterInstanceInfrastructureInfrastructureId(filterInstanceInfrastructureInfrastructureId).FilterInstanceInfrastructureUserIdOwner(filterInstanceInfrastructureUserIdOwner).SortBy(sortBy).Search(search).SearchBy(searchBy).Execute()

Get a list of Servers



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
	filterServerTypeId := []string{"Inner_example"} // []string | Filter by serverTypeId query param.  **Format:** filter.serverTypeId={$not}:OPERATION:VALUE    **Example:** filter.serverTypeId=$eq:John Doe  **Available Operations** - $eq  - $and  - $or (optional)
	filterServerId := []string{"Inner_example"} // []string | Filter by serverId query param.  **Format:** filter.serverId={$not}:OPERATION:VALUE    **Example:** filter.serverId=$eq:John Doe  **Available Operations** - $eq  - $and  - $or (optional)
	filterSiteId := []string{"Inner_example"} // []string | Filter by siteId query param.  **Format:** filter.siteId={$not}:OPERATION:VALUE    **Example:** filter.siteId=$eq:John Doe  **Available Operations** - $eq  - $and  - $or (optional)
	filterVendor := []string{"Inner_example"} // []string | Filter by vendor query param.  **Format:** filter.vendor={$not}:OPERATION:VALUE    **Example:** filter.vendor=$eq:John Doe  **Available Operations** - $eq  - $and  - $or (optional)
	filterSerialNumber := []string{"Inner_example"} // []string | Filter by serialNumber query param.  **Format:** filter.serialNumber={$not}:OPERATION:VALUE    **Example:** filter.serialNumber=$eq:John Doe  **Available Operations** - $eq  - $and  - $or (optional)
	filterManagementAddress := []string{"Inner_example"} // []string | Filter by managementAddress query param.  **Format:** filter.managementAddress={$not}:OPERATION:VALUE    **Example:** filter.managementAddress=$eq:John Doe  **Available Operations** - $eq  - $and  - $or (optional)
	filterModel := []string{"Inner_example"} // []string | Filter by model query param.  **Format:** filter.model={$not}:OPERATION:VALUE    **Example:** filter.model=$eq:John Doe  **Available Operations** - $eq  - $and  - $or (optional)
	filterAdministrationState := []string{"Inner_example"} // []string | Filter by administrationState query param.  **Format:** filter.administrationState={$not}:OPERATION:VALUE    **Example:** filter.administrationState=$eq:John Doe  **Available Operations** - $eq  - $and  - $or (optional)
	filterServerDiskWipe := []string{"Inner_example"} // []string | Filter by serverDiskWipe query param.  **Format:** filter.serverDiskWipe={$not}:OPERATION:VALUE    **Example:** filter.serverDiskWipe=$eq:John Doe  **Available Operations** - $eq  - $and  - $or (optional)
	filterPowerStatus := []string{"Inner_example"} // []string | Filter by powerStatus query param.  **Format:** filter.powerStatus={$not}:OPERATION:VALUE    **Example:** filter.powerStatus=$eq:John Doe  **Available Operations** - $eq  - $and  - $or (optional)
	filterServerDhcpStatus := []string{"Inner_example"} // []string | Filter by serverDhcpStatus query param.  **Format:** filter.serverDhcpStatus={$not}:OPERATION:VALUE    **Example:** filter.serverDhcpStatus=$eq:John Doe  **Available Operations** - $eq  - $and  - $or (optional)
	filterServerClass := []string{"Inner_example"} // []string | Filter by serverClass query param.  **Format:** filter.serverClass={$not}:OPERATION:VALUE    **Example:** filter.serverClass=$eq:John Doe  **Available Operations** - $eq  - $and  - $or (optional)
	filterServerStatus := []string{"Inner_example"} // []string | Filter by serverStatus query param.  **Format:** filter.serverStatus={$not}:OPERATION:VALUE    **Example:** filter.serverStatus=$eq:John Doe&filter.serverStatus=$in:John Doe  **Available Operations** - $eq  - $in  - $and  - $or (optional)
	filterRequiresManualCleaning := []string{"Inner_example"} // []string | Filter by requiresManualCleaning query param.  **Format:** filter.requiresManualCleaning={$not}:OPERATION:VALUE    **Example:** filter.requiresManualCleaning=$eq:John Doe  **Available Operations** - $eq  - $and  - $or (optional)
	filterHealthState := []string{"Inner_example"} // []string | Filter by healthState query param.  **Format:** filter.healthState={$not}:OPERATION:VALUE    **Example:** filter.healthState=$eq:John Doe&filter.healthState=$in:John Doe  **Available Operations** - $eq  - $in  - $null  - $and  - $or (optional)
	filterDriftDetectionSyncStatus := []string{"Inner_example"} // []string | Filter by driftDetectionSyncStatus query param.  **Format:** filter.driftDetectionSyncStatus={$not}:OPERATION:VALUE    **Example:** filter.driftDetectionSyncStatus=$eq:John Doe&filter.driftDetectionSyncStatus=$in:John Doe  **Available Operations** - $eq  - $in  - $and  - $or (optional)
	filterFirmwareBaselineComplianceStatus := []string{"Inner_example"} // []string | Filter by firmwareBaselineComplianceStatus query param.  **Format:** filter.firmwareBaselineComplianceStatus={$not}:OPERATION:VALUE    **Example:** filter.firmwareBaselineComplianceStatus=$eq:John Doe&filter.firmwareBaselineComplianceStatus=$in:John Doe  **Available Operations** - $eq  - $in  - $and  - $or (optional)
	filterFirmwareBackupEnabled := []string{"Inner_example"} // []string | Filter by firmwareBackupEnabled query param.  **Format:** filter.firmwareBackupEnabled={$not}:OPERATION:VALUE    **Example:** filter.firmwareBackupEnabled=$eq:John Doe  **Available Operations** - $eq  - $and  - $or (optional)
	filterFirmwareDriftDetectionEnabled := []string{"Inner_example"} // []string | Filter by firmwareDriftDetectionEnabled query param.  **Format:** filter.firmwareDriftDetectionEnabled={$not}:OPERATION:VALUE    **Example:** filter.firmwareDriftDetectionEnabled=$eq:John Doe  **Available Operations** - $eq  - $and  - $or (optional)
	filterHealthMonitoringEnabled := []string{"Inner_example"} // []string | Filter by healthMonitoringEnabled query param.  **Format:** filter.healthMonitoringEnabled={$not}:OPERATION:VALUE    **Example:** filter.healthMonitoringEnabled=$eq:John Doe  **Available Operations** - $eq  - $and  - $or (optional)
	filterFirmwareScheduledUpgradesEnabled := []string{"Inner_example"} // []string | Filter by firmwareScheduledUpgradesEnabled query param.  **Format:** filter.firmwareScheduledUpgradesEnabled={$not}:OPERATION:VALUE    **Example:** filter.firmwareScheduledUpgradesEnabled=$eq:John Doe  **Available Operations** - $eq  - $and  - $or (optional)
	filterTags := []string{"Inner_example"} // []string | Filter by tags query param.  **Format:** filter.tags={$not}:OPERATION:VALUE    **Example:** filter.tags=$eq:John Doe&filter.tags=$in:John Doe  **Available Operations** - $eq  - $in  - $and  - $or (optional)
	filterInstanceInfrastructureInfrastructureId := []string{"Inner_example"} // []string | Filter by instance.infrastructure.infrastructureId query param.  **Format:** filter.instance.infrastructure.infrastructureId={$not}:OPERATION:VALUE    **Example:** filter.instance.infrastructure.infrastructureId=$eq:John Doe  **Available Operations** - $eq  - $and  - $or (optional)
	filterInstanceInfrastructureUserIdOwner := []string{"Inner_example"} // []string | Filter by instance.infrastructure.userIdOwner query param.  **Format:** filter.instance.infrastructure.userIdOwner={$not}:OPERATION:VALUE    **Example:** filter.instance.infrastructure.userIdOwner=$eq:John Doe  **Available Operations** - $eq  - $and  - $or (optional)
	sortBy := []string{"SortBy_example"} // []string | Parameter to sort by. To sort by multiple fields, just provide query param multiple types. The order in url defines an order of sorting  **Format:** {fieldName}:{DIRECTION}   **Example:** sortBy=serverId:DESC&sortBy=serverTypeId:DESC   **Default Value:** serverId:DESC  **Available Fields** - serverId  - serverTypeId  - healthState  - firmwareBaselineComplianceStatus  (optional)
	search := "search_example" // string | Search term to filter result values  **Example:** John   **Default Value:** No default value   (optional)
	searchBy := []string{"Inner_example"} // []string | List of fields to search by term to filter result values  **Example:** vendor,model   **Default Value:** By default all fields mentioned below will be used to search by term  **Available Fields** - vendor  - model  (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ServerAPI.GetServers(context.Background()).Page(page).Limit(limit).FilterServerTypeId(filterServerTypeId).FilterServerId(filterServerId).FilterSiteId(filterSiteId).FilterVendor(filterVendor).FilterSerialNumber(filterSerialNumber).FilterManagementAddress(filterManagementAddress).FilterModel(filterModel).FilterAdministrationState(filterAdministrationState).FilterServerDiskWipe(filterServerDiskWipe).FilterPowerStatus(filterPowerStatus).FilterServerDhcpStatus(filterServerDhcpStatus).FilterServerClass(filterServerClass).FilterServerStatus(filterServerStatus).FilterRequiresManualCleaning(filterRequiresManualCleaning).FilterHealthState(filterHealthState).FilterDriftDetectionSyncStatus(filterDriftDetectionSyncStatus).FilterFirmwareBaselineComplianceStatus(filterFirmwareBaselineComplianceStatus).FilterFirmwareBackupEnabled(filterFirmwareBackupEnabled).FilterFirmwareDriftDetectionEnabled(filterFirmwareDriftDetectionEnabled).FilterHealthMonitoringEnabled(filterHealthMonitoringEnabled).FilterFirmwareScheduledUpgradesEnabled(filterFirmwareScheduledUpgradesEnabled).FilterTags(filterTags).FilterInstanceInfrastructureInfrastructureId(filterInstanceInfrastructureInfrastructureId).FilterInstanceInfrastructureUserIdOwner(filterInstanceInfrastructureUserIdOwner).SortBy(sortBy).Search(search).SearchBy(searchBy).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ServerAPI.GetServers``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetServers`: ServerPaginatedList
	fmt.Fprintf(os.Stdout, "Response from `ServerAPI.GetServers`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiGetServersRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **page** | **float32** | Page number to retrieve. If you provide invalid value the default page number will applied  **Example:** 1   **Default Value:** 1   | 
 **limit** | **float32** | Number of records per page.   **Example:** 20    **Default Value:** 20    **Max Value:** 100   If provided value is greater than max value, max value will be applied.  | 
 **filterServerTypeId** | **[]string** | Filter by serverTypeId query param.  **Format:** filter.serverTypeId&#x3D;{$not}:OPERATION:VALUE    **Example:** filter.serverTypeId&#x3D;$eq:John Doe  **Available Operations** - $eq  - $and  - $or | 
 **filterServerId** | **[]string** | Filter by serverId query param.  **Format:** filter.serverId&#x3D;{$not}:OPERATION:VALUE    **Example:** filter.serverId&#x3D;$eq:John Doe  **Available Operations** - $eq  - $and  - $or | 
 **filterSiteId** | **[]string** | Filter by siteId query param.  **Format:** filter.siteId&#x3D;{$not}:OPERATION:VALUE    **Example:** filter.siteId&#x3D;$eq:John Doe  **Available Operations** - $eq  - $and  - $or | 
 **filterVendor** | **[]string** | Filter by vendor query param.  **Format:** filter.vendor&#x3D;{$not}:OPERATION:VALUE    **Example:** filter.vendor&#x3D;$eq:John Doe  **Available Operations** - $eq  - $and  - $or | 
 **filterSerialNumber** | **[]string** | Filter by serialNumber query param.  **Format:** filter.serialNumber&#x3D;{$not}:OPERATION:VALUE    **Example:** filter.serialNumber&#x3D;$eq:John Doe  **Available Operations** - $eq  - $and  - $or | 
 **filterManagementAddress** | **[]string** | Filter by managementAddress query param.  **Format:** filter.managementAddress&#x3D;{$not}:OPERATION:VALUE    **Example:** filter.managementAddress&#x3D;$eq:John Doe  **Available Operations** - $eq  - $and  - $or | 
 **filterModel** | **[]string** | Filter by model query param.  **Format:** filter.model&#x3D;{$not}:OPERATION:VALUE    **Example:** filter.model&#x3D;$eq:John Doe  **Available Operations** - $eq  - $and  - $or | 
 **filterAdministrationState** | **[]string** | Filter by administrationState query param.  **Format:** filter.administrationState&#x3D;{$not}:OPERATION:VALUE    **Example:** filter.administrationState&#x3D;$eq:John Doe  **Available Operations** - $eq  - $and  - $or | 
 **filterServerDiskWipe** | **[]string** | Filter by serverDiskWipe query param.  **Format:** filter.serverDiskWipe&#x3D;{$not}:OPERATION:VALUE    **Example:** filter.serverDiskWipe&#x3D;$eq:John Doe  **Available Operations** - $eq  - $and  - $or | 
 **filterPowerStatus** | **[]string** | Filter by powerStatus query param.  **Format:** filter.powerStatus&#x3D;{$not}:OPERATION:VALUE    **Example:** filter.powerStatus&#x3D;$eq:John Doe  **Available Operations** - $eq  - $and  - $or | 
 **filterServerDhcpStatus** | **[]string** | Filter by serverDhcpStatus query param.  **Format:** filter.serverDhcpStatus&#x3D;{$not}:OPERATION:VALUE    **Example:** filter.serverDhcpStatus&#x3D;$eq:John Doe  **Available Operations** - $eq  - $and  - $or | 
 **filterServerClass** | **[]string** | Filter by serverClass query param.  **Format:** filter.serverClass&#x3D;{$not}:OPERATION:VALUE    **Example:** filter.serverClass&#x3D;$eq:John Doe  **Available Operations** - $eq  - $and  - $or | 
 **filterServerStatus** | **[]string** | Filter by serverStatus query param.  **Format:** filter.serverStatus&#x3D;{$not}:OPERATION:VALUE    **Example:** filter.serverStatus&#x3D;$eq:John Doe&amp;filter.serverStatus&#x3D;$in:John Doe  **Available Operations** - $eq  - $in  - $and  - $or | 
 **filterRequiresManualCleaning** | **[]string** | Filter by requiresManualCleaning query param.  **Format:** filter.requiresManualCleaning&#x3D;{$not}:OPERATION:VALUE    **Example:** filter.requiresManualCleaning&#x3D;$eq:John Doe  **Available Operations** - $eq  - $and  - $or | 
 **filterHealthState** | **[]string** | Filter by healthState query param.  **Format:** filter.healthState&#x3D;{$not}:OPERATION:VALUE    **Example:** filter.healthState&#x3D;$eq:John Doe&amp;filter.healthState&#x3D;$in:John Doe  **Available Operations** - $eq  - $in  - $null  - $and  - $or | 
 **filterDriftDetectionSyncStatus** | **[]string** | Filter by driftDetectionSyncStatus query param.  **Format:** filter.driftDetectionSyncStatus&#x3D;{$not}:OPERATION:VALUE    **Example:** filter.driftDetectionSyncStatus&#x3D;$eq:John Doe&amp;filter.driftDetectionSyncStatus&#x3D;$in:John Doe  **Available Operations** - $eq  - $in  - $and  - $or | 
 **filterFirmwareBaselineComplianceStatus** | **[]string** | Filter by firmwareBaselineComplianceStatus query param.  **Format:** filter.firmwareBaselineComplianceStatus&#x3D;{$not}:OPERATION:VALUE    **Example:** filter.firmwareBaselineComplianceStatus&#x3D;$eq:John Doe&amp;filter.firmwareBaselineComplianceStatus&#x3D;$in:John Doe  **Available Operations** - $eq  - $in  - $and  - $or | 
 **filterFirmwareBackupEnabled** | **[]string** | Filter by firmwareBackupEnabled query param.  **Format:** filter.firmwareBackupEnabled&#x3D;{$not}:OPERATION:VALUE    **Example:** filter.firmwareBackupEnabled&#x3D;$eq:John Doe  **Available Operations** - $eq  - $and  - $or | 
 **filterFirmwareDriftDetectionEnabled** | **[]string** | Filter by firmwareDriftDetectionEnabled query param.  **Format:** filter.firmwareDriftDetectionEnabled&#x3D;{$not}:OPERATION:VALUE    **Example:** filter.firmwareDriftDetectionEnabled&#x3D;$eq:John Doe  **Available Operations** - $eq  - $and  - $or | 
 **filterHealthMonitoringEnabled** | **[]string** | Filter by healthMonitoringEnabled query param.  **Format:** filter.healthMonitoringEnabled&#x3D;{$not}:OPERATION:VALUE    **Example:** filter.healthMonitoringEnabled&#x3D;$eq:John Doe  **Available Operations** - $eq  - $and  - $or | 
 **filterFirmwareScheduledUpgradesEnabled** | **[]string** | Filter by firmwareScheduledUpgradesEnabled query param.  **Format:** filter.firmwareScheduledUpgradesEnabled&#x3D;{$not}:OPERATION:VALUE    **Example:** filter.firmwareScheduledUpgradesEnabled&#x3D;$eq:John Doe  **Available Operations** - $eq  - $and  - $or | 
 **filterTags** | **[]string** | Filter by tags query param.  **Format:** filter.tags&#x3D;{$not}:OPERATION:VALUE    **Example:** filter.tags&#x3D;$eq:John Doe&amp;filter.tags&#x3D;$in:John Doe  **Available Operations** - $eq  - $in  - $and  - $or | 
 **filterInstanceInfrastructureInfrastructureId** | **[]string** | Filter by instance.infrastructure.infrastructureId query param.  **Format:** filter.instance.infrastructure.infrastructureId&#x3D;{$not}:OPERATION:VALUE    **Example:** filter.instance.infrastructure.infrastructureId&#x3D;$eq:John Doe  **Available Operations** - $eq  - $and  - $or | 
 **filterInstanceInfrastructureUserIdOwner** | **[]string** | Filter by instance.infrastructure.userIdOwner query param.  **Format:** filter.instance.infrastructure.userIdOwner&#x3D;{$not}:OPERATION:VALUE    **Example:** filter.instance.infrastructure.userIdOwner&#x3D;$eq:John Doe  **Available Operations** - $eq  - $and  - $or | 
 **sortBy** | **[]string** | Parameter to sort by. To sort by multiple fields, just provide query param multiple types. The order in url defines an order of sorting  **Format:** {fieldName}:{DIRECTION}   **Example:** sortBy&#x3D;serverId:DESC&amp;sortBy&#x3D;serverTypeId:DESC   **Default Value:** serverId:DESC  **Available Fields** - serverId  - serverTypeId  - healthState  - firmwareBaselineComplianceStatus  | 
 **search** | **string** | Search term to filter result values  **Example:** John   **Default Value:** No default value   | 
 **searchBy** | **[]string** | List of fields to search by term to filter result values  **Example:** vendor,model   **Default Value:** By default all fields mentioned below will be used to search by term  **Available Fields** - vendor  - model  | 

### Return type

[**ServerPaginatedList**](ServerPaginatedList.md)

### Authorization

[apiToken](../README.md#apiToken), [JWT](../README.md#JWT)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetServersStatistics

> ServerStatistics GetServersStatistics(ctx).Execute()

Get Servers statistics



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
	resp, r, err := apiClient.ServerAPI.GetServersStatistics(context.Background()).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ServerAPI.GetServersStatistics``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetServersStatistics`: ServerStatistics
	fmt.Fprintf(os.Stdout, "Response from `ServerAPI.GetServersStatistics`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiGetServersStatisticsRequest struct via the builder pattern


### Return type

[**ServerStatistics**](ServerStatistics.md)

### Authorization

[apiToken](../README.md#apiToken), [JWT](../README.md#JWT)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## IdentifyServer

> IdentifyServer(ctx, serverId).Execute()

identify the server chassis by blinking the LED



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
	serverId := int64(789) // int64 | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	r, err := apiClient.ServerAPI.IdentifyServer(context.Background(), serverId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ServerAPI.IdentifyServer``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**serverId** | **int64** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiIdentifyServerRequest struct via the builder pattern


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


## ReRegisterServer

> ReRegisterServerResponse ReRegisterServer(ctx, serverId).IfMatch(ifMatch).Execute()

Re-register a server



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
	serverId := int64(789) // int64 | 
	ifMatch := "ifMatch_example" // string | Entity tag (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ServerAPI.ReRegisterServer(context.Background(), serverId).IfMatch(ifMatch).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ServerAPI.ReRegisterServer``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ReRegisterServer`: ReRegisterServerResponse
	fmt.Fprintf(os.Stdout, "Response from `ServerAPI.ReRegisterServer`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**serverId** | **int64** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiReRegisterServerRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **ifMatch** | **string** | Entity tag | 

### Return type

[**ReRegisterServerResponse**](ReRegisterServerResponse.md)

### Authorization

[apiToken](../README.md#apiToken), [JWT](../README.md#JWT)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## RegisterProductionServer

> RegisterServerResponse RegisterProductionServer(ctx).RegisterProductionServer(registerProductionServer).Execute()

Initialize a production (live) server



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
	registerProductionServer := *openapiclient.NewRegisterProductionServer(int64(123), *openapiclient.NewRegisterProductionServerSettings(int64(123))) // RegisterProductionServer | The production server registration information

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ServerAPI.RegisterProductionServer(context.Background()).RegisterProductionServer(registerProductionServer).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ServerAPI.RegisterProductionServer``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `RegisterProductionServer`: RegisterServerResponse
	fmt.Fprintf(os.Stdout, "Response from `ServerAPI.RegisterProductionServer`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiRegisterProductionServerRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **registerProductionServer** | [**RegisterProductionServer**](RegisterProductionServer.md) | The production server registration information | 

### Return type

[**RegisterServerResponse**](RegisterServerResponse.md)

### Authorization

[apiToken](../README.md#apiToken), [JWT](../README.md#JWT)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## RegisterServer

> RegisterServerResponse RegisterServer(ctx, serverId).IfMatch(ifMatch).Execute()

Register a server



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
	serverId := int64(789) // int64 | 
	ifMatch := "ifMatch_example" // string | Entity tag (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ServerAPI.RegisterServer(context.Background(), serverId).IfMatch(ifMatch).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ServerAPI.RegisterServer``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `RegisterServer`: RegisterServerResponse
	fmt.Fprintf(os.Stdout, "Response from `ServerAPI.RegisterServer`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**serverId** | **int64** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiRegisterServerRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **ifMatch** | **string** | Entity tag | 

### Return type

[**RegisterServerResponse**](RegisterServerResponse.md)

### Authorization

[apiToken](../README.md#apiToken), [JWT](../README.md#JWT)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ReplaceServer

> ServerReplacement ReplaceServer(ctx, serverId).ReplaceServer(replaceServer).Execute()

Replaces this server in its instance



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
	serverId := int64(789) // int64 | 
	replaceServer := *openapiclient.NewReplaceServer(int64(123)) // ReplaceServer | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ServerAPI.ReplaceServer(context.Background(), serverId).ReplaceServer(replaceServer).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ServerAPI.ReplaceServer``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ReplaceServer`: ServerReplacement
	fmt.Fprintf(os.Stdout, "Response from `ServerAPI.ReplaceServer`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**serverId** | **int64** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiReplaceServerRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **replaceServer** | [**ReplaceServer**](ReplaceServer.md) |  | 

### Return type

[**ServerReplacement**](ServerReplacement.md)

### Authorization

[apiToken](../README.md#apiToken), [JWT](../README.md#JWT)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ResetServerToFactoryDefaults

> ResetServerToFactoryDefaults(ctx, serverId).IfMatch(ifMatch).Execute()

Resets a server to factory defaults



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
	serverId := int64(789) // int64 | 
	ifMatch := "ifMatch_example" // string | Entity tag (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	r, err := apiClient.ServerAPI.ResetServerToFactoryDefaults(context.Background(), serverId).IfMatch(ifMatch).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ServerAPI.ResetServerToFactoryDefaults``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**serverId** | **int64** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiResetServerToFactoryDefaultsRequest struct via the builder pattern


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


## ServerHardwareRescan

> HardwareRescanServerResponse ServerHardwareRescan(ctx, serverId).IfMatch(ifMatch).HardwareRescanServerRequest(hardwareRescanServerRequest).Execute()

Hardware rescan a server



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
	serverId := int64(789) // int64 | 
	ifMatch := "ifMatch_example" // string | Entity tag (optional)
	hardwareRescanServerRequest := *openapiclient.NewHardwareRescanServerRequest() // HardwareRescanServerRequest |  (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ServerAPI.ServerHardwareRescan(context.Background(), serverId).IfMatch(ifMatch).HardwareRescanServerRequest(hardwareRescanServerRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ServerAPI.ServerHardwareRescan``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ServerHardwareRescan`: HardwareRescanServerResponse
	fmt.Fprintf(os.Stdout, "Response from `ServerAPI.ServerHardwareRescan`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**serverId** | **int64** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiServerHardwareRescanRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **ifMatch** | **string** | Entity tag | 
 **hardwareRescanServerRequest** | [**HardwareRescanServerRequest**](HardwareRescanServerRequest.md) |  | 

### Return type

[**HardwareRescanServerResponse**](HardwareRescanServerResponse.md)

### Authorization

[apiToken](../README.md#apiToken), [JWT](../README.md#JWT)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ServerSyncTargetSnapshotWithLatestSnapshot

> ServerSyncTargetSnapshotWithLatestSnapshot(ctx, serverId).Execute()

Accept the current server configuration as the drift-detection target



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
	serverId := int64(789) // int64 | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	r, err := apiClient.ServerAPI.ServerSyncTargetSnapshotWithLatestSnapshot(context.Background(), serverId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ServerAPI.ServerSyncTargetSnapshotWithLatestSnapshot``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**serverId** | **int64** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiServerSyncTargetSnapshotWithLatestSnapshotRequest struct via the builder pattern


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


## SetRegistrationReadyServer

> SetRegistrationReadyServer(ctx, serverId).IfMatch(ifMatch).Execute()

Set server status to registration ready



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
	serverId := int64(789) // int64 | 
	ifMatch := "ifMatch_example" // string | Entity tag (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	r, err := apiClient.ServerAPI.SetRegistrationReadyServer(context.Background(), serverId).IfMatch(ifMatch).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ServerAPI.SetRegistrationReadyServer``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**serverId** | **int64** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiSetRegistrationReadyServerRequest struct via the builder pattern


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


## SetServerInterfacesDefaultFabric

> SetServerInterfacesDefaultFabric(ctx, serverId).ServerInterfacesDefaultFabric(serverInterfacesDefaultFabric).Execute()

Sets the default fabric for the specified server interfaces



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
	serverId := int64(789) // int64 | 
	serverInterfacesDefaultFabric := *openapiclient.NewServerInterfacesDefaultFabric([]int64{int64(123)}, NullableInt64(1)) // ServerInterfacesDefaultFabric | The server interfaces default fabric option

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	r, err := apiClient.ServerAPI.SetServerInterfacesDefaultFabric(context.Background(), serverId).ServerInterfacesDefaultFabric(serverInterfacesDefaultFabric).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ServerAPI.SetServerInterfacesDefaultFabric``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**serverId** | **int64** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiSetServerInterfacesDefaultFabricRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **serverInterfacesDefaultFabric** | [**ServerInterfacesDefaultFabric**](ServerInterfacesDefaultFabric.md) | The server interfaces default fabric option | 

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


## SetServerInterfacesRedundancyGroup

> SetServerInterfacesRedundancyGroup(ctx, serverId).ServerInterfacesRedundancyGroup(serverInterfacesRedundancyGroup).Execute()

Sets the redundancy group index for the specified server interfaces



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
	serverId := int64(789) // int64 | 
	serverInterfacesRedundancyGroup := *openapiclient.NewServerInterfacesRedundancyGroup([]int64{int64(123)}, NullableFloat32(1)) // ServerInterfacesRedundancyGroup | The server interfaces redundancy group option

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	r, err := apiClient.ServerAPI.SetServerInterfacesRedundancyGroup(context.Background(), serverId).ServerInterfacesRedundancyGroup(serverInterfacesRedundancyGroup).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ServerAPI.SetServerInterfacesRedundancyGroup``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**serverId** | **int64** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiSetServerInterfacesRedundancyGroupRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **serverInterfacesRedundancyGroup** | [**ServerInterfacesRedundancyGroup**](ServerInterfacesRedundancyGroup.md) | The server interfaces redundancy group option | 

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


## SetServerPowerState

> SetServerPowerState(ctx, serverId).ServerPowerSet(serverPowerSet).IfMatch(ifMatch).Execute()

Sets the power state of a server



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
	serverId := int64(789) // int64 | 
	serverPowerSet := *openapiclient.NewServerPowerSet("PowerCommand_example") // ServerPowerSet | The server power options
	ifMatch := "ifMatch_example" // string | Entity tag (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	r, err := apiClient.ServerAPI.SetServerPowerState(context.Background(), serverId).ServerPowerSet(serverPowerSet).IfMatch(ifMatch).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ServerAPI.SetServerPowerState``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**serverId** | **int64** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiSetServerPowerStateRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **serverPowerSet** | [**ServerPowerSet**](ServerPowerSet.md) | The server power options | 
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


## UpdateServer

> Server UpdateServer(ctx, serverId).UpdateServer(updateServer).IfMatch(ifMatch).Execute()

Updates the server information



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
	serverId := int64(789) // int64 | 
	updateServer := *openapiclient.NewUpdateServer() // UpdateServer | The server information update object
	ifMatch := "ifMatch_example" // string | Entity tag (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ServerAPI.UpdateServer(context.Background(), serverId).UpdateServer(updateServer).IfMatch(ifMatch).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ServerAPI.UpdateServer``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `UpdateServer`: Server
	fmt.Fprintf(os.Stdout, "Response from `ServerAPI.UpdateServer`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**serverId** | **int64** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateServerRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **updateServer** | [**UpdateServer**](UpdateServer.md) | The server information update object | 
 **ifMatch** | **string** | Entity tag | 

### Return type

[**Server**](Server.md)

### Authorization

[apiToken](../README.md#apiToken), [JWT](../README.md#JWT)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## UpdateServerEnableSnmp

> float32 UpdateServerEnableSnmp(ctx, serverId).IfMatch(ifMatch).Execute()

Enables SNMP on a Server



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
	serverId := int64(789) // int64 | 
	ifMatch := "ifMatch_example" // string | Entity tag (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ServerAPI.UpdateServerEnableSnmp(context.Background(), serverId).IfMatch(ifMatch).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ServerAPI.UpdateServerEnableSnmp``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `UpdateServerEnableSnmp`: float32
	fmt.Fprintf(os.Stdout, "Response from `ServerAPI.UpdateServerEnableSnmp`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**serverId** | **int64** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateServerEnableSnmpRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **ifMatch** | **string** | Entity tag | 

### Return type

**float32**

### Authorization

[apiToken](../README.md#apiToken), [JWT](../README.md#JWT)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## UpdateServerIpmiCredentials

> ServerCredentials UpdateServerIpmiCredentials(ctx, serverId).UpdateServerIpmiCredentials(updateServerIpmiCredentials).IfMatch(ifMatch).Execute()

Update Server ipmi credentials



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
	serverId := int64(789) // int64 | 
	updateServerIpmiCredentials := *openapiclient.NewUpdateServerIpmiCredentials() // UpdateServerIpmiCredentials | The Server Ipmi credentials object
	ifMatch := "ifMatch_example" // string | Entity tag (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ServerAPI.UpdateServerIpmiCredentials(context.Background(), serverId).UpdateServerIpmiCredentials(updateServerIpmiCredentials).IfMatch(ifMatch).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ServerAPI.UpdateServerIpmiCredentials``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `UpdateServerIpmiCredentials`: ServerCredentials
	fmt.Fprintf(os.Stdout, "Response from `ServerAPI.UpdateServerIpmiCredentials`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**serverId** | **int64** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateServerIpmiCredentialsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **updateServerIpmiCredentials** | [**UpdateServerIpmiCredentials**](UpdateServerIpmiCredentials.md) | The Server Ipmi credentials object | 
 **ifMatch** | **string** | Entity tag | 

### Return type

[**ServerCredentials**](ServerCredentials.md)

### Authorization

[apiToken](../README.md#apiToken), [JWT](../README.md#JWT)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

