# \SpecialPurposeTagsAPI

All URIs are relative to *http://localhost*

Method | HTTP request | Description
------------- | ------------- | -------------
[**CreateSpecialPurposeTag**](SpecialPurposeTagsAPI.md#CreateSpecialPurposeTag) | **Post** /api/v2/special-purpose-tags | Create a special purpose tag
[**DeleteSpecialPurposeTag**](SpecialPurposeTagsAPI.md#DeleteSpecialPurposeTag) | **Delete** /api/v2/special-purpose-tags/purposes/{purpose}/values/{value} | Delete a special purpose tag
[**DeleteSpecialPurposeTagsByPurpose**](SpecialPurposeTagsAPI.md#DeleteSpecialPurposeTagsByPurpose) | **Delete** /api/v2/special-purpose-tags/purposes/{purpose} | Delete the special purpose tags of a purpose
[**GetSpecialPurposeTagPurposes**](SpecialPurposeTagsAPI.md#GetSpecialPurposeTagPurposes) | **Get** /api/v2/special-purpose-tags/purposes | List special purpose tag purposes
[**GetSpecialPurposeTags**](SpecialPurposeTagsAPI.md#GetSpecialPurposeTags) | **Get** /api/v2/special-purpose-tags | List special purpose tags
[**GetSpecialPurposeTagsByPurpose**](SpecialPurposeTagsAPI.md#GetSpecialPurposeTagsByPurpose) | **Get** /api/v2/special-purpose-tags/purposes/{purpose} | List the special purpose tags of a purpose
[**GetWellKnownSpecialPurposeTagPurposes**](SpecialPurposeTagsAPI.md#GetWellKnownSpecialPurposeTagPurposes) | **Get** /api/v2/special-purpose-tags/well-known-purposes | List well-known special purpose tag purposes
[**ReplaceSpecialPurposeTagPurposeValues**](SpecialPurposeTagsAPI.md#ReplaceSpecialPurposeTagPurposeValues) | **Put** /api/v2/special-purpose-tags/purposes/{purpose} | Replace the values of a purpose



## CreateSpecialPurposeTag

> Tag CreateSpecialPurposeTag(ctx).TagCreate(tagCreate).Execute()

Create a special purpose tag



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
	tagCreate := *openapiclient.NewTagCreate("Purpose_example", "Value_example") // TagCreate | The special purpose tag to create

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.SpecialPurposeTagsAPI.CreateSpecialPurposeTag(context.Background()).TagCreate(tagCreate).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `SpecialPurposeTagsAPI.CreateSpecialPurposeTag``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `CreateSpecialPurposeTag`: Tag
	fmt.Fprintf(os.Stdout, "Response from `SpecialPurposeTagsAPI.CreateSpecialPurposeTag`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateSpecialPurposeTagRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **tagCreate** | [**TagCreate**](TagCreate.md) | The special purpose tag to create | 

### Return type

[**Tag**](Tag.md)

### Authorization

[apiToken](../README.md#apiToken), [JWT](../README.md#JWT)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## DeleteSpecialPurposeTag

> DeleteSpecialPurposeTag(ctx, purpose, value).Execute()

Delete a special purpose tag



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
	purpose := "purpose_example" // string | 
	value := "value_example" // string | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	r, err := apiClient.SpecialPurposeTagsAPI.DeleteSpecialPurposeTag(context.Background(), purpose, value).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `SpecialPurposeTagsAPI.DeleteSpecialPurposeTag``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**purpose** | **string** |  | 
**value** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiDeleteSpecialPurposeTagRequest struct via the builder pattern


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


## DeleteSpecialPurposeTagsByPurpose

> DeleteSpecialPurposeTagsByPurpose(ctx, purpose).Execute()

Delete the special purpose tags of a purpose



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
	purpose := "purpose_example" // string | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	r, err := apiClient.SpecialPurposeTagsAPI.DeleteSpecialPurposeTagsByPurpose(context.Background(), purpose).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `SpecialPurposeTagsAPI.DeleteSpecialPurposeTagsByPurpose``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**purpose** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiDeleteSpecialPurposeTagsByPurposeRequest struct via the builder pattern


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


## GetSpecialPurposeTagPurposes

> []string GetSpecialPurposeTagPurposes(ctx).Execute()

List special purpose tag purposes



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
	resp, r, err := apiClient.SpecialPurposeTagsAPI.GetSpecialPurposeTagPurposes(context.Background()).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `SpecialPurposeTagsAPI.GetSpecialPurposeTagPurposes``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetSpecialPurposeTagPurposes`: []string
	fmt.Fprintf(os.Stdout, "Response from `SpecialPurposeTagsAPI.GetSpecialPurposeTagPurposes`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiGetSpecialPurposeTagPurposesRequest struct via the builder pattern


### Return type

**[]string**

### Authorization

[apiToken](../README.md#apiToken), [JWT](../README.md#JWT)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetSpecialPurposeTags

> []Tag GetSpecialPurposeTags(ctx).Execute()

List special purpose tags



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
	resp, r, err := apiClient.SpecialPurposeTagsAPI.GetSpecialPurposeTags(context.Background()).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `SpecialPurposeTagsAPI.GetSpecialPurposeTags``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetSpecialPurposeTags`: []Tag
	fmt.Fprintf(os.Stdout, "Response from `SpecialPurposeTagsAPI.GetSpecialPurposeTags`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiGetSpecialPurposeTagsRequest struct via the builder pattern


### Return type

[**[]Tag**](Tag.md)

### Authorization

[apiToken](../README.md#apiToken), [JWT](../README.md#JWT)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetSpecialPurposeTagsByPurpose

> []Tag GetSpecialPurposeTagsByPurpose(ctx, purpose).Execute()

List the special purpose tags of a purpose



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
	purpose := "purpose_example" // string | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.SpecialPurposeTagsAPI.GetSpecialPurposeTagsByPurpose(context.Background(), purpose).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `SpecialPurposeTagsAPI.GetSpecialPurposeTagsByPurpose``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetSpecialPurposeTagsByPurpose`: []Tag
	fmt.Fprintf(os.Stdout, "Response from `SpecialPurposeTagsAPI.GetSpecialPurposeTagsByPurpose`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**purpose** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetSpecialPurposeTagsByPurposeRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**[]Tag**](Tag.md)

### Authorization

[apiToken](../README.md#apiToken), [JWT](../README.md#JWT)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetWellKnownSpecialPurposeTagPurposes

> []string GetWellKnownSpecialPurposeTagPurposes(ctx).Execute()

List well-known special purpose tag purposes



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
	resp, r, err := apiClient.SpecialPurposeTagsAPI.GetWellKnownSpecialPurposeTagPurposes(context.Background()).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `SpecialPurposeTagsAPI.GetWellKnownSpecialPurposeTagPurposes``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetWellKnownSpecialPurposeTagPurposes`: []string
	fmt.Fprintf(os.Stdout, "Response from `SpecialPurposeTagsAPI.GetWellKnownSpecialPurposeTagPurposes`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiGetWellKnownSpecialPurposeTagPurposesRequest struct via the builder pattern


### Return type

**[]string**

### Authorization

[apiToken](../README.md#apiToken), [JWT](../README.md#JWT)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ReplaceSpecialPurposeTagPurposeValues

> []Tag ReplaceSpecialPurposeTagPurposeValues(ctx, purpose).TagValuesReplace(tagValuesReplace).Execute()

Replace the values of a purpose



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
	purpose := "purpose_example" // string | 
	tagValuesReplace := *openapiclient.NewTagValuesReplace([]string{"Values_example"}) // TagValuesReplace | The full set of values of the purpose

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.SpecialPurposeTagsAPI.ReplaceSpecialPurposeTagPurposeValues(context.Background(), purpose).TagValuesReplace(tagValuesReplace).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `SpecialPurposeTagsAPI.ReplaceSpecialPurposeTagPurposeValues``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ReplaceSpecialPurposeTagPurposeValues`: []Tag
	fmt.Fprintf(os.Stdout, "Response from `SpecialPurposeTagsAPI.ReplaceSpecialPurposeTagPurposeValues`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**purpose** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiReplaceSpecialPurposeTagPurposeValuesRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **tagValuesReplace** | [**TagValuesReplace**](TagValuesReplace.md) | The full set of values of the purpose | 

### Return type

[**[]Tag**](Tag.md)

### Authorization

[apiToken](../README.md#apiToken), [JWT](../README.md#JWT)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

